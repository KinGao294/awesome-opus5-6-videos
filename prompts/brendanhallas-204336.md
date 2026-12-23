# Opus 5.6 video by @brendanhallas

[Original post](https://x.com/brendanhallas/status/2135275161658204336)

- **Author:** [@brendanhallas](https://x.com/brendanhallas)
- **Followers:** 11
- **Posted:** 2026-12-22 15:24 (北京时间)
- **Metrics:** 25 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The locations and visual quality come from the frames; the Vancouver subject, four-hour build and OpenStreetMap source come from the post. The flight controls and data pipeline are inferred.

## 反推 prompt

~~~text
Build a flyable simulator of Vancouver and the Sea-to-Sky region that runs in the browser. I want to move freely from downtown to the mountains and recognize real places. Use OpenStreetMap for building footprints, heights, roads, coastline and land use, and open elevation data for the terrain. Show the attribution "Map data © OpenStreetMap contributors, ODbL".

Areas that need the most care:
- Downtown and the West End: dense residential towers with varied floor counts, balconies and glass, the street grid, tree-lined blocks, marinas packed with boats, construction cranes, and the harbor with red port cranes in the distance.
- False Creek: calm water, glass condo towers along the shore and Science World with its geodesic dome over a white and red base.
- Howe Sound and Squamish: a dark green inlet, forested slopes dropping into the water, the highway following the shore, the Stawamus Chief as a bare granite wall and snowy peaks beyond.
- Whistler in winter: snow-covered village roofs, brick and timber lodges, ski runs cut through the forest on both mountains, gondola cables across the valley, frosted trees.

Do not leave OSM buildings as plain boxes. Generate facades by type and height, with window grids, balconies, roof equipment and believable colors, varied by a stable seed. Model the landmarks by hand.

Rendering: physically based sky and sun, layered aerial haze that gives real distance, volumetric-looking scattered clouds with shadows, water with ripples and reflections of the skyline, instanced trees by the hundred thousand, and level of detail that streams in without obvious popping. Aim for the look of drone footage. Support time of day and season, with warm low sun downtown and clear cold light in Whistler.

Controls: smooth drone flight with mouse and keyboard, speed adjustment, and a small location menu that flies me to each area. Add a tour mode with slow, wide aerial moves: over the West End towers, low across False Creek, along the Howe Sound shoreline, then down into Whistler Village. Hide the interface during the tour.

Work in stages: terrain and water first, then buildings, then landmarks, then lighting. Compare screenshots with what each real place looks like and fix the biggest differences each time.
~~~
