Two EC2 instances: **Chess-Stockfish** (public: nginx, the chess server, the engine) and the **data service** (private: the only DynamoDB access). CloudFront serves the images and audio. See [[Architecture]].

The guides are in the repo:

- [deploy/README.md](https://github.com/Joeychez23/Chess/blob/main/deploy/README.md): the twelve steps to a running site (Auth0, code, `.env` files, build, systemd, nginx and HTTPS, an AMI, the data service, checks, monitoring), then updating, logs and fixes.
- [terraform/README.md](https://github.com/Joeychez23/Chess/blob/main/terraform/README.md): what `terraform/aws-enviroment` builds: the server role and DNS, CloudFront and the assets bucket, the DynamoDB tables and their indexes, the data service's instance, and monitoring (uptime check, alarms, a budget). It also covers restoring a table.
- [SETUP.md](https://github.com/Joeychez23/Chess/blob/main/SETUP.md): the commands to deploy a new version, check or edit a `.env` safely, make a session key, roll back, and a fix for each error.

## Order for a new setup

1. **Terraform** (`terraform/aws-enviroment`): DNS, CloudFront, the tables, monitoring, and the data service's subnet, endpoint, security group, role and instance.
2. **The engine:** chess-engine-api's Deploy to EC2.
3. **The data service:** Node in an upkeep window, the code, its `.env`, the session key, and Auth0's keys.
4. **The chess server** on Chess-Stockfish: its `.env` (with the public key and the shared secret), the build, systemd, nginx and HTTPS.

## Updating

Log in to the chess server and run SETUP.md's **Deploy a new version**. It clones `main`, updates the data service, then builds and restarts the chess server.

## Things to know

- **The data service has no internet.** Package installs need `terraform apply -var maintenance=true` (a NAT gateway, billed by the hour), then a plain `apply`. SSH to it goes through Chess-Stockfish.
- **Its `.env`** is mode 600. Edit it with `sudo nano`.
- **Never share a `.env`'s values.** List the names with `grep -oE '^[A-Z0-9_]+=' <file>`.
- **Notifications** need `EMAIL_FROM`, `NOTIFY_SECRET` and a verified SES identity for email, and the three `VAPID_*` variables for push ([[Getting Started|Getting-Started]]).
- **Chat** is off until `CHAT_ENABLED=true` in the server's `.env`.
- **The AMI** of Chess-Stockfish has secrets and a Stockfish binary, so keep it private.
