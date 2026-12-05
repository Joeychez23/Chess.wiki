Friend games can run on a chess clock, and the Play online box on Home pairs you with a stranger near your rating. Both use the same clocks.

## Clocks

Five time controls: 1+0, 3+2, 5+0, 10+0 and 15+10 (minutes each, plus seconds added per move). They are the `TIME_CONTROLS` list in `server/utils/games.js`.

- **Picking one:** the Clock list on Home's Play a friend form, for an invite or a challenge link. A rematch keeps it. A timed game has no takebacks and no days per move.
- **The server owns the clocks.** Each move is saved with the clocks in the same conditional write. A game ends on time when a late move arrives, when any read of the game finds a flag down, or when a per-game timer (`server/utils/clockTimers.js`) fires because nobody moved.
- **Lag:** the server measures each mover's network round trip and gives back up to 500 ms of it (`LAG_CAP_MS`).
- **On screen:** both clocks sit over the board and on the watch page, with tenths and a beep under ten seconds (`gameplay/clock/`). Timed games show each player's name and rating by their clock. Home, invites and the join page show the time control.

## Play online

Home's Play online box has the five clocks as buttons. Pressing one starts a search with a timer and Cancel. When a game is found both players go to it.

- **The queue** is in the chess server's memory, one per clock (`server/utils/matchmaking.js`). It runs over the socket (`server/utils/seeks.js`): the client emits `seek` and `cancel-seek`, the server sends `matched` and `seek-ended`. See [[Socket.IO|Socket-IO]].
- **Pairing** runs once a second. Players are paired within 100 rating points, and the window grows by 50 for every 5 seconds waited. A blocked pair never matches. The same two players are not paired twice in a row until both have waited 20 seconds.
- **One seek per player.** A seek dies with its socket, and Home seeks again when the socket reconnects.
- **The game** is made by the data service through a server-only route, `POST /games/match`, and gives each player the color they did not have last. It is a friend game marked online, so it takes the friend game slot and uses the clocks, ratings, chat, spectators and rematch as they are.
- **Open game:** if you already have a game against a person, the first press says it will be forfeited and the second press forfeits it and starts the search. The forfeit happens when the search starts, so cancelling does not bring it back. The `seek` event takes `{ replace: true }` for this; without it the server answers 409 while a game is open.
- **Aborting:** each side has 30 seconds for its first move (`ABORT_MS`). After that the game is aborted with no record and no rating change. It shows as "Game aborted" on the board and "Aborted" on Home and the profile.

Open follow-ups are #561 to #566 (clocks) and #575 to #583 (matchmaking) on the [[Roadmap]]. The routes are in [[Chess API|Chess-API]] and the stored fields in [[Data Model|Data-Model]].
