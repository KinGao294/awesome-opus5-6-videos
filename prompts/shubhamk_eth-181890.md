# Opus 5.6 video by @shubhamk_eth

[Original post](https://x.com/shubhamk_eth/status/2135372029046181890)

- **Author:** [@shubhamk_eth](https://x.com/shubhamk_eth)
- **Followers:** 127
- **Posted:** 2026-12-22 21:48 (北京时间)
- **Metrics:** 23 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The headset, wrist panel, blueprint lines and overlaid house come from the frames; the Opus 5.6, Blender and Quest 3 workflow and the floor-plan starting point come from the post. WebXR and the exact dimensions of the plans are assumptions.

## 反推 prompt

~~~text
I am building a house and I want to walk through it at real size, on the actual site, before it exists. Attached are the architect's floor plans and elevations. Turn them into an accurate 3D model in Blender, then into a mixed reality app for Meta Quest 3 that places it at 1:1 scale over passthrough.

Model: read the dimensions from the drawings and work in metres. Keep walls, slabs, stairs, doors and windows as named separate objects. The front has a large round arch over the entrance, off-white and warm grey plaster, a tall vertical screen made of repeating quarter-circle breeze blocks, dark planter boxes with trailing greenery on both floors, a pale double door with long slim handles, wide entrance steps, and a black fluted pendant lamp hanging inside the arch. List any dimension that is missing or contradictory instead of inventing it silently.

Alignment is the most important part. Let me mark two known points, A and B, on the real floor with the controller. Solve position and rotation from them and compare the model distance with the measured distance. Never stretch the model to hide an error; keep the scale at 1:1 and warn in orange when the mismatch is large. Add a fine mode where grip moves by 1 mm and 0.01 degrees, floor height adjustment, undo point, recalibrate, and a saved spatial anchor.

Display modes:
- Blueprint: glowing cyan construction lines over the real unfinished site
- Solid: shaded house with sunlight, contact shadows and the breeze-block shadow pattern on the wall
- Section: a horizontal cut I can raise or lower in 10 cm steps
- Plants on or off

Controls live on a dark translucent panel attached to my left wrist, rounded teal and slate buttons, large text readable in sunlight. Show alignment status, current mode, A to B model and real distances, error, anchor state and frame rate. A red controller ray is used for pointing.

Performance target is a steady 90 fps on the headset: bake lighting where possible, instance the screen blocks, merge static meshes. The house must stay locked to the ground when I walk, look up at the arch, go through the door and turn back.

For the demo clip, record vertically: lift the headset showing the lines inside the lens, cut to the wrist panel reaching "Aligned", then look slowly up the finished facade and walk toward the entrance.
~~~
