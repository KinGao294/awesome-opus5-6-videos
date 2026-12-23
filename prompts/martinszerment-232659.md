# Opus 5.6 video by @MartinSzerment

[Original post](https://x.com/MartinSzerment/status/2135281052197232659)

- **Author:** [@MartinSzerment](https://x.com/MartinSzerment)
- **Followers:** 1092
- **Posted:** 2026-12-22 15:47 (北京时间)
- **Metrics:** 59 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Cars 17 and 62, sponsors, camera angles and the timing panel come from the frames; the single HTML file, computed racing line, 292 and 100 km/h speeds, scripted duel and 0.004-second finish come from the post.

## 反推 prompt

~~~text
Create the final lap of a night race in the rain as one HTML file that renders live in the browser. It should look like a premium TV broadcast, but everything is computed: no video, no external models, textures or libraries fetched at run time other than the 3D library embedded in the file.

Simulation first:
- Define the circuit as a closed spline with width, camber, kerbs and elevation: a long main straight, fast sweeps through forest, one tight hairpin.
- Compute the racing line by minimizing curvature within the track limits.
- Compute the speed profile for every metre from wet grip, downforce, drag, engine power and braking, using a forward and a backward pass. It should give roughly 290 km/h at the end of the straight and about 100 km/h in the hairpin.
- Do not keyframe the lap. Steering, pitch, roll, wheel speed, brake glow and spray all follow from the simulation. Only the duel is scripted: when each car attacks, which line it chooses, where the lead changes, and a photo finish of 0.004 seconds.

Cars: number 17 ISKRA, orange-red, against number 62 BOREAL, dark navy with teal-green. Slim open-wheel racers with halo, layered wings, blue or green tire markings, white front lights and red rear rain lights. Brake discs glow orange behind the rims.

Setting: floodlit track cut through black pine forest, wet asphalt like dark glass, red and white kerbs, bright fictional sponsor boards (ISKRA RACING, BOREAL, OLDRA), a grandstand full of colorful spectators, a checkered finish line.

Rain and spray: lamps and cars reflected as long vertical streaks, fine rain in the light cones, fans of droplets from the tires, thick mist trailing behind, tinted red by the tail light. Water beads crawl over the lens and refract the picture.

Direction, about 60 seconds:
1. Telephoto, head-on and very low: 17 leads out of a white cloud, big soft bokeh lamps above.
2. Onboard on 62 looking back over the "BOREAL" rear wing and its tires, with 17 closing in through pink mist.
3. Low corner exit: 62 ahead, wide mirrored road, round out-of-focus lights.
4. Hairpin braking duel and a switchback.
5. Side view at the line, both noses almost level.
6. Slow-motion replay of the finish, frozen at the exact moment, so the winner can be seen: 17 by +0.004.

HUD: a small black panel at bottom left with "FINAL LAP" or "REPLAY", current speed in km/h, and two rows with position, color stripe, number, name and live gap. All values come from the simulation.

Shallow depth of field, shutter-based motion blur, restrained bloom, dark neutral grade so only the cars, kerbs and boards carry color. Synthesized engine, rain and crowd audio. Add replay and pause controls after the film ends.
~~~
