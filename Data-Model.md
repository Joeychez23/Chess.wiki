`Two DynamoDB tables in us-east-1, both made with Terraform (`terraform/modules/dynamodb`), provisioned at 5 reads and 5 writes a second, and protected with `prevent_destroy`. Every read and write is in `server/dynamoDB.js`.

Lists and objects are stored as JSON strings (type `S`) and parsed by the server.

## `chess_db`: one item per game

Key: `game_id` (a BSON ObjectId string). TTL attribute: `expireAt`.

| Attribute | Type | What it holds |
| --- | --- | --- |
| `game_id` | S | The game's id. A guest's game id is also their player id |
| `state` | S | `PENDING`, `OPEN` or `CLOSED` (`state` is a reserved word in DynamoDB, so update expressions call it `#state`) |
| `game_board` | S | The board as a FEN |
| `moves` | S (JSON) | Every move so far, in SAN (`["e4", "e5", "Nf3"]`) |
| `prev_move` | S (JSON) | The last move as `[from, to]`, which the opponent's client animates |
| `w_knight`, `b_knight` | S (JSON) | One `{ from, to }` per knight: where it is (`to`) and where it last came from, so it faces the right way. A captured knight becomes `{ from: null, to: null }`; a promotion to a knight adds an entry |
| `w_piece`, `b_piece` | S (JSON) | The same for kings, queens, bishops and rooks: where each is and where it last moved up or down from (a sideways move keeps its `from`) |
| `white_player_id`, `black_player_id` | S | Player ids: the Auth0 user id without `auth0|`, `CHESS_AI`, or a guest's game id |
| `ai_level` | N | AI games only: the AI's level (1–8) |
| `start_params` | S (JSON) | `{ color: "random" \| "w" \| "b" }`, what Restart and Rematch reuse |
| `white_name`, `black_name` | S | Friend games: the players' Auth0 `screenname`s |
| `inviter_id` | S | Friend games: who sent the invite (their pick is `start_params.color`) |
| `winner` | S | `w`, `b` or `draw`, once closed |
| `reason` | S | `checkmate`, `stalemate`, `insufficient material`, `fifty-move rule` or `forfeit` |
| `rematch_player_id`, `rematch_expires` | S, N | The first Rematch press and when it runs out (epoch ms) |
| `rematch_game_id` | S | The rematch's new game id, saved by whoever claims it, so only one rematch starts |
| `expireAt` | N | When TTL deletes the game: 25 days after the last move (epoch seconds) |

### Writes that use conditions

- **A move** is saved only if `game_board` still equals the board it was played on, so two moves at once can't both land (`updateGame()`).
- **Closing** only works once (`closeGame()`), so a forfeit and a checkmate at the same moment can't both win.
- **Accepting and declining** only work while the game is `PENDING` (`acceptInvite()`, `deleteInvite()`).
- **Rematch** presses are claimed with conditions on `rematch_player_id`, `rematch_expires` and `rematch_game_id` (`requestRematch()`, `acceptRematch()`).

### How long games are kept

- Every move pushes `expireAt` back 25 days, so only abandoned games expire.
- Accepting an invite restarts the 25 days.
- A finished **friend** game has `expireAt` removed, so it's kept forever.
- A finished **AI** game keeps it and is deleted 25 days after its last move.

## `user_db`: one item per signed-in player

Key: `user_id` (the Auth0 user id without `auth0|`). Guests and `CHESS_AI` never get a row. A row is made the first time a player is in a game.

| Attribute | Type | What it holds |
| --- | --- | --- |
| `user_id` | S | The player id |
| `requested_games` | S (JSON) | Pending invites, sent and received |
| `open_games` | S (JSON) | Games in progress, newest last |
| `closed_games` | S (JSON) | Finished games. Saved but not shown anywhere yet |

A game id moves between the lists as the game goes on:

```
invite sent ──> requested_games ──accept──> open_games ──game ends──> closed_games
                      │
                      └──decline / cancel──> removed (the game is deleted)
```

AI games go straight into `open_games`. When Home loads, ids of games TTL has already deleted are dropped from `open_games` and `requested_games` (`pruneOpenGames()`, `pruneInvites()`), with a condition so a game added at the same moment isn't lost.

## Permissions

The server's IAM role (`EC2_Chess_DynamoDB`, in `terraform/modules/server/main.tf`) is allowed `GetItem`, `PutItem`, `UpdateItem`, `BatchGetItem` and `DeleteItem` (for declined and cancelled invites) on the two tables, and nothing else. A feature that needs `Query` or an index has to add it there.
`