# Opus 5.6 video by @DefiWimar

[Original post](https://x.com/DefiWimar/status/2135338398307004517)

- **Author:** [@DefiWimar](https://x.com/DefiWimar)
- **Followers:** 321983
- **Posted:** 2026-12-22 19:35 (北京时间)
- **Metrics:** 7903 views · 7 likes · 1 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The dashboard layout, labels, mannequin, layer counts and readings are taken from the frames; the wet/dry and six-thickness setup is also in the post. The physics method and exact timing are inferred.

## 反推 prompt

~~~text
Build a deadpan scientific simulation film called "Toilet Paper Lab" that answers one question: when does a finger break through toilet paper? Treat a silly subject with total engineering seriousness. 16:9, about 30 seconds, rendered from code with real-time 3D panels, no external assets.

Interface: near-black background, thin dark-grey rounded panels with numbered headers ("01 Test subject", "02 Contact zone", "03 Paper fibers", "04 Target load"). White sans-serif for titles and captions, small monospace for labels. Coral red means load, danger and torn; mint means held. Top bar: "Toilet Paper Lab", the current question, and a chapter counter at the right such as "01 / BASELINE". Bottom: one plain-English takeaway, a tiny line of model assumptions, and a thin red progress line along the very edge.

3D look: glossy pale-grey crash-test mannequin with black joints sitting on a toilet, lit by a white key and a strong red rim light. The finger is a rounded grey capsule pushing down into a sheet clamped between two red-lit metal jaws. Paper is a dense mesh of fibers that sags, stretches, frays and finally tears into ragged strands with loose bits falling away. Thicker stacks show a visible edge and only dent.

Simulation: compute the tear, do not animate it by hand. Load is expressed as a multiple of the strength of one dry layer (1x). Wet strength is assumed to be 20% of dry. Test 1, 2, 3, 4, 6 and 8 layers. Every number on screen must come from the same model as the 3D view.

Chapters:
1. Baseline: one dry layer. Mannequin on the left, large side view of the finger, fiber close-up, and a load curve crossing a dashed "LIMIT 1.00x" line. A "RUPTURE" tag appears as it breaks. Caption: "One layer tears as the load passes 1x."
2. Layer test: a 3x2 grid pressing all six thicknesses at the same moment to 3.25x. Each cell ends in TORN or HELD with a small bar. Caption: "Four dry layers are the first to hold."
3. Wet test: repeat the comparison with damp paper, which gives way far sooner.
4. Stress test: dry and wet side by side, 120 paired trials each across press angle (0-42 degrees) and load (0-6x). Dots land live on the scatter plot, large tear counts and percentages update, and tear-rate bars per layer count fill in.
5. Replay: eight wet layers, one last press in slow motion, tight on the contact zone. Caption: "Eight layers. One drop. Same load."

Camera moves inside the 3D panels are slow and small. Panels cross-fade between chapters while the header stays fixed. Keep the captions dry and never explain the joke.
~~~
