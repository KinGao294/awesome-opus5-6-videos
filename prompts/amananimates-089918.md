# Opus 5.6 video by @amananimates

[Original post](https://x.com/amananimates/status/2135340117242089918)

- **Author:** [@amananimates](https://x.com/amananimates)
- **Followers:** 2884
- **Posted:** 2026-12-22 19:42 (北京时间)
- **Metrics:** 34 views · 2 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The card layout, colours, pixel water and undo effect come from the frames; the post only calls it a magical water tracker. The simulation method, easing and completion state are inferred.

## 反推 prompt

~~~text
Build a small water tracker widget that is a delight to press. One card, centred on a soft peach background, implemented as a self-contained web component with a canvas water simulation.

Card: portrait, large rounded corners, coral gradient (#FF8268 to #FF9B80), warm soft shadow. Top left: "Sips today" in a friendly bold sans and a small line beneath it, "5 more to go". From the right edge, at the top, a pixel-art tap sticks into the card, drawn with dark brown outlines and pale metal, with a little handle.

Count: a big high-contrast Didone numeral, such as 3, with a small italic "/8". Down the left edge is a column of eight tiny pixel glasses, one per serving, filled from the bottom up.

Water: this is the magic. Render it at low resolution as chunky pixels with ordered dithering in four or five teal tones, from bright aqua at the surface to deep blue-green below, with slowly moving cloudy patches and a few sparkles. The surface is a one-pixel cream line. Simulate it as a height field with springs, so it sloshes, forms waves and settles.

Inverted ink: anything above the waterline is dark brown, and anything below it turns cream. The numeral and glass icons must be split exactly along the moving, wavy surface.

Buttons at lower right: a round cream undo button and a dark brown pill "+ glass". Cursor becomes a hand.

Pressing "+ glass":
- The tap handle turns and a pixel stream falls, with loose drops.
- It punches a dent into the surface, throws spray and sends waves to both sides, with bubbles under the impact.
- The level climbs one eighth, the numeral changes, and a glass fills.
- The tap shuts with one last drip.

Pressing undo: the water parts in a narrow, deep V as if a plug were pulled, a brighter column drains down through the bottom, and the level falls as the gap closes. The count goes back by one.

At 8 of 8, give a calm full-card swell and a short message instead of confetti. Repeated fast presses should queue and make bigger waves without breaking. Keep crisp pixel edges at any display density, support keyboard use, respect reduced motion, and save the count for the day.

Record the demo on a plain background: go from 3 to 5 to 7, then undo once.
~~~
