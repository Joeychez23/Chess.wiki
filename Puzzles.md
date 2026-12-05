`/puzzles` is open to anyone, signed out too. The puzzles come from the Lichess puzzle database (CC0).

## Solving

The opponent's first move slides in, you find the answer, and the replies play by themselves. The panel then says Solved or Failed, with See the move and Next puzzle. A theme list picks one of 12: mate in 1, 2 or 3, fork, pin, skewer, discovered attack, sacrifice, hanging piece, opening, middlegame and endgame (`gameplay/puzzle/themes.js`, shared with Home's Puzzles box). Home's box opens `/puzzles?theme=fork` and the like. The puzzle board is 2D only (#609).

## Checking moves

The chess server checks every move with chess.js (`server/utils/puzzle.js`). The browser gets only the opponent's first move, then one reply per right move, and any checkmate counts. Two routes, with their own rate limits and open to signed out visitors:

- `GET /api/chess/puzzle/next`
- `POST /api/chess/puzzle/:puzzleId/move`

## Rating

A signed in player has a puzzle rating, a Glicko-2 rating kept apart from the Elo game ratings (`data-service/utils/glicko2.js`). It starts at 1500. Only the first attempt at a puzzle counts. The next puzzle is picked within 200 points of the rating and is never one already tried, and an open puzzle is served again until it has a result, so a hard one cannot be skipped. The rating shows on the puzzle panel, on Home and on the profile. Guests get puzzles near 1500 and their solved and failed counts stay in the browser.

## Data

The puzzles live in their own DynamoDB table, `puzzle_db`, which also holds each player's attempts; Delete my account removes them ([[Data Model|Data-Model]]). The script `data-service/scripts/importPuzzles.js <path to lichess_db_puzzle.csv> [--dry-run] [--rate 500]` loads the most popular 2,500 puzzles of every 50-point rating band from 600 to 2800. Run it once with an admin's AWS credentials after Terraform has made the table ([[Deployment]]). The Lichess CSV is gitignored.

Open follow-ups are #603 to #611 on the [[Roadmap]].
