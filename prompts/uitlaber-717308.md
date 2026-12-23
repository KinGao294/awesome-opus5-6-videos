# Opus 5.6 video by @uitlaber

[Original post](https://x.com/uitlaber/status/2135347476110717308)

- **Author:** [@uitlaber](https://x.com/uitlaber)
- **Followers:** 36
- **Posted:** 2026-12-22 20:11 (北京时间)
- **Metrics:** 2 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post only says "Opus 5.6 awesome", so everything here is read from the gameplay frames: Russian HUD, player and kill counts, storm timer, weapons and robots. The engine, controls beyond the visible key hints, and storm rules are inferred.

## 反推 prompt

~~~text
Build a top-down 3D battle royale shooter that runs in the browser, for one player against 13 AI bots, with a full Russian interface. Three.js or Babylon.js, all models made in code in one consistent style. It must be a complete playable match, not a prototype.

Setting: a salvage outpost on a desert planet. Pale rippled sand, faceted orange sandstone rocks, rust-red walls and thick pipes with grey clamps, crashed white-and-orange spacecraft with big ribbed engines, landing pads, hazard-striped barriers, sandbag rows, crates. Chunky low-poly forms with clean bevels, painted edge wear and hand-painted looking color. Strong low sun and long crisp blue-grey shadows.

Characters: compact, heavy combat robots with round helmets and big shoulders. The player is red and white, enemies teal and white. They lean into movement, recoil when shooting, and burst into parts, smoke and a loot box when destroyed.

Camera: high angled view, about 55 degrees, following the player with slight look-ahead toward the cursor. Areas the character cannot see, behind rocks and walls, fall into dark shadow and hide enemies.

Gameplay:
- WASD to move, mouse to aim, two weapons on 1 and 2 with magazine and reserve ammo, such as a plasma rifle and an SMG
- hold G to aim a grenade with a visible arc and release to throw; show "Нет траектории" when blocked and let right mouse cancel
- F heals with a medkit, E picks up loot such as "Энергоячейка"
- shield, health and energy are separate bars; energy powers a dash and recovers over time
- low walls give cover and can be damaged, crates and pods hold loot of different rarity
- a sandstorm closes in when the "ДО БУРИ" timer ends and drains the "КОНДИЦИЯ" stat outside the safe zone
- bots loot, take cover, flank, retreat to heal and fight each other; they obey the same vision limits

HUD: dark rounded panels with thin amber outlines. Alive and kill counters top left, match timer, storm countdown and minimap top right. Bottom left has a robot portrait, three colored bars and slots with item icons, counts and key labels. Small name-free health bars above robots, floating icons above loot.

Feedback: bright tracers and beams, muzzle light, impact sparks, sand puffs, small camera shake, clear hit and shield-break sounds. Add start, victory and defeat screens with statistics and an instant restart. Hold 60 fps and play several full matches to balance it.
~~~
