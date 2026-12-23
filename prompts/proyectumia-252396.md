# Opus 5.6 video by @ProyectumIA

[Original post](https://x.com/ProyectumIA/status/2135306431100252396)

- **Author:** [@ProyectumIA](https://x.com/ProyectumIA)
- **Followers:** 0
- **Posted:** 2026-12-22 17:28 (北京时间)
- **Metrics:** 1 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The rainy street, Spanish signs, tram, shopkeeper and the signs turning into "IA" are from the frames; C++ rendering on a 2016 laptop is from the post. The closing line is only partly legible, and the story reading is an inference.

## 反推 prompt

~~~text
Write a C++ renderer and use it to produce a short cinematic 3D film, about 20 seconds, 16:9. All geometry, materials and animation are generated in code. It must render offline on a 2016 laptop with no modern GPU, so choose techniques accordingly and render frame by frame to ffmpeg.

Story: a small shop owner watches AI arrive in the neighbourhood and has to decide whether to get on board.

Set: a narrow city street at night in heavy rain, one-point perspective, camera low over a zebra crossing. Old apartment blocks with air conditioners and a few lit windows recede into teal fog. Tram wires cross overhead. Shops line both sides with red-striped awnings, warm interiors, crates, strings of round lamps, parked bicycles. Neon signs in Spanish: CAFÉ, PAN and BAR on the street, a vertical ABIERTO and a shop named MI TIENDA at right. A traffic light glows red.

The figure stands with back to camera on the crossing, right of centre: short dark hair, white rolled-sleeve shirt, braces, dark apron.

Action:
1. Still street, warm amber and red neon against teal haze. A tram headlight appears far away.
2. The light turns green. A blue and cream vintage tram labelled "IA" with the destination "IA FUTURO" sweeps past, lit from inside, headlight flaring. The figure raises an arm to hail it. It does not stop.
3. The tram is gone and the light is red again. One by one the signs flicker and change to teal "IA", the café becoming "CAFÉ + IA", until the whole street glows teal. Only MI TIENDA and ABIERTO keep their old warm light.
4. The figure lowers the arm and stands still. The scene dims, and a closing question in Spanish about being left behind, along the lines of "¿Y si te quedas atrás?", fades in over the wet road.

Rendering priorities: the wet asphalt is the star. Neon reflections stretch vertically, break up in puddles and ripple with raindrops, and must change colour with the signs. Add visible rain streaks lit by lamps, depth fog, bloom around neon, soft shadows and motion blur on the tram.

Camera: locked with an almost imperceptible push forward. Let light changes carry the drama. Rain ambience, tram bell and rail rumble, then near silence at the end.
~~~
