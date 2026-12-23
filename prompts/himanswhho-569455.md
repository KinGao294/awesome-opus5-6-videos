# Opus 5.6 video by @himanswhho

[Original post](https://x.com/himanswhho/status/2135303133924569455)

- **Author:** [@himanswhho](https://x.com/himanswhho)
- **Followers:** 760
- **Posted:** 2026-12-22 17:15 (北京时间)
- **Metrics:** 136 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character, meadow, sky and follow camera come from the frames; the post gives only a reaction to Opus 5.6 and no production details. The frames alone do not show how it was made, so the real-time WebGL build and controls are assumptions.

## 反推 prompt

~~~text
Create a real-time third-person open-world scene that looks like a modern frontier-era adventure game: a lone man walking across a sunlit grassy hill in the early morning. Run it in the browser with Three.js/WebGPU and write your own shaders for grass, sky and light.

Character: seen from behind, broad-shouldered, standing left of centre and cropped at the thighs. Worn dark brown wide-brim hat, light blue cotton work shirt with sleeves rolled to the elbow, dark Y-shaped suspenders with a small metal joint, a leather belt with pouches, dark brown trousers. Natural walk: hips and shoulders counter-rotate, arms hang loose and swing slightly, cloth creases shift. The low sun puts a warm edge on his hat and shoulder while his back stays in cool shade.

Landscape: a gently domed meadow covered by dense, individually visible blades of grass, bright yellow-green where the sun shines through, darker at the roots, with pale seed heads and small shrubs mixed in. Wind crosses it in broad waves. Beyond the hill, layered valleys with dark tree lines, a hint of a winding road, then blue mountain ridges dissolving into golden morning haze.

Sky: saturated blue, with a huge white-gold sun glow low at the left. Volumetric cumulus with grey undersides and bright edges, larger at upper right, small broken puffs elsewhere. Clouds drift slowly.

Rendering: physically based light, long soft shadows, translucent grass, aerial perspective, filmic exposure that lets the sun bloom without washing out the figure. Use instancing and level of detail so grass reaches the horizon line without visible tiling or popping.

Camera: over-the-shoulder follow at head height, slightly wide lens, moving forward at walking speed with a subtle handheld sway and a slight drift around him. Controls: WASD to walk, mouse to look, shift to jog. Add an idle autoplay that keeps him walking toward the light for a 10-second capture. No HUD, no text.
~~~
