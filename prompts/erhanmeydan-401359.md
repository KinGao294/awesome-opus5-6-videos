# Opus 5.6 video by @erhanmeydan

[Original post](https://x.com/erhanmeydan/status/2135323961487401359)

- **Author:** [@erhanmeydan](https://x.com/erhanmeydan)
- **Followers:** 23683
- **Posted:** 2026-12-22 18:37 (北京时间)
- **Metrics:** 1054 views · 7 likes · 0 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Built from what both versions share: three glass marbles and a steel ball on wood with bokeh lights. The missing camera reflection in the metal ball is the author's remark in the post, which also says the real prompt was shared separately; it was not consulted here.

## 反推 prompt

~~~text
Render a photorealistic 10-second shot of marbles rolling and colliding on a wooden table. Write everything in code, including the renderer or path-tracing shader, the physics and the materials. No external models, textures or HDRIs. 16:9, 1080p, single continuous take.

Objects, all resting on the table with correct weight:
- Three clear glass marbles, each with different twisted ribbons inside: one with red, yellow, blue and green vanes, one in deep red and amber, one in emerald and turquoise. The ribbons are real 3D surfaces within the glass, with thin white threads along their edges, plus one or two tiny air bubbles.
- One polished steel ball, slightly larger and clearly heavier.

Table: dark warm wood with fine, irregular grain, a satin varnish that gives blurry reflections stretching toward the camera, and very light wear.

Setting: a dim room in the evening. A window out of frame to the left gives cool, soft light and should be visible as a paned reflection on the glass and steel. Behind the table, a row of small warm lamps far out of focus as round golden bokeh discs of different sizes.

Optics:
- Real refraction with Fresnel reflection. The table and lights appear inverted through the glass, and the ribbons distort as a marble turns.
- Bright, slightly colored caustics on the wood beneath each glass marble, moving with it.
- The steel ball mirrors the full scene: table, window, lamps and the other marbles. It must also show the camera on its tripod, small and curved, in the correct place.
- Contact shadows that are dark and tight at the touching point.

Action: the marbles start close together. The steel ball rolls in, taps the group, and they separate in different directions. Glass is pushed away easily, steel barely changes course. Each ball rolls without slipping, so the inner ribbons turn exactly with the distance covered. One marble curves toward the camera, slows and almost stops, another bumps it lightly. Friction brings everything to rest in the last two seconds.

Camera: low, about marble height, 85 mm look, shallow depth of field, focus held on the steel ball and shifting gently to the nearest marble. Only a very slow sideways drift.

Sound: glass clicks, a duller knock from the steel, quiet rolling on wood, timed to the physics.

Take enough samples to avoid noise and flicker. Check a frame before impact, at impact and at rest for intersections, floating balls and wrong reflections.
~~~
