# Opus 5.6 video by @the1personorg

[Original post](https://x.com/the1personorg/status/2135266737373540544)

- **Author:** [@the1personorg](https://x.com/the1personorg)
- **Followers:** 27
- **Posted:** 2026-12-22 14:50 (北京时间)
- **Metrics:** 214 views · 2 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The pancakes, syrup flow, blueberries and bokeh come from the frames; the use of only code and Blender, with no video model, comes from the post. The fluid method, render engine and duration are guesses.

## 反推 prompt

~~~text
Create a photorealistic food commercial shot of maple syrup being poured over pancakes. Do it entirely in Blender through Python: no video model, stock footage or downloaded assets. 16:9, about 8 seconds, one locked shot.

Scene:
- Four thick, fluffy pancakes stacked slightly unevenly on a wide white glazed plate. Golden-brown tops, paler sides with tiny pores and brown speckles, soft rounded edges, and a slightly different shape for each one
- A square pat of pale yellow butter on top, just behind the centre, with a few blueberries next to it
- Two blueberries on the left of the plate and three on the right, dark blue with a dusty bloom and small star-shaped crowns
- A warm wooden table, and a dark brown background filled with large, round, out-of-focus lights in cream and amber

The syrup is the star:
1. A thin, steady stream falls from above the frame and lands left of the butter, forming a small glossy mound
2. It spreads into a thick, rounded pool across the top pancake and flows around the butter
3. It reaches the front left edge, hesitates, then spills over in heavy sheets and drips, following each layer and pooling briefly in the gaps
4. It runs down to the plate and grows into a wide, shiny puddle, while the stream keeps pouring

Simulate it as a real viscous liquid with high enough resolution for a smooth, connected surface. It must cling to the pancakes, move slowly and never look like jelly, plastic or separate blobs. The stream should wobble slightly and coil a little where it lands. No syrup passing through the food, and no flicker in the mesh.

Materials: clear amber syrup with real refraction and absorption, light orange where thin and deep red-brown where thick, with crisp highlights. Subsurface scattering in the pancakes and butter; syrup-covered areas look darker and wet.

Camera and light: low, close, near eye level with the stack, long lens, shallow depth of field, focus on the front of the pancakes. Warm key light from the back side so the syrup glows, soft fill from the front. Render in Cycles with clean denoising and natural motion blur. No text. Render test frames at the start, first spill and final puddle, and fix problems before the full render.
~~~
