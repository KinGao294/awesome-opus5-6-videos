# Opus 5.6 video by @ClaudeCodejyuku

[Original post](https://x.com/ClaudeCodejyuku/status/2135273785129664774)

- **Author:** [@ClaudeCodejyuku](https://x.com/ClaudeCodejyuku)
- **Followers:** 412
- **Posted:** 2026-12-22 15:18 (北京时间)
- **Metrics:** 544 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post states the premise and facts: a dandelion seed travels from meadow to space in 60 seconds, 8 scenes, about 17.5 million polygons, image and music made only with C++ code. Meadow, cloud and jellyfish scenes are from the frames; the last sampled frame is plain white and the remaining scenes are inferred.

## 反推 prompt

~~~text
Write a C++ program that renders a 60-second film and its soundtrack from nothing but code. No photos, no models, no samples, no game engine. Subject: a single dandelion seed travels from a meadow to outer space. 16:9, 1080p, frames piped to ffmpeg.

The seed is the main character: a thin brown body, a fine stem and a white parachute of delicate hairs. It is always near the center third of the frame, always lit a little better than its surroundings, and moves with soft, believable drift.

Eight scenes, joined by continuous motion so the journey feels like one breath:
1. Meadow at golden hour. Macro view of a full dandelion head backlit by a low sun, dense grass, red poppies out of focus. Wind arrives and seeds break away.
2. Low flight through grass and flowers, blades passing close to the lens.
3. Rising over the field, trees and a river, other seeds around it.
4. Into the clouds. Huge sunlit cumulus with soft volumetric edges, warm light inside, blue sky and sun above.
5. Rain and mist, the seed passing between hanging droplets.
6. A dream sea at night. Hundreds of translucent jellyfish in cyan, violet and amber rise through dark blue with drifting white specks, long tentacles trailing. The seed floats among them; one passes very close to camera.
7. The jellyfish thin out into stars. Earth's curve below, thin blue atmosphere, then deep space.
8. The seed glides toward a light that grows until the frame is pure white. Hold on white, then a hint of green: a new sprout.

Rendering: write a path tracer or a high-quality rasterizer with instancing, so grass, hairs and jellyfish can be real geometry in the millions. Shallow depth of field with round bokeh, subsurface light through petals and seed hairs, volumetric clouds, motion blur, filmic color, light grain. Denoise without smearing the fine hairs.

Music, synthesized in the same program: soft piano-like tones and strings with wind underneath, starting sparse, opening up in the clouds, becoming glassy and slow with the jellyfish, swelling into the white. Scene changes land on musical phrases.

Render low-resolution test frames of each scene first and check them before the final render.
~~~
