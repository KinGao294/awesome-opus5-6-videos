# Opus 5.6 video by @hectorVFX

[Original post](https://x.com/hectorVFX/status/2135279496085537221)

- **Author:** [@hectorVFX](https://x.com/hectorVFX)
- **Followers:** 14990
- **Posted:** 2026-12-22 15:41 (北京时间)
- **Metrics:** 9422 views · 172 likes · 10 reposts · 94 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The cab, tire, chassis, stadium and overturned truck come from the frames, all in flat viewport colors; the post says it took two hours, includes a suspension and transmission rig, and that the crash was added on request. The use of Blender is an assumption.

## 反推 prompt

~~~text
Model, rig and animate a complete monster truck scene in Blender through Python. I want a production-style blockout with very detailed geometry, shown as a clean viewport render. No downloaded assets.

Truck
- Tubular chassis with triangulated trusses, a separate pickup body shell, roll cage with padded bars and a working interior.
- Four giant tires with deep directional chevron lugs, wheel hubs, planetary-style axle ends and steering knuckles.
- Suspension: solid axles, four-link bars, long coil-over shocks, limit straps and steering rams.
- Driveline: engine, transfer case, driveshafts with universal joints, differentials.
- Cab: drilled three-spoke wheel, switch panel, gauge screen, shifters, cable bundles with ties, pedals.
- Driver: full helmet with side intercom and head restraint, racing suit, harness, gloved hands gripping the wheel.

Rig: wheel height drives everything. Axles articulate, shocks shorten along their real axis, springs compress, links pivot at both ends, driveshafts slide and rotate, tires steer and roll at the correct rate for ground speed. The body pitches and rolls with a slight delay. The driver's hands stay locked to the wheel, and the head reacts to impacts. No part may stretch or disconnect.

Arena: a dirt floor with ruts, mounds and jumps, a perimeter of stacked multicolored tires, a blue wall, two tiers of instanced spectators, light masts, billboards and suspended screens. Dirt clods fly from the tires.

Look: solid shading with random flat colors per object, such as raspberry, teal, mustard, lilac, orange and cobalt, over a charcoal world. Soft cavity and ambient occlusion so every bolt and bevel reads. No textures.

Shots
1. Over the driver's shoulder inside the cab, wheel working, hood bouncing ahead.
2. Camera fixed low beside the front tire, looking back along the suspension and driveline as they work over bumps.
3. Return to the cab as the stadium swings past in a turn.
4. High wide shot for the accident: the truck lands badly near the wall, tips, rolls onto its side by the tire barrier and settles, with weight and a few late suspension movements.

Simulate or hand-key the crash so momentum is believable. Review playblasts from each camera and correct intersections before the final render.
~~~
