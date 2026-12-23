# Opus 5.6 video by @codewith_neha

[Original post](https://x.com/codewith_neha/status/2135282385604477322)

- **Author:** [@codewith_neha](https://x.com/codewith_neha)
- **Followers:** 2028
- **Posted:** 2026-12-22 15:52 (北京时间)
- **Metrics:** 170 views · 4 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The surfer, giant teal wave, spray, island and sunlit sky come from the frames; big wave surfing, no game engine, browser target and 1.5 hours of work come from the post. Controls, scoring and wave parameters are inferred.

## 反推 prompt

~~~text
Build a big wave surfing game that runs in the browser. No game engine and no asset files: raw WebGL2 or WebGPU, your own math, shaders and physics, in one HTML file. It should feel like steering a tiny person across a moving mountain of water.

Ocean: deep tropical blue with a wall of water rising behind the player. The wave is a real moving surface with a long shoulder, a steep face, a lip that pitches forward and a broken white section chasing the rider. Thin parts near the crest glow bright turquoise where sunlight passes through, and the face shades down to dark navy. Add small chop, foam streaks sliding up the face, and a churned white field after it breaks.

Surroundings: steep green volcanic ridges and a brown headland on the horizon, a white line of surf along the shore, big sculpted cumulus clouds, a low bright sun with haze and a glittering path across the water.

Surfer: bare-chested, on a red and white board, with a balanced crouch that leans into turns, extends on the drop and tumbles in a wipeout. The board must sit on the water surface, carve into it and leave a trail.

Play:
- Start with a tow-in, pick up speed, release and drop into the face.
- Left and right carve, down to tuck and accelerate, up to climb, space to pop off the lip and rotate in the air.
- Gravity along the slope gives the speed. Too high and you go over the falls, too low and the whitewater catches you.
- Score from speed, time close to the breaking part, barrel time and landed airs. Waves grow from 5 to 25 meters. Quick restart after a wipeout.

Spray: thick sheets off the rail in hard turns, mist blown back from the lip, a bursting cloud when the wave collapses. Soft lit particles, with a faint rainbow at the right sun angle and a few drops on the lens.

Camera: a chase view that drops low and far back so the wave dwarfs the rider, swings toward the sun on long carves and shakes near the breaking lip. Widen the field of view with speed.

HUD: only speed, wave height and score in small white type. Synthesize wind, water roar and the thump of the lip, scaled by distance. Hold 60 fps on a mid-range laptop with a quality setting.

Test complete rides. Check that the surfer never sinks or floats, that the wave has no seams, and that spray never fills the screen for more than a moment.
~~~
