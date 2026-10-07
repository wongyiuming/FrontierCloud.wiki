# Offline Follower migration to Gin + SQLite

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
