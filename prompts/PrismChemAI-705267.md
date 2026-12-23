# Opus 5.6 video by @PrismChemAI

[Original post](https://x.com/PrismChemAI/status/2135336438669705267)

- **Author:** [@PrismChemAI](https://x.com/PrismChemAI)
- **Followers:** 11990
- **Posted:** 2026-12-22 19:27 (北京时间)
- **Metrics:** 62 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The surfer, waves, island, lens water and sky come from the frames; the from-scratch, engine-free build and the one-hour duration come from the post. The controls, scoring and WebGL choice are assumptions.

## 反推 prompt

~~~text
Build a third-person surfing game from zero in the browser. No game engine and no imported assets: write the renderer, water, physics, animation and input yourself in WebGL2 or WebGPU. It should feel fast, wet and sunny.

Water is the priority:
- a long swell rises from open sea, steepens and forms a continuous wall with a thin translucent turquoise lip. Sunlight passes through the crest; the base stays deep blue-green
- layered smaller waves and wind ripples, moving foam patches, and a line of white water near the shore
- rendering, buoyancy and board contact must use the same wave function, so the board always sits on the visible surface

Surfer: a tanned rider in board shorts on a short red-and-white board. Crouched stance, arms balancing, weight shifting toward the turn. The board pitches, rolls and carves. A sharp turn throws a broad fan of spray, and a pale wake remains on the water. Leaving the lip sends rider and board into the air with rotation and grabs, then a clean landing or a wipeout.

Controls: steer and lean left or right, tuck to gain speed, brake to stall under the lip, jump at the crest, spin and grab while airborne. Gravity along the wave face gives speed, so good lines matter. Score carves, air time and staying close to the breaking section. Quick restart after a fall.

Place: a tropical coast with steep, jagged green mountains, a dark headland, a small rock islet at the horizon, bright cumulus clouds and streaks of high cirrus. Low sun with a wide sparkling path on the sea. Physically based sky and tone mapping.

Camera: behind and above the rider, wide field of view, smooth lag, dropping lower at speed and pulling back for jumps so rider and wave are both visible. Water drops hit and slide down the lens, spray crosses the frame, and a faint rainbow appears in mist when the sun angle is right. Motion blur follows speed. Keep the center clear.

Minimal HUD that fades during riding. Synthesized audio: deep wave roar, hiss of the board, wind and muffled sound when underwater.

Aim for 60 fps on a mid-range GPU with adaptive quality. Test for the board sinking, spray detached from the rail, tiled water and visible seams at the horizon, then record a 30-second run.
~~~
