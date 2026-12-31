---
name: blackengine-audiooutput
description: "Use bounded synthetic PCM16 playout and separate game/media route, generation and format provenance metadata."
---
# BlackEngine-AudioOutput
- Package 0.1.0, src/AudioOutput.wang, dependency MediaDevices exact public commit b6382d4ef02edff874bf79375434615fb938dcb7 in v3 lock.
- OpenSelected/OpenDefault both require exact owner lease and matching identity; default host-resolved, not queried or guessed. Start only current session.
- Offer checks complete PCM format/bytes and monotonic time/sequence. Full refusal does not advance owner cursor; retry after space.
- RenderInto exact caller-owned preallocated bytes: 1 queued PCM, 0 counted silence, -1 invalid without write, -2 drain complete without write.
- BeginDrain rejects new data, renders FIFO; DrainComplete then explicit Stop/Close; revoke/pause/stop/close clears local PCM.
- For provider control metadata, use AudioOutputRouteTracker; ordinary game/media observations only, nonreused provider-allocated actor incarnation, strict observation sequence, opaque route + generation and negotiated stream. Explicit retirement/counter exhaustion terminal; replacement must use a distinct incarnation. A route or stream change retires late callback metadata even when availability stays true; QueryFailed is not Absent. Communications/system-effects ignored. Unknown integer sample precision refuses admission.
- AudioOutputFormatProvenance keeps source PCM, shared mix, negotiated format and externally reported hardware format separate. Container bits != valid bits; source rate != shared stream != physical output. Conversion requirement is not implemented resampling, playback or device clock proof. No per-device language builtin.
- Caller packs actual AudioSystem interleaved stereo bytes; no raw Ptr/OS bridge.
- Synthetic tests/AudioOutput.test.wang strict, free public hosted after qualified compiler and dependency. CWANG=0, no device or RT/latency claims.

Current development source checkpoint; see README and docs/Official1011.md for the historical exact scoped Wang1.0.11 functional evidence. New route/format metadata exact source Git `63df1243edbf84f74eedcaa97556d2e480758f9e` and test Git `d9f7f59054a46b2aac759b345fe88efa349122ce` passed official Wang1.1.0 Mac ARM64 strict137/3/0 and Source/WBC/Native3 each (9 actual selected executions). Exact original locked dependency source staged with an explicit local path, not installed-consumer or hardware evidence; previous ring tests not rerun. See bilingual README for exact scope. Materialize the exact lock without update, verify lock bytes unchanged, and treat local state getters as snapshots rather than permission.

Performance stage: bounded logical RingBytes/CapacityBlocks/HighWaterBlocks, source stress
and separate benchmark (bench/ directory). No per-operation allocator or real-time
claim before actual instrumented receipt. Compare same frame size/capacity/backend/compiler
and report p50/p95/p99 batch times only from actual hosted results. Never treat a
synthetic sequence clock as wall/device latency; see docs/Performance.md.
