# Opus 5.6 video by @Utsaahi

[Original post](https://x.com/Utsaahi/status/2135314386055201144)

- **Author:** [@Utsaahi](https://x.com/Utsaahi)
- **Followers:** 20
- **Posted:** 2026-12-22 17:59 (北京时间)
- **Metrics:** 6 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The game menu, run details, rider and mountain come from the frames; the post only praises Opus 5.6. The engine, the gameplay behind the menu and the camera behavior between samples are inferred.

## 反推 prompt

~~~text
Build the main menu and a playable first run for a mobile snowboarding game called SNOW RIVALS. Landscape phone layout, real-time 3D. The menu is not a static picture: behind it, a rider is actually descending the selected run.

Live scene: a snowboarder in a black jacket and trousers with turquoise panels, helmet and goggles, carving down a wide alpine face. Low bright sun, long blue shadows, sharply rippled wind-packed snow with sparkle, dark rocky outcrops, small snowy pines, and a wall of jagged grey peaks fading into haze. Red race flags mark the course. The board leaves a real track, throws powder on each edge change, and sometimes pops off a roller so its shadow separates on the snow. Knees absorb bumps, arms balance, the body leans before the turn.

Camera: third-person follow, low and slightly behind, easing between closer and wider framing. Keep the rider in the right half so the menu never covers them. Loop the run without a visible reset.

Menu, over a soft dark gradient on the left:
- "SNOW RIVALS" in heavy white slanted caps
- two rows of small mode tiles with icons: Tour, Race, Knockout, Online, Party, Freestyle, Time trial, Gate Rush, Avalanche, Wi-Fi. The selected tile turns white with dark text
- a one-line description that changes with the mode; for Party: "Ride with friends. Pick the run, chat and go again."
- "RUN 12 / 16", the run name "Cornice Drop", previous/next arrows, and "Expert · 3.4 km · 1,466 m drop" with a red diamond
- a wide orange-red main button, "FRIENDS AND PARTY →", whose label follows the mode
- the player chip "Ash" with a round avatar

Top right: dark pills for "Level 4" with a progress ring, and "3,152" with a cyan gem, an orange "Daily gift" button, and a row of round icons for friends, shop, goals, medals, music and help. Respect the camera cutout and safe areas.

Interaction: changing the run flies the camera to that slope and updates light, weather and terrain. Changing mode animates the tile, text and button without interrupting the ride. Pressing play glides from the menu camera into gameplay, with no loading screen if possible.

Gameplay: tilt or thumb steering, tuck, brake, jump, simple grabs, gates, and three AI rivals. Responsive carving matters more than realism.

Hold 60 fps on a recent phone using terrain LOD, instanced rocks and trees, and a cheap snow shader. Text must stay readable against bright snow, and touch targets at least 44 pt.
~~~
