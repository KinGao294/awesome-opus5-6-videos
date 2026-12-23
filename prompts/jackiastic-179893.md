# Opus 5.6 video by @Jackiastic

[Original post](https://x.com/Jackiastic/status/2135307232527179893)

- **Author:** [@Jackiastic](https://x.com/Jackiastic)
- **Followers:** 126
- **Posted:** 2026-12-22 17:31 (北京时间)
- **Metrics:** 49 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The surfer, wave, sunset, HUD and Chinese shark warning come from the frames. The post says this version was made with ChatGPT Astra 6.3 as a rematch against an Opus 5.6 one, with no game engine; the controls and scoring are inferred.

## 反推 prompt

~~~text
Build an original big-wave surfing game that runs in one browser page. No game engine and no downloaded models: raw WebGL, custom shaders and your own math for waves, board physics and camera. Give it its own name and course.

SCENE
Open ocean at sunset beside a steep volcanic coast. Ridged green mountains catch gold light on the right, a low sun burns through layered clouds and mist sits on the horizon. The water is deep teal, darker in the troughs, glowing translucent green where the sun passes through a rising face. A broken gold reflection leads toward the sun.

WAVES
Combine long swells with one giant traveling wave that builds, steepens, throws a white lip and collapses into foam. Its face should tower several times the surfer's height. Add fine ripples streaming up the face, foam trails that stretch with the flow, and spray blown back from the crest. The surface used for rendering must be the same function used for physics.

SURFER
A small figure in a dark wetsuit on a white board with a red-orange rail. Knees bent, arms out for balance, leaning into turns. The board follows the local slope, carves a wake, throws a fan of spray on hard turns and can launch from the lip.

PLAY
- Left and right to carve, up to pump for speed, down to stall, space to jump.
- Gravity down the face gives speed; climbing costs it.
- Shark fins cross the path. Show a dark banner at top center with an orange fin, distance and direction, for example "Shark crossing 40 m, go left", in Chinese and English.
- Wiping out resets quickly to the last safe swell.

HUD
Minimal. Large white italic speed number at lower left with KM/H, below it the current zone (open water, wave face, airborne), height in meters and a thin orange bar. Four small round buttons at upper right: photo, sound, fullscreen, pause.

CAMERA
Third-person, low and close behind the board. It rolls slightly with turns, drops lower as speed rises, and swings wide to show the whole wave during jumps. Never let it go under the water. Target 60 fps on a laptop and scale wave detail down before dropping frames. Record 20 seconds: open water, climb, airborne, landing, shark dodge.
~~~
