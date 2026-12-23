# Opus 5.6 video by @wisdom1courag

[Original post](https://x.com/wisdom1courag/status/2135315398027620525)

- **Author:** [@wisdom1courag](https://x.com/wisdom1courag)
- **Followers:** 4
- **Posted:** 2026-12-22 18:03 (北京时间)
- **Metrics:** 5 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The arena, skill titles, effects and HUD come from the frames; the three-slash combo, sword-mark detonation, custom C++/OpenGL engine and kimodo-generated motion come from the post. Damage values and exact timings are placeholders.

## 反推 prompt

~~~text
In my own C++/OpenGL engine, implement a complete attack skill set for a sword cultivator, called 「照雪剑诀」 (Snow-Lit Sword Art), and record a showcase video. The character stays an untextured grey model for now. Get motion, rhythm and impact right first. Body animations are generated with kimodo; import, trim, blend and retime them.

Core loop: basic slashes build sword intent (剑意) and leave sword marks (剑痕) on enemies and ground; a sword-qi skill then detonates all marks at once.

Skills:
- Three-hit combo: three clearly different slashes with rising weight. Each hit adds one intent and leaves a thin glowing cut.
- 长虹 (Long Rainbow): draw the sword back to charge, then release a tall crescent of sword light that runs along the ground. Each stored intent makes it wider and longer. It triggers every mark it crosses, in sequence.
- A quick repositioning step that can cancel recovery.
- Ultimate 一剑天来 (One Sword from Heaven): raise the sword to the sky, clouds open and the light turns dusky red; a colossal translucent sword plunges into the platform. The impact point becomes a circular sword array with a ring of upright light blades. Two breaths later, all of them erupt together.

Impact: clear anticipation, fast strike, readable follow-through. Hit stop of a few frames scaled to the hit, directional camera kick, enemy flinch, stagger and knockback, sparks and snow blown outwards, cracks that stay in the stone. Effects follow the actual blade path, with crisp bright edges, a soft inner gradient and quick dissipation. Never cover the character's silhouette.

VFX palette: icy white-cyan on a muted world, tiny star-like motes, no rainbow colors.

Arena: a round stone platform above a sea of clouds, patchy snow on carved paving, broken railings, small stone lanterns with warm light, giant swords planted at the edge, layered blue-violet mountains. Low cold sun, long shadows. Several dark grey training enemies with health bars and damage numbers.

Showcase video, 16:9, about 45 seconds:
1. title card: the figure holds the sword upright at left, brush-calligraphy title at right, subtitle 「剑修攻击技能 灰模演武」
2. each skill from a cinematic side angle, its name in vertical calligraphy at left and a one-line explanation at the bottom
3. the same skills in real play from an elevated camera, with HUD: intent pips, resource bar and five round skill icons with cooldowns
4. the full combo ending in the ultimate

Expose timing, hit stop, shake and colors as tunable data. Check for foot sliding, sword-hand separation and trails that lag behind the blade.
~~~
