# Opus 5.6 video by @toolroam

[Original post](https://x.com/toolroam/status/2135303711576445304)

- **Author:** [@toolroam](https://x.com/toolroam)
- **Followers:** 11
- **Posted:** 2026-12-22 17:17 (北京时间)
- **Metrics:** 10 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post states the core requirements: a single HTML file, no external libraries or assets, third person, dodging and shooting, with an auto demo. The canyon, mech and HUD details are taken mainly from the Opus 5.6 panel in the frames; controls and difficulty are assumptions.

## 反推 prompt

~~~text
Write a small mech flying game in one HTML file. No external libraries, no CDN, no image, model or audio files: raw WebGL and generated geometry only. Third-person view, the player can dodge and shoot, and there must be an automatic demo mode that plays by itself. It has to run correctly the first time I open it.

Mech: a white and dark navy humanoid robot seen from behind, flying forward. Separate head with antenna, chest, backpack, shoulder armour, swept wing binders with yellow tips, jointed arms and legs, thruster nozzles in the back and feet with pale cyan flames. It banks and swings its legs when changing direction and recoils a little when firing.

World: a desert canyon in warm daylight. High sandstone walls with layered horizontal strata in cream, ochre and tan, uneven silhouettes and texture generated in the shader. A turquoise river with moving highlights winds along the floor between rocks and patches of dry grass. Steel truss bridges span the gap, lit lamp posts stand along both banks, and tall banded rock pillars force you to turn. Pale blue sky, dusty haze in the distance, soft shadows on the ground.

Gameplay: endless forward flight at about 380 km/h, slowly rising. Tumbling red-brown boulders, crystal-studded rocks, pillars and bridges must be avoided or shot. Twin energy shots leave the shoulders with a pink-white muzzle glow, hit with a flash and break rocks into chunks. A bracket-style reticle leads the mech and tightens on targets. Hits cost health; at zero show the score and restart.

Controls: WASD or arrows to move, mouse or space to fire, shift to boost, one key to toggle the demo. If nobody touches anything for a few seconds, the demo starts. The demo pilot should look ahead, choose gaps, shoot what blocks the way and normally survive with full health.

HUD in Chinese: a dark green angled panel at upper left with a yellow edge, showing 分数, 血量 100 / 100 with a segmented bar, and 速度 in km/h. A small 自动演示 tag at upper right.

Camera: behind and slightly above, smooth lag, small roll in turns, brief shake on impact. Aim for 60 fps by recycling canyon segments and pooling shots and debris. Reread the code for errors before finishing, since you may not be able to run it.
~~~
