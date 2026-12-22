# Opus 5.6 video by @roastedrants

[Original post](https://x.com/roastedrants/status/2135245950515908929)

- **Author:** [@roastedrants](https://x.com/roastedrants)
- **Followers:** 3,907
- **Posted:** 2026-12-22 13:28 (北京时间)
- **Metrics:** 25 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The layout, captions, line counts and visible GLSL are read from the frames; the rule that the picture only uses the lines on screen, and the line-100 payoff, come from the post.

## 反推 prompt

~~~text
Write a GLSL fragment shader of a stormy ocean in exactly 100 lines, then make a vertical 4:5 video that shows it being written. The rule: at every moment the picture is rendered only from the lines typed so far. No faking, no precomputed layers.

Layout: the live render fills the upper 58 percent. Below it, a dark strip shows a big yellow line counter followed by "lines" in gray on the left, and a short lowercase caption in bold white on the right. Under that, a near-black code editor with line numbers, monospaced type, cyan keywords and types, orange numbers. Freshly typed lines sit on a dim yellow highlight with a yellow block cursor, and the editor scrolls to follow. Small white @roastedrants handle in the lower right of the render.

Build order, each step compiling on its own:
1. a flat gray frame
2. a light gray sky over a dark gray floor, split at the horizon
3. "one wave": a heightfield sea() and a short 44-step raymarch loop
4. more wave octaves, water color, reflections, sun glints
5. "clouds": a sky() function with fbm noise, a cold moon-like light behind drifting dark clouds, deep blue-black night, teal water
6. foam and translucent crests
7. a small sailboat silhouette with a black triangular sail and one warm lantern at the stern, riding the swell
8. "now we rock too": the camera rolls and pitches with sin(time), so the horizon tilts
9. line 100: a single changed line turns the light, and the night storm becomes a blazing orange sunset

New lines may be inserted in the middle of the file, above main(), like a person would do it. The counter shows total lines, not the cursor position.

On line 100 the code panel slides away and the render expands to the full frame: a huge low sun, orange and violet clouds, copper highlights over every teal ridge, the boat dark against the light. Hold for several seconds with "100 lines of code" in bold white at the lower left.

Pacing: slow at the start so people can read, faster in the middle, a short pause after each caption so the change is visible. The code must be readable on a phone. No minified one-liners to cheat the count. Render the frames offline and give me the MP4 and the final shader file.
~~~
