# Opus 5.6 video by @KizetsuInvestor

[Original post](https://x.com/KizetsuInvestor/status/2135370273776140665)

- **Author:** [@KizetsuInvestor](https://x.com/KizetsuInvestor)
- **Followers:** 81
- **Posted:** 2026-12-22 21:42 (北京时间)
- **Metrics:** 19 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Layout, captions, code card and counters are from the frames; the "what if it had survived to 2026" premise, Rattle, six proven laws, 27,696 rooms and one-day build come from the post. Details of the laws beyond the one shown on screen are inferred.

## 反推 prompt

~~~text
Simulate Kowloon Walled City as if it had never been demolished and had kept growing until 2026, and prove that it never breaks its own rules. Then make a short 4:5 Japanese explainer video about it.

Simulation, written in Rattle, a language that can prove properties of a program before it runs:
- residents apply year by year to add rooms on top of, beside and over existing ones
- define six laws of the city, for example that rooms must be supported, rooms cannot overlap, access must remain, and nobody's action may reduce another person's money
- write each law as a specification and prove that every accepted step keeps all of them. Applications that break a law are rejected and counted
- run to 2026, log the year, rooms and rejections, and export the result. The target is tens of thousands of rooms and zero violations

3D view, driven by the exported data and not by hand placement: a dense block of stacked mismatched rooms with balconies, cages, laundry, pipes, air conditioners, shop lights at street level, rooftop antennas and visible lit interiors with furniture and people. Set it in modern Kowloon using OpenStreetMap buildings, with towers, dark parks, red double-decker buses and mountains behind. Dusk light moving to night, thousands of small warm and cool windows. Credit "周りの街 © OpenStreetMap contributors" whenever the map is visible.

Video design: dark navy background, extra-wide heavy display type, "Claude Opus 5.6" in orange, "Rattle" in light blue, a white × between them, headlines in off-white. The header stays at the top, picture in the middle, data at the bottom.

Scenes:
1. "AIが1日で書き、数学で証明した街". Aerial orbit while the city grows. Below, a big year counter, rooms in white, rejections in orange, and the line "住人が建て増しを申請し、法律に反するものは却下". The counters are synced to the rooms appearing.
2. "AIが書いた法律をわざと壊してみる". A code card shows the "unrobbed" function, commented as never reducing other people's money. The checker runs and shows a large blue "合格". Then change one line on purpose, run it again and show the failure in orange with the reason.
3. "27,696部屋まで育って法律違反は0件". Slow lateral move close to the facade at night, so individual rooms can be seen.
4. End card over the darkened city: both names large, "6つの法律も、証明も、3Dのコードも、1日で書いた".

Keep motion calm and factual: smooth camera, clean cuts, numbers that tick rather than bounce. Use only figures produced by the actual run, and never claim a proof that did not pass the checker.
~~~
