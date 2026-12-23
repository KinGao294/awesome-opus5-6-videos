# Opus 5.6 video by @fullstacklab_ai

[Original post](https://x.com/fullstacklab_ai/status/2135349572352495873)

- **Author:** [@fullstacklab_ai](https://x.com/fullstacklab_ai)
- **Followers:** 51
- **Posted:** 2026-12-22 20:19 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post supplies the government city data, the Blender scripts and the asset list; the route, dusk lighting, signs and on-screen credits come from the frames. Duration and render settings are guesses.

## 反推 prompt

~~~text
Build a realistic night ride through Tokyo in Blender and render it as a 15-second 16:9 video. No AI video and no bought scenes: every frame is a 3D render.

Data: download the open Project PLATEAU 3D city model (MLIT) for the Shiba and Minato area around Tokyo Tower, plus OpenStreetMap road data. Align both in one coordinate system. Write Python scripts for Blender that import the buildings, build the expressway along the real alignment, and generate traffic, the motorbike and the tower.

Shot: one continuous first-person view from a motorbike on the elevated Shuto Expressway. The tops of two round analogue gauges sit at the bottom edge, and an oval mirror on the right shows the road, a following car and lit buildings behind. Start in a right-hand bend with Tokyo Tower partly cropped at the right edge. Pass under green overhead direction signs with Japanese place names and route numbers, then let the road straighten so the full tower stands clear against the sky.

Environment: deep blue dusk just after sunset, thin cloud. Dark apartment blocks close on the left with irregular lit windows, some with blinds, some cold and some warm. Distant towers with dense small lights and red aviation lamps. Tokyo Tower as true lattice steelwork, lit orange-red with a pale observation deck, brighter toward its core.

Road: slightly damp asphalt with long, broken reflections of signs and tail lights, worn lane markings, concrete parapets with metal rails, illuminated yellow chevrons on the outside of the curve, tall lamp posts passing at a regular rhythm. A few cars ahead keep distance; one red car passes in the opposite direction.

Camera and render: rider's eye height, natural lean into the curve, small engine vibration and road bumps, wide lens. Cycles or a high-quality Eevee setup, physically plausible exposure, 180-degree motion blur stronger near the frame edges, light bloom, slight grain. Avoid neon cyberpunk colour.

Place a small credit at the lower right throughout: "City data: Project PLATEAU (MLIT) · Map data © OpenStreetMap contributors".
~~~
