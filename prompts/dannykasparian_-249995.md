# Opus 5.6 video by @dannykasparian_

[Original post](https://x.com/dannykasparian_/status/2135370886073249995)

- **Author:** [@dannykasparian_](https://x.com/dannykasparian_)
- **Followers:** 20
- **Posted:** 2026-12-22 21:44 (北京时间)
- **Metrics:** 1 views · 1 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Copy, figures, layout and the pixel mascot are read from the frames; the question, 10,000 markets, $300 a month and the $354,946 gap come from the post. Step 1 and step 4 are not visible, so their content is inferred, as is the animation detail.

## 反推 prompt

~~~text
Answer this with a real simulation, then turn it into a short launch-style explainer video: should you start investing at 21 or 31?

First run the numbers
- Two people each invest $300 a month until age 65. A starts at 21, B at 31.
- Simulate 10,000 markets with a 7% average real return and 15% annual volatility, inflation-adjusted. Both people live through the same market in each run.
- Report the median final value for each, total paid in ($158,400 and $122,400) and the median cost of waiting. State how you calculate that cost, and use your own computed values everywhere rather than typing them in by hand. Fix the random seed. Reference values to compare against: A about $739,015, B about $384,069, difference about $354,946.

Then make the video, 16:9, around 20 seconds, rendered from code.

Design
- Warm off-white background with a faint vignette. Tight, heavy black grotesque headlines in lowercase, with one key word in a condensed coral italic serif. Small monospaced labels with a coral dot.
- Coral for A, periwinkle blue for B, everywhere.
- A dark rounded app window with traffic-light buttons, title "21-or-31 · opus 5.6", a step label at top right and a footer: "7% real avg return · 15% volatility" and "inflation-adjusted".
- Mascot: a small coral pixel-art creature with a green sprout on its head. It hops, looks at the chart and waves.

Scenes
1. Title: "should you start investing at 21 or 31?" with "10,000 simulated markets. $300 a month." The mascot bounces below.
2. The title shrinks to the upper left. A four-part progress bar and a large italic verb name each stage, with the window on the right.
   - 01 sets up: the two people and their start ages.
   - 02 simulates: a counter races to 10,000 while paths draw from age 21 to 65 on a $0 to $2M axis. "both live through the same 10,000 markets."
   - 03 compares: two cards count up to the medians, with bars in true proportion and the amounts put in below.
   - 04 reveals: the cost of waiting ten years as one large number.
3. End card: "same $300 a month. ten years earlier." with "@dannykasparian_", the waving mascot and small print: "assumptions: 7% real avg return, 15% volatility, inflation-adjusted. not advice."

Motion: spring-based and quick, numbers use fixed-width digits so they do not jitter, the window slides gently between left and right, and each result holds long enough to read. Soft ticks for the counter and a warm chord on the reveal.
~~~
