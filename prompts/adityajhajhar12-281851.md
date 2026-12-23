# Opus 5.6 video by @AdityaJhajhar12

[Original post](https://x.com/AdityaJhajhar12/status/2135268076539281851)

- **Author:** [@AdityaJhajhar12](https://x.com/AdityaJhajhar12)
- **Followers:** 3144
- **Posted:** 2026-12-22 14:55 (北京时间)
- **Metrics:** 680 views · 15 likes · 3 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The voxel island and day-to-night task come from the post; the details come from the frames and favor the Opus 5.6 panel, using elements shared by all three models. Library and controls are assumptions.

## 反推 prompt

~~~text
Build a voxel floating island with a full day-to-night cycle in a single HTML file using Three.js. Everything is made of cubes generated in code, with no external assets. It should run smoothly and look like a finished diorama.

ISLAND
- A thick, irregular island hanging in open sky. Grass on top with blocky green overhangs and vines, then layers of brown earth, orange clay and grey stone, tapering into dark rock with cyan and purple crystals hanging from the underside.
- On top: a cosy cottage with a stepped red roof, timber frame and lit windows; a path with lanterns and a fence; dense dark pines and round green trees; one large pink cherry tree and one golden autumn tree; a grey rocky peak at the back.
- Water starts as a small waterfall on the peak, gathers in a pond or stream crossed by a little wooden bridge, then falls over the island's edge as a long waterfall of moving blue and white voxels that breaks up into the void.
- Around it: several small satellite islands, one topped with a cluster of large glowing cyan crystals, chunky voxel clouds drifting below and beside, and a few birds circling.

DAY TO NIGHT, about 30 seconds per loop, continuous
- Day: clear pale blue sky, bright sun, crisp soft-edged shadows.
- Sunset: peach and cream sky, long shadows, warm rim light, island sides falling into shade.
- Dusk: rich violet sky, first stars. Lanterns and cottage windows switch on one by one with warm bloom.
- Night: deep indigo, moon and stars, fireflies around the trees, crystals under the island pouring out cyan light.
- Dawn, then back to day without a jump.
Drive sun direction, light color, sky gradient, fog, shadow and emissive strength from one time value.

CAMERA AND CONTROLS
Slow automatic orbit at a three-quarter angle, starting slightly above and dipping lower at dusk to show the glowing underside. The whole island stays in frame. Drag to orbit, scroll to zoom, a small slider to scrub time of day and a pause button.

QUALITY
Use instanced meshes, vary cube color slightly, add ambient occlusion in the corners and restrained bloom so lights glow without hiding the shapes. Check day, sunset, dusk and night views before finishing.
~~~
