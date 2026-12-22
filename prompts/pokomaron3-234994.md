# Opus 5.6 video by @PokoMaron3

[Original post](https://x.com/PokoMaron3/status/2135240361136234994)

- **Author:** [@PokoMaron3](https://x.com/PokoMaron3)
- **Followers:** 0
- **Posted:** 2026-12-22 13:05 (北京时间)
- **Metrics:** 6 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The black-and-white static, glowing running figure, circular ground trail and final Japanese line are read from the frames. The post gives no brief ("Opus 5.6 ponzu", #AGI, personal project), so the motion-only visibility idea is inferred from the closing sentence and the static frames.

## 反推 prompt

~~~text
Make a short film in code about something that exists only while it moves. About 30 seconds, 16:9. The last line on screen is: 動いているあいだだけ、そこにいる。 ("It is there only while it is moving.")

Part 1, the trick, about 14 seconds:
Fill the whole screen with pure black and white random noise, hard square pixels, no gray. A human figure is hidden in it. The figure is made of exactly the same noise as the background, with the same density and grain, and has no outline, shade or colour. It becomes visible only because the noise inside its silhouette moves with the body, while the noise around it stays fixed. A person walks, turns, then runs. Twice, the figure stops completely for a moment and vanishes at once. When it moves again it is suddenly back. Any single paused frame must look like plain static. Verify this: export stills and make sure no one can find the figure in them.

Part 2, the reveal, about 10 seconds:
On one strong step, the static breaks open into depth and colour. We are in a dark space and the same runner is now a smooth, faceless human form made of light: amber and gold across the head and torso, white-hot at the hands and leading foot, violet and blue at the trailing leg. Tens of thousands of fine particles stream off the body backwards like sparks in wind, orange near the figure and dim blue in the distance. Each foot leaves a glowing ring of dust on the ground. The camera travels beside the runner at hip height, then circles slowly.

Part 3, the end:
The runner slows down. The slower the movement, the fewer particles hold the shape. At the last step the body dissolves completely, dust falls, black. After one second of nothing, the sentence appears in small, thin, widely spaced white Japanese serif type, on two lines, centered: 動いているあいだだけ、 / そこにいる。 Hold for three seconds.

Motion: natural running with correct weight, arm swing opposite to the legs, feet planted without sliding. Same figure and same step rhythm in parts 1 and 2, so the viewer understands that it is the same being.

Sound: hiss of static that is shaped slightly by the movement, footsteps and breath in part 2, total silence whenever the figure stops.

Technical: pixel-exact noise, no smoothing, scaling or temporal blending in part 1, constant 60 fps. Encode at a high bitrate so that compression does not destroy the noise or reveal the silhouette. No other titles, no logo, no face. Note: rapid static can be unpleasant for sensitive viewers, so keep the background noise still, not flashing.
~~~
