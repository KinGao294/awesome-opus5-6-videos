# Opus 5.6 video by @svennpetter

[Original post](https://x.com/svennpetter/status/2135356878615892192)

- **Author:** [@svennpetter](https://x.com/svennpetter)
- **Followers:** 2084
- **Posted:** 2026-12-22 20:48 (北京时间)
- **Metrics:** 16 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Buildings, dusk light and camera tilt are from the frames; the location, 50-metre scope, recent rain, open map data and custom renderer are from the post. The renderer details are suggestions.

## 反推 prompt

~~~text
Recreate 50 metres of Dronning Eufemias gate in Oslo's Bjørvika district, at blue hour in late autumn, just after rain has stopped. Start from open map data for footprints, heights, road layout and trees. Do not use a game engine: write the renderer yourself from scratch, and output a video that looks like someone filmed it on a phone while walking.

What must be there:
- the tall residential and office blocks of the street: one with a pale, reflective metal-panel facade, irregular windows and recessed balconies lined in warm wood with small orange wall lamps; next to it a slim dark glass tower with horizontal light bands; then a stepped dark-gray block with a strict grid of square windows
- a two-storey glazed ground-floor volume with bright white interior, visible ceiling lights and furniture, and a restaurant front in warm copper light with an illuminated sign
- wide boulevard with tram and car lanes, low hedges, benches, bins, bicycle parking, a traffic signal, slender steel street lamps with flat LED heads
- bare young trees with fine, naturally branching twigs in front of the facades

Windows are not a texture. Give rooms depth with parallax interiors, varied color temperature, some blinds, some people-sized shadows, some dark. Around half of the rooms are lit.

Light: deep blue sky with soft broken cloud, no direct sun, ambient light falling off between the buildings, warm interiors against the cold facade. Metal panels reflect sky and neighboring lights with slightly different angles per panel. The paving is damp, with shallow puddles in the low spots reflecting lamps and lit windows; dry patches are starting to show.

Renderer: path tracing or a hybrid with proper global illumination, physically based glass, metal and wet stone, soft shadows, temporal accumulation and denoising that does not smear the branches.

Camera: 24-28 mm equivalent, eye height. Begin looking up steeply at the residential facade, drift past the trees so branches slide in front of the buildings, pan across the street canyon and the sky, then tilt down to reveal the full length of the wet boulevard and hold. Light handheld sway, small exposure adaptation, faint noise. One continuous take, 16:9, no titles.

Compare your result to the map and known street proportions and correct building heights, spacing and road width before the final render.
~~~
