# Opus 5.6 video by @MatoToushi

[Original post](https://x.com/MatoToushi/status/2135287812559970790)

- **Author:** [@MatoToushi](https://x.com/MatoToushi)
- **Followers:** 17566
- **Posted:** 2026-12-22 16:14 (北京时间)
- **Metrics:** 588 views · 5 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The six kanji, lane labels, captions, ranking cards and result card come from the frames; the 50-race result is in both the frames and the post. The physics and learning method are inferred from the "900th attempt" caption.

## 反推 prompt

~~~text
Build a vertical 4:5 browser animation that answers a silly question seriously: "いちばん足が速い漢字は？" (which kanji runs fastest?). Simulate it for real, then present it as a short race film.

Runners: six kanji as chunky, rounded, extruded 3D letters with soft bodies, one per lane, ordered by stroke count:
- 一 (1画) navy
- 人 (2画) teal
- 大 (3画) hot pink
- 字 (6画) amber
- 愛 (13画) lime green
- 鬱 (29画) bright blue
Each glyph is a deformable body built from its own strokes. It has no added legs: it has to bend, lean, hop and flop forward on the strokes it has. Start with random muscle timing, keep the motions that moved it forward, mutate and repeat, so the gait visibly improves over hundreds of attempts.

Set: an endless off-white floor with thin pale-teal grid lines, a thick navy start line, and large grey stroke-count labels lying flat in each lane. Soft daylight, gentle contact shadows, matte plastic letters with darker sides. Each runner leaves a trail of translucent paint dots in its own color wherever it touches the ground.

Sequence:
1. Hook: the race in progress, seen from a raised three-quarter camera. Navy bold Japanese title at the top with a lime highlighter stroke under 足が速い漢字. A row of white ranking cards at the bottom (colored top edge, kanji, stroke count) reorders live as positions change.
2. Training: back on the start line, a large attempt counter such as "900回目" with the line "前に進めた動きを まねして直す". Early attempts wobble and fall, later ones run.
3. The final race: camera tracks sideways with the pack, 一 and 人 falling behind while 字 and 鬱 fight for the lead.
4. Winner: camera pushes in on 鬱 standing upright and bouncing as flat paper confetti in the six colors falls. Text below: "いちばん速かったのは「鬱」 29画" and "50レース中 35回が1位".

Run 50 races with varied seeds and show the measured winner and win count; do not hard-code the result. Smooth eased camera, clean rounded sans type, plenty of empty space, no clutter.
~~~
