# Opus 5.6 video by @Richrozza

[Original post](https://x.com/Richrozza/status/2135372780141158903)

- **Author:** [@Richrozza](https://x.com/Richrozza)
- **Followers:** 32
- **Posted:** 2026-12-22 21:51 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The game, the Kick stream page and the eclipse transition are visible in the frames; the post itself only says Opus 5.6 "cooked hard". The prompt covers the browser game being played, and the controls and physics details are inferred.

## 反推 prompt

~~~text
Build a polished third-person browser game in Three.js called "ROLLY". You are a small white mouse balancing on top of a rolling wheel of cheese, crossing wooden platforms high above the clouds.

Character: a plump, soft-looking white mouse with big round ears with pale pink insides, a thin pink tail and a bright red knitted scarf whose ends swing behind it. It stands upright on the rim of the wheel, its feet stepping backwards as the wheel rolls forwards, arms out for balance.

Cheese wheel: a tall, narrow golden wheel standing on its edge, with a waxy, slightly pitted rind and a dark brown band around the tread with the word ROLLY stamped in it. The lettering must turn with the wheel so you can read its speed.

World: a chain of floating decks made of wide, warm brown planks with visible grain, knots, seams and nail heads. Deck edges have thick beams with a yellow or blue painted stripe. Short posts with sagging rope line some sides, others are open drops. Further platforms step up into the distance with gaps, narrow bridges and rows of pegs. Below and all around is an endless sea of soft white and lavender clouds under a pale blue sky.

Physics and controls:
- W/S to roll forward and brake, A/D to lean and steer, Space to hop across gaps
- the wheel has real momentum; it leans into turns, wobbles at low speed and needs time to stop
- the mouse counter-leans, flails when the angle gets too steep, and tumbles off with the wheel if it goes over the edge
- falling drops you through the clouds, then respawns you quickly at the last checkpoint
- when the player goes the wrong way, show a small key icon and the hint "Turn around and run back" at bottom centre

Camera: low chase camera directly behind the mouse, wheel in the centre of the frame, next platforms always visible above it. Smooth lag, slight widening at speed, looks down a little during jumps.

Lighting: low warm sun from the side, long soft shadows of mouse and wheel stretching over the planks, gentle ambient occlusion, soft haze over distant decks. Animated-film look, not blocky or low poly. Keep the HUD almost empty and hold 60 fps.
~~~
