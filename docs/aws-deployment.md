<!--
Change log:
[#001] 2026-07-03 — Sumeet — File created. Admin runbook to migrate Unveilix Support to AWS
        (single EC2 + Docker Compose + Traefik, Postgres in a container, attachments in S3).
-->

# Unveilix Support — AWS Deployment Runbook

Hand-off guide for the admin deploying **Unveilix Support** to AWS. Follow the parts in order.
Values in `<ANGLE_BRACKETS>` are things **you** fill in for this environment.

## What this deploys

Everything runs as Docker containers on **one EC2 instance**:

```
  DNS (3rd-party)  ──►  Elastic IP  ──►  EC2 instance (Docker Compose)
  *.support.unveilix.ai                    ├─ traefik    → TLS termination + Let's Encrypt
                                           ├─ frontend   → dashboard.support.unveilix.ai
                                           ├─ backend    → api.support.unveilix.ai
                                           ├─ db (Postgres 18)  → EBS-backed volume
                                           └─ adminer    → adminer.support.unveilix.ai
  Attachments ─────────────────────────►  AWS S3 bucket (private)
```

- **Base domain:** `support.unveilix.ai`
- **Database:** PostgreSQL 18 in a container (data on an EBS volume)
- **Attachments:** AWS S3 (private bucket; files stream through the API, not public URLs)
- **TLS:** Traefik + Let's Encrypt (free, auto-renew) — uses the **TLS-01 challenge on port 443**

## Prerequisites checklist

Before starting, have these ready:

- [ ] An EC2 instance, **t3.medium (4 GB RAM) recommended**, min t3.small (2 GB). OS: Amazon Linux 2023 or Ubuntu 22.04+.
- [ ] SSH access to the instance.
- [ ] An **AWS S3 bucket** (note its exact name and region).
- [ ] Ability to create an **IAM user** (or ask whoever can).
- [ ] The DNS records below handed to **whoever manages `unveilix.ai` DNS**.
- [ ] A **real email address** for Let's Encrypt (an `@example.com` will be rejected).

---

## Part A — Reserve the IP and hand off DNS

1. In EC2 → **Elastic IPs**, allocate an Elastic IP and **associate it** with the instance. Note it as `<ELASTIC_IP>`.
   (An Elastic IP keeps the address stable across stop/start. Small hourly charge, ~$3.60/mo.)

2. Send the DNS owner this record (wildcard is simplest):

   ```
   *.support.unveilix.ai    A    <ELASTIC_IP>    TTL 300
   ```

   If they prefer explicit records instead of a wildcard, use these four:

   ```
   dashboard.support.unveilix.ai   A   <ELASTIC_IP>
   api.support.unveilix.ai         A   <ELASTIC_IP>
   adminer.support.unveilix.ai     A   <ELASTIC_IP>
   traefik.support.unveilix.ai     A   <ELASTIC_IP>
   ```

3. Wait until DNS resolves before doing Part F (Traefik needs it to issue certs). Check with:
   `dig +short api.support.unveilix.ai` → should return `<ELASTIC_IP>`.

## Part B — Security group

Inbound rules on the instance's security group:

| Port | Source | Purpose |
|------|--------|---------|
| 22   | your office/admin IP only | SSH |
| 80   | `0.0.0.0/0` | HTTP (redirects to HTTPS + Let's Encrypt) |
| 443  | `0.0.0.0/0` | HTTPS |

**Do not** open 5432 (Postgres) or 8000 (backend) — they're only reachable inside the Docker network.

## Part C — Install Docker on the instance

**Amazon Linux 2023:**
```bash
sudo dnf update -y
sudo dnf install -y docker git
sudo systemctl enable --now docker
sudo usermod -aG docker $USER   # then log out and back in
# Compose plugin:
sudo mkdir -p /usr/local/lib/docker/cli-plugins
sudo curl -SL "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64" \
  -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```

**Ubuntu 22.04+:**
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER   # then log out and back in
```

Verify: `docker --version` and `docker compose version`.

Create the shared network (once):
```bash
docker network create traefik-public
```

## Part D — S3 bucket + IAM user

1. Confirm the bucket has **Block Public Access = ON** (keep it private — the app streams files through the API).

2. Create an IAM user (programmatic access) with this least-privilege policy — replace the bucket name:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Action": ["s3:PutObject", "s3:GetObject", "s3:HeadObject", "s3:DeleteObject"],
       "Resource": "arn:aws:s3:::<BUCKET_NAME>/*"
     }]
   }
   ```

3. Save the **Access key ID** and **Secret access key** for the `.env` (Part G).

> Hardening option (optional): instead of an IAM user + long-lived keys, attach an **IAM role** to the
> EC2 instance. That requires a one-line change to `backend/app/core/storage.py` (drop the explicit
> keys so boto3 uses the instance role). Ask the dev if you want this; the default below uses keys.

## Part E — Get the code onto the instance

```bash
git clone git@github.com:sumeetrathi-ai/Unveilix-Support-Site.git ~/app
cd ~/app
```
(Use the branch/tag the dev tells you to deploy.)

## Part F — Start Traefik (one-time)

Traefik is the public entrypoint (TLS + routing). Set its env vars **in the shell**, then start it:

```bash
cd ~/app
export DOMAIN=support.unveilix.ai
export EMAIL=<YOUR_REAL_EMAIL>            # for Let's Encrypt (NOT @example.com)
export USERNAME=admin                     # login for the Traefik dashboard
export PASSWORD=<PICK_A_STRONG_PASSWORD>
export HASHED_PASSWORD=$(openssl passwd -apr1 "$PASSWORD")

docker compose -f compose.traefik.yml up -d
```

Traefik will obtain certificates automatically the first time each hostname is hit (needs port 443 open and DNS resolving).

## Part G — Create the production `.env`

```bash
cd ~/app
cp .env.production.aws.template .env
```

Edit `.env` and fill in every `<...>` placeholder. Generate each secret with:
```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

**Exactly what to set** (see the "Values reference" table at the bottom for details):

| Variable | Set to |
|----------|--------|
| `DOMAIN` | `support.unveilix.ai` (already set) |
| `SECRET_KEY` | a generated random value |
| `FIRST_SUPERUSER_PASSWORD` | a strong password — **must equal** `SEED_ADMIN_PASSWORD` |
| `SEED_ADMIN_PASSWORD` | same value as `FIRST_SUPERUSER_PASSWORD` |
| `SEED_CLIENT_PASSWORD` | a strong password |
| `POSTGRES_PASSWORD` | a generated random value |
| `S3_ENDPOINT_URL` | `https://s3.<REGION>.amazonaws.com` |
| `S3_REGION` | your bucket's region, e.g. `us-east-1` |
| `S3_BUCKET` | the bucket name |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | the IAM user's keys from Part D |

`.env` is gitignored — never commit it.

## Part H — Build and deploy

```bash
cd ~/app
docker compose -f compose.yml build
docker compose -f compose.yml up -d
```

On startup the `prestart` step **automatically runs database migrations (`alembic upgrade head`)
and seeds** the initial admin + demo data. This is expected and idempotent — safe to re-run on
every deploy. The frontend build automatically bakes `https://api.support.unveilix.ai` from `DOMAIN`.

Watch it come up:
```bash
docker compose -f compose.yml logs -f
docker compose -f compose.yml ps
```

## Part I — Verify

- [ ] `https://api.support.unveilix.ai/api/utils/health-check/` returns `true` / 200.
- [ ] `https://dashboard.support.unveilix.ai` loads with a valid padlock (real cert).
- [ ] Log in as `sumeet@unveilix.ai`.
- [ ] **Upload an attachment on a ticket, then confirm the object appears in the S3 bucket.**
      This is the real proof that storage is wired to AWS S3 (not local disk).
- [ ] `https://adminer.support.unveilix.ai` and `https://traefik.support.unveilix.ai` load
      (Traefik dashboard prompts for the basic-auth login from Part F).

## Part J — Day-2 operations

- **Redeploy after a code update:**
  ```bash
  cd ~/app && git pull
  docker compose -f compose.yml build
  docker compose -f compose.yml up -d
  ```
- **Change an env value:** edit `.env`, then `docker compose -f compose.yml up -d` (recreates affected services).
- **Database backups:** the Postgres data lives on the instance's EBS volume. **Set up scheduled EBS
  snapshots** (AWS Backup or a snapshot lifecycle policy). Optional logical backup:
  `docker compose -f compose.yml exec db pg_dump -U postgres app > backup.sql`
- **Attachments** are already durable in S3 (enable versioning on the bucket if you want extra safety).
- **Logs:** `docker compose -f compose.yml logs -f backend` (or `frontend` / `db`).

---

## Values reference

| Variable | Where it comes from | Example |
|----------|--------------------|---------|
| `DOMAIN` | fixed for this app | `support.unveilix.ai` |
| `STACK_NAME` | fixed | `unveilix-support` |
| `ENVIRONMENT` | fixed | `production` |
| `SECRET_KEY` | generate | `token_urlsafe(32)` output |
| `FRONTEND_HOST` | fixed | `https://dashboard.support.unveilix.ai` |
| `BACKEND_CORS_ORIGINS` | fixed (add more origins comma-separated) | `https://dashboard.support.unveilix.ai` |
| `FIRST_SUPERUSER` | fixed | `sumeet@unveilix.ai` |
| `FIRST_SUPERUSER_PASSWORD` | choose (== `SEED_ADMIN_PASSWORD`) | strong password |
| `SEED_ADMIN_PASSWORD` | same as above | strong password |
| `SEED_CLIENT_PASSWORD` | choose | strong password |
| `POSTGRES_SERVER` | fixed (container name) | `db` |
| `POSTGRES_PORT` / `POSTGRES_DB` / `POSTGRES_USER` | fixed | `5432` / `app` / `postgres` |
| `POSTGRES_PASSWORD` | generate | `token_urlsafe(32)` output |
| `STORAGE_BACKEND` | fixed | `s3` |
| `S3_ENDPOINT_URL` | your region | `https://s3.us-east-1.amazonaws.com` |
| `S3_REGION` | your bucket region | `us-east-1` |
| `S3_BUCKET` | your bucket name | `unveilix-support-uploads` |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` | IAM user (Part D) | from AWS |
| `DOCKER_IMAGE_BACKEND` / `DOCKER_IMAGE_FRONTEND` | fixed | `unveilix-support-backend` / `-frontend` |

## Troubleshooting

- **Cert not issued / browser warning:** DNS must resolve to `<ELASTIC_IP>` and port 443 must be open
  *before* the first request. Check `docker compose -f compose.traefik.yml logs traefik` for ACME errors.
- **Frontend loads but API calls fail (CORS):** confirm `BACKEND_CORS_ORIGINS` and `FRONTEND_HOST` exactly
  match `https://dashboard.support.unveilix.ai` (no trailing slash).
- **Attachments fail to upload:** the backend refuses to start if `STORAGE_BACKEND=s3` and any of
  `S3_ENDPOINT_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET` are missing — check `.env`.
  Also verify the IAM policy covers the four S3 actions on the bucket.
- **Backend "changethis" error:** `SECRET_KEY` / `POSTGRES_PASSWORD` / `FIRST_SUPERUSER_PASSWORD` must not
  be left as `changethis` in production — the app hard-fails on that.
