# BlackEngine-AudioOutput — development source checkpoint

English | [中文](README-CN.md)

Pure serial synthetic playout controller, independent package version 0.1.0.
Initial scope 48 kHz stereo PCM16 little-endian, exact fixed frames per block.
Matches AudioSystem interleaved stereo byte output; caller explicitly packs mixer bytes
as MediaDevices.AudioBlock. No real speaker activation/native callback, actual default
discovery or permission prompt.

- OpenSelected accepts exact explicit identity and permission from MediaDevices.
  OpenDefault accepts host-resolved default identity with matching live lease; no default
  discovery or silent fallback. Registry validates owner, device generation and fresh session.
- Owner-serialized Start/Pause/Stop/Close; pause/stop/close wipes ring and ends drain.
  Same-owner revoked session refuses and wipes locally on next operation; foreign owner
  leaves state and destination unchanged. Ready is local status, not OS permission.
- Offer checks exact format, complete bytes, strictly increasing timestamp and sequence,
  shared owner acceptance. FIFO; full queue rejects newest without advancing owner cursor
  so caller may retry identical block when space.
- RenderInto exact caller-owned preallocated bytes: 1 copied PCM, 0 active underrun
  (exact silence, counted), -1 invalid/denied, -2 graceful drain done (last two do not write).
  Last timestamp/sequence describes last copied PCM; no synthetic timing for silence.
- BeginDrain rejects future submissions and permits accepted queue to finish;
  DrainComplete reports empty draining session; caller explicitly stops/closes.
  Explicit close discards remaining queued bytes, never waits or performs device effects.
- 1–256 blocks plus caller byte cap; metadata/ring preallocated, no explicit hot-path
  allocation in source. Real runtime allocation/hardware RT performance pending.
  No concurrent/lock-free claim.

Public development source/test checkpoint. MediaDevices exact lock commit
b6382d4ef02edff874bf79375434615fb938dcb7. No module release tag. Real OS typed CWANG=0 output provider and
latency/default-switch evidence are a separate phase, not simulated proof.

Readiness/counter/consent getters are local controller snapshots, not a live authority
check. Every effect independently checks the owner registry. The controller policy
requires strictly increasing timestamps (shared registry allows nondecreasing).
The checked-in v3 dependency pin is authored from the exact public source/schema;
materialize it without update and verify lock bytes unchanged on qualification.
Exact corrected source has passed [official Wang 1.0.11 Mac ARM64 scoped qualification](docs/Official1011.md): strict ownership and Source/WBC/native 4/4 each. Corrected Linux x64 independently passed strict and 4/4 in each mode on the exact same source. Other targets, benchmark and physical devices remain separate.

Performance checkpoint: FIFO already has O(1) queue-index updates, no queue shifts.
Each accepted or rendered block copies exact PCM bytes and retired blocks are wiped.
HighWaterBlocks, CapacityBlocks and RingBytes are logical occupancy/storage counters, not
process heap evidence. See [performance and provider acceptance](docs/Performance.md) for
2048-block deterministic stress tests, monotonic batch benchmark source and pending real allocation/latency proof.

MediaDevices now exposes seven readonly descriptor/payload classes, not exported
wide/reference value structs. This controller reconstructs its own exact session/device
and format descriptors; Offer checks and copies caller-owned bytes, never retains the
borrowed AudioBlock. Exact latest Wang 1.0.11 qualification required; no older language
compatibility path.

Required toolchain: adjacent wang-toolchain.toml (Wang 1.0.11/v1.0.11).
Externally enforced hosted qualification metadata; no current native compiler-manifest
enforcement claim and no prefilled unverified release checksum.
