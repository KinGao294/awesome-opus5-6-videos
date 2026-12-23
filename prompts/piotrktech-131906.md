# Opus 5.6 video by @PiotrKTech

[Original post](https://x.com/PiotrKTech/status/2135299175231131906)

- **Author:** [@PiotrKTech](https://x.com/PiotrKTech)
- **Followers:** 203
- **Posted:** 2026-12-22 16:59 (北京时间)
- **Metrics:** 20 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Shots come from the frames, which stack two versions of the same sequence; the Lem "Fiasco" source, Blender, shared previz, few assets and the Opus 5.5 vs 5.6 comparison come from the post. The frames do not label which version is which, so the description covers what they share.

## 反推 prompt

~~~text
Using Blender through Python, rebuild the landing sequence inspired by Stanisław Lem's novel "Fiasco" from my previsualization file and the few assets in the project folder. Treat the previz as the source of truth for camera moves, ship path and timing. Replace its rough blocks with finished modeling, materials, atmosphere and lighting. Render in widescreen 2.39:1.

Before building, render stills from the previz and describe each shot back to yourself: what is in frame, where, how large, moving which way. After building, render the same frames and compare them side by side. Fix differences in framing and scale before adding detail.

Shots:
1. Orbit. Close, low angle on the underside of a huge industrial rocket: dark ribbed hull, panel seams, pipes, struts and engine pods on articulated legs. It slides over the curve of an ochre-orange planet. Blue, violet and pink plasma wisps wrap around it and thin bright particles streak past. High contrast, strong rim light from the planet.
2. Cloud deck. A slow glide above an endless sea of dark, heavy clouds at dusk. Real volumetrics with deep folds. A dull orange glow, the light of the descent, burns through the layer.
3. Descent. A vast, wet, dark plain on Titan used as a landing field, ringed by jagged black mountains that fade in tan haze. Rows of small landing lights converge across the ground, and a lattice light mast stands in the left foreground. High in the frame the ship appears, only its lower section visible, riding on two or more white-hot exhaust columns whose light reflects off the ground.
4. Touchdown. Same camera with a very slight move. The slender multi-stage rocket stands upright on splayed legs, a dark silhouette against the haze. Dust and vapor roll outward low across the field, then settle.

Look: serious, realistic, 1970s hard science fiction. After the colorful orbit, use a nearly monochrome palette of umber, sepia and charcoal with small warm lamps. Thick air, soft low sun, no blue sky. Make scale readable through haze, tiny lights and slow movement. The rocket should feel like hundreds of tons: slow deceleration, no wobble, engines cutting only after the legs take the load.

Technical: Cycles or EEVEE as render time permits, volumetric atmosphere, exhaust as emissive volumes that actually light the smoke, motion blur, mild grain, no text. Render low-resolution test frames first, inspect them, list problems and iterate, then render the final sequence.
~~~
