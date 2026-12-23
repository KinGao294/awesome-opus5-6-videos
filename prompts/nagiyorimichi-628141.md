# Opus 5.6 video by @nagiyorimichi

[Original post](https://x.com/nagiyorimichi/status/2135335535820628141)

- **Author:** [@nagiyorimichi](https://x.com/nagiyorimichi)
- **Followers:** 25
- **Posted:** 2026-12-22 19:23 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says the pelican and helmet were generated in Meshy, printability was checked, and turning the wheels makes the pelican pedal. The gear train, parts and presentation shots come from the frames; tolerances and the division of work are guesses.

## 反推 prompt

~~~text
Design a 3D-printable toy of a pelican riding a bicycle that really works: when I push it along a table, the wheels turn the gears and the pelican pedals. Use Meshy for the pelican and build the mechanism yourself in parametric CAD or Blender Python.

Pelican (Meshy): cute, smooth and simplified, sitting upright, white body with a short tail, big rounded yellow-orange bill, small black eyes, wings reaching forward as arms to the handlebar, and a mint-green cycling helmet with vents. Generate it without legs, with a flat mounting surface underneath. Split the helmet, bill and body for color printing.

Bicycle (engineered): chunky red frame in two mating halves, red handlebar, black five- or six-spoke wheels with solid rims. On the side, three exposed red spur gears in a line: a small one turning with the rear wheel, an idler, and a large one on the pedal crank. The idler keeps the pedals turning in the same direction as the wheel.

Legs: orange, flat two-piece linkages, jointed at hip and knee, with the feet pinned to cranks 180 degrees apart. Solve the lengths so the knees never lock, reverse or hit the frame during a full turn.

Print requirements: no metal parts, printed slotted pins and snap fits, flat faces for the bed, few supports, about 0.3 mm clearance at moving joints, sensible minimum walls. Orient the pins for strength. Export separate STL files grouped by color, and a 3MF plate layout.

Verify before export: simulate a full wheel rotation, check gear meshing and collisions, run Meshy's printability check, repair any problems, and report the changes. Ask before spending Meshy credits.

Presentation video, 16:9, soft gray studio: parts float in an exploded layout and assemble in order; the finished toy rolls with the legs pedaling; close-up on the turning gears and orange foot. Finish with a hand rolling it over a wooden table in a bright children's room, marked as a concept image unless it is real footage.
~~~
