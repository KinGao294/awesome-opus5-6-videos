# Opus 5.6 video by @prajwalworld

[Original post](https://x.com/prajwalworld/status/2135315540898124243)

- **Author:** [@prajwalworld](https://x.com/prajwalworld)
- **Followers:** 8
- **Posted:** 2026-12-22 18:04 (北京时间)
- **Metrics:** 26 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The stage, bead sculpture, shadows and captions come from the frames; the 66-million-year opening, Blender and the claim that shadows are real come from the post. The first silhouette is caught mid-turn, so a dinosaur is inferred from the date.

## 反推 prompt

~~~text
In Blender, using Python, create one rigid sculpture that casts three different recognizable shadows as it turns, and film it as a short piece about time. Portrait 4:5, about 20 seconds, loopable.

The object: a floating cloud of thousands of small glassy, metallic beads in rose, copper and pearl. Seen directly it looks like an abstract, sparkling figure. Lit from three different directions around the vertical axis, its shadow becomes:
- 66 million years ago: a dinosaur in side view
- 300,000 years ago: a standing human waving with one raised arm
- today: a rocket lifting off, with round porthole, fins and exhaust clouds

How to solve it: draw three clean silhouettes of equal height, place them on planes at different angles, and compute the set of points whose projection falls inside all three (a shadow hull). Remove as many beads as possible while each silhouette stays filled, and keep the piece visually airy. Account for the light's perspective. Do not morph, hide, swap or animate any bead: the only animation on the sculpture is its rotation. The shadows must be real, cast by a real light, not a texture.

Stage: a dark gallery with a glossy black floor. In the right foreground, the sculpture hovers above a small brushed, pale metal drum. A strong spotlight throws its shadow, many times larger, onto a big matte wall inside a soft-edged circle of light. In front of the wall stands a wide black cylinder, so the giant shadow seems to stand on a plinth. A tiny translucent red human figure with a raised arm at its base gives scale. Faint reflections on the floor, light haze in the beam.

Color: the light is warm sand for the first two eras and turns cool blue-grey for today.

Animation: the sculpture turns slowly, the shadow dissolves into meaningless specks and clumps, then suddenly snaps into the next image. Ease into each aligned angle, hold for about two seconds, then ease out. Light temperature changes during the turns.

Text: small clean white sans. Lower left, the era fades in only during each hold: "66 million years ago", "300,000 years ago", "Today". Lower right, constantly: "One object. Three shadows."

Camera: locked, or with an almost invisible push-in. Shallow depth of field, but both sculpture and shadow stay readable. Cycles render with enough samples to keep the beads clean.

Verify by rendering the three aligned angles as pure black-and-white shadows. Fix holes, stray beads and ragged edges until a stranger names each shape at once.
~~~
