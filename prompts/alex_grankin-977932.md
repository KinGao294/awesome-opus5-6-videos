# Opus 5.6 video by @alex_grankin

[Original post](https://x.com/alex_grankin/status/2135300561389977932)

- **Author:** [@alex_grankin](https://x.com/alex_grankin)
- **Followers:** 1633
- **Posted:** 2026-12-22 17:05 (北京时间)
- **Metrics:** 43 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The base prompt is shown on screen: "Make a 3D animation of a rocket launching, the booster separating, and the booster flying back to land on a ship at sea." The text below is an inferred expansion based on the Opus 5.6 panel, not the prompt that was actually run.

## 反推 prompt

~~~text
Make a 3D animation of a rocket launch in which the booster separates and flies back to land upright on a ship at sea. Run it in the browser with Three.js, one self-contained file, procedural geometry only, 16:9.

Vehicle: slim white two-stage rocket with a dark interstage, four grid fins near the booster's top, folded black landing legs at its base, nine small engines, subtle soot and panel lines. The landing vessel is a flat dark drone barge with a target circle, orange edge line, side walls, equipment boxes and a red mast light.

Sequence, as a continuous mission
1. Liftoff from a coastal pad with growing smoke, then ascent through thin cloud.
2. Stage separation: engines cut, a visible gap opens, the upper stage ignites and leaves.
3. The booster flips with cold-gas puffs, performs a short boostback burn and deploys its grid fins.
4. Descent through haze: a tiny vertical body with a fading vapour trail.
5. Landing burn: a narrow flame points down, toward the sea. The four legs unfold late.
6. Touchdown: exhaust hits the deck and spreads sideways as white dust, the legs compress, the engine cuts.
7. Booster home: the smoke clears and a slow orbit shows the scorched booster standing on the barge in gentle swell.

Orientation is critical: engines always at the bottom during descent and landing, flame leaving the nozzles away from the body, velocity slowing smoothly to zero exactly at deck height. The booster then moves with the ship. Drive altitude, speed, attitude, throttle and effects from a single timeline so they cannot disagree.

Camera: long-lens tracking on ascent and descent, a sea-level view with the barge entering the bottom of the frame, a medium shot for touchdown, then an easy arc. Always keep the booster readable against the sky.

Look: soft daylight, pale blue to lavender sky, realistic rippling ocean, atmospheric haze, restrained bloom. Minimal interface: phase name at the lower left ("Landing burn", "Legs down", "Touchdown", "Booster home"), altitude and speed at the lower right, and a thin progress line with stage markers that can be scrubbed.

Capture a frame at each phase and confirm direction, scale and contact before finishing.
~~~
