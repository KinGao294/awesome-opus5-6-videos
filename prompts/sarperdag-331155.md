# Opus 5.6 video by @sarperdag

[Original post](https://x.com/sarperdag/status/2135292907955331155)

- **Author:** [@sarperdag](https://x.com/sarperdag)
- **Followers:** 2065
- **Posted:** 2026-12-22 16:34 (北京时间)
- **Metrics:** 163 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The race HUD, riders, water, islands and weather come from the frames. The realistic jet ski game brief and the long autonomous run at xhigh effort come from the post; the engine and tuning details are inferred.

## 反推 prompt

~~~text
Make a realistic jet ski racing game that runs in the browser. Work autonomously until it feels like a finished console game: build, play it, screenshot it, find the weakest part, fix it, repeat. Three.js/WebGL, procedural assets only.

Race: 6 riders, 3 laps, a buoyed circuit around a tropical archipelago. Opponents have names (Koji, Mara, Bram, Jess and so on), their own colours and different skill levels. They fight for lines, make mistakes and leave wakes that affect me.

Player craft: a black, white and orange jet ski with a sculpted hull, padded seat, handlebars and orange rear trim. The rider wears an orange and black life vest, gloves and an orange-white helmet, and stands, crouches, leans into turns and absorbs landings with knees and arms.

Water is the most important system:
- layered swell plus chop, deep teal in shade, with sun glitter, translucent crests and foam
- one height function shared by visuals and physics, so hulls ride, slam and jump off real waves
- jet wash, V-shaped wake, side spray in turns, and big white walls of mist when following another rider; droplets briefly hit the lens
- spray must look like fine water, not square sprites, and must never fully hide the course

World: green volcanic islands, palm beaches, rock stacks, a red-and-white striped lighthouse. Two weather setups at least: bright blue sky with sunlit broken clouds, and a dark overcast storm with rougher seas and flat grey light.

HUD, bold condensed white type with orange accents:
- top left: large position "5/6", "LAP 1/3", race time, live leaderboard with colour dots and gaps in metres, YOU highlighted
- top right: outline minimap with a marker for me
- bottom right: huge speed in km/h, segmented rev bar, boost/power bar
- bottom left: faint key hints
- floating chevrons marking the next turn

Camera: low chase view that lags, widens with speed and boost, and dips with landings. Before the race, a slow side-on beauty shot of the rider floating on calm golden-hour water, then cut to the start.

Controls: steer, throttle, brake, boost, lean forward/back for jumps, tricks in the air. Hold 60 fps on a normal laptop.
~~~
