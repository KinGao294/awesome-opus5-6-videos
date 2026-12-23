# Opus 5.6 video by @Flippix_sol

[Original post](https://x.com/Flippix_sol/status/2135322072339320949)

- **Author:** [@Flippix_sol](https://x.com/Flippix_sol)
- **Followers:** 4962
- **Posted:** 2026-12-22 18:30 (北京时间)
- **Metrics:** 192 views · 2 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The layout, tracked footage, height plot, 1.65 ± 0.11 m/s², 2.4× and all captions come from the frames; the 1.62 lunar value and the context of the two viral posts come from the post. The exact tracking and fitting steps are inferred.

## 反推 prompt

~~~text
Two viral posts claim AI proved the Moon landing was staged. Test it properly. I am giving you NASA's Apollo 16 footage of John Young's jump salute, April 1972. Measure the gravity in it frame by frame, then make a short 16:9 video that shows the measurement.

Analysis:
1. Confirm the true frame rate and playback speed, remove duplicated frames and correct any camera movement using fixed background points.
2. Track one point on Young's life-support backpack through both jumps.
3. Set the scale from the known 26-inch backpack height, and cross-check with Young's height.
4. Plot height against time, fit a parabola to the airborne part of each jump only, and report gravity with an honest uncertainty. Compare with 1.62 m/s² for the Moon and 9.81 for Earth.
5. Work out how much Earth footage would have to be slowed to look the same: the square root of the gravity ratio.
Use whatever number you actually get. State what this test cannot rule out on its own.

Video design: near-black background, white Helvetica-style bold text, amber for the key finding, grey for notes. Persistent header at top left: "Apollo 16 · John Young · April 1972", then smaller "NASA footage, real speed". Footage in a rounded panel at left, about 60% of the width; a narrow chart at right with the axes "backpack height, cm" and "time, s". Leave the footage ungraded and never alter it.

Beats:
1. Footage and chart dimmed. Large quote: "AI proved the Moon landing was staged." Small: "two viral posts this week · both got community-noted". Then in amber: "So I gave Claude Opus 5.6 the real NASA footage."
2. Panels brighten and the jump plays at real speed. An amber circle and short trail stick to the backpack while white dots appear on the chart in exact sync, tracing both hops. Caption: "Opus 5.6 tracked the backpack, frame by frame".
3. Zoom the chart to one hop. The amber fitted curve draws through the dots, then a much narrower dashed curve labelled "Earth gravity" for contrast.
4. Dim again. Count up to the result, very large: "1.65 ± 0.11 m/s²", with "Gravity in the footage, measured by Claude Opus 5.6" above. Follow with the Moon's 1.62.
5. Clean black card: "To fake this on Earth, you'd have to slow the film down exactly 2.4×." Below, small: run time, cost, scale method, and "What it can't rule out on its own is in the reply".

Calm fades, no drama, enough time to read. Also save the tracked points and fitting code so others can check them.
~~~
