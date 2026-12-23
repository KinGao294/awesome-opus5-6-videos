# Opus 5.6 video by @bala_xiaozhang

[Original post](https://x.com/bala_xiaozhang/status/2135273473404706844)

- **Author:** [@bala_xiaozhang](https://x.com/bala_xiaozhang)
- **Followers:** 285
- **Posted:** 2026-12-22 15:17 (北京时间)
- **Metrics:** 19 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video runs GPT-6.3 Astra Max and Claude Opus 5.6 Max side by side on one eruption prompt; this is reconstructed from what both panels share. Run times and the "turned into a nuclear blast" complaint come from the post, and the notes on plume shape respond to that.

## 反推 prompt

~~~text
Create a realistic volcanic eruption in Three.js, single HTML file, everything procedural with custom shaders. One fixed cinematic camera facing the cone, slow push-in. The full cycle lasts about 30 seconds and then loops.

Volcano: a steep dark cone filling the lower half of the frame, with deep radial gullies, rough hardened lava texture and a broken crater rim. Layered misty mountain ridges behind it, dusk sky going from deep blue to a thin band of pink and violet at the horizon, a few torn clouds.

Phases:
1. Dormant. Faint red glow inside the crater, a thin wisp of steam.
2. Build-up. Cracks near the rim brighten, small stones jump, the glow starts to light the smoke from below.
3. Eruption. Fountains of lava and thousands of sparks shoot up and fall back in arcs. Larger bombs trail smoke and break on the slopes. A dark ash column climbs, red-lit at the base and charcoal grey above.
4. Lava flows. Bright streams spill over the rim and follow the gullies downhill, yellow-white at the source, orange along the way, dark red with a cooling crust at the ends. They branch and speed up on steep sections.
5. Decline. The fountain dies, the ash turns pale grey and drifts, flows dim to thin red lines, steam rises from the crater.

Smoke is the hardest part. Use raymarched volume or dense soft particles with real self-shadowing and curling turbulence. The column rises continuously, widens gradually and leans with the wind. It must not form a mushroom cap or detach into a ball, and must not read as an explosion.

Lighting: lava is a real light source on rock, smoke and falling ash, flickering with eruption strength. Bloom only on the hottest areas so the lava keeps its texture. Sparks are thin motion-blurred streaks of varied size, not round dots, and must not cover the cone.

Changes between phases should be gradual, driven by one intensity curve that controls every system together. Target 60 fps on a normal laptop.
~~~
