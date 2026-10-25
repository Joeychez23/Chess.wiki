`## Overview

```
browser ──HTTPS──> nginx ──> chess server :8080 ──http://127.0.0.1:3001──> chess-engine-api ──> Stockfish 19
   │                         (Express + Socket.IO,
   │                          serves client/dist)
   └──HTTPS──> CloudFront (assets.chess.aws-prac-route53.com) ──> S3: images/, audio/

chess server ──> DynamoDB (chess_db, user_db)
chess server ──> Auth0 (login, Management API)
```

One EC2 instance runs the chess server and chess-engine-api. The browser loads the pages and calls `/api` and `/socket.io` on `chess.aws-prac-route53.com`; the session cookies only work on that domain, so the same Express server serves the client. CloudFront only serves the images and audio. See [[Deployment]].

The browser checks each move with chess.js first, then the server checks it again against the board stored in DynamoDB before it counts. Both use `chess.js` `1.0.0-beta.6` so they agree on what's legal.

## How a game runs

1. **Page.** The server picks the page for the url from the session cookie (`server/routes/pageRoutes.js`, `server/controllers/pageController.js`). Moving between pages is a normal page load, so the url, refresh and Back all work. See [[Pages and Navigation|Pages-and-Navigation]].
2. **Load.** The play page asks who's signed in (`GET /api/user`) while `renderCanvas()` waits for every sprite, then fetches the game (`GET /api/chess/game/:gameId`): the board (FEN), your color, whether the opponent is the AI, the piece-facing lists and the result. A guest whose game doesn't exist yet gets a new one first.
3. **Render loop.** About 33 frames a second, but a frame is only drawn when something changed: a hover, a drag, a slide or new data. See [[Gameplay and Rendering|Gameplay-and-Rendering]].
4. **Your move.** chess.js plays it locally (it throws on an illegal move), the piece slides, then the move goes to `PUT /api/chess/game/:gameId` as `{ move: [from, to], promotion }`. If the server refuses it, the board goes back to the last state the server confirmed. A move that ends the game comes back with `state: "CLOSED"`, `winner` and `reason`, and the menu opens with the result.
5. **AI move.** The client asks `POST /api/chess/game/:gameId/ai-move`. The server asks Stockfish at the game's saved level, checks and saves the move, and returns it; the client only animates it. Asking again returns the same saved move, so a reload never makes a second move. See [[AI and Stockfish|AI-and-Stockfish]].
6. **Friend's move.** Friend games join the game's Socket.IO room. When the server saves a move it emits `move`; the other client fetches the game and animates `prev_move`. After a reconnect the client joins again and fetches once in case it missed something. See [[Socket.IO|Socket-IO]].

## Code map

```
client/
  home.html, guest.html, play.html   One page each; the server picks which one to send
  webpack.config.js                  One entry and bundle per page, PWA manifest, dotenv, dev proxy
  src-sw.js                          Workbox service worker (not registered at the moment)
  src/css/                           nav.css (menu, colors, fonts), home.css (Home + guest), style.css (play page)
  src/js/pages/
    home/index.js                    Home: Play the AI, Play a friend, Invites, Your games
    guest/index.js                   Guest homepage: Play the AI with level and color, the guest's game
    play/index.js                    Finds the player and game, starts renderCanvas()
    utils/index.js                   Menu, table background, board pictures, Loading buttons and page fades
    utils/boardPicture.js            drawBoardPicture(): a still of a game's board
  src/js/auth/index.js               login(), logout(), getUser(), refresh()
  src/js/socket/index.js             joinGame() / leaveGame() for games, watchGames() for Home
  src/js/gameplay/
    index.js                         renderCanvas(): sprites, render loop, input, animations (~3,500 lines)
    sprites/index.js                 Every sprite url in image-number order
    validate/index.js                Calls to /api/chess
    ai/index.js                      playAi(): asks the server for the AI's move
    user/index.js                    Turns a dropped tile into { from, to, promotion }
    utils/index.js                   Per-square tile state
server/
  index.js                           Express: the bundles, page routes and /api, starts Socket.IO
  socket.js                          Socket.IO: session check, game and player rooms
  config.js                          Reads server/.env
  dynamoDB.js                        Every chess_db and user_db read and write
  routes/pageRoutes.js               /, /play, /play/:gameId
  routes/api/                        /api/auth/*, /api/user, /api/chess/*
  controllers/                       pageController, authController, userController, chessController
  middleware/auth.js                 JWT session cookies, requireAuth, optionalAuth
  utils/auth0.js                     Auth0 login/logout urls, code exchange, getAuth0User()
  utils/ai.js                        AI levels and the engine call
  utils/validate.js                  Move rules and piece facing, end-of-game checks
deploy/                              chess.service (systemd), nginx.conf
terraform/                           aws-enviroment (root) and modules: server, cloudfront, dynamodb
```

## History

The server used to be two AWS Lambdas (auth and chess, in [Joeychez23/Lambdas](https://github.com/Joeychez23/Lambdas)), and the game ran in an iframe inside a "game center" page. PRs [#1](https://github.com/Joeychez23/Chess/pull/1) and [#2](https://github.com/Joeychez23/Chess/pull/2) moved both lambdas into Express, [#26](https://github.com/Joeychez23/Chess/pull/26) moved hosting to one EC2 instance, and [#43](https://github.com/Joeychez23/Chess/pull/43) replaced the iframe with server-picked pages.
`