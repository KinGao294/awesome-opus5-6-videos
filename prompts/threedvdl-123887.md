# Opus 5.6 video by @threedvDL

[Original post](https://x.com/threedvDL/status/2135314793364123887)

- **Author:** [@threedvDL](https://x.com/threedvDL)
- **Followers:** 25
- **Posted:** 2026-12-22 18:01 (北京时间)
- **Metrics:** 21 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The map style, title card and resources caption come from the frames; the counts of 3,231 hexes, 161 cities and counties, 22 lenses and the usaciv inspiration come from the post. Interface controls not visible in the frames are inferred.

## 反推 prompt

~~~text
Build "Korea Civ": South Korea drawn as a strategy game map, in the browser. Inspired by Karpathy's usaciv, adapted for a much smaller country. Then make a short 16:9 trailer that flies over it.

Map:
- Cover the country with about 3,200 hexes, using real geography: coastline, islands, terrain, land cover, rivers, city and county borders. Group them into the 161 cities and counties. Document data sources and state where positions are approximate.
- Forested mountains are dark green hexes with small ridge and tree glyphs; farmland is yellow-green with field dots; urban hexes fill with clusters of tiny white and grey towers whose density follows population, so greater Seoul reads as one large white mass around the Han River.
- Rivers are light blue lines that follow hex edges or centers naturally and widen downstream. Roads and rail are thin pale lines. Municipal borders are fine tan lines along hex edges.
- Sea is painted in teal-to-navy hexes that darken with depth, with a soft bright glow along the coast and faint wave marks. Neighboring land outside the scope is flat, muted brown. The northern border is a thin red line.
- 105 resources and wonders as small round icons: steel, shipyards, reactors, temples and so on.

Interaction: smooth pan and zoom from the whole country to a single city, with detail appearing by zoom level. Hover shows the hex and its municipality; click opens a compact panel. A lens menu recolors the map by 22 datasets such as population, age, industry, elevation and energy, each with a legend, unit, year and source. Search by Korean or English name.

Style: hand-painted board game feel, calm and readable, not photoreal. Titles in an elegant classical display serif, small text in a humanist sans. Signature element: a red seal stamp with a single white Hangul character, different for each section (한, 쇠...).

Trailer, about 30 seconds: open on the darkened full map with the 한 seal, "KOREA CIV" and "South Korea, drawn as a strategy game map". Glide down to Seoul and the Han River, then along the east coast, with lower-left captions such as "105 resources and wonders / Steel, ships, reactors, temples / Positions are approximate". Show two or three lenses sweeping across the hexes, finish over Busan and the southern islands, then the URL. Slow eased camera, no shaking.

Render with WebGL or canvas, cached by tile, at 60 fps. Keep the code small and verify borders, names and counts against the source data.
~~~
