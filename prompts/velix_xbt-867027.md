# Opus 5.6 video by @velix_xbt

[Original post](https://x.com/velix_xbt/status/2135311812291867027)

- **Author:** [@velix_xbt](https://x.com/velix_xbt)
- **Followers:** 21124
- **Posted:** 2026-12-22 17:49 (北京时间)
- **Metrics:** 2273 views · 12 likes · 0 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The two bottles, model labels, running costs and the dive through the glass come from the frames; "same prompt", plain JavaScript and the ship, guns and fortress come from the post. This is reconstructed from what both versions share, so individual style details differ between them.

## 反推 prompt

~~~text
Build an interactive 3D ship in a bottle in plain JavaScript with raw WebGL: no libraries, no external models or textures. A naval battle is happening inside the glass, and the viewer can fly in. Runs full screen in the browser.

Outside: a corked glass bottle lying on its side, floating in dark space with faint stars and a soft teal haze. Thick glass with bright rims, long window reflections, refraction of the contents and a darker edge where it curves. The cork has real grain and speckles, with a collar around the neck. The bottle turns slowly.

Inside: a stormy miniature sea fills the lower third.
- Ship: a hulking scrap-metal warship patched together from rusty plates, gray panels and mismatched blocks, rows of lit windows, chimneys, heavy guns and a jaw of jagged teeth at the bow.
- Fortress: a scrap-built sea fort facing it near the neck of the bottle, with towers, a toothed gate, lamps and gun ports.
- Battle: ship and fort trade fire. Muzzle flashes light the smoke and the glass from within, shells arc across, debris flies, hits leave drifting smoke.
- Weather: slanting rain, wind-driven foam, waves that break against the hull, the fort and the inside of the bottle.
- Below the surface: the waterline is visible through the glass, with sunken wreckage, scrap gears and glowing plants on the bottom.

The ship pitches and rolls on the same wave function that moves the water. The water must meet the curved glass cleanly and never leak out.

Camera, default 30-second loop:
1. Slow orbit of the whole bottle, so it reads as a small object.
2. Move close along the side while the guns fire.
3. Pass straight through the glass with a brief flash of refraction and a change in sound.
4. End at the waterline between the ship and the fortress, rain in the lens, block-built hull towering overhead. The scale should flip: it no longer feels tiny.
5. Pull back out and loop.

Controls: drag to orbit, scroll to zoom through the glass, a slim bottom bar with pause, timeline scrubber, storm intensity, and toggles for light and camera. Keep the interface small and quiet. Procedural audio for rain, sea and cannon, muffled outside and full inside. Target 60fps; instance the repeated blocks.

For a comparison video, run the same prompt on both models, record the same camera path, and put the model name and running cost at the top center in white and green.
~~~
