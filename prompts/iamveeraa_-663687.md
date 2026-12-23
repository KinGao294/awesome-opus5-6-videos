# Opus 5.6 video by @IamVeeraa_

[Original post](https://x.com/IamVeeraa_/status/2135283807481663687)

- **Author:** [@IamVeeraa_](https://x.com/IamVeeraa_)
- **Followers:** 4137
- **Posted:** 2026-12-22 15:58 (北京时间)
- **Metrics:** 692 views · 46 likes · 8 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The giant wave, spray, rider, tropical coast and sunlit sky come from the frames; the post confirms a massive wave surfing game that runs in the browser, built in an hour. No HUD is visible, so scoring and controls are assumptions.

## 反推 prompt

~~~text
Build a big-wave surfing game that runs entirely in the browser with Three.js. One rider, one enormous ocean. It should feel dangerous and beautiful within the first ten seconds.

Ocean: the main job. A long wall of water stands up behind the rider and travels toward the shore, several times taller than anything normal. Its face is dark navy at the base, turning glowing turquoise near the lip where sunlight passes through. The lip feathers, throws forward and collapses into thick white water that chases you. In front of it the sea has smaller swell and wind texture. After a wave breaks, leave a wide field of churning foam with streaks and holes. Use one wave function for both rendering and physics so the board always sits on the visible surface.

Rider: a small surfer in shorts on a bright board, crouching, with arms out for balance. Lean, compress and extend according to slope and speed. The board carves a white track and throws a tall fan of spray off the rail on every turn. Fine mist hangs in the air, catches the sun and sometimes shows a faint rainbow.

Setting: tropical coast with steep green mountains and a white line of surf along the shore, puffy clouds, deep blue sky, strong low sun making a bright path on the water. Occasional small islands on the horizon.

Play:
- paddle in or get towed, then drop down the face
- steer with left and right, pump up and down the face for speed, hold to crouch and tuck into the barrel
- launch off the lip into airs, with spins and grabs; land flat or wipe out
- score from speed, time close to the breaking section, barrels and airs, with a multiplier while you stay near danger
- wipeouts are physical: the rider is thrown, goes under, and you restart in under two seconds
- waves arrive in sets that keep getting bigger

Camera: wide and low chase view that keeps the wall of water visible so its size is always clear. It drifts to the side on long carves, drops back for airs with the rider silhouetted against the sun, and gets a few water drops on the lens after heavy spray.

HUD is minimal: score, multiplier and wave height, fading out when nothing changes. Keyboard, gamepad and touch.

Audio: a deep roar that rises as the lip approaches, hissing spray, wind, muffled sound underwater. Soft bloom and light haze, no heavy post effects that smear the water. Target 60 fps with adjustable quality.
~~~
