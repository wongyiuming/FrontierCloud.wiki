# Playback Continuity

> Current policy (2026-10-07): only Gin/Go may deploy. Default Gin + SQLite; alternative Gin + MySQL. Python application sources are non-executable syntax references; Python test/script drivers target Gin only. Development acceptance is five native nodes (one Master, two Direct, two Relay), never mixed Python/Go. Hosted CI is lightweight and capped at three minutes. See [Engineering and CI](Engineering-and-CI).

## One MP3 browser session

Compatible MP3 uses one media element, one MediaSource and one audio/mpeg
SourceBuffer in sequence mode. Natural track boundaries update business state,
lyrics, title, MediaSession and accounting without src/load replacement.
Video keeps its separate single-resource lifecycle.

The old T-200ms timer, warm standby, audible bridge and takeover design are
retired. Do not reintroduce them. Unsupported MSE initialization and manually
selected non-MP3 files retain the single-track fallback.

## Bounded buffering and serialized mutation

The current track and one logical look-ahead are kept in a bounded window.
Capacity checks backpressure appends around 30 seconds ahead of the media clock;
this is not two fully downloaded songs. First append is 64KiB, regular batches
512KiB, with timed flush for slow delivery. Old ranges are pruned after a boundary.

appendBuffer and remove share one serialized queue held through updateend.
A prior waitUpdateEnd is insufficient if asynchronous capacity waiting yields
to timeupdate cleanup.

## Must wait, never skip a recoverable interruption

Network/read failure retains the unfinished track and retries its exact delivered
byte offset, with 350ms-to-3000ms bounded backoff and no retry-count auto-skip.
Already buffered audio may continue until exhausted; then it waits in place.
Finite buffering cannot mask an arbitrarily long outage.

206/Content-Range, total size and strong ETag/If-Range where available prevent
concatenating changed media. Deliberate user selection aborts old work.
Decoder/state errors hold the session for diagnosis, not a fake partial success.
No runtime interruption yellow row is added. Static format incompatibility
labels are a different MP3-only profile contract.

## Why an apparently song-specific failure occurred

The 2026-10-07 investigation used original 07/08 fixtures. Shared batch/capacity
code receives different frame lengths, bitrates and durations, so the same pair
can repeatedly create the same event interleaving. Natural 07-to-08 needs old
range cleanup; direct selection starts a fresh buffer.

Old code reported 08 complete after only about 32 seconds when remove overlapped
append. Disabling cleanup alone, selecting 08 first, and the corrected serialized
queue each produced its full approximately 242 seconds. Permanent no-cleanup is
not the fix because long playlists would retain unbounded history.

An injected 131072-byte disconnect and eight-second 503 outage held unfinished
08, silently resumed that offset and completed. This controlled accelerated
browser evidence is not a mobile-provider packet trace or a deployment receipt.
Actual device verification remains required after authorized deployment.

The repair was deployed to the production Master on 2026-10-07 in genuine
reviewed native release `3345782bc318f718b665ba6f61b1551fc5135de3`.
Verified public HTTPS returned both player scripts byte-identical to the exact
published Git blobs. All three nodes completed the normal release transaction.
Reload the page before retesting: deployment cannot replace an already running
old in-memory player. The original-file experiments establish this specific
race; they do not prove that every mobile interruption has the same cause.

## Folder placement affinity

Admin chooses primary/direct/relay, not a specific storage member. Direct children
of one immediate parent folder share its first live placement/reservation owner.
A child folder is a separate affinity unit. Existing objects/reservations define
affinity; expiry alone is not proof physical bytes are gone. A bound owner that is
offline/full cannot silently spill, and historical split folders fail closed.

See repository docs/audio-continuous-stream.md and
docs/audits/2026-10-07-audio-sourcebuffer.md for source snippets and reproduction.
