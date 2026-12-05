## Processes

```
browser ──HTTPS──> nginx ──> chess server :8080 ──> chess-engine-api :3001 ──> Stockfish 19
   │                         (Express + Socket.IO)
   │                               │ signed HTTP
   │                               v
   │                         data service :8090 (private instance) ──VPC endpoint──> DynamoDB
   └──HTTPS──> CloudFront ──> S3 (images, audio)
```

- **Client** (`client/`): vanilla JavaScript built by Webpack into `client/dist`. It draws the 2D canvas board or the 3D board (three.js). The analysis board also runs Stockfish 19 in a Web Worker in the browser, served unchanged from `/engine/`.
- **Chess server** (`server/`, public EC2 with nginx and the engine): Express and Socket.IO. It serves the pages, `/api` and `/socket.io`, asks Auth0 to sign players in, and sends notification email (SES) and browser push. It also runs the matchmaking queue, the game clocks' timers, the game review queue and the opening explorer's calls to Lichess, all in memory. It has no DynamoDB access and cannot sign a session.
- **Data service** (`data-service/`, private EC2, no internet): the only code that reads or writes DynamoDB, and the only holder of the session private key. Every request must be signed by the chess server.
- **chess-engine-api**: a separate project that runs Stockfish. The server asks it for the AI's moves ([[AI and Stockfish|AI-and-Stockfish]]).
- **CloudFront + S3:** only the images and audio.

Moves are checked by chess.js in the browser, by the chess server, and by the data service against the stored board. Everything pins `chess.js` `1.4.0`.

## How a game runs

1. **Page:** the server picks the page from the session cookie ([[Pages and Navigation|Pages-and-Navigation]]).
2. **Load:** the client loads the sprites, then `GET /api/chess/game/:gameId`.
3. **Render loop:** it draws only when something changed ([[Gameplay and Rendering|Gameplay-and-Rendering]], [[3D Board|3D-Board]]).
4. **Your move:** `PUT /api/chess/game/:gameId`. A refusal puts the board back.
5. **AI move:** `POST /api/chess/game/:gameId/ai-move`. The server asks the engine and saves the move.
6. **Friend's move:** the server emits `move` and the other client fetches the game ([[Socket.IO|Socket-IO]]).
7. **Chess Cards:** games run through the cards routes and `cards-engine/` ([[Chess Cards|Chess-Cards]]).
8. **Clocks and Play online:** a timed game saves its clocks with each move and the server ends it on time ([[Play Online|Play-Online]]).
9. **Analysis, review and puzzles:** see [[Analysis and Review|Analysis-and-Review]] and [[Puzzles]].

## cards-engine

`cards-engine/` is the rules of Chess Cards as plain CommonJS with no dependencies of its own: `board.js`, `movegen.js`, `rules.js`, `hand.js` (dealing and the hand), `statuses.js`, `duel.js`, `view.js` (what each player may see), `rng.js` (seeded dealing), `cards/` (each card) and `turn/` (the steps of a turn). The client and the server both load it, and `npm run test:client` tests it.

## Code map

```
client/src/js/
  pages/         home, guest, experimental, analysis, puzzles, join, live, login, play, profile,
                 leaderboard, reports, settings, unsubscribe, legal, utils (siteBar.js, nav, boxNav ...)
  gameplay/      the game screen: state, draw, three (3D board, room, monitor), cards,
                 input, premove, moves, ai, bots, analysis (hints), freeboard + engine (the analysis board),
                 explorer, review, puzzle, clock, themes, replay, chat, watch, menu, ...
  i18n/          t(), tn(), tm() and es/ (the Spanish text)
  auth/, socket/, notify/
cards-engine/    the Chess Cards rules, shared by client and server
server/
  index.js, socket.js, config.js, dataClient.js (signed calls to the data service)
  controllers/   page, auth, user, profile, chess, cards, monitor, notify, admin
  middleware/, routes/, utils/ (auth0, ai, bots, openings, pgn, chat filter, notify/,
                 matchmaking, seeks, clockTimers, review, reviewQueue, explorer, puzzle ...)
data-service/
  db/            DynamoDB access, split by topic (games, users, friends, invites, chat, puzzles, review, explorer ...)
  controllers/   game, user, session, notify, report, puzzle, explorer
  middleware/, utils/ (glicko2 for puzzle ratings ...)
deploy/          systemd units, nginx.conf, CloudWatch agent config
terraform/       aws-enviroment plus modules: server, cloudfront, dynamodb, data_service, monitoring
```

The full layout is in the [README](https://github.com/Joeychez23/Chess#project-layout).

## History

- The server started as two AWS Lambdas, and the game ran in an iframe ([#1](https://github.com/Joeychez23/Chess/pull/1), [#2](https://github.com/Joeychez23/Chess/pull/2), [#43](https://github.com/Joeychez23/Chess/pull/43) replaced them).
- [#26](https://github.com/Joeychez23/Chess/pull/26) moved hosting to EC2.
- [#245](https://github.com/Joeychez23/Chess/issues/245) moved DynamoDB and token signing onto the private data service.
