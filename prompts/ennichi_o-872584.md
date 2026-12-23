# Opus 5.6 video by @Ennichi_o

[Original post](https://x.com/Ennichi_o/status/2135304013419872584)

- **Author:** [@Ennichi_o](https://x.com/Ennichi_o)
- **Followers:** 2
- **Posted:** 2026-12-22 17:18 (北京时间)
- **Metrics:** 7 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The grey alley, walls, cracked ground and overhead wires come from the frames; Blender with Opus 5.6 in Claude Code, the one-shot map, and the aim of less robotic viewpoint movement come from the post. The path order, duration and script parameters are inferred.

## 反推 prompt

~~~text
Using Blender through Python, build a narrow Japanese residential back alley and animate a first-person walk through it. Do the whole thing in one go: map, lighting, camera and render. The most important goal is that the viewpoint moves like a real person looking around, not like a robot or a drone.

Map: a slightly curving lane barely wide enough for two people, between old two-storey houses. Include:
- a concrete block wall with a rounded coping and decorative openwork blocks, each with three small arched holes, and a shrub showing above it
- plain plaster walls with horizontal wood cladding on the lower half, barred windows, tiled eaves, gutters and downpipes
- a retaining wall of irregular, polygonal fitted stones with deep joints
- aged asphalt with branching cracks, patched repairs, exposed roots or pale repair lines, small holes, scattered dry leaves, and a stone-lined drain along one side
- utility poles, a lit street lamp, and many sagging overhead cables against an empty sky
Vary spacing, tilt and wear so nothing looks copied.

Look: monochrome clay render. All surfaces matte grey with only slight value differences, so form, bevels and ambient occlusion carry the image. Overcast white sky, soft shadows, darker between the houses. No colour, no text, no people.

Camera: eye height about 1.55 m, roughly 28 mm lens, around 20 seconds at 24 fps, one continuous take.
- Walk at an uneven human pace, slowing when something catches the eye and never stopping dead.
- Separate body, head and gaze. The gaze jumps first in a quick movement, the head follows with a slight overshoot and settles, the body turns last.
- Give each look a reason: glance along the openwork wall while passing, look ahead down the lane, drop the eyes to the cracks and the foot of the stone wall, then tilt up at the lamp and wires.
- Add footstep bob tied to actual steps, small sideways sway, a little roll in turns, breathing, and very low-amplitude noise. Avoid constant sine waves and evenly spaced keyframes.
- Hold each point of interest for a different length of time.

Use real motion blur so quick glances smear naturally. Keep the camera from entering walls. First render a low-resolution preview, look at the frames and the rotation curves, correct anything mechanical, then render the final 16:9 video.
~~~
