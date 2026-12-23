# Opus 5.6 video by @ANAKOS_OFFICIAL

[Original post](https://x.com/ANAKOS_OFFICIAL/status/2135335398746497127)

- **Author:** [@ANAKOS_OFFICIAL](https://x.com/ANAKOS_OFFICIAL)
- **Followers:** 3
- **Posted:** 2026-12-22 19:23 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Captions, formulas and diagrams are transcribed from the frames; the post only says Opus 5.6 can make 3Blue1Brown-style videos. Manim is a guess based on the look, and intermediate steps are inferred.

## 反推 prompt

~~~text
Make a short explainer in the style of 3Blue1Brown, using Manim: "What happens if you fall into a black hole?" It should explain spaghettification with one idea, the difference in pull between your feet and your head. 16:9, silent-friendly, no narrator needed.

Visual language: pure black background, white Computer Modern text, one short sentence at the top at a time. Assign colors once and keep them everywhere: feet yellow, head blue, body length ℓ mint green, difference in acceleration Δa red, black hole a black disc with a thin orange ring and faint glow. Lots of empty space.

Sequence:
1. "What happens if you fall into a black hole?" Black hole on the left with thin blue concentric arcs spreading out. The person is reduced to a short green line with a yellow dot (feet) and blue dot (head), feet pointing inward.
2. The arcs fade, and the black hole slides to the origin of a graph. Horizontal axis "distance", vertical axis "pull". The curve 1/r² draws itself.
3. "Now fall. Watch the gap." Place the body on the axis. Vertical lines rise from feet and head to the curve; dashed lines carry both heights to a red bracket labeled Δa. Move the body steadily inward so the bracket grows from almost nothing to large.
4. Write Δa = GM/r² − GM/(r+ℓ)², with the first term yellow and the second blue, each transforming from its line on the graph.
5. "For a small body, gap ≈ slope × length." Draw the tangent at the body and show that its drop over ℓ matches the bracket.
6. Morph the equation into Δa ≈ 2GMℓ/r³. Remove the graph and bring back the black hole and body.
7. "Halve the distance: 8× the stretching pull." The body moves to half the distance and visibly stretches into a long green line.

Small gray footnote at the end: "Newtonian approximation, body length ℓ ≪ r".

Animation: smooth ease-in-out, transform objects instead of replacing them, one change at a time, and a pause after each new idea. All graph values must be computed from the formula. Check that labels never overlap, especially the ℓ labels when the body is close in.
~~~
