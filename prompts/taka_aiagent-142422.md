# Opus 5.6 video by @taka_aiagent

[Original post](https://x.com/taka_aiagent/status/2135291366985142422)

- **Author:** [@taka_aiagent](https://x.com/taka_aiagent)
- **Followers:** 39
- **Posted:** 2026-12-22 16:28 (北京时间)
- **Metrics:** 32 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The robots, slide layouts, colors and Japanese slide text come from the frames; the 540-page test, 94% versus 65% result and pricing context come from the post. The pager dots show five slides; the third is not in the sheet, so its content is inferred from the post.

## 反推 prompt

~~~text
Create a square (1:1) Japanese explainer video, about 25 seconds, that tells office workers what is new in Claude Opus 5.6 and Sonnet 5.6. Five animated slides built in HTML/CSS/SVG and rendered to video. Friendly, trustworthy and readable on a phone without sound.

Design system:
- background navy #18213A, cards slightly lighter navy, mint #3AD6B9, amber #EDA52A, warm off-white
- Noto Sans JP, very bold headlines in off-white, two lines at most
- the key phrase of each headline gets a thick amber marker stroke behind its lower half, drawn from left to right
- header on slides 2 to 5: amber pill 「【新機能】」 and small grey-blue text 「Claude新モデル公開 Opus・Sonnet 5.6」
- bottom left, five dots with the current one stretched into an amber capsule; bottom edge, a thin mint progress bar that runs continuously through the video; bottom right, a tiny robot mascot that blinks

Slides:
1. Cover. The upper half shows a flat illustration of two cute white robots with dark visors, smiling mint eyes, mint ears and amber antenna balls, bending over a stack of documents with amber magnifying glasses. One page has an orange X on the mistake they found. Little amber dashes of excitement around their heads. Below: the pill, 「Claude新モデル公開」, 「Opus・Sonnet 5.6」 with the marker, and 「米国時間12月21日・Anthropic公開」.
2. 「無料は標準がSonnet 5.6に / 有料は原則2つとも使える」. Two cards side by side, mint label 「無料プラン」 with 「標準がSonnet 5.6」, amber label 「有料プラン」 with 「Opus 5.6」 and 「Sonnet 5.6」, and a white 「VS」 circle that pops in between them.
3. The error-finding test: errors hidden in 540 pages of company documents. Two horizontal bars grow and count up, 5.5 at 65% in muted blue and Sonnet 5.6 at 94% in mint. Small note that 94% still misses some.
4. 「Claude Codeの標準設定では / 費用が5.5より約10%増える」. An off-white card with an amber border drops in at a slight tilt and settles. Mint pill 「Sonnet 5.6の費用」, then 「約10%増」 with a huge amber outlined number that counts up from 0.
5. 「見積書の写しで誤り検出を試し / 任せる範囲を決める」. Four numbered rows appear in sequence while an amber line with a glowing dot travels down the left side: 「見積書の写しから名前を消す」, 「わざと誤りを入れておく」, 「誤りを見つけるか試す」, 「任せる範囲を決める」. The first three have mint outlines, the last one amber.

Motion: elements enter in reading order, 0.3 to 0.4 s with a soft overshoot, then stay still long enough to read. Slides change with a quick horizontal push. Robots lean, their magnifying glasses glide over the page, eyes blink. Nothing moves behind text.

Bar lengths must match the values. Check line breaks so no Japanese word is split awkwardly, keep all text above 28 px at 1080x1080, and read the text back from rendered frames to catch missing glyphs. Light marimba track, soft pop per element, 30 fps.
~~~
