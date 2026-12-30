---
name: blackengine-audiooutput
description: "Use bounded synthetic 48k stereo PCM16 playout with exact device selection, FIFO, underrun, and drain."
---
# BlackEngine-AudioOutput
- Package 0.1.0, src/AudioOutput.wang, dependency MediaDevices exact public commit 9a021a215c1fdf8f62587f57bd18a16006e601a3 in v3 lock.
- OpenSelected/OpenDefault both require exact owner lease and matching identity; default host-resolved, not queried or guessed. Start only current session.
- Offer checks complete PCM format/bytes and monotonic time/sequence. Full refusal does not advance owner cursor; retry after space.
- RenderInto exact caller-owned preallocated bytes: 1 queued PCM, 0 counted silence, -1 invalid without write, -2 drain complete without write.
- BeginDrain rejects new data, renders FIFO; DrainComplete then explicit Stop/Close; revoke/pause/stop/close clears local PCM.
- Caller packs actual AudioSystem interleaved stereo bytes; no raw Ptr/OS bridge.
- Synthetic tests/AudioOutput.test.wang strict, free public hosted after qualified compiler and dependency. CWANG=0, no device or RT/latency claims.

Current development source checkpoint, not actual compiler/VM/native qualification. Materialize the exact lock without update, verify lock bytes unchanged, and treat local state getters as snapshots rather than permission.

Performance stage: bounded logical RingBytes/CapacityBlocks/HighWaterBlocks, source stress
and separate benchmark (bench/ directory). No per-operation allocator or real-time
claim before actual instrumented receipt. Compare same frame size/capacity/backend/compiler
and report p50/p95/p99 batch times only from actual hosted results. Never treat a
synthetic sequence clock as wall/device latency; see docs/Performance.md.
