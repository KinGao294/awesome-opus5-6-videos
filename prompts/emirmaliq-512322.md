# Opus 5.6 video by @emirmaliq

[Original post](https://x.com/emirmaliq/status/2135282880469512322)

- **Author:** [@emirmaliq](https://x.com/emirmaliq)
- **Followers:** 1114
- **Posted:** 2026-12-22 15:54 (北京时间)
- **Metrics:** 50 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Bishkek landscape, smoke colors, control panel, percentages and Russian copy come from the frames; the post only says that a walk in the 'fresh' air suggested the task and links to a live version. The underlying model and data handling are inferred.

## 反推 prompt

~~~text
Build an interactive 3D web page in Russian that explains where Bishkek's winter smog comes from and lets people test what would reduce it. Working title: "Откуда берётся смог в Бишкеке?" Then record a 30-second demo video of it.

3D scene: the real geography of Bishkek seen from the north. A flat city grid of thousands of tiny buildings, avenues drawn as strings of lights, a power plant with a striped red and white chimney and drifting steam, and behind it the huge snowy wall of the Ala-Too mountains built from open elevation data. Small dark labels mark places such as "Бишкек Арена" and "Ала-Арча". The time of day changes the light from glittering night to pale winter afternoon.

Smog: a volumetric layer trapped low over the city, its density tied to the current PM2.5 value. At high values the mountains fade behind a beige veil and the sun turns into a dull orange disc. When the air is clean, the sky is blue and the ridges are sharp. This change is the main emotional effect.

View modes: "Откуда дым" colors the smoke by source, "Как в жизни" shows it naturally, "Где грязнее" shows a district map. Add zoom buttons and "На весь экран".

Right panel, dark and rounded, titled "Что поможет больше?":
- A large number with its unit, such as "43 мкг/м³ за сутки, выше ориентира ВОЗ", orange when above the guideline and green when within it.
- A stacked bar by source: печи 15, транспорт 14, внешний фон 8, дорожная пыль 4, котельные 1, заводы и свалка 1. Add a line that expresses the risk in cigarettes per day.
- Weather tabs: Обычно, Мороз, Ветрено.
- Toggles, each with its effect: Дома без угля −34%, Обновить автопарк −30%, Утеплить дома −11%, На 30% меньше поездок на машине −11%, Мыть дороги −6%, Котельные на газе −3%, ТЭЦ на газе меньше 1%.
- A button "Включить всё", which becomes "Сбросить всё". Effects must combine by source and not simply add up: all measures together bring 43 down to about 11.

Bottom timeline: a play button, the hour, the current value, and a 24-hour stacked area chart by source with a draggable marker. After measures are enabled, keep the old level as a dashed line.

Design: warm off-white pills on dark translucent surfaces, a bold modern Cyrillic grotesk, orange for stoves, violet for transport, pink for boilers. Works on phones. Cite sources, state the assumptions, and mark the model as an estimate.

Demo video: fly over the city at night with the title question, show the colored smoke in daylight, ask "А если включить всё?", click the button, then hide the panel and hold on the clear mountains. Keep the page address in a pill at the upper left.
~~~
