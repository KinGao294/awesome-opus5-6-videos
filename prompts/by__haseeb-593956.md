# Opus 5.6 video by @by__haseeb

[Original post](https://x.com/by__haseeb/status/2135321223026593956)

- **Author:** [@by__haseeb](https://x.com/by__haseeb)
- **Followers:** 0
- **Posted:** 2026-12-22 18:27 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The HUD, town, cars, weather and on-screen titles come from the frames; the post states it is a ride-hailing game made with three.js and no engine, over a 40-minute run. Economy details and unseen weather types are inferred.

## 反推 prompt

~~~text
Build a ride-hailing driving game that runs entirely in the browser with three.js. No game engine, no downloaded models. I want a cozy, stylized town with a real gameplay loop, plus a vertical trailer captured from it.

Art direction: chunky low-poly shapes with soft painted shading. Peach and brick townhouses with shutters and awnings, a red-brick clock tower on the square, string lights, round autumn trees in orange, gold and green, old-fashioned street lamps, faceted snow-capped mountains on the horizon. Default light is a purple-pink dusk with long shadows. Loose leaves drift across the street.

Car: a boxy vintage sedan in turquoise with cream bumpers, red tail lights, visible seats and driver, a checker stripe on the doors and a rounded "RIDE" sign on the roof. Weighty arcade handling with body roll, suspension bounce, skids and brake lights.

Town: a grid of two-way roads with crosswalks, working traffic lights with an amber phase, AI cars that obey them, cyclists and pedestrians.

Loop:
1. Accept a request. A card shows the rider's name and address, distance, waiting time and surge multiplier, e.g. "Picking up Oliver, 69 Juniper Walk, 0.5 km, 1m, 1.6×".
2. Follow turquoise chevrons on the road, a round minimap with the route, a turn instruction panel and a tall light beam over the destination.
3. Stop inside the pickup ring, the rider gets in, drive them there. Fare depends on time, smoothness and surge.
4. Speeding, running lights and driving on the wrong side create fines, listed in a separate tab and payable with F.
5. Refuel, and spend earnings on new cars, paint and upgrades.

"Crazy Dash" on Shift: a short boost with white-blue exhaust sparks, speed lines, wider field of view and camera shake. The bar refills through clean driving.

HUD: dark plum rounded panels, friendly rounded type, mint and butter accents. Lower left has a red-ring speed limit sign, a big speed number that turns coral over the limit, fuel, dash and a one-line status such as "Amber light" or "Keep left · limit 50".

Weather changes during play: clear, rain, fog that swallows the mountains, and snow, each affecting grip and visibility.

Trailer, 9:16, about 25 seconds, real gameplay with large rounded white titles: "Pick up riders", "Hit Crazy Dash", a quick weather run with one word each including "...fog...", then "Build your ride / New cars, paint and upgrades" while the parked car switches to glossy red under the clock tower in a slow low orbit.

Hold 60 fps on a normal laptop using instancing and pooled traffic. Playtest a full ride before you record.
~~~
