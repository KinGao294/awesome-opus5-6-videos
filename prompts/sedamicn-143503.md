# Opus 5.6 video by @sedamicn

[Original post](https://x.com/sedamicn/status/2135291269006143503)

- **Author:** [@sedamicn](https://x.com/sedamicn)
- **Followers:** 1863
- **Posted:** 2026-12-22 16:28 (北京时间)
- **Metrics:** 557 views · 4 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The layout, banner, photos, headlines and quotations come from the frames. In the post, Opus 5.6 appears only in a list of trending terms, so there is no evidence the model made this video; the prompt describes how to build this news-graphic format from supplied material.

## 反推 prompt

~~~text
Build a vertical 9:16 news-graphic video, about 40 seconds, that presents highlights from a court statement as quotation cards in Turkish. I will supply the portrait, photos, article screenshots and the exact transcript. Lay these materials out; do not generate, retouch or alter any image of a real person, and do not rewrite or invent quotations.

Background, the same throughout: a deep navy, out-of-focus corridor with cold ceiling lights on the right, dark diagonal glass shapes, thin red light streaks in the top left and bottom right corners, and faint blurred newspaper texture near the bottom. Very slow drift and light sweep, low contrast, so the text always wins.

Fixed banner in the upper part: navy box with a cyan vertical bar on its left edge and a thin red rule beneath the title. Two lines of white condensed bold capitals: 「ADNAN OKTAR'IN 14 ARALIK 2026 TARİHLİ MAHKEME SAVUNMASINDAN ÖNE ÇIKANLAR」. Below, smaller: 「İstanbul Anadolu 71. Asliye Ceza Mahkemesi」. It wipes in once at the start and never moves again.

Cards:
1. Opening. The supplied portrait in a white frame, centered, above a brushed pale-gold plate with a darker gold border and soft glow. The plate carries the headline as an attributed quotation, in heavy condensed capitals, first line black, following lines dark red. The portrait fades in, then the plate scales up and a highlight runs across it.
2. Press context. Two supplied article headline screenshots stacked as white strips, publisher logos and wording intact and legible, sliding in from alternate sides. The spoken quotation appears below.
3. Two supplied documentary photos stacked, thin black borders, slow push-in, with the quotation below.
4. One wide supplied group photo with the closing quotation below.

Quotations: large centered sans-serif in white, in quotation marks, four to six short lines, with one key sentence in bold yellow or bold turquoise. Reveal line by line in time with the voice or at reading speed, with a soft dark shadow for contrast. Keep them inside the platform-safe area.

Accuracy: every claim and figure is the speaker's own and must read that way. Keep the attribution banner on screen at all times, keep the quotation marks, and add a small source line for figures and photos. If a number in a quotation is not supported by the article shown beside it, tell me instead of presenting it as fact.

Pacing: 6 to 9 seconds per card, 0.4 s dissolves with a small vertical movement, no flashes or shaking. Quiet, neutral news bed under the voice. Verify Turkish characters İ, ı, Ş, ş, Ğ, ğ, Ç, ç. Define the cards in a JSON file so new statements can be rendered with the same template. 1080x1920, 30 fps.
~~~
