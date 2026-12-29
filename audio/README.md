# Local audio assets

Generated with ElevenLabs Player MCP on this computer (not the cloud).
- sfx/   sound effects (gunshot, groan, jump, missile...)
- music/ background tracks
- voice/ TTS / announcer lines

Naming: lowercase, hyphenated, e.g. `zombie-groan-01.mp3`.
Nothing here is committed or pushed until you choose to.

## ElevenLabs gun sounds (2026-11-14)
Made with the ElevenLabs sound-effect generator for the guns that only had synth beeps:
plasma-01, xeno-01, tesla-01, freeze-01, gravity-01 (energy guns), rocket-01, pod-launch-01, grenade-launcher-01 (launchers),
small-boom-01 (small blasts: missile pod missiles, grenades). Mapped in src/game.html (GUNSMP).

## Music tracks (updated 2026-12-22)
menu-theme + battle-01..21. Added 2026-12-23: 16 Hold the Block, 17 Dirt Road Dead, 18 Shamble (songs), 19 Candles (soul hip hop) and 20 Six Feet 808, 21 Roses on the Rubble (soul hip hop) (instrumentals), cut with tools/music_loop.py. New on 2026-12-22: 09 Dead Street, 10 Last One Standing, 11 Bones in the Moonlight, 12 Come Out Come Out (songs), 13 Concrete Graves, 14 Cold Halls, 15 Graveyard Surf (instrumentals).
Every track must loop: whole bars, no fade-out, no silent gaps, about -12 LUFS, peak under 0 dB, 96-128 kbps. 01, 02, 05, 06 and 08 were re-cut that day because they faded or stopped before repeating.

## The six moments (ElevenLabs Sound Effects v3, 2026-12-29)
sfx/mo-*-01.mp3: step, horn, slam (giant) · bolt, shot, level, brass (level up) · stamp, coins (challenge) · drop, lid, cards (free box) · shutter, lights, engine (new vehicle) · glass, doors, defeat, tick (YOU DIED; tick is also the last five seconds of the stage clock). About 46 credits. Used by src/js/11z-moments.js.
