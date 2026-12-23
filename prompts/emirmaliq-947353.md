# Opus 5.6 video by @emirmaliq

[Original post](https://x.com/emirmaliq/status/2135273443490947353)

- **Author:** [@emirmaliq](https://x.com/emirmaliq)
- **Followers:** 1114
- **Posted:** 2026-12-22 15:17 (北京时间)
- **Metrics:** 83 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Interface copy, percentages, controls and landscape are read from the frames. The post gives the goal: show where Bishkek's winter smog comes from, why it gets trapped and what measures would change. The library and the simulation details are inferred.

## 反推 prompt

~~~text
Build an interactive 3D web page that explains the winter smog in Bishkek: where it comes from, why it stays, and what would reduce it. Use Three.js with real elevation data for the terrain. Then record a 30-second walkthrough of it.

Scene: the city on its flat plain as a wide carpet of low buildings and street grid, with the snowy Ala-Too mountains rising steeply behind. Main roads, a power plant with red-and-white striped chimneys, and small dark labels for places such as "Bishkek Arena" and "Ala-Archa". The full day cycle works: night with orange road lights and scattered windows, hazy dawn, blue afternoon.

Smoke: a volumetric layer that sits low over the city and gets thicker or thinner with the data. It is held under a temperature inversion and blocked by the mountains; show it pooling and failing to escape. Three view modes: "Smoke by source" (tinted by origin), "As you see it" (realistic grey-brown haze that swallows the mountains), "Dirtiest areas".

Right panel, dark rounded card, titled "What helps most?":
- big daily average PM2.5 number in µg/m³, orange above the WHO guideline, green within it
- stacked bar by source: stoves, traffic, from outside the city, road dust, boiler houses, factories and landfill
- Typical day / Frost / Windy tabs
- toggles, each with its effect and a colored bar: homes without coal −34%, newer vehicles −30%, warmer homes −11%, 30% fewer car trips −11%, washed roads −6%, boiler houses on gas −3%, power plant on gas under 1%
- a "Switch everything on" button that becomes "Reset everything", and an expandable weather section

Bottom bar: play button, clock, current value, and a 24-hour stacked area chart with a draggable time marker. When measures are on, keep the original level as a dashed line.

Toggling anything updates number, bar, chart and smoke together over about a second. Combined effects must not simply add up. State clearly that these are model estimates and list sources.

Walkthrough: night flyover with the title "Where does Bishkek's smog come from?", then smoke colored by source at 16:00 with 43 µg/m³, then "And everything at once?" as all toggles go on, the value falls to 11 and the mountains come out clear. End on the clean view without UI.

White rounded sans type, off-white pills, calm camera.
~~~
