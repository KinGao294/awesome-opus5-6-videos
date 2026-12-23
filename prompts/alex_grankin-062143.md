# Opus 5.6 video by @alex_grankin

[Original post](https://x.com/alex_grankin/status/2135301818687062143)

- **Author:** [@alex_grankin](https://x.com/alex_grankin)
- **Followers:** 1633
- **Posted:** 2026-12-22 17:10 (北京时间)
- **Metrics:** 36 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video itself displays a one-sentence prompt (“Make a 3D snow globe with a little Christmas village inside. Let me pick it up and shake it.”). The text below is an inferred, expanded version based mainly on the Opus 5.6 panel, not the author's wording.

## 反推 prompt

~~~text
Make an interactive 3D snow globe with a tiny Christmas village inside, one that I can pick up and shake. Single HTML file, Three.js, everything procedural.

Scene: the globe rests on a polished reddish-brown wooden table in a warm, dim room. Behind it, out of focus, stands a Christmas tree reduced to large soft bokeh discs in red, green, gold and blue. A few glossy red, gold and green baubles with sprigs of fir lie on the table to either side. Warm amber light from the left, a cooler fill from the right.

The globe:
- Clear glass sphere with believable refraction, a bright rim and a soft window-shaped reflection. The village must stay readable through the glass, so keep haze and bloom low.
- Turned mahogany base with polished gold rings and a small brass plaque engraved "Merry Christmas".
- Inside: rounded snow banks, a decorated tree with a glowing star, a few snow-capped cottages with lit yellow windows, a small church and some pines.

Interaction:
- Hover shows a grab cursor. Press and drag lifts the globe off the table; it follows the pointer with a little weight and lag and tilts with the movement. Its contact shadow softens as it rises.
- Fast movement shakes the snow. Drive the flakes from the globe's real acceleration: they get thrown against the glass, swirl as if in liquid, lose energy and drift down over about 10-15 seconds.
- Releasing sets the globe back down with a soft settle. It must never pass through the table.
- Works with touch too. Show a small hint, "Pick up the globe and shake it", that fades after first use. Add a discreet sound toggle with a quiet glassy chime.

Use a few thousand small, soft flakes in varied sizes, kept strictly inside the sphere, settling on roofs and ground. Light snow should already be falling on load so the first frame looks alive.

Before finishing, shake it hard, let it settle and check screenshots of both states for snow outside the glass, washed-out interiors and low frame rate.
~~~
