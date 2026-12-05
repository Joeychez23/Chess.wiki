## Requirements

- Node 24 or newer (`.nvmrc` says 24; the `engines` field of `server/` and `data-service/` says `>=24`)
- An Auth0 tenant (database connection, plus an app with the Management API scopes `read:users` and `delete:users`)
- AWS credentials for the DynamoDB tables in us-west-2 (`chess_db`, `user_db`, `report_db` and `puzzle_db`; `aws configure`), used by the data service

## Install and configure

```bash
npm ci && (cd server && npm ci) && (cd data-service && npm ci)
cp server/.env.example server/.env && cp data-service/.env.example data-service/.env
```

Auth0 app: enable the Password and Client Credentials grants. Auth0's signing keys: `curl -s https://<tenant>/.well-known/jwks.json -o data-service/auth0-jwks.json`. Session keys: make a pair for your Mac only ([README](https://github.com/Joeychez23/Chess#readme), and [data-service/README.md](https://github.com/Joeychez23/Chess/blob/main/data-service/README.md)).

## The `.env` files (names only)

**`client/.env`**
- `CHESS_ASSETS_URL`: where images and audio load from, no trailing slash. The CloudFront assets URL, or `http://localhost:3001` for local copies (also set it in `server/.env`). It is built into the bundle, so rebuild after changing it.

**`server/.env`**
- `API_PORT`: `3001` on a Mac.
- `AUTH0_ISSUER_BASE_URL_ORIGIN`, `AUTH0_CONNECTION`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`: Auth0 login and Management API.
- `SESSION_PUBLIC_KEY`: checks session tokens. The server cannot sign one.
- `DATA_SERVICE_SECRET`: signs every call to the data service. Same value in both `.env` files.
- `CHAT_ENABLED`: `true` turns in-game chat on.
- `ADMIN_PLAYER_IDS`: who can open `/reports`.
- `EMAIL_FROM`, `SES_REGION`, `NOTIFY_SECRET`: notification email and its unsubscribe links.
- `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`: browser push (all three needed).
- `LICHESS_TOKEN`: a Lichess personal token with no scopes. The opening explorer answers 503 without it ([[Analysis and Review|Analysis-and-Review]]).
- `ANALYSIS_ISOLATED`: `true` lets the analysis board use the multi-threaded Stockfish. Off by default; see [[Analysis and Review|Analysis-and-Review]] before turning it on.
- Optional: `CLIENT_URL`, `ENGINE_URL`, `DATA_SERVICE_URL`, `SESSION_PUBLIC_KEY_NEXT`. `CARDS_TEST_SEED` deals one known Chess Cards game on a dev server and is ignored in production.

**`data-service/.env`**
- `SESSION_PRIVATE_KEY`: signs session and guest tokens.
- `DATA_SERVICE_SECRET`, `AUTH0_ISSUER_BASE_URL_ORIGIN`, `AUTH0_CLIENT_ID`, `ADMIN_PLAYER_IDS`.
- Optional: `DYNAMODB_REGION`, `AUTH0_JWKS_FILE`, `DATA_SERVICE_HOST`, `DATA_SERVICE_PORT`, and `DATA_SERVICE_SECRET_OLD`, `SESSION_PUBLIC_KEY_OLD` and `SESSION_PUBLIC_KEY_NEXT` while rotating secrets and keys.

Email and push are off unless their variables are set; chat is off unless `CHAT_ENABLED=true`; the opening explorer is off without `LICHESS_TOKEN`.

Puzzles need `puzzle_db` filled once with `data-service/scripts/importPuzzles.js` ([[Puzzles]]).

## Run

```bash
cd data-service && npm run dev   # http://127.0.0.1:8090, needed for every game and player
npm start                        # builds the client and serves it + the API on http://localhost:3001
npm run dev                      # or: webpack-dev-server on :3002, proxying to :3001 (set CLIENT_URL=http://localhost:3002/)
```

## Tests and lint

```bash
npm run test:client          # root: node --test over client/test, also loads cards-engine/
cd server && npm test        # starts the data service in-process, on in-memory tables
cd data-service && npm test
npm run lint                 # ESLint; rules are warnings for now, only errors fail
```

The server and data service tests need no AWS, Auth0 or `.env`. CI runs all of these plus the client build ([[Contributing]]).

## Try it

- Signed out at `/`: pick a level and play the AI as a guest. `/analysis` and `/puzzles` also work without an account.
- Signed in: pick a username, invite a second account (a private window works), accept, and play in both windows. Pick a clock on the invite to try [[Play Online|Play-Online]]'s timed games.
