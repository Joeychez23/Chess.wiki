Four tools look at positions: the analysis board, the engine on it, the opening explorer and game review. The pages that hold them are in [[Pages and Navigation|Pages-and-Navigation]].

## The analysis board

`/analysis` is open to anyone, signed out too. You move both sides freely on the 2D board with chess.js only: no move requests, no saving, no AI and no socket (`gameplay/freeboard/`).

- Back, Forward, the arrow keys and the move list step through the line. A new move from the middle replaces the moves after it.
- A FEN or PGN can be pasted into the Load FEN or PGN fold at the foot of the panel.
- A signed in player opens a finished game at any move from Replay's Analyze link, `/analysis/:gameId?ply=N`. A game still going opens its live board instead.
- The analysis board is 2D only; the 3D room on it is open as #568.

## The engine

Stockfish 19 runs in the visitor's own browser, so nothing is sent to the server. The unmodified files of the npm package `stockfish` 19.0.1 are served from `/engine/` with their license and run in a Web Worker that only swaps UCI text (`gameplay/engine/`). The panel shows:

- the score, as the biggest thing in the panel, and the evaluation bar
- the top three lines in SAN, each with its score. Clicking a line plays its first move
- a best-move arrow
- the depth, and Stop and Go

**Max depth** is a slider from 10 to 30 in steps of 1. The number updates while you drag and the search restarts when you let go. The meter sits in the slider's rail: a soft wash runs up to the thumb and a gold fill shows how far the search has got. The last pick is saved in the browser (`ENGINE_DEPTH`); the first visit starts at 20, and an old saved "No limit" loads as 30. While the engine is stopped, the next Go uses the pick. Checks on real phones and in Firefox and Safari are open as #620 and #621.

The multi-threaded build needs the page to be cross-origin isolated, which the server flag `ANALYSIS_ISOLATED=true` turns on. It is off by default and needs the `Cross-Origin-Resource-Policy` header on the CloudFront assets policy first. Without it the single-threaded build runs. Both builds stop at the Max depth picked. The `/licenses` page says what is served and where the source is ([[AI and Stockfish|AI-and-Stockfish]]).

## Opening explorer

A box at the foot of the move list panel on `/analysis` and `/replay/:gameId`. For the position on the board it lists the moves played from it on Lichess, each with its number of games and a white, draw and black bar, plus the opening's name. Two buttons pick the Lichess or the Masters database. On the analysis board a clicked move is played. On a replay only the game's own next move is a button, and it steps forward.

- The box asks only while it is open, 300 ms after the board stops on a position.
- The browser never calls Lichess. `GET /api/chess/explorer?fen=&db=` answers from memory (5,000 positions), then from a saved item, then from explorer.lichess.org (`server/utils/explorer.js`). It is open to signed out visitors and has its own rate limits.
- Lichess needs a token. Put a personal token with no scopes in `LICHESS_TOKEN` in `server/.env`; without it the route answers 503 and Lichess is never called.
- Lichess is asked one request at a time for the whole server, at least a second apart, with at most 10 waiting. After a 429 it is not asked for 60 seconds, after a refused token for 10 minutes, and after a timeout or a server error for 10 seconds.
- Answers are saved for 30 days as items in the games table through the data service's `GET` and `PUT /explorer/:key`. See [[Data Model|Data-Model]].

## Game review

A signed in player reviews a finished game from Home's Recent games, the game-over menu's Review button, or the replay page (`/replay/:gameId?review=1` starts it). The review shows on the 2D board; a replay opened for review comes up in 2D without changing the saved view.

- `POST /api/chess/game/:gameId/review` answers 202 with the progress while the review is made (the page asks again every 2 seconds), then 200 with the review.
- The server runs the engine it already uses for hints (depth 12) over every position, one position at a time for all reviews together, so AI games always keep an engine. The queue holds up to 20 games, one per player (`server/utils/reviewQueue.js`). A failed position is tried once more, and a failed review can be asked again after 60 seconds.
- Labels and accuracy are pure functions of the engine's win chance, with Lichess's thresholds (`server/utils/review.js`): 5 points lost is an inaccuracy, 10 a mistake, 15 a blunder. A move that matches the engine's is best, and each side's accuracy is the average of its moves.
- The review is saved once on the game item through the data service's `POST /games/:gameId/review`. A saved review is answered at once and never changes the game's expiry.
- The replay then shows each move's label in the move list, the evaluation bar, the best move as an arrow, an evaluation graph that jumps to the move clicked, and each side's accuracy with its counts.

Open follow-ups are #584 to #594 (review) and #595 to #602 (explorer) on the [[Roadmap]].
