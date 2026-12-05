The AI's moves are picked on the server, so a player can't choose the AI's moves or change its level mid game. The levels and the engine calls are in `server/utils/ai.js`; each level's bot (name, bio, avatar, lines) is in `server/utils/bots.js`.

## How an AI move happens

1. On the AI's turn the client asks `POST /api/chess/game/:gameId/ai-move` (`playAi()` in `client/src/js/gameplay/ai/index.js`).
2. The server reads the game's `ai_level`, picks a move at that level (`aiMove()`), and saves it through the data service, which checks it like any player's move.
3. The answer is the game plus `ai_move: { from, to, promotion }`. The client only animates it.
4. One request at a time picks the AI's move for a game; later ones wait and get the same answer. Asking again after the AI has moved returns the saved move, so a reload or a repeated request never makes a second move. `/ai-move` is rate limited.

If the engine is down or too slow (its time plus 5 seconds), js-chess-engine plays the move on the server instead and the log shows `STOCKFISH FAILED`. js-chess-engine always promotes to a queen.

## Levels

There are 27 levels, one every 100 Elo from 600 to 3200. A level is its Elo: `ai_level: 1300`. A new AI game saves its level, and it can't change until you start a new game from Home or the guest page (Restart keeps it). The default is 1300. A game or saved setting from the time of 8 levels (1 to 8) plays as the closest level now: 800, 1100, 1300, 1600, 1900, 2200, 2600 or 3200.

Each level is a bot with a name, a short bio, an avatar and lines for the start, a capture, a check, a win and a loss (`GET /api/chess/levels`; the client picks the moment from the moves). Levels 600 to 3200 run from Pip, who "just learned how the knight moves", up to the full-strength engine.

| Levels | Shown | How they play |
| --- | --- | --- |
| 600 to 1200 | 600 to 1200 | **Overlooking moves.** Each legal move is seen with the level's `notice` chance (0.112 at 600 up to 0.263 at 1200; a capture, check or promotion is 3 times as likely to be seen). Stockfish plays the best of the moves it saw, at depth 1. If only one was seen it is played. Stockfish can't play below its lowest `UCI_Elo` (1320), so a weak level misses moves the way a learner does instead of playing random ones |
| 1300 to 3100 | 1300 to 3100 | **Stockfish's `UCI_Elo`**, the one that measured at the level (`ENGINE_ELO`: level 1300 asks for 1320, 2000 for 2115, 3100 for 3190, Stockfish's highest). 1 second of thinking, 2 seconds from level 2400 up |
| 3200 | 3200+ | Full strength, depth 20, 2 seconds |

- **Depth:** Stockfish picks an Elo-limited move at depth `1 + skill level`, a whole number, so levels 100 apart often share a depth. The server asks for skill level + 0.5 and keeps the fraction as a chance: 2.4 is depth 3 for 40% of the moves and depth 2 for the rest. That evens out the steps and stops the search early.
- **Measured on Stockfish 19** (`server/scripts/measureLevels.js`), with level 1300 fixed at 1320: 600 plays like 570, 700 like 673, 800 like 741, 900 like 891, 1000 like 1011, 1100 like 1073, 1200 like 1209, 1400 like 1398, 1500 like 1506, 1600 like 1602, 1700 like 1744, 1800 like 1838, 1900 like 1962, 2000 like 2032, 2100 like 2115, 2200 like 2200, 2300 like 2372, 2400 like 2489 and 2500 like 2588. One run moves a level by about 40. Levels 2600 to 3100 were not played; they follow the measured line.
- **The ratings are Stockfish's.** `UCI_Elo` is anchored to the CCRL engine list, not chess.com or FIDE, so the numbers are approximate. At these depths 100 of `UCI_Elo` is worth about 65 from 1600 to 2600 and about 130 past it, which is why the upper levels use `ENGINE_ELO` and not their own number.

## Other engine uses

