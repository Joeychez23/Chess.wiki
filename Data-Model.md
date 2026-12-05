Four DynamoDB tables in the region set by `DYNAMODB_REGION` (`us-west-2` by default), made by Terraform (`terraform/modules/dynamodb`): `chess_db`, `user_db`, `report_db` and `puzzle_db`. All four are on-demand (pay per request) with point-in-time recovery. `chess_db`, `user_db` and `puzzle_db` have `prevent_destroy`. Only the data service reads and writes them (`data-service/db/`, one file per concern, all through `db/index.js`).

## `chess_db`: one item per game

Key `game_id` (string). TTL on `expireAt`. Two indexes:

- **`live-games`:** `live` (always `"friend"`) and `live_at` (the last move, epoch seconds). Only watchable friend games that are going have them. It projects `white_name`, `black_name`, `game_board`, `move_deadline`, `turn_started_at`, `white_ms`, `black_ms` and `abort_at`, never a player id. The extra fields let the list leave out a game that has already run out of time. Spectating reads it. Changing the projection rebuilds the index, so `terraform apply` has to finish, with the index `ACTIVE`, before the data service is deployed, and the live list is unavailable meanwhile.
- **`due-games`:** `due` (always `"friend"`) and `warn_at` (when the deadline warning is due). Only open friend games with a move deadline whose warning has not gone out. Keys only. The data service claims the due ones for the notification warnings.

