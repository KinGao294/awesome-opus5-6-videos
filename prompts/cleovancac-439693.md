# Opus 5.6 video by @cleovancac

[Original post](https://x.com/cleovancac/status/2135273730167439693)

- **Author:** [@cleovancac](https://x.com/cleovancac)
- **Followers:** 104
- **Posted:** 2026-12-22 15:18 (北京时间)
- **Metrics:** 313 views · 3 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post describes a living spherical city in one HTML file with Three.js, a follow-up prompt for photorealism, procedural PBR materials, day-to-midnight light, an equatorial train and harbor fireworks. Districts, the ferris wheel and camera views are from the frames; the wording is reconstructed as one combined prompt.

## 反推 prompt

~~~text
Build a living city that covers an entire small planet, in a single HTML file with Three.js. Everything is procedural: geometry, PBR textures, sky and motion. Aim for a photoreal architectural miniature, not a low-poly toy.

Planet: a small sphere where buildings stand along the surface normal, so the horizon curves sharply and towers fan outward. Roads follow a grid of latitude and longitude lines, with roundabouts and squares. Districts blend into one another:
- downtown: glass towers, a stepped art-deco spire, brick mid-rises, and one landmark tower with twisted stacked floors in its own plaza
- old town: terracotta roofs around a fountain square, small parks and pools
- harbor: water with a wooden pier, a large ferris wheel, sailboats, cranes and stacked containers
- hills with dense trees and a stadium on top

An elevated railway runs around the equator with a train always circling. Add cars on the roads, gulls near the harbor, chimney smoke, slowly turning cranes and wheel, and small puffy clouds orbiting above the surface.

Materials: brick with mortar and color variation, limestone, concrete, asphalt with lane markings, and glass that reflects the sky with slightly different tint per pane. Generate color, normal and roughness for each. Water has moving normals and real reflections of the lights.

Time runs from noon to midnight in about 40 seconds: clear pale daylight, a hazy pink-gold sunset with long shadows, then deep blue night. Windows, street lamps and pier lights come on one by one. At midnight fireworks launch over the harbor in white, green and red, reflected in the water.

Camera tour, one flowing path: whole planet floating in blue sky; descent to downtown and an orbit around the twisted tower; low flight along the railway to the harbor at sunset, facing the ferris wheel; the same view at night for the fireworks; pull back to the glowing planet. Dragging takes over the orbit, and scrolling zooms from space to street level.

Use instancing, soft shadows, ambient occlusion, haze and filmic tone mapping. Keep it at 60 fps.
~~~
