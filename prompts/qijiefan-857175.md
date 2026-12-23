# Opus 5.6 video by @qijiefan

[Original post](https://x.com/qijiefan/status/2135289625115857175)

- **Author:** [@qijiefan](https://x.com/qijiefan)
- **Followers:** 1092
- **Posted:** 2026-12-22 16:21 (北京时间)
- **Metrics:** 16 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The paper balls, basket, copy, colors and numbers come from the frames; the 14 and 45 attempt thresholds also come from the post. The content of premise one is inferred from the summary line "每次都赔得起".

## 反推 prompt

~~~text
Make a vertical 9:16 animated explainer in Chinese about probability: if each attempt has only a 5% chance, how many tries do you need? Built in code (HTML canvas or SVG with simple physics), exported as video. One visual metaphor carries the whole piece: throwing crumpled paper balls into a wastebasket.

Style: bold flat poster design. Solid mustard-yellow background, a slightly darker floor band across the lower quarter, one black wire wastebasket standing right of center, off-white faceted paper balls with small contact shadows. Huge white condensed numerals, heavy black Chinese gothic headlines, everything flush left. No gradients, icons or decoration.

Scenes:
1. Headline "成功率只有 5%，还要不要试？" with a giant "5%". One ball flies in, misses and rolls to a stop left of the basket. "第 1 次，没进。别急，这其实是一道算术题".
2. "每次还是 5%，多试几次呢？" Balls rain in faster and faster and pile up around the basket. The line "试 N 次" counts up while the giant percentage climbs, labeled "至少成功一次的概率". Compute it as 1 − 0.95^N: 14 tries passes 50%, 38 is 86%, 45 is 90%. Pause briefly at 14 and at 45.
3. Premise one, on a new full-screen color: every failure must be one you can afford. Show how the count stops short if a single miss costs everything.
4. "前提二：每次改一点", on emerald green with a darker green floor. Start from "第 1 次的成功率：5%" and the giant "45次", captioned "成功率不变，九成把握要试这么多次". Then let the success rate rise a little with each throw and roll the number down to the new, smaller total. Calculate it from the stated improvement and show that assumption.
5. Back to yellow. Three lines stamp in: "1 多试几次", "2 每次都赔得起", "3 每次改一点". Three balls drop cleanly into the basket and stay visible through the wires.

Motion: believable arcs, bounce, spin and stacking, with balls colliding rather than overlapping. Numbers roll like a counter, colors change by a fast wipe. Balls may pass in front of the big numerals but must not hide small text. Paper rustle, soft thuds, a satisfying drop when one goes in, and calm Mandarin narration. Leave safe margins at the top and bottom.
~~~
