# Opus 5.6 video by @kaizo_xyz

[Original post](https://x.com/kaizo_xyz/status/2135312924889817467)

- **Author:** [@kaizo_xyz](https://x.com/kaizo_xyz)
- **Followers:** 16400
- **Posted:** 2026-12-22 17:54 (北京时间)
- **Metrics:** 1502 views · 5 likes · 1 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The street, signs, weapon view and bodycam overlay come from the frames; the bot, the Nocturne café crash, the 20 subagents and the 44-minute build come from the post. Technology and combat rules are inferred.

## 反推 prompt

~~~text
Build a first-person shooter that runs in the browser, then write a bot that plays it well enough to record a trailer. Three.js or WebGPU, all assets procedural. Split the work across subagents with clear ownership (city, weapon, lighting, effects, enemies, audio, bot, performance), and have one integrate and test continuously.

Setting: "Kvartal 9", a rain-soaked Eastern European city block in a blackout district at 2 a.m. Old stone and brick buildings with a few lit windows close in on a wide street, with towers fading into teal cloud. Dense neon in several scripts: vertical Cyrillic and Japanese signs, KVARTAL 9 on a gantry across the road, HOTEL ORBIS, LICHTSPIEL, HELION-9, VANTAR, KYRO, a glowing eye, a pink flower. Wet asphalt with long broken reflections, puddles, drizzle, steam, sodium streetlights, burning wrecks. A corner café called Nocturne, with big glass panes, a counter and warm light inside.

Weapon: a detailed grey assault rifle with optic, rail and gloved hands. Weighty handling: sway, sprint tilt, inspect animation, aim down sights, recoil, reload, ejected cases, a muzzle flash that really lights the street and wet surfaces.

Destruction: glass panes break into shards from the point of impact, and players can crash through them. Sparks, concrete dust, explosions with fire, smoke and flying debris.

Look: bodycam realism. Slight wide-angle distortion, dark vignette, exposure that adapts, motion blur, sensor noise, and head movement that follows the body. An optional overlay at top right: red REC dot, date and running time code, "UNIT 07 BLACKOUT DISTRICT". Otherwise almost no HUD: only the ammo count near the weapon and a small wrist-watch time readout.

Controls: WASD, mouse, Shift to sprint, Space to jump, Ctrl to crouch or slide, right mouse to aim, R to reload.

Bot: it must use the same inputs as a human, with no teleporting or direct camera control. Give it navigation, target choice, cover, reaction delay, imperfect aim and smooth, human-looking mouse movement. It should prefer interesting routes: sprinting down the main street, sliding behind cars, and at one point smashing through the café window, glancing at the counter and leaping out through the other pane.

Recording: a deterministic mode with a fixed seed that captures a 60-second run at 1080p60. Start with the rifle raised against the neon skyline, build to firefights in the street, go through the dark interior behind glass, and finish on a large explosion with return fire. Keep the scene readable: enemies must stand out against the neon. Target 60 fps on a mid-range GPU, and report what you had to simplify.
~~~
