# Opus 5.6 video by @sin2nissi

[Original post](https://x.com/sin2nissi/status/2135355552578584830)

- **Author:** [@sin2nissi](https://x.com/sin2nissi)
- **Followers:** 451
- **Posted:** 2026-12-22 20:43 (北京时间)
- **Metrics:** 12 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The rider, snowy mountains, Japanese location labels and speed readout are from the frames; the focus on improving ski tracks and snow smoke is the author's stated change. The engine and physics details are assumptions.

## 反推 prompt

~~~text
Here is my browser snowboarding game set in the real snowy mountains around Hyōnosen (氷ノ山), Japan. The terrain, trees and rider already work. This pass is only about the snow: make the tracks (シュプール) and the snow smoke (雪煙) look real. Don't change the controls or the terrain.

Context: third-person view of a snowboarder in a yellow jacket and dark pants, riding untouched powder on open ridges and through snow-loaded cedars, with layered blue-grey ranges behind. Bright, slightly overcast winter light. A small dark badge at bottom left shows the area ("氷ノ山のあたり", or "林の中（木に注意）" with a green dot in the trees) and the speed in km/h below it.

Tracks:
- The board must actually cut into the snow. Deform the surface along the path: a rounded trench with a lower floor, soft walls and a small raised lip of pushed snow on the outside of the turn.
- Depth and width follow the riding. Flat gliding leaves a shallow wide line, a hard carve on the edge leaves a narrow deep groove, braking scrapes a broad smooth patch.
- Shade it with real normals and a cool blue shadow inside the groove, so it reads clearly on white snow even from far away.
- The line is smooth and continuous with no segments, gaps or flicker, and stays for the whole run, so I can look back and see my turns down the slope.

Snow smoke:
- Emitted from the contact edge, thrown to the outside of the turn, with an amount based on edge angle and speed. At 15-20 km/h almost nothing, above 40 a full plume.
- Two layers: heavier grains that fly in an arc and fall back, and fine powder that hangs, spreads, drifts with the wind and slowly fades.
- Soft volumetric look with light scattering through it and no visible sprites or hard edges. It may partly hide the rider in a big turn but never covers the whole screen.
- Brushing a tree drops a small shower of snow from its branches.

Camera: keep the low chase view, but let it swing wide in long turns so the curved track and the hanging plume behind the rider are both visible.

Performance: keep a steady 60 fps on an ordinary laptop. Use a deformation texture that follows the player, plus stored trail geometry for the distance. When finished, record a run with one gentle line, one hard carve on a steep face and one pass through the trees, compare it with real powder footage, and keep refining until the snow looks light and deep.
~~~
