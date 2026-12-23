# Opus 5.6 video by @SimReportHQ

[Original post](https://x.com/SimReportHQ/status/2135265999532519887)

- **Author:** [@SimReportHQ](https://x.com/SimReportHQ)
- **Followers:** 1442
- **Posted:** 2026-12-22 14:47 (北京时间)
- **Metrics:** 242 views · 3 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The jigsaw board, timers, piece counts and the Opus 5.5 action-limit message come from the frames; the post only makes a general claim about power and cost. The clip shows models using a mouse to solve a puzzle, so this reconstructs the likely task and not a rendering request.

## 反推 prompt

~~~text
There is a jigsaw puzzle open in the browser. Solve it completely, using only screenshots and the mouse.

The puzzle has 144 interlocking pieces scattered around a dark charcoal tabletop, with free space in the middle. The finished picture is a bright, detailed illustration: hot air balloons over a landscape with an arched stone viaduct, autumn orchards and vineyards, and a snowy village with small figures and pine trees. Pieces are moved by dragging, and lock together when dropped close enough to the right neighbour.

How to work:
- Look at the whole table first and zoom in where detail is too small to read
- Find the four corners and the straight-edged pieces, and build the top border first using the sky and mountain colours
- Extend the frame down the sides and along the bottom, then fill inward by matching colour, printed detail and tab shape together
- Place the assembled block where it has room to grow, and move loose pieces out of the way if they cover it
- After each drop, check that the piece really snapped. If it did not, try another position or put it back; do not leave near-misses
- Combine actions where it is safe and avoid wasted moves, because there is a limit on the number of actions
- Do not read the page source, call the puzzle's internal functions or use any automatic solve feature
- Keep going until the counter reads 144 / 144, then take a final screenshot to confirm

Record the session for a side-by-side comparison with an earlier model given the same scrambled board and limits. Edit it as a 16:9 split screen: model name top left of each half, elapsed time bottom left, pieces placed bottom right, cursor visible, a thin vertical divider between them. Speed up the footage but keep both halves on the same clock. If one run stops early, hold its last state and say why in a small caption. Finish by moving in on the completed picture, with the cut lines between pieces still visible.
~~~
