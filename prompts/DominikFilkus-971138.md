# Opus 5.6 video by @DominikFilkus

[Original post](https://x.com/DominikFilkus/status/2135341816064971138)

- **Author:** [@DominikFilkus](https://x.com/DominikFilkus)
- **Followers:** 670
- **Posted:** 2026-12-22 19:48 (北京时间)
- **Metrics:** 21 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The ship, Reaver enemies, HUD values, nebula and collision explosion are in the frames; the post says it is a space shooter prompt also given to GPT-6.3 Astra, one-shotted here with main objects modelled in Blender. Controls and tuning are inferred.

## 反推 prompt

~~~text
Build a third-person 3D space dogfight game that runs in the browser with Three.js. One polished arena battle: the player's fighter against two enemy ships inside an asteroid field. Model the main objects (player ship, enemy ship, asteroids) in Blender through Python scripts, bake their details and export them as GLB. No downloaded assets.

Player ship, "Kestrel": a sleek long-nosed fighter with swept wings and angled tips, white and steel-blue panels, dark cockpit glass, panel lines, and glowing cyan engines with light trails. Enemy ships, "Reaver-1" and "Reaver-2": darker, heavier, with orange engines.

Environment: near-black space filled with volumetric-looking red, orange and slate-blue nebula clouds, a bright white star with a thin horizontal lens flare, and dozens of rocky asteroids of very different sizes, slowly tumbling, with craters and crisp side lighting. Big ones are cover and a real collision danger.

Flight: mouse to aim, WASD for thrust and strafe, roll, boost, and a toggle for flight assist. Weighty motion with some drift. The chase camera lags slightly, banks with the ship and widens under boost.

Combat: rapid blasters that build heat, a lead indicator in front of targets, lock brackets, and enemies that flank, break away, dodge rocks and use cover. Shields recharge, hull does not. Shield hits show a curved blue bubble rippling at the impact point. Damage is visible in stages (Nominal, Damaged, Burning, Critical) with sparks, smoke and fire. Meteors can be destroyed for points and break into chunks.

Explosions deserve special care: white-hot core, expanding orange and pink fireball, long spark streaks, debris, shockwave, light on nearby rocks, a brief camera shake. When the player is badly hurt, the screen edges turn red.

HUD, small condensed white type, minimal:
- top left: score, meteors, time
- top right: each enemy with distance, segmented red health bar and status
- bottom left: ship icon, shield and hull bars
- bottom right: speed in m/s, assist state, boost and heat
- small radar at the bottom center, red arrows at screen edges for off-screen enemies
- short messages at top center: "Two Reavers inbound", "REAVER-1 destroyed", "Collision, 70 damage"

Start screen showing the Kestrel up close with the camera moving around it, then flow directly into flight. Include win and defeat screens with quick restart, synthesized sound for engines, guns, hits and explosions, bloom, and a stable 60 fps. Play through a full fight yourself and fix balance before finishing.
~~~
