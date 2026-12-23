# Opus 5.6 video by @mansfieldrv6

[Original post](https://x.com/mansfieldrv6/status/2135269901132509199)

- **Author:** [@mansfieldrv6](https://x.com/mansfieldrv6)
- **Followers:** 8215
- **Posted:** 2026-12-22 15:03 (北京时间)
- **Metrics:** 2027 views · 58 likes · 5 reposts · 15 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The forest, off-road vehicle, HUD, lantern objective and Claude side panel come from the frames; Ashen Engine, one night of work, breaking glass and bending metal come from the post, which credits @IlyaPion as creator. The rest of the design is inferred.

## 反推 prompt

~~~text
Create a playable off-road driving game with Ashen Engine: an old boxy 4x4 in a golden autumn forest, looking for seven lanterns. Calm and beautiful to explore, but the vehicle is a real physical object that gets dirty, bends and breaks.

GOAL
Seven lanterns are scattered along forest tracks. Drive to each and light it. Show "1 of 7 / lanterns lit" at the top center and a short white pill "Lantern 2 of 7" on each success. Each lantern lit makes the forest a little warmer. No timer and no enemies.

WORLD
Hilly mixed forest with tall pines, huge mossy trunks, ferns, fallen leaves and muddy, rutted dirt roads that branch and cross a winding stream. Low sun shines through the canopy in thick golden shafts, with haze, floating pollen and dappled shadows moving over the car. Tires leave tracks and throw leaves and dirt.

VEHICLE
A dark, square, vintage-style 4x4: flat roof with rails, rear-mounted spare wheel, upright rear window, side mirrors, red tail lights, number plate, visible interior with seats. Paint has mud and scratches that build up as you drive.
- Independent suspension per wheel, weight transfer, tire slip by surface, low-range gearbox (D1, D3 and so on) and front, centre and rear differential locks that matter on slopes and in mud.
- Damage: panels dent where they are hit, bumpers hang loose, glass cracks and then shatters into pieces, lights fail. Damage affects handling but rarely ends the run. A reset key restores the car.

HUD
Translucent dark rounded panels with clean white sans-serif type.
- Bottom right: large speed in km/h with a thin bar, gear, top-down car diagram colored by damage, and buttons for Front, Centre and Rear locks.
- Bottom left: dark green contour map with white tracks, blue stream, arrow for the player, and "Next lantern 170 m".
- Top right: small photo mode, driving mode and pause buttons.

CAMERA
Chase camera slightly above and behind the car, with soft lag and a little shake on rough ground. Mouse orbits freely and recenters when driving. Mild motion blur at the edges. It must never clip through trees or terrain.

AUDIO
Engine by load and gear, gravel and leaf sounds per wheel, suspension creaks, birds, stream, breaking glass and metal.

PROCESS
Build in this order and play each stage before continuing: driving feel on bare terrain, forest and light, damage, lanterns and map, HUD. Take screenshots while driving, compare them with the brief, and fix performance to a steady 60 fps. When I approve it, prepare a build that can be published on a web page.
~~~
