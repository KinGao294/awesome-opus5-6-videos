# Opus 5.6 video by @AdemVessell_o

[Original post](https://x.com/AdemVessell_o/status/2135349901701886084)

- **Author:** [@AdemVessell_o](https://x.com/AdemVessell_o)
- **Followers:** 2111
- **Posted:** 2026-12-22 20:21 (北京时间)
- **Metrics:** 17 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The gold-particle bird and the dark point-sampled surroundings come from the frames; the post says only that the author was experimenting with Opus 5.6 Medium. The environment's identity, technique and duration are uncertain and partly guessed.

## 反推 prompt

~~~text
Create a 20-second generative film in WebGL in which everything visible is made of tiny points of gold light on pure black. No solid surfaces, no lines, no text. 16:9.

Subject: a single bird in flight, formed from tens of thousands of glittering grains. Its body, beak, tail and long wings read clearly from silhouette and motion alone. Sample the points on an animated bird mesh so they ride the wing beat. On each downstroke, grains tear off the trailing edges, hang as sparks and fade, leaving a bright streak behind the wing.

World: large, simple forms pass around the bird: a leaning column, flat ground, broad stepped or cracked slabs, a rounded overhang, wide concentric grooves around a dark hole. Render them as sparse, dim bronze stipple, like a laser scan of a ruin, so that shape is suggested by point density and by black occluded edges. Keep them many times darker than the bird. The scale should remain ambiguous.

Particles: vary size and brightness slightly, let each one twinkle as if a flake of metal is turning. Colour from deep bronze through warm gold to near-white in the hottest parts. Use additive blending with restrained bloom; individual grains must still be visible. The static world shimmers faintly, never like video noise.

Camera, continuous flight:
1. Side view, bird gliding right above dark ground, a long bright trail from its raised wing.
2. Move above it. The bird crosses a floor of angular plates and almost dissolves into the same dust, recognised only because it moves.
3. The bird sweeps out from beneath a rounded mass into empty black, seen edge-on as a thin blade of light.
4. Close pass over the grooved circular surface, wings wide, grains bursting off the leading wing as it turns.

Pace: slow, weightless and hypnotic, with one sudden acceleration at the last turn. Then the bird breaks apart and the dust settles into darkness.

Run the particle work on the GPU, use stable seeds for a repeatable render, and sort or mask points so far surfaces do not show through near ones.
~~~
