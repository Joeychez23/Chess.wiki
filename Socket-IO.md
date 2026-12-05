`server/socket.js` runs Socket.IO on the same port as Express. The client side is `client/src/js/socket/index.js`. Only signed-in players connect: the handshake reads the access-token cookie (see [[Auth]]), so guests never have a socket. A handshake from another origin, or whose `Sec-Fetch-Site` is not `same-origin`, is refused.

The token is read only in the handshake. The server closes a socket when its access token runs out, and closes every socket a player has open on logout and on Delete my account. The client re-ups the session with `/api/auth/refresh` and connects again. After a logout the re-up fails and the socket stays closed.

## Rooms

- **`game:<game_id>`:** the two players of a game. A socket is in one game room at a time.
- **`watch:<game_id>`:** spectators. They hear the game room's events with `player_id` removed, never hear `player-left`, `player-back` or `chat`, and cannot send.
- **`player:<player_id>`:** every tab a player has open. Every socket joins its player's room on connect. Nothing is ever sent to `CHESS_AI`.

`emitToGame()` sends to the game room and the watch room. `emitToPlayer()` sends to a player room.

## Client to server

Each takes an acknowledgement callback and answers `{ status, message, ... }`.

| Event | Data | Meaning |
| --- | --- | --- |
| `join-game` | `gameId` | Joins the game's room if you are a player in it. The answer carries `state`, `winner`, `reason` and `watchers`, so a reconnecting client sees a forfeit or draw it missed. `403` not your game, `401` the token ran out, `429` too many joins |
| `watch-game` | `gameId` | Joins the watch room of a friend game that can be watched. `409` when you are a player in it, `403` when it cannot be watched. Answers the same fields as `join-game` |
| `chat` | `gameId, text` | Sends a chat message. The socket must be in the game's room. The text is cleaned (listed words starred, links to `[link]`, length cut) and flood limited, then saved through the data service. `403` while chat is off |
| `seek` | `timeControl, { replace }` | Play online: puts the player in the matchmaking queue for a clock (`{ initial, increment }`, one of 1+0, 3+2, 5+0, 10+0 or 15+10). Answers `400` for another clock, `401` when the token ran out, `409` with the open `game_id` while a friend game is open, `503` when it cannot be read. `replace: true` forfeits the open friend game first |
| `cancel-seek` | none | Takes this socket's search back |

`join-game`, `watch-game` and `seek` share a limit of 5 at once, then 1 every 2 seconds per socket.

The queue is in memory (`server/utils/matchmaking.js`, driven by `server/utils/seeks.js`). It pairs once a second, within 100 rating points and 50 more for every 5 seconds waited, never a blocked pair. A search ends when its socket closes, so Home sends it again after a reconnect.

## Server to client

| Event | Sent to | Data | Meaning |
| --- | --- | --- | --- |
| `move` | game and watch rooms | `{ game_id, player_id }` | A move was saved. The client loads the game and animates `prev_move`, and skips its own moves |
| `game-over` | game and watch rooms | `{ game_id, player_id, winner, reason }` | A forfeit, an accepted draw, a move deadline or a clock that ran out, or an aborted Play online game. A read that closes a game on time sends it too, even when the reader is turned away. The board opens the menu with Rematch |
| `draw-offer` | game and watch rooms | `{ game_id, player_id, state }` | `state` is `"offered"` or `"declined"` |
| `takeback` | game and watch rooms | `{ game_id, player_id, state, game_board? }` | `state` is `"requested"`, `"declined"` or `"accepted"`. An accepted one carries the earlier board |
| `rematch` | game and watch rooms | `{ game_id, new_game_id }` | Both players asked. Both boards load the new game |
| `chat` | game room only | `{ game_id, color, at, text }` | A saved message, to both players' tabs, the sender's too |
| `watchers` | game and watch rooms | `{ game_id, count }` | How many are watching, when one joins or leaves |
| `player-left` | game room | `{ game_id, player_id }` | A player's last tab left the game page. A player waiting on a rematch is told |
| `player-back` | game room | `{ game_id, player_id }` | They came back |
| `games` | player room | `{ game_id }` | An invite was sent, accepted, declined or cancelled, or a friend game moved, ended, started from a match or was rematched. Home redraws |
| `friends` | player room | `{}` | A friend request was sent or answered, or a friend changed or left. Home redraws |
| `matched` | player room | `{ game_id }` | Play online found an opponent. Both players go to the game |
| `seek-ended` | the searching socket | `{ reason }` | The search stopped: `replaced` (a newer search of the same player), `busy` (a player is already in a game) or `error` |
| `rtt` | the player's socket, in an open timed game | a callback | A ping every 10 seconds. The client answers at once, and the server gives a mover's measured lag back on the clock, up to half a second |

Built-in events used by the client: `connect_error` (the token ran out or the handshake was refused: re-up and reconnect) and `disconnect` (reason `io server disconnect` means the server closed it, so the client re-ups and reconnects; Socket.IO retries other drops itself).

## Client functions

- `joinGame(gameId, playerId, handlers)`: a friend game's socket. After a reconnect it joins again and loads the game once in case a move was missed. It reports `connectionLost`, `reconnected` and `connectionFailed`.
- `watchGame(...)`: the same for a spectator, using `watch-game`.
- `sendChat(...)`: emits `chat` with a timeout.
- `leaveGame()`: closes the game socket.
- `watchGames(handler)`: Home's own socket for `games`, `friends`, `matched` and `seek-ended`.
- `startSeek(timeControl, handlers, replace)` and `cancelSeek()`: Play online's search on that socket.

Card games, AI games, the analysis board, puzzles and replays do not use sockets. A card game is loaded and updated through `/api/chess/cards` (see [[Chess-API]]).
