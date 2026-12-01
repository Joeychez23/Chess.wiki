The chess server (`server/`) serves the pages and the JSON API on one port. Routes are mounted in `server/routes/api/index.js`: `/api/auth`, `/api/user`, `/api/chess` (with `/api/chess/cards`), `/api/admin`, `/api/notify`, and `/api/health` and `/api/client-errors`. An unknown `/api` route answers `404`. The client calls the game routes from `client/src/js/gameplay/validate/index.js`. The full body fields are in the [server README](https://github.com/Joeychez23/Chess/blob/main/server/README.md#chess-api).

## Rules for every route

- **Answers:** `{ status, ..., message }`. The HTTP status is the real one: `400` bad input, `401` signed out, `403` not allowed, `404` not found, `409` conflict, not your turn or game over, `422` illegal move, `429` too many requests (with `Retry-After`), `503` "Try again in a moment" when the data service is down.
- **Who is asking** comes from the session cookies, never from an id in the body. "Signed in" below means `requireAuth`; "optional" means a signed-in player or a guest with the `guest_game` cookie for that game. See [[Auth]].
- **Writes from other sites are refused.** A `POST`, `PUT`, `PATCH` or `DELETE` to `/api` needs our own page's `Origin` (and `Sec-Fetch-Site: same-origin` when sent), or it gets `403` (`middleware/csrf.js`). The one exception is `/api/notify/unsubscribe`.
- **Limits** are in memory per server process (`middleware/rateLimit.js`): new games, AI moves, analysis, card actions, logins, signups, password resets, player search, profiles, friends, settings, reports, push and account deletes each have their own.

## `/api/chess`: games (`routes/api/chessRoutes.js`)

| Route | Auth | What it does |
| --- | --- | --- |
| `POST /game` | optional | New AI game (`start_color`, `ai_level`, `start_fen`, `replace_current`). One open game at a time: `409` unless `replace_current`. New game limits apply |
| `GET /game/:gameId` | optional | The board, your color, the opponent, `ai_level`, `start_params`, the facing lists, the opening and the result |
| `PUT /game/:gameId` | optional | Your move `{ move: [from, to], promotion }` |
| `POST /game/:gameId/ai-move` | optional | AI games: the server picks and saves the AI's move. Repeating it returns the saved move |
| `POST /game/:gameId/analysis` | optional | AI games and finished games: the engine's best move and evaluation of the saved board (Hint and the evaluation bar). `403` in a friend game that is going |
| `POST /game/:gameId/takeback` | optional | AI games: takes back your last move and the AI's reply. Friend games: asks the opponent, or accepts their request |
| `POST /game/:gameId/takeback/decline` | signed in | Friend games: turns down a takeback request |
| `POST /game/:gameId/draw` | optional | Offers a draw (one per player per move) or accepts the opponent's. In AI games the engine answers |
| `POST /game/:gameId/draw/decline` | signed in | Friend games: turns down a draw offer |
| `POST /game/:gameId/forfeit` | optional | Closes the game, the other side wins. Also ends a card game |
| `POST /game/:gameId/restart` | optional | AI games: forfeits if open, then a new game with the same settings |
| `GET /game/:gameId/pgn` | optional | The game as a PGN file (the game menu's Download PGN) |
| `GET /game/:gameId/ratings` | signed in | Both players' ratings, and this game's rating change once it is over |
| `GET /levels` | none | The 27 AI levels with their bot names, bios, avatars and lines |
| `GET /user/:userId` | signed in | Home: open games, invites, the open AI and friend game ids |

### Friend games

| Route | Auth | What it does |
| --- | --- | --- |
| `POST /invite` | signed in | Invite a friend by username (`opponent_username`, `start_color`, `start_fen`, `replace_current`) |
| `POST /game/:gameId/accept` | signed in | Accept an invite: `PENDING` to `OPEN` |
| `POST /game/:gameId/decline` | signed in | The invited player declines, or the inviter cancels. The pending game is deleted |
| `POST /challenge` | signed in | Make a challenge link: a pending game with the other seat empty |
| `GET /game/:gameId/challenge` | signed in | What the join screen shows |
| `POST /game/:gameId/join` | signed in | Take a challenge link's empty seat. Only one player wins it |
| `POST /game/:gameId/rematch` | signed in | Rematch: a new game when both players press within a minute |
| `POST /game/:gameId/rematch/cancel` | signed in | Take your rematch request back |
| `GET /game/:gameId/watch` | signed in | Spectate a friend game from White's side, names only. `403` when it cannot be watched |
| `GET /live` | signed in | The friend games being played that can be watched, newest move first |
| `GET /game/:gameId/chat` | signed in | The game's messages and both players' chat settings. `403` while chat is off. Messages are sent over the socket (see [[Socket-IO]]) |
| `POST /game/:gameId/report` | signed in | Report the other player or one of their messages (`block: true` also blocks them). `429` past 5 reports in 10 minutes |
| `POST /game/:gameId/block` | signed in | Block the other player of a friend game |

## `/api/chess/cards`: Chess Cards (`routes/api/cardsRoutes.js`)

| Route | Auth | What it does |
| --- | --- | --- |
| `POST /api/chess/cards` | optional | New card game against Card Guy (`ai_level`, `start_color`, `replace_current`). One open AI or card game at a time |
| `GET /api/chess/cards/card-guy` | none | The bot's name |
| `GET /api/chess/cards/:gameId` | optional | The game as this player may see it, their legal actions, and whether Card Guy owes one |
| `POST /api/chess/cards/:gameId/action` | optional | Plays one of the player's legal actions. `409` when it is not legal or another save landed first |
| `POST /api/chess/cards/:gameId/card-guy` | optional | Card Guy plays the one action it owes |

See [[Chess-Cards]]. The game routes above answer `409` for a card game and point at these.

## `/api/auth` (`routes/api/authRoutes.js`)

| Route | What it does |
| --- | --- |
| `POST /login` | `{ email, password, returnTo }`: signs in and sets the session cookies |
| `GET /login` | Redirects to `/login` for old links, keeping `?returnTo=` |
| `POST /signup` | `{ email, password, screenname, first_name, last_name, returnTo }`: makes the account, signs in, claims the username |
| `POST /forgot` | `{ email }`: Auth0 emails a reset link. The answer is the same with or without an account |
| `POST /refresh` | New tokens from the refresh cookie |
| `GET /resume` | Where a signed-out page goes: re-ups the session and returns to `?returnTo=`, or goes to `/login` |
| `POST /logout` | Ends the session on every device and clears the cookies |

## `/api/user` (`routes/api/userRoutes.js`, all signed in)

| Route | What it does |
| --- | --- |
| `GET /` | You and your username, or `401` |
| `DELETE /` | Delete my account: the Auth0 login, your games, your username and your row |
| `PUT /settings` | Default start settings (`ai_level`, `ai_color`, `friend_color`) |
| `PUT /settings/status-display` | Card games: `"effects"` or `"badges"` |
| `PUT /settings/chat` | `"on"`, `"quick"` (quick messages only) or `"off"` |
| `PUT /settings/notify` | Any of the six switches `email_turn`, `email_invite`, `email_deadline`, `push_turn`, `push_invite`, `push_deadline` |
| `PUT /settings/language` | `"en"` or `"es"`: what emails and push are written in |
| `PUT /username` | Claim or change your username. `409` when it is taken |
| `GET /search?q=` | Up to 10 usernames starting with `q`, names only |
| `GET /profile/:username` | A player's rating, record, recent games and rating history. `404` when nobody has the name |
| `GET /leaderboard` | The 50 highest rated players with 10 or more rated games |
| `GET /friends` | Friends (with who is online) and requests, names only |
| `POST /friends/request`, `/accept`, `/decline`, `/cancel`, `/remove`, `/block`, `/unblock` | `{ username }`: saved on both players' rows and pushed to both |

See [[Social]] for what these do in the game.

## `/api/notify` (`routes/api/notifyRoutes.js`)

| Route | Auth | What it does |
| --- | --- | --- |
| `GET /key` | signed in | The web push public key, `null` while push is off |
| `POST /push` | signed in | Saves this device's push subscription (`endpoint`, `keys`). `400` for a push service not on the allow list |
| `POST /push/remove` | signed in | Removes it |
| `POST /push/check` | signed in | `{ saved }`: whether this device is saved |
| `POST /unsubscribe` | none | An email's unsubscribe link: turns the three email switches off. The signed token is the proof |

## Other

| Route | What it does |
| --- | --- |
| `GET /api/admin/reports` | The newest 100 chat reports, names only. `403` unless the player is an admin set in the server's environment |
| `GET /api/health` | Uptime check: `200`, or `503` when the data service or the engine cannot be reached. Never says why |
| `POST /api/client-errors` | The browser's error reports, kept as one log line each. `204` |

## Pages (`routes/pageRoutes.js`)

The server picks the HTML file for each URL and sends signed-out players through `/api/auth/resume` first.

| URL | Page |
| --- | --- |
| `/` | Home (signed in), the guest page, or `/settings` when there is no username yet |
| `/play`, `/play/:gameId` | A guest game, or a signed-in player's game. A challenge link opens the join screen |
| `/replay/:gameId` | A finished game, step by step |
| `/watch/:gameId`, `/live` | Spectating, and the list of games to watch |
| `/settings`, `/u/:username`, `/leaderboard` | Settings, a profile, the leaderboard |
| `/reports` | Chat reports, for admins |
| `/login`, `/signup`, `/privacy`, `/terms`, `/unsubscribe` | Signed-out pages |

## Result fields

| Field | Values |
| --- | --- |
| `state` | `PENDING`, `OPEN` or `CLOSED` |
| `winner` | `w`, `b`, `draw` or `null` |
| `reason` | `checkmate`, `stalemate`, `insufficient material`, `fifty-move rule`, `threefold repetition`, `forfeit`, `agreement`, `timeout` or `null` |

## Behind these routes

Each write is one checked action on the data service (`/games/...`, `/users/...`, `/reports`, `/session/...`), signed by the chess server. See [[Auth]] and [[Data-Model]].
