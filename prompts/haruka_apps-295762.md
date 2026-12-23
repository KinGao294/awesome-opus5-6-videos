# Opus 5.6 video by @haruka_apps

[Original post](https://x.com/haruka_apps/status/2135295803988295762)

- **Author:** [@haruka_apps](https://x.com/haruka_apps)
- **Followers:** 997
- **Posted:** 2026-12-22 16:46 (北京时间)
- **Metrics:** 506 views · 17 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Stages, HUD and boss name are taken from the frames. The post states it is an X68000 3D shooter called 「奥へ、もっと奥へ」, shown as an autopilot demo on a self-made ESP32-S3 emulator; the technical methods suggested here are assumptions.

## 反推 prompt

~~~text
Write a 3D shooter for the Sharp X68000 called 「奥へ、もっと奥へ」 ("Deeper, Ever Deeper"). It is an into-the-screen rail shooter that must run on the original machine: 68000 CPU at 10 MHz, 256x256 screen, real graphics, text and sprite layers. C with 68000 assembly for the inner loops, building to a bootable disk image. It will also run on my ESP32-S3 emulator, so avoid undocumented hardware tricks.

Player: a small white and red fighter seen from behind, moving freely around the screen while the world rushes toward it. Rapid blue-white plasma shots, green corner-bracket lock-on markers, eight-segment cyan shield bar.

Stages, each with its own rendering trick and palette, connected without a loading screen:
1. Space. Starfield, purple nebula, a dithered ice-blue ringless planet. Fly along the hull of an enormous grey and red battleship built from flat-shaded polygons, past hangar openings and turrets.
2. Neon city at night. Magenta dusk gradient with a black skyline, tilted polygon towers with glowing cyan, pink and yellow strips, road markings racing below. The horizon banks with the ship.
3. Organic tunnel. Dark blue ribbed walls twisting into the distance, precomputed tunnel lookup tables. Boss: THE LIVING METAL, a morphing chrome blob with fake environment mapping that reflects sky and sand, with a long red health bar and its name in yellow.
4. The core. Rust-orange mechanical shaft with octagonal glowing gates flying past, debris to dodge, white light at the end.

Graphics: chunky pixels, ordered dithering, 16-bit era palette, sprite explosions in orange and white. Fixed-point math, sine and reciprocal tables, simple painter's sorting, dirty-area clearing. Stage 1 and 2 may run at about 14 fps, tunnel stages should reach 30 or more.

HUD: wide white arcade font, SCORE at top left, shield top right, FPS counter bottom right. After idle time on the title screen, start attract mode: an autopilot plays the full route, aims and dodges convincingly, with a yellow "- DEMO -" at the bottom.

Sound: FM synth music through the YM2151, ADPCM for explosions. Joystick and keyboard support. Give me the build steps and measure frame time per stage on an accurate emulator.
~~~
