# Opus 5.6 video by @frankzsidek

[Original post](https://x.com/frankzsidek/status/2135339284554997919)

- **Author:** [@frankzsidek](https://x.com/frankzsidek)
- **Followers:** 17
- **Posted:** 2026-12-22 19:38 (北京时间)
- **Metrics:** 15 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The terracotta shop, navigation bar, zoomed departments and bag panel are in the frames; Blender and Higgsfield are named in the post. How the renders are turned into transitions is my inference.

## 反推 prompt

~~~text
Build an online clothing store that you walk through instead of scroll. The brand is TERRA. The whole site is one beautiful 3D shop interior, and each product category is a real place in the room. I know nothing about Blender, so handle modelling, rendering, video and front end yourself, and give me a working website.

The shop (model and render in Blender, photoreal):
- Walls and deep arches in hand-troweled terracotta plaster, oxblood polished resin floor with soft reflections, plain warm ceiling with small track spots.
- Large crumpled rice-paper lanterns hanging at different heights.
- Left: an arched niche outlined by a thin line of light, with folded denim stacks on dark shelves above a rail of jeans from light wash to black.
- Center: a curved travertine table with folded tees, then rough-cut stone blocks stacked with knitwear.
- Right: a mirrored recess with lit shelves of boots, sneakers and loafers.
- Back: a checkout desk in dramatic red veined marble, dark green velvet curtains hiding the fitting room, rails of neutral knits on either side.
Warm, low, boutique lighting. Everything looks like an architecture magazine photo.

Navigation: a floating, dark translucent pill bar with the serif wordmark TERRA, links for New in, Denim, Knitwear, Shoes, Fitting room, and a bag icon with a counter. The active section becomes a cream pill. A round back button appears when you leave the entrance view.

Movement: from the entrance view, clicking a category or the actual objects in the room moves the camera there. Produce these as short camera-move clips between matching first and last frames (Higgsfield or a direct Blender render), so the motion starts and ends exactly on the still images. Add a brief blur in the middle of fast moves. The room must be identical from every viewpoint.

Shopping: hovering makes a garment lift or swing gently, for example one pair of jeans turning on its hanger. Clicking opens name, color, size and price. Adding an item bumps the bag counter. At the marble desk, a frosted cream panel slides in: "YOUR BAG · 3 ITEMS", with thumbnails for Straight-Leg Jean €89, Court Sneaker €120 and Cable-Knit Jumper €110, free delivery, total €319, and a black Checkout button.

Demo recording in tall portrait format: denim niche, move to shoes, back to the full room, knitwear, then the desk and checkout, with a visible hand cursor.

Preload clips so there is no flash between video and still. Keyboard navigation and a plain product list must also work, and mobile should use the same tall framing.
~~~
