# AudioOutput performance and future provider acceptance

Scope: exact official Mac ARM64 functional qualification Source/WBC/native each 4/4; see [qualification](Official1011.md). Benchmark unexecuted; no actual speaker, device clock, measured performance or RT claim.

## Queue invariants and work bounds
Fixed PCM slab, timestamp/sequence arrays, head/used; slot modulo capacity.
- Push: exact owner/format/bytes/time validation. Full refuses newest before owner
  acceptance cursor advances. One exact block copy, metadata index update, no shifts.
- Render: one exact block copy and wipe retired slot; underrun writes exact zero bytes
  and counts only when active, never invents sequence/time. Graceful drain rejects new
  blocks, renders accepted FIFO, and terminal -2 does not write or count underrun.
- Stop/pause/close/revoke wipes storage in bounded control-time. No data moves or
  callbacks after stale session; foreign owner cannot mutate state.
- Logical RingBytes = capacity × block bytes fixed at Open, BufferedBlocks current
  count, HighWaterBlocks lifetime logical maximum. Not a process-memory measurement.
- Queue index update O(1); PCM copy/zero O(block bytes). No source-level ring/metadata
  allocations in Offer or RenderInto; runtime allocation proof remains pending.

Stress source: 2048 tiny stereo 2-frame blocks, cap4 (32 B PCM) and 4-block
high-water. 256 full refusals with exact retry, 256 counted underruns, FIFO
sequence/bytes, drain-complete leaves destination unchanged, generation/foreign/revoke controls.

## Reproducible hosted microbenchmark
After official 1.0.11 qualification, materialize exact locked public MediaDevices
without update and compare wang.lock bytes before/after. Use free standard public
native ARM64 runner, CWANG=0, exact compiler SHA/OS/ISA/backend, no user hardware.
Copy this package to isolated runner workspace and change only copy's entry to
bench/AudioInputBench.wang or bench/AudioOutputBench.wang respectively. Strict
ownership check first; run source and affected WBC/native where supported.
No routine local test or benchmark; no full-engine sweep.

480 frames @48k = exact 10ms nominal quantum. Each capacity4/256 cohort preallocates
PCM and output and 64 timing slots, warms 32 blocks, then times 64 batches of 32 blocks
(2048 blocks). Synthetic timestamps are logical sequence ×10,000,000 ns, not a hardware
clock. Time.NowUs is a process/VM monotonic host clock in current non-Wasm implementation.
Nearest-rank p50/95/99 indexes31/60/63 for 64 *batch* samples; report actual microseconds
per batch, input four operations per block, output two, and total timed frame/PCM work.
Setup, sorting, reporting outside timing; timed region includes mock registry calls,
block construction and asserts, so not isolated callback service time. Never divide a
batch percentile and label it p99 individual callback latency. Same machine/compiler/
mode/fixture; capacities are comparable only when those identities match.
No fabricated thresholds or performance values; report actual raw elapsed and counts.

## Future native provider acceptance (post-release, optional CWANG=0)
Typed root/device generation/session permission, OS format negotiated explicitly, no
raw Ptr or old WinMM bridge. Windows WASAPI shared event-driven; Apple Core Audio
AUHAL, actual privacy authorization. Provider-owned preallocated SPSC ring independent
of this serial controller. A producer must not move consumer cursor without proof;
native drop-oldest needs verified sequence ownership, otherwise choose drop-newest.
No VM callback, heap allocation, blocking lock, logging/device enumeration or network
send in real-time callback. Stop/cancel/close invalidates admission, signals owner,
unregisters callbacks and awaits in-flight acknowledgement before wiping/freeing;
unknown timeout remains explicit closing/quarantine. No device auto activation.

Qualification steps:
1. Synthetic provider fake event and variable packet sizes with explicit negotiated
   format, no permission/no device, stale/foreign/root/wrong direction, malformed
   window, underrun/overrun, cancellation/revoke/drain and no live resource growth.
2. Instrument allocator counts/bytes after warmup, including hidden host cells; assert
   zero callback allocations and bounded live slots on exact admitted callback path.
   Explicitly measure controller/source overhead separately; source absence of Bytes.New
   does not establish zero allocator traffic. Record ring bytes, committed/resident
   memory high-water, host cell counts, callback work and CPU.
3. Real-time performance on explicitly approved physical endpoint only, not free hosted
   fake endpoints or routine user-machine access. For each fixed format/period and target,
   measure callback service time and jitter (absolute deviation from expected rational
   interval), queue age (one verified monotonic clock domain), overrun/underrun, CPU,
   cancellation/close time and observed device discontinuity/timestamp-invalid flags.
   p50/p95/p99 + sample count and clock resolution; report provider buffer and loopback
   latency separately, no invented end-to-end latency. Use drift-aware integer
   timestamp arithmetic; no fabricated stamps for silence/invalid hardware time.
   Example engineering goal: p99 callback service <25% negotiated quantum (2.5ms at
   10ms), zero callback allocations and no unexpected underrun in controlled steady
   workload; a goal, not observed result or a hardware guarantee.
4. Inspect exact stable device identity, default route change and old generation
   rejection; no unauthorized fallback/microphone replay or transport. Capture
   authorization separate from monitor/send/TeamVoice downstream grants.

No production tag, device support, real-time latency/allocation claim until relevant
actual receipts. Separate backend and OS platform qualification.

Dependency contract: exact public MediaDevicesb6382d4ef02edff874bf79375434615fb938dcb7
(source c28fbfc5), readonly classes; no old compiler compatibility. The benchmark allocates
fixture AudioBlock classes within the measured region, so controller-only allocation must
be separately instrumented with preconstructed input descriptors.
