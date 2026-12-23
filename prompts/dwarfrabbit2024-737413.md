# Opus 5.6 video by @DwarfRabbit2024

[Original post](https://x.com/DwarfRabbit2024/status/2135260470919737413)

- **Author:** [@DwarfRabbit2024](https://x.com/DwarfRabbit2024)
- **Followers:** 21
- **Posted:** 2026-12-22 14:25 (北京时间)
- **Metrics:** 39 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The HUD text, extraction timer, warehouse loot and blocky character are read from the frames; the post says only that this was a one-shot result. Enemy behavior, weapon stats and the end-of-raid flow are inferred.

## 反推 prompt

~~~text
Build a complete single-player extraction shooter in the browser, in one go. Third-person, blocky voxel characters, Japanese interface. Drop into an abandoned village, search for valuables, survive, and reach an exit before the 15-minute timer runs out.

Visuals: low internal resolution scaled up with crisp pixels, but modern lighting: strong sun, long soft shadows, ambient occlusion and hazy blue mountains. Dry yellow-green grass that sways, dirt roads, boulders, acacia-like trees, broken brick walls, plaster houses with boarded windows, sandbags and a wrecked vehicle. Light falls through roof slats and leaves into dim interiors.

Player: a cube-headed character with brown hair, a purple jacket, blue trousers and an olive backpack, holding a rifle. Over-the-shoulder camera with a small crosshair that avoids clipping into walls. Standing and crouching (立ち / しゃがみ), sprint, aim, fire, reload; crouching in grass makes you harder to see.

HUD:
- top left: remaining time "残り 14:47", then exits in green with live distance, "脱出: 北の検問所 54m" and "脱出: 西の川辺 36m"
- bottom left: a body diagram that colors each injured part, HP 440/440, stamina bar, carried weight such as 8.4 / 32 kg
- bottom right: stance, large magazine count, spare magazines and loose rounds
White Japanese bitmap-style text with dark outline, no large panels.

Looting: near a container show "F: 調べる 金庫". Holding F fills a progress bar labelled 調べる. Items appear in a short pickup log, for example "拾った: 金の時計【珍しい】". Include safes, crates, locked warehouse doors, ammunition, medicine and valuables with rarity. Weight affects speed and stamina.

Enemies: armed scavengers who patrol, investigate noise, take cover, flank and lose track of you. Each body part has its own health, with bleeding and limping treated from the inventory.

Flow: title, raid, extraction countdown at either exit, then a result screen with loot value and a stash that persists. Dying loses what you carried. Add spatial gunshots, footsteps by surface, wind and birds. Tune it so a first raid is tense but winnable, and test the whole loop before finishing.
~~~
