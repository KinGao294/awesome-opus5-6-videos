# Opus 5.6 video by @BenoitAtMakkr

[Original post](https://x.com/BenoitAtMakkr/status/2135371208057381346)

- **Author:** [@BenoitAtMakkr](https://x.com/BenoitAtMakkr)
- **Followers:** 162
- **Posted:** 2026-12-22 21:45 (北京时间)
- **Metrics:** 7 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The before/after wipe, biome names, four heroes and Steam end card are visible in the frames; the low-contrast corridor problem, style preservation and performance gain come from the post. Engine-level techniques are inferred.

## 反推 prompt

~~~text
The corridors between rooms in my co-op dungeon game, Dungeonator 3000, do not have enough contrast. Floor, rocks and walls blend together, so players cannot quickly see where they can walk. Improve them without changing the game's style, and make them run at least as well as they do now.

Start by looking at the current corridors in every biome. Take screenshots from the real gameplay camera and record draw calls, triangles and frame time as a baseline.

What is wrong now: corridor edges are rows of round, repeated boulders or bushes in nearly the same colour as the ground.

What I want
- Replace the boulder rows with continuous faceted low-poly cliff walls, with a clear top edge, a lighter upper surface and darker vertical faces. The walkable floor must read instantly from the high three-quarter camera.
- Keep the chunky toy-like shapes, flat colours, soft lighting and playful mood.
- Separate floor and wall by value first, hue second. Character rings (green, pink, blue, yellow), pickups and projectiles must stay the brightest things on screen.
- Give each biome its own wall:
  - Default dungeon: blue-violet rock, near-black plum floor, small skulls, candles, and the odd glowing vending machine tucked into an alcove.
  - Dino Jungle: ochre earth cliffs topped with grass, big leaves and palm trees, dark olive ground, nests and glowing plants.
  - Freezer Burn: pale blue ice cliffs capped with snow, glowing crystals, frozen floor patches, garden gnomes and frosted props.
- Props sit against walls, never in the path or over collision.
- No gaps where corridors meet rooms, and collision must match the visible wall.

Performance: merge or instance wall segments, share materials, bake variation into vertex colours, cull what the camera cannot see. Compare against the baseline and show me the figures.

Then make a short comparison video from actual gameplay
- Same four characters, same path, same camera in both versions. A thin glowing vertical line sweeps across, with a grey "BEFORE" tag at top left and a green "NOW" tag at top right.
- Open on "SAME DUNGEON. NEW LOOK." in chunky outlined arcade lettering, yellow and cyan. Name each biome at the bottom as it appears, and let the new version fill the frame before moving on.
- End in the colourful games-room hub with the four heroes seen from behind, the "DUNGEONATOR 3000" logo dropping in and a yellow "WISHLIST ON STEAM" button.
~~~
