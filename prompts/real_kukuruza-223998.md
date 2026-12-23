# Opus 5.6 video by @real_kukuruza

[Original post](https://x.com/real_kukuruza/status/2135277337453223998)

- **Author:** [@real_kukuruza](https://x.com/real_kukuruza)
- **Followers:** 341
- **Posted:** 2026-12-22 15:32 (北京时间)
- **Metrics:** 298 views · 8 likes · 0 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a phone screen recording scrolling Anthropic's claude.dev guide, so this prompt rebuilds that reading experience from the visible layout and figures. The post separately shares the author's own session-start prompt, which is not what is reconstructed here.

## 反推 prompt

~~~text
Build a mobile-first long-form article page titled "Getting the most out of Opus 5.6", then record a 20-second vertical video of someone scrolling through it on an Android phone. Single HTML file, no frameworks.

Page style:
- Warm off-white paper background (#FAF9F5) with small grey specks drifting slowly behind and over the text.
- Body copy in a clean humanist sans, dark grey, around 17px with generous line height and one narrow column.
- Section headings in uppercase monospace, for example "CHANGE THE REQUIREMENTS MIDWAY".
- A hairline reading-progress bar at the very top that grows as you scroll.

The core component is a comparison figure: a thin-bordered box with two monospace labels above the media ("OPUS 5.5" and "OPUS 5.6"), two clips side by side with a one-pixel divider, and below them a two-column caption with a monospace tag ("FIG A") on the left and grey text on the right. Clips autoplay muted and loop only while in view.

Build these figures with original code-drawn visuals:
- FIG A: a triceratops walking a sunlit forest path, a plain version on the left and a more detailed one on the right.
- FIG C: an aerial view of a container ship under port cranes, with a live counter on each side for containers unloaded. The right-hand side works visibly faster.
- FIG F: a red-brick two-storey meeting house in 3D above a repair-bid worksheet with line items and a dark total bar. Clicking a line highlights the matching part of the building.
- FIG H: a dark editor window with a timeline and a prompt box where "Can you animate this scene?" is typed next to an attached infographic thumbnail.

Between figures, write short plain paragraphs explaining what differs, and include a "PROMPT" code panel with a COPY button that confirms when tapped.

Recording: portrait phone frame with an Android status bar at the top and the three-button navigation bar at the bottom. Scroll with natural thumb flicks: quick glide, ease out, pause about two seconds on each figure so it can be read, then move on. Near the end, scroll up slightly so the in-app browser bar slides back in with the close icon, page title, share and menu. No cuts, zooms or added captions. Text must stay sharp while moving.
~~~
