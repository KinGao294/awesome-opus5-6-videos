# Opus 5.6 video by @gabozscales

[Original post](https://x.com/gabozscales/status/2135339781877858398)

- **Author:** [@gabozscales](https://x.com/gabozscales)
- **Followers:** 12
- **Posted:** 2026-12-22 19:40 (北京时间)
- **Metrics:** 15 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The road, cars, lighting and lens droplets come from the frames; Three.js, the single prompt and the lack of AI video or Blender come from the post. Car behaviour between frames and the shot timing are inferred.

## 反推 prompt

~~~text
Create a photorealistic night street-racing film in Three.js: two late-80s/90s Japanese sports coupes running down a wet mountain pass. Everything is procedural geometry, materials and shaders. No AI video, no Blender, no imported models. 16:9, autoplay, roughly 20 to 30 seconds.

Cars:
- A white boxy coupe with rectangular headlights, amber fog lamps below, a front number plate and silver trim.
- A darker, lower rival in deep blue-black that is mostly read through its headlights, reflections and red tail glow.
Model believable panel gaps, glass, wheels, arches and lamp housings. The bodies need suspension travel, roll into corners, steering angle and a little rear slip.

Road: a narrow two-lane touge with worn asphalt, an orange centre line, white edge lines, corrugated steel guardrails on round posts, a ribbed concrete retaining wall on the uphill side, and tall dark conifers disappearing into black. Sparse sodium streetlights leave isolated warm pools.

Wet surface is the most important part. Use a roughness map with real puddles, smooth in the hollows and grainy on raised aggregate, so headlight reflections stretch into long broken vertical streaks. Puddles mirror the lamps clearly; the asphalt between them only glitters. Add fine rain, tyre spray and mist lit by the beams.

Lighting: almost all of it comes from the headlights. Bright, slightly blown-out cool-white cores with volumetric cones, controlled bloom, and warm amber from the streetlights. Let the forest fall to near black. ACES tone mapping, fine grain.

Camera: ground-level trackside long lens, handheld, with water droplets resting on the front element and refracting the scene.
1. Head-on down the straight as both cars approach side by side, the white car stepping out to overtake.
2. A sweeping bend by the concrete wall, headlights raking across the wet surface.
3. Very low and close: the white car fills the right of the frame and its light floods the road.
4. Camera tucked beside a guardrail, the rail large and out of focus in the foreground, both pairs of lights small in the distance and coming fast.

Cut on the light flares. Use shallow depth of field and natural motion blur. No HUD, no titles. If performance drops, reduce tree detail before the road reflections.
~~~
