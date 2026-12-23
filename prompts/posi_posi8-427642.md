# Opus 5.6 video by @posi_posi8

[Original post](https://x.com/posi_posi8/status/2135301842003427642)

- **Author:** [@posi_posi8](https://x.com/posi_posi8)
- **Followers:** 5984
- **Posted:** 2026-12-22 17:10 (北京时间)
- **Metrics:** 1649 views · 26 likes · 5 reposts · 12 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The maneki-neko, moss, stone gear, bronze needle and overgrown ruin come from the frames; the custom C++ renderer, procedural plants and birds, ceiling collapse, dust, bell reverb and generated music come from the post. The order of events between frames is inferred.

## 反推 prompt

~~~text
Make a short photoreal film about an ancient machine still counting years in an overgrown ruin. Write your own offline renderer in C++: no Blender, no Three.js, no game engine, no downloaded assets. Generate all geometry, textures, animation and audio in code and output an MP4 of about 45-60 seconds in 2.39:1.

Setting: the year 3026. A roofless concrete hall reclaimed by moss, ferns and vines. In the middle sits a weathered ceramic maneki-neko, the beckoning cat.

The cat: off-white glaze, crazed and stained, red paint flaking inside the ears, one painted eye almost worn away, faint whiskers, a faded red collar with a tarnished bell, moss on its head and shoulders. Its raised paw holds a small fern frond with a water drop hanging from the tip.

Shots, long lens and shallow focus:
1. Low through wet moss, the cat half in shadow. The drop swells on the frond.
2. Macro on a huge stone calendar gear with thick teeth and engraved years, 3020, 3021, 3022 and on. A slim brass needle points to the current one, and "3026" stands out in worn gold numerals.
3. The mechanism: a vertical toothed rack, an iron shaft and vines wrapped around the parts. It strains, then moves one tooth. Leaves tremble.
4. The bell rings. Birds burst away, part of the ceiling gives way, and fragments and dust fall through a shaft of light.
5. Back to the cat, closer and brighter. Dust settles, the drop falls into a small dark bowl of water beside it.

Rendering: path-traced soft daylight, subsurface light in leaves, wet speculars, layered dirt and lichen, real depth of field and motion blur, restrained green-grey grade, light grain. Simulate the debris as rigid bodies and the dust as a volume.

Sound: drips, distant birds, grinding stone, a bell with a long hall echo, crumbling concrete, sparse quiet music that leaves room for silence.

Test at low sample counts, inspect a still from each shot, then render the final. Avoid repeated plants and clean plastic-looking surfaces.
~~~
