# Opus 5.6 video by @SadAlbert10

[Original post](https://x.com/SadAlbert10/status/2135300880840962077)

- **Author:** [@SadAlbert10](https://x.com/SadAlbert10)
- **Followers:** 3431
- **Posted:** 2026-12-22 17:06 (北京时间)
- **Metrics:** 534 views · 8 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a screen recording of the author's own long, shouty chat prompt, only partly visible across the frames. The text below is a cleaned-up reconstruction of that request, not a transcript; the technical budget and work plan are added guesses.

## 反推 prompt

~~~text
There is a driving game project in this folder. The latest version is Aurora 5, made in an overnight autonomous run by another model. Open that last version first and find out what it really does before you change anything. Then beat it.

What I want: a Forza-like driving game that runs on my laptop. Forza itself will not run here. The machine has only Intel integrated graphics, and this project is the best-optimised game I have on it. I want models and scenes of the quality people get from Blender renders, at a frame rate this laptop can hold.

Hard limits
- Never below 30 fps during normal driving. Slight tightening of settings is acceptable. Heat is not a big concern.
- Must not crash or freeze the laptop.
- Do not claim a breakthrough without measurements from this machine.

Also look up the recent Voyager Ada demo I mentioned: a realistic driver's-view driving animation made in Blender or code. Use it as a quality reference for mood and realism, but the result must be a playable game, not a video.

Work plan
1. Profile Aurora 5 on my hardware: frame time, draw calls, triangles, overdraw, memory, and where the time goes. Save screenshots and numbers as the baseline.
2. Tell me briefly what is good, what looks fake and what is slow.
3. Improve the picture where the player looks most: car body with proper paint, glass and lights; cockpit view with dashboard, wheel and mirrors; road surface with wear, markings and wet reflections; roadside density; sky and light.
4. Pay for it with smart techniques: baked lighting and reflections, normal maps from high-detail models, level of detail, instancing, culling, impostors for distant objects, half-resolution effects and dynamic resolution scaling.
5. Improve the feel: weight transfer, tyre grip, suspension, camera shake, speed cues and engine sound.
6. Re-test the same route after each big change and drop anything that costs more than it gives.

Keep going on your own until the new build clearly looks better than Aurora 5 at the same or better frame rate. Keep the old version intact. At the end give me the way to launch it, matching before and after screenshots, average and lowest fps, and an honest list of what still falls short of Forza.
~~~
