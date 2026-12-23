# Opus 5.6 video by @JewerlyYu

[Original post](https://x.com/JewerlyYu/status/2135351260727713839)

- **Author:** [@JewerlyYu](https://x.com/JewerlyYu)
- **Followers:** 9
- **Posted:** 2026-12-22 20:26 (北京时间)
- **Metrics:** 28 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says three-view images were given to Opus 5.6, which operated Blender and finished in about ten minutes; the ring design, UI, stage captions and stone count come from the frames. Exact tolerances and render settings are my additions.

## 反推 prompt

~~~text
Model this ring in Blender from the attached reference images (five views plus one annotated drawing), working through Python in the open Blender window. The result must be ready for production: every gemstone and metal part is a separate, correctly named object. Units are millimeters.

Design: a floral bow cocktail ring.
- Center stone: a large, bright teal-blue cushion-cut gem with full, accurate faceting, set high.
- Setting: an oval base with a pierced gallery, a collar connecting it to the band, and paired claws at the corners.
- Around it: looped ribbon petals in white metal, folded like a bow, layered at different heights. Some are plain polished metal, others carry pavé stones along their edges.
- Band: smooth and comfortable inside, with textured shoulders covered in rows of small beads or stones. A small engraved hallmark inside.
- 68 small round accent diamonds, each with its own cut seat and beads. Actually cut the seats into the metal; don't just press the stones into the surface.

Work in this order and keep each stage in its own collection: references, center stone, basket and band, accent stones.
1. Study the images. Place them in the scene as reference planes and work out the proportions.
2. Build the band.
3. Build the setting: base, double claws, collar.
4. Build the ribbon petals and check their silhouette against every view.
5. Place the accent stones and cut each seat.
6. Check for intersecting stones, thin walls, open edges and claws that don't touch the gem. Fix them, then compare with the references again.

Record the process as a 16:9 video of about 40 seconds. Show the real Blender interface: viewport on the left, reference image, outliner and running script on the right, with the ring growing step by step and slowly turning. Add a large white Chinese stage title at lower left with a short teal line under it: 「看图 — 5 张视图 + 1 张标注图」, 「镶口 — 底托·双爪·环领」, 「配钻 — 68 颗逐粒开镶口」.

Finish with rendered beauty shots in Cycles on a near-black background: an extreme macro gliding over the center stone, with crisp facets, deep teal refraction, rainbow dispersion, bright polished metal and sparkling pavé. Slow camera, shallow focus, small moving lights so the stones flash.
~~~
