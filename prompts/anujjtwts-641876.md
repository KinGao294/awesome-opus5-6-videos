# Opus 5.6 video by @anujjtwts

[Original post](https://x.com/anujjtwts/status/2135249691885641876)

- **Author:** [@anujjtwts](https://x.com/anujjtwts)
- **Followers:** 52
- **Posted:** 2026-12-22 13:42 (北京时间)
- **Metrics:** 24 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says it was a single typed sentence, 13 minutes of work, no 3D models, with 1,698 cars, 2,198 trees, rooms behind windows and an interactive bend. This is therefore a longer reconstruction than the original; the layout, light and tunnel view come from the frames, and the control details are guesses.

## 反推 prompt

~~~text
Build an interactive city in the browser that I can bend: at first an ordinary flat city, and then the ground curls up on both sides until the streets climb the walls, close overhead and form a tunnel of city around the camera. Think of the folding streets in a dream. Three.js, everything procedural, zero 3D models and no downloaded textures.

The city:
- a straight central avenue with several lanes, white lane lines and crosswalks, crossed by a regular grid of side streets, plus an elevated line and a large arch building at the end of the axis
- varied blocks: red brick buildings with flat roofs, cream stone apartment houses with mansard roofs, stepped office towers, dark glass slabs, a few pointed towers. Roofs have vents, water tanks, antennas and green terraces.
- parks with paths, and street trees in green and autumn yellow, about 2,000 in total
- about 1,700 cars driving in their lanes with head and tail lights, following the road as it bends
- windows with real depth: rooms with walls, furniture and warm lamps behind the glass, using interior mapping so the parallax is correct when the camera passes

The bend is the main thing. Apply it on the GPU as one continuous deformation of the whole world, so buildings stay perpendicular to the curved ground, nothing tears, and cars and trees remain attached. Shadows, fog and culling must use the bent positions. A slider or drag changes the amount from flat to fully closed at any time, with smooth easing.

Light: low golden sun at the far end of the axis, dense warm haze, pale cream sky, long soft shadows. When the city closes, the sun becomes the bright center point of the tunnel and all streets run toward it. Muted gray, brown and beige with small yellow accents. Light film grain and gentle motion blur at the edges.

Camera: start at rooftop height over the avenue, then drive forward along the street and continue up the side of the city, so I can look up at the street I came from. A slow roll in the closed state. Also free control: drag to look, scroll for speed.

Use instancing and level of detail for a steady 60 fps. Show counts of cars and trees only in a small optional panel. Open with an automatic flight of about 25 seconds that shows flat, bending and closed states, then hand over control.
~~~
