# Audit and Validation

> Current policy (2026-10-07): only Gin/Go may deploy. Default Gin + SQLite; alternative Gin + MySQL. Python application sources are non-executable syntax references; Python test/script drivers target Gin only. Development acceptance is five native nodes (one Master, two Direct, two Relay), never mixed Python/Go. Hosted CI is lightweight and capped at three minutes. See [Engineering and CI](Engineering-and-CI).


## Historical: September 2026 four-area review

The current review covers functionality, performance, security and audit behavior. Priority means operational urgency for this project; it is not a CVSS score.

| Direction | P0 | P1 | P2 | P3 |
|---|---:|---:|---:|---:|
| Functionality | 0 | 2 | 7 | 1 |
| Performance | 0 | 0 | 1 | 0 |
| Security | 0 | 1 | 2 | 0 |
| Audit | 0 | 0 | 1 | 0 |
| Total | 0 | 3 | 11 | 1 |

No P0 was demonstrated in the reviewed scope. That statement is bounded evidence, not a claim that the project is vulnerability-free. The repository report records each finding, reproduction, repair and remaining limitation.

## Development repairs (2026-10-08; not deployed)

On top of reviewed native release 3345782, gin_dev repairs captcha answer
disclosure and unbounded password admission, restores bounded catalog caching,
updates Web/Updater builders to Go 1.26.8 and patches dependencies. Default Redis
is bounded with noeviction. No Admin-Key bypass was demonstrated; the old Go
HTTP/2 DoS finding requires a malicious trusted peer. Production remains on its
previous published binaries until separately authorized release/deployment.

Real MySQL business and Redis account/API/process checks passed, as did real Gin
HTTP on SQLite (6) and MySQL (6). Lightweight Python discovery has 95 cases:
89 execute without native fixtures and the six-case HTTP class is reported
separately. All five JS smoke entry points and static JS syntax passed. Actual
Compose checks cover both store selections, including Redis's exact 256 MiB
container / 128 MiB maxmemory / noeviction contract. Full Go race/unit execution
has saved JSON events: final unit 28 passed packages / 605 test-pass events /
14 test skips; real-Redis/Compose race 28 packages / 614 test-pass events / five
test skips. Nested events are not top-level test definitions, overlapping runs
must not be summed, and no-test package skips are reported separately. The five
race skips are one subprocess fixture helper and four real Engine/fleet/updater
gates, not hidden acceptance passes.

