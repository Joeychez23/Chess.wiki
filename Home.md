A chess game drawn entirely on an HTML5 canvas: sprite pieces with shadows and reflections on a wooden table, sliding move animations and move sounds. Play Stockfish at one of 8 levels, or invite a friend by username and play in real time.

**Live:** [chess.aws-prac-route53.com](https://chess.aws-prac-route53.com/) · **Code:** [Joeychez23/Chess](https://github.com/Joeychez23/Chess) · **Engine:** [Joeychez23/Chess-Engine](https://github.com/Joeychez23/Chess-Engine)

## What it does

| | |
| --- | --- |
| **Play the AI** | Stockfish at 8 levels (about 750 to 3300 Elo). The server picks and saves the AI's moves, so the level can't change mid game and the browser can't move for the AI. Guests can play without an account. |
| **Play a friend** | Invite a friend by username. They accept or decline on Home, and moves arrive live over Socket.IO. Friend games are saved, so either player can move, leave and come back. |
| **Game over** | Checkmate, stalemate, insufficient material, the fifty-move rule, threefold repetition, a forfeit or a draw by agreement. Friend games end with Rematch; AI games restart with the same settings. |
| **Players** | Usernames, Elo ratings from friend games, a settings page, set positions (FEN), and Delete my data. |
| **The board** | Pieces face the way they last moved, knights hop, and Restart and Rematch slide every piece back home. Drag and drop, click to move, touch, or a remote-only mode. |

## Pages

- [[Getting Started|Getting-Started]]: install, the `.env` files, running it locally
- [[Architecture]]: the two instances, how a game runs, and where the code lives
- [[Pages and Navigation|Pages-and-Navigation]]: Home, the guest page, settings, the play page and the menu
- [[Gameplay and Rendering|Gameplay-and-Rendering]]: the canvas, sprites, animations and input
- [[Auth]]: Auth0 sign-in and the session tokens the data service signs
- [[Chess API|Chess-API]]: every `/api/chess` route
- [[Socket.IO|Socket-IO]]: live moves, forfeits, rematches and Home updates
- [[Data Model|Data-Model]]: what's stored in `chess_db` and `user_db`
- [[AI and Stockfish|AI-and-Stockfish]]: the 8 levels, the engine and its license
- [[Deployment]]: the order of a new setup, updating, and things to know
- [[Roadmap]]: planned features and their difficulty scores
- [[Contributing]]: branches, pull requests, issues and code style

## Built with

Vanilla JavaScript, HTML5 Canvas, Webpack 5, Express 5, Socket.IO, [chess.js](https://github.com/jhlywa/chess.js), [Stockfish](https://stockfishchess.org/) through chess-engine-api (with [js-chess-engine](https://github.com/josefjadrny/js-chess-engine) as backup), Auth0, and on AWS: two EC2 instances (a private data service holds all DynamoDB access), CloudFront and S3, all in Terraform.
