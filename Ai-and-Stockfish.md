`The AI's moves are picked on the server, so a player can't choose the AI's moves or change its level mid game. The levels and the engine call are in `server/utils/ai.js`.

## How an AI move happens

1. On the AI's turn the client asks `POST /api/chess/game/:gameId/ai-move` (`playAi()` in `client/src/js/gameplay/ai/index.js`).
2. The server reads the game's `ai_level` and asks the engine API for a move (`aiMove()`). Levels 1 and 2 sometimes play a random legal move instead.
3. The move is checked like any player's move, saved, and returned as `ai_move: { from, to, promotion }`. The client only animates it.
4. Asking again after the AI has moved returns the saved move, so a reload or a repeated request never makes a second move.

If the engine is down or too slow (its time plus 5 seconds), js-chess-engine (level 1) plays the move on the server instead, and the log shows `STOCKFISH FAILED`. js-chess-engine always promotes to a queen.

## Levels

A new AI game saves its level as `ai_level`. It can't change until you start a new game from Home or the guest page (Restart keeps it). Games from before levels existed get the default, level 3.

| Level | Shown | Stockfish settings | Measured |
| --- | --- | --- | --- |
| 1 | ≈750 | Skill 0, and a random legal move 40% of the time | −619 vs. level 3, −301 vs. level 2 |
| 2 | ≈1100 | Skill 0, and a random legal move 15% of the time | −241 vs. level 3 |
| 3 | ≈1320 | `UCI_Elo` 1320, depth 1 | −305 vs. level 4 (Stockfish's ratings say −280) |
| 4 | ≈1600 | `UCI_Elo` 1600, depth 3 | −228 vs. level 5 (−300) |
| 5 | ≈1900 | `UCI_Elo` 1900, depth 4 | |
| 6 | ≈2200 | `UCI_Elo` 2200, depth 6 | −413 vs. level 7 (−400) |
| 7 | ≈2600 | `UCI_Elo` 2600, depth 8 | |
| 8 | ≈3300 | Full strength, depth 20, 2 seconds | +137 vs. `UCI_Elo` 3190 (+16 =23 −1), played at depth 17, about what EC2 reaches in 2 seconds |

- **The ratings are Stockfish's.** `UCI_Elo` is anchored to the CCRL engine rating list, not chess.com or FIDE ratings, so the numbers are approximate. Levels 1, 2 and 8 have no Stockfish rating, so they were measured with games against the other levels.
- **How they were measured:** a local Stockfish 17.1 build played the levels against each other through chess-engine-api: 200 games per pair (40 for level 8), 20 openings, each played with both colors.
- **Stockfish 19:** the engine now runs Stockfish 19, and the table hasn't been re-measured. 19 keeps 17.1's `UCI_Elo` range (1320–3190) and picks skill-level moves at the same depth, so the settings work unchanged, but each level's Elo may have moved.
- **Depth:** Stockfish picks a `UCI_Elo` or skill move at depth `1 + skill level`, so the search stops there instead of using the whole time limit. That saves CPU; only level 8 searches to depth 20.
- **Before levels:** the old AI was full-strength Stockfish at depth 1, which measured about 1900, the same as level 5.

## The engine API

The engine is a separate service, [Joeychez23/Chess-Engine](https://github.com/Joeychez23/Chess-Engine) (chess-engine-api), running one single-threaded Stockfish process per vCPU. Extra requests wait their turn.

`POST /v1` takes `{ fen, depth, maxThinkingTime, skillLevel, elo, variants, searchmoves }` and answers `{ type: "bestmove", from, to, promotion, san, eval, centipawns, mate, winChance, depth, ... }`. Errors come back as `{ type: "info", text }`. `eval` and `winChance` are from White's side (the win chance uses Lichess's formula). `variants` above 1 returns the top lines (MultiPV). `GET /health` reports how many engines are idle.

The chess server only uses the move today. The evaluation would power hints, an evaluation bar and game review (see the [[Roadmap]]).

## Limits on EC2

- The instance runs 2 engines. A level 8 move takes about 2.3 seconds, and with more than 2 at once the extras wait (4 at once: two took 2.3 seconds, two took 4.4). Levels 1–7 answer in milliseconds.
- The engine runs on the same instance as the chess server at a lower CPU priority (`Nice=10`), and the server calls it on `http://127.0.0.1:3001/v1`, so the engine's public nginx limit (5 requests a second per IP) doesn't apply to games.

## Stockfish license

Stockfish is free software under the [GNU General Public License v3](https://github.com/official-stockfish/Stockfish/blob/sf_19/Copying.txt). Whenever it's distributed, the license and the full source (or a link to it) for that exact binary have to go with it, and changes to its source have to be released under GPL v3 too.

- **This repo doesn't include or ship Stockfish.** The chess server asks chess-engine-api for moves, and the browser never downloads an engine. That service runs Stockfish built, unmodified, from the official `sf_19` source.
- **The EC2 instance's AMI has a Stockfish binary in it.** Keep it private. Sharing it distributes Stockfish, and then `Copying.txt` and a link to the `sf_19` source have to go with it.
- **The local `stockfish/` folder** (the unmodified 17.1 source and the build used to measure the levels) is git-ignored. If you share it, keep its `Copying.txt` and source with it.
- Running Stockfish in the browser (an analysis board, for example) would mean distributing it to every visitor. See [Analysis board](https://github.com/Joeychez23/Chess/issues/90).
`