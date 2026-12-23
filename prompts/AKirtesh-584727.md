# Opus 5.6 video by @AKirtesh

[Original post](https://x.com/AKirtesh/status/2135352904521584727)

- **Author:** [@AKirtesh](https://x.com/AKirtesh)
- **Followers:** 9161
- **Posted:** 2026-12-22 20:33 (北京时间)
- **Metrics:** 240 views · 16 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post states a downhill snowboarding browser game with no engine and 12 hours of work; the rider, terrain and light come from the frames. Controls, tricks and the WebGL/WebGPU approach are inferred, as no HUD is visible.

## 反推 prompt

~~~text
Build a downhill snowboarding game that runs in the browser. No game engine: write the renderer, physics, terrain, animation and audio in code. Aim for the look of a modern console game. Take the time you need, test it by playing, and keep improving.

Rider: seen from behind in third person. Orange-red shell jacket, black backpack, grey-blue patterned snow pants dusted with snow, dark gloves, helmet and goggles. Low crouched stance with arms out for balance. He leans into carves, counter-rotates, absorbs bumps with his knees, and touches the snow with a hand in deep turns.

Riding: gravity-driven speed, edge grip, sideways drift, braking and air time. Powder is slow and floaty, packed snow is quick, blue ice has little grip. Jump, grab and spin off natural lips; bad landings cause a tumble and a quick restart. Keyboard and gamepad support.

Snow is the star: the board cuts a persistent groove with raised edges, throws a tall plume of powder on hard carves, and leaves drifting mist lit by the sun. The surface shows wind ripples, tiny glints and blue shadows.

Mountain, one continuous descent with changing areas:
- open summit ridge above jagged peaks and a sea of cloud
- narrow gully between dark, layered cliffs with snow on their ledges
- frozen waterfall wall beside a strip of polished ice
- forest of tall snow-loaded firs with shrubs and low branches passing near the camera

Light: low golden sun just above the ridge, warm haze on one side and cool violet-blue shadow on the other, long tree shadows, volumetric fog in the valley, slow-moving clouds.

Camera: low chase view that lags a little, swings outside the turn, widens with speed and shakes on hard landings. Keep the horizon and next line readable.

Audio: carving scrape that follows edge angle and surface, wind that rises with speed, muffled forest, landing thumps. Keep the screen almost free of UI. Stream terrain without pop-in and scale quality to hold 60 fps on a decent laptop.
~~~
