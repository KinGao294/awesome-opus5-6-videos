# Opus 5.6 video by @zimengxiong

[Original post](https://x.com/zimengxiong/status/2135266870626586816)

- **Author:** [@zimengxiong](https://x.com/zimengxiong)
- **Followers:** 448
- **Posted:** 2026-12-22 14:51 (北京时间)
- **Metrics:** 2330 views · 54 likes · 1 reposts · 45 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The machine, wire path, gripper close-ups and enclosure come from the frames; the wire-harness purpose, $1k cost, 10 seconds per wire and no custom parts except 3D prints come from the post. Blender and the exact mechanism details are inferred from the render.

## 反推 prompt

~~~text
Design a desktop machine that makes wire harnesses automatically, then show it working in a clean 3D animation. This should be a design I could plausibly build, not concept art.

Goals:
- Cut, strip, crimp and insert wires into connector housings without help, at about 10 seconds per wire
- Total parts cost around $1,000 or less
- Only off-the-shelf parts plus 3D-printed ones: stepper motors, linear rods and bearings, aluminium extrusion, springs, belts, standard crimp tooling. No custom machining

Main parts:
- Three wire spools (red, black, orange) on a shared shaft at the back, feeding through guide tubes and a drive roller that selects the colour
- A cutting and stripping station
- A vertical crimp press on polished guide rods, with terminals supplied on a carrier strip from a large white reel
- A spring-loaded, two-finger gripper on a linear axis that holds the wire near its end
- A fixture that holds a row of connector housings under a purple clamp bar
- A sloped white tray where the finished harness collects
- An enclosure of black extrusion with side panels, a hinged clear door, a fan, and a front column with a red emergency stop, small display and button

First give me the design: working sequence, bill of materials with prices, a list of printed parts, timing per step, and the riskiest assumptions. Check clearances and travel so nothing collides.

Then build it in Blender with Python and render a 16:9 animation of one full cycle, about 40 seconds:
1. Three-quarter view of the open mechanism, slowly moving in
2. Red wire feeds out through the gripper and droops naturally across the white tray
3. The wire is cut and stripped; the press comes down and crimps a terminal from the strip
4. Close-up: the gripper pushes the terminal into the housing beneath the purple bar until it clicks, then lets go and backs off
5. Speed up through more wires as black and orange join the bundle
6. Pull out through the opening clear door to show the whole enclosed machine with the finished harness in the tray

Look: bright white studio, soft shadows, matte light and dark grey printed parts, polished steel rods, black hardware. Save strong colour for the wires, clamp bar and emergency stop. Motion must be mechanically true: parts move only along their real axes, springs compress, the reel advances one terminal per crimp, and the wire bends smoothly without stretching. No labels needed.
~~~
