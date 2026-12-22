# Opus 5.6 video by @arcticlangoor

[Original post](https://x.com/arcticlangoor/status/2135239601572958395)

- **Author:** [@arcticlangoor](https://x.com/arcticlangoor)
- **Followers:** 189
- **Posted:** 2026-12-22 13:02 (北京时间)
- **Metrics:** 73 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The spreads, curling sheets, hand cursor and shadows are read from the frames. The post says the request was just for a page flip and that the model wrote a paper physics engine; the simulation settings and the keyboard control are guesses.

## 反推 prompt

~~~text
Build a page flip for my small personal site: an open magazine that I can grab and turn with the mouse. I do not want the usual CSS card rotation. The paper has to behave like paper.

Physics: simulate every sheet as a thin flexible surface, a grid of points that resists stretching strongly and bending softly, attached along the spine.
- grab the page anywhere, at a corner, an edge or the middle, and it follows the hand from that exact point
- it curls into rolls and cones depending on the direction of the pull, lifts diagonally, and can fold back over the spine
- on release, momentum, stiffness and gravity decide whether it falls forward or drops back, with a small flutter and air cushion as it lands
- it never stretches like rubber, passes through the other pages or leaves the spine

Rendering: WebGL, flat front view of the open book on a very light gray page, square-ish pages, visible stack of page edges at both sides, a soft dark valley in the spine and a loose shadow around the book. The moving sheet has both sides printed, correct perspective of the type on the curl, gentle shading along the bend, a slightly see-through feel, and a soft contact shadow that widens as the sheet lifts.

Pages, designed like an independent type magazine, monospaced type throughout:
1. a pale grid page with a round blue-and-white cloudy planet, the word "intl" set along its curve, small blue columns of the repeated word "crab"
2. a cornflower blue blueprint page with giant letters shown as outlines with their anchor points and handles, slight drop shadow
3. a kraft brown page with large stacked words alternating heavy and light: "site still being built visit again later." over faint contour lines
4. an off-white spread with a crab drawn entirely in small typed characters, labelled "crab.txt" and "100 x 62 characters"
5. a black page with the same crab in thin bronze contour lines and large bronze lettering
Tiny footers: "by ajay" and "for the love of building".

Interaction: hand cursor that closes when grabbing, touch support, arrow keys for an automatic turn that uses the same physics, stopping correctly at the covers. Respect reduced motion.

Constraints: crisp type at rest and in motion, stable simulation at any frame rate, 60 fps, no visible mesh corners along a curl, no dependency on a page-flip library. One HTML file.
~~~
