# Opus 5.6 video by @low_perplexity

[Original post](https://x.com/low_perplexity/status/2135356369926504842)

- **Author:** [@low_perplexity](https://x.com/low_perplexity)
- **Followers:** 4958
- **Posted:** 2026-12-22 20:46 (北京时间)
- **Metrics:** 35 views · 3 likes · 0 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Layout, labels, timings, turn counts and the final ranking are read from the frames; the no-code, no-solver, one-command rule is also stated in the post. The harness design is inferred from what the video shows.

## 反推 prompt

~~~text
Build a benchmark and a video about it. Four models each solve the same scrambled 7×7×7 Rubik's cube in real time, by reasoning only.

Part 1, the harness:
- One 7×7×7 cube simulator, one fixed scramble of 100 random turns, identical for every model.
- Models: Claude Opus 5.6 (high), GPT-6.3 Astra (high), Claude Opus 5.5 (high), DeepSeek V4.1 Flash (low).
- Each model gets the cube state as text and exactly one tool: turn(moves), in standard notation including wide and inner slices (R, U', 3r', 2d, E). No code execution, no solver, no hints. The tool returns the new state.
- Limit 60:00 per model. Log every event with a wall-clock timestamp: thinking, moves, percentage of stickers in their solved place.
- Never edit or smooth the results. The video is replayed only from these logs.

Part 2, the video, vertical 4:5, rendered in code from the logs, about 45 seconds:
- Warm cream paper background, black editorial serif headline: "Old Claude. *New Claude.*" with the second half in italics. Above it in small mono capitals: "7×7×7 · FULL SCRAMBLE · 100 RANDOM TURNS". Below: "And two rivals. Same 7×7, no code, no solver. Only one command: turn."
- Top right: "REAL TIME" clock with the current timelapse factor under it (×99, later ×183).
- A 2×2 grid of 3D cubes, three faces visible, rounded glossy stickers on black plastic, soft shadow. Every logged turn is played on the cube, with layers visibly rotating. When a model is thinking, the cube rests.
- Under each cube: colored dot, model name, small effort tag, its own timer, status line ("thinking..", "turning F' R u 3u' E", "SOLVED"), a progress bar, "80% in place" and the turn count.
- Colors: Opus 5.6 terracotta, Astra black, Opus 5.5 dusty brown, DeepSeek blue.
- At the bottom, a line chart of all four: percent of stickers in place over real time, drawn live, a dot at each line's tip, "limit 60:00 each".

Dramaturgy: when a model finishes, its timer freezes in its color and the cube turns once, clean. Speed up the timelapse while only slow runs remain. At 60:00 show rank badges #1 to #4, mark the timeout with its best percentage, and replace the subtitle with the main finding computed from the data, for example "Opus 5.6: 2.7× faster than 5.5, 45% fewer turns. Astra still first."

Hold the final board for at least three seconds. Numbers use tabular figures so nothing jitters. Verify that each replayed cube ends in exactly the logged final state.
~~~
