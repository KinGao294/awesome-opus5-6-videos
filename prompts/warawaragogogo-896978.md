# Opus 5.6 video by @warawaragogogo

[Original post](https://x.com/warawaragogogo/status/2135341696598896978)

- **Author:** [@warawaragogogo](https://x.com/warawaragogogo)
- **Followers:** 505
- **Posted:** 2026-12-22 19:48 (北京时间)
- **Metrics:** 26 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The falling drop, crown splash, rebound and final puddle are visible in the frames; the post says it follows a droplet to its end with 3D physics and that all picture and sound is code. The solver and camera details are assumptions.

## 反推 prompt

~~~text
Simulate the last moments of a water drop, in 3D, with real fluid physics. Vertical 9:16, about 12 seconds, slow motion. Picture and sound both come from code; no footage, no samples, no premade models.

Scene: a smooth, slightly mottled deep-blue surface with many small water beads scattered on it. In the center sits one large domed drop, clear as glass, held together by surface tension. Behind it, a cyan-to-blue gradient with large, soft, white bokeh circles. One color family only: blues, cyan and white.

Action, as one continuous shot:
1. Stillness. The large dome rests on the surface, reflecting a small four-pane window.
2. A small round drop with tiny air bubbles inside falls from above into the middle of the dome.
3. Impact: a crater opens and a thin wall of water rises into a crown, with an uneven rim that pinches into beads. Some droplets break off, and one flies past close to the lens, out of focus.
4. The crown collapses, waves run outward and meet, and a short central column rises with a round bead on top.
5. The column falls back. Ripples cross the spread-out puddle and lose energy.
6. The water pulls together into a low, irregular pool. The light dims slightly and everything comes to rest.

Physics: a 3D liquid solver (FLIP/MPM or similar) with gravity, surface tension, viscosity and contact angle on the surface. Conserve volume. Small beads near the impact should shake, and some should merge when touched by the spreading water. Don't fake the splash with particles or a displaced mesh.

Rendering: path-traced water with a refractive index of 1.33, correct reflection at grazing angles, caustics and soft shadows on the blue surface, smooth surface reconstruction without lumps or flicker. Macro lens, low angle just above the surface, shallow depth of field.

Camera: almost locked, with a very slow drift. Time slows most at the crown, then eases back.

Sound, synthesized and synced: near silence, a deep soft plunk at impact, tiny scattered ticks as the droplets land, a bubble tone from the closing cavity, and a quiet low tail as the water settles.
~~~
