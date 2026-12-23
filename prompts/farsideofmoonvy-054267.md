# Opus 5.6 video by @FarSideOfMoonvy

[Original post](https://x.com/FarSideOfMoonvy/status/2135270462662054267)

- **Author:** [@FarSideOfMoonvy](https://x.com/FarSideOfMoonvy)
- **Followers:** 5177
- **Posted:** 2026-12-22 15:05 (北京时间)
- **Metrics:** 10 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Every label, version and number is read from the frames; the context (a TypeScript rewrite of oxipng beating the Rust original at 135% with tsn AoT, 90% on Node.js) comes from the post. This prompt covers the animated benchmark card in the video, not the optimization work itself, and the ball speed rule is inferred.

## 反推 prompt

~~~text
Create an animated benchmark card for a web page showing PNG compression speed across six runtimes. The motion itself should express performance: each runtime is a ball running down its own lane, and faster ones move faster. Plain HTML, CSS and a little JavaScript.

Card: deep forest green, rounded corners, soft shadow, centered on a warm off-white page. Roughly square, generous padding.

Header:
- "BENCHMARK" in small letterspaced mono, muted green.
- At right, an outlined "PRESET 2" tag and a round pause button in pale lime.
- Title "PNG compression speed" in a bold wide grotesque, off-white. Under it, small muted text: "All 8 images · Rust = 1.00×".

Six rows, each with rank, colored dot, name, version chip, time at right, a lane below, and a large bold mono multiplier in the row color:
1. tsn, v0.5.3, 4.23 s, 1.35×, amber
2. Rust oxipng, v10.2.1, 5.73 s, 1.00×, coral
3. Node.js, v26.15.1, 6.37 s, 0.90×, green
4. Bun AOT, v1.5.0, 7.73 s, 0.74×, pink
5. ScriptC, v0.6.0, 7.83 s, 0.73×, light blue
6. Porffor, alpha 28, 24.23 s, 0.24×, lavender

Lanes: slightly darker inset tracks with faint vertical divisions, about ten segments, and a small checkered finish strip at the right end.

Motion:
- Every ball travels left to right at constant speed, with crossing time directly proportional to that runtime's measured seconds, all scaled by the same factor. On reaching the checkers it gives a tiny squash and flash, then restarts at the left, so lanes drift out of phase and quick runtimes visibly lap slow ones.
- Balls are flat with a subtle darker crescent for volume. No trails, no glow.
- The pause button freezes and resumes all lanes together from the same position and swaps its icon.

Drive all lanes from one shared clock so they never lose proportion. Numbers stay fixed and legible. Keep it calm and precise, accessible by keyboard, with a static layout when reduced motion is on, and stack cleanly on mobile.
~~~
