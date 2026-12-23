# Opus 5.6 video by @chanduuu_cs

[Original post](https://x.com/chanduuu_cs/status/2135258042170314992)

- **Author:** [@chanduuu_cs](https://x.com/chanduuu_cs)
- **Followers:** 5624
- **Posted:** 2026-12-22 14:16 (北京时间)
- **Metrics:** 566 views · 29 likes · 4 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface, copy, three themes and the city-to-QR change are all visible in the frames; the post only says it was built in five minutes. Three.js and the exact animation behaviour are assumptions.

## 反推 prompt

~~~text
Build a single-page web toy called "Pink city QR" with the tagline "Every link builds its own skyline." The user pastes a URL and its real QR code becomes a tiny 3D city. From the side it is a skyline; from directly above it is a scannable QR code. Use Three.js and a proper QR encoder, all geometry procedural.

City:
- Every dark QR module is a building on a square cream slab with a thick coloured edge. Light modules stay as empty ground.
- Height comes from a hash of the URL, so the same link always gives the same city. Cluster the tallest towers near the middle.
- Inspired by Jaipur: warm facades with rows of small windows, flat parapets, stepped tops, and domed pavilions on the three finder patterns.
- Small round trees line the slab in the quiet zone, and tiny vehicles and people move along the edges. Keep them pale or sparse enough that they never break scanning.
- Six or seven diamond kites in red, orange, yellow, teal, purple and white float above on wavy tails.

Interaction:
- Editing the URL rebuilds the city, with buildings dropping and rising in a quick wave.
- Drag to orbit with inertia. Tapping the city or pressing "Show QR" swings the camera smoothly to a top-down orthographic view, flattens the shadows, fades the kites and raises contrast until the code reads. Press again to return.
- "Save QR" downloads a clean, high-resolution PNG.
- After each build, decode the top-down render to confirm it scans, and raise error correction if it fails.

Themes, cross-fading over about 600 ms and recolouring city, sky and panel together:
- Pink city: coral-to-peach gradient, terracotta buildings, burgundy roofs and button
- Harbour: aqua-to-mint gradient, white buildings with cobalt roofs, blue button
- Midnight: deep teal gradient, near-black green buildings with lit yellow windows, pale yellow slab and button

Layout: title top left in a high-contrast display serif, tagline below in a friendly sans. The city fills the centre. A rounded control card sits at the bottom centre with the URL field (default https://en.wikipedia.org/wiki/Jaipur), a row with the three theme buttons, "Show QR" as the filled primary and "Save QR", then the hint "Drag to look around, tap for the QR." The selected theme gets an outline.

Style: flat illustrated shading, crisp edges, soft directional shadow, no photorealism. Use instancing to keep it at 60 fps, and make it work on touch.
~~~
