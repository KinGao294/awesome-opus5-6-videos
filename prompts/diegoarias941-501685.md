# Opus 5.6 video by @diegoarias941

[Original post](https://x.com/diegoarias941/status/2135266721988501685)

- **Author:** [@diegoarias941](https://x.com/diegoarias941)
- **Followers:** 275
- **Posted:** 2026-12-22 14:50 (北京时间)
- **Metrics:** 306 views · 5 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The VFX Studio interface, Crossfire preset, fog cloud, bolt colours and parameter values come from the frames; the Star Wars inspiration comes from the post. The shader file name shown ends in .wgsl, which suggests WebGPU, but how the author asked for it is unknown.

## 反推 prompt

~~~text
Build "Crossfire", a real-time volumetric battle effect inspired by Star Wars blaster fights, inside a browser-based VFX editor called VFX Studio. WebGPU with WGSL shaders.

The effect: a heavy bank of dark blue-grey smoke sits on a faintly reflective checkered floor in a black void. Two unseen sides shoot at each other inside it. You never see the shooters, only glowing bolts and the light they throw into the smoke.
- Ray-marched smoke with large billows, fine wisps at the edges, slow wind and proper self-shadowing
- Red bolts from the left and blue bolts from the right, short straight streaks with a hot pale core, fired in bursts of about three
- Every bolt lights the smoke around it as it travels, so colour spreads, mixes to magenta where both meet and dies away quickly
- Impacts flash orange-gold deep inside the cloud and throw a few sparks
- An 18-second timeline: smoke gathers by 2 s, the sides fight until about 15 s, then the cloud clears and is gone

The editor, dark, compact and professional:
- Left: a layer graph with small live thumbnails, wired from noise and fog into battle lines, red side, blue side, sparks, floor light and final composite
- Centre: the viewport with fps, resolution, quality and fit controls; drag to orbit
- Right: an inspector for the selected layer. For "Blue side": Shooters, Brightness, Thickness, Delay, Speed, Bolt colour, Core colour, Bolt speed 17, Bolt length 1.1, Hold fire 0.7, Rounds 3, plus what it reads from and its shader name
- Bottom: a timeline with play controls, a time readout, phase markers and rows for Wind, Fog cloud, Billows, Wisps, Battle lines, Red side and so on, each with visibility toggles
- Presets, undo/redo and saved state

Every control must change the running effect at once, without a restart. In particular, opening the Bolt colour picker and dragging from blue to bright green should immediately turn the bolts and all the light they cast in the smoke green.

Record a 16:9 demo: let the red and blue fight play, orbit slowly, open the colour picker, change blue to green, let the green-lit cloud play, then orbit again. Target 120 fps at the shown viewport size. Bloom should be controlled, so bolt cores stay crisp and the smoke keeps its detail.
~~~
