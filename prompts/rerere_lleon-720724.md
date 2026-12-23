# Opus 5.6 video by @rerere_lleon

[Original post](https://x.com/rerere_lleon/status/2135344924459720724)

- **Author:** [@rerere_lleon](https://x.com/rerere_lleon)
- **Followers:** 113
- **Posted:** 2026-12-22 20:01 (北京时间)
- **Metrics:** 17 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. All labels, figures, the map and both routes are read from the frames; the post itself only says Opus 5.6 is amazing. The brand of the 21,754 stores is not visible in the frames, so it is left as a placeholder, and the timing is inferred.

## 反推 prompt

~~~text
Make a vertical data animation (9:16) that visits every store of [a nationwide Japanese convenience store chain] twice: once by the shortest route you can find, once by a deliberately terrible long one. All on-screen text in Japanese.

DATA
Use real store coordinates from All The Places (CC0), Overture Maps Foundation and OpenStreetMap, with Natural Earth outlines. Keep the stores whose position can be confirmed (21,754 of 21,982 official stores) and say so in the footer. Distances are straight lines, including over sea. Compute both routes for real; every number on screen must come from the actual path.

BASE LAYOUT
- Near-black navy background, Japan in slate gray filling the frame diagonally, faint prefecture detail, every store a tiny pale dot so the cities already show as clusters.
- Small red-and-white markers for スタート in northern Hokkaido and ゴール in Okinawa.
- Upper left: large route title, one-line subtitle, 通った店 counter "n / 21,754店", 移動した距離 in km, and いま with the current prefecture. Bold clean sans-serif with tabular digits.
- Lower right: a thin-bordered inset box.
- Bottom: a thin progress bar, then the small gray source credit.

PART 1: 最短ルート (mint green)
Subtitle 近い店へ、近い店へとつなぐ. Start with a nearest-neighbor tour and improve it.
- A glowing white head draws the line. The line color shifts along the trip from sky blue in Hokkaido through teal to lime green.
- The inset is a zoomed live map titled 拡大 with a scale bar, matching a small white rectangle on the main map. Begin one store at a time (1店ずつ表示, 5km scale), then speed up hard (早送り, 50km scale) as dense city tangles fill in.
- The route crawls down the country and ends in Okinawa.

PART 2: 最長ルート (coral red)
Subtitle 毎回、遠くの店へ飛び続ける. Same start and goal, but each hop goes to a faraway store.
- Reset the map. Show the first hops slowly, as long straight beams crossing half the country.
- The inset becomes a stats card: いまの移動 with prefecture → prefecture and its km, the average hop beside the shortest route's 1.5km in green, and how many km remain until this route passes the entire shortest route.
- When it passes it, after only 48 stores, highlight that line in a dark red strip.
- Accelerate until thousands of translucent lines pile up additively into a bow-tie of purple, magenta and orange, brightest where they cross in central Japan.
- End on ゴール！ with 21,754 stores and 13,530,408 km, and hold so the shape and the total can be read.

MOTION
Fixed main camera. Ease the speed ramps, count numbers continuously, never let the glow hide the labels. The joke is the contrast in scale, so keep both parts in exactly the same layout.
~~~
