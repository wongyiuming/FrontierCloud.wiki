# Deployment and Configuration

> Current policy (2026-10-07): only Gin/Go may deploy. Default Gin + SQLite; alternative Gin + MySQL. Python application sources are non-executable syntax references; Python test/script drivers target Gin only. Development acceptance is five native nodes (one Master, two Direct, two Relay), never mixed Python/Go. Hosted CI is lightweight and capped at three minutes. See [Engineering and CI](Engineering-and-CI).

## 1. Supported deployment shape

Recommended host requirements:

- Linux;
- Docker Engine;
- Docker Compose v2;
- sufficient disk for `./data`, MySQL, Redis, images, and recovery data;
- valid DNS/certificate conditions before fixing a node into Master/Follower.

Production Web is a single native Go process. Do not horizontally replicate it before a database/distributed mutation-lock design and cross-process regression prove safety. Python deployment is prohibited.

## 2. Minimal Standalone startup

For a fresh HTTP Standalone, build exact committed native source (never apply this blindly to existing data):

Select a reviewed gin_main native release first. Historical main/dev and the
GitHub default main are not supported deployment targets pending consolidation.

```bash
export FRONTIERCLOUD_REVISION="$(git rev-parse HEAD)"
bash scripts/build-native-images.sh "$FRONTIERCLOUD_REVISION"
docker compose up -d --no-build --wait
```

Check status:

```bash
docker compose ps
```

Health:

```bash
curl -fsS http://127.0.0.1/health/live && echo
curl -fsS http://127.0.0.1/health/ready && echo
```

Follow logs:

```bash
docker compose logs -f --tail=200
```

## Database selection

```dotenv
# Default
DB_TYPE=sqlite
COMPOSE_FILE=docker-compose.yaml
# Alternative managed MySQL
# DB_TYPE=mysql
# COMPOSE_FILE=docker-compose.yaml:docker-compose.gin-mysql.yaml
```

Windows uses ; rather than : as the Compose-file separator. Changing .env does
not migrate data; preserve the native store binding and complete offline
transfer/provenance verification first. Default SQLite runs no MySQL service.

## 3. HTTPS and fixed roles

Create `.env`:

```dotenv
TLS_ENABLED=true
SERVER_NAME=media.example.com
```

Default certificate files:

```text
certs/fullchain.pem
certs/privkey.pem
```

Optional path overrides are documented in `.env.example`.

The certificate must match `SERVER_NAME`.

Standalone may run HTTP. A fixed Master or Follower requires certificate-verified HTTPS and fails startup rather than silently downgrading if the TLS requirement is later broken.

## 4. Main Compose services

```text
secrets-init
media-init
updater
web
redis
mysql (optional overlay only)
nginx
stun
```

### secrets-init

Initializes persistent runtime secrets:

- MySQL application password;
- MySQL root password;
- Admin Key;
- metrics Bearer token.

Secrets live in the persistent `runtime_secrets` volume and are not ordinary `.env` settings.

### media-init

Initializes the managed host data tree under `./data` and grants the unprivileged Web process the required permissions.

### web

Runs Gin/Go business/control logic, Admin, catalog, playback metadata, lyrics, cluster control, and observability.

Production Web must remain one native process; no Python interpreter, test suite or test dependencies are packaged into Web.

### updater

Owns Web-managed release build/replace, upgrade, rollback, maintenance state, and cluster distribution.

### mysql / redis

SQLite stores durable business and cluster facts by default; MySQL is the sole alternative. Redis is runtime cache/coordination and is not the sole durable store for business truth.

The 2026-10-08 development security repair uses Go 1.26.8 for both Web and
Updater builds. Rebuild the actual binary to replace embedded vulnerable Go
1.26.0; changing an image label is insufficient. x/crypto and quic-go dependency
patches are included, without adding QUIC or SSH product services.

The repaired default Redis is capped at 128 MiB maxmemory / 256 MiB container,
with noeviction. Security-counter/session eviction is not a safe pressure fix;
write refusal fails account admission closed. Credential admission is atomic:
60/min globally, 20/min IP/action, 10/min normalized account/action. Captcha
creation is independently capped at 200/min globally and 20/min IP. Correct
captchas do not bypass budgets. Only one password calculation may run; busy
requests immediately receive 429 + Retry-After. Outline SVG removes plaintext
answer disclosure but is not claimed to resist OCR.

MEDIA_CATALOG_CACHE_TTL defaults to 300 seconds (0 disables, max 86400) for
the repaired bounded process-local catalog cache. See [Architecture](Architecture).
These are development repairs pending application promotion/deployment, not a
claim that already-running production binaries have changed.

### nginx

Public HTTP/HTTPS entry point for TLS, proxying, static resources, maintenance behavior, IP edge enforcement, and internal endpoint request-size boundaries.

### stun

Provides the STUN service required by WebRTC observation.

## 5. Persistent state

Important persistent locations:

```text
./data                 media, lyrics, recordings, temporary recovery data
mysql_data             optional MySQL durable state
./data/frontiercloud.db  default SQLite store (exact configured path is authoritative)
redis_data             Redis runtime state
runtime_secrets        Admin/MySQL/metrics secrets
updater_control        Web-to-Updater control channel
maintenance_state      release maintenance state
```

Normal shutdown:

```bash
docker compose down
```

preserves named volumes.

This is destructive:

```bash
docker compose down --volumes
```

It removes database/secret volumes and is not a normal upgrade or troubleshooting step.

## 6. Common environment settings

`.env.example` is the supported configuration contract. Common entries include:

