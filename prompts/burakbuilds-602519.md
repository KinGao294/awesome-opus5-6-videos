# Opus 5.6 video by @burakbuilds

[Original post](https://x.com/burakbuilds/status/2135349154809602519)

- **Author:** [@burakbuilds](https://x.com/burakbuilds)
- **Followers:** 61
- **Posted:** 2026-12-22 20:18 (北京时间)
- **Metrics:** 21 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The controls, visuals and three-model comparison come from the frames; "two black holes spiral in, collide and bend the starlight around them", all code and no image assets come from the post. The control details follow what all three versions share.

## 反推 prompt

~~~text
Build an interactive real-time simulation of a black hole merger in a single HTML file: two black holes spiral in, collide, and bend the starlight around them. All code, WebGL shaders, no image assets.

Physics and look:
- Ray-march light through the combined gravity of both holes, so the star field, the discs and each hole's view of the other are truly distorted. Show a pure black shadow, a thin bright photon ring, Einstein-ring arcs, and the far side of each disc lifted over the top.
- Different sizes. The larger has a blue-white disc, the smaller an ember-orange one, with Doppler brightening on the side moving toward us. Discs are streaky, turbulent plasma, not smooth gradients.
- As they approach, tidal forces pull gas into a glowing bridge between them and long spiral arms outside.
- Background: dense procedural stars with varied colour and size, faint blue and rust nebula clouds.

Timeline:
1. Inspiral: wide slow orbits that shrink and speed up, following a believable chirp.
2. Merger: the shadows stretch toward each other and join. A brief bright flash, never a full whiteout, and ripples of distortion spread through the stars.
3. Ringdown: one larger hole wobbles, its ring vibrating and settling, while the leftover gas falls into a single hot disc, orange on one side and blue-white on the other.
4. Hold on the calm remnant until restarted.

Interface: minimal dark translucent pill at the bottom centre with a Time Scale slider, live value such as 1.00x, and a Restart button. The slider must change speed smoothly without jumps, including during the merger, and Restart must reset everything cleanly. Drag to orbit, scroll to zoom. A small phase label (Inspiral, Merger, Ringdown) is welcome.

Slow drifting camera slightly above the orbital plane, both holes always framed, easing in after the collision. HDR tone mapping with controlled bloom, deep blacks, no banding or flicker. Adapt render resolution to hold 60fps on a laptop.
~~~
