# Opus 5.6 video by @rohitgrowth

[Original post](https://x.com/rohitgrowth/status/2135334680429998210)

- **Author:** [@rohitgrowth](https://x.com/rohitgrowth)
- **Followers:** 292
- **Posted:** 2026-12-22 19:20 (北京时间)
- **Metrics:** 24 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The widget layout, colours, values and pixel water come from the frames; the post only calls it a cool widget. Splash, undo and wave timing between the sampled states are inferred.

## 反推 prompt

~~~text
Build a water-intake widget as a single interactive web component. The card itself is the glass: it fills with pixel-art water as you log drinks.

Card: a rounded rectangle, about 600 x 480, large corner radius, on a near-black background with a faint purple glow. The empty part is a very dark olive-brown. Accent colour is a bright lemon yellow; water is saturated cobalt blue. Bold, clean grotesque type for all text.

Layout:
- top left: "Today" in bold yellow, with "7 glasses to go" smaller beneath
- top right: a round dark undo button with a back arrow, and a yellow pill button "+ 250 ml" with dark text
- left: the total in huge yellow numerals with a small unit, "0.25 L"
- right: a vertical scale up to 2 L with long ticks at each half litre and short ticks between, labelled 0.5, 1, 1.5, 2 L
- bottom: a slate-blue strip with the week, S M T W T F S. Each day has a small stack of blocks for its amount; today is yellow, the rest are blue. A thin row of dark blue pixels runs along the bottom edge

Water: draw on a canvas in coarse square cells of roughly 10 px. A stepped white foam line forms the surface and rolls slowly sideways as a low wave. Below it, cells in several blues flicker quietly, darker near the bottom, with a trail of pale aqua cells curling under the crest. Keep the grid hard-edged, no smoothing.

Behaviour:
- each tap adds 250 ml. The level rises to the matching tick with a springy overshoot, the wave gets taller for a moment, a few pixels splash up, then it calms down
- the number counts up, the "glasses to go" text updates, and today's stack gains blocks
- the big number stays above the surface as long as it fits, shrinking and moving up as water rises. When there is no more room it drops into the water on a solid blue patch so it is always readable
- scale labels and ticks turn from yellow to white once under water, on their own calm patch
- undo removes the last glass with the same motion reversed, and is dimmed at zero
- goal is 2 L, 8 glasses. On reaching it, give one short, satisfying wave across the card and change the text to a done message

Buttons darken and compress slightly when pressed. Support keyboard, screen-reader labels and reduced motion, and save the day in localStorage. Rapid tapping must never break the animation.
~~~
