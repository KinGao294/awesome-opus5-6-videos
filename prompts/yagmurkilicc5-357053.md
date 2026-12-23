# Opus 5.6 video by @yagmurkilicc5

[Original post](https://x.com/yagmurkilicc5/status/2135293616390357053)

- **Author:** [@yagmurkilicc5](https://x.com/yagmurkilicc5)
- **Followers:** 1691
- **Posted:** 2026-12-22 16:37 (北京时间)
- **Metrics:** 455 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post is a list of Turkish trending terms that mentions "Opus 5.6" only as a keyword, and nothing in the frames shows Opus made this video. The prompt rebuilds only the visible still-photo and quote-slide design, with placeholders in place of the political and court claims about real people.

## 反推 prompt

~~~text
Design a vertical 9:16 slideshow video for quoting a spoken statement when only still photos are available. Build it with web technology and export 1080x1920 at 30 fps. Content comes from a small JSON file: header, venue, headline, portraits, and a list of quote slides with emphasis marks. Ship it with dummy text only. Do not write or complete any quote yourself, and show attribution on each slide.

Mood: late-evening news package. Dark blue out-of-focus hallway, light leaking from windows at both sides, red glow in the top left and bottom right corners, a fine red diagonal line, ghosted document pages near the floor. Slow parallax between those layers keeps still slides alive.

Persistent header, upper fifth of the frame: a compact navy banner with a cyan edge marker on the left, two rows of narrow white capitals [HEADER], a red separator and [VENUE] in small regular type. It never moves.

Slide types
A. Cover: small square portrait with white border, directly above a brushed pale-gold panel with a thick gold outline. Four rows of oversized condensed capitals nearly fill the panel. The first two rows are dark red and the last two black. Panel glows faintly against the dark background.
B. Portrait and quote: a larger near-square photo with a thin white frame, then four or five centred lines in white sans-serif at a comfortable reading size. The key phrase is bold mint green, in italic when it quotes someone else.
C. Text only: no photo, up to eight centred lines starting in the upper middle, italics for a quotation inside a quotation, one name or term in bold mint.

Order: A for 3 seconds, then B, C, B, with each slide's duration calculated from its word count (about 2.5 words per second, minimum 4 seconds).

Motion: photo and text dissolve in with a 12-pixel rise, photo slowly scales from 100 to 104 percent, and the emphasised phrase changes from white to mint after the sentence has been read. Slides change by a short dissolve while header and background continue without a cut.

Automatically reduce font size if a line overflows, avoid single-word last lines, respect phone interface margins, and test with long Turkish words and İ, ı, Ğ, Ş characters. No flashing, no sensational sound effects; a low neutral music bed is enough.
~~~
