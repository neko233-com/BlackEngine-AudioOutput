# BlackEngine-AudioOutput agent guidance

- Public BlackEngine extension repository under neko233-com, MIT, default branch main. Owner policy: BlackEngine-* repositories are Public; be-* repositories default Private. Never change an existing repo visibility without explicit owner direction.
- Independent SemVer and immutable release tags. Current phase is documentation-only; no release tag or compiled/runtime capability yet. Do not present a draft interface as a released API.
- Use current Wang canonical PascalCase public names/import aliases, const/var, strict ownership, owner-side mutation and CWANG=0. No obsolete raw Ptr calling adapter, hidden C-toolchain fallback, or unreviewed external runtime library. Keep exact MediaDevices dependency commit and lock once admitted.
- Synthetic tiny media data only until explicitly approved real-device qualification. No microphone/speaker activation, system permission prompts, private audio capture, or external network sends by ordinary tests.
- Prefer affected tests on genuinely free standard public hosted runners; no routine user-machine builds or paid/larger/private runner. Do not publish unverified source or artifacts; actual exact source/OS claims only with receipts.
- Update bilingual README and [Agent Skill](.agents/skills/blackengine-audiooutput/SKILL.md) with each verified API phase. Commit and push main in stable, reviewed phases; preserve existing published tag history.
