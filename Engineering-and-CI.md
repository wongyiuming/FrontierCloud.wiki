# Engineering and CI

> Current policy (2026-10-07): only Gin/Go may deploy. Default Gin + SQLite; alternative Gin + MySQL. Python application sources are non-executable syntax references; Python test/script drivers target Gin only. Development acceptance is five native nodes (one Master, two Direct, two Relay), never mixed Python/Go. Hosted CI is lightweight and capped at three minutes. See [Engineering and CI](Engineering-and-CI).

## Authorized Git topology

Current reconstruction work belongs to gin_dev, promoted only by reviewed
same-repository gin_dev -> gin_main PR. dev -> main remains the canonical pair
pending separately authorized consolidation. Both permit only native artifacts.
Do not create any new branch, commit directly to release branches, force-push,
or force-rewrite canonical history. After promotion, fast-forward its development
branch to the merge commit.

Read ARCHITECTURE.md and CONTRIBUTING.md first. A cluster has one business Master;
Web is a single native process; media mutations share the durable lock/journal
model. Python app/ and updater/server.py are syntax reference only, never deployable.
Keep relevant examples aligned without promising Python execution.

## Hosted CI: three-minute hard boundary

Every parallel job has timeout-minutes <= 3, without serial needs chains.
scripts/check_ci_budget.py rejects Docker builds, database/fleet/browser
acceptance and background evasions. Do not raise this budget. The lightweight
scripts/test-ci-source.sh checks native policy, canonical schema assets, English
comments, source/JS syntax and deterministic JS smoke tests.

Exact source SHA/newest push CI and reviewed-tree promotion checks remain
required. A successful local test is not published CI evidence. Heavy acceptance
is deliberately external to GitHub Actions.

## Development-host validation

Use the prepared Linux Docker development host, fresh namespaces/ports/volumes,
private CA and verified HTTPS. Do not reuse or stop a deployed node. Web fleet
fixtures are limited to one CPU, and heavy scripts run serially.

```bash
bash scripts/test-native-api.sh
bash scripts/test-go-deployment.sh
bash scripts/test-go-business.sh
bash scripts/test-native-default.sh
bash scripts/test-go-updater.sh
bash scripts/test-native-matrix.sh
bash scripts/test-native-release.sh
```

test-native-api uses Python stdlib to start and test real Gin binaries for SQLite
and MySQL. It accepts no existing production target URL. Native Go packages cover
transactions, auth/CSRF, media mutations, lyrics, recording/quota, nodes, backups,
release/updater and crash recovery. Python tests must not import FastAPI,
SQLAlchemy or application Python services.

The matrix is exactly five native nodes: one Master, two Direct and two Relay.
Run both Go/SQLite and Go/MySQL Master rounds; Followers alternate database
drivers. Release matrix retains whole-manifest upgrade/rollback, live agent,
business transport and persistent identity/restart checks. No Python/Go mixed
fleet, FastAPI application tests or ten-node acceptance remains.

Browser tests run separately on the development/test driver, never in Web or
hosted CI. Playback regression includes natural 07-to-08, append/remove
serialization, silent exact-offset retries, abort and in-place waiting.
Optional private media fixtures must not enter Git.

## Documentation ownership

README is the entry point; ARCHITECTURE defines invariants; CONTRIBUTING defines
process; docs/ contains focused contracts/audits. This live Wiki is a separate
repository, not an in-repo docs/wiki tree. Historical audits remain historical
and do not authorize retired Python commands or claim current validation passed.
