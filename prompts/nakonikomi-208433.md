# Opus 5.6 video by @nakonikomi

[Original post](https://x.com/nakonikomi/status/2135343862231208433)

- **Author:** [@nakonikomi](https://x.com/nakonikomi)
- **Followers:** 5007
- **Posted:** 2026-12-22 19:57 (北京时间)
- **Metrics:** 87 views · 4 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The HUD, weapon, arena and neon palette come from the frames. The post names the Half-Life/Quake texture and the Marathon-style mockup goal; the engine and exact move set are partly inferred from HUD labels.

## 反推 prompt

~~~text
Build a playable first-person shooter mockup in the browser: late-90s arena shooter texture and speed, dressed in bold modern graphic-design sci-fi. Original names, weapons and logos only.

Look: render at low resolution and upscale with hard pixels. Low-poly geometry, small textures, visible dithering, light colour banding, and compression-like glitch blocks. Palette limited to near-black, saturated ultramarine, clean white, acid yellow-green and a hot red-pink for danger.

Level: an indoor training facility. Dark corridors with hazard stripes and low gaps lead to a wide blue-floored hall. White lab rooms glow behind long windows. Add overhead gantries, cone-shaped lamps, thick cables on the floor, stencilled numbers, barcodes and yellow light strips. Signs teach moves in the world itself: a framed yellow panel reading "SLIDE / HOLD C" with a down arrow above a low opening.

Weapon: a chunky white and black rifle with orange parts and a boxy optic, large on the right of the screen. Strong recoil, sway, reload animation and muzzle flash. A 24-ish round magazine.

Movement: sprint, crouch, slide, side-step dash and boost, with momentum that carries between them, from about 3 m/s crouched to over 30 m/s in a dash. Tilt the camera on slides and widen the view at speed.

Enemies: humanoid training units with a square target bracket, a name and distance tag, and a segmented health bar. Enough damage makes them STUNNED, which opens a close-range finisher that extracts and crushes their core and refills the player's boost.

HUD in monospaced pixel type:
- top left: scrolling terminal log such as "UNIT_04 STUNNED", "FINISHER.EXE", "CORE EXTRACTED", "BOOST.EXE"
- top right: shots, hits, accuracy, breach count
- bottom left: current move tag, large speed in m/s, segmented bar
- bottom right: weapon name and a big ammo number in a yellow block that turns red when nearly empty

Small yellow and blue rectangles flicker around the frame on impacts, with brief RGB splitting and pixel smearing. Synthesize punchy gunfire, metallic footsteps and a driving electronic loop. It should feel fast first and pretty second.
~~~
