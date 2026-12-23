# Opus 5.6 video by @coinacademy_fr

[Original post](https://x.com/coinacademy_fr/status/2135303782225387751)

- **Author:** [@coinacademy_fr](https://x.com/coinacademy_fr)
- **Followers:** 195286
- **Posted:** 2026-12-22 17:17 (北京时间)
- **Metrics:** 9034 views · 19 likes · 0 reposts · 7 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Mice balancing on round food items, the ROLLY label, the cloud platforms, the kitchen level and the balance HUD come from the frames of an xQc stream. The post says he compared Opus 5.6 and Astra 6.3 on a similar game but does not say which clip belongs to which model; rules and stack are inferred.

## 反推 prompt

~~~text
Create a polished 3D browser game called "Rolly": a small mouse balances on top of a rolling biscuit and has to reach the end of an obstacle course without falling off. Physics comedy, easy to understand, hard to master. Use Three.js with a proper physics step and generate all models in code.

Character: a plump, soft white mouse with big round ears, pink paws and tail, and a red knitted scarf, standing on the rim of a thick golden sandwich biscuit. The biscuit rolls upright like a wheel, with a dark chocolate band around its edge reading "ROLLY". The mouse shuffles its feet against the roll, leans, waves its arms when unstable and tumbles when balance is lost. Add an unlockable brown mouse in a chef's hat and apron who rides other round food such as a potato.

Worlds:
1. Sky course: wide platforms of warm wooden planks with visible grain and nails, yellow-striped edges, rope posts, rising steps, narrow bridges, red-and-white gates and cones, all floating above a sea of soft clouds in late afternoon light.
2. Giant kitchen: the same scale joke on a countertop. Rolling pin, garlic, sliced tomatoes, bottles, enamel pots, stacks of cookbooks, a metal spatula used as a ramp. Warm indoor light, tiled wall, shallow background blur.

Controls: W to roll forward, S to brake and hold to reverse, A/D to steer, Q/E to shift balance, hold Space to charge a jump, C to change view, F to retry from checkpoint, R to reset. Show these in a slim bar at the bottom. Support a gamepad.

HUD: dark rounded plates with cream text. A BALANCE meter at top centre with a green-to-red bar, a moving marker and Q and E at its ends; time and speed in m/s at upper right.

Physics: momentum matters. Steering at low speed wobbles, high speed is stable but hard to stop, slopes accelerate you, and edges can be clipped so the biscuit tips slowly before it drops. Falling respawns you at the last checkpoint within a second.

Camera: low third-person follow behind the mouse with smooth lag, pulling back at speed and on jumps, swinging to the side during a fall so the player sees the failure. Soft shadows, contact shadows, convincing wood, fur and baked-dough materials, crumbs and dust on landings.

Test the course from start to finish yourself. It must be completable, and failure should feel like the player's fault.
~~~
