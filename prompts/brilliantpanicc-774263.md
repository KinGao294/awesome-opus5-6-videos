# Opus 5.6 video by @brilliantpanicc

[Original post](https://x.com/brilliantpanicc/status/2135323044352774263)

- **Author:** [@brilliantpanicc](https://x.com/brilliantpanicc)
- **Followers:** 2309
- **Posted:** 2026-12-22 18:34 (北京时间)
- **Metrics:** 96 views · 2 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. HUD, streets, cars and dispatch lines come from the frames, as do the one-HTML-file, three.js and demo-mode details; the single prompt, 37 minutes and $9.87 are also in the post. The video says the real prompt is in a reply, which was not consulted here.

## 反推 prompt

~~~text
Build a playable GTA-style police chase in one HTML file with three.js. No image files, no 3D models, no game engine: generate every mesh, texture and sound in code. It should look like a modern console game the moment it loads.

City: a sunny coastal downtown just before evening. Palm Boulevard runs dead straight between palms, pavements, shop fronts with colored awnings, a park, brick apartment blocks and glass towers. Several districts with their own feel, such as Palm Heights, Midtown and the Cannery District, connected by a street grid with working traffic lights, street lamps, crossings, signs, parked cars, vans and civilian traffic. Slightly wet asphalt that reflects lights.

Player car: "Vulcan GT", an orange muscle coupe with black stripes, a rear wing and readable plates. Arcade handling with weight: it squats, dives, drifts on the handbrake, smokes its tires, clips things and keeps going.

Police: black and white cruisers with red and blue lightbars that really light the road, buildings and other cars. They follow, pull alongside, ram, box in and set roadblocks. A helicopter joins at high wanted levels. More stars bring more and bolder units; breaking line of sight cools things down.

Demo mode: the car drives itself through a good-looking chase until the player presses an arrow key, then hands over control instantly. Show "DEMO MODE / PRESS ANY ARROW KEY TO DRIVE" in the upper left.

HUD: five wanted stars, green cash total and clock in the upper right; rotating minimap with route line, blue and red police dots and health bars in the lower left; round speedometer with km/h and gear in the lower right, with car name, district and street name. Subtitles at the bottom in a condensed font: "Three stars and a trunk full of cash. Lose the cops." "DISPATCH: Roadblock is set on Palm Boulevard." Dispatch lines must use the real street name.

Camera: low chase view behind the car that widens and shakes with speed, looks into drifts, and lets cruisers slide past close to the lens. Motion blur, bloom on the lightbars, haze with distance, warm grade.

Audio with Web Audio: engine by rpm, sirens with distance and pitch, tire squeal, impacts, radio crackle.

Escalate from three stars to five within the first 30 seconds of the demo. You cannot see the game run, so reason carefully: check collision edge cases, cars stuck on corners, camera inside buildings, missing resize handling and any console error. Give me the finished file.
~~~