```dotenv
TLS_ENABLED=true
SERVER_NAME=media.example.com
INSTANCE_NAME=frontiercloud
LOG_LEVEL=INFO
LOG_FORMAT=json
MYSQL_DATABASE=office_automation
MYSQL_USER=media_admin
WEBRTC_STUN_PORT=3478
PUBLIC_BIND_ADDRESS=0.0.0.0
```

Use:

```dotenv
PUBLIC_BIND_ADDRESS=::
```

only when the host/network are intentionally prepared to publish IPv6.

## 7. Optional GitHub release-verification token

On the Master, a least-privilege read-only token can be configured as:

```dotenv
GITHUB_API_TOKEN=...
```

It is used only server-side for GitHub REST release verification. FrontierCloud also caches verification results and backs off on 403/429 rate limiting. Current verification failure never authorizes a new upgrade from stale evidence.

## 8. Reading generated secrets

Admin Key:

```bash
docker compose exec -T web sh -c 'cat /run/frontiercloud-secrets/admin_key'
```

Metrics token:

```bash
docker compose exec -T web sh -c 'cat /run/frontiercloud-secrets/metrics_token'
```

MySQL application password:

```bash
docker compose exec -T web sh -c 'cat /run/frontiercloud-secrets/mysql_password'
```

Do not paste these values into public logs, issues, PRs, or screenshots.

## 9. First Admin access

Rapidly click the second half of the home logo five times to enter the Admin Key. Rapidly click the first half five times to force a UI cache refresh.

Admin supports:

- replacing the long-term key with a random or confirmed custom key;
- single-use temporary keys;
- 15 / 30 / 60 / 120 minute sliding temporary sessions;
- persistent sessions with a default 180 minute inactivity window.

Replacing the long-term key invalidates other Admin sessions and unused temporary keys.

## 10. Role initialization

Recommended order for the first cluster deployment:

```text
1. Start every node successfully as Standalone
2. Enable HTTPS and verify certificates/DNS
3. Fix the intended business node as Master
4. Fix resource nodes as Followers
5. Pair Followers to the Master
6. Verify active relationships and recent heartbeat
7. Configure Storage and/or Backup
8. Wait for Desired == Observed
9. Test upload, playback/download, Backup, and release status
```

Do not operate a Follower as an independent second business Master.

## 11. Storage configuration

Storage capacity has two distinct dimensions:

```text
physical filesystem capacity
FrontierCloud logical allocation
```

Admin presents physical used/total separately from FrontierCloud used/allocated. A member may have logical allocation remaining but still be unwritable because real filesystem space, reservations, health, or relationship state make placement unsafe.

The Master Local member is `primary`. Follower Storage transport may be Direct or Relay.

Changing Direct/Relay mode is blocked while durable upload reservations exist, because transport meaning must not change mid-upload.

## 12. Media upload placement

Admin media upload starts with **no site type selected**. The operator must explicitly choose:

- `primary` — Master Local;
- `direct` — eligible Direct Followers;
- `relay` — eligible Relay Followers.

The operator does not choose a specific Follower for Direct/Relay. An existing immediate folder keeps its owner and fails closed when that owner is unavailable/full. A new immediate folder independently chooses among ready members of the selected type using allocation pressure, reservations, physical availability, health, and writable state. Child folders are separate affinity units.

## 13. Lyrics paths

Managed lyric layout is bounded:

```text
lyrics/<file>.lrc
lyrics/<category>/<file>.lrc
lyrics/<category>/<subdir>/<file>.lrc
```

Two directories below `lyrics` is the maximum.

`lyrics/default.lrc` is runtime-generated internal fallback content. Do not add it back to Git tracking under `data/`; the repository source contract intentionally keeps runtime `data/` outside releases.

## 14. Backup configuration

Backup is configured independently from Storage. An enabled Backup setting becomes effective only after the Follower reports the observed state.

Backup transfers use authenticated internal endpoints and bounded chunks. The dedicated Nginx Backup route accepts the application control-message size needed for encoded chunks instead of inheriting the smaller generic control limit.

Backup is a business recovery artifact, not live SQL replication or automatic failover.

## 15. Health and metrics

Liveness:

```text
/health/live
```

Readiness:

```text
/health/ready
/health
```

Prometheus-compatible metrics:

```text
/metrics
```

The metrics endpoint requires the generated Bearer token.

## 16. Logging

Services log to stdout/stderr. Typical commands:

```bash
docker compose logs -f web
docker compose logs -f updater
docker compose logs -f nginx
docker compose logs -f mysql
docker compose logs -f redis
```

FrontierCloud does not deploy a monitoring/logging platform, dashboard, collector, or alert rules on its own.

## 17. Production release flow

Do not update production by manually checking out arbitrary commits on every node.

Normal path:

```text
dev change
 -> exact dev push CI
 -> reviewed same-repo dev -> main PR
 -> merge
 -> release verifier proves provenance/tree/CI
 -> Admin starts upgrade
 -> Master build/replace
 -> Follower distribution
 -> cluster convergence
```

After a release PR merges, fast-forward `dev` to the resulting `main` merge commit before continuing development.

## 18. Backup the system as one recovery set

At minimum, preserve together:

```text
MySQL
./data
runtime_secrets
```

Restoring only the database or only the filesystem can create catalog/filesystem drift. Treat these as one recovery asset set.

## 19. Unsupported shortcuts

Do not use these as routine administration:

- `docker compose down --volumes` for upgrades;
- direct `rm`/`mv` on managed media to bypass catalog operations;
- manual Schema Generation edits;
- blind SQL table drops to fix migration errors;
- multiple Web workers as a performance tweak;
- direct business writes on Followers;
- resurrecting Compute Worker configuration from historical tables.
