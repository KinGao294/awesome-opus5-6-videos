# Opus 5.6 video by @j_erhardt

[Original post](https://x.com/j_erhardt/status/2135301441476841492)

- **Author:** [@j_erhardt](https://x.com/j_erhardt)
- **Followers:** 479
- **Posted:** 2026-12-22 17:08 (北京时间)
- **Metrics:** 36 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Headlines, scores, the landscape puzzle illustration, layout and colours are taken from the frames; the claim about a 100-piece puzzle without tool calls comes from the post. The benchmark opener, the ranking scene and transitions are inferred.

## 反推 prompt

~~~text
Create a 16:9 motion-graphics explainer, about 40 seconds, presenting Jigsaw Bench, a benchmark for vision-language models. Build it in HTML/SVG and render to video. Use only the figures I give you below.

Style: strict Swiss layout. Pure white background, big tight black grotesque headlines (Archivo or similar, bold) aligned left at the same margin on every slide. Above each headline, a small letter-spaced red label. Thin grey rules, small grey supporting text, a lot of empty space. No gradients, shadows or icons. Orange belongs to Opus 5.6 and purple to GPT-6.3 Astra, used nowhere else.

Sequence:
1. Title. Label "Benchmark for vision-language models · December 2026", large "Jigsaw Bench".
2. Label "THE TASK". Headline "The model gets images of the loose pieces. Nothing else." Then loose jigsaw pieces with proper tabs and blanks scatter into the empty space, rotated at random, each carrying a fragment of a picture.
3. Label "WHY IT'S INTERESTING". Headline "Two steps of visual reasoning, one nested in the other". On the left the pieces slide together into a flat vector landscape: blue sky, yellow sun, grey snow-capped mountains, a red-brown cabin, a round tree, a lake, green hills and three small flowers, with thin white seams still showing. On the right, two entries appear as they become relevant:
   - "STEP 1 / Fit the pieces together, mentally / Shapes and picture fragments have to match up."
   - "STEP 2 / Reason about a picture it was never shown whole / What is in it, and what is next to what."
4. Label "WHAT THE TWO NEW MODELS CAN DO". Headline "Puzzles of up to 100 pieces are now within reach". Two columns:
   - Opus 5.6: "8 of 8" puzzles of about 50 pieces assembled without one error; "0.93" assembly score at about 100 pieces, previous best 0.60; "0.87" describing score, the best of 18 models
   - GPT-6.3 Astra: "0.76" assembly score at about 100 pieces, on far fewer output tokens
5. Label "JIGSAW BENCH". Very large "Not saturated yet." with a red full stop. At the bottom, "Best overall score so far: 0.78 out of 1" on the left and "jigsawbench.com" on the right.

Motion: calm and exact. Labels cross-fade in place while headlines replace each other on the same baseline. Rules draw from left to right, then the number rises a few pixels into position, then its caption fades in. Reveal one result at a time and leave each up. Puzzle pieces move on individual eased paths with small rotations and lock in without overshoot. No camera moves, no bounces.

Leave at least two seconds after each slide is complete. Make sure old text has fully gone before new text overlaps it. Minimal soft clicks as pieces lock, light neutral music, no voice-over.
~~~
