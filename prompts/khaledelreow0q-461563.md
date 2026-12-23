# Opus 5.6 video by @khaledElreow0q

[Original post](https://x.com/khaledElreow0q/status/2135255531153461563)

- **Author:** [@khaledElreow0q](https://x.com/khaledElreow0q)
- **Followers:** 14
- **Posted:** 2026-12-22 14:06 (北京时间)
- **Metrics:** 14 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The three scenes, the side-by-side layout and the Arabic captions come from the frames; the post says the Blender scenes were coded by Claude Opus 5.5, with Opus 5.6 to be tried on them next. The scripts, camera moves and video-model instructions are inferred.

## 反推 prompt

~~~text
Write Blender Python scripts that build, animate and render three vertical 9:16 car and street scenes, entirely from code with nothing modeled by hand. Each render will later be used as the motion reference for an AI video model, so geometry, timing and camera must be clean and readable.

Scene 1, the sports car: start in an empty dark studio with a grid floor. A rear-engined sports coupe assembles itself: chassis, wheels, engine and suspension first, then body panels fly in and lock into place with small sparks. Cut to the finished car, with a large rear wing, wide arches, dark multi-spoke wheels and red calipers, drifting past lit cafe windows on a wet street at night. Low side tracking camera, strong reflections on the asphalt.

Scene 2, the scooter: a rider with short dark hair and a beard, in a dark vest, rides a teal and cream retro scooter down a city street in soft daylight. Red brick buildings with fire escapes, shopfronts with awnings, overhead wires, taller blocks at the end. The camera sits low in front and moves back with the rider.

Scene 3, the gas station: a blue sports coupe with a rear wing pulls in under the bright canopy of a station called "SAHRA" on a rainy night. Rows of white ceiling panels, a green "SAHRA MART" shop, pumps, yellow bollards, a lit price sign, heavy rain and puddles reflecting everything. Slow push-in from across the forecourt.

For every scene: real-world scale, bevelled edges, physically based materials, wheels that turn at the correct speed and steer, body roll and suspension movement, one continuous camera move, 24 fps, motion blur. Provide a fast preview setting and a final setting, and separate the assets, animation, lighting and camera code so I can adjust each.

Also write a short restyling prompt for each clip: keep the exact motion, framing and layout of the reference, and only upgrade realism (surface detail, shop interiors, lived-in streets, road grime, rain).

Finally, assemble a 16:9 comparison video: Blender render on the left, AI version on the right, tool names as small labels on top, and a dark navy column with the Arabic scene number and a yellow title: "البورش", "الموتوسيكل". Both clips stay frame-synced. Arabic text must be shaped correctly and read right to left.
~~~
