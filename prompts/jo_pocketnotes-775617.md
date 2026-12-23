# Opus 5.6 video by @jo_pocketnotes

[Original post](https://x.com/jo_pocketnotes/status/2135330969804775617)

- **Author:** [@jo_pocketnotes](https://x.com/jo_pocketnotes)
- **Followers:** 46
- **Posted:** 2026-12-22 19:05 (北京时间)
- **Metrics:** 6 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The pelican toy, exploded parts, gear train and desk scene come from the frames; Meshy, 3D printing, the wheel-driven pedaling and the roughly one-hour timing come from the post. The part dimensions, tolerances and division of work between the tools are inferred.

## 反推 prompt

~~~text
Design a 3D-printable mechanical toy: a pelican riding a bicycle that really pedals when you roll it. Use Meshy for the organic pelican body, and write parametric CAD code for the bicycle and every moving part. Then make a short 16:9 product video of it.

Toy:
- Pelican: smooth white body with small tail, big yellow bill, black dot eyes, mint green bike helmet, arms reaching to the handlebar.
- Legs: orange, two jointed links on each side, with feet attached to the crank.
- Bike: chunky bright red frame with rounded edges, black five-spoke wheels, and visible slotted pins.
- Mechanism: a gear on the rear axle drives an idler gear, which drives a larger crank gear. All are red, on the outside of the frame. Rolling the toy turns the rear wheel, the gears turn the crank, and the cranks push the feet so that the knees rise and fall alternately.

Engineering: gears with matching module and correct center distances, legs that reach the full crank circle without locking, cranks 180 degrees apart, about 0.3 mm clearance on moving fits, flat faces for printing, minimal supports, and parts split by color. Simulate one full wheel turn and check for collisions. Check wall thickness and watertight meshes. Export separate STL files and one 3MF, with an assembly guide.

Video:
1. A hand rolls the finished toy across a wooden desk in a child's room, with low bookshelves, drawings on a sage green wall and soft window light. The legs pedal.
2. Pale grey studio. The toy opens into an exploded view: helmet, bill, body, legs, frame halves, axles, gears and wheels floating in order.
3. The parts fly together along their real assembly axes, and the pins lock.
4. Macro of the gear train, teeth meshing exactly while the orange foot goes around.

Materials look like clean, slightly glossy printed plastic. Slow orbiting camera, soft shadows, no text. Wheel rotation, gear ratio and leg motion must match in every shot, with light plastic clicks as sound.
~~~
