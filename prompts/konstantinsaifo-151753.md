# Opus 5.6 video by @konstantinsaifo

[Original post](https://x.com/konstantinsaifo/status/2135276657636151753)

- **Author:** [@konstantinsaifo](https://x.com/konstantinsaifo)
- **Followers:** 5215
- **Posted:** 2026-12-22 15:30 (北京时间)
- **Metrics:** 3575 views · 48 likes · 10 reposts · 38 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The factory, engine, counters and logo come from the frames; 3,196 parts, removing the case, lighting it up and the 50-a-year question come from the post. The bottleneck model behind the numbers is inferred.

## 反推 prompt

~~~text
Build an interactive 3D gas turbine factory that runs in the browser. I should be able to take a turbine apart, look inside, fire it up, and then work out why the production line cannot reach 50 turbines a year. Three.js, all geometry procedural.

The turbine: an industrial gas turbine with 3,196 individual parts on a black steel cradle. White intake bell, polished steel compressor with 6 stages and 658 blades and vanes, bronze-toned hot section, wide exhaust cone with struts, bolted split casing, plus white, black and orange pipes and cables along the side. Blades are twisted airfoils set into discs on one shaft. Use instancing so it stays smooth.

The hall: a long bright assembly building. Glossy gray concrete with yellow and white floor markings, black steel columns, ribbed gray walls, high windows, strip lights, a yellow overhead crane, shelving with blue bins, red tool cabinets, crates, work platforms and workers in orange vests and hard hats.

Chapters, controlled by scroll or simple buttons:
1. Assemble: thousands of parts hang in the air, spread out along the engine axis. Dragging pulls them into place in a believable order: shaft, discs, blades, casings, pipes. Counter: "Parts in place 417 of 3,196".
2. Open: the upper case halves lift off on the crane. The camera glides low along the blades. Click a stage for its name and count.
3. Light it: the rotor spins up, air flows through the compressor, combustion glows and the exhaust shimmers with heat.
4. The line: pull back to a row of turbines at different stages of completion. A panel shows turbines a year, crews and the current jam. Start at 12 a year with 8 crews, stuck at "Pipes and wiring", with the jammed station glowing red. I can add crews and move them between stations; the bottleneck shifts accordingly. Goal: 50 a year, reachable with about 28 crews.

The throughput must come from a real station-by-station calculation, not a scripted number.

Style: realistic PBR metal, soft daylight reflections, light haze, small black readout panel at the top right, thin white type, wordmark "AIRSUP" at the top left. Smooth cinematic camera with free orbit in every chapter. Must run at 60 fps on a laptop.
~~~
