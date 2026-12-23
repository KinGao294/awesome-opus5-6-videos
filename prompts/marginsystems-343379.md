# Opus 5.6 video by @marginsystems

[Original post](https://x.com/marginsystems/status/2135335677399343379)

- **Author:** [@marginsystems](https://x.com/marginsystems)
- **Followers:** 2814
- **Posted:** 2026-12-22 19:24 (北京时间)
- **Metrics:** 20 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The jumping spider, kitchen table, score, timer and jump readout come from the frames; surface climbing, the calm camera, the swatting and the free open-source release come from the post. The engine and control scheme are assumptions.

## 反推 prompt

~~~text
Build a third-person browser game where I play a tiny jumping spider hunting flies on a sunlit kitchen table. Near-photoreal macro look, running in real time in WebGL. Free, open source, no install.

Spider: a fuzzy black jumping spider with white bands on its legs, white spots on a rust-edged abdomen, short dense hair and big glossy front eyes. Eight legs are placed procedurally with inverse kinematics, each foot planting on the actual surface below it. It crouches before a leap, stretches in flight and absorbs the landing.

Set: a worn reddish-brown wooden table with visible grain. On it: a red-and-yellow apple, a grooved wooden cutting board with a crusty loaf, lemons, a floral porcelain teapot and cups, patterned plates, a shallow wooden bowl and a wicker basket. Ochre plaster wall and a window behind. Low warm sun casts long hard-edged shadows across everything.

Movement:
- the spider walks on any surface: up the apple, around the lip of a plate, under the edge of the board. Its body aligns smoothly to the surface normal
- it never clips through, jitters at edges or falls off a curved object
- hold to aim and charge, with a dotted trajectory arc; release to jump. Real ballistic motion

Prey: iridescent green flies that land, clean themselves and take off when startled. A small marker shows the current target. Catches score points, and quick consecutive catches build a multiplier.

Camera: low macro chase view with shallow depth of field. Keep it calm: heavily damped, no snapping when the surface turns, no roll sickness, never inside an object.

Danger: linger in the open and a hand or swatter comes down. Give a shadow as warning. A hit should feel awful: a heavy impact, the world drained to grey, slow motion, and the spider crumpled on the wood facing the camera, legs twitching once.

HUD: cream serif score top left with a small multiplier, a thin circular countdown at top center, and a translucent brown card bottom left headed "Landed" with gap in cm, take-off speed in m/s, angle, air time in ms and the fitted parabola equation, all from the real jump.

Test climbing on every prop, especially apple stem, plate rims and board corners, and fix any penetration before finishing.
~~~
