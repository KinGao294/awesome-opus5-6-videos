# Opus 5.6 video by @karou2rikon

[Original post](https://x.com/karou2rikon/status/2135285461413490826)

- **Author:** [@karou2rikon](https://x.com/karou2rikon)
- **Followers:** 5067
- **Posted:** 2026-12-22 16:05 (北京时间)
- **Metrics:** 404 views · 15 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The app panel, Japanese labels, four stages, battery meter and obstacles are all visible in the frames; the post only says it is an Opus 5.6 mini-game that feels slightly off. Exact speeds, scoring and stage lengths are inferred.

## 反推 prompt

~~~text
Add a mini-game to my virtual cat app "にゃっとルーム". It lives in the "あそぶ" tab beside "ふれあう" and "もようがえ", and is called "おでかけロボ（β）". It is a one-button side-scrolling runner in which my black cat rides a robot vacuum out of the house and across the world.

App shell: warm cream modal, brown rounded Japanese type, paw icon next to the title, white rounded close button, pill tabs with the active one in sage green. Below: a "‹ ゲーム一覧" back button, the game title, and a pill on the right showing the current area and distance, e.g. "おへや · 40 m". The game canvas is a rounded rectangle in the center. Under it, a bold status line "押すとジャンプ" and the help text "画面を押すとジャンプします。物にぶつかると電池がへり、電池をとると回復します。"

Art: crisp low-resolution pixel art with nearest-neighbor scaling and flat color bands. The cat is a small black silhouette with green eyes sitting on a flat, pale green-white robot vacuum. Its tail and ears bounce with the ride, and it leans on jumps.

Stages change with distance through a short scrolling transition:
- おへや: striped cream wallpaper, wood paneling, windows with red curtains, wall clock, framed cat portrait, cabinets and lamps. Obstacles: stacks of books, a red paw cushion.
- もり: layered green trunks, leafy canopy, fireflies, eyes blinking in a tree hollow. Obstacles: stumps.
- くものうえ: blue sky, big rainbow, a floating island with a tiny house, a cloud floor. A smiling star to deal with.
- すなはま: banded sea, sun, sailboat, palms, a striped parasol. Obstacles: sand castles.

Rules: click, tap or press space to jump, with a slightly higher jump when held. Some furniture can be landed on. The battery icon at top left is the life bar: it drops on collision with a short blink and recovers when a battery item is collected. When it is empty the vacuum rolls to a stop and the status line changes to "電池が切れました"; the next press restarts.

Use three parallax layers per stage, fair obstacle spacing that tightens slowly, forgiving hitboxes, a short jump buffer and coyote time. Fixed timestep so it plays the same on every display. Keep the mood cozy, never frantic.
~~~
