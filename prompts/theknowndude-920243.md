# Opus 5.6 video by @theknowndude

[Original post](https://x.com/theknowndude/status/2135373535157920243)

- **Author:** [@theknowndude](https://x.com/theknowndude)
- **Followers:** 66
- **Posted:** 2026-12-22 21:54 (北京时间)
- **Metrics:** 0 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The glassworks setting, weapons, boss, HUD and furnace are read from the frames. The post says it was one-shotted at xHigh and inspired by Black Ops 2 Zombies; the economy, upgrade and quest rules are inferred from what the HUD shows.

## 反推 prompt

~~~text
Build a complete round-based first-person zombie survival game that runs in the browser, inspired by the pacing of Black Ops 2 Zombies but with its own original world, names, weapons and art. Three.js, procedural geometry, textures, animation and sound, no external assets.

Setting: an abandoned glassworks at night at the bottom of a canyon of tall basalt columns, under a starry sky. In the centre stands a gigantic bottle-shaped brick kiln with iron bands and a glowing crack, circled by a channel of luminous blue molten glass. Around it: a cobbled yard, wooden fences and gates, a packing loft, brick arches, shelves of coloured bottles, piles of glowing cullet in pink, teal and amber, and old street lamps with stained-glass panes.

Enemies: burnt glassworkers with molten cracks in their bodies. They climb through barricades, shuffle, then run in later rounds. They break apart in sparks and glass splinters. Every few rounds a boss appears, "The Gaffer", tall, in a burning coat, carrying a glowing blowpipe, with a segmented health bar at the top centre.

Core loop:
- start with a pistol, the "Pontil .45", and little money
- earn points for hits, kills and repairing barricades, shown as small "+10" and "+60" pop-ups
- spend them on opening gates, wall weapons, perks and a mystery crate
- the crate is a riveted iron chest whose lid swings open in a column of orange and purple light while weapons cycle above it
- more weapons: "Marver 12" shotgun with visible glowing shells, "King Lehr" assault rifle, plus an upgrade machine that changes look and effects
- endless rounds with rising health, speed and numbers, short pauses between them
- a hidden multi-step quest with cryptic hints such as "Up in the packing loft, something still remembers fire", ending at the central kiln with a glass vessel

Feel: gloved hands, detailed weapon models, recoil, sway, sprint, reload animations, melee, hit markers, muzzle light on walls, strong impact sounds. Reliable pathfinding, no enemies stuck in walls.

HUD: large round number top left drawn like a glowing orange neon tube, hint text below it, points with a glass-shard icon bottom left, weapon outline, name, ammo "6 / 90", grenade drops and a health bar bottom right, small crosshair. Thin, slightly art-nouveau lettering.

Look: saturated night colours, purple and blue shadows against molten orange, volumetric glow, embers, wet stone reflections, motion blur on fast turns. Open with an aerial flight around the kiln, and use the same view on the game-over screen.

Controls: WASD, mouse, Shift, R, F to interact, 1/2 for weapons. Test ten rounds yourself for balance, frame rate and softlocks before finishing.
~~~
