The full guide is [CONTRIBUTING.md](https://github.com/Joeychez23/Chess/blob/main/CONTRIBUTING.md). The project is proprietary (see [LICENSE](https://github.com/Joeychez23/Chess/blob/main/LICENSE)); read the license section before opening a pull request.

## Workflow

1. Pick an issue from the [[Roadmap]] or [open one](https://github.com/Joeychez23/Chess/issues).
2. Branch from `develop` as `issue-<n>-<keywords>`, for example `issue-252-session-keys`.
3. One change per pull request. Open it into `develop`; `develop` goes into `main` once a group of issues is done.
4. Update the folder's README in the same PR when you change a route, an event, a stored field or a deploy step.
5. Label the PR `semver:major`, `semver:minor` or `semver:patch`.

## Pull requests

The template has a summary line, then `### Changes`, `### Commits` and `### How it was checked`, then `Related issues:`. Write `Closes #N` for each issue it finishes. The tests don't cover the board drawing, so say how you checked it in the browser.

## Checks

CI (`.github/workflows/ci.yml`) runs on every pull request and on pushes to `main`:

- Server tests, data service tests, client tests (`npm run test:client`), and the client build.
- ESLint (`npm run lint`): rules are warnings for now, only errors fail.
- `npm audit` for the root, `server/` and `data-service/`. High or critical advisories in production dependencies fail the job; the full audit is for the log only.

CodeQL (`codeql.yml`) scans the JavaScript on pull requests, pushes to `main` and every Monday. Dependabot (`dependabot.yml`) opens weekly update PRs for the three npm packages and the GitHub Actions, which are pinned to commit SHAs.

## Versioning

When a PR merges into `develop`, the Version workflow bumps `package.json` and `package-lock.json` by the PR's label: major for breaking changes, minor for a new feature, patch for a fix or internal change. No label is a patch. A PR that changes the version itself is not bumped again.

## Issues

- **Labels:** `enhancement` or `bug`, an area (`area: interface`, `rules`, `community`, `learning` or `platform`), a priority, and a group when there is one.
- **Scores:** features get a difficulty score (0 to 100), and 35 or more is split into sub-issues.
- **Security issues** go privately through [SECURITY.md](https://github.com/Joeychez23/Chess/blob/main/SECURITY.md).

## Code style

- Tabs, plain JavaScript, CommonJS on the server.
- A header comment per file; a `/* ---- */` banner and a JSDoc `@description` / `@param` / `@return` comment before each function; inline comments at the end of the line, in capitals, saying why.
- `/api/chess` keeps `{ status, ..., message }`.
- New sprites go at the end of `SPRITES`.
- Only `data-service/` touches DynamoDB. Writes that could race use a condition; a new kind of call goes in the data service's IAM policy.
- `utils/validate.js`, `rating.js`, `username.js`, `signature.js` and `sessionKeys.js` stay identical in `server/` and `data-service/` (a test checks).
- `chess.js` is `1.4.0` everywhere; change them together.
- Text: English in the HTML and scripts is the key. Use `t()`, `tn()` and `tm()` and add Spanish in `client/src/js/i18n/es/`; `npm run test:client` names any text without an entry ([[Languages]]). Spanish is switched off on the site for now, but the tests still run with it on, so new text still needs its Spanish.
- Never commit a `.env`, a `*.pem` key or `auth0-jwks.json`.
