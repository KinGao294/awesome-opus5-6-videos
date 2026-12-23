# Opus 5.6 video by @SimonNordon

[Original post](https://x.com/SimonNordon/status/2135289892586615112)

- **Author:** [@SimonNordon](https://x.com/SimonNordon)
- **Followers:** 511
- **Posted:** 2026-12-22 16:22 (北京时间)
- **Metrics:** 8971 views · 99 likes · 4 reposts · 58 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The foundry level, character, camera range and HUD come from the frames; the 350 fps figure comes from the post. The engine, combat and controls are not stated and are guesses.

## 反推 prompt

~~~text
Build a playable vertical slice of a dark-fantasy action RPG, seen from a fixed high isometric camera, with one richly detailed level: an abandoned mountain foundry. It should look like a hand-crafted modern ARPG environment and still run at several hundred frames per second on a desktop GPU.

Level: a ruined ironworks built into a grey cliff. Compose it around these landmarks:
- a tall riveted iron blast furnace with a brick chimney, its mouth pouring out glowing molten metal onto a scorched red floor
- two giant rusted waterwheels and a set of meshed iron gears against the rock
- a narrow mine railway curving across the court, with ore carts holding dull glowing coals
- cracked, uneven flagstones with missing sections that open onto a dark lower level with brick arches
- stone stairs, a rope-and-plank bridge, a timber crane, fences, a wooden signpost, a small camp with a fire
- a second dark furnace at the right, burning debris and heaps of embers
- a collapsed timber roof at the top, letting in pale daylight
Tell the story through wear: rust streaks, soot, rubble, moss, broken beams, scattered tools.

Lighting: cold, dusty daylight falls in clear diagonal shafts through the broken roof, against saturated orange firelight from below. Grey-brown stone stays muted so the lava is the strongest color. Flickering fire lights, sparks, smoke, heat shimmer, drifting dust, soft ambient occlusion, stable shadows.

Play: click to move with pathfinding over stairs and the bridge and around the holes. The hero is a small muscular warrior in dark leather with a proper run, stop and attack animation, kicking up dust. Include a dash and a few weapon skills. Wheel zooms smoothly from a close view to one showing the whole foundry; the camera follows with light damping. Fade anything that hides the hero.

HUD: minimal and centered at the bottom. A glossy red health orb on the left and a blue mana orb on the right, both showing 100, with a dark bar of eight thin gold line-icon skills and key labels between them. The active slot lights up with a gold frame and shows its cooldown.

Performance: bake static lighting and shadows, instance the stones and debris, merge static meshes, use texture atlases and level of detail, cap dynamic lights and pool particles. Measure frame time and report it honestly. No placeholder boxes or flat untextured surfaces.
~~~
