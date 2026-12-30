---
name: blackengine-audiooutput
description: "Plan and qualify BlackEngine bounded audio output and drain lifecycle."
---
# BlackEngine-AudioOutput
Documentation-only repository at this phase; do not guess executable API.
- Planned pure controller: 48k stereo PCM16LE, explicit selected/default identity, exact owner and generation, bounded FIFO, full refusal, counted underrun silence and explicit drain/close.
- Real output endpoint is separate. No raw Ptr, no hidden device activation or automatic fallback. Ordinary tests synthetic only.
- Wait for exact public MediaDevices pin and qualified official Wang; use CWANG=0 and affected strict tests on free standard public hosted runner. No routine local builds.
- Update this skill with actual signatures, failure contracts, tests and receipts only after source is verified. No production tag or device claim now.
