# Opus 5.6 video by @CptRomania

[Original post](https://x.com/CptRomania/status/2135308700273594861)

- **Author:** [@CptRomania](https://x.com/CptRomania)
- **Followers:** 74
- **Posted:** 2026-12-22 17:37 (北京时间)
- **Metrics:** 38 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Dutch captions, telemetry and scenes come from the frames; "Starship Flight 16" comes from the post. Intermediate scenes and the rendering stack are inferred, and mission details should be checked against real sources.

## 反推 prompt

~~~text
Create a complete 3D animated explainer of SpaceX Starship Flight 16, from ignition to the final catch, in 16:9. Build it with Three.js and render to MP4. All on-screen text in plain Dutch for a general audience. Look up the published flight plan first, and base times, altitudes and speeds on it.

Persistent interface, white condensed sans with an amber accent:
- top left: chapter title with a small amber bar, e.g. "Lancering"
- top right: "3D-animatie, geen echte beelden"
- bottom left: one or two short sentences explaining what is happening
- bottom right: large mission clock ("T+00:06:11"), "hoogte" in m or km, "snelheid" in km/u, and a small engine diagram whose dots light up for the engines that are firing. Show "versneld" when time is sped up.

Scenes:
1. "Lancering": the coastal launch site under blue sky and broken clouds. Stainless steel booster, dark-tiled ship, black lattice tower with arms. Vapor at the base, 33 engines start three seconds before liftoff, dust and steam roll outward, slow climb.
2. Ascent and hot staging, plume widening as air thins, then booster turnaround.
3. "De booster wordt gevangen": long-lens view upward as the booster falls past a big cloud on its engines, then settles between the tower arms. Explain why the previous flight skipped this.
4. "Veertien rondjes om de aarde": the full Earth against black with accurate continents, clouds, a soft night edge and an amber orbit line. A progress line along the top marks "controle 1", "controle 2", "controle 3" and "terugkeer". A counter shows "rondje 11 van 14". Mention the alternative landing spots at sea.
5. Reentry: belly-first, glowing plasma around the heat shield, flaps adjusting.
6. "De tweede vangst": the ship flips upright, descends on its engines beside the tower with the coast behind, and is caught by two pins below the front flaps, 22 hours and 32 minutes after launch.

Look: realistic daylight, volumetric-feeling clouds, brushed steel reflections, layered exhaust with a bright core, haze at distance. Vehicles must be the right size relative to the tower, and motion must feel heavy.

Camera: tripod-like ground views, tracking telephoto shots, a slow orbit in space, one tower-height view for the catch. Telemetry drives the animation, so clock, altitude, speed and engine count always agree with the picture. Leave each caption up long enough to read twice.
~~~
