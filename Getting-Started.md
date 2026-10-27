## Requirements

- Node 22 or newer
- An Auth0 tenant (database connection, plus an app with Management API `read:users`)
- AWS credentials for the `chess_db` and `user_db` tables in us-west-2 (`aws configure`), used by the data service

## Install and configure

```bash
npm ci && (cd server && npm ci) && (cd data-service && npm ci)
cp server/.env.example server/.env && cp data-service/.env.example data-service/.env
```

- **`server/.env`:** Auth0, `SESSION_PUBLIC_KEY`, `DATA_SERVICE_SECRET` (the [README](https://github.com/Joeychez23/Chess#setup) lists every variable).
- **`data-service/.env`:** `SESSION_PRIVATE_KEY`, the same `DATA_SERVICE_SECRET`, `AUTH0_ISSUER_BASE_URL_ORIGIN` and `AUTH0_CLIENT_ID`.
- **Session keys:** make a pair for your Mac only ([README → Making the session keys](https://github.com/Joeychez23/Chess#making-the-session-keys)).
- **Auth0's keys:** `curl -s https://<tenant>/.well-known/jwks.json -o data-service/auth0-jwks.json`.
- **`client/.env`:** `CHESS_ASSESTS_URL=https://assets.chess.aws-prac-route53.com`, or `.` for local copies of the images and audio.
- **Auth0 app:** add the callback url to Allowed Callback URLs and the site url to Allowed Logout URLs.

## Run

```bash
cd data-service && npm run dev   # http://127.0.0.1:8090, needed for every game and player
npm start                        # builds the client and serves it + the API on http://localhost:3001
npm run dev                      # or: webpack-dev-server on :3002, proxying to :3001 (set CLIENT_URL=http://localhost:3002/)
```

## Tests

```bash
cd server && npm test        # starts the data service in-process, on in-memory tables
cd data-service && npm test
```

They need no AWS, Auth0 or `.env`, because each run makes its own keys. CI runs both, plus the client build.

## Try it

- Signed out at `/`: pick a level and play the AI as a guest.
- Signed in: pick a username, invite a second account by email (a private window works), accept, and play in both windows.
- TV remote mode: `TV_DEV = true` in `client/src/js/pages/play/index.js`.
