# Opus 5.6 video by @toumorocorn_lab

[Original post](https://x.com/toumorocorn_lab/status/2135327381590245579)

- **Author:** [@toumorocorn_lab](https://x.com/toumorocorn_lab)
- **Followers:** 869
- **Posted:** 2026-12-22 18:51 (北京时间)
- **Metrics:** 58 views · 1 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The side-by-side layout, model labels, the "water = glass" line and the wave, painterly and galaxy scenes come from the frames; the identical conditions and render times (84 minutes versus 1 hour 57) come from the post. The original test prompt is not shown, so this reconstructs the 5.6 panel's film; additional code lines are invented in the same spirit.

## 反推 prompt

~~~text
Show me what you can do when you are truly serious. Make a short film, about 60 seconds, 16:9, generated and rendered entirely by code, with a synthesized soundtrack. Theme: a line of code is typed, and the world obeys it. Take as long as you need for computation; quality matters more than speed.

DEVICE
At the lower left, a monospaced white line types itself with a blinking amber block cursor. Each statement transforms the picture the moment it is completed. Keep it small and readable; let the image dominate.

SEQUENCE
1. Black. Only the cursor blinks. First keystrokes, each with a soft click.
2. `water = glass`: we are inside the barrel of a breaking wave. Emerald, translucent water curls overhead with fine vertical striations, light glowing through the wall, white spray along the lip, a bright opening at the far end that the camera glides toward. Water should refract, foam and carry thousands of droplets.
3. `light = paint`: the sea at sunset breaks into brush strokes. Thick dabs of gold, violet, orange and blue lift off the surface and hang in the air like petals, while a sun path still shimmers between them. Strokes follow the form and flow of the waves, not a flat filter.
4. `dust = stars`: the dabs shrink into points, the sky goes black, and the points begin to rotate. Fly close past a luminous creamy galactic core with dense blue-white star clouds.
5. Pull back until the complete spiral galaxy faces us: two dominant arms, brownish dust lanes, a warm core, hundreds of thousands of individually visible stars with slightly different colours and speeds.
6. The cursor returns, blinks twice, and the galaxy condenses into it. Black.

CRAFT
Transitions are transformations of the same particles, never crossfades between unrelated scenes. One continuous camera with slow acceleration. HDR light, restrained bloom, motion blur from accumulated sub-frames, no banding in the dark areas. Music grows from single notes to a wide chord at the galaxy reveal, then leaves only the cursor click. Inspect frames throughout and rework anything that looks blurry, sparse or like a default shader.

(For a model comparison: run this unchanged on both versions, then place the results side by side on near-black with the version name above each and a small Japanese note marker, 「♪ いまの音はこちら」, under whichever side's audio is playing.)
~~~
