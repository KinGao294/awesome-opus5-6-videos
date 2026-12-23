# Opus 5.6 video by @jumperz

[Original post](https://x.com/jumperz/status/2135354921931219079)

- **Author:** [@jumperz](https://x.com/jumperz)
- **Followers:** 16076
- **Posted:** 2026-12-22 20:41 (北京时间)
- **Metrics:** 186 views · 6 likes · 2 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The wingsuit flight, HUD values, "Helmet view" and "Close passes" are visible in both the Astra 6.3 and Opus 5.6 panels, so they likely come from a shared prompt. Three.js, controls and physics details are guesses.

## 反推 prompt

~~~text
Build a wingsuit flying game that runs in the browser, in Three.js, single page, everything procedural. The point of it is speed: flying close to the ground should feel dangerous.

World: a steep mountain valley that falls to the sea. Start high among cloud wisps and rocky peaks, then drop through a narrow canyon, over green slopes, into a tall conifer forest with a stream running through it, and out over open water with small islands on the horizon. Grass, bushes, fallen rock and trees need enough density at close range that the ground rushes past. Low warm sun near the horizon, blue sky with broken clouds, haze that separates near, middle and far. Keep the contrast rich: dark shaded rock, saturated greens, bright sun glitter on the water. No flat, washed-out light.

Pilot: a person in an orange wingsuit with black panels and white stripes, light helmet, arms and legs spread. The fabric between the limbs is stretched and flutters with airspeed. The body banks into turns, and the arms adjust in small corrections.

Flight model: real glide physics. Diving trades height for speed, pulling up trades speed for lift, too slow and you stall. Turns come from banking. Speeds from about 90 km/h in a glide to over 350 in a dive.

Controls: mouse or arrow keys to pitch and bank, C toggles the camera, R restarts.

Cameras:
- Chase view behind and slightly above, with a loose spring so it lags in turns and pulls back as speed builds.
- Helmet view: first person, the orange arms of the suit at the lower edges of the frame, wind streaks, a little head shake.

Sense of speed: field of view widens with speed, motion blur at the edges, leaves and mist passing the lens, wind noise that rises with velocity and roars near rock.

HUD, minimal white type: speed in KM/H at bottom left, height above ground in M AGL at bottom right, and in the bottom center a "Close passes" counter that goes up when you skim a tree, cliff or the ground without touching it. The C key hint "Helmet view" shows when switching.

Crashing gives a short slow-motion tumble and an instant restart. Reaching the water in one piece lets you skim the surface, with spray under the suit. Keep it at 60 fps, and fly the route yourself to check there is always a possible line through the canyon and the trees.
~~~
