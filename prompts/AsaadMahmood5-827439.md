# Opus 5.6 video by @AsaadMahmood5

[Original post](https://x.com/AsaadMahmood5/status/2135350718336827439)

- **Author:** [@AsaadMahmood5](https://x.com/AsaadMahmood5)
- **Followers:** 2900
- **Posted:** 2026-12-22 20:24 (北京时间)
- **Metrics:** 161 views · 6 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Wingsuit game, Three.js with custom shaders, rings and a leaderboard come from the post; the level, HUD, landmarks and controls come from the frames. Handling details are inferred.

## 反推 prompt

~~~text
Build a playable wingsuit game that runs in the browser, using Three.js and custom shaders. Generate all terrain, models and effects in code.

Start: the player stands in first person on a snowy ledge beneath a rock wall, next to three yellow and orange dome tents and scattered boulders. The title "Exit Point" hangs in the scene in large, pale, icy letters. Walk to the edge and jump.

Flight: switch to a third-person camera behind a pilot in a black and orange wingsuit. The mouse steers. Pitching down trades height for speed; pulling up bleeds it off. Holding Shift closes the wings for a faster, steeper dive. Banking should feel smooth and heavy, with speeds around 200 to 300 km/h.

Course: one long descent through a narrow alpine valley, from sunlit snowfields into a shadowed canyon, then down to green slopes with a river. Place 21 glowing orange rings along it. The next ring is bright, later ones are smaller, and orange chevrons on the line between them show the route. Optional blue rings reward a riskier line. Name the landmarks and announce the next one with its distance: "Cable car", "Iron bridge" (a red steel truss to fly under), "The slot" (a tight gap between two rock walls).

Proximity: flying close to rock shows the live distance in meters and adds a small bonus. Hitting anything ends the run, with an instant restart.

HUD, minimal and thin:
- top center: dark pill with run time, a row of dots for rings (green hit, red missed) and "7 of 21", with the best leaderboard time underneath
- a gold 3D arrow pointing to the next ring
- bottom left: speed in km/h; bottom right: height above ground in meters
- bottom center: key hints for WASD walk, mouse steer, Shift close wings, Space jump, V camera, R restart, M sound, H hide all
- top right: Leaderboard (L)

Visuals: realistic layered cliffs with snow collecting on flat areas, distant peaks, low sun, haze, drifting clouds, trees and grass lower down. Sell the speed with radial motion blur on nearby rock, streaks of snow, a wider field of view and slight camera shake. Wind noise rises with speed.

Add an online leaderboard where a run ranks by finishing time with all rings collected. It must hold 60 fps on a laptop.
~~~
