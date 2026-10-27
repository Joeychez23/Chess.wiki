## Overview

```
browser ──HTTPS──> nginx ──> chess server :8080 ──> chess-engine-api :3001 ──> Stockfish 19
   │                         (Express + Socket.IO)
   │                               │ signed HTTP
   │                               v
   │                         data service :8090 (private instance) ──VPC endpoint──> DynamoDB
   └──HTTPS──> CloudFront ──> S3 (images, audio)
```

- **Chess-Stockfish** (public EC2): nginx, the chess server and the engine. It serves the pages and `/api` and `/socket.io`, and asks Auth0 to sign players in. It has no DynamoDB access and can't sign a session.
- **Data service** (private EC2, no internet): the only code that reads or writes DynamoDB, and the only holder of the session key. Every request must be signed by the chess server.
- **CloudFront + S3:** only the images and audio.

Each move is checked by chess.js in the browser, by the chess server, and by the data service against the stored board. Everything pins `chess.js` `1.4.0`.

## How a game runs

1. **Page:** the server picks the page from the session cookie ([[Pages and Navigation|Pages-and-Navigation]]).
2. **Load:** `renderCanvas()` loads the sprites, then `GET /api/chess/game/:gameId`.
3. **Render loop:** about 33 fps, drawing only when something changed ([[Gameplay and Rendering|Gameplay-and-Rendering]]).
4. **Your move:** `PUT /api/chess/game/:gameId`. A refusal puts the board back.
5. **AI move:** `POST /api/chess/game/:gameId/ai-move`. The server asks Stockfish and saves the move ([[AI and Stockfish|AI-and-Stockfish]]).
6. **Friend's move:** the server emits `move` and the other client fetches the game ([[Socket.IO|Socket-IO]]).

## Code map

```
client/src/js/
  pages/          home, guest, play, settings, plus utils (menu, board pictures, Loading buttons)
  gameplay/       renderCanvas() split into modules: state, images, sprites, layout, draw,
                  animate, input, moves, menu, validate (API calls), ai, user, utils
  auth/, socket/  login/refresh calls; joinGame / watchGames
server/
  index.js, socket.js, config.js
  dataClient.js   every game and player read or write, as a signed call to the data service
  controllers/    page, auth, user, chess
  middleware/     auth.js (checks session tokens with the public key), rateLimit.js
  utils/          auth0, ai, validate, rating, username, signature, sessionKeys
data-service/
  dynamoDB.js     every chess_db and user_db read and write
  controllers/    game, user, session (login, refresh, logout)
  middleware/     signature, player, fields
  utils/          games, tokens (signs session and guest tokens), and copies of the server's shared utils
deploy/           chess.service, data-service.service, nginx.conf
terraform/        aws-enviroment plus modules: server, cloudfront, dynamodb, data_service
```

The full layout is in the [README](https://github.com/Joeychez23/Chess#project-layout).

## History

- The server started as two AWS Lambdas, and the game ran in an iframe ([#1](https://github.com/Joeychez23/Chess/pull/1), [#2](https://github.com/Joeychez23/Chess/pull/2), [#43](https://github.com/Joeychez23/Chess/pull/43) replaced them).
- [#26](https://github.com/Joeychez23/Chess/pull/26) moved hosting to EC2.
- [#245](https://github.com/Joeychez23/Chess/issues/245) moved DynamoDB and token signing onto the private data service.
