# Opus 5.6 video by @michaelchchoi

[Original post](https://x.com/michaelchchoi/status/2135279870129455383)

- **Author:** [@michaelchchoi](https://x.com/michaelchchoi)
- **Followers:** 3512
- **Posted:** 2026-12-22 15:42 (北京时间)
- **Metrics:** 352 views · 12 likes · 1 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The formulas, projections and mixing comparison are read from the frames; the post asks for a 10-minute 3Blue1Brown-style video explaining a linked paper. I did not open the paper, so the narrative order and interpretation need checking against it.

## 反推 prompt

~~~text
Read the attached paper and create a 10-minute animated explainer in the visual spirit of 3Blue1Brown, using Manim. Audience: people who know basic probability and linear algebra but not Markov chain theory. The paper is the only authority: check every formula, assumption and rate against it, and tell me where you simplified.

Central question: a random walk can take a very long time to explore its space. How can averaging it with a transformed copy of itself make it mix much faster?

Outline
1. The stuck walker. A glowing yellow ball hops between dots on a double-well curve. It rattles in the left valley and rarely crosses the peak. Let the viewer feel the wait before defining mixing.
2. Transition matrix P. Turn hops into arrows, then into a matrix, then into one point in a space of matrices.
3. The mirror. Draw a translucent teal plane for the matrices satisfying QMQ = M. P is a blue point above it, QPQ a green point below. Their midpoint P-bar lands on the plane in yellow. Explain the average as a projection, geometrically first and algebraically second.
4. Many mirrors. Add a red plane for Q0 and a violet plane for Q1. Animate R(k+1) = 1/2 (R_k + Q R_k Q) as a zigzag of points R0, R1, R2, R3 bouncing between planes and closing in on their intersection, where the limit Pi glows green.
5. The payoff. Three rows of bar charts evolve together from one starting spike: plain walk, about n squared steps; walk with momentum, about n steps, with its citation; random permutation, on the order of log n steps. The last flattens almost at once, with faint red arcs showing the long-range jumps.
6. The precise theorem, its "with high probability" condition, limits and open questions.

Style: near-black background, thin white LaTeX, one fixed color for each object across the entire film, soft glows on key points only. Planes have light grids and slow camera rotation so depth is clear.

Motion: transform equations term by term, move symbols from diagram to formula, and pause after each new idea. Never show a full page of text. Reuse the ball from the opening in the final scene.

Write the narration first, about 1,400 words, conversational and exact. Then time the scenes to it, render drafts, check for overlapping labels, and deliver a 1080p60 video with captions and chapter markers.
~~~
