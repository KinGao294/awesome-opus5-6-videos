# Opus 5.6 video by @Arpit_JKirito

[Original post](https://x.com/Arpit_JKirito/status/2135289918209589520)

- **Author:** [@Arpit_JKirito](https://x.com/Arpit_JKirito)
- **Followers:** 8
- **Posted:** 2026-12-22 16:22 (北京时间)
- **Metrics:** 7 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The arena, crosshair and every stage of the effect come from the frames; the Unity engine comes from the post. The trigger key, the exact order between frames, render pipeline and timings are inferred.

## 反推 prompt

~~~text
In Unity (URP, HDR and bloom on), build a first-person ultimate ability that summons a black hole, and put it in a small greybox test arena so I can judge the effect. Everything is made from code, shaders, VFX/particle systems and primitive meshes. No purchased assets.

Arena: a flat charcoal floor with a thin light-grey world-space grid. Simple blocks with the same grid lines: five slim purple pillars in the middle distance, an orange ramp block on the left, teal, green and blue boxes on the right. Clear dusk-blue gradient sky with a faint pale horizon, one soft directional light with real shadows. First-person controller, small white crosshair, no other UI.

The ability, cast at the point under the crosshair on a key press, around 8 seconds in total:
1. Mark. Bright white-pink energy lances streak down from the sky and pin the ground. A huge crimson sigil spreads out from the impact: concentric rings, interlocking arcs and glyph lines that draw themselves on, washing the whole floor and the sides of the blocks in red light.
2. Collapse. Space folds into a black sphere. Its core is completely unlit black with a thin, sharp white photon ring. Around it spins a tilted accretion disk, white-hot at the inner edge, through yellow and orange to ragged dark red filaments, built from layered flow-distorted noise with different speeds per radius. Bend the background around the sphere using screen-space lensing.
3. Pull. The arena blocks fracture into dark chunks and get dragged into the hole in a stretched stream, accelerating and glowing at the edges as they approach. Long spark streaks follow the same spiral. The camera is tugged forward and shakes more and more.
4. Detonation. A few frames of silence and shrink, then the hole bursts. The frame blows out to white and pale red, with radial light shafts from the center, stylized flame tongues sweeping outward along the ground and tumbling silhouetted debris close to the lens. Add chromatic aberration and radial blur only at the peak.
5. Release. The glare fades within a second to reveal the arena intact and calm again, a handful of red embers drifting up into the blue sky.

Direction: anime-like shapes and timing with physically bright HDR light. Each stage must read as its own silhouette, and the contrast between the quiet arena and the violent middle is the point. The black core must stay black under bloom. Drive every stage from one timeline with exposed durations, pool the particles, keep it at 60 fps, and allow recasting immediately after it ends.
~~~
