# Opus 5.6 video by @philippsieben

[Original post](https://x.com/philippsieben/status/2135348762373443853)

- **Author:** [@philippsieben](https://x.com/philippsieben)
- **Followers:** 1504
- **Posted:** 2026-12-22 20:16 (北京时间)
- **Metrics:** 248 views · 5 likes · 0 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The explainer layout, model comparisons and tool captions (TRELLIS.2, VecShape, Comfy Tatami) come from the frames; the RPG, local GPU generation and "a house was fine, a face wasn't" come from the post. The frames show asset stages rather than gameplay, so the RPG part is inferred.

## 反推 prompt

~~~text
Build a small third-person fantasy RPG, using 3D models generated locally on my GPU instead of modelling everything in code. Then make a short explainer video of how the assets were made.

Asset pipeline:
- First try the timber-framed cottage purely in code and compare it with the reference. Keep code for simple architecture if it holds up.
- For organic or detailed assets, make a reference image, then run it through local generators: TRELLIS.2 for props and buildings, VecShape for a rough character shape, and Comfy Tatami for stone relief surfaces.
- Clean each result: fix holes, reduce polygons, unwrap, bake textures, set scale and pivot, add collision. Rig the characters and check faces up close.

Key assets: a cosy blacksmith's cottage with a mossy slate roof, crooked stone chimney, weather vane, dormer, cream plaster with dark beams, green shutters, arched door, porch with anvil and firewood box; a young hero with tousled chin-length hair and a calm face; a rounded cobblestone ground tile in warm grey and ochre with real depth.

Game: a village square to explore, WASD and mouse camera, talk to villagers, accept one quest, simple sword combat, inventory, health and experience. Warm late-day light, consistent painted-realistic materials.

Explainer video, 16:9, about 40 seconds: plain warm grey-green background, bold dark rounded sans headings, small grey captions naming the tool, one thin rust-orange line as the wipe.
- "Can Claude model it with code?" with code version and reference side by side
- "3D shape": the cottage as untextured grey clay on a slow turntable, then the orange line sweeps across and reveals colour
- "Rough shape": the hero's grey bust turning, followed by the refined face
- "Stone relief": the flat stone image rising into a thick cobbled slab
- finish on real gameplay with all assets together

Slow rotations, soft contact shadows, one idea per shot.
~~~
