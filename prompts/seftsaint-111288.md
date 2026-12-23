# Opus 5.6 video by @seftsaint

[Original post](https://x.com/seftsaint/status/2135274470613111288)

- **Author:** [@seftsaint](https://x.com/seftsaint)
- **Followers:** 856
- **Posted:** 2026-12-22 15:21 (北京时间)
- **Metrics:** 2010 views · 27 likes · 4 reposts · 13 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The surfing game, HUD and camera views come from the frames; Three.js, WebGPU and the single-prompt build come from the post. Controls and scoring rules are inferred.

## 反推 prompt

~~~text
Build a realistic surfing game in the browser with Three.js and WebGPU. I want it to look like broadcast footage of a perfect tropical reef break, and to be playable from start to finish.

The wave is the most important part. Model a real breaking wave that peels along the reef: the face steepens, the lip throws forward and closes into a hollow barrel the surfer can ride inside, then it collapses into whitewater. The board and the wave must share the same surface function so the surfer never floats or clips.

Water look:
- clear turquoise shallows with the pale reef visible through the surface, deeper blue outside
- light glowing green through the thin upper face and the lip
- fine streaks of foam being drawn up the face, thick white spray off the lip, mist hanging behind the wave
- caustics, sun glitter and small wind chop on top of the large swell

Surfer: a dark-haired rider in a red short-sleeved competition rash vest with the number 27 on the back, black boardshorts and a white shortboard. Animate crouching, trailing a hand in the face, leaning into turns, throwing an arm up for balance, wiping out, and sitting on the board between waves.

Setting: steep green volcanic mountains with cloud on their peaks, a low palm shoreline, a few other surfers waiting in the lineup. Bright midday light for the main session and a low golden sun for the waiting scene.

Gameplay: paddle and pop up, steer with the keyboard or mouse, pump for speed, carve, and tuck into the tube. Count tube time in large thin numerals at the top center while the rider is covered. Speed goes bottom left and wave score bottom right, in small clean white type. Put camera, fullscreen and pause icons in the top right corner.

Cameras: a high drone view over the shoulder of the wave, a low water-level view looking into the barrel, a chase view from inside the tube, and a calm rear view of the surfer sitting on the board as the next set approaches. Blend between them smoothly and let me switch.

Add water, wind and barrel sound that becomes muffled inside the tube. Keep it at 60 fps on a good laptop GPU. Test a full ride yourself and look at screenshots of the lip and foam before calling it done.
~~~
