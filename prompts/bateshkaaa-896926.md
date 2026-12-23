# Opus 5.6 video by @bateshkaaa

[Original post](https://x.com/bateshkaaa/status/2135328096676896926)

- **Author:** [@bateshkaaa](https://x.com/bateshkaaa)
- **Followers:** 1977
- **Posted:** 2026-12-22 18:54 (北京时间)
- **Metrics:** 11 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The engine, readouts, terminal log, wall chart, cutaway and hot-fire shots come from the frames; the tool chain, STEP/3MF export, 176 solids and redesign story are also described in the post. The prompt asks for the check honestly instead of dictating the failure, and shot durations are inferred.

## 反推 prompt

~~~text
Design a small regeneratively cooled rocket engine as code, check it, fix what fails, and make a short video of the process. Concept study and visualization only, not a build or operating guide. Use free tools: CadQuery, NumPy, trimesh, Blender.

ENGINE
10 kN thrust, liquid oxygen and ethanol, 50 bar chamber. Copper-alloy (GRCop-42) chamber and bell nozzle with fuel channels running inside the wall, bolted steel injector head with a domed top, steel stiffening bands around the nozzle, a torus manifold at the exit and one feed pipe rising along the side. Parametric Python; export exact STEP and a watertight 3MF.

CHECK
Write a first-pass one-dimensional heat model for wall temperature along the axis, with a 600 °C limit. Run it on the first design and report the real result. If it fails, change channel count and depth, explain why it helps, and rerun. Keep both curves. Do not adjust the limit or hide the failed version. State the model's simplifications clearly.

VIDEO, vertical 4:5, about 35 seconds, Blender Cycles
Dark blue-grey studio, softbox reflections, slightly mottled brushed copper, satin steel, shallow depth of field.
1. "01 / CAD FROM CODE": the engine assembles part by part and turns slowly. Tag "LOX / ETHANOL". Data cards on the right: thrust, chamber pressure, throat diameter, specific impulse.
2. "02 / HEAT CHECK": a quarter is cut away and the wall is coloured by temperature, blue through green and yellow to orange at the throat. On the left, a plot aligned with the engine's height: temperature 0 to 800 °C, dashed limit line, failed curve in dull red, passing curve in light blue with its peak labelled. Status changes from red TOO HOT to green PASS.
3. "03 / INSIDE THE WALL": macro move into the throat, outer jacket peeled back to show the fine ribs. Thin leader labels for channel count and depth, copper wall thickness, outer jacket.
4. "HOT FIRE": the complete engine pointing down, orange-pink exhaust with bright, evenly spaced shock diamonds lighting the nozzle rim. Caption: "FLAME IS A RENDER".

INTERFACE
Near-black rounded panels, monospaced type, orange dot markers, green and red only for status. A terminal in the bottom quarter types the actual commands and results: python cad.py, python heat.py, edit engine.py. Every number on screen is read from the scripts' output files.

Camera moves are slow orbits and pushes with soft easing. Finish with a short written report: files produced, solid count, watertight check, limitations, and what a qualified engineer would still need to verify.
~~~
