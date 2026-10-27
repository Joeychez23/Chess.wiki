Game routes are under `/api/chess` (`server/controllers/chessController.js`). The client calls them from `client/src/js/gameplay/validate/index.js`. The full table, with every body field, is in the [README → Chess API](https://github.com/Joeychez23/Chess#chess-api).

Responses are `{ status, ..., message }`. A refused move or a missing game is HTTP 200 with `status: 500`, so check the body. Not your game: `401` signed out, `403` signed in. Too many new games: `429`.

| Route | What it does |
| --- | --- |
| `GET /game/:gameId` | The board, your color, the opponent, `ai_level`, `start_params`, the facing lists and the result |
| `POST /game` | New AI game (`start_color`, `ai_level`, `start_fen`). One open AI game per player: `409` unless `replace_current` |
| `PUT /game/:gameId` | Your move `{ move: [from, to], promotion }` |
| `POST /game/:gameId/ai-move` | The AI's move, picked and saved by the server |
| `POST /game/:gameId/restart` | AI games: forfeit if open, then a new game with the same settings |
| `POST /game/:gameId/forfeit` | Friend games: the other side wins |
| `POST /game/:gameId/rematch` | Finished friend games: both press within a minute |
| `POST /invite` | Invite a friend by email (`start_color`, `start_fen`). One open friend game: `409` unless `replace_current` |
| `POST /game/:gameId/accept`, `/decline` | Answer (or cancel) a `PENDING` invite |
| `GET /user/:userId` | Your Home: open games, invites, settings, rating, games finished |
| `GET /game/:gameId/ratings` | Both players' ratings for the game menu |
| `GET /levels` | The 8 AI levels and their Elo |

Signed-in player routes (`/api/user`): `GET` (you and your username), `PUT /settings`, `PUT /username` (`409` when it's taken), and `DELETE` (Delete my data).

## Result fields

| Field | Values |
| --- | --- |
| `state` | `PENDING`, `OPEN` or `CLOSED` |
| `winner` | `w`, `b`, `draw` or `null` |
| `reason` | `checkmate`, `stalemate`, `insufficient material`, `fifty-move rule`, `threefold repetition`, `forfeit` or `null` |

Behind these routes, each write is one checked action on the data service (`/games/...`, `/users/me/...`, `/session/...`), signed by the chess server. See the [README → Data service](https://github.com/Joeychez23/Chess#data-service).
