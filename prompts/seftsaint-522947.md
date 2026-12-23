# Opus 5.6 video by @seftsaint

[Original post](https://x.com/seftsaint/status/2135328633254522947)

- **Author:** [@seftsaint](https://x.com/seftsaint)
- **Followers:** 856
- **Posted:** 2026-12-22 18:56 (北京时间)
- **Metrics:** 30 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post confirms Three.js, WebGPU and a build of roughly 5-6 hours; the bike, city, HUD and camera views come from the frames. Controls and rendering techniques are inferred.

## 反推 prompt

~~~text
Build a playable night motorcycle ride through a rainy neon city with Three.js and the WebGPU renderer. It should look like a current-generation racing game and hold a steady frame rate in the browser. Generate geometry, textures, signs and sound in code.

First-person view: the camera sits behind the tank. Low in the frame, a red and white tank covered in layered stickers (skull, barcode, large numerals, Thai lettering, a lotus badge). Two gloved arms in a dark jacket with thin glowing wristbands hold the handlebars. In the middle, an angular dashboard with red segment digits shows speed, gear and a rev bar, all driven by the real simulation. The arms and bars react to steering, braking and bumps.

City: a wide straight avenue with double yellow centre lines, wet asphalt, kerbs, shopfronts and dark towers fading into mist. Vary it by district:
- quiet blocks with a few red and green tubes
- a dense strip of stacked vertical neon signs in Thai, English and Japanese-style lettering
- a covered stretch where a huge LED canopy of blue, white and orange bands streams overhead and floods the road with colour
- an open junction with a tall cylindrical tower wrapped in animated ads
Add oncoming cars, a tuk-tuk and pedestrian bridges with screens.

Light and weather: all illumination comes from signs, screens, headlights and shop windows. Wet road with stretched, broken reflections, puddles, fine rain streaks, spray from the tyres, volumetric haze, bloom kept under control, blacks kept deep.

Riding: accelerate, brake, steer with lean, gears, light collisions. As speed rises from 90 to 140 and above, widen the field of view, add radial motion blur, wind noise and slight vibration. A key switches to a low chase camera showing the rider, the red bike, the glowing rear wheel and tyre smoke.

Sound: synthesised engine tied to revs, wet tyres, rain, passing cars with Doppler. Scale resolution and reflections automatically on slower GPUs, and check for popping, flickering signs and shimmering before finishing.
~~~
