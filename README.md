# Deadlock Max FPS (gun fix)

A potato-tier Deadlock config: as low quality as the game allows, with your hero's gun and other held items still visible.

- `gameinfo.gi`: today's stock Deadlock gameinfo (build 6891) with one ConVars block, each setting set once.
- `video.txt`: lowest video settings (paste under `DEVICEID`, same as OptiLock).

## Why the gun and suitcase vanished on OptiLock Ultra Potato

Ultra Potato sets `sc_screen_size_lod_scale_override "0.001"` (lowest detail models everywhere) and `citadel_player_model_force_highest_lod "false"`, so your own hero is drawn at its lowest LOD as well. On some heroes that model is missing the gun and the suitcase.

This config keeps the low LOD for everything else and sets `citadel_player_model_force_highest_lod "true"`, so only your own hero is drawn at full detail. That costs almost no FPS.

Other heroes still use the lowest LOD. If you want them at full detail too, raise `sc_screen_size_lod_scale_override` (Sqooky uses `0.55`).

## What changed from Ultra Potato

- Removed 15 settings that were set twice with different values.
- Removed 41 settings the current game ignores (blocked by Valve or removed from the game).
- Took the hardest cuts from boot's, kaizuchanerus and Sqooky max-FPS configs: no fog, sun, 3D skybox, hair, wind or HDR; `r_size_cull_threshold 1.4`; `r_farz 6000`; small props culled sooner.
- `video.txt`: CPU, GPU, memory and texture memory levels set to 0.
- Left out on purpose: `r_particle_timescale` (makes ability effects end early on screen), ragdoll disabling (hides Doorman's ult indicator), `r_drawdecals 0` (hides Lash and Warden indicators) and `r_drawropes 0`.

## Install

**Sigil:** Performance → Add from GitHub → type this repository's `owner/name`.

**Manual:** back up `steamapps/common/Deadlock/game/citadel/gameinfo.gi`, replace it with this one, then paste `video.txt` under `DEVICEID` in `citadel/cfg/video.txt`. Don't make either file read-only.

## Credits

dacooderr (OptiLock), Sqooky (OptimizationLock), boot, kaizuchanerus. The list of blocked and removed ConVars comes from the Deadlock Mod Manager performance catalog.
