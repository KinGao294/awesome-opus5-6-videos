# Opus 5.6 video by @iamtanzil_

[Original post](https://x.com/iamtanzil_/status/2135293673894260904)

- **Author:** [@iamtanzil_](https://x.com/iamtanzil_)
- **Followers:** 3792
- **Posted:** 2026-12-22 16:37 (北京时间)
- **Metrics:** 61 views · 0 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The SCARP site, e-bike, night scene, ridge planner and copy come from the frames; the one-shot claim comes from the post. The Three.js implementation, scroll behaviour and exact calculations are inferred.

## 反推 prompt

~~~text
Design and build a one-page launch site for SCARP, a fictional all-terrain e-bike maker from Innsbruck, and its first bike, the R1. It should feel like an award-level product site. Real-time 3D bike in Three.js, modelled in code, no stock images. Ship it complete in one pass.

The bike
Mint-green angular frame with a black battery panel and SCARP lettering, enormous knobbly fat tyres, dark spoked wheels with a thin green rim line, dual-crown front fork, coil rear shock, round headlight, wide bars with levers and cables, slim saddle, chain, cranks, orange pedal reflectors. Satin paint, rubber and machined metal must look distinct up close.

Art direction
Fonts: a wide geometric sans, light uppercase for headings, heavy for the wordmark. Colours: mint, near-black, white, misty blue. Generous space, tiny captions.

Sections, connected by one continuous camera move on scroll
1. Hero. The bike stands on a grey boulder in pale sand, with misty blue mesas behind. The word SCARP in huge light-mint letters sits between landscape and bike, so the bike overlaps it. "Climb any terrain. Own every descent", a "Reserve your R1" pill and a round black gauge showing top speed 45. Dragging rotates the bike.
2. "Designed for the steep". The camera swings to a dead-front view, tyre and headlight centred. Stats count up on the left: +160 km battery range, +1.5 motor peak. Short text on the right.
3. After dark. Day turns to night: starry sky, detailed moon, snow peaks in moonlight. Low three-quarter close-up, headlight on. "Scarp takes you where others can't".
4. "How far today?" A near-black planner. An elevation ridge line spans the page, with faint contour echoes underneath. Drag a small bike along it; the line behind it turns mint. A sentence updates live: "Riding 53 km on road / gravel / scree, you'd roll home with 58% left." Choosing a surface changes consumption and moves the "battery empty" marker. The peaks also act as navigation: The R1, After dark, Reserve, Test rides, Warranty, Contact.
5. Footer with workshop address, email, social icons and legal links.

Header: mountain logo, "Test rides from March", mint Reserve button, round menu button.

Motion is damped and precise: masked line reveals, slow mist, wheels that turn with travel. Text must never collide with the bike in a way that hurts legibility. Fully responsive, keyboard accessible, with a reduced-motion version.
~~~
