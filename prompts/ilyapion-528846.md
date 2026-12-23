# Opus 5.6 video by @IlyaPion

[Original post](https://x.com/IlyaPion/status/2135309511665528846)

- **Author:** [@IlyaPion](https://x.com/IlyaPion)
- **Followers:** 1915
- **Posted:** 2026-12-22 17:40 (北京时间)
- **Metrics:** 200 views · 7 likes · 3 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The vehicle, forest, HUD and lantern goal come from the frames, as does the visible request about the orbit camera; the 45-minute build using the KRAKEN "ASHEN" release comes from the post. How ASHEN was wired in is not shown, so it is left as a supplied dependency.

## 反推 prompt

~~~text
Build a relaxed off-road driving game that runs in the browser. The player drives a boxy 4x4 through an autumn forest at golden hour and lights seven lanterns hidden along the trails. Use the ASHEN package I've put in the project; read its docs first and use it for rendering wherever it fits.

Vehicle: a dark, mud-dusted, square-shouldered off-roader. Flat roof with rails, rear-mounted spare wheel, glass you can see the cabin through, small red tail lights, European plate "NE AT 470". Real suspension feel: independent wheel travel, body roll, weight shifting on slopes, tires slipping on leaves. Automatic gears shown as D1, D2, D3.

World: winding dirt tracks with wheel ruts covered in copper leaves, ferns and moss, tall pines and thick old trunks, a creek crossing the map. Low sun comes through the canopy as hazy shafts, with dappled shadows sliding over the car. The image should have a soft painterly quality, as if brushed in warm oils, while the road stays easy to read.

Goal: lanterns stand beside the trail. Driving up to one lights it with a warm glow and shows a white pill, "Lantern 2 of 7". The counter at top center updates: "2 of 7 lanterns lit". Lighting the seventh ends the run with a calm overview shot.

HUD, dark translucent rounded panels with clean white sans type:
- bottom left: minimap with contour lines, white trails, blue river, heading arrow, and "Next lantern 170 m"
- bottom right: large speed in km/h with a thin bar, gear, a top-down car diagram for damage, and toggle buttons for Front, Centre and Rear diff locks
- top right: photo mode, camera and pause buttons

Camera: a chase camera behind and slightly above, looking down over the roof so the trail ahead stays visible. Dragging the mouse orbits around the car, and it eases back behind when the player drives on. No clipping through trees or terrain.

Controls: WASD or arrows, space for handbrake, keys for the diff locks, R to reset. Add engine, leaf crunch and forest sounds. Keep it smooth on a laptop, make the layout adapt to a narrower window, and prepare a static build I can publish under a /fun path on my site.
~~~
