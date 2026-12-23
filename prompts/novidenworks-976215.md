# Opus 5.6 video by @novidenworks

[Original post](https://x.com/novidenworks/status/2135283604208976215)

- **Author:** [@novidenworks](https://x.com/novidenworks)
- **Followers:** 193
- **Posted:** 2026-12-22 15:57 (北京时间)
- **Metrics:** 35 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post states one shared prompt, pure Three.js, no ready-made models and no external textures; the layout, flowers, arches, fountain and pavilion come from both the Opus 5.6 and Astra 6.3 panels. The exact original wording is unknown.

## 反推 prompt

~~~text
Create a 3D rose garden in a single HTML file with pure Three.js. No imported models, no external textures or images: all geometry, materials and textures must be generated in code. It has to run the first time with no console errors.

Layout: a formal garden, symmetrical around a wide pale gravel path. Long rose beds with low stone or hedge edging line the path, red on the left and yellow on the right. Further in are curved beds of pink, white, peach and purple. White metal arches wrapped in climbing roses stand over the path. At the center is a round plaza with a tiered white stone fountain, and behind it a small white domed pavilion. Winding side paths cut through trimmed lawn. Add slim cypresses, clipped round shrubs, stone urns, benches, a tall boundary hedge and a belt of full green trees behind.

Roses: thousands of plants, instanced. Up close each bloom must show layered spiral petals that curl at the edge, on stems with leaves, varied in size, angle, openness and shade. No flat discs and no repeated grid. Use simpler versions in the distance.

Fountain: three basins, water falling in thin sheets from tier to tier, a ring of jets arcing into the lower pool, clear turquoise water with moving ripples, small splashes and droplets.

Atmosphere: a bright late spring morning, blue sky with thin streaked clouds, warm sun, soft tree shadows across the paths, light haze in the distance. Flowers and leaves sway in a breeze, loose petals drift over the path, a few butterflies move between beds.

Camera: an automatic tour of about 45 seconds that loops smoothly:
1. raised opening view down the main axis toward the fountain and pavilion
2. descend and skim low beside the red roses, petals close to the lens
3. pass under a rose arch
4. half-orbit the fountain at eye level
5. rise again over the purple and peach beds for a wide view

Dragging takes over with orbit controls, and the tour resumes after a few idle seconds. No UI beyond that.

Use soft shadow maps, ACES tone mapping and natural greens that are not neon. Avoid shimmering foliage and geometry clipping the camera. Keep it at 60 fps on a mid-range GPU.
~~~
