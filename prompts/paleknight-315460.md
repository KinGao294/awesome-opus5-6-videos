# Opus 5.6 video by @paleknight

[Original post](https://x.com/paleknight/status/2135293517547315460)

- **Author:** [@paleknight](https://x.com/paleknight)
- **Followers:** 122
- **Posted:** 2026-12-22 16:37 (北京时间)
- **Metrics:** 92 views · 3 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The two renders and captions come from the frames; one-shot runs at max effort in Claude Code and the time and token figures come from the post. The prompt targets the Opus 5.6 version; the ray-marching approach and interaction are inferred.

## 反推 prompt

~~~text
Render a cinematic, physically motivated black hole in the browser. Use a full-screen WebGL2 or WebGPU shader that bends light rays through curved space for every pixel. Do not fake the lensing with a warped sprite or a pre-made image. No textures from disk. One shot, take as long as you need, and check your own screenshots.

What I want to see
- A perfectly black shadow in the centre with a thin, sharp photon ring just inside the bright arch.
- An accretion disk viewed a few degrees above its plane. The near side sweeps across the front of the shadow; the far side is lensed up into a tall arch over the top, and its underside appears as a smaller arc below.
- The disk is hot, turbulent plasma: many fine streaks stretched along the orbit, knots, gaps and wisps. Inner material moves faster than outer. The outer edge breaks up into ragged ember-red filaments instead of ending in a clean line.
- Colour by temperature, white-gold near the hole through amber to deep red at the rim. Relativistic beaming makes the approaching left side clearly brighter, but retain detail in it.
- Background of small sharp stars and dim blue-grey nebula dust. It must be lensed too, smearing into concentric arcs around the hole.

Camera
Begin with the whole system in frame, the disk nearly spanning the width and tilted by a small angle. Orbit extremely slowly, then ease into a close shot where the arch and the streaming disk fill the picture. The flow must stay stable, with no swimming noise, popping or visible time loop. Afterwards let me drag to orbit and scroll to zoom, with limits so I cannot enter the hole.

Finish
HDR pipeline with filmic tone mapping, restrained wide bloom, slight grain, no lens-flare gimmicks. Use enough integration steps near the photon sphere to avoid jagged rings, plus dithering against banding. Lower the resolution adaptively while moving and refine when still. No interface over the image except a tiny fading control hint.
~~~
