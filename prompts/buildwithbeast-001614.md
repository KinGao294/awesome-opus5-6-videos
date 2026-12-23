# Opus 5.6 video by @BuildWithBeast

[Original post](https://x.com/BuildWithBeast/status/2135280211617001614)

- **Author:** [@BuildWithBeast](https://x.com/BuildWithBeast)
- **Followers:** 1500
- **Posted:** 2026-12-22 15:44 (北京时间)
- **Metrics:** 274 views · 3 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The puzzle, counters, timers and split-screen come from the frames; the 144-piece race between Opus 5.5 and Opus 5.6, credited to Anthropic's own test and Alex Becker's demo, comes from the post. The video records an agent using a cursor, so this covers both the puzzle page and the agent task.

## 反推 prompt

~~~text
Part 1. Build the test page.
Make a browser jigsaw puzzle with 144 pieces (16 x 9) on a dark charcoal, slightly mottled tabletop. The picture is a dense, cheerful storybook landscape: patterned hot air balloons in a cloudy blue sky, a long sandstone viaduct, autumn fields and orchards on the left turning into a snowy village with tiny pines and houses on the right. Cut it into classic interlocking pieces with real tabs, thin bevels and soft shadows. Scatter all pieces, already upright, in a loose ring around an empty center area.

Pieces are dragged with the mouse. When two matching edges come close enough they snap together and move as one group from then on. Show elapsed time in a small pill at bottom left and "joined / 144" in a pill at bottom right. When all pieces are joined, the camera tilts and pushes in on the completed picture with its seams still visible. Expose no solution data in the page.

Part 2. The agent task.
You control this page only through screenshots and the mouse. Complete the whole jigsaw. Do not read the source or call any page functions. Study the whole table before moving anything: identify edges and corners, group pieces by color and subject, and work out where each belongs. Then build the sky and top border first, go down the sides, and fill the interior. After each drop, check that the piece really snapped; if not, correct it. Keep going until the counter reads 144 / 144.

Part 3. The comparison video.
Run the same task with two models and sync both recordings on the same clock. Show them side by side, split by a thin vertical line: "Opus 5.5" on the left, "Opus 5.6" on the right, each with a black label at top left and a large live "n / 144" counter at top right. Speed the footage up evenly, and draw a soft motion trail behind the cursor plus a small ring on each grab. Do not hide the slow start: the right side sits nearly idle early while the left leads, then overtakes and finishes. End with the finished picture filling the right half while the left is still mostly loose pieces.
~~~
