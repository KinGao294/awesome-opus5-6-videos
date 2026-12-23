# Opus 5.6 video by @yyayyayyayya

[Original post](https://x.com/yyayyayyayya/status/2135280311475077595)

- **Author:** [@yyayyayyayya](https://x.com/yyayyayyayya)
- **Followers:** 18428
- **Posted:** 2026-12-22 15:44 (北京时间)
- **Metrics:** 267 views · 2 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The crossing, character, VRM picker, time and camera presets and on-screen controls come from the frames; the one-hour build time comes from the post. The character looks like a user-loaded VRM model, so the prompt asks for a loader rather than that specific character.

## 反推 prompt

~~~text
Build "Shibuya Neo", a procedural 3D version of the Shibuya scramble crossing that I can walk around in the browser with my own VRM avatar. Three.js with three-vrm. Buildings, streets, signs and ads are all generated in code. UI in Japanese.

City: a wide scramble crossing with zebra stripes in several directions on dark, slightly wet asphalt that reflects the screens. Around it, dense mid-rise buildings with distinct facades: a curved glass corner tower, a building with diagonal white bracing, one with dark red vertical louvers, grey office blocks, and lit shop fronts at street level with believable interiors. Behind them, hazy skyscrapers. Add street trees, planters, traffic lights on long arms, lamp posts, a metal ring sculpture, a blue "渋谷駅" station sign, vertical shop signs, parked and moving cars and a bus.

Screens: huge curved LED displays with animated fictional ads designed in code: an abstract turquoise wave landscape for "NAGI", an airline, wireless headphones, a silver car, a colorful festival poster. No real brands. The screens cast colored light on the street.

Sky and time: three presets, 昼 / 夕暮れ / 夜. Make dusk the default and the most beautiful: violet-blue sky, large pink-orange cumulus clouds, windows starting to glow, purple light in the shadows.

Avatar: a button "ファイルを選ぶ (VRM)" plus drag and drop loads any VRM file, locally only. Toon shading should sit well in the lighting. Retarget idle, walk and run animations, with spring-bone hair and skirt movement, and correct foot contact. A toggle "キャラで歩く" switches between walking and free camera. Include a simple default avatar.

Controls: keyboard and gamepad. Left stick, D-pad or WASD to move; right stick or right-drag for camera; B, RT or Shift to dash; hold A or Space to rise into the air, release to hover, press again to drop; Start, Esc or P to pause with a free camera. Third-person camera with collision so buildings never block the view.

UI: a slim dark translucent bar at bottom center with the time presets, viewpoint shortcuts (交差点, 見上げる, センター街, 俯瞰, 北の通り, 駅前) and 調整 for settings. Under it one line with movement mode, speed in km/h and control hints. The selected item is a white pill.

Use instancing, level of detail and baked or cheap reflections so it stays smooth at full window size.
~~~
