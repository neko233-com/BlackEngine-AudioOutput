# BlackEngine-AudioOutput agent guidance

- Load [the package skill](.agents/skills/blackengine-audiooutput/SKILL.md).
- Public MIT development checkpoint, separate from BlackEngine core and other media packages. Owner policy: BlackEngine-* Public, be-* default Private; never change existing visibility without explicit owner direction. Independent SemVer, no tags before actual qualification. Preserve exact MediaDevices v3 lock at b6382d4ef02edff874bf79375434615fb938dcb7; materialize without update and verify lock bytes unchanged. Do not publish unverified binaries or claim runtime proof from source-only checkpoint.
- Current canonical Wang syntax, PascalCase public names/import aliases, strict ownership, owner-side mutation and CWANG=0. No raw Ptr/dynamic C provider, no external user toolchain, no hidden legacy adapter.
- Provider route metadata is a separate single-owner actor: ordinary game/media role only, bounded opaque identities, provider-allocated nonreused actor incarnation, increasing observation sequence, explicit terminal retirement and generation invalidation on route/stream change even if available remains true. Query failure is not absence; stale or unknown-precision callback metadata must refuse. Source PCM/shared mix/negotiated stream/hardware format and valid bits are separate; reported hardware metadata is not measured hardware clock or playback. No per-device language builtin or raw FFI dependency.
- Source, scripts, fixtures and docs must account for LF/CRLF and final newline choices. Preserve declared .gitattributes text endings and binary bytes; no host conversion or generated data claim.
- Synthetic isolated fixtures only; no microphone/speaker/device activation, real permission prompts, real media or user data. Never treat mock lease descriptors as OS authorization.
- Prefer genuinely free standard public hosted runners for affected tests once official Wang is qualified. No routine user-machine compile/test or paid/larger runner. Bound logs/artifacts, no full engine sweep.
- Update English/Chinese README and skill with exact actual receipts; distinguish source-level no explicit hot allocation from measured real-time allocation or OS qualification.

Use latest official Wang only; no backport of removed syntax or older compatibility fallback.

- Adjacent wang-toolchain.toml declares exact required latest official Wang 1.0.11/v1.0.11 for external hosted qualification. Verify actual published release and checksum; compiler-native enforcement is a future feature, no old compiler fallback or invented release digest.
