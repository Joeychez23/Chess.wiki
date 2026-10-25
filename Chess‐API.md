`All game routes are under `/api/chess` (`server/routes/api/chessRoutes.js`, `server/controllers/chessController.js`). The client calls them from `client/src/js/gameplay/validate/index.js`.

Responses keep the old chess lambda's body, `{ status, ..., message }`. A refused move or a missing game still comes back as HTTP 200 with `status: 500` in the body, so the client checks the body's `status`, not the HTTP code. See [[Auth]] for who the player is and the `401` / `403` rules.

## Games

| Route | Body | What it does |
| --- | --- | --- |
| `GET /api/chess/game/:gameId` | | The board, your color, whether the opponent is the AI, the AI's level (`ai_level`), the start settings (`start_params`), the friend's name (`opponent_name`), `moves`, `prev_move`, the facing lists, and the result fields |
| `POST /api/chess/game` | `{ game_id, start_color, ai_level, replace_current }` | New game vs. the AI. `ai_level` is 1–8 (anything else gets the default, 3). `start_color` is your color: `random` (the default), `w` or `b`, and the server picks the sides. Leave out `game_id` to generate one |
| | `{ game_id, player_id_1, player_id_2, ai_level }` | The older form, without `start_color`: one side must be `CHESS_AI`, the other side is always you, and `player_id_1` plays white |
| `PUT /api/chess/game/:gameId` | `{ move: [from, to], promotion }` | Your move. Checked against the stored board and saved. Closes the game on checkmate or a draw. Refused while the game is `PENDING`, once it's closed, and if the board changed first (two moves at once) |
| `POST /api/chess/game/:gameId/ai-move` | | AI games, on the AI's turn. The server picks the AI's move at the game's level, saves it, and returns the game with `ai_move: { from, to, promotion }`. Once the AI has moved, it returns that saved move instead of a new one |
| `POST /api/chess/game/:gameId/restart` | | AI games. Forfeits the game if it's still going, then starts a new game with a new id and the same start settings (level and color; Random draws again). A guest's one game is overwritten instead |
| `GET /api/chess/levels` | | `{ levels: [{ level, elo }], default_level }` for the level dropdowns |

Rules for `POST /api/chess/game`:

- A guest's existing `game_id` is overwritten with a new board (their New game). The level is kept unless `ai_level` is sent.
- Signed-in players can't overwrite a game here; they use `/restart`. Friend games can't be restarted.
- A signed-in player has one AI game open at a time. While one is open this answers `{ status: 409, game_id }` with the open game, unless `replace_current: true` forfeits it first.

## Friend games

| Route | Body | What it does |
| --- | --- | --- |
| `POST /api/chess/invite` | `{ game_id, opponent_email, start_color, replace_current }` | Signed in only. Finds the friend's Auth0 account by email (`getAuth0User()`) and creates a `PENDING` game with both screennames (`white_name`, `black_name`), `inviter_id` and `start_params`. The sides are drawn now so the invite can show them. Your previous sent invite is deleted. Refused for your own email and for a friend who already invited you |
| `POST /api/chess/game/:gameId/accept` | `{ replace_current }` | The invited player. `PENDING` → `OPEN`; the game moves from both players' `requested_games` to `open_games`, and your own sent invite is cancelled. Refused if the inviter is in another friend game by then (the invite is deleted) |
| `POST /api/chess/game/:gameId/decline` | | Either player of a `PENDING` game: the invited player declines, or the inviter cancels. The game is deleted and dropped from both players' `requested_games` |
| `POST /api/chess/game/:gameId/forfeit` | | Signed in, friend games. Closes the game and the other side wins. Emits `game-over` |
| `POST /api/chess/game/:gameId/rematch` | | Signed in, finished friend games. The first press waits 1 minute (`{ waiting, expires_in }`). If the other player presses in time, a new game starts with the same start settings (`{ new_game_id }`; the inviter keeps their color pick, Random draws again), both players' sent invites are cancelled, and `rematch` is emitted. `{ status: 409 }` if either player is in another friend game |

A signed-in player has one friend game open at a time (plus one AI game). `/invite` and `/accept` answer `{ status: 409, game_id }` while one is open, unless `replace_current: true` forfeits it (your friend wins).

## Home

| Route | What it does |
| --- | --- |
| `GET /api/chess/user/:userId` | Signed in only, your own id. Returns `ai_game_id` and `friend_game_id` (your open games, or `null`), `open_game_list` (`[{ game_id, ai, ai_level, opponent_name, player_color, start_params }]`, newest last), `sent_invite` (`{ game_id, name, player_color, start_params }` or `null`) and `received_invites` (same shape; `player_color` is yours). Ids of games the TTL already deleted are pruned first |

## Result fields

Every game response has:

| Field | Values |
| --- | --- |
| `state` | `PENDING` (an invite nobody has answered), `OPEN` or `CLOSED` |
| `winner` | `w`, `b`, `draw`, or `null` while open |
| `reason` | `checkmate`, `stalemate`, `insufficient material`, `fifty-move rule`, `forfeit`, or `null` |

The server checks the board after every move (`gameResult()` in `server/utils/validate.js`). Threefold repetition isn't detected yet ([#5](https://github.com/Joeychez23/Chess/issues/5)).

## Start settings

Every game saves `start_params` as JSON, `{ color: "random" | "w" | "b" }`: the player's pick in an AI game, the inviter's in a friend game. Restart and Rematch start the next game with them, and games from before `start_params` count as Random.
`