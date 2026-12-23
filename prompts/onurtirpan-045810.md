# Opus 5.6 video by @onurtirpan

[Original post](https://x.com/onurtirpan/status/2135297934598045810)

- **Author:** [@onurtirpan](https://x.com/onurtirpan)
- **Followers:** 5778
- **Posted:** 2026-12-22 16:54 (北京时间)
- **Metrics:** 2753 views · 94 likes · 1 reposts · 23 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The long Turkish discussion of Opus 5.6 versus Astra comes from the post. The slides, prices, donut charts, flight demo and round webcam come from the frames, one of which is corrupted; the slide-building request and the other sections are inferred.

## 反推 prompt

~~~text
Build the visual package for my long-form Turkish video reviewing Claude Opus 5.6: where it beats Astra, what improved over Opus 5.5, and what it really costs. I talk over it in a round webcam bubble at the lower right, so keep that area empty on every slide. Deliver a 16:9 HTML presentation I can advance with the keyboard while screen recording.

Style: near-black navy with a faint plum or warm brown glow in one corner. Large bold white sans headlines, muted grey subtitles, lavender for money and model names, italic serif for small units, warm yellow for highlights. Small spaced monospace labels at the top: section name with a four-point star on the left, "KENDİ TESTLERİM" on the right. Every slide ends with a thin rule, a method note and the source with its date.

Key slides:
1. "Aynı tarife, yarı fatura". On the left, $4 input and $20 output per million tokens, the same for both models. From one point, two dotted curves branch to Opus 5.5 (5,3M output token, 884M cache read, $344) and Opus 5.6 (3,3M output token, 245M cache read, $164, -%52). The dots travel along the curves, and their number is proportional to the bill.
2. "Tasarrufun çoğu cache read'den". Two donut charts whose area is proportional to the total: $344 and $164. Between them, matching rows: Cache read $177 and $49, Output $105 and $65, Cache write $62 and $48. Below, a highlighted conclusion: it takes fewer steps and rereads the context fewer times, $177 → $49.
3. Comparison slides for coding, design, 3D and long tasks, each with one claim, one piece of evidence and a clear winner, including the areas where Astra is still better.
4. Demo frames that hold full-screen recordings of my tests, such as a browser flight simulator with a white jet above green land and clouds, speed and altitude tapes and a heading strip, and an "Impact Lab" project.
5. A final verdict: who should use which model, and for what.

Motion: values count up, curves draw, donut segments sweep in and rows appear one by one on each key press, so I control the pace. No decorative movement while I am speaking. Smooth transitions into full-screen demos and back.

Load all numbers from one JSON file, calculate totals and percentages from it, and flag anything that does not add up. State that dollar figures are API list prices calculated from my own 11 jobs, not what a subscriber pays. Use Turkish number formatting and correct characters, and keep all text readable on a phone.
~~~
