# Opus 5.6 video by @RagerunGames

[Original post](https://x.com/RagerunGames/status/2135282211322810618)

- **Author:** [@RagerunGames](https://x.com/RagerunGames)
- **Followers:** 53
- **Posted:** 2026-12-22 15:52 (北京时间)
- **Metrics:** 126 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The forest, rider, trail, split gate and camera angles come from the frames; the existing Unity project, sun beam and trail shaders, screenshot checks and replay camera fix come from the post. Specific tuning values and the edit order are inferred.

## 反推 prompt

~~~text
This is my old Unity bicycle game. Make the forest much prettier, prove it works in the engine, then film and edit a short trailer from it. Keep the gameplay, physics and level layout as they are.

First open the project, find the render pipeline, the forest scene, the bike controller and the replay camera, and take "before" screenshots from several points along the trail.

Visual target: early morning in a tall conifer forest, slightly stylized and painterly, warm and misty.
- Sun beams: write a shader for soft golden shafts falling diagonally between the trunks. They must follow the real sun direction, fade near the camera and at intersections, and drift a little with dust. Strong enough to notice, never hiding the trail.
- Trail: write a ground shader for packed orange-brown dirt with worn wheel lines, small pebbles, grainy variation, and a soft blend into grey rocky edges and grass. No visible tiling.
- Vegetation: denser clumps of yellow-green grass and low ferns along the trail with gentle wind, varied tree sizes and tints, dark trunks in front and pale hazy trees behind.
- Atmosphere: warm height fog, soft blue sky with lit clouds, long shadows, restrained bloom and a filmic grade.
- Keep the wooden post and rope fence, the roots and branches lying across the trail, and the checkered "SPLIT 1" gate easy to read at speed.
- The rider stays in a yellow and blue suit and helmet on a red BMX, the brightest thing in the frame.

Work in a loop: change something, enter Play mode, capture screenshots along the whole track, look at them critically and fix what is wrong. Check the replay cameras especially: none may sit inside a tree, clip through the ground or lose the rider. Use collision checks when choosing camera positions. Report frame rate before and after and stay within 10 percent.

Then record a 30-second 16:9 trailer in the engine:
- chase view from behind, riding into the light and hopping the roots
- a low side tracking shot with trunks and beams rushing past
- a front three-quarter shot leaning through the SPLIT 1 gate
- a closing wide shot from behind as the trail disappears into golden mist
Smooth cameras, light motion blur, cuts on movement, natural tire, chain and bird sounds. No HUD.

Finish with before and after images and a list of files changed.
~~~
