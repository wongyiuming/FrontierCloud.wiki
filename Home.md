# FrontierCloud Wiki

> Current policy (2026-10-07): only Gin/Go may deploy. Default Gin + SQLite; alternative Gin + MySQL. Python application sources are non-executable syntax references; Python test/script drivers target Gin only. Development acceptance is five native nodes (one Master, two Direct, two Relay), never mixed Python/Go. Hosted CI is lightweight and capped at three minutes. See [Engineering and CI](Engineering-and-CI).

FrontierCloud provides media catalogs, continuous MP3 audio, lyrics, karaoke,
transactional media management and a resource-node cluster. One Master owns
business truth; Followers supply Storage/Backup over Direct or Relay transport.
It does not provide dual-Master HA, leader election or automatic failover.

Gin/Go runs Web, initialization, migration and the restricted updater. Redis,
Nginx, coturn and browser HTML/CSS/JavaScript retain their roles. Python sources
are kept only to compare syntax, without runnable support or deployment permission.

As of the 2026-10-08 audit, use the reviewed gin_main native release line.
GitHub still defaults to historical main; main/dev have not been consolidated
and their old Python deployment recipes are unsupported. The security/cache/test
repairs described in [Audit and Validation](Audit-and-Validation) are development
changes, not already-deployed production changes.

## Navigation

- [Architecture](Architecture)
- [Deployment and Configuration](Deployment-and-Configuration)
- [Cluster and Resource Model](Cluster-and-Resource-Model)
- [Media and Storage](Media-and-Storage)
- [Playback Continuity](Playback-Continuity)
- [Operations and Troubleshooting](Operations-and-Troubleshooting)
- [Release and Database Migrations](Release-and-Database-Migrations)
- [Engineering and CI](Engineering-and-CI)
- [Command Reference](Command-Reference)
- [Audit and Validation](Audit-and-Validation)

## Repository and release boundaries

Four authorized refs remain: gin_dev -> gin_main and dev -> main. These are
provenance pairs, not Python/Go selections. New branches and force-rewrites are
prohibited. Consolidation requires a separate owner decision; merging code is
not deployment permission. Release artifacts require exact reviewed source/tree
and newest successful source push CI.

The Wiki is its own Git repository at FrontierCloud.wiki.git. Do not track
docs/wiki in the main source repository. Focused engineering contracts/audits
remain in docs/; ARCHITECTURE.md and CONTRIBUTING.md own cross-cutting policy.
