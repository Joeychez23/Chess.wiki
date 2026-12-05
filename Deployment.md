Two EC2 instances: **Chess-Stockfish** (public: nginx, the chess server, the engine) and the **data service** (private: the only DynamoDB access). CloudFront serves the images and audio. See [[Architecture]].

The guides are in the repo:

- [deploy/README.md](https://github.com/Joeychez23/Chess/blob/main/deploy/README.md): the twelve steps to a running site (Auth0, code, `.env` files, build, systemd, nginx and HTTPS, an AMI, the data service, checks, monitoring), then updating, logs and fixes.
- [terraform/README.md](https://github.com/Joeychez23/Chess/blob/main/terraform/README.md): what `terraform/aws-enviroment` builds: the server role and DNS, CloudFront and the assets bucket, the DynamoDB tables and their indexes, the data service's instance, and monitoring (uptime check, alarms, a budget). It also covers restoring a table.
- [SETUP.md](https://github.com/Joeychez23/Chess/blob/main/SETUP.md): the commands to deploy a new version, check or edit a `.env` safely, make a session key, roll back, and a fix for each error.
- [deploy/deploy.sh](https://github.com/Joeychez23/Chess/blob/main/deploy/deploy.sh): the one-command deploy and rollback.

## Order for a new setup

1. **Terraform** (`terraform/aws-enviroment`): DNS, CloudFront, the four tables (`chess_db`, `user_db`, `report_db`, `puzzle_db`), monitoring, and the data service's subnet, endpoint, security group, role and instance.
2. **The engine:** chess-engine-api's Deploy to EC2.
3. **The data service:** Node in an upkeep window, the code, its `.env`, the session key, and Auth0's keys. Fill `puzzle_db` once with `data-service/scripts/importPuzzles.js` (see the data service README) so `/puzzles` has puzzles to serve.
4. **The chess server** on Chess-Stockfish: its `.env` (with the public key and the shared secret), the build, systemd, nginx and HTTPS.

## Updating

Run `deploy/deploy.sh` from the repo root on your Mac, with your SSH key loaded (SETUP.md's **Deploy a new version**). It logs in to the chess server and deploys `main`: the data service first, then the chess server's copy, `npm ci`, the client build and a restart, checking each service and the public site. It ends with `OK: deploy finished and the site is up.` `deploy/deploy.sh --rollback` goes back to the version before the last deploy.

When a release changes a table or an index, run `terraform apply` first and wait until the index is `ACTIVE`, then deploy. Version 1.41.0 changed the `live-games` index, and the live list is unavailable while it rebuilds. The data service deploy stops when its packages changed, because it has no internet (see below).

## Things to know

- **The data service has no internet.** Package installs need `terraform apply -var maintenance=true` (a NAT gateway, billed by the hour), then a plain `apply`. SSH to it goes through Chess-Stockfish.
- **Its `.env`** is mode 600. Edit it with `sudo nano`.
- **Never share a `.env`'s values.** List the names with `grep -oE '^[A-Z0-9_]+=' <file>`.
- **Notifications** need `EMAIL_FROM`, `NOTIFY_SECRET` and a verified SES identity for email, and the three `VAPID_*` variables for push ([[Getting Started|Getting-Started]]).
- **Chat** is off until `CHAT_ENABLED=true` in the server's `.env`.
- **The opening explorer** needs `LICHESS_TOKEN` in the server's `.env`: a Lichess personal token with no scopes. Without it `/api/chess/explorer` answers `503`.
- **The multi-threaded analysis engine** needs `ANALYSIS_ISOLATED=true` in the server's `.env`. Off, the analysis page runs the single-threaded build.
- **The AMI** of Chess-Stockfish has secrets and a Stockfish binary, so keep it private.
