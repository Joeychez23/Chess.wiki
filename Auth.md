Auth0 only runs on the chess server; the browser never sees an Auth0 token or the client secret. Session tokens are signed only by the data service ([#252](https://github.com/Joeychez23/Chess/issues/252)).

## Signing in

Players sign in on the site's own `/login` page, with Auth0's password grant. That grant starts no Auth0 session, so there is no Auth0 login page and no Auth0 logout.

1. The page posts `{ email, password, returnTo }` to `POST /api/auth/login`. `GET /api/auth/login` only redirects to the page for old links, keeping `?returnTo=` (paths on this site only).
2. The chess server trades them for Auth0's `id_token` (`utils/auth0.js`) and finds the player through the Management API (`getAuth0User`).
3. The data service (`POST /session/login`) checks the `id_token` against Auth0's saved keys (RS256, our tenant and app, not expired, at most 5 minutes old, used once), checks the user matches it, starts a session id on the player's `user_db` row, and signs the access and refresh tokens.
4. The chess server sets them as httpOnly cookies (`secure` in production, `SameSite=Lax`).

**Sign up** (`POST /api/auth/signup`) makes the Auth0 account (Auth0 sends the verification email), then signs in the same way and claims the chosen `screenname` as the username. If the sign-in step fails the answer is `202` and the player signs in themselves. **Forgot password** (`POST /api/auth/forgot`) has Auth0 email a reset link and answers the same with or without an account. Logins, signups and resets are rate limited.

| Route | What it does |
| --- | --- |
| `POST /api/auth/refresh` | New tokens from the refresh cookie, while the session has not been ended |
| `GET /api/auth/resume` | Where a signed-out page goes: re-ups the session and returns to `?returnTo=`, or goes to `/login` |
| `POST /api/auth/logout` | Ends the session on every device, clears the cookies and closes the player's open sockets |
| `GET /api/user` | The signed-in user and their username, or `401` |

## Tokens

- **Access token** (`access_token` cookie): 15 minutes, checked on every request with the public key, so no call is needed.
- **Refresh token** (`refresh_token` cookie): 7 days, only sent to `/api/auth`.
- **Guest token** (`guest_game` cookie): 365 days, only sent to `/api/chess`. The data service signs it for the one game it just made the guest. The game itself expires 25 days after its last move.
- **Keys:** ES256 (P-256). The data service has the private key (`SESSION_PRIVATE_KEY`); the chess server only has the public key (`SESSION_PUBLIC_KEY`), so it can check tokens but not make them. Only ES256 tokens from a known `kid` are accepted. A second key can be accepted while keys are changed.
- **Session id:** both session tokens carry the `sid` on the player's `user_db` row. Logout and Delete my account clear it, so refreshes fail everywhere. An access token already issued lasts until it expires ([#277](https://github.com/Joeychez23/Chess/issues/277)).

When a route answers `401`, the client refreshes once and retries. Socket.IO checks the same access cookie in its handshake (see [[Socket-IO]]).

## Who the player is

- **Signed in:** the Auth0 user id without `auth0|`, always from the token.
- **Guest:** their game id, only from the browser holding that game's guest token. No `user_db` row and no sockets. A guest only plays their own AI game.
- **The AI:** `CHESS_AI`. Its moves only come from `/ai-move`.

## Between the chess server and the data service

The data service is not public. Every request but `/health` carries three headers from the chess server (`utils/signature.js`): `X-Data-Timestamp`, `X-Data-Request-Id` and `X-Data-Signature`. The signature is an HMAC-SHA256, keyed with `DATA_SERVICE_SECRET`, over the method, path with query string, timestamp, request id and exact JSON body. The data service refuses a request that is unsigned, badly signed, more than 30 seconds from now, or whose request id it has seen in that time (a replay). `DATA_SERVICE_SECRET_OLD` is also accepted while the secret is changed.

The chess server also forwards who is asking: the player's access token (`X-Player-Token`) or a guest's token (`X-Guest-Game`). The data service checks that token again with its own public key and, for a signed-in player, that the `sid` still matches the row. A player id in a request body is never used.

## Other protections

- **CSRF:** writes to `/api` need our own page's `Origin`. See [[Chess-API]].
- **Security headers:** a content security policy, no framing, `nosniff`, a referrer policy, `Cross-Origin-Opener-Policy: same-origin` and HSTS in production (`middleware/securityHeaders.js`). With `ANALYSIS_ISOLATED=true` the analysis page and the `/engine/` files also send `Cross-Origin-Embedder-Policy: require-corp`, which lets the browser run the multi-threaded engine.

Key setup and changes: the [server README](https://github.com/Joeychez23/Chess/blob/main/server/README.md#auth), the [data service README](https://github.com/Joeychez23/Chess/blob/main/data-service/README.md) and [SECURITY.md](https://github.com/Joeychez23/Chess/blob/main/SECURITY.md).
