# Opus 5.6 video by @catocino_

[Original post](https://x.com/catocino_/status/2135283777077227955)

- **Author:** [@catocino_](https://x.com/catocino_)
- **Followers:** 1143
- **Posted:** 2026-12-22 15:58 (北京时间)
- **Metrics:** 21 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mission text, HUD, rider on a twin-engine craft, black hole and glowing node network come from the frames, which are heavily compressed. The post only says this was a first version made in roughly an hour; controls and later missions are inferred.

## 反推 prompt

~~~text
Build a first playable version of a 3D space action game for the browser in Three.js. Title of the opening mission: "Rob the apocalypse". Run it locally with a dev server and get it fully playable from start to finish before polishing.

Premise: you are a scavenger trapped inside a dead machine the size of a solar system, with a black hole at its heart. Your ship's AI, S.C.R.A.P., talks to you over the radio in a dry, sarcastic voice. First line: "Good morning, boss. We're trapped inside a machine the size of a solar system, and you left the headlights on. Six anti-gravity fragments ahead. Let's rob the apocalypse."

World: dark teal and rust-brown space, full of debris and broken megastructure. Glowing turquoise nodes are linked by thin light beams into a huge web you fly through. A black hole with a blazing white-gold accretion ring dominates one side of the sky. A long, ramshackle settlement of stacked containers and lights, the Drift, floats in front of it, with a damaged fuel barge nearby.

Player: third-person view of an astronaut in a cream suit riding a small patched-together craft, orange and red panels, two big round engines with hot yellow exhaust. Flight has inertia: thrust, strafe, roll, boost and brake. The body leans, engines swivel, and near the black hole gravity visibly bends your path.

Mission 1, The Drift:
1. Collect 6 anti-gravity fragments; fly close and they come to you.
2. Harpoon the fuel drone or tank and tow it to the dock without smashing it. The cable has real tension.
3. Protect the Drift: a first wave of machine raiders.
4. Second wave: they go for the habitat rings. The Drift has its own health bar.
Finish with a short scoring screen.

HUD: salvaged-label look, cream and orange tags with bold condensed type. Objective, hint and counter top left. Bottom left, four segmented bars for Hull, Shield, Boost and Bolts, each with its own color. Speed in large numerals bottom right, fragments and score beneath. Radio subtitles in a dark box at bottom center with an orange speaker tag. Mission title appears in huge stencil lettering, then clears. Mark off-screen targets at the edge.

Controls: mouse to aim, WASD, Space and Ctrl for up and down, Shift boost, left click fire, right click harpoon, Esc to release the cursor. Add checkpoints and a pause menu.

Feel: speed streaks, camera lag, hit flashes, chunky explosions, synthesized engine and weapon sounds, a tense low synth score. Keep enemies and pickups readable against the busy background. Use instancing for debris and hold 60 fps.
~~~
