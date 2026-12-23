# Opus 5.6 video by @MinLiBuilds

[Original post](https://x.com/MinLiBuilds/status/2135281145197822353)

- **Author:** [@MinLiBuilds](https://x.com/MinLiBuilds)
- **Followers:** 30716
- **Posted:** 2026-12-22 15:47 (北京时间)
- **Metrics:** 474 views · 5 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The part shapes, single-plate layout, layer count and print estimate come from the slicer and printer screens in the two videos; the space station subject comes from the post and the job name. The assembled look and joint details are inferred.

## 反推 prompt

~~~text
Design a desktop space station model that I can print on my Bambu Lab printer and assemble by hand. Write the geometry in code (CadQuery, OpenSCAD or Python with trimesh), then export print-ready STL files and one 3MF with everything arranged on a single plate.

The station, when assembled:
- A large rotating-habitat ring as the hero piece: a faceted, many-sided double-rim wheel with four truss spokes meeting at a round central hub. The hub has an open circular bore.
- Panel lines, small window slots and segmented modules around the rim, and open lattice bracing inside the spokes, so it reads as engineered hardware and not a plain wheel.
- A stepped circular hub cap or docking disc with a square keyed hole in the middle.
- Two small tapered spacecraft, layered like stepped wedges with engine blocks at the wide end.
- A flat display base shaped as a rectangle with chamfered corners, with a recessed slot that accepts the support.

Printing constraints:
- All five parts lie flat on one textured PEI plate of about 256 x 256 mm with safe gaps between them, largest face down.
- 0.2 mm layers, 0.4 mm nozzle, single color, PLA. Keep the total height near 15 mm, about 74 layers.
- Target under 7 hours and around 140 g of filament.
- No supports. Keep overhangs under 45 degrees, bridge lengths short, walls at least 1.2 mm, and raised details at least 0.4 mm.
- Keyed joints with 0.2 mm clearance per side so parts press together without glue. Chamfer the first layer to avoid elephant foot.

Before you hand it over, check that every mesh is watertight and manifold, that no parts intersect on the plate, and that nothing floats. Render the plate from above, from a low angle and from underneath, plus one view of the assembled model, look at the renders yourself, and fix anything that would fail in the slicer.

Deliver the STLs, the arranged 3MF, the source script with the main dimensions as parameters, and a short assembly note. Name the project "空间站桌面摆件" (desktop space station ornament).
~~~
