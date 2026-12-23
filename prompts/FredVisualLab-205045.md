# Opus 5.6 video by @FredVisualLab

[Original post](https://x.com/FredVisualLab/status/2135339539812205045)

- **Author:** [@FredVisualLab](https://x.com/FredVisualLab)
- **Followers:** 0
- **Posted:** 2026-12-22 19:39 (北京时间)
- **Metrics:** 7 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The wave, surfer, cliffs, water droplets and HUD labels are taken from the frames. The post supplies Three.js, hollow barrels, three breaks, Pro Heat combos and synthesized audio; the scoring numbers beyond those shown are inferred.

## 反推 prompt

~~~text
Build a full 3D surfing game that runs in the browser with Three.js. Everything procedural, including the sound. The wave is the star: it must look and behave like a heavy, hollow reef break, not like a flat ocean with bumps.

Wave:
- A large breaking wave that travels, steepens, throws its lip and forms a rideable open barrel, peeling continuously along the reef. Model the overhanging shape directly rather than using a height field.
- Water: deep navy in the flat, glowing turquoise where sun passes through the thin face. Subsurface scattering, vertical streaks being sucked up the face, fresnel sky reflections, fine wind ripples.
- Whitewater, lip spray, mist blown out of the barrel and a foam trail from the board, all from particles that match the wave speed.

Place: tropical reef pass with steep, ridged green volcanic cliffs behind a thin white beach, bright blue sky and a few puffy clouds. Offer three breaks with different wave shape, size, light and scenery; include Teahupo'o Pass.

Surfer: athletic blond man in black, white and red boardshorts on a white-to-red shortboard with a black traction pad. Physically driven stance: leans into turns, crouches in the barrel, arms balancing, trailing hand on the face, tumbling wipeouts.

Controls: A / D to steer up and down the face, with further keys for pumping, stalling and airs. Speed comes from gravity and position on the wave. Show each hint once in a small dark pill, such as "Steer: up the face, down the face".

Modes: Pro Heat with a 2:30 timer, sets of five waves, scoring for turns, airs and time in the barrel, combo multipliers, and bronze to champion targets. Extra buttons for Cinema (H), Barrel GoPro (C), AI Pro (B, the computer surfs for you), mute and pause.

HUD: minimal, translucent dark navy panels with white type. Score, heat clock and set-wave bars at top left with a thin progress line; circular speed gauge in km/h with a Flow meter at bottom left. A large "Heat on" message at the start. Cinema mode hides everything.

Camera: low chase view behind the surfer that swings with the turn and tightens inside the barrel, side view for big moves, first-person board camera. Water droplets hit the lens, refract the scene and slide off.

Audio: Web Audio synthesis of deep wave rumble, hiss of spray, board chatter, a muffled resonant tone inside the barrel and wind that rises with speed.

Target 60 fps on a normal laptop with quality settings. Finish with a short trailer: side-on turn with a plume of spray, chase view along the face, then live gameplay with the HUD.
~~~
