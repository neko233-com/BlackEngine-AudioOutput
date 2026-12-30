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
24c23a4da590147d5b7b30aed601d0f12dae8fc9. Qualified official Wang execution pending. No tag. Real OS typed CWANG=0 output provider and
latency/default-switch evidence are a separate phase, not simulated proof.

Readiness/counter/consent getters are local controller snapshots, not a live authority
check. Every effect independently checks the owner registry. The controller policy
requires strictly increasing timestamps (shared registry allows nondecreasing).
The checked-in v3 dependency pin is authored from the exact public source/schema;
materialize it without update and verify lock bytes unchanged on qualification.
No source/VM/native test result is claimed until the applicable official compiler passes.
