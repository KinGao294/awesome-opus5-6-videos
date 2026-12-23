# Opus 5.6 video by @phongphandk

[Original post](https://x.com/phongphandk/status/2135331493501149512)

- **Author:** [@phongphandk](https://x.com/phongphandk)
- **Followers:** 244
- **Posted:** 2026-12-22 19:07 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Both sheets were reviewed: video 1 is Opus 5.6, video 2 is Astra 6.3, per the post. The effects described are the ones visible on the page in each; the site structure and rendering approach are inferred.

## 反推 prompt

~~~text
My personal site is just three lines of big type. Give the text a set of shader-driven hover effects so good that I'll want to keep all of them. WebGL, one page, no layout changes.

The page: warm off-white background (#f1f0ec), near-black grotesque sans, set very large at top left:
"Phong Phan" (bold)
"Partner & Creative Director" (regular)
"@ Commplicated" (regular, "Commplicated" underlined and linked)
LinkedIn and X icons bottom left, "Bio +" bottom right. Everything else is empty space. Hovering the link shows a small black tooltip, "Go to commplicated.design ↗", that follows the cursor.

Treat the headline as live material that reacts around the cursor. Build these as separate, swappable effects:
1. Variable weight: the text rests in a hairline weight and swells to extra bold near the pointer, falling off smoothly letter by letter. The underline thickens with it.
2. Magnetic spikes: letter edges nearest the cursor are pulled into sharp black needles, like ferrofluid, radiating around the pointer.
3. Ink bleed: moving the cursor leaves blue ink soaking into the paper around the letters, indigo at the center and pale cyan at the feathered edge, spreading and then drying away.
4. Water ripple: concentric rings travel outward, bending the letters and faintly shading the page.
5. Soft bend: letters lean and shift around the pointer as if on a flexible sheet, with a hint of color fringing.
6. Shattered lens: a small patch under the cursor breaks into rotated glass shards that refract the text, with thin chromatic edges.

Rules: the type must be perfectly crisp and correctly placed at rest, and must always spring back to it. Motion follows cursor speed, with inertia and a soft decay of about a second. Keep the real text selectable and the link clickable underneath. Color stays black on off-white except inside the ink effect. Respect reduced motion and fall back to plain text on touch.

Give me a simple way to switch effects so I can compare them with the same cursor path.
~~~
