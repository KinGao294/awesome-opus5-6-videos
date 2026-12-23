# Opus 5.6 video by @lishishen7i

[Original post](https://x.com/lishishen7i/status/2135320944746836266)

- **Author:** [@lishishen7i](https://x.com/lishishen7i)
- **Followers:** 6396
- **Posted:** 2026-12-22 18:26 (北京时间)
- **Metrics:** 83 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The four-panel layout, Turkish labels, 22-move solutions and each panel's design come from the frames; the post says each model wrote its own solver from zero and credits Didirtech with the test. This reconstructs the shared task, with the visual notes based mainly on the Opus 5.6 panel.

## 反推 prompt

~~~text
Here is a scrambled 3×3×3 Rubik's cube in cube.txt, given as six faces of colored stickers. Write a program from scratch that solves it, then produce a video of the solution.

Solver rules:
- implement it yourself; no cube-solving libraries, online solvers or stored answers
- do not derive the answer by reversing a known scramble, only the sticker state is available
- validate the input first: sticker counts, piece uniqueness, parity and orientation
- use a two-phase search with coordinate move tables and pruning tables, and look for a short solution, 22 face turns or fewer
- write the result to solution.txt in standard notation (F', L', D2, R2 ...)
- independently apply the moves to the original state and prove the cube ends solved before rendering anything
- log the solve time and total time

Video: 16:9, 1080p, about 40 seconds, labels in Turkish. Drive it from cube.txt and solution.txt so the picture can never disagree with the solver.

Scene: one realistic cube with black plastic body, rounded pieces and slightly glossy stickers, floating in a dark charcoal space with a soft glow behind. Viewers normally see only three faces, so place three thin glass-like mirror planes behind and below it, showing the hidden left, back and bottom faces at the correct orientation. Draw their edges as fine grey lines, like an open box.

Sequence:
1. The cube and mirrors fade in, scrambled. Brief hold.
2. Play every move. The turning layer rotates smoothly on its true axis with ease in and out, quarter turns about 0.8 s and half turns slightly longer. Mirrors update live, mid-turn included.
3. At left, show the current move very large, colored to match the face being turned: "D2" in yellow, "B2" in blue. Under it a small plain description, for example "Alt yüz, yarım tur" or "Arka yüz, yarım tur". The background glow shifts subtly to that color.
4. At right, the full move list in two quiet columns. The current move gets a filled chip and completed moves dim.
5. After the last turn everything settles, the light evens out to neutral, and "Çözüldü" appears with "22 hamlede". Slow quarter orbit, hold two seconds.

Keep the camera still during moves so the turns are easy to follow. Soft plastic click on every turn. Clean condensed sans type, no confetti, no clutter.

At the end report the solution, move count, verification result and time taken.
~~~
