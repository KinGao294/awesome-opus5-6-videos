# Opus 5.6 video by @qingzhoucloud

[Original post](https://x.com/qingzhoucloud/status/2135370410460066010)

- **Author:** [@qingzhoucloud](https://x.com/qingzhoucloud)
- **Followers:** 6063
- **Posted:** 2026-12-22 21:42 (北京时间)
- **Metrics:** 30 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The surfer, wave shapes, hillside town and lighting are visible in the frames; the post says this is an online surfing mini-game whose arms and ride were refined in a later pass. Controls, scoring and tooling are inferred.

## 反推 prompt

~~~text
Build a browser surfing game in Three.js centred on one huge, beautiful wave. All models, animation and water are procedural.

The wave
- A tall, continuously peeling wall of turquoise-to-deep-green water. The face is steep and concave with long vertical striations being drawn upward, the crest thins and becomes translucent, and the lip throws forward to form a real hollow barrel you can ride inside.
- White lace foam slides over the face, the broken section explodes into thick spray, and loose droplets catch the light.
- Outside the wave, choppy clear sea with lighter patches over shallow reef and foam around rocks.

The place: a coastal town of white houses with bright blue roofs stacked up a green hillside above layered sandstone cliffs, with a white church tower, small beach, breakwater and lighthouse. Large cumulus clouds. The town should be visible through the barrel opening.

The surfer
- Shirtless man, short dark hair, orange board shorts with a white patterned side panel, white shortboard with dark graphics.
- Animation quality matters most. Use a proper skeleton with joint limits and inverse kinematics so both feet stay on the deck. Arms counterbalance naturally: elbows bend the right way, shoulders do not collapse, hands do not twist or pass through the body.
- Poses blend with the physics: low crouch when trimming, trailing hand touching the wall in the barrel, torso leading a turn, arms wide when standing tall, extension off the lip.

Riding
- Board speed comes from gravity along the wave face. Drop to gain speed, carve up to spend it. The board sits on the actual water surface, tilts with it and engages a rail in turns.
- Leave a white trail on the face and throw a spray fan proportional to turn force.
- Arrow keys or A/D to steer, up and down to climb or drop, space to snap off the lip. Touch controls on phones.
- Score turns, airs and time in the barrel, with a multiplier for linking them. Fall if you land sideways or are caught by the lip; restart within a second.

Camera: a low chase view that swings wide for a big turn, tucks behind the surfer in the tube, and occasionally drops in front. Water spots the lens briefly.

Light: start at clear midday and drift to a warm, hazy late afternoon with cream-coloured spray. Procedural ocean roar that becomes muffled in the barrel.

After the first playable version, capture frames of every pose, find the least natural arm or foot, fix it, and repeat until the ride looks right.
~~~
