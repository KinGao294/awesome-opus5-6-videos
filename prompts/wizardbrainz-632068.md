# Opus 5.6 video by @wizardbrainz

[Original post](https://x.com/wizardbrainz/status/2135281094811632068)

- **Author:** [@wizardbrainz](https://x.com/wizardbrainz)
- **Followers:** 963
- **Posted:** 2026-12-22 15:47 (北京时间)
- **Metrics:** 3367 views · 9 likes · 1 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The title Moon Wrecker, HUD, combo counter, wave timer and swinging moon come from heavily compressed frames, so fine detail is uncertain; the post only claims that Opus 5.6 solves casual game development. Enemy types and upgrades are inferred.

## 反推 prompt

~~~text
Make a casual browser game called "Moon Wrecker". It is a survivors-style arena game with one twist: my only weapon is the moon, which I swing around on a chain like a wrecking ball and hurl into crowds of monsters. One run lasts about five minutes. Everything is generated in code.

Core feel: my small, bright orange character runs around while the big, pale, glowing moon follows with real weight and momentum on its tether. Running in curves makes it swing faster. Holding the mouse button winds it up in a circle around me, shown by a glowing ring on the ground; releasing hurls it in the aimed direction, after which it is pulled back. The faster it moves, the more damage it does and the farther enemies fly. This has to feel great before anything else is added: hit-stop on big impacts, screen shake, squash, a pale curved trail, white-gold starburst rays, dust and small craters.

World: a moonlit fantasy field in deep teal and blue, seen from an angled top-down view, with soft mist, tufts of grass, rocks that can be smashed and a violet tint as the night goes on. The moon is the main light source, so the ground brightens around it as it passes.

Enemies: swarms of little dark purple and indigo creatures with glowing eyes. Types: runners, a slow tank, a splitter, a ranged one, and elites marked by a golden ring. They bowl into each other when struck and chain hits count. Bosses arrive at fixed points on the timer.

Combo: consecutive kills raise a big multiplier at the right edge, from x15 to beyond x180. It grows, heats from cream to red-orange and shakes as it climbs. Words such as "BOWLED" and "BONK!" pop up at the point of impact.

Progress: defeated enemies drop cyan sparks that fly to me and fill a thin bar across the top edge. On level up, choose one of three cards: heavier moon, longer chain, second small moon, shockwave on landing, burning trail, magnet, dash charge. Collected upgrades appear as small round icons at top left under the level number.

HUD: survival time at top center with a slim progress line toward the next boss, kills and coins at top right, and at bottom center a moon icon showing charge, a pink-red health bar with numbers, and two round ability buttons with their keys.

Title screen: the logo "MOON WRECKER" in chunky cream and lilac letters, with the moon as one of the Os, over live gameplay in which a short tutorial already works: "Hold to spin, release to hurl it". "Press any key" starts at once.

Controls: WASD plus mouse, gamepad, or one-thumb touch. Handle several hundred enemies at 60 fps with instancing and a spatial grid. Synthesized sounds: deep thuds, rising pitch with the combo, light bouncy music. End screen with time, kills, best combo and an instant retry.
~~~
