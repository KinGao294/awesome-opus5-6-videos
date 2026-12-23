# Opus 5.6 video by @curegorira3

[Original post](https://x.com/curegorira3/status/2135372727523660131)

- **Author:** [@curegorira3](https://x.com/curegorira3)
- **Followers:** 86
- **Posted:** 2026-12-22 21:51 (北京时间)
- **Metrics:** 21 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The morphing sphere, breaching whale, red tree and drop-shaped Earth are visible in the frames; the 2.2 million particles, 45-second uncut length and no-polygon, no-GPU constraints come from the post. The order of in-between forms and the technique are inferred.

## 反推 prompt

~~~text
Make a 45-second film in which 2.2 million particles keep transforming, in a single unbroken shot. 16:9.

Constraints: no polygons, no photos or footage, no 3D software, no AI video, no GPU. Write your own CPU particle renderer. Every shape, including whale, tree, clouds and planet, must be defined by mathematics and code. The same particles exist from the first frame to the last; nothing is faded out and swapped.

Journey:
1. Dark teal space above a pale misty plane. Grains lift from the surface like reversed rain and gather into a floating, uneven sphere, silky and liquid, with a bright highlight on one side.
2. The sphere stretches, falls and spreads into an ocean. The light warms to peach and mauve. Waves build, and a humpback whale breaches out of them, body turning, pectoral fin out, throwing a huge fan of spray. Whale, sea and splash are all grains.
3. It crashes back. The spray does not fall but hangs, thickens and becomes drifting cloud, and the background clears to a quiet off-white.
4. Particles run down into a dark trunk and outwards into branches. A broad crown of red, coral and pink leaves opens. The tree stands on shallow water with concentric ripples spreading from its base and a soft shadow. A breeze moves the leaves.
5. The leaves let go and swirl into a vortex. The scene falls to black and the grains further away become stars.
6. The vortex tightens into Earth: blue oceans, green and ochre land, white cloud. At first it is pulled into the shape of a drop, wobbling, then surface tension rounds it. Final slow drift, then it echoes the opening sphere.

Movement: use curl-like flow, inertia, attraction to target shapes and staggered departure times. Transformations should pour, splash, peel or grow according to the material, never a straight-line crossfade. Something recognisable should appear every few seconds, held just long enough to enjoy.

Rendering: tiny depth-sorted splats with diffuse shading, self-shadowing, ambient occlusion, rim light, depth of field and motion blur by accumulation. Dense areas look like solid matter and edges break into visible grains. Smooth gradients without banding, fine grain, gentle bloom.

Camera: one continuous flowing move, orbiting, sinking to water level for the whale, easing back for the tree, retreating for Earth. No cuts, no text. Soft ambient score with a deep hit on the breach and near silence for the tree.

Use fixed seeds and resumable frame rendering. Preview at low particle count, check each silhouette and transition, then render the full version.
~~~
