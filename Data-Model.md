Two DynamoDB tables in **us-west-2**, made by Terraform (`terraform/modules/dynamodb`), at 5 reads and 5 writes a second, with `prevent_destroy` and point-in-time recovery. Only the data service reads or writes them (`data-service/dynamoDB.js`), through a VPC endpoint. Lists and objects are JSON strings.

## `chess_db`: one item per game

Key `game_id`; TTL on `expireAt`.

| Attribute | What it holds |
| --- | --- |
| `state` | `PENDING` (an invite), `OPEN` or `CLOSED` |
| `game_board`, `moves`, `prev_move` | The FEN, the SAN moves, and the last `[from, to]` |
| `w_knight`, `b_knight`, `w_piece`, `b_piece` | Where each piece is and which way it faces |
| `white_player_id`, `black_player_id` | Auth0 id without `auth0|`, `CHESS_AI`, or a guest's game id |
| `ai_level` | AI games: 1–8 |
| `start_params` | `{ color, fen }`, reused by Restart and Rematch |
| `white_name`, `black_name`, `inviter_id` | Friend games |
| `winner`, `reason` | Once closed |
| `draw_offer_player_id` | The player with a standing draw offer. A move or the game closing removes it |
| `draw_offered_w`, `draw_offered_b` | That color used its draw offer this move. A move or the game closing removes them |
| `ratings` | Rated games: `{ w, b: { before, after }, at }` |
| `rematch_*` | The rematch handshake |
| `expireAt` | 25 days after the last move. Removed when a signed-in player's game ends, so those are kept. Delete my data puts it back on that player's finished AI games |

## `user_db`: one item per signed-in player

Key `user_id`. Made at the player's first login.

| Attribute | What it holds |
| --- | --- |
| `requested_games`, `open_games`, `closed_games` | Game id lists: invite → requested → open → closed |
| `settings` | Default start settings |
| `rating`, `rated_games` | Elo (from 1500) |
| `username` | Also held by a `username#<lowercase>` item, so names are unique in any capitals. Those items are also in the `username-search` index (`search_group`, `search_name`) for player search, which holds the name but not its owner |
| `sid` | The session id; cleared on logout |

## Writes that could race

Each is conditional, so two at once can't both land: moves (on the board they were played on), closing a game, accepting or declining, rematch presses, game list saves (retry on change), username claims (one transaction), ratings (on `rated_games`) and `sid`.

## Permissions

Only the data service's role, `EC2_Chess_DataService`, may use the tables. It's allowed `GetItem`, `PutItem`, `UpdateItem`, `BatchGetItem` and `DeleteItem` on the two tables, and only through its VPC endpoint. A new kind of call needs adding in `terraform/modules/data_service`.
