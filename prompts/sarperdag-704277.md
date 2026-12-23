# Opus 5.6 video by @sarperdag

[Original post](https://x.com/sarperdag/status/2135356322547704277)

- **Author:** [@sarperdag](https://x.com/sarperdag)
- **Followers:** 2065
- **Posted:** 2026-12-22 20:46 (北京时间)
- **Metrics:** 21 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The ship, ferry, bridge, HUD, rider names and control list are visible in the frames; the jet ski racing concept, the Bosphorus setting and "day 1" are from the post. The engine and race rules are guesses.

## 反推 prompt

~~~text
Let's build a jet ski racing game set on the Bosphorus in Istanbul. This is day 1: I want one playable race with water that feels great. Browser, Three.js / WebGL, high-end arcade look.

Setting: the strait on a partly cloudy afternoon. Deep blue-green water, a large suspension bridge across it, hillsides covered with trees and stacked pale houses with red roofs, waterfront mansions, mosque and tower silhouettes in the distance. Real traffic is on the course: a huge green container ship with a red waterline, anchor and colorful containers, and white Istanbul ferries with passengers at the rail. They are moving obstacles and they make large wakes to jump.

Water first: a wave system that physics and visuals share. The hull floats by sampled buoyancy, slams, skips and digs in on turns. Wakes from ships and rivals are real waves I can ride. Rooster tail from the jet, spray sheets in hard turns, foam trails that spread and fade, droplets when crossing someone's plume, sun glints and reflections of the ship's hull on the surface.

Rider and craft: black jet ski with orange accents, rider in an orange and black suit with a white helmet. The rider leans into turns, stands over bumps and crouches before jumps. Rivals have their own colors (blue, green, magenta, red). On a hard crash the rider is thrown off, the ski tumbles alone, and we get a quick reset.

Controls:
- W/S throttle and brake, A/D steer
- Space: hold to crouch, release to hop
- Shift: boost
- Up/Down in the air: lean and flips
- Space + A/D in the air: rolls, Q/E in the air: spins
- C: camera
Tricks fill the boost bar. Show air time above the rider.

Race: six riders, two laps, floating buoys with yellow direction arrows. Rivals (Mara, Koji, Tess, Bram, Jase) follow the racing line, make mistakes and react to waves.

HUD, bold condensed white type: position "5/6", lap and time at top left with the running order and gaps below, track outline with a dot at top right, large speed in km/h at bottom right with Boost and Power bars.

Camera: low chase view near the waterline, with spring and slight roll, wider with speed. Start with a short cinematic pass beside the container ship under the bridge, then hand over to me.

Work in this order: water and buoyancy, handling, wakes, scenery, rivals, HUD. Drive it after each step and tune until it is fun with an empty course.
~~~