govulncheck v1.8.0 source and both binary scans found zero reachable
vulnerabilities / zero vulnerable imported packages. One module-level warning
remains for unused x/crypto/openpgp
[GO-2026-5932](https://pkg.go.dev/vuln/GO-2026-5932), which has no fixed version;
the application uses scrypt, not OpenPGP. Do not claim all module alerts vanished.

The frozen source ledger has 552 original test identifiers: four reviewed,
explicitly adapted cache replacements and five unchanged audio-profile assertion
sets moved into unittest discovery. Remaining 543 rows await assertion review;
matching test totals cannot prove historical business coverage.

This targeted repair did not rerun full five-node whole-release upgrade/rollback,
real Updater Engine replacement/default bootstrap or real Chromium gates. Prior
acceptance below is evidence for its recorded source, not the new candidate.
Source/docs repairs are not proof of hosted CI, PR merge or production rollout.
See the native source's docs/audits/2026-10-08-native-repairs.md and
[Engineering and CI](Engineering-and-CI) for scopes and promotion gates.

## Prior fixed-source native acceptance (2026-10-07)

The fixed candidate `6364c1501d4b9d87547d157fee668f14bf69ba0a` passed bounded
external acceptance on the development host: Go race/business tests against
real MySQL/Redis, actual native default bootstrap/restart for both stores,
five-node control/business validation for SQLite and MySQL, five-node whole
release upgrade and rollback, and native Updater handoff/rollback for both stores.
The full fleet run was serial and resource-capped, not hosted CI. The old ten
`fc-dev-host-*` containers were removed; their data and volumes were retained.
Their old automatic reconciliation service was stopped.

The five-node business matrix took 566.927 seconds, whole-fleet release matrix
2109.388 seconds, and the final MySQL native-Updater gate 1033.992 seconds.
Those durations belong to development acceptance, not the three-minute CI.
Production migration is separately gated on independently restored final SQL,
configuration/secrets and full physical file digests; a green fleet test does
not substitute for production-data recovery proof.

## Historical persistent development environment (retired)

Before the historical section below: production completion on 2026-10-07 is
recorded in [Offline Follower Migration](Offline-Follower-Migration). Latest
source `c34d9e8f270522e82d6d6da95385a84377585565` passed full Go race and source checks,
immutable native builds, and independent production-data restoration/conversion.
Its reviewed Gin release [PR #72](https://github.com/wongyiuming/FrontierCloud/pull/72)
merged as `3345782bc318f718b665ba6f61b1551fc5135de3` with identical source tree.
Exact source push CI [#866](https://github.com/wongyiuming/FrontierCloud/actions/runs/37607703542)
took about 15 seconds, and publication validation
[#867](https://github.com/wongyiuming/FrontierCloud/actions/runs/37607993767) about
nine seconds. Every hosted job retains a hard timeout of at most three minutes;
heavy fleet, database, Docker, race and browser acceptance ran on development,
not GitHub Actions.

The Master's published playback assets were fetched over actual verified public
HTTPS and matched the exact reviewed Git blobs. The original-file accelerated
Chromium evidence reproduces the old 07-to-08 append/remove race and full repaired
08 segment, plus silent exact-offset recovery after a forced outage. This is not
a physical mobile-carrier or real-time listening acceptance claim. A client must
reload to leave any old in-memory player session after deployment.

During operator rollout, initializer execution first encountered the native
maintenance fence and was retried only after native resume while an independent
public fence stayed closed. A separate Master transport check found its historical
Compose labels referenced a private acceptance override, unlike the running
container's public bindings. The exact captured 80/443 bindings were restored
and verified TLS health passed. The main rollout interruption was approximately
10:38:50–10:42:08 UTC. These were operator sequencing/configuration issues; no
business database rewind, identity replacement or secret rotation occurred.
Subsequent node rollout explicitly compared captured public bindings before
switching. All five release-managed services now use the same Go revision,
including the Master's previously stopped legacy initializer containers.

The development environment is a retained private-CA HTTPS cluster:

```text
1 Master
3 Direct Followers
6 Relay Followers
```

Each logical node owns an isolated Docker daemon. This preserves the normal Compose container names and lets the released Updater replace only that node's services. Web continues to run as its unprivileged production UID; root is limited to host provisioning, CD and bounded fault injection.

The real-data import used normal Admin upload reservations and finalization rather than copying managed files into place. It created:

| Type | Objects |
|---|---:|
| MP3 | 671 |
| MP4 | 668 |
| Distinct LRC | 360 |
| Total | 1,699 |

The imported payload total is 16,249,624,613 bytes. Local, Direct and Relay placements are all represented. Media names and payloads remain development data and are not published in the repository or Wiki.

## Historical release and CD evidence

Starting with all ten nodes at `b20db44`, the normal Admin **upgrade and distribute** transaction converged every application and Updater runtime to `3f4ea30`. The normal rollback transaction then returned all ten to `b20db44`. The persistent CD reconciliation service subsequently called **upgrade and distribute** and restored all ten to `3f4ea30`.

The historical CD ran as a root-owned system service every ten minutes. It does not write Git state directly as a deployment shortcut. It logs into the Master through verified HTTPS, calls the public Admin release transaction, and verifies ten-node convergence. New upgrades fail closed unless the current `main` has the required merged `dev -> main` provenance and successful exact-`dev` CI.

## Historical acceptance scope

The candidate passed local unit/runtime discovery, Linux unit/runtime discovery, Node browser-support smoke, real Chromium playback/karaoke, private-CA positive validation, unknown-CA and hostname-mismatch negative validation, Direct/Relay streaming, recording, lyrics, backup and rollback/CD exercises. The persistent environment also runs bounded concurrent Range reads and recoverable Web, Redis and MySQL fault tests.

The bounded real-data run completed 1,200 concurrent 1 MiB Range reads with 48 workers and no byte/status failures. On the shared physical host it measured 168.84 requests/s, p50 186.43 ms and p95 557.27 ms. These figures are useful for detecting regressions on this host; they are not a capacity promise for another network or machine.

Results describe the tested commit, host and dataset. They do not establish a production availability or throughput SLA, and the development CA is not a public-trust certificate.

Dependency review uses both project-level `pip-audit` and built-image Trivy results. The Python dependency resolution had no known advisory. Fixable Alpine packages in the Nginx image are upgraded during build. Scanner entries without an available vendor package remain visible as residual base-image risk; embedded-SBOM entries are checked against actual runtime package metadata before being counted as installed.
