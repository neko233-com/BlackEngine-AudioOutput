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

## Provider route and format metadata (independent of the PCM16 mock ring)

- `AudioOutputRouteTracker`: caller-serialized game/media routing metadata, not discovery, permission or playback. The host supplies a bounded opaque identity, nonreused positive provider-allocated actor incarnation, strictly increasing game/media observation sequence, status (Available, Absent, QueryFailed), and an exact negotiated stream description or canonical Unknown. Communications/system-effects and foreign or malformed observations do not consume the sequence. A distinct game/media route or stream format advances the generation even when availability remains true; identical fresh observations do not. Failed queries explicitly retire old admission but are not absence. Old route callbacks/control observations are refused; explicit exact-incarnation/generation retirement and counter exhaustion are terminal. A replacement must receive a distinct incarnation, so equal route tokens and generation numbers cannot accept an old actor's callback. The tracker retains only scalar metadata, not samples or native handles.
- `CanAcceptRouteCallback`: exact provider/incarnation/route/generation and negotiated format metadata only. No-route, unknown stream, unknown integer valid-bit precision, stale or wrong-format callbacks refuse. This does not register/execute a system callback, move PCM or assert real-time or thread safety. The existing `OutputController` remains synthetic 48k stereo PCM16.
- `AudioPcmFormat` separates integer/floating encoding, container width and valid integer bits (0 explicitly unreported or not applicable to floating PCM), source rates, channels and Unknown metadata. `AudioOutputFormatProvenance` keeps source PCM, shared mix, negotiated stream and hardware format separate; hardware origin Unknown/NominalReported/ActualFormatReported is supplied evidence, not generated or independently verified here. Externally reported format rate (integer metadata) is not measured hardware clock rate. `SourceToNegotiatedConversionRequirement` states required format change, no change required or unknown; it never asserts conversion or playback occurred.
- A 96 kHz/24-valid-bit source in a 32-bit container, 48 kHz shared mix and 44.1 kHz negotiated stream is valid metadata requiring format conversion; it is not a 96 kHz hardware claim. Provider implementations must resolve ordinary game/media output explicitly, not communications or system effects; source and physical-device proof remain separate. See [Windows output role](https://learn.microsoft.com/en-us/windows/win32/api/mmdeviceapi/nf-mmdeviceapi-immdeviceenumerator-getdefaultaudioendpoint), [shared mix format](https://learn.microsoft.com/en-us/windows/win32/api/audioclient/nf-audioclient-iaudioclient-getmixformat), [Apple ordinary output](https://developer.apple.com/documentation/coreaudio/audiohardwaresystem), [nominal rate](https://developer.apple.com/documentation/coreaudio/audiohardwareclock/nominalsamplerate) and [actual rate](https://developer.apple.com/documentation/coreaudio/audiohardwaredevice/actualsamplerate). No per-device language builtin or native bridge is required for this contract.

**Scoped route/format metadata qualification:** official Wang 1.1.0 macOS ARM64, compiler SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`, CWANG=0, empty PATH, one worker. Exact source Git `63df1243edbf84f74eedcaa97556d2e480758f9e` and new test Git `d9f7f59054a46b2aac759b345fe88efa349122ce`. Strict ownership: 137 functions, 3 modules, zero diagnostics. Three newly added route/format cases passed Source, WBC and Native (3/3 each, 9 actual executions; no failure, unsupported or skipped, empty stderr). Exact original MediaDevices locked commit `b6382d4ef02edff874bf79375434615fb938dcb7` source Git `3f9399d6866cfc08d3a70b68cdfbc96fc6317eb8` and manifest Git `1ee7303fc9aab66dbcaf701be4f3b9f70c2ce224` were staged via explicit local-path harness, not a canonical installed consumer. Original PCM16 tests were not rerun; owned scratch removed. No OS route discovery, device permission, audio capture, physical playback, format conversion execution, latency/RT or hardware sample-rate proof. Original package version, toolchain sidecar, engine declaration and remote lock unchanged pending separate latest installed-package qualification.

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
