# Opus 5.6 video by @chiero_piero

[Original post](https://x.com/chiero_piero/status/2135239535554658478)

- **Author:** [@chiero_piero](https://x.com/chiero_piero)
- **Followers:** 2,375
- **Posted:** 2026-12-22 13:02 (北京时间)
- **Metrics:** 34 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Captions, angle scale, light colours and the night lake come from the frames. The post gives the 262 lights and the core instruction, "front reads as a number, exact side reads as a tree, lights fixed, only the camera turns"; it also says the author made the final picture and sound, so those parts are inferred.

## 反推 prompt

~~~text
Write code that computes the positions of 262 small lights in 3D space so that they form two different pictures depending on where you stand. Seen exactly from the front, at 0°, they read as "5.6". Seen exactly from the side, at 90°, the same lights read as a Christmas tree. The lights never move, appear or disappear. Only the camera turns.

Method: treat both pictures as dot grids sharing the same rows. The front picture gives each light x and y, the side picture gives z and y. For every row, match the dots of the number with the dots of the tree so that each light satisfies both, every dot of both pictures is covered, and no stray dot is visible in either view. Where a row has more dots on one side, let lights overlap from the other view. Shuffle the pairing inside each row so that the cloud looks random at angles in between. Use an orthographic camera. Print the count and a coverage check for both views.

Pictures:
- "5.6" in chunky rounded dot-matrix digits, strokes three to four dots wide, with a small round point
- a symmetrical tree with a star shape on top, four wider and wider tiers with pointed ends, and a short trunk

Lights: small glossy bulbs with a soft halo. Mostly warm gold, some coral, a few icy blue. Some twinkle gently with a thin cross-shaped sparkle.

Setting: vertical video, 9:16. A dark navy night, fine stars, faint teal aurora streaks, flat layered mountains, a thin line of warm town lights along the far shore and a calm lake reflecting the glowing figure. The background stays still while the camera angle changes.

Sequence, about 15 seconds:
1. hold "5.6" at 0°. Caption: 262個の光を固定
2. rotate smoothly; the number breaks into a scattered cloud. Caption: カメラだけが回る
3. arrive at 90° and hold; the tree snaps into place. Headline: ツリーだ！ Caption: 星も幹も同じ光
4. rotate back to the front. Headline: もう一度、正面へ Caption: また「5.6」に

Layout: at the top "Claude Opus 5.6" in bold yellow, below it a heavy red Japanese headline with a white outline, first 横から見ると？. Under the figure, a thin scale from 0° to 90° with tick marks and a glowing marker that shows the true camera angle. White bold captions below the scale.

Ease in and out of each hold so both pictures can be read. Do not cheat by moving or fading lights.
~~~
