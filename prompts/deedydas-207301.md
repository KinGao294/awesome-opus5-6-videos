# Opus 5.6 video by @deedydas

[Original post](https://x.com/deedydas/status/2135255594001207301)

- **Author:** [@deedydas](https://x.com/deedydas)
- **Followers:** 269885
- **Posted:** 2026-12-22 14:06 (北京时间)
- **Metrics:** 26289 views · 386 likes · 30 reposts · 76 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The fragments, assembly, curved vault, line-drawn design and captions come from the frames; the 255 fragments and 37% coverage come from the post, and the RePAIR dataset is named on screen. The matching method is inferred, and the reconstruction's accuracy cannot be judged from the video.

## 反推 prompt

~~~text
Here is the RePAIR 3D dataset: scanned fresco fragments from Pompeii, including painted ceilings from the House of the Painters at Work that were shattered around the eruption of Vesuvius. Work out which fragments belong to one painted vault, put them back in place, reconstruct the original design, and make a short film that shows the result honestly.

Reconstruction:
- Load every scan with its geometry and surface color. Separate the target ceiling from other ceilings and from the modern test pieces.
- Match neighbours using break-edge shape, thickness, surface curvature, and the continuation of painted lines, bands and motifs. Combine these in a global solve and don't just accept the best local pairs.
- Use the repeating design as a guide: a grid of square panels divided by ornamental bands, with quarter-circle corners, small rosettes and a bird or other figure in the middle.
- Recover the curve of the vault from the fragments.
- Give each placement a confidence value. Leave uncertain pieces out. If the dataset contains a reference solution, use it only afterwards to measure the error, and report it.
- Keep three things separate: surviving plaster, design inferred from repetition or symmetry, and pure guesswork.

Film, 16:9, dark neutral museum look:
1. Glide low over a field of all the fragments lying on a charcoal floor: chipped white plaster with traces of red, ochre and teal, soft raking light. Caption: "1,070 scanned fragments", with a smaller line naming the dataset.
2. Seen from above, the 255 pieces of this ceiling lift, turn and slide into clusters over a faint outline of the panel grid, while unrelated ones drift away.
3. The assembled surface bends into its true shape and turns in space, so the vault and the thickness of the pieces are visible.
4. Face the vault front on. The missing design appears as thin pale-blue lines behind the real fragments. Caption: "What actually survives", "About 37% of the painted field".
5. Fill in the reconstructed colors as a clearly lighter layer, then fade back to only the original pieces.

Slow, precise camera, real scan textures, soft contact shadows, small clean white captions at the bottom. Never blend invented paint into the original fragments without marking it. Also deliver the fragment positions and a short note on method, confidence and open questions.
~~~
