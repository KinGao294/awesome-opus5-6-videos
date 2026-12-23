# Opus 5.6 video by @yarennux

[Original post](https://x.com/yarennux/status/2135292989861708182)

- **Author:** [@yarennux](https://x.com/yarennux)
- **Followers:** 1208
- **Posted:** 2026-12-22 16:34 (北京时间)
- **Metrics:** 230 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post is a string of Turkish trending terms in which "Opus 5.6" appears only as a keyword, and nothing in the frames shows Opus made this video. The prompt therefore reconstructs only the visible quote-card layout, with placeholders in place of the claims about a real court case.

## 反推 prompt

~~~text
Create a reusable vertical news-quote video template, 1080x1920, about 30 seconds, in HTML/CSS and rendered to MP4. It presents excerpts from a public hearing alongside a supplied clip and a supplied document. All names, quotes, dates, footage and scans are inputs; use clearly marked placeholders and do not invent any. Every quote needs a visible speaker and source.

Constant frame
- Background: a blurred, dark navy corridor with cold window light, faint newspaper texture at the bottom, deep red light and thin red diagonal streaks in the corners. It drifts very slowly.
- Header strip near the top on every scene: navy block, bright cyan vertical bar on its left edge, two lines of condensed bold white capitals for [SPEAKER / DATE / EVENT], a thin red rule, then a smaller line for [COURT OR VENUE].

Scene 1, title card (3 s)
A small square portrait with a white border sits above a wide metallic gold plaque with a darker gold rim and soft glow. On the plaque, four centred lines of heavy condensed capitals, black, with the last line in dark red: [HEADLINE]. The plaque scales in gently with one light sweep.

Scene 2, clip plus quote (about 15 s)
The plaque is replaced by a 16:9 video window of the supplied footage. Below it, a centred quote in clean sans-serif, about eight short lines. The opening sentence is yellow, reported speech is white italic, and the key phrase at the end is bold yellow. Reveal line by line in time with the speech. Reframe the clip slightly closer halfway through while the text stays put.

Scene 3, document (about 10 s)
A white scanned page [DOCUMENT] fades in where the clip was. A thin red rectangle draws itself around the relevant table cells. Below: two lines of bold white, then two larger lines of bold mint green for the closing quote.

Motion is restrained: 300 ms fades, small upward moves, no bouncing. Text stays inside mobile safe margins with a strong shadow for contrast. Support Turkish characters correctly, including dotted İ and ğ, ş, ç.
~~~
