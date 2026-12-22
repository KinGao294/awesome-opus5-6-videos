# Opus 5.6 video by @LaytonZhux

[Original post](https://x.com/LaytonZhux/status/2135248182065914269)

- **Author:** [@LaytonZhux](https://x.com/LaytonZhux)
- **Followers:** 3
- **Posted:** 2026-12-22 13:36 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The car, circuit, tunnel, sponsor boards and HUD values are read from the frames; the single HTML file, the P4 to P1 in 24 seconds, and the scripted replay captured frame by frame with added sound come from the post.

## 反推 prompt

~~~text
Build an F1-style night race in pouring rain as one HTML file. No Unity, no Unreal, no external assets. It runs in the browser and plays a scripted 24-second replay in which my car goes from P4 to P1.

My car: a bright red open-wheel racer seen from a low chase camera right behind it. Big rear wing with "VOLT" in white italic letters, halo with a black and white stripe, fat wet tires with visible grooves, exposed suspension, diffuser and a blinking red rain light. The body has clear lacquer with moving reflections of the lights and running drops.

Track: a street circuit in a neon-lit Asian-style metropolis.
- start straight between huge grandstands with a colorful crowd, floodlight masts, a turquoise light line along the roofs
- red and white curbs, barriers full of invented sponsors: RAINLINE, ORBITAL 9, HOTEL LUMEN, TIDE & CO, ZEPHR
- skyscrapers with lit windows, vertical neon signs, an overpass
- a long tunnel with ribbed walls and golden strip lights, where the rain stops and the color of the whole image turns amber
- back out into cold white light for the finish straight

Rain is the real subject. The asphalt is black and mirror-like, with stretched reflections of every lamp, puddles, and darker dry lines. Cars ahead vanish in a wall of spray with their red lights glowing through it. Tires throw up rooster tails, rain streaks are lit by the floodlights, drops hit the lens and are pulled sideways by the airflow.

The race: P4 on the first straight at about 260 km/h, a pass in the braking zone, P3 in the tunnel behind two cars, P2 in the wet corner at around 170 with a small slide that is caught, then side by side with a white car on the last straight and past it at close to 300. Overtakes must look won by line and late braking, not by ghosting through cars. The opponents move, defend and have weight.

HUD, minimal broadcast look: top left a slanted dark tag with a red edge, "P4 /20", flipping on every pass. Bottom right the speed in large italic numbers, KM/H, the gear and a rev bar turning yellow. Values follow the actual car.

Camera: slight shake, wider field of view with speed, lean in corners, motion blur on the sides only.

Add a deterministic mode with a fixed time step so I can capture the replay frame by frame at 60 fps, and expose light, spray and exposure settings for tuning. Synthesize engine, shifts, rain and the tunnel echo.
~~~
