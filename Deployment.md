Two EC2 instances: **Chess-Stockfish** (public: nginx, the chess server, the engine) and the **data service** (private: the only DynamoDB access). CloudFront serves the images and audio. See [[Architecture]].

The step-by-step setup is in the [README → Deploy](https://github.com/Joeychez23/Chess#deploy). The deploy commands and a fix for each error are in [SETUP.md](https://github.com/Joeychez23/Chess/blob/main/SETUP.md).

## Order for a new setup

1. **Terraform** (`terraform/aws-enviroment`): DNS, CloudFront, the tables, the data service's subnet, endpoint, security group, role and instance.
2. **The engine:** chess-engine-api's Deploy to EC2.
3. **The data service:** Node in an upkeep window, the code, its `.env`, the session key, and Auth0's keys.
4. **The chess server** on Chess-Stockfish: its `.env` (with the public key and the shared secret), the build, systemd, nginx and HTTPS.

## Updating

Log in with `ssh -A ubuntu@52.11.177.148` and paste SETUP.md's **Deploy a new version**. It clones `main`, updates the data service, then builds and restarts the chess server.

## Things to know

- **The data service has no internet.** Package installs need `terraform apply -var maintenance=true` (a NAT gateway, about 5¢ an hour), then a plain `apply`.
- **SSH to it** goes through Chess-Stockfish: `ssh -J ubuntu@52.11.177.148 ubuntu@172.31.64.10`.
- **Its `.env`** is mode 600, owned by `dataservice`. Edit it with `sudo nano`.
- **Never share a `.env`'s values.** List the names with `grep -oE '^[A-Z0-9_]+=' <file>`.
- **The AMI** of Chess-Stockfish has secrets and a Stockfish binary, so keep it private.
- **Costs:** about $8.25 a month for the data service's instance and disk; the DynamoDB endpoint is free.
