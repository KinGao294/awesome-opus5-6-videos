# Opus 5.6 video by @eiaserinnys

[Original post](https://x.com/eiaserinnys/status/2135278849332265254)

- **Author:** [@eiaserinnys](https://x.com/eiaserinnys)
- **Followers:** 2195
- **Posted:** 2026-12-22 15:38 (北京时间)
- **Metrics:** 1354 views · 26 likes · 1 reposts · 30 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The head design, shaded turntable and wireframe pass come from the frames. The four-step workflow (Magi-2 turntable, frame picks, Nano Banana 3 layer split, final refinement) is described in the post; wording and modeling specifics are inferred.

## 反推 prompt

~~~text
Improve the anime-style character head you already modeled in Blender. The first one-shot result is in the open file. This is a second pass, and the goal is a clean model that holds up from every angle, not only from the front.

First, prepare better references:
a. Render the current head and use it together with the original character art to generate a head turntable video with Magi-2. Neutral expression, even light, plain grey background, one steady rotation.
b. Pull the exact front, three-quarter and side frames from that video. Reject frames where the design drifts from the original art.
c. Use Nano Banana 3 to split each view into separate layers: face, eyes, brows, bangs, side hair, hair buns, twin tails, ribbons, bead strings, ears and neck. Hidden areas should be filled in.
d. Set the layers up as aligned image planes in Blender and refine the model against them as carefully as you can.

Character:
- A gentle young face in soft anime proportions. Large blue eyes with yellow-green light in the lower iris, fine lashes, pink blush, small nose and mouth with a slight smile, and a small bandage across the bridge of the nose.
- Greyish mauve hair with a center part and curved bangs that frame the forehead. Two round buns high at the back made of coiled strands with a few loose loops, and very long, thick wavy twin tails falling from them.
- Iridescent pale blue and lilac ribbons wrapped around each bun and tied in bows with long tails. Pearl clips, and hanging strings of small beads and stars ending in larger white stars. Small drop earrings.

Modeling:
- Clean quad topology with edge loops around the eyes, mouth, nose and ears, ready for facial animation.
- Build hair from solid tapered locks that flow from the scalp or bun, overlap naturally and keep an even mesh density. No random tubes, no holes at the hairline, no flat back of the head.
- Ribbons have thickness and twist. Bead strings are separate instanced objects.
- Keep parts in named collections: face, eyes, bangs, back hair, buns, tails, ribbons, beads.

Shading: toon materials that match a hand-painted illustration. Two soft tones with a slight painted variation, warm red shadow under the chin, crisp hair highlights, thin brown outlines, and a pearly color shift on the ribbons.

Compare after each step: overlay the front, three-quarter and side renders on the reference layers, list the biggest silhouette and proportion differences, fix them and repeat. Pay special attention to the profile: forehead, nose, lips and chin must read as one clean line.

Deliver the .blend file and a square turntable video on a flat mid-grey background: one full rotation with final shading, then one full rotation of the same model in wireframe over pale part colors. Fixed camera, constant speed, no text.
~~~
