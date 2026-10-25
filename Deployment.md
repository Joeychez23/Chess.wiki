`One EC2 instance runs the chess server and [chess-engine-api](https://github.com/Joeychez23/Chess-Engine) behind nginx. CloudFront serves the images and audio from S3, and DynamoDB holds the games. See [[Architecture]] for the diagram.

Deploy in this order:

1. **Terraform:** the IAM role, the DNS records, CloudFront for the assets, and the DynamoDB tables
2. **The engine:** chess-engine-api's "Deploy to EC2" steps launch the instance, move the Elastic IP, build Stockfish 19 and start the engine
3. **The chess server** on the same instance

## Terraform

`terraform/aws-enviroment` sets up three modules:

- **Server** (`modules/server`): the `EC2_Chess_DynamoDB` IAM role and instance profile, allowed only the DynamoDB calls `server/dynamoDB.js` makes (`GetItem`, `PutItem`, `UpdateItem`, `BatchGetItem` and `DeleteItem`) on the two tables, and Route 53 `A` records for `chess` and `engine` pointing at the instance's Elastic IP (`server_ip` in `locals.tf`). The `engine` record was made in the console; `allow_overwrite` lets Terraform take it over.
- **Assets** (`modules/cloudfront`): an ACM certificate for `assets.chess.aws-prac-route53.com` (us-east-1, as CloudFront requires) validated through Route 53, a CloudFront distribution in front of the `aws-prac-chess-s3` bucket's website endpoint (HTTP → HTTPS, TTL 0), and the alias record.
- **DynamoDB** (`modules/dynamodb`): `chess_db` and `user_db` (see [[Data Model|Data-Model]]).

```bash
cd terraform/aws-enviroment
terraform init
terraform plan
terraform apply
```

Run `terraform init` again whenever a module is added. The Route 53 hosted zone, the S3 bucket (us-west-2) and the Elastic IP must already exist; names and the IP are in `locals.tf`.

The tables and the IAM role were made in the AWS console first. Import any that aren't in the state yet (`terraform state list` shows what is), or `apply` fails with "table already exists" or `EntityAlreadyExists`:

```bash
terraform import module.dynamodb_module.aws_dynamodb_table.chess_table chess_db
terraform import module.dynamodb_module.aws_dynamodb_table.user_table user_db
terraform import module.server_module.aws_iam_role.server_role EC2_Chess_DynamoDB
terraform import module.server_module.aws_iam_role_policy.dynamodb_policy EC2_Chess_DynamoDB:EC2_Chess_DynamoDBPolicy
terraform import module.server_module.aws_iam_instance_profile.server_profile EC2_Chess_DynamoDB
```

`terraform plan` should then show no changes for the tables or the role. Both tables have `prevent_destroy`, so Terraform refuses any plan that would delete or replace them.

## The chess server

### Before you start

- The engine is running on the instance.
- The instance has the `EC2_Chess_DynamoDB` instance profile (**EC2 → Actions → Security → Modify IAM role**).
- `dig +short chess.aws-prac-route53.com` prints the Elastic IP (certbot checks it).
- In the Auth0 app, add `https://chess.aws-prac-route53.com/api/auth/callback` to **Allowed Callback URLs** and `https://chess.aws-prac-route53.com/` to **Allowed Logout URLs**, keeping the localhost entries.

### Copy the code

```bash
ssh -i ~/path/to/key.pem ubuntu@<elastic-ip> 'sudo mkdir -p /opt/chess-frontend && sudo chown ubuntu: /opt/chess-frontend'
rsync -av --exclude node_modules --exclude .env --exclude dist --exclude .DS_Store \
  --exclude /.git --exclude /stockfish --exclude /terraform \
  --exclude /client/src/images --exclude /client/src/audio \
  -e "ssh -i ~/path/to/key.pem" ./ ubuntu@<elastic-ip>:/opt/chess-frontend/
```

`package-lock.json` is git-ignored but copied on purpose, so `npm ci` installs the same versions.

### `.env` files

Copy `client/.env` and `server/.env` from your machine, then change these in `server/.env` on the instance:

| Variable | On the instance |
| --- | --- |
| `API_PORT` | `8080` (chess-engine-api has 3001, and nginx forwards to 8080) |
| `AUTH0_CALLBACK_URL` | `https://chess.aws-prac-route53.com/api/auth/callback` |
| `CLIENT_URL` | `https://chess.aws-prac-route53.com/` |
| `ENGINE_URL` | `http://127.0.0.1:3001/v1` |
| `JWT_SECRET` | A new one, so a session made locally can't be used on the live site |

Check `CHESS_ASSESTS_URL` in `client/.env` is the CloudFront url, not `.`. Then `chmod 600 /opt/chess-frontend/server/.env`.

### Install, build and start

```bash
cd /opt/chess-frontend
npm ci
npm run build
cd server && npm ci --omit=dev
cd /opt/chess-frontend
sudo cp deploy/chess.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now chess
curl -s localhost:8080/api/chess/levels
```

The service only runs the server, so restarting it doesn't rebuild the client. It runs as `ubuntu` with `NODE_ENV=production`, which makes the session cookies HTTPS-only. `/api/chess/levels` answers without DynamoDB or Auth0, so it only checks the server is up.

### nginx and HTTPS

```bash
sudo cp deploy/nginx.conf /etc/nginx/sites-available/chess
sudo ln -s /etc/nginx/sites-available/chess /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d chess.aws-prac-route53.com
```

`deploy/nginx.conf` forwards everything to port 8080, passes Socket.IO's WebSocket upgrade through, and allows 10 requests a second per IP (bursts of 40). Its upgrade variable is `$chess_connection_upgrade` because chess-engine-api's site on the same instance already defines `$connection_upgrade`.

### Check it

- Open the site, log in and play a level 8 game. `journalctl -u chess -f` should show no `STOCKFISH FAILED`; if it does, check `curl -s localhost:3001/health`.
- Play a friend game in two browsers to check moves arrive over Socket.IO.
- `sudo systemctl status chess chess-engine-api nginx` shows all three running.

### Make an AMI

Once it works, create an image of the instance (**Actions → Image and templates → Create image**). If the instance is lost, launch from it with the `EC2_Chess_DynamoDB` profile and move the Elastic IP; both services start on boot. Keep the AMI private: it has your `.env` secrets and a Stockfish binary (see [[AI and Stockfish|AI-and-Stockfish]]).

## Updating

```bash
# from your machine: the rsync above

# on the instance
cd /opt/chess-frontend && npm ci && npm run build
cd server && npm ci --omit=dev && sudo systemctl restart chess
journalctl -u chess -f
```

- Changed `deploy/chess.service`? Copy it again and run `sudo systemctl daemon-reload` before the restart.
- Changed `deploy/nginx.conf`? Copy it again and run `sudo nginx -t && sudo systemctl reload nginx`. certbot's HTTPS block lives in the copy in `/etc/nginx/sites-available/chess`, so copying over it removes HTTPS until you run certbot again.
- Changed Terraform (for example the IAM policy)? Run `terraform plan` and `terraform apply` in `terraform/aws-enviroment`.
`