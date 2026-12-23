# Opus 5.6 video by @N1njaCodex

[Original post](https://x.com/N1njaCodex/status/2135326654616809936)

- **Author:** [@N1njaCodex](https://x.com/N1njaCodex)
- **Followers:** 2096
- **Posted:** 2026-12-22 18:48 (北京时间)
- **Metrics:** 128 views · 14 likes · 8 reposts · 12 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The aircraft, islands, cockpit, map view and HUD come from the frames. The post says this version was built by Kimi K3.2 Flash in 18 minutes for $0.87, inspired by a similar Opus 5.6 project; controls, physics and Three.js are inferred.

## 反推 prompt

~~~text
Build a 3D pixel-art flight simulator that runs in the browser. One HTML file with Three.js, everything procedural, no downloaded assets. It should look like a painted pixel illustration that you can fly through.

Rendering: draw the 3D scene at low resolution and upscale with nearest-neighbor. Limit the palette, use stepped toon lighting with light dithering, and put dark outlines on the aircraft and coastlines. Keep pixels stable when the camera moves so the picture does not crawl.

World: an endless archipelago at sunset. Deep teal sea with lighter turquoise bands around every shore, thin foam edges, islands painted in patches of orange, crimson, mustard and olive, and jagged purple-grey mountains with pale peaks. Purple-to-peach striped sky, long pink clouds, and soft cream cloud banks drifting between the peaks. Distant islands fade into warm haze.

Aircraft: a small twin-tail jet fighter in orange and cream with dark outlines, red afterburners, moving control surfaces and thick white wingtip trails that stay in the air and curve with every turn.

Flight: the mouse steers, click rolls, hold a key for the afterburner, another key fires missiles, Space changes the view. Use an arcade-friendly model with real consequences: lift, drag, stall, G-load, loss of speed in climbs and gain in dives.

Views, switched instantly:
1. Chase camera behind the jet, with lag and a wider view at speed.
2. Cockpit: dark canopy frame, green HUD with speed, altitude, radar altitude, heading tape, pitch ladder and missile count. Below it, a full panel of working instruments: throttle lever, airspeed, attitude, turn, altimeter, heading, vertical speed, a small amber ground map, engine bars, local time and warning lights (PULL UP, LOW ALT, MSL, HIGH G, HIT). All of them must read from the actual simulation.
3. Top-down view with a compass badge, showing the jet small over the painted terrain.

Combat: a square target marker, missiles that leave the wing and pull lumpy, lavender-shaded smoke columns, and chunky red-orange pixel explosions with dark smoke. Targets on the islands and a few in the air. Impacts leave burn marks.

Interface: one thin strip of tiny control hints at the bottom, including sound on and off. Pixel font throughout. No start menu: the player is already flying in the first second.

Sound: synthesized engine pitch linked to throttle, wind, warning beeps, missile launch and blast. Target 60 fps with chunked terrain and pooled particles. Fly low over water, through clouds and into a mountain yourself, then fix clipping, trail gaps and gauge errors.
~~~
