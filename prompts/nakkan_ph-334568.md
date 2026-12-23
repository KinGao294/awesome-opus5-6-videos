# Opus 5.6 video by @nakkan_ph

[Original post](https://x.com/nakkan_ph/status/2135345680877334568)

- **Author:** [@nakkan_ph](https://x.com/nakkan_ph)
- **Followers:** 30
- **Posted:** 2026-12-22 20:04 (北京时间)
- **Metrics:** 20 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Title, map, legend, stations and city totals are read from the frames; the roughly 60 percent of 249 comparable towns comes from the post. Easing, holds and frame size are inferred.

## 反推 prompt

~~~text
Make an animated map showing how the population of Tsukuba City, Japan changed town by town from 2005 to 2024. Portrait-leaning 4:5 frame, all text in Japanese. The point: the city gained 59,000 people, yet about 60 percent of its towns shrank.

DATA
Use Tsukuba City's open data, 行政区別人口表 and 統計つくば. Actual town figures exist for 2005, 2012, 2018 and 2024; interpolate between those years and say so on screen. Only compare towns that can be matched across years (249). Do not smooth over missing data; note that name and boundary changes affect the figures.

LAYOUT
White background, flat and calm like a good newspaper graphic.
- Right two thirds: the city outline in very pale green with a thin gray border, tall and irregular, stretching from Mt. Tsukuba in the north to a narrow tail in the south.
- Left column: a four-line bold headline, 5万9千人増えたつくばで、町の6割は縮んでいた. Under it the year, very large (2005年), then 市の人口 and the running total.
- Bottom left: a legend with three dots, 増えた町 in vermilion, 減った町 in blue, 変わらない町 in gray, then 円の大きさ＝人口. Below it, a small gray source note.
- Landmarks: a black triangle for 筑波山, and the Tsukuba Express line in gray with white square stations: つくば駅, 研究学園駅, 万博記念公園駅, みどりの駅. Labels have a white halo and always stay above the circles.

ENCODING
One circle per town at its location, area proportional to population, thin white outline, about 80 percent opacity, larger circles drawn behind smaller ones. Color shows change since 2005 on a continuous scale from blue through gray to vermilion, so towns drift into their color instead of switching.

ANIMATION
1. Hold on 2005 with every circle gray and the total at 200,528人, long enough to read the headline.
2. Run the years forward at an even pace. Circles grow, shrink and tint smoothly, the year ticks over, the total counts up (217,774 in 2012, 241,324 in 2019).
3. The viewer should see the rural north and south slowly turn blue while the stations heat up. The circle at みどりの駅 swells from almost nothing to the biggest on the map.
4. End on 2024 with 259,618人 and hold for a few seconds.

No camera movement, no sound effects, no 3D. All motion must come from the data. Check that every total equals the source figure and that no label is covered at any frame.
~~~
