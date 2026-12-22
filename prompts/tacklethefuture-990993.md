# Opus 5.6 video by @tacklethefuture

[Original post](https://x.com/tacklethefuture/status/2135242019777990993)

- **Author:** [@tacklethefuture](https://x.com/tacklethefuture)
- **Followers:** 143
- **Posted:** 2026-12-22 13:12 (北京时间)
- **Metrics:** 25 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The landscape, hill city, white tower and flight are read from the frames; the post gives Unreal Engine 5.9, two hours and "basically scratch". The clip is filmed off a screen, so fine detail is uncertain and the way of building it in the engine is a guess.

## 反推 prompt

~~~text
Build an open fantasy landscape in Unreal Engine 5.9, starting from an empty project, and let me fly over it. Do all the work through Python and editor scripting: terrain, meshes, materials, placement, sky and camera. The mood is a bright anime film background: big sky, clean color, a sense of a long journey ahead.

Composition, in layers from near to far:
- foreground: a grassy rise with round, full trees and purple wildflowers
- middle: a wide river with trees along its banks, then a patchwork of yellow and green fields split by hedges, rows of tall thin cypresses, small ponds and tiny villages with red roofs
- focus: a steep hill standing alone in the plain, covered from base to top by a walled town. Hundreds of small houses with terracotta roofs follow the slope in terraces, paths wind between them, bare gray rock shows near the summit. On top, a palace with domes and a thin tower; lower down, a large civic building with a green-blue dome and a church with a blue roof and bell tower.
- far: dark forested hills, pale blue snowy mountains and a wall of huge white cumulus clouds
- the mystery: one colossal white round tower far behind the clouds, built in many stacked rings, so tall that its top leaves the frame. Haze must make it feel dozens of kilometers away.

Light: late afternoon sun from the side. Warm yellow light on the fields, long tree shadows, large cloud shadows moving over the land, blue shade on the distant hills. Some windows in the town already glow warm yellow. Sky fades from deep blue to pale peach at the horizon.

Style: stylized, not photoreal. Simple rounded shapes, rich greens, soft gradients, little surface noise. Use Lumen, volumetric clouds and height fog, but control exposure so the clouds keep their shape.

Flight: smooth free flying with mouse and WASD, with banking and gentle inertia, a boost key and no collision traps. Start low over the river facing the hill, so that flying straight ahead brings me to the town in about 20 seconds. The town must hold up close: no floating houses, no houses cutting through each other, roofs with varied angles and sizes.

Use Nanite, instancing and procedural scattering, and keep it at 60 fps. Take screenshots from the starting point and near the town as you work, judge them for scale and composition, and fix what looks empty or toy-sized.
~~~
