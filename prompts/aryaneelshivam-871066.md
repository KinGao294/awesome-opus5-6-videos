# Opus 5.6 video by @aryaneelshivam

[Original post](https://x.com/aryaneelshivam/status/2135349859544871066)

- **Author:** [@aryaneelshivam](https://x.com/aryaneelshivam)
- **Followers:** 10
- **Posted:** 2026-12-22 20:20 (北京时间)
- **Metrics:** 12 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Biomes, vehicles and captions come from the frames; multiplayer, the four-hour build and 100M+ tokens come from the post. Networking design, winching and controls are inferred.

## 反推 prompt

~~~text
Build a multiplayer off-road driving game for the browser: a small group of friends takes loaded expedition trucks across hostile terrain and has to help each other through. Three.js client, authoritative Node server over WebSockets, join by room link.

Vehicle: a boxy long-wheelbase 4x4 with round headlights, roof light bar, snorkel, whip antennas, chunky tyres and a roof rack loaded with bags, jerry cans, a bedroll and a small dish. Each player picks a colour: red, blue, cream. Simulate suspension per wheel, body roll, tyre slip and different grip for rock, sand, snow and mud. Antennas and cargo wobble with the chassis.

Art style: clean low-poly with flat facets, combined with rich lighting: soft shadows, height fog, warm bounce and light film grading. Faceted rocks, simple trees and almost no small texture detail.

Biomes, each with its own hazard:
- Redrock Ledges: orange desert, a huge natural arch, mesas, cacti, stepped rock to crawl
- Sandstorm: open dunes, ochre air, visibility falling until headlights are the main guide
- Snow: white hills, laden pines, wheels that spin and dig in
- Jungle: dark, heavy rain, hanging vines, broad leaves, muddy ruts and puddles that reflect headlights

Cooperation is the core. A stuck truck can be winched by another player, or simply pushed bumper to bumper. Sync positions with client prediction and interpolation, and make truck-to-truck contact stable without jitter. Add crates to recover, checkpoints and simple pings.

Then record a 30-second 16:9 trailer in-engine. Use a wide shot of the red truck passing through the rock arch, a low tracking shot in the sandstorm with dust in the headlight beams, the blue truck shoving the cream truck up a snowy slope, and a convoy of trucks approaching through jungle rain. Lower-left captions in rounded white type with a short red bar: "Redrock Ledges", "Sandstorm", "Or just push". Slow, steady cameras; let suspension and weather supply the movement.
~~~
