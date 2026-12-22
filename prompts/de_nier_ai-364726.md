# Opus 5.6 video by @de_nier_ai

[Original post](https://x.com/de_nier_ai/status/2135226707762364726)

- **Author:** [@de_nier_ai](https://x.com/de_nier_ai)
- **Followers:** 9,594
- **Posted:** 2026-12-22 12:11 (北京时间)
- **Metrics:** 510 views · 10 likes · 2 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post only says that Opus 5.6 was asked to make a classroom, that it runs in Three.js, and that the assets may later be moved to a game engine. The recording is a first-person walk through it. Details are read from the frames; the export requirement is a guess based on the post.

## 反推 prompt

~~~text
Build a realistic Japanese high school classroom in Three.js that I can walk around in. Every asset is made by you in code: no downloaded models, no texture packs. It should feel as if the students left the room five minutes ago. No people.

The room:
- about 40 single desks in rows, pale wood tops with dark edges, gray adjustable steel legs with black feet, and matching chairs, some pushed in, some left at an angle
- a wooden teaching platform and lectern at the front, a long green chalkboard, and a framed 文武両道 calligraphy above it next to a round clock and a speaker
- on the board, a real math lesson in believable chalk handwriting: the graph of the cubic function f(x) = x³ − 3x² + 2, its derivative, the increase and decrease table and a clean curve in yellow. The math has to be right. Date and the students on duty are written vertically at the right edge.
- cork boards with printed notices, two large yellow set squares on the wall, a TV on a stand
- a rear chalkboard with class messages, and open wooden cubbies below it, full of textbooks, folded clothes and bags
- large aluminum sliding windows on one side with cream curtains. Outside: a sports ground, low houses, trees and hazy hills.
- wooden sliding doors on the other side to a corridor with a pale green floor, a notice board, a red fire extinguisher and windows facing the next school building

Signs of life, different on every desk: worksheets with printed text and pencil marks, pencil cases, notebooks, erasers, water bottles, school bags hanging from hooks or standing on the floor. No two desks may look copied.

Light: a clear late morning. Sunlight comes through the windows and lands in sharp warm patches on the floor and desks, with soft bounced light in the rest of the room. Fluorescent tubes and air conditioning units on the ceiling. Slight reflections on the varnished wood floor. Natural exposure, no orange filter, no heavy bloom.

Controls: first person at the eye height of a student, drag to look, walk with keys or by clicking the floor, no walking through furniture. Smooth, calm movement. In the lower right corner, a row of small white buttons with Japanese labels jumps to set views: back of the room, sitting at a desk, blackboard, window side, from the corridor.

Quality: correct real-world sizes, bevels on every edge, readable text up close, no floating objects, no flickering shadows, 60 fps on a normal laptop. Use instancing for repeated parts. Keep each asset as a separate, clearly named object with clean materials and an option to export GLB, because I want to move them into a game engine later.
~~~
