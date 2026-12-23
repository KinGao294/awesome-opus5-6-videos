# Opus 5.6 video by @aeshieru

[Original post](https://x.com/aeshieru/status/2135284665703383270)

- **Author:** [@aeshieru](https://x.com/aeshieru)
- **Followers:** 2
- **Posted:** 2026-12-22 16:01 (北京时间)
- **Metrics:** 357 views · 4 likes · 2 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Boss names, HUD, attack prompts and shape icons come from the frames; Godot, T3 Code, the draw-shapes hook and the split between Astra art and Opus combat come from the post. Exact damage rules and timings are inferred.

## 反推 prompt

~~~text
Build a 2D side-view soulslike boss game in Godot 4 where I attack by drawing shapes. The painted art (backgrounds, boss parts, hero sheets, menu portraits) is supplied by another model in the assets folder. You own animation, combat, game feel and UI. List any missing asset instead of substituting a rough placeholder silently.

Core idea: hold the left mouse button to slow time slightly and draw; release to cast. Right mouse cancels. Each boss part is broken by a specific shape shown under its name: triangle for wings, circle for halo, square for hands. Every part needs several correct shapes, and its icons cross off as it breaks. Recognition must be forgiving about size, speed, direction and wobble, but never confuse the three shapes. Draw a glowing trail and give clear feedback on success and failure.

Movement: A/D move, Space jump, Shift dash with brief invulnerability, F heal using limited flasks, Esc pause. Five red diamond health gems, a Focus bar that drawing consumes.

Main fight, "The Unfinished Saint": a ruined gothic cathedral with an enormous blue rose window, candles, climbing roses and gold threads across the ceiling. The boss is a towering porcelain angel, cracked and gold-trimmed, with white wings, a thorned halo, a violet light in the chest and huge separate hands. Rig her in parts so wings, head, arms and fingers breathe and move independently.

Attacks are telegraphed with a name and an instruction at the top of the screen, for example:
- Judgment: "Move twice, then jump"
- Double Peal: "Jump the waves from both sides"
- Every Hand: "Turn back, out of both rings"
Also mark danger zones on the floor. Every hit must be avoidable by reading the animation alone.

Phase two, "The Unstrung Saint": strings snap, broken parts stay broken, the window shifts to green and gold, the body sinks into violet shadow, and detached arms stalk the arena by themselves.

Menu "Boss duels": three illustrated cards, Sister Toll (The Cold Kiln, a burning bell), Diver in Amber (The Hanging Baths, a brass diving suit) and The Unfinished Saint (The East Window), with Full fight and Second phase buttons and full keyboard navigation. Duels never change the saved journey.

UI: near-black plum panels, thin borders, elegant serif names, small readable sans for hints. Feel: hit-stop, dust, porcelain shards, short camera shake, low bells and choir. Add automated tests for shape recognition and phase changes, then playtest each fight for fairness.
~~~
