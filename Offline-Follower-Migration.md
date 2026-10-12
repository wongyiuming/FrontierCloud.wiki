# Offline Follower migration to Gin + SQLite

> Historical Gin migration record. This page records the
> former Gin transition and updater. For the recoverable Python/FastAPI
> edition use [Deployment and Configuration](Deployment-and-Configuration)
> and the [operator recovery guide](https://github.com/wongyiuming/FrontierCloud/blob/main/docs/operator-recovery.md).
> Python and Gin databases and private node identities are not interchangeable.


This is a one-time operator workflow for an existing legacy Follower, not a
supported Python deployment, an ordinary upgrade, or an `.env` database toggle.
Keep the original node ID, encrypted private key, upstream credentials,
active/revoked relationships, media IDs, quota/usage and all historical rows.
Never replace its identity or re-pair it merely to bypass admission checks.

1. Save original MySQL, exact Compose configuration, secrets and media off-host.
   An online media precopy is not the final frozen proof. Restore it independently
   on an egress-isolated development fixture.
2. Fence public access and stop legacy Web/Updater/filesystem writers. Preserve
   final raw SQL/config/secrets/Redis and synchronize any physical delta.
3. If legacy accounting is inconsistent, compare the Master's publication and
   upload intents with local intent tables and exact staging bytes. Preserve
   raw SQL and staging bytes before any correction. An explicitly audited,
   exact-condition transaction may repair only proved abandoned reservations;
   leave original usage/quota and published media unchanged. Quarantine rather
   than delete unregistered staging bytes. The converter still rejects drift.
4. Capture `follower-migration snapshot` on the stopped source and an independent
   restoration of the final backup. Exact 34-table row/DDL digests, complete
   file/mode digests, secrets and original role/identity must agree.
5. Run `follower-to-sqlite` into an empty distinct data root with the pinned
   restored-proof SHA. It verifies typed rows/NULLs/generated values/next IDs,
   SQLite integrity, an independent SQLite recovery file, all files and secrets,
   then grants only the original Follower a native receipt under closed maintenance.
   Same-filesystem media hardlinks conserve space but are never a recovery backup.
6. Adopt existing media receipts under the original relationship. Existing
   recordings require the paired Master's signed inventory: briefly fence the
   Master only with permission, export, resume it immediately with an independent
   watchdog, and adopt within the signature's 30-minute validity. Do not fabricate
   recording SQL or signatures.
7. Verify privately behind an independent maintenance responder before reopening.
   Keep all old containers/data for recovery. After public SQLite writes, frozen
   MySQL is stale; a blind restart would lose new state and is prohibited.

Historical cold-backup chunks must remain byte-exact even when their logical
payload is already incomplete or in an older format. A valid chunk checksum is
not proof of a restorable business backup. Report such pre-existing limitations;
never invent missing lyric text, delete unrelated Master rows, or weaken the
backup verifier to make an old generation appear healthy.

Deployment stays Gin-only; Python may drive operator scripts/tests outside the
runtime images. Full validation uses five native nodes with SQLite and MySQL.

## Production completion, 2026-10-07

The remaining legacy Relay retained its original identity and paired relationship
without rejoining or reuploading. All 34 source tables were transferred with exact
typed-row proof. Its 679 media files (23,252,100,456 bytes), three Master-signed
recordings (4,211,100 bytes), original seven secrets, quota/usage, IP security and
WebRTC records were preserved. All 679 Master media ETags matched physical SHA256.
The final independently restored source inventory matched the frozen source
inventory exactly, including DDL, rows, file modes and secrets. Final native
SQLite/control/configuration recovery copies were also verified off-host.

Large physical adoption requires an explicit scan budget: the default remains
300 seconds, and the validated operator range is 1 through 1800 seconds. This
does not remove the closed maintenance lease or identity/accounting checks.
MySQL's metadata reader uses session-only `information_schema_stats_expiry=0`
before the read lock to avoid stale next-ID metadata; it does not reset counters
or alter global server settings. A temporary global workaround on this incident's
older pinned conversion CLI was restored to its original value before old MySQL
was stopped. The original container/volume and frozen backups remain retained.

Production Master, Direct and Relay subsequently deployed genuine reviewed merge
`3345782bc318f718b665ba6f61b1551fc5135de3`, from [PR #72](https://github.com/wongyiuming/FrontierCloud/pull/72).
All three now use Gin + SQLite. A normal authenticated Admin upgrade transaction
completed with all application and Updater SHAs equal and all states `success`.
The two original Followers remain online. Six representative original Relay
objects passed twelve first/last Range byte comparisons through the real Master
Relay transport. This sampling supplements full offline hashes; it is not an
all-object live throughput test.

The initial native migration revisions had idle control stores with no previous
release. Their original control volumes were retained, and new baseline control
stores were initialized by the genuine published native daemon, not fabricated
JSON. The normal release transaction then established convergence. No previous
verified published release is invented to enable a rollback button. Future
upgrades must continue to pass native source/CI and schema safety checks.

All three original cold-backup byte sequences remain preserved. Two pre-existing
legacy JSONL generations have 359 unlinked lyric registry entries without payloads;
no linked lyric payload was missing in those inspected generations. Another
generation uses a legacy format. Their logical native restorability is not
certified; this limitation is independent of the verified full SQL/files and
native SQLite recovery copies.
