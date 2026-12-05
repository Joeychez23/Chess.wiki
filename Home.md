A chess site with two ways to play: classic chess, and Chess Cards, where each side holds a hand of cards that bend the rules. The board is drawn on an HTML5 canvas, or as a 3D board in a small library room with a CRT monitor, and comes in four themes. Play Stockfish at one of 27 levels, play a friend or a stranger in real time on a chess clock, solve puzzles, analyse positions with an engine, review your games, or watch other games. The site reads in English; Spanish is written but switched off for now.

**Live:** [chess.aws-prac-route53.com](https://chess.aws-prac-route53.com/) · **Code:** [Joeychez23/Chess](https://github.com/Joeychez23/Chess) · **Engine:** [Joeychez23/Chess-Engine](https://github.com/Joeychez23/Chess-Engine)

## What it does

- **Play the AI:** 27 Stockfish levels plus named bots. The server picks and saves the AI's moves. Guests can play without an account.
- **Play a friend:** invite by username or a challenge link. Moves arrive live over Socket.IO, and friend games are saved. Games can run on a clock (1+0 to 15+10).
- **Play online:** press a clock on Home to be paired with a player near your rating ([[Play Online|Play-Online]]).
- **Chess Cards:** a card game on the same board, run by `cards-engine/`, on the Experimental page.
- **While you play:** takebacks, premoves, hints and an eval bar, draw offers, a move list, and replay of finished games.
- **Analyse and learn:** a free-move analysis board with Stockfish and an opening explorer, game review with accuracy and move labels ([[Analysis and Review|Analysis-and-Review]]), and rated puzzles from the Lichess puzzle database ([[Puzzles]]). The analysis board and puzzles work without an account.
- **Watch and share:** spectate live games, open player profiles, and see the leaderboard.
- **Social:** friends, in-game chat with mute, report and block, and email and browser push notifications.
- **Views and looks:** 2D canvas or 3D board, and the Classic, Olympus, Armory and Club themes ([[Themes]]).

## Pages

**Start**
- [[Getting Started|Getting-Started]]: install, the `.env` files, running it locally, tests and lint
- [[Architecture]]: the processes, how a game runs, and where the code lives

**How it works**
- [[Pages and Navigation|Pages-and-Navigation]]: every page, the site bar, the game menu and how the server picks a page
- [[Gameplay and Rendering|Gameplay-and-Rendering]]: the canvas, sprites, animations and input
- [[Play Online|Play-Online]]: chess clocks and matchmaking
- [[Analysis and Review|Analysis-and-Review]]: the analysis board, the engine, the opening explorer and game review
- [[Puzzles]]: rated puzzles
- [[Themes]]: the four board and piece themes
- [[3D Board|3D-Board]]: the 3D view, its controls, the library room and monitor
- [[Chess Cards|Chess-Cards]]: the card game, its cards and the cards engine
- [[Social]]: usernames, friends, profiles, spectating, chat and notifications
- [[Languages]]: English and Spanish (off for now), and how the text is organised
- [[AI and Stockfish|AI-and-Stockfish]]: the levels, the engine and its license

**Reference**
- [[Chess API|Chess-API]]: the `/api` routes
- [[Socket.IO|Socket-IO]]: live events
- [[Auth]]: Auth0 sign-in and the session tokens
- [[Data Model|Data-Model]]: what is stored in DynamoDB

**Running it**
- [[Deployment]]: AWS setup, updating, and where the full guides are

**Planning**
- [[Roadmap]]: what has shipped, what is planned and the open follow-ups
- [[Contributing]]: branches, pull requests, CI and code style

## Built with

Vanilla JavaScript, HTML5 Canvas, three.js, Webpack 5, Express 5, Socket.IO, [chess.js](https://github.com/jhlywa/chess.js), [Stockfish](https://stockfishchess.org/) through chess-engine-api, Auth0, and on AWS: two EC2 instances (a private data service holds all DynamoDB access), CloudFront, S3 and SES, all in Terraform.
