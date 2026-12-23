# Opus 5.6 video by @SagaSeigou

[Original post](https://x.com/SagaSeigou/status/2135348065347510393)

- **Author:** [@SagaSeigou](https://x.com/SagaSeigou)
- **Followers:** 25484
- **Posted:** 2026-12-22 20:13 (北京时间)
- **Metrics:** 158 views · 0 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The wheel, the workshop, the tabs and the two mode buttons come from the frames; the flat wheel drawing as input and the five-minute build come from the post. The rolling physics details are inferred.

## 反推 prompt

~~~text
I'm attaching a flat front-view drawing of a car wheel. Turn it into an accurate 3D model, then give me a small mobile-friendly viewer where I can look at it and roll it.

Wheel model:
- Follow the drawing for the spoke layout, bolt circle, centre bore and rim outline. Multi-spoke alloy: angular Y-shaped spokes with chamfered edges and recessed pockets, five lug holes with countersunk seats around an open centre bore, and a flat outer ring with evenly spaced small bolt holes.
- Work out believable depth yourself: concave face, real spoke thickness, inner barrel visible through the windows.
- Fit a black road tyre with a rounded shoulder, circumferential grooves, short lateral sipes and faint sidewall lettering.
- Keep the geometry clean and editable, so the plain model view can show edge lines on a white background with a light floor grid.

Viewer scene: a bright garage workshop. Smooth grey concrete floor with subtle stains, white painted brick wall, red rolling tool chest, blue steel workbench with a wooden top, white drawers, pegboard with spanners, screwdrivers and pliers, a green cordless drill, red metal toolboxes and paint cans. Soft daylight from the side, contact shadows, satin metal reflections on the alloy, matte rubber on the tyre.

Two modes in a white rounded panel at the bottom, labelled in Japanese:
- デザインを見る (view the design): the wheel stands upright close to camera; drag to orbit, pinch to zoom.
- 転がす (roll it): the camera pulls back, a simple human arm reaches in from the left holding the top of the tyre, and releases it. The wheel drops, bounces slightly, rolls across the concrete, leans, curves, wobbles and settles. Rotation must match distance travelled with no sliding, and it should collide with the toolbox and bench.

Add Restart, Reset view and a "Tap for sound" toggle with rolling rubber and impact sounds. Portrait phone layout, large touch targets, smooth frame rate.
~~~
