# Opus 5.6 video by @enludus

[Original post](https://x.com/enludus/status/2135306834001232184)

- **Author:** [@enludus](https://x.com/enludus)
- **Followers:** 64
- **Posted:** 2026-12-22 17:29 (北京时间)
- **Metrics:** 40 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character design, wave and wink, turnaround and close-up are from the frames; the post says Tripo was not used at all. The code-only workflow, Three.js and the reference-image step are assumptions.

## 反推 prompt

~~~text
Model, texture, rig and animate a complete anime-style 3D character from scratch in code. Do not use Tripo or any other image-to-3D generator or downloaded model. Present the result as a cel-shaded viewer in Three.js and export it as GLB or VRM as well.

Character: a fox-spirit traveller in modern Japanese streetwear.
- Hair: silver-white bob with layered bangs, tips fading to sky blue, two small side tails tied with looped cord, one long curved strand on top.
- Large fox ears, white with blue tips and fluffy inner fur.
- Eyes: big, clear blue with gradient iris and crisp highlights, dark upper lashes; small nose and mouth, faint blush.
- Outfit: black high-neck zip top with a gold diamond pull; an oversized white haori-style jacket with hood, blue lining and very wide sleeves, thin gold line embroidery and small four-point stars; white and blue layered pleated skirt with cloud pattern over black shorts-length pleats; black belt with gold buckle; thigh strap; black socks; chunky white, blue and orange trainers.
- Accessories: blue flower-shaped mizuhiki knots with orange and blue tassels on hair, chest and back; a white kitsune mask with red markings at the hip; long hanging ribbons with orange accents.

Shading: two-step toon shading with soft tinted shadows, thin dark outlines of varying width, a gentle hair highlight band, painted fabric folds. Adjust face normals so shadows on the face stay clean from every angle. No plastic shine.

Geometry: proper topology for deformation at shoulders, elbows and fingers. Clothing is separate layered geometry with thickness. The back must be as finished as the front.

Animation: blinking, breathing, ear twitches, and spring physics on hair, tassels, ribbons, sleeves and skirt without clipping. One gesture: raises a hand with open fingers, waves, winks and smiles.

Presentation, 4:5: pale blue to white gradient studio, soft ground shadow. Start with a three-quarter upper body view, pull back for the wave, orbit to a full-body back view, then finish on a close-up of the face as the eyes turn. Smooth camera, no text. Render checks from front, side, back and close-up, compare them with the design above, and keep fixing until the silhouette, face and hands hold up.
~~~
