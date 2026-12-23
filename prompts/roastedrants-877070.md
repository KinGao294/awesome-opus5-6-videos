# Opus 5.6 video by @roastedrants

[Original post](https://x.com/roastedrants/status/2135305163107877070)

- **Author:** [@roastedrants](https://x.com/roastedrants)
- **Followers:** 3912
- **Posted:** 2026-12-22 17:23 (北京时间)
- **Metrics:** 41 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The horse and skull shadows, turntable, lamp-lit wall and captions come from the frames; the 1,500 pieces, single lamp and quarter turn come from the post. The construction method is an inferred way to reproduce the effect.

## 反推 prompt

~~~text
Create a shadow-art sculpture in code: 1,500 pieces of trash floating on a turntable that look like chaos, but whose shadow under a single lamp is a galloping horse. Rotate the same sculpture by 90 degrees and the shadow becomes a human skull. Portrait 4:5 video, about 20 seconds.

This must be real, not faked. One set of objects, one light, true shadow mapping or ray-traced shadows. No painted silhouettes, no swapping of pieces between views.

Construction:
- Draw two clean target silhouettes: a horse in full gallop with stretched legs, mane and tail, and a front-facing skull with round eye sockets, nose hole and separated teeth.
- Find 3D positions whose projection from the lamp lands inside silhouette A at 0 degrees and silhouette B at 90 degrees, a visual-hull intersection. Account for the lamp's perspective.
- Fill that volume with 1,500 varied pieces: cans, bottles, spoons, gears, springs, bolts, planks, balls, keys, tubes, toy parts. Use small pieces along edges and details, large ones in the interior. Reject any piece that spills outside either outline.
- Check numerically by rendering both shadows and comparing them with the targets, then refine until they are instantly readable.

Scene: a warm cream wall with a low white skirting board, dark brown floor, a round black-topped metal pedestal with a thin support rod. One warm spotlight gives a bright pool with soft vignette falloff. The trash is colorful and glossy; the shadow is dense and sharp. Frame the shadow in the upper half, the sculpture in the lower half.

Timeline:
1. Slightly off-angle: the shadow is broken debris. Caption: "1,500 pieces of trash".
2. The turntable eases a few degrees and the fragments lock into the horse. Hold.
3. Slow quarter turn. The horse tears apart into noise, then the skull assembles. Hold.
4. Keep turning so it dissolves again. Caption: "same trash. same lamp."

Subtle camera drift only. Small clean white captions at the bottom, quiet mechanical turntable sound.
~~~
