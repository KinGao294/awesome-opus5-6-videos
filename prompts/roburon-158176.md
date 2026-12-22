# Opus 5.6 video by @roburon

[Original post](https://x.com/roburon/status/2135252635729158176)

- **Author:** [@roburon](https://x.com/roburon)
- **Followers:** 447
- **Posted:** 2026-12-22 13:54 (北京时间)
- **Metrics:** 122 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Opus half of the comparison supplies the street, shop signs, debris and roofless building; the physics list, two-hour limit and no-assets rule come from the post. The controls and HUD are not visible in the frames and are assumptions.

## 反推 prompt

~~~text
Make a 3D survival game that runs in the browser: the strongest typhoon ever observed hits a Japanese city, and the player has to get out while the city falls apart around them. You have two hours. No image generation, no existing assets, no subagents, and do not stop to ask me questions.

City: an ordinary provincial shopping street in daylight that turns gray-white with rain haze. A two-lane road with cracked asphalt and crosswalks, tiled sidewalks with yellow tactile paving, street trees, utility poles with cables, traffic lights, and three to five storey concrete and tiled buildings. Include a convenience store called ホシマート with a green star pole sign and awning, an お好み焼 はな signboard, a pharmacy, vending machines, parked white vans, bicycles, traffic cones and potted plants. Behind it are a residential area with wooden roofs and a river with an embankment.

Physics is the point of this game. Do not trigger destruction on a timer. Compute it as far as you can:
- wind has speed, direction and gusts, is blocked by buildings and speeds up between them
- every object has mass, drag area and shape, so a cone tumbles, a sheet of roofing sails, and a van slides and then rolls
- signs, awnings, roof boards, windows and walls are held by joints with a breaking strength and fail in stages: rattle, bend, tear off
- flying debris hits other things and breaks them
- rain raises the river until it overflows, and floodwater pushes, lifts and carries objects

Buildings must have interiors behind the broken parts. When a roof goes, you should see rafters, partition walls and furniture.

Game: about ten minutes from strong wind to the full storm. Third-person or first-person evacuation to a shelter on high ground, with stamina, health, crouching, holding on to poles and hiding behind walls. Routes close as things collapse, so the player has to choose again. A small HUD shows wind speed, direction, water level and distance to the shelter, in Japanese.

Observation mode: free camera, a manual wind speed and direction slider, and 0.5× slow motion, so I can watch how each object flies.

Sound: wind that follows the real wind value, rattling shutters, impacts by material, sirens far away.

Performance matters. Use instancing, sleep resting bodies, limit active debris and keep a steady frame rate even at maximum wind. Test the storm at full strength before you finish.
~~~
