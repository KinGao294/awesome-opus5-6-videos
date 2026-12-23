# Opus 5.6 video by @lglabgreg

[Original post](https://x.com/lglabgreg/status/2135283112968089686)

- **Author:** [@lglabgreg](https://x.com/lglabgreg)
- **Followers:** 1380
- **Posted:** 2026-12-22 15:55 (北京时间)
- **Metrics:** 134 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The button, pixel-tile icon, red and violet states and cursor are taken from the frames. That the waves react to sound is inferred from the shapes and the post's "Sound on"; the library is a guess.

## 反推 prompt

~~~text
Build a single, very tactile 3D sound toggle button that runs in the browser (Three.js or React Three Fiber). One button centered on a near-black blue-grey surface, square 1:1 composition, nothing else on screen.

Object: a thick matte black rounded-square bezel lying on the surface, seen from slightly above. Inside it sits a raised cushion-shaped cap whose top is made of roughly 26 by 26 small square tiles with thin dark gaps. The tiles are dark satin plastic with soft bevels that catch a crisp highlight along the front edge. Under the cap, a translucent light layer glows out through the gap between cap and bezel and spills onto the ground.

The icon is made from the tiles themselves, as pixel art: a warm white speaker on the left, and to its right either an X or sound waves.

Muted state: coral-red X, red-orange underglow, faint red light on the floor, cap flat and calm.

Playing state: the X breaks up and three curved arcs of tiles light up in lavender to violet. The arcs physically rise out of the surface as extruded blocks and travel outward from the speaker, so the right side of the cap swells and ripples. Their sides glow saturated violet. Drive tile height from a Web Audio analyser: bass makes the whole cap bulge like a soft membrane, mids and highs push individual arcs higher. The underglow and floor light turn blue-violet and pulse with level.

Interaction:
- the button tilts gently toward the cursor with springy damping
- hovering dents the nearby tiles slightly
- pressing sinks the cap into the bezel, then it pops back with a small overshoot and sends a ring ripple through the tiles from the click point
- colors spread tile by tile from that point, not as a global fade
- clicking starts or stops a short original electronic loop, with a mechanical click sound both ways

Use an instanced mesh for the tiles, one key light with soft shadows, restrained bloom only on the glowing parts, 60 fps. Support keyboard activation, an aria-pressed state and reduced motion.

For the demo recording, about 15 seconds: start muted, click, let the music drive the tiles for a few bars while the cursor moves around, click again to return to the calm red state.
~~~
