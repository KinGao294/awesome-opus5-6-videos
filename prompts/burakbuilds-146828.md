# Opus 5.6 video by @burakbuilds

[Original post](https://x.com/burakbuilds/status/2135349454224146828)

- **Author:** [@burakbuilds](https://x.com/burakbuilds)
- **Followers:** 61
- **Posted:** 2026-12-22 20:19 (北京时间)
- **Metrics:** 15 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post describes the heat control and the colour button; the layout, lamp design and labels come from the three model panels in the frames. The comparison table is the author's edit, so it is left out.

## 反推 prompt

~~~text
Build an interactive lava lamp as a single full-screen web page. One self-contained HTML file with WebGL, no external models or images.

The lamp: a classic tapered glass vessel, wide at the bottom and narrow at the top, on a flared brushed-metal base with a matching metal cap. It stands centred on a dark surface in a dark room. The glass is thin and clear with soft vertical highlights and slight refraction. The liquid is tinted and glows from a hidden bulb in the base.

The wax: raymarched metaballs with smooth blending. A pool rests at the bottom. Heat makes it swell, neck, pinch off and rise as rounded blobs, which stretch while moving, cool near the top, sink and merge back. Blobs must stay inside the glass and never pop in or out. They should look translucent and lit from below, brightest near the base, with softer edges and a subtle inner gradient.

The light: the lamp is the only real light source. Its colour spills onto the table as a soft pool, tints the wall behind and catches the metal. The spill flickers slightly as wax passes in front of the bulb.

Controls, in a small, quiet dark pill at the lower right:
- a "Heat" slider. Low gives slow, lazy, large blobs. High makes the wax churn, split into more pieces and move faster. Ease between states over a couple of seconds as if the wax has thermal inertia.
- a "Shift Palette" button with a small dot of the current colour. Each click crossfades wax, liquid glow, table light, background and slider accent together. Include molten orange, acid green, violet, dusty pink and emerald.

Start in orange at medium heat, already moving, with a few blobs in flight. Motion is slow and hypnotic. Keep the camera still, add only light bloom and vignette, hold 60 fps, and make the controls work with touch and keyboard. No other text on the page.
~~~