- **Hints and the evaluation bar.** `POST /api/chess/game/:gameId/analysis` asks for the best move and the evaluation of the game's saved board (the board comes from the game, never from the request). It works in AI games and finished games only: a hint in a friend game that is going is refused with `403`. Settings: depth 12, up to 800 ms. Answers are cached by FEN (up to 5000 positions), failures are not, and one request at a time runs per game. It has its own rate limit so hints can't stop the AI moving. The client is `client/src/js/gameplay/analysis/index.js`: the menu's Hint, the bar beside the board, and the eval channel on the 3D room's monitor. `eval` and `winChance` are from White's side. A checkmate or stalemate is answered without the engine.
- **Game review.** `POST /api/chess/game/:gameId/review` analyses every position of a finished game at the hint's depth 12. Reviews share one queue with one position at a time, so AI games always keep an engine: up to 20 games wait, one per player, a failed position is tried once more, and a failed review can be asked for again after 60 seconds. Labels and accuracy use the engine's win chance with Lichess's thresholds: 5 points lost is an inaccuracy, 10 a mistake, 15 a blunder. The review is saved once on the game. See [[Analysis-and-Review]].
- **Draw offers.** In an AI game the engine judges a draw offer at depth 12 (1 second): the AI accepts when its win chance is 50% or less. If the engine can't answer it declines (`STOCKFISH FAILED, THE AI DECLINES THE DRAW`).
- **Takebacks** in AI games take back your last move and the AI's reply and don't use the engine.
- **Card Guy.** The bot in [[Chess-Cards]] uses the card game's `ai_level` (600 to 3200). It rebuilds a state from what it can see, scores each candidate action with the engine's evaluation of the board plus a card score (up to 24 boards per turn), and picks the best. The low levels overlook plain moves with the same `notice` chances, and every level under 2400 misjudges scores by some noise. Its moves among the plain ones are chosen at analysis strength (`bestOf`). If the engine is down it plays by its own static and card scores and logs `STOCKFISH FAILED` once a turn.

## The analysis board's engine

The `/analysis` page does not call the server's engine. It runs Stockfish 19 in the browser, in a Web Worker, from the npm package `stockfish` 19.0.1 (`client/src/js/gameplay/engine/`). The files are served unchanged from `/engine/`. A page that is cross-origin isolated runs the multi-threaded build, with one thread per core but one (up to 8). Any other page runs the single-threaded build. See [[Analysis-and-Review]] for the page, and the isolation switch (`ANALYSIS_ISOLATED`) in [[Auth]].

The engine panel has a Max depth slider from 10 to 30 in steps of 1. It starts at 20 and the last pick is kept in the browser. Each position is searched to the depth picked, three lines at a time, and the depth line reads `Depth 14` while it searches. The number updates while dragging and the search restarts on release. A saved value from the old No limit setting loads as 30. Nothing from this page is sent to the server or saved.

## The engine API

The engine is a separate service, [Joeychez23/Chess-Engine](https://github.com/Joeychez23/Chess-Engine) (chess-engine-api), running one single-threaded Stockfish process per vCPU. Extra requests wait their turn.

`POST /v1` takes `{ fen, depth, maxThinkingTime, skillLevel, elo, variants, searchmoves }` and answers `{ type: "bestmove", from, to, promotion, san, eval, centipawns, mate, winChance, depth, ... }`. Errors come back as `{ type: "info", text }`. `eval` and `winChance` are from White's side (the win chance uses Lichess's formula). `variants` above 1 returns the top lines (MultiPV). `GET /health` reports how many engines are idle.

The chess server uses the move, and the evaluation for hints, the evaluation bar and the AI's answer to a draw offer.

## Limits on EC2

- The instance runs 2 engines. A 2 second level (2400 and up) takes about 2.3 seconds a move, and with more than 2 at once the extras wait. Levels under 2400 answer in well under a second.
- The engine runs on the same instance as the chess server at a lower CPU priority (`Nice=10`), and the server calls it on `127.0.0.1` (`ENGINE_URL`), so the engine's public nginx limit doesn't apply to games.

## Stockfish license

Stockfish is free software under the [GNU General Public License v3](https://github.com/official-stockfish/Stockfish/blob/sf_19/Copying.txt). Whenever it's distributed, the license and the full source (or a link to it) for that exact binary have to go with it, and changes to its source have to be released under GPL v3 too.

- **The analysis board ships Stockfish to the browser.** The site serves the unmodified build from the `stockfish` 19.0.1 npm package under `/engine/`, with the package's `Copying.txt` next to it. The `/licenses` page gives the GPL v3 text, links to the source (stockfish.js 19.0.1, built from the official [`sf_19` source](https://github.com/official-stockfish/Stockfish/tree/sf_19)) and says the rest of the site is separate code that only exchanges UCI text with it. The engine files are not committed to the repo; the client build copies them from `node_modules`.
- **The game engine is separate.** The chess server asks chess-engine-api for moves. That service runs Stockfish built, unmodified, from the same `sf_19` source.
- **The EC2 instance's AMI has a Stockfish binary in it.** Keep it private. Sharing it, or making it public, distributes Stockfish, and then `Copying.txt` and a link to the `sf_19` source have to go with it.
- **A local Stockfish build** used to measure the levels is git-ignored and never committed. If you share it, or a binary built from it, keep its `Copying.txt` and source with it.
