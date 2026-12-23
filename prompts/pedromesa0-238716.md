# Opus 5.6 video by @PedroMesa0

[Original post](https://x.com/PedroMesa0/status/2135257485766238716)

- **Author:** [@PedroMesa0](https://x.com/PedroMesa0)
- **Followers:** 40
- **Posted:** 2026-12-22 14:13 (北京时间)
- **Metrics:** 23 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The frames show the author on camera reacting to an X post in which xQc plays an Opus 5.6 digging game; the "right way" to code games theme comes from the post. The spoken advice is not legible beyond caption fragments, so this reconstructs the digging game shown, with unseen mechanics inferred.

## 反推 prompt

~~~text
Make a first-person digging game that runs in the browser. Three.js, everything generated in code, playable from the first build.

Core loop: dig down, find valuables, earn money, upgrade, dig deeper. The player starts with a basic shovel on a small patch of earth. Each swing removes a real chunk from a deformable voxel or signed-distance terrain, leaving a rounded, irregular tunnel. Dirt breaks into clods and dust that fall with physics.

Progression: soil layers change with depth, from warm brown earth through orange clay to cold grey-teal rock with embedded crystals. Harder layers need better tools. Treasures sit partly buried and must be uncovered; the prize find is a large two-handled golden trophy, glowing at the end of a round shaft. Money climbs from tens of dollars to tens of thousands, and upgrades improve digging speed, radius, stamina and light.

Interface: minimal. Cash total in green at upper right, a short objective line at the top, a stamina or tool bar at lower left, a small crosshair and a brief value pop when something is collected.

Look: moody underground lighting from a headlamp, warm bounce off the soil, rim light on metal, dust in the beam. Gold should stand out clearly against dull earth. First-person camera with weighty swing animation, small impact shake and debris hitting the view.

Audio: synthesized thuds that change with material, crumbling dirt, a bright chime for treasure.

Work in the right order:
1. Get movement and one satisfying dig action working, and play-test it.
2. Add terrain layers and collectibles.
3. Add economy and upgrades, with values in one config file.
4. Add lighting, particles and sound.
5. Check performance, collision and falling through the terrain.
After each stage, run the game, take a screenshot, list what feels wrong and fix it before going on. Keep the systems in separate modules.
~~~
