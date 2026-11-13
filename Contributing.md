## Workflow

1. Pick an issue from the [[Roadmap]] or [open one](https://github.com/Joeychez23/Chess/issues).
2. Branch from `develop` as `issue-<n>-<keywords>`, for example `issue-252-session-keys`.
3. Open a pull request into `develop`. `develop` goes into `main` once a group of issues is done.
4. Update the README in the same PR when you change a route, an event, a stored field or a deploy step.
5. Run `npm test` in `server/` and `data-service/`. CI runs both, plus the client build.

## Pull requests

The template has a summary line, then `### Changes`, `### Commits` and `### How it was checked`, then `Related issues:`. Write `Closes #N` for each issue it finishes.

## Issues

- **Labels:** `enhancement` or `bug`, an area (`area: interface`, `rules`, `community`, `learning` or `platform`), a priority, and a group when there is one.
- **Scores:** features get a difficulty score (0–100), and 35 or more is split into sub-issues.
- **Security issues** go privately through [SECURITY.md](https://github.com/Joeychez23/Chess/blob/main/SECURITY.md), and public issues describe them without exploit steps.

## Code style

- **Basics:** tabs, plain JavaScript, CommonJS on the server.
- **Comments:**
  - a header comment per file;
  - a `/* ---- */` banner before each function, and a JSDoc `@description` / `@param` / `@return` comment on it;
  - inline comments at the end of the line, in capitals, saying why.
- **Responses:** `/api/chess` keeps `{ status, ..., message }`.
- **Sprites:** new ones go at the end of `SPRITES`.
- **DynamoDB:** writes that could race use a condition. A new kind of call goes in the data service's IAM policy.
- **Shared files:** `utils/validate.js`, `rating.js`, `username.js`, `signature.js`, `sessionKeys.js` and `games.js` must stay the same in `server/` and `data-service/` (a test checks).
- **chess.js:** `1.4.0` everywhere; change them together.

## Things to know

- **Images and audio** aren't in the repo. They're in S3 ([[Getting Started|Getting-Started]]).
- **Stockfish** must not be committed or sent to browsers without its license ([[AI and Stockfish|AI-and-Stockfish]]).
- **Keys and `.env` files** never get committed (`*.pem`, `.env` and `auth0-jwks.json` are git-ignored).
