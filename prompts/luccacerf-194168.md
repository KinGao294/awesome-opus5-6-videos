# Opus 5.6 video by @luccacerf

[Original post](https://x.com/luccacerf/status/2135346529221194168)

- **Author:** [@luccacerf](https://x.com/luccacerf)
- **Followers:** 4108
- **Posted:** 2026-12-22 20:07 (北京时间)
- **Metrics:** 38 views · 2 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The ocean, rider, kite, webcam inset, knots readout and trick scoring are visible in the frames; the Preá setting, body control through BlazePose and the balance and calorie goals come from the post. The larger real-life clip of the player appears to be added in editing, and the rendering stack and exact control mapping are guesses.

## 反推 prompt

~~~text
Build a browser kitesurfing game set in Preá, Brazil, that I play with my whole body in front of a webcam. The point is to train my balance and burn calories. Use Three.js with custom shaders for the visuals and MediaPipe BlazePose for tracking, all running locally with no video leaving the browser.

Body controls:
- a short calibration first: stand in a riding stance, sideways to the camera, hands on an imaginary bar
- lean back or forward to edge the board, carve and control speed
- move the hands together to steer the kite across the wind window
- bend the knees to load the line, then really jump to take off; the rider leaves the water on my jump, within about 100 ms
- turning or tucking in the air starts rotations; landing with bent knees absorbs the impact, a stiff or unbalanced landing crashes
Smooth the landmarks, ignore low-confidence frames, and provide keyboard controls as fallback.

Scene: open emerald-green Atlantic water with rolling chop, late-afternoon sun low ahead of the rider laying a wide glitter path on the sea. Large volumetric cumulus clouds, high thin cirrus, a low sandy shoreline with palms and dunes on the left, other kites far away. The rider is shirtless in patterned board shorts, on a twin-tip board, attached by thin lines to a teal kite with an orange-yellow center panel. The kite pulls, tilts and flexes with the wind, and the body hangs from it with believable tension.

Water response: the board throws a big white spray plume when edging, leaves a wake, and splashes on landing. Droplets hit the lens after a hard landing and run off.

Camera: low third-person chase that tilts with the turns, widens at speed, then drops back and looks up during a jump so the full height is visible.

HUD, minimal bold white sans-serif: wind or board speed bottom right as "28 knots", a large live height such as "14.4 m" during a jump, and after landing one line with height, airtime, trick names and points, like "14.4 m 5.8 s Double frontroll + Wave kicker +2250". Small webcam preview at the left edge with the pose skeleton drawn over it and a "camera off" toggle. Add a session summary with jumps, best height, active minutes and an estimated calorie burn labelled as an estimate.

Audio: wind, water and line hum that rise with speed, near silence at the top of a jump. Target 60 fps on a laptop.
~~~
