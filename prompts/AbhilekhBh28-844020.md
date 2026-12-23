# Opus 5.6 video by @AbhilekhBh28

[Original post](https://x.com/AbhilekhBh28/status/2135343733696844020)

- **Author:** [@AbhilekhBh28](https://x.com/AbhilekhBh28)
- **Followers:** 637
- **Posted:** 2026-12-22 19:56 (北京时间)
- **Metrics:** 5 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mountains, wingsuit, cloud whiteout and HUD come from the frames. The browser target and the all-code models, sound and effects come from the post; the scoring rules are inferred from on-screen numbers and hints.

## 反推 prompt

~~~text
Build a wingsuit skydiving game that runs in the browser with Three.js. Generate every model, texture, sound and effect in code, with no downloaded assets.

The run: the player leaps from a narrow snow-capped summit ridge at about 7,900 m, dives through a cloud layer, and comes out into a snowy valley that narrows into a rock gorge. There are 10 checkpoints on the way down.

World:
- A huge range of jagged alpine peaks with dark brown rock, snow caught in the gullies and ledges, and a sea of broken cloud stretching to the horizon.
- Low golden sun. Lit faces glow orange, shaded faces fall to cold blue-black.
- Lower down: a smooth bright snowfield with scattered boulders casting blue shadows, a small red-roofed monastery on a rock outcrop, and a deep slot canyon beside a sheer textured cliff.
- The cloud layer must be a real place. Flying in turns the screen into a pale cream whiteout with only the flyer visible, then the valley appears suddenly.

Flyer: third-person view from behind. Orange fabric wings with visible ribs, teal and dark suit, helmet, boots. Wings flex and the body banks and pitches with input.

Flight: diving trades height for speed, pulling up bleeds it off. Start near 50 km/h and reach 260-290 km/h. Mouse or arrow keys steer. Flying close to rock scores points: show the distance in metres under the flyer and build a multiplier (for example x 2.7) while the pass lasts. Hitting terrain ends the run with a quick restart.

HUD, thin white condensed type with no panels:
- top left: "6 of 10 checkpoints"
- top right: score, multiplier in small orange text
- bottom left: large speed number in km/h
- bottom right: altitude in metres, with height above ground in orange
- a thin orange horizon line that tilts with the bank
- opening hint: "Fly close to the rock to score."

Camera: a smooth chase camera that lags slightly in turns and widens its field of view with speed. Add edge motion blur, faint wind streaks, sun flare and light haze. Synthesize wind that rises with speed, a muffled tone inside cloud, and a rush on close passes.

Keep the terrain detailed at close range and hold 60 fps.
~~~
