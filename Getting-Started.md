`## Requirements

- Node 22 or newer (the server's `engines` setting)
- An Auth0 tenant with a database connection and an app that can use the Management API (`read:users`)
- AWS credentials that can read and write the `chess_db` and `user_db` tables in us-east-1 (`aws configure` on your machine)
- Optional: a Stockfish engine API ([Joeychez23/Chess-Engine](https://github.com/Joeychez23/Chess-Engine)). Without one, the AI falls back to js-chess-engine

## Install

```bash
npm install
cd server && npm install
```

## Configure

### `server/.env`

Copy `server/.env.example`.

| Variable | Purpose |
| --- | --- |
| `API_PORT` | Server port: `3001` locally (`npm run dev` proxies to it), `8080` on the EC2 instance |
| `AUTH0_ISSUER_BASE_URL_ORIGIN` | Auth0 tenant domain |
| `AUTH0_CONNECTION` | Database connection players log in with (`auth0-default-connection`) |
| `AUTH0_CLIENT_ID` / `AUTH0_CLIENT_SECRET` | Auth0 app used for login and the Management API (`read:users`) |
| `JWT_SECRET` | Signs the session tokens (the command to make one is in `.env.example`) |
| `AUTH0_CALLBACK_URL` | Optional. Defaults to `http://localhost:API_PORT/api/auth/callback` |
| `CLIENT_URL` | Optional. Where the browser goes after login and logout. Defaults to `http://localhost:API_PORT/` |
| `ENGINE_URL` | Optional. The Stockfish engine API. Defaults to `https://engine.aws-prac-route53.com/v1`; on the EC2 instance it's `http://127.0.0.1:3001/v1` |

In the Auth0 app's settings, add `AUTH0_CALLBACK_URL` to **Allowed Callback URLs** and `CLIENT_URL` to **Allowed Logout URLs**.

### `client/.env`

| Variable | Purpose |
| --- | --- |
| `CHESS_ASSESTS_URL` | Where images and audio load from, with `https://` and no trailing slash: `https://assets.chess.aws-prac-route53.com` (CloudFront), or `.` to use local copies. It's built into the bundle, so rebuild after changing it |

### Images and audio

`client/src/images` and `client/src/audio` are git-ignored. They live in the `aws-prac-chess-s3` bucket under `images/` and `audio/`, and CloudFront serves them. To work offline, put copies back in `client/src/`, set `CHESS_ASSESTS_URL=.` and turn on the `CopyWebpackPlugin` block in `client/webpack.config.js`.

To upload new or changed images (CloudFront's TTL is 0, so they show up right away):

```bash
aws s3 sync client/src/images s3://aws-prac-chess-s3/images --exclude "*.DS_Store"
```

## Run

```bash
npm start       # builds client/dist, then serves it and the API on http://localhost:3001
npm run dev     # webpack-dev-server on http://localhost:3002; /api, /socket.io and the pages are proxied to :3001 (run the server too)
npm run build   # bundles the client into client/dist
cd server && npm run dev   # the server with nodemon
```

With `npm run dev`, set `CLIENT_URL=http://localhost:3002/` so login returns to the dev server.

## Try it

- Open `/` signed out for the guest homepage, pick a level and color, and press Play AI.
- Sign in, then invite a second account by email from Home (a private window works), accept it there, and play moves in both windows.
- TV remote mode: set `TV_DEV = true` in `client/src/js/pages/play/index.js`. Arrow keys move a cursor; Enter picks up and drops pieces and drives the menu.

## Resetting a game for testing

Send a `POST` to `http://localhost:3001/api/chess/game`. Signed out, this only works for a guest game, so `game_id` and the player id must match. `player_id_1` plays white:

```json
{
	"game_id": "6518e28528f7c82a29ba7bbTest1",
	"player_id_1": "6518e28528f7c82a29ba7bbTest1",
	"player_id_2": "CHESS_AI"
}
```

An existing `game_id` is overwritten with a new board. Leave out `game_id` to have the server generate one.

## Tests

There are none yet. The server's `npm test` runs `node --test "test/*.test.js"`, but `server/test/` doesn't exist.
`