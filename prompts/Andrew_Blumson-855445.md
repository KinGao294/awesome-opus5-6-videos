# Opus 5.6 video by @Andrew_Blumson

[Original post](https://x.com/Andrew_Blumson/status/2135356924937855445)

- **Author:** [@Andrew_Blumson](https://x.com/Andrew_Blumson)
- **Followers:** 965
- **Posted:** 2026-12-22 20:48 (北京时间)
- **Metrics:** 10 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. HUD, circuit, weather and cars are taken from the frames; the one-shot run on Spawn, "100% procedural, no assets (other than speech)" and the overnight build come from the post. Names on the leaderboard are as displayed on screen.

## 反推 prompt

~~~text
Build a complete open-wheel racing game that runs in the browser on Spawn. Everything is procedural: cars, track, crowd, sky, textures, engine sound and music are generated in code. The only external asset allowed is recorded speech for the race engineer. Aim for a polished console-quality racer rather than a prototype.

Race: 10 cars, 3 laps on a fictional coastal circuit called "Maravento". Start on the grid under a gantry with five red lights and the circuit name. Long start straight between a packed grandstand and a pit building with timber-lit garages and sponsor boards, then fast sweepers through umbrella pines, a section beside a big stone viaduct, dry-grass verges, guardrails, marshal lights and distant hills.

Atmosphere: just after a storm at sunset. The track is soaked and mirrors everything: a low orange sun down the main straight, floodlights, purple and pink clouds. As the lap goes on, the sky changes direction by direction, from fiery sunset to slate storm clouds with a double rainbow. Cars throw rooster tails of spray, puddles are deeper off the racing line.

Player car: orange-red with dark flowing tiger-like stripes, exposed suspension, big rear tires, blinking red rain light. Rivals have different liveries (teal, magenta, white-red) and real racing behavior: slipstream, defend, make small mistakes, avoid contact.

HUD, sharp italic racing typography in white, teal and orange-red:
- top left: position "1/10", lap "1/3", live leaderboard with three-letter codes and gaps, player row highlighted
- top center: track elevation profile split into sectors that fills as you progress, with sector time popups
- top right: lap time and record
- bottom left: outline minimap with a player arrow
- bottom right: circular tachometer with teal ticks and a red zone, large speed in KM/H, gear box, and small labels when AUTO BRAKE or STEER ASSIST is active
- start screen hint: W gas, S brake, A/D steer, C view, H assist

Driving: weighty and grippy with believable braking distances, seven gears and a top speed around 310 km/h, wet-weather slides you can catch. Optional assists for beginners. C switches between a low chase camera and a nose camera, where the red bodywork fills the bottom of the frame. Add camera shake, speed-dependent field of view and radial motion blur at high speed.

Performance target 60 fps on a laptop. Play several full laps yourself, check that AI cars finish, positions count correctly and no car leaves the world, and keep improving until it holds together.
~~~
