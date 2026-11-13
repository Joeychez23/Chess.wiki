`server/socket.js` runs Socket.IO on the same port as Express. Only signed-in players can connect: the handshake reads the same access-token cookie as the API. Guests only play the AI, so they never need a socket.

## Rooms

- **`game:<game_id>`:** the two players of a game. `join-game` only puts you in it if you're a player in that game, and a socket is in one game room at a time.
- **`player:<player_id>`:** every tab a player has open. Every socket joins its player's room when it connects.

The server sends events with `emitToGame()` and `emitToPlayer()`; it never sends anything to `CHESS_AI`.

## Events

| Event | Direction | Data | Meaning |
| --- | --- | --- | --- |
| `join-game` | client → server | `gameId`, answered with `{ status, message, state, winner, reason }` | Join the game's room. The result lets a reconnecting client see a forfeit or agreed draw it missed |
| `move` | server → game room | `{ game_id, player_id }` | A move was saved. The other client fetches the game and animates `prev_move`; a client skips its own moves |
| `game-over` | server → game room | `{ game_id, player_id, winner, reason }` | A player forfeited or accepted a draw. The opponent's board opens the menu with Rematch |
| `draw-offer` | server → game room | `{ game_id, player_id, state }` | A player offered a draw (`state: "offered"`, the opponent sees Accept / Decline) or declined one (`"declined"`) |
| `rematch` | server → game room | `{ game_id, new_game_id }` | Both players asked for a rematch. Both boards load the new game in place |
| `games` | server → player room | `{ game_id }` | An invite was sent, accepted, declined or cancelled, or a friend game moved, ended or rematched. Home redraws Play a friend, Invites and Your games |

## Client

`client/src/js/socket/index.js`:

- `joinGame(gameId, playerId, handlers)`: `renderCanvas()` calls it for friend games (and again when a rematch loads). The handlers are `move` → `checkOpponentMove()`, `gameOver` → `showGameOver()` and `rematch` → `loadRematch()`.
- `leaveGame()`: the game's Home and Settings links close the socket.
- `watchGames(handler)`: Home's own socket for `games`.

After a reconnect the client joins again and fetches the game once in case a move was missed. If the server turns the socket away because the access token expired, the client re-ups the session once and reconnects.

Moves themselves still go over HTTP (`PUT /api/chess/game/:gameId`), so they're saved even when the opponent isn't connected. The socket only tells the other side to fetch the game.
