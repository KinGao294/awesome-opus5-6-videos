# Opus 5.6 video by @nanaon_7on_7on

[Original post](https://x.com/nanaon_7on_7on/status/2135326753845624912)

- **Author:** [@nanaon_7on_7on](https://x.com/nanaon_7on_7on)
- **Followers:** 255
- **Posted:** 2026-12-22 18:49 (北京时间)
- **Metrics:** 31 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface, Japanese copy, readouts, garden diorama and Earth view are read from the frames. The post says Claude was simply told to make something to show off 3D, so this detailed brief is a reconstruction; steps 2 to 5 of the lesson are not visible in the sampled frames.

## 反推 prompt

~~~text
Build an interactive 3D explainer, in Japanese, for a phone in portrait: why the winter-solstice sun is low and the day is short. One self-contained web page, Three.js, everything modelled from primitives, no image files.

LAYOUT
Top 60 percent: 3D viewport. Bottom: a flat warm-yellow (#F3D53F) panel with dark green-black rounded gothic type. A white pill toggle sits at the top right of the viewport: 「庭から」 / 「宇宙から」, active side in deep green.
Panel contents: headline 「冬至の太陽は、低くて短い」, two lines of explanation, 「戻る」 and 「次へ」 pills with a 1 / 5 counter, three live readouts (昼の長さ 9時間44分, 正午の太陽の高さ 31度, 1m棒の正午の影 167cm), then two sliders with round green thumbs: date (12月22日) and time of day, each with a circular play/pause button.

VIEW 1: FROM THE GARDEN
A round floating island with a snow-covered top, brown soil band and faceted dark rock underside. On it: a small traditional Japanese house with a snowy roof, dark eaves and glowing shoji screens, a bare tree, snow-capped conifers, a stone lantern, stepping stones, a wooden tub full of yellow yuzu, a red 1 m pole with a white tip that casts the measured shadow, and a snowman with a green bucket hat and red scarf. Soft low-poly shading, gentle snowfall. Labels 東, 南, 西 at the rim.
Draw the sun's path as a dotted arc: yellow beads for today, tiny white dots for the summer solstice, labelled 「冬至の通り道」 and 「夏至の通り道」. The sun travels along the arc with the time slider. Light direction, shadow length and sky colour follow it: pale blue day, lavender to peach dusk with an orange sun on the western rim, then night.

VIEW 2: FROM SPACE
Deep indigo sky with sparse stars. A simplified Earth with dark blue ocean, muted green land, a white axis rod at 23.4 degrees, a red dot labelled 日本 and a periwinkle ring for Japan's latitude. A glowing yellow sun behind, a thin orbit line, solstice labels. The day/night terminator must be correct for the selected date and time.

BEHAVIOUR
Compute solar altitude and day length from real formulas for about 35 degrees north; every number, arc and shadow comes from that one calculation. Drag to orbit, pinch to zoom. Time plays by default. The toggle flies the camera smoothly between views. The five steps cover: low sun today, the summer comparison, shadow length, the tilted axis, and days getting longer again. Labels always face the camera and stay legible.
~~~
