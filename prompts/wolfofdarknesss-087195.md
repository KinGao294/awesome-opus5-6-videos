# Opus 5.6 video by @WolfOfDarknesss

[Original post](https://x.com/WolfOfDarknesss/status/2135259784958087195)

- **Author:** [@WolfOfDarknesss](https://x.com/WolfOfDarknesss)
- **Followers:** 3352
- **Posted:** 2026-12-22 14:22 (北京时间)
- **Metrics:** 561 views · 9 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The wave, surfer, spray, tropical coast and sun come from the frames; raw code with no game engine is stated in the post. Controls and scoring are inferred, since no HUD appears in the samples.

## 反推 prompt

~~~text
Build a complete surfing game in raw code: WebGL and JavaScript, no game engine and no external assets. It should feel like filming a surfer from a jet ski on a perfect tropical day.

The wave is the main character. Model a long, open-ocean breaker that rises, steepens, throws a lip and peels along its length. Deep navy at the base, saturated teal on the face, and glowing turquoise where sunlight passes through the thin crest. Add small ripples on top of the big shape, streaky foam on the surface, white water behind the break and mist blowing back off the lip. The rideable surface and the visible surface must be the same function, so the board never floats or sinks.

Surfer: a small tanned figure in shorts on a pale red and white board, crouched with arms out. The body leans into turns, compresses in the bottom turn and extends at the top.

Controls: left and right to carve, down to pump for speed, up to climb the face, space to launch off the lip, and mid-air keys to spin and grab. Speed comes from gravity and position on the face. Too flat and you stall; too late and the lip takes you down. Falling gives a brief tumble in the foam and a quick restart.

Spray: every carve throws a big fan of water from the rail, proportional to speed and turn angle. Behind the board runs a long white wake that bends with the wave. Render it as fine backlit mist with soft edges, not as round dots. When spray crosses the camera, leave a few water drops on the lens that slide and dry.

Setting: a steep green volcanic coast with ridged mountains on one side, open sea on the other, chunky white cumulus clouds in a rich blue sky. As the ride turns toward the sun, the water becomes a sheet of silver-gold glitter with strong bloom and warm haze.

Camera: low chase view behind and slightly above the surfer, wide lens, delayed follow, dropping toward the water in fast sections and swinging out wide on jumps to show the whole wave. Slight handheld shake at speed.

Sound: synthesized ocean roar that grows near the lip, board hiss and wind. Keep the screen free of HUD during play and show trick score only briefly after a landing. Target 60 fps.
~~~
