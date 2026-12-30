# Official Wang 1.0.11 scoped qualification

Actual focused local Mac ARM64, CWANG=0, experimental in-tree Mach-O provider. No physical endpoint, allocation or throughput benchmark, cross-platform parity, or module release claim.

- Exact corrected `src/AudioOutput.wang` SHA256 `63abe0089b5daf73228c7009676b5131bd20ddf91dfbcd80ec9ae0c8549a8f83`, `tests/AudioOutput.test.wang` SHA256 `4480e0a12430a8a119be3aa777b778357e9a7c25992a1a63645d9401f966026f`.
- Locked MediaDevices commit `b6382d4ef02edff874bf79375434615fb938dcb7`; exact lock SHA256 `1935a57643bb7e7ac25d40930eff2dc92b8d1d3454688aa009ff2956e3e314d5` unchanged before/after. Git-only path after exact acquisition, transports disabled.
- Official `v1.0.11` compiler SHA256 `da1e03b7ec26f5a51114ba8cb23aaad987791f16a361fcdc2c4cd2a0422f9f9b`; target receipt SHA256 `7515e74d6a7ef41d7eb8e1fe5eaf632147aa6381407702826cabdab5a163d860`.
- Strict ownership actual zero diagnostics (`ddef4c9bb9818f3f52a8d59341e38afce93f42d567b469174bf05ce327ab4819`); Source VM 4/4 (`7a18af2216c8a7c1824b2f7b48dfb6a427082506df28cc5ca35c88429e62dcba`), WBC 4/4 (`37d46840acb53ec7d64c82248612f1b98dac6dd0dc95e2610b26a3accd38a86d`), native 4/4 (`3e2a9cec322d76972d794956097f7d63337d5e4a9586ff6eb9c7700279b1d1c9`). Hashes bind exact retained raw test/check output, not performance data.
- Prior Linux hosted [run 52744361156](https://github.com/neko233-com/BlackEngine-MediaDevices/actions/runs/52744361156) correctly refused direct borrowed destination writes; current fix copies from the preallocated zero inactive head with exact checked Binary.copy. Start/wipe and rendering retire complete slots, no added buffer. Short destination refusal, initial/repeated underrun, wrap, drain and 2048-block FIFO stress exercised; a corrected Linux run is a separate target-specific gate.

## Independent corrected Linux x64 qualification

Actual free standard hosted Linux x64, CWANG=0, exact corrected source commit `278082f5dbd67b275784a3d3cb99111515ee9f00`, tree `cd042cd8072e0012067a0c63189ab8473ffd5d1e`; same pinned MediaDevices lock SHA256 `1935a57643bb7e7ac25d40930eff2dc92b8d1d3454688aa009ff2956e3e314d5` unchanged.

- Official compiler SHA256 `6d9e46b347e4f833bdf36102db3267db7957fd7df71aff0c242ab5cf8816b5e2`, target receipt SHA256 `98ad7b7eaa2cd6e70fa481e835e9ff994801228ca228cb9ed1c8cfa583d88651`, in-tree ELF experimental provider.
- Gate `78a63007b2fe3462c3c6bd921e1de97826f76b80`; [actual run 52747433850, attempt 1](https://github.com/neko233-com/BlackEngine-MediaDevices/actions/runs/52747433850), archive asset 18238997077 SHA256 `dfaada40c5286360b527a84e04861e8d900e6ba473167ed84168754439b55590`, raw qualification receipt SHA256 `75eacb878048f4330c4d83ffec0ea2636ee6dffdce8ea15d3ad80ec1fe2397a3`.
- Strict ownership pass, Source VM 4/4, WBC 4/4, native 4/4 (12 functional executions), no physical speaker or benchmark. Independent review verified exact artifact, compiler/receipt and dependency custody.

This supersedes the earlier Linux ownership refusal only for the corrected source; not Linux ARM64, Windows, physical hardware, or global production parity.
