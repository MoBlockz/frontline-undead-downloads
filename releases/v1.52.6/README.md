# Frontline Undead v1.52.6 — Grenade Asset Preview TEST CANDIDATE

[Download the all-in-one Battlefield world](https://github.com/Reality-Realms/frontline-undead-downloads/releases/download/v1.52.6/FRONTLINE_UNDEAD_Battlefield_v1.52.6.mcworld). Includes the map, guns and both required packs. Download the .mcworld file and open it in Minecraft.

**The original third-person arms-staying-down bug remains OPEN. This is a test candidate, not a confirmed arm repair or sale-ready release.**

This candidate adds grenade pin ownership handoff, a separate left-hand pin attachment, connected ready/wind-up/release/follow-through curves and throw look-pitch tracking. Fuse timing, inventory consumption, damage, gun meshes/grips, subtle recoil and weapon balance are preserved.

Automated evidence: 1,349 native assertions across 105 BDS scenarios; zero final failures/retries and ten explicit driving-input skips. Each edition completed nine stability cycles and 82 additional checks with clean shutdowns. Exact final worlds passed server load/save/reopen on 26.62 and 26.63. These checks do not establish client appearance.

iPad import, native hand/pin alignment in all views, remote multiplayer appearance, original iPad explosion failure, touch controls and client FPS still require manual testing. No Minecraft client after-recordings were captured.

The file is byte-identical to the tested private v1.52.6 candidate. SHA256: `12bf0182e995f5a70660e318ac988096d38261c370392be766bc5488dac02e4e`. Previous releases are unchanged.