| Attribute | What it holds |
| --- | --- |
| `state` | `PENDING` (an invite), `OPEN` or `CLOSED` |
| `game_board`, `moves`, `prev_move` | The FEN, the SAN moves, and the last `[from, to]` |
| `w_knight`, `b_knight`, `w_piece`, `b_piece` | Where each piece is and which way it faces (for the 3D board and 2D sprites) |
| `white_player_id`, `black_player_id` | Auth0 id without `auth0|`, `CHESS_AI`, a guest's game id, or an open seat on a challenge link |
| `ai_level` | AI games and card games: 600 to 3200 (games from before 27 levels held 1 to 8 and are mapped on read) |
| `start_params` | JSON `{ color, fen, takebacks, days_per_move, spectators, time_control }` (only the ones that are not the default), reused by Restart and Rematch |
| `white_name`, `black_name`, `inviter_id`, `challenge` | Friend games and challenge links |
| `white_ms`, `black_ms`, `turn_started_at` | Timed games: each side's time left in milliseconds, and when the side to move started (epoch ms). Both clocks sit full and stopped until the first move. A move saves them in the same conditional write, and the game closing removes `turn_started_at` |
| `online`, `abort_at` | Play online games: `online` is `true`. `abort_at` is when the game is aborted if a side has not moved (30 seconds from the start, and again after White's first move). A second move or the game closing removes it |
| `review` | A finished game's review as JSON, saved once (see [[Analysis-and-Review]]) |
| `created_at` | ISO time, the PGN's `Date` |
| `opening` | `{ eco, name }`, the latest named position reached |
| `move_deadline` | Friend games with `days_per_move`: when the next move is due. A passed deadline closes the game as `timeout` |
| `winner`, `reason`, `ended_at` | Once closed (`ended_at` in epoch seconds). An aborted game is `draw` with the reason `abort` |
| `draw_offer_player_id`, `draw_offered_w`, `draw_offered_b` | A standing draw offer, and which colors used theirs this move. A move or the game closing removes them |
| `takeback_player_id`, `takeback_move` | A standing takeback request |
| `rematch_player_id`, `rematch_expires`, `rematch_game_id` | The rematch handshake |
| `chat` | Friend games: JSON `[{ c, t, m }]` (color, epoch ms, text), the newest messages only |
| `ratings` | Rated games: `{ w, b: { before, after }, at }` |
| `mode`, `cards_state`, `cards_version` | Chess Cards games: `mode` is `"cards"`, `cards_state` the cards engine's state as JSON, `cards_version` goes up on every save so two saves cannot both land |
| `live`, `live_at`, `due`, `warn_at` | The index keys above |

The same table also holds the opening explorer's cache: one item per database and position, with the key `explorer-<sha256>`, the Lichess answer as JSON in `explorer`, and an `expireAt` 30 days after it was saved. Reading a game by such an id answers `404`.
| `expireAt` | 25 days after the last move. Removed when a signed-in player's game ends, so those are kept. Delete my account puts it back on that player's finished AI games |

## `user_db`: one item per signed-in player

Key `user_id` (the Auth0 id without `auth0|`). Made at the player's first login. Two indexes:

- **`username-search`:** `search_group` (always `"all"`) and `search_name` (the lowercase name). Only the `username#<name>` items have them. It projects the name, not the owner, so a search cannot return an id.
- **`rating-board`:** `board` (always `"rating"`) and `rating`. Only rows with 10 or more rated games. It projects `username` and `rated_games`. The leaderboard reads it.

| Attribute | What it holds |
| --- | --- |
| `requested_games`, `open_games`, `closed_games` | Game id lists (JSON): invite, then open, then closed |
| `settings` | JSON: `ai_level`, `ai_color`, `friend_color`, `status_display`, `chat`, `language`, `theme`, and the six `email_*` and `push_*` switches |
| `last_ai_color`, `last_friend_color` | The last color played, for Alternate |
| `rating`, `rated_games`, `board` | Elo (from 1500), and the leaderboard key |
| `puzzle_rating`, `puzzle_rd`, `puzzle_vol`, `puzzle_attempts`, `puzzle_open` | The player's Glicko-2 puzzle rating (from 1500), its deviation and volatility, how many puzzles count, and the id of the puzzle being solved |
| `friend_wins`, `friend_losses`, `friend_draws`, `ai_wins`, `ai_losses`, `ai_draws` | The record. A finished game both sides moved in adds 1. Card games do not count |
| `username` | Also held by a `username#<lowercase>` item in the same table (with `owner_id`), so names are unique in any capitals |
| `friend_lists` | JSON `{ friends, sent, received, blocked }` of player ids |
| `push_subs` | This player's web push subscriptions, up to 5 devices, the oldest goes first |
| `sid` | The session id. Cleared on logout and on Delete my account |

## `report_db`: chat reports

Key `report_id`: `<game_id>#<reporter's color>#<message time or "player">`, so a player reports a message once. TTL on `expires_at`, 90 days after the report. Each item holds `created_at`, `reason` (`abuse`, `spam`, `cheating` or `other`), an optional `note`, `game_id`, the reporter and the reported (names and ids), `reported_color`, `message_at`, and `messages`, the chat around the report. The admin page lists the newest.

## `puzzle_db`: the puzzles

Key `pk` and `sk`, both strings, with no index and no TTL. Three kinds of item: a puzzle (`p#<id>` / `p`, with its FEN, moves, rating, themes and Lichess link), a band pointer for picking a puzzle near a rating (`b#<band>` or `b#<band>#<theme>` / 8 hex characters), and a player's attempt (`u#<user_id>` / the puzzle id). The puzzles come from the Lichess puzzle database (CC0), loaded once by hand with `data-service/scripts/importPuzzles.js` after the Terraform apply that makes the table. Delete my account removes a player's attempts.

## Writes that could race

Each is conditional, so two at once cannot both land: moves (on the board they were played on), closing a game, accepting or declining, rematch presses, game list saves (retry on change), friend list saves (two rows in one transaction), username claims (one transaction), chat saves (only if `chat` is unchanged), card saves (on `cards_version`), ratings (on `rated_games`, and only if the game has no `ratings` yet, so a game is rated once), reviews (only if the game has none and is closed), and a puzzle result (only while that puzzle is the player's `puzzle_open`, so it counts once).

## Permissions

Only the data service's IAM role may use the tables, and only through its VPC gateway endpoint (the role's policy requires that endpoint). It may `GetItem`, `PutItem`, `UpdateItem`, `BatchGetItem` and `DeleteItem` on the tables, `Query` the four indexes and `puzzle_db`, and `Scan` `report_db` for the admin list. A new kind of call has to be added in `terraform/modules/data_service`. Restoring a table is in the [terraform README](https://github.com/Joeychez23/Chess/blob/main/terraform/README.md).
