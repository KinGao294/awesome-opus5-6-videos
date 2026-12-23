# Opus 5.6 video by @CatOnTheRack

[Original post](https://x.com/CatOnTheRack/status/2135278517692842438)

- **Author:** [@CatOnTheRack](https://x.com/CatOnTheRack)
- **Followers:** 52
- **Posted:** 2026-12-22 15:37 (北京时间)
- **Metrics:** 18 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Covers both videos: the first (Opus 5.6) has heavy backlit clouds and distant hills, the second (Fable 5.2) a calmer sky with thin cloud bands. The 15-second length and code-only rule come from the post, and the prompt describes their shared goal with the first clip's composition.

## 反推 prompt

~~~text
Make a realistic 15-second video of an ocean sunset using only code. No real footage, no photos, no downloaded textures or models, no AI video or image tools. Everything must be computed: water, sky, clouds and light. Deliver an MP4 at 1920x1080, 30fps, plus the source.

Shot: one continuous take from just above the water, as if filmed from a small boat. The horizon sits a little above the middle of the frame. The sun hangs low, slightly right of center, close to setting. A faint line of hazy hills on the far left gives scale. No boats, birds, people or text.

Water:
- Build the surface from a full ocean wave spectrum, with long swells rolling toward the camera, medium waves crossing them and fine wind ripples on top. No visible repetition.
- Dark, almost black-green troughs, with a hint of translucent green where light passes through thin crests in the foreground.
- Reflection strength changes with viewing angle: near water shows depth, distant water mirrors the sky.
- A bright, broken path of sunlight runs from the horizon to the viewer. It should be made of thousands of moving glints that stretch and split with the waves, not a painted stripe.
- Sparse foam only where it makes sense.

Sky:
- Physically based scattering: pale blue high up, warm cream and gold lower down, deep amber at the horizon.
- Volumetric clouds in layers. A heavy dark bank across the top with glowing gold edges, a second mass on the right partly over the sun, small broken puffs near the light and thin streaks above. They drift slowly and slightly change shape.
- The sun has a small, very bright core with a soft natural glow. Avoid a giant lens flare.

Camera: gentle rise and fall with the swell, tiny handheld roll, a very slow push forward. Over the 15 seconds the sun sinks a little and the light turns warmer.

Finish: high dynamic range with filmic tone mapping so the sun rolls off smoothly, natural motion blur, slight haze at the horizon, fine grain. Render with enough samples to avoid sparkle noise and crawling edges. If there is sound, synthesize soft wind and low lapping water.

Before the final render, look at frames from the start, middle and end at full size. Compare them with what a real camera would record. Fix plastic-looking water, repeating waves, a hard horizon line, blobby clouds or a reflection that does not line up with the sun.
~~~
