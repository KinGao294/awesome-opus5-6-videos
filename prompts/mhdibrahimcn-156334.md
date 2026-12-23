# Opus 5.6 video by @mhdibrahimcn

[Original post](https://x.com/mhdibrahimcn/status/2135273157909156334)

- **Author:** [@mhdibrahimcn](https://x.com/mhdibrahimcn)
- **Followers:** 8
- **Posted:** 2026-12-22 15:16 (北京时间)
- **Metrics:** 31 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The footage is Anthropic's own demo, credited in the post, of a model solving a 144-piece jigsaw on screen; 24 versus 144 pieces is the post's claim. This prompt recreates the puzzle scene and solve video, and is not the instruction given to the model in the test.

## 反推 prompt

~~~text
Build an on-screen jigsaw puzzle in the browser and an automated solve that can be recorded as a video. 1:1 frame. 144 pieces, 16 columns by 9 rows.

The picture: a dense, cheerful illustrated landscape in the style of a premium puzzle box. Patterned hot air balloons float over a valley that shifts from green summer fields at left through orange autumn farmland to a snowy village at right. A long stone arch viaduct crosses the middle, with a river, tiny houses, vineyards, pine trees and snowy mountains under a blue sky. Every area needs enough unique detail to be recognized from one piece.

Pieces: true interlocking tabs and blanks, each edge different, thin cardboard thickness, a slightly lighter cut edge and a small soft shadow. They sit on a dark charcoal felt-like table with faint texture, scattered and rotated in a loose ring around an empty center.

Solve sequence, driven by a visible white arrow cursor:
1. Hold on the scattered pieces for a second.
2. The cursor picks up one piece at a time, rotates it upright while moving, and snaps it in. Show a soft ring on click and a tiny settle on contact.
3. Work the way a person would: top border and sky first, then the balloons, then the side and bottom borders, then the interior. Set a few uncertain pieces down in the middle as small groups before placing them.
4. Time-lapse the middle section with smooth speed changes, still showing individual moves.
5. When the last piece lands, push the camera in at a low angle across the finished puzzle so the cut lines, slight relief and light across the surface are visible.

UI: only two small black rounded pills with white text, elapsed time at lower left ("7:56") and progress at lower right ("34 / 144"). Both are tied to the real state. No other interface.

Dragging must also work manually with the mouse, with snapping only when position and rotation are correct.
~~~
