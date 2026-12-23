# Opus 5.6 video by @xiaokaBuddy

[Original post](https://x.com/xiaokaBuddy/status/2135325401840824778)

- **Author:** [@xiaokaBuddy](https://x.com/xiaokaBuddy)
- **Followers:** 223
- **Posted:** 2026-12-22 18:43 (北京时间)
- **Metrics:** 38 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The scene, three modes and side-by-side layout come from the frames; the scene title, the no-images rule and the closing line "Make visuals look better." come from the post. The author's full Chinese prompt was in a reply that was not reviewed here.

## 反推 prompt

~~~text
Build a single web page that shows a real-time 3D scene: "Cliff lighthouse on a stormy night" (暴雨夜悬崖灯塔). Three.js and shaders in one HTML file. No images, no external models, everything procedural. Full screen, fixed 16:9 composition with a slow camera drift, plus drag to look around.

Scene:
- a tall lighthouse with red and white bands, weathered masonry with salt stains, an iron gallery and a glowing lantern room
- it stands on a rugged black headland with grass on top, layered rock faces, and separate sea stacks around it
- next to it a small keeper's cottage with warm lit windows, smoke from the chimney, and a path with little lamps leading down
- open sea all around and a hazy mountain coast far behind

The light: a volumetric beam turns steadily and cuts through rain and mist. It lights droplets, clouds and rock as it passes, and flares slightly when it crosses the camera.

The sea: large irregular swells, dark and heavy. Waves break against the rocks, throw up white spray, leave foam that streaks and drains back, and mist hangs around the base.

Three modes, switched by a small segmented control at the top right with a smooth transition of a few seconds:
1. 暴雨雷电: storm. Driving rain in several depth layers, low racing clouds, lightning that lights the whole scene for a moment, blue-grey palette, rough sea.
2. 金色日落: golden sunset. Rain stops, the sun sits low over the water, long glitter path, orange clouds, silhouetted rocks, seagulls circling, calm swell.
3. 静谧星夜: quiet starry night. Clear sky with the Milky Way, moonlight on the water, the beam softer, cottage windows and path lamps glowing, thin smoke rising.

Sky, fog, water colour, exposure, wave height and beam strength all belong to the mode and interpolate together.

Finish: film-like tone mapping, atmospheric depth between foreground rock, headland and far coast, restrained bloom, wet reflections on stone. Foreground must stay readable even in the dark. Keep it smooth on an ordinary laptop.

Make visuals look better.
~~~
