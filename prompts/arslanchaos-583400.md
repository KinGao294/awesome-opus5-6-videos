# Opus 5.6 video by @arslanchaos

[Original post](https://x.com/arslanchaos/status/2135277542013583400)

- **Author:** [@arslanchaos](https://x.com/arslanchaos)
- **Followers:** 1314
- **Posted:** 2026-12-22 15:33 (北京时间)
- **Metrics:** 36 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Board layout, player panels, badges and the side meter are read from the frames; the matchup itself is also named in the post. Whether the dice came from live model calls is unknown, so this version uses a seeded simulation.

## 反推 prompt

~~~text
Build a self-playing Snakes & Ladders match between two AI players, "GPT-6.3 Astra" and "Claude Opus 5.6", as a single HTML file that also works as a screen recording. The game should be fun to watch with no input.

Layout, a compact near-square panel on a warm cream background (#F4F2EA):
- Top bar: charcoal rounded card for GPT-6.3 Astra with a simple white knot-style mark, the name in bold, "Max effort" in grey, a status line such as "Sq 90/100 · 3 ladders · 0 snakes", and a white die on the right.
- Bottom bar: the same layout as a white card for Claude Opus 5.6 with a coral starburst mark.
- The inactive player's die is dimmed.
- Center: a 10x10 board with a thin dark border, alternating off-white and beige squares and small grey numbers. It runs in the classic zigzag from 1 at the bottom left to 100 at the top left. Square 1 is pale green, square 100 is gold with a crown.
- Left edge: a slim vertical win-probability meter, dark for GPT and white for Claude, with a small percentage underneath. Compute it from many quick random playouts of the current position.

Board pieces:
- Eight wooden ladders with rails, rungs and dark end caps: 4-14, 9-31, 20-38, 28-84, 40-59, 51-67, 63-81, 71-91.
- Eight snakes with smooth tapering S-curve bodies, tiny white dots along the back, two eyes and a red forked tongue, in muted green, blue, brick red and ochre: 17-7, 54-34, 62-19, 64-60, 87-24, 93-73, 95-75, 99-41.
- Tokens are round discs with a white outer ring and center dot, black for GPT and coral for Claude.

Rules: turns alternate, exact roll needed to land on 100, a 6 grants another roll. Use a seeded random generator so a good match can be replayed, and pick a seed with several lead changes and a close finish.

Motion:
- The die tumbles briefly, then settles on its result.
- The token hops square by square in small arcs with a soft shadow, and the target square glows pale yellow.
- On a ladder, the token climbs along the rails. On a snake, head and tail squares flush red, a ring pulses at the bite, and the token slides down following the actual curve of the body.
- Small badges appear beside the die: red "SNAKE!", gold "ROLL 6!", green "LADDER!".
- The meter eases to its new value after every move, so big swings feel dramatic.

Pace about one turn per second, slightly slower for snakes, ladders and the last few squares. End with the winner's token on the crown, light confetti and a final stats line. Tokens must never cover each other completely when sharing a square.
~~~
