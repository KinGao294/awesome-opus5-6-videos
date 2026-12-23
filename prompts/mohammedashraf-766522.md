# Opus 5.6 video by @MohammedAshraf

[Original post](https://x.com/MohammedAshraf/status/2135321933411766522)

- **Author:** [@MohammedAshraf](https://x.com/MohammedAshraf)
- **Followers:** 1222
- **Posted:** 2026-12-22 18:29 (北京时间)
- **Metrics:** 49 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The wingsuits, player names, distance readout and environments come from the frames; the title, multiplayer browser racing, 500 km/h and Opus 5.6 working with Astra 6.3 come from the post. Scoring rules, controls and rival behaviour are inferred.

## 反推 prompt

~~~text
Build CLOSER, a multiplayer wingsuit racing game that runs in the browser at 500 km/h. The idea: the closer you fly to things, the faster you go. You have full creative freedom on art and music, but the fear of nearly hitting something must be the whole game. Then cut a short 16:9 trailer from real gameplay.

Core loop:
- Up to four or more racers jump together and race down a course. Mouse or stick steers pitch and roll; diving gains speed, pulling up spends it.
- Measure the real distance from the suit to the nearest surface every frame. Flying within a few metres builds boost. Show the gap as huge bold italic white numbers low in the centre, "0.6 m", growing and shaking as it shrinks. Touching anything is a crash and a quick respawn.
- Rivals fly in the same space with coloured names above them: Kestrel in yellow, Juno in blue, Rook in green. Interpolate network movement so they stay smooth.

Suits: fabric wings stretched between arms and legs, rippling hard in the wind, with a small backpack and helmet. The player's is crimson with white stripes; rivals have their own solid colours, such as bright blue. Thin wing-tip trails.

Course, a journey through surprising places at high speed:
1. sunlit red-rock canyon with pines, a natural stone arch and white rapids below
2. a green jungle river valley, skimming the water between the legs of a gigantic long-necked dinosaur
3. a dark field of tumbling boulders and glowing orange rock around a swirling blue vortex
4. a purple-shadowed slot canyon where walls close to centimetres

Look: rich, natural PBR rock, foliage and foaming water, warm sun and atmospheric haze. Sell speed with a wide field of view, camera shake near surfaces, radial motion blur, spray and rushing grit, while keeping the racing line readable.

Camera: close third-person chase that lags on turns and pulls tight in narrow gaps. Trailer shots add a front-facing view of the pilot with fabric whipping across frame, a low water skim, and a side view of two racers against the wall at "0.1 m".

Audio: wind that rises with speed, a sharp whoosh for each near miss, driving drums that add layers as the gap closes. HUD stays minimal. Target 60 fps with streamed terrain and instanced props, and test with several clients.
~~~
