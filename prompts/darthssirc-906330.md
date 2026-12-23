# Opus 5.6 video by @DarthSsirc

[Original post](https://x.com/DarthSsirc/status/2135276131888906330)

- **Author:** [@DarthSsirc](https://x.com/DarthSsirc)
- **Followers:** 5
- **Posted:** 2026-12-22 15:27 (北京时间)
- **Metrics:** 10 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The cat, the water and four of the styles come from the frames; eight doors, pure code, the unbroken stride and the loop come from the post. The remaining styles are suggestions of mine, since the sampled frames do not show them.

## 反推 prompt

~~~text
Write a seamless looping animation in pure code (WebGL shaders and canvas, no Blender, no AI video, no image files). One orange tabby cat runs across shallow water and passes through eight doors. Each door changes the whole art style. The cat never breaks stride, and the last door leads back to the exact first frame.

Constant in every world: side view, cat centered and running left to right in a full gallop with proper gather and stretch phases, curved tail, large upright ears, dark orange stripes, white paws and muzzle. The horizon stays at the same height. Every paw strike throws up a splash and ripples, timed to the same gait cycle.

Doors: tall arched stone frames standing in the water, coming in from the right. The opening already shows the next world. As the cat runs through, the new style spreads from the door's edge across the cat, water and sky, so for a moment its head is in one style and its tail in the other.

Styles, in order:
1. Cinematic realism: soft fur with golden rim light, violet and pink sunset, glossy reflective water.
2. Ukiyo-e woodblock: black outlines, flat orange, indigo waves with carved white lines and claw-like foam, a snowy mountain, banded paper sky.
3. Thick brush painting: broken strokes of orange, turquoise and magenta, flying scraps of paper.
4. Stained glass: irregular bright cells with dark leading.
5. Paper cut-out: layered card with small shadows.
6. Ink wash: loose black brushwork, one orange accent.
7. Mosaic: small square tiles that shift as things move.
8. Star dust: the cat as a constellation of warm glowing particles over dark water and a teal aurora.
Then the final door opens onto the violet sunset again.

Drive everything from a single time value so the last frame equals the first: gait, water, clouds and camera must all complete whole cycles. Around 3 seconds per world. Steady lateral tracking with a very slight bob, no cuts, no text. Each style has to change shape, line, texture and light, not just apply a color filter. Compare a frame before and after each door to confirm the pose is continuous.
~~~
