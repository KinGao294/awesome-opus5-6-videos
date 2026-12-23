# Opus 5.6 video by @qingzhoucloud

[Original post](https://x.com/qingzhoucloud/status/2135308095081599332)

- **Author:** [@qingzhoucloud](https://x.com/qingzhoucloud)
- **Followers:** 6064
- **Posted:** 2026-12-22 17:34 (北京时间)
- **Metrics:** 227 views · 5 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The waves, surfer, coast and HUD layout come from the frames; C++17, OpenGL, four giant waves and several surf moves come from the post. Wave names, most tricks and the exact controls are inferred, because the HUD text is mostly too small to read.

## 反推 prompt

~~~text
Write a big-wave surfing game in C++17 with OpenGL, no game engine. The ocean is the star: it has to look heavy, translucent and dangerous. Interface in Simplified Chinese.

Wave: a towering breaking wave that keeps peeling along its length. Build the face from a parametric profile that steepens, throws a lip forward and closes into a barrel, and move the surfer on that same surface. Water shading: emerald and turquoise where sunlight passes through the thin upper face, deep navy in the trough, vertical streaks being drawn up the face, Fresnel sky reflections, fine ripples. Foam: lace-like patches on the flat water, a dense exploding whitewater section behind the surfer, mist blown off the crest. Render spray as soft lit particles, never hard squares.

Four waves to choose from at the top left, each with its own shape, size, light and coastline. Examples: a sunny peak with a wide open shoulder, a village headland with white blue-roofed buildings and a church tower on sandy cliffs, a dark heavy barrel over exposed rocks, and a sunset giant with pink-gray sky.

Surfer: athletic, shirtless, orange board shorts with a patterned side panel, barefoot on a white board with blue ornament. Skeletal animation with IK so feet stay on the board and the trailing hand touches the water in a deep turn. Moves: bottom turn, cutback, top turn, tube ride crouch, noseride standing tall, aerial. Arms balance naturally with no elbow flips. The board carves a white trail that stays on the wave face.

Controls: A/D to lean and carve, W/S to pump or stall, number keys 1 to 4 for tricks, mouse to orbit. Physics should reward staying near the pocket; get caught by the lip and you wipe out, then restart quickly.

HUD: minimal white text. Current move name in a large serif at the lower left, e.g. "底转", with a one-line hint under it; key hints at the lower right; toggles for camera, slow motion and hide UI at the top right.

Camera: low chase view near the water, looking up at the wall, with alternatives from inside the barrel and a close side view. Slight lag, spray on impact, subtle shake as the lip lands. Hold 60 fps at 1080p.
~~~
