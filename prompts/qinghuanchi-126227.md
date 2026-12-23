# Opus 5.6 video by @qinghuanchi

[Original post](https://x.com/qinghuanchi/status/2135353253605126227)

- **Author:** [@qinghuanchi](https://x.com/qinghuanchi)
- **Followers:** 4352
- **Posted:** 2026-12-22 20:34 (北京时间)
- **Metrics:** 68 views · 5 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Title, 30-second length, 900 frames, simulated elements, synthesized score and the Python + Blender Cycles pipeline come from the post; desk objects, hand and splash come from the frames. The link between shots is inferred.

## 反推 prompt

~~~text
Make a 30-second short film titled 《造物主的桌面》 (The Creator's Desk) using Python and Blender Cycles only. Zero external assets: no downloaded models, textures, HDRIs or samples. 900 frames at 30 fps, 16:9, and it must render on a laptop RTX 4060 in about four hours.

Idea: at night, on a wooden desk, an unseen maker creates a small world, and the world creates its maker's hand.

Set: dark walnut desk, porcelain cup and saucer with blue patterning, ink bottle with a feather quill, stack of old books, wooden ruler, brass pocket watch on a chain, brass orrery lamp with a warm bulb, wooden chair with a red leather cushion. Behind it a paned window opens onto deep blue and violet nebula and stars, with bookshelves in shadow.

Sequence:
1. 0-6s: a glowing drop falls. Extreme slow-motion crown splash with glassy spikes, separate beads and ripples, lit from inside.
2. 6-14s: where the water settles, land rises from the desk. Mountains form and erode, a snowy peak appears, turquoise rivers cut to the coast, forests spread. High view so the island reads as an object between cup and ruler.
3. 14-20s: warm city lights grow along the rivers like roots. Flocks of birds circle, a tiny translucent whale swims through the air.
4. 20-26s: sparks stream across the island and build a giant hand out of it: gold wire lattice first, then white ceramic plates and brass finger joints.
5. 26-30s: the finished hand stands upright, palm to camera, gold light in its cracks, gold flakes swirling. The fingers open and the lamp flares. Hold.

Simulate rather than fake: hydraulic erosion for terrain, boids for birds, a growth algorithm for the city, fluid or a convincing analytic model for the splash. Use seeds and cache results.

Look: macro lens, shallow focus, low-key light with one warm lamp against cool window light, wood and brass reflections, controlled bloom, slow continuous camera drift.

Score: synthesize it in code. Water note, low strings, small bells as cities light up, a full chord when the hand completes. Test every shot at low samples first, estimate the render time, then render with denoising. Small handwritten signature lower right.
~~~
