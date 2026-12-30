# BlackEngine-AudioOutput

English | [简体中文](README-CN.md)

Optional BlackEngine audio output extension, independently versioned, MIT licensed.

**Status: documentation-only initial repository.** No speaker output provider, compiled
library or production API is published yet.

The first planned implementation is a pure Wang bounded synthetic stereo PCM16 little-endian
48 kHz playout controller. It will require exact MediaDevices owner/device-generation/session,
explicit selected or host-resolved default device identity (no silent fallback), FIFO,
full-queue refusal without advancing acceptance, counted zero-silence underrun,
and explicit drain/stop/close lifecycle. No implicit speaker access.

Real device enumeration, native WASAPI/Core Audio and callback/latency qualification are
separate post-language-release work. The stock path must meet CWANG=0 and avoid obsolete
raw-pointer bridges. Development starts against exact public MediaDevices and qualified
official Wang. No release tag until actual strict and synthetic lifecycle tests pass.
