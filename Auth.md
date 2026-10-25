`Auth0 only runs on the server. The browser never sees an Auth0 token or the client secret. The code is `server/controllers/authController.js`, `server/utils/auth0.js` and `server/middleware/auth.js`; the client side is `client/src/js/auth/index.js`.

## Routes

| Route | What it does |
| --- | --- |
| `GET /api/auth/login` | Redirects to the Auth0 login page. `?returnTo=/play/:gameId` is saved in a cookie for the callback (only paths on this site) |
| `GET /api/auth/callback` | Auth0 redirects back here. Trades the code for the user, looks them up through the Management API (`getAuth0User()`), starts the session, and goes to `returnTo` or Home |
| `POST /api/auth/refresh` | Re-ups the session: a valid refresh token gets a new access and refresh token |
| `GET /api/auth/resume` | Where `/play/:gameId` sends a signed-out player (the page can't see the refresh token). A valid refresh token re-ups the session and goes back to `?returnTo=`; otherwise it logs in first |
| `GET /api/auth/logout` | Clears the session and logs out of Auth0 |
| `GET /api/user` | The signed-in user, or `401` |

## Sessions

The session is two JWTs in httpOnly cookies, signed with `JWT_SECRET`:

- **Access token:** 15 minutes, checked on every request. Checking it is a signature check on the server, so pages don't wait on Auth0.
- **Refresh token:** 7 days, only sent to `/api/auth`.

When `/api/user` or a chess route answers `401`, the client calls `/api/auth/refresh` once and retries. Socket.IO reads the same access-token cookie during its handshake; if it's expired, the client re-ups the session once and reconnects.

With `NODE_ENV=production` (set by `deploy/chess.service`) the cookies are HTTPS-only, so logging in on the server only works through `https://`.

## Who the player is

- **Signed in:** the player id is the Auth0 user id without the `auth0|` prefix. The server always reads it from the session cookie and ignores any player ids the client sends.
- **Guests:** no session. A guest can only play an AI game whose `game_id` equals their player id, which is how the client sets up each guest (the id is saved in localStorage). Guests aren't added to `user_db` and can't open sockets.
- **The AI:** `CHESS_AI`. Nobody can move for it; its moves only come from `/ai-move`.

`requireAuth` turns away anyone not signed in. `optionalAuth` lets guests through with `req.user = null`, but answers `401` for an expired token so the client re-ups the session.

A request for a game you're not in gets `401` when signed out (the client refreshes once and retries, in case the token expired mid game) or `403` when signed in.

## Names

Friend games show each player's `screenname` from their Auth0 `user_metadata`. It isn't unique, and players are found by email for invites. Unique usernames are on the [[Roadmap]].

## Auth0 settings

Add the callback url (`/api/auth/callback`) to **Allowed Callback URLs** and the site url to **Allowed Logout URLs**, for both localhost and the live domain. Both fields take comma-separated lists.
`