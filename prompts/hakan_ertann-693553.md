# Opus 5.6 video by @hakan_ertann

[Original post](https://x.com/hakan_ertann/status/2135341323070693553)

- **Author:** [@hakan_ertann](https://x.com/hakan_ertann)
- **Followers:** 12234
- **Posted:** 2026-12-22 19:46 (北京时间)
- **Metrics:** 48 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The browser and phone layouts, step labels, machine and final poster are all visible in the frames; the post gives no build details. Physics, sound and implementation choices are inferred.

## 反推 prompt

~~~text
Build "Sundae", a playful website where you make your own soft-serve ice cream and leave with a poster of it. Responsive web app, works with mouse and touch, no login.

Look: warm cream background, realistic product-photo style objects seen straight on, soft shadows, plenty of space. Small black "Sundae" wordmark with a red smile under it at top left; small round share buttons and a "Buy me a cookie" pill at top right.

Desktop layout, three columns:
- Left: 15 flavors in round steel tubs seen from above, 3 x 5: vanilla, chocolate, strawberry, mango, blueberry, pistachio, mint, caramel, coffee, cherry, lemon, cookies and cream, matcha, banana, peanut butter. Selected tubs get a green ring and a check badge.
- Center: a black status panel with the current instruction, a step count and a progress line. Under it, a brushed-steel soft-serve machine bay with a nozzle and drip grate, then one large pill button.
- Right: shelves with waffle cones, a chocolate cone and paper cups in a rack, glass jars of toppings (sprinkles, nuts, chocolate chips, marshmallows, gummy bears, candies, cookie pieces), and squeeze bottles of sauce at the bottom.

Mobile layout: machine on top at full width, a black control sheet below with tabs for Cones, Shapes, Flavors, Toppings, Sauces and Float, a horizontal row of thumbnails, and the same large button.

Flow:
1. "Drag & drop or tap a cone". The cone follows the pointer with a little swing and snaps into a wire ring under the nozzle. The bay outline glows green when it can be dropped.
2. Pick one or two flavors and hold the button. "Pouring.. let go to stop". Soft serve flows while held and stacks in a growing spiral. Two flavors come out as a twist. Letting go leaves a curled tip. The amount depends on how long you hold.
3. "Shake it over the sundae". Drag a jar over the cone and shake it: pieces fall with physics, stick to the ice cream or bounce off onto the grate. Sauces drizzle along the pointer path. Tapping a topping does it automatically.
4. "Press to serve". The button turns green.

Result: the page dims and a poster pops up showing exactly the ice cream the user made, large, on a blue gradient. Behind and around it: a huge red chunky headline "SWEET", a yellow "TWIST" sticker, cartoon stickers on the cone, and crossed yellow hazard tape reading "ICE CREAM SCENE. FEEL FREE TO CROSS". Offer several random poster themes. Actions: Add text, Save, Share, Buy me a cookie, Make another.

The ice cream needs to look edible: soft ridges, matte cream with light scattering, slight melting. Add quiet machine hum, topping rattles and a snap when the cone docks. Undo button in the status panel, keyboard support, and 60 fps on a phone.
~~~
