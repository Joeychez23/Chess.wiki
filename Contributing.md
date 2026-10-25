## Workflow

1. Pick an issue from the [[Roadmap]], or open one. Each feature issue lists what to build and the files involved; big ones are split into sub-issues, so work through those one at a time.
2. Branch from `main` with a short name for the change (`knight-movement`, `transition-fix`, `restart-slide`).
3. Open a pull request into `main` and merge it with a merge commit.
4. If the change affects players, update the README in the same PR. The README is the reference for routes, events, fields and deploy steps, and this wiki is built from it.
5. Deploy (see [[Deployment]]). Client changes need `npm run build` on the instance; the service doesn't rebuild the client on restart.

## Pull request descriptions

Every PR uses the same layout:

```markdown
One or two sentences on what changed for players or for the code.

### Changes
- What changed, naming the files, routes and functions involved

### Commits
- abc1234 commit message

Related issues: #12, #34
```

Mention the issues the PR solves. GitHub only closes an issue automatically if the PR body says `Closes #N` when it's merged; otherwise close it by hand with a link to the PR.

## Issues

- Labels: `enhancement` or `bug`, plus one area (`area: interface`, `area: rules`, `area: community`, `area: learning`, `area: platform`).
- New features get a score from 0 to 100 for how much work they are, with a "Why" that explains it from the code.
- Anything scoring 35 or more is split into sub-issues.
- Use "blocked by" links when a feature needs another one first (for example, the leaderboard needs ratings).

## Code style

Match the code around you:

- Tabs for indentation, plain JavaScript, no framework. The server uses CommonJS (`require`, `module.exports`); the client is bundled by webpack.
- Each file starts with a header comment naming the file and what it's for.
- Sections are marked with a banner:

  ```js
  /* ---------------------------------------------------------------- */
  // Close game (PUT)
  /* ---------------------------------------------------------------- */
  ```

- Functions get a JSDoc-style comment:

  ```js
  /**
   * @description Ends a game: saves the result & moves it from open_games to closed_games for both players
   * @param  {[object]} gameData [game item from retrieveGame]
   * @param  {[string]} winner ["w", "b" or "draw"]
   * @return {[object]} response [{ status, game_data, message }]
   */
  ```

- Inline comments go at the end of the line, in capitals, saying why: `// ONLY ONE CLOSE WINS (FORFEIT & CHECKMATE AT THE SAME TIME)`.
- Responses from `/api/chess` keep the `{ status, ..., message }` shape (see [[Chess API|Chess-API]]).
- New sprites go at the end of `SPRITES`, so existing image numbers don't change.
- DynamoDB writes that could race use a condition (see [[Data Model|Data-Model]]). Any new kind of DynamoDB call also needs adding to the IAM policy in `terraform/modules/server/main.tf`.

## Things to know

- **chess.js** is pinned to `1.0.0-beta.6` on both the client and the server so they agree on what's legal; change both together.
- **Tests:** there aren't any yet. The server's `npm test` runs `server/test/*.test.js` with `node --test`, so new tests go there.
- **`.gitignore`** ignores `*.yml`, `*.txt`, `images`, `audio` and `package-lock.json`. A GitHub Actions workflow (`.github/workflows/*.yml`) would need an exception added.
- **Images and audio** aren't in the repo. Upload them to S3 (see [[Getting Started|Getting-Started]]).
- **Stockfish** must not be committed or served to browsers without following its license (see [[AI and Stockfish|AI-and-Stockfish]]).
