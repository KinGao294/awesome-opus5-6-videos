# Opus 5.6 video by @a_kucherenko

[Original post](https://x.com/a_kucherenko/status/2135341603816390810)

- **Author:** [@a_kucherenko](https://x.com/a_kucherenko)
- **Followers:** 364
- **Posted:** 2026-12-22 19:48 (北京时间)
- **Metrics:** 23 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Plumb level, HUD, hints and berry behavior come from the frames; one session, 12 levels, original music, a leaderboard, no asset files and not touching the hero come from the post. Level design beyond the one shown is inferred.

## 反推 prompt

~~~text
Build a complete browser physics platformer called "Plumb". The twist: the player never controls the hero. You tilt the whole world, and gravity does the rest. Everything in code: Canvas graphics, Web Audio music and effects, no image or audio files.

Hero: a round, glossy magenta berry with a leaf on its stem, white freckles, big expressive eyes and an open smile. It rolls with real momentum, squashes on landing, laughs on fast slopes and looks toward danger.

Core mechanics:
- Left/Right (or A/D): lean the world up to 30 degrees. The level visibly rotates, and a small plumb-line gauge at the top shows the angle.
- Hold both, then let go: the ground bumps and throws the hero upward.
- Down (S): split into several small berries that roll separately and fit through gaps.
- Hold Up (W): gather them back into one.
- Eating blueberries makes the hero bigger and heavier. Some doors open only for enough weight: "Six in one open the door. Hold gather!"

Goal: bring every berry to the yellow flag on the black and white striped pole. When they arrive they climb the pole and the flag bursts into pink petals.

Content: 12 short levels that teach one idea at a time, such as rolling, bumping over pits, weight doors and splitting, and then combine them. Level 2 is "Heavier Together". One-line hints appear in a dark pill near the bottom. Include a level map, par times and an online leaderboard per level.

Self-play: each level has a recorded solution. A Watch button starts it, with the banner "Playing itself. Lean the world to take over." Any input hands control to the player immediately. Use these runs to prove every level can be finished.

Art: layered flat illustration in deep forest greens and mint, pale cream sky, rounded trees in the misty distance. Dark soil with embedded stones, a fringe of hanging grass along every edge, curled ferns, white flowers, snails, acorns and a small bird as living details. Parallax follows the tilt.

HUD: cream rounded cards with dark outlines. Title and level name, time, berries, left, home; buttons with key letters for Map, Again, Watch/Stop, music, sound and pause. A key bar at the bottom lights up the keys in use.

Audio: a light plucked melody that gains layers as the hero grows, rolling noise tied to speed, soft pops for eating, a chime at the flag.

Fixed-timestep physics, no tunneling, instant restart, touch controls on mobile. Playtest every level yourself before you finish.
~~~
