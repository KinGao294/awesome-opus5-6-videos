# Opus 5.6 video by @tetumemo

[Original post](https://x.com/tetumemo/status/2135341527664894012)

- **Author:** [@tetumemo](https://x.com/tetumemo)
- **Followers:** 54294
- **Posted:** 2026-12-22 19:47 (北京时间)
- **Metrics:** 435 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface, times, ship counts, tide readings and captions come from the frames; the post describes the series as a TV-special-grade 3D recreation of Dan-no-ura and says its prompt is in a quoted post, which was not consulted here. Controls and data handling are inferred.

## 反推 prompt

~~~text
Recreate the naval Battle of Dan-no-ura (1185) as an interactive 3D documentary in the browser, at the level of a prime-time Japanese history special. Single page, Three.js, all models procedural. Japanese UI, designed for a vertical phone screen first.

Scene: the Kanmon Strait between Honshu and Kyushu, with a recognizable coastline, forested hills, beaches with small huts, and a narrow channel of moving water. Several hundred wooden warships with oars, crew and flags: white for the Genji, red for the Heike. Use instancing so both fleets are really there, starting at about 840 and 500 ships.

The tide is the main character. Water flow, ship drift, foam and on-map arrows all use one current value that changes over the day. Ships row with or against it, keep spacing, bob on waves, leave wakes, exchange volleys of arrows, and drop out as losses mount.

Timeline:
- 午前6時40分頃: misty gray dawn, high aerial view over the strait, labels for fleet positions, title fading over the landscape.
- 正午すぎ: bright midday, teal water. The current runs east and the Heike push the Genji back. Caption tag 「平氏の攻勢」, line 「潮に乗り、源氏をじりじり押し戻す」.
- 午後3時10分頃: pale yellow light, low camera between the ships. The current has turned west. Tag 「源氏の反撃」, line 「今度は、源氏が潮に乗る」. Name labels for 源義経 and 平知盛 attached to their ships.
- 午後4時20分頃: red sunset, purple waves, fallen red flags on the water. One lone imperial ship labeled 「御座船 安徳天皇・二位尼」. Tag 「平家物語」, line 「波の下にも都のさぶらふぞ」, with a small explanation below. Treat this moment quietly, with no graphic depiction.

HUD:
- top bar with 壇ノ浦 on the left and the time on the right
- mini-map at top left with red and white dots for the fleets and a current arrow
- panel at top right: semicircular tide gauge, orange for west and turquoise for east, needle and speed in knots, a dotted needle marked 「点線＝近年の推定」, and a white/red bar with remaining ship counts
- captions at lower left in large white Mincho with a small colored tag
- bottom bar: pause, timeline with chapter ticks, speed (1x/2x/4x), 音, 自由視点, 史料註

Camera: directed crane, tracking and water-level shots by default; 自由視点 lets the user orbit freely and then return to the directed cut. 史料註 opens notes that separate what comes from chronicles, what is modern estimate, and what is dramatized. Ship counts and the tide theory are disputed, so say so.

Sound generated in code: waves, oars, distant shouts, taiko and biwa. Fades between chapters. Keep it smooth on a phone by reducing detail with distance.
~~~
