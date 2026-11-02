Auth0 only runs on the chess server; the browser never sees an Auth0 token. Session tokens are signed only by the data service ([#252](https://github.com/Joeychez23/Chess/issues/252)).

## Signing in

1. The `/login` page posts the email and password to `POST /api/auth/login`. `GET /api/auth/login` only redirects to that page for old links, keeping `?returnTo=`.
2. The chess server trades them for Auth0's `id_token` with the password grant, which starts no Auth0 session, and finds the player (`getAuth0User`).
3. The data service checks the `id_token` against Auth0's saved keys (RS256, our tenant and app, at most 5 minutes old, used once), checks the user matches it, and signs the access and refresh tokens.
4. The chess server sets them as httpOnly cookies.

| Route | What it does |
| --- | --- |
| `POST /api/auth/refresh` | New tokens from the refresh cookie, while the session hasn't been ended |
| `GET /api/auth/resume` | Where a signed-out game page goes: re-ups the session and comes back, or logs in |
| `POST /api/auth/logout` | Ends the session on **every** device and clears our cookies |
| `GET /api/user` | The signed-in user and their username, or `401` |

## Tokens

- **Access token:** 15 minutes, checked on every request with the public key, so no call is needed.
- **Refresh token:** 7 days, only sent to `/api/auth`.
- **Guest token** (`guest_game` cookie): 365 days, signed only for the game the data service just made the guest.
- **Keys:** ES256. The data service has the private key; the chess server only has the public half, so it can check tokens but not make them. Only ES256 tokens from a known key are accepted.
- **Session id:** both session tokens carry the `sid` on the player's `user_db` row. Logout and Delete my data clear it, so refreshes fail everywhere. An access token already out lasts until it expires ([#277](https://github.com/Joeychez23/Chess/issues/277)).

When a route answers `401`, the client refreshes once and retries. Socket.IO checks the same access cookie.

## Who the player is

- **Signed in:** the Auth0 user id without `auth0|`, always from the token.
- **Guest:** their game id, only from the browser with that game's guest token. No `user_db` row, and no sockets.
- **The AI:** `CHESS_AI`. Its moves only come from `/ai-move`.

Key setup and changes: [README → Session keys](https://github.com/Joeychez23/Chess#session-keys-252) and [SECURITY.md](https://github.com/Joeychez23/Chess/blob/main/SECURITY.md#session-keys).
