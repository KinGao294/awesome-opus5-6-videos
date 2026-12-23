# Opus 5.6 video by @tilna_atelier

[Original post](https://x.com/tilna_atelier/status/2135310017901580769)

- **Author:** [@tilna_atelier](https://x.com/tilna_atelier)
- **Followers:** 1195
- **Posted:** 2026-12-22 17:42 (北京时间)
- **Metrics:** 410 views · 9 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The ship, tunnel combat, whale model viewer and captions come from the frames, including "C++ と GLSL だけ"; the no-engine, no-Blender Windows exe on a weak laptop comes from the post. Controls and stage structure are inferred.

## 反推 prompt

~~~text
Write a complete 3D rail shooter for Windows in C++ and GLSL only, delivered as a single exe. No game engine, no Blender, no external models, textures or audio files: generate every mesh, material, effect and sound in code. It has to run well on a weak laptop, so include a resolution scale and quality presets.

Concept: at night, a small white and red fighter attacks 天鯨 (Tengei), a 600-metre mechanical whale, flies through its interior, destroys its core and escapes as dawn breaks.

Player ship: slender white fighter with swept wings, red accents and twin blue engine flames, seen from behind.

Boss: an enormous whale of overlapping armor plates, with long wing-like fins, a broad tail, rows of round turbines in its flank and a forest of spires and towers on its back. Around 2,000 separate parts and 1.7 million triangles at full detail, with level of detail for gameplay.

Play:
- Move within the frame, aim with a reticle, rapid fire, hold to lock on to several targets and release a fan of homing lasers. Dodge roll, armor bar, score, lock multipliers.
- Interior stage: a ribbed mechanical tunnel in burning orange and black, girders crossing the path, rotating rings of lights, magenta enemy shots, teal tracer fire, thick cyan beams firing past from both sides.
- The end is a letterboxed cutscene: the broken whale trails smoke above a sea of violet clouds, the fighter banks past in the foreground, subtitle 「夜が明ける。」 / "Morning comes."

HUD: thin white lines and small type. Score top right, 装甲 and 回避 gauges bottom left, circular reticle and diamond lock markers with numbers.

Model viewer from the main menu: dark blue-grey studio backdrop, slow turntable, name 「天鯨」 with "TENGEI - LEVIATHAN 600 M", live triangle count, and a switch between 線画 WIRE, 面 CLAY and 質感 SHADED. A/D changes model, Esc goes back.

Rendering: HDR with bloom, motion blur, particles, volumetric haze, screen shake on big hits. Enemy bullets must stay readable against all that.

Also cut a 40-second trailer from in-game footage: tunnel combat with the caption 「C++ と GLSL だけ」, the viewer shot with 「全長600mの機械の鯨」 and its part and triangle counts, more combat, then the dawn scene.
~~~
