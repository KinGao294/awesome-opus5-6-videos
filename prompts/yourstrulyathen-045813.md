# Opus 5.6 video by @yourstrulyathen

[Original post](https://x.com/yourstrulyathen/status/2135287338289045813)

- **Author:** [@yourstrulyathen](https://x.com/yourstrulyathen)
- **Followers:** 756
- **Posted:** 2026-12-22 16:12 (北京时间)
- **Metrics:** 43 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The coastal road, skater, HUD and crash message come from the frames; the downhill theme, Rust game server and five-player multiplayer come from the post. Scoring rules, most controls and the rendering stack are guesses.

## 反推 prompt

~~~text
Build a realistic downhill longboarding game for the browser, with multiplayer for up to 5 riders. Three.js or WebGPU client, authoritative game server in Rust over WebSockets. It must look like live-action footage while staying playable.

Location: a winding two-lane coastal road at golden hour. Ocean and sea stacks far below on one side, dry golden grass, rocky cuttings and gnarled oaks on the other. Power lines, yellow curve signs, cracked asphalt with worn center lines, hazy mountain ridges, and a low sun breaking through clouds and glaring off the road.

Rider: helmet, white T-shirt with a red and orange sun on the back, jeans, slide gloves, a black longboard with red wheels. Animate a deep speed tuck with hands behind the back, carving weight shifts, and a low heelside slide with one glove touching the road. Crashes switch to a ragdoll that tumbles into the grass, throwing up straw and dirt.

Handling: gravity sets the pace. Steer with A/D or arrows, W or Up to tuck, hold Space to slide and scrub speed before a bend. Grip depends on speed, slope and lean, and going in too fast sends you off the road. Oncoming cars, such as an old wagon with a surfboard on the roof, and roadside rocks are hazards. Close passes and long slides add points.

Camera: low chase view just behind the board. Field of view widens with speed, with slight shake, edge motion blur and a roll into corners. Pull out a little for slides.

HUD, small white sans text and nothing more: run time top left, large speed in mph bottom left, score bottom right, distance and points gained at bottom center, and a small curved line top right previewing the next bend, turning red when it is sharp. On a fall show "Crashed", a short reason such as "too fast for the bend, hold space sooner", and "space: same ride again" for an instant restart.

Multiplayer: private room links, synchronized countdown and shared course seed, client prediction with server reconciliation, smooth remote riders, name tags only at a distance, and results at the finish. Add wind that rises with speed, wheel rumble and slide screech. Target 60 fps.
~~~
