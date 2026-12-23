# Opus 5.6 video by @exploraX_

[Original post](https://x.com/exploraX_/status/2135284601031405954)

- **Author:** [@exploraX_](https://x.com/exploraX_)
- **Followers:** 27396
- **Posted:** 2026-12-22 16:01 (北京时间)
- **Metrics:** 1958 views · 23 likes · 5 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The south lawn, portico, autumn aerial and dusk view come from the frames; the request for a 3D White House and the roughly 40-minute run come from the post. Three.js and the season and time controls are guesses.

## 反推 prompt

~~~text
Build the White House and its grounds in 3D, in the browser, as an architectural visualization I can fly around. Three.js, procedural geometry and textures only. Take the time you need, compare against what you know of the real building, and refine until the proportions are right.

Building: the south facade is the priority. White painted stone, the rounded central bow with tall Ionic columns and carved scroll capitals, the curved balcony with thin black iron railing, twin curving staircases, tall multi-pane sash windows with alternating pediments, a deep cornice, roof balustrade, chimneys and set-back top floor, and an American flag waving on the roof. Add the north portico, the low colonnades and the east and west wings with their flat roofs. Real depth everywhere: window reveals, moldings and column fluting should catch light and shadow, not be painted on.

Grounds: the big oval South Lawn with mowing stripes, the curved drive, hedges, fountain, globe lamps and mature trees with individual leaf clusters. Around it, tree-lined blocks and simplified mid-rise Washington office buildings in brick, concrete and glass, so aerial views have a believable city behind them.

States, with smooth transitions:
- summer day: blue sky, thin streaky clouds, saturated green lawn
- autumn: orange, gold, red and some remaining green trees, with leaf-tinted patches on the grass
- dusk: lavender-pink sky, dark trees, warm light in every window, glowing colonnades, small path lamps, city windows switching on

Camera: free orbit and fly controls, plus an automatic tour:
1. wide and low on the South Lawn, centered on the facade, a globe lamp in the near foreground
2. slow rise along the bow, close enough to see the capitals, railing and window bars
3. high aerial drifting back over the autumn canopy to reveal the full oval and the city
4. the same axis at dusk as the lights come on, ending on a still frame

Physically based light, soft long shadows, ambient occlusion, restrained bloom at night, neutral filmic grade. No people, no text on the image, only a small fading control for season and time. Use instancing and level of detail to stay smooth.
~~~
