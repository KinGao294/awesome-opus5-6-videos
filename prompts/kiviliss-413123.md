# Opus 5.6 video by @kiviliss

[Original post](https://x.com/kiviliss/status/2135307162960413123)

- **Author:** [@kiviliss](https://x.com/kiviliss)
- **Followers:** 95
- **Posted:** 2026-12-22 17:31 (北京时间)
- **Metrics:** 97 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The felt-patch lettering, checkerboards, stripes, clothing patches and tumbling machine come from the frames; the post says only that it is an Opus 5.6 motion-graphics clip pipeline. The on-screen lines look like song lyrics, so original copy is used in their place, and the laundry theme is inferred.

## 反推 prompt

~~~text
Build a reusable motion-graphics pipeline that turns a short song into a kinetic typography clip, then render one 20-second 16:9 example at 1920x1080. The input is a JSON file of my own lyric lines with start and end times, a palette and an icon name per line. The output is an MP4 with the music muxed in.

SAMPLE THEME
A cheerful laundry-day tune. Use this original copy:
- "STRIPY SCARF / GREEN COAT"
- "ROUND AND ROUND IT GOES"
- "SPIN AWAY / MY MONDAY"
- "BUTTONS GO BOOM"

VISUAL STYLE
Everything looks cut from felt and sewn by hand for a children's craft show. Chunky slab-serif capitals with a visible knit weave, a white felt border, dashed stitching just inside the edge and a small hard shadow. Clothes are simple patches with the same border and stitches. Flat saturated palette: tomato red, cobalt blue, grass green, sunshine yellow, orange and white. No gradients.

BACKGROUNDS
One bold pattern per line, changing on the downbeat: green and white checkerboard, solid cobalt, orange and yellow vertical stripes, yellow and green checkerboard. The pattern scrolls slowly. A contrasting ribbon with white dashed stitches runs along the bottom of every scene.

SCENES
1. Two clothing patches drop in at the right, swing on impact and overlap. The words stamp in at lower left, one per beat, each line in its own color.
2. Letters fill the frame in different colors while dozens of buttons, coins and spools burst from below, bounce off the letters and scatter. A small boxy washing machine with a face shakes in the middle.
3. Words slide in from opposite sides on the stripes, the second line smaller and tilted.
4. Final line stacked in three rows, filling the screen, each row larger than the last. It wobbles with the drum hits and freezes on the last beat.

MOTION
Animate on twos at 12 poses per second over a smooth 24 fps background. Squash on landing, small random rotation per letter, seeded so renders repeat exactly. Words must hit within one frame of their timestamp. Keep high-contrast edges clean and export at a high bitrate, because fine weave and confetti break up badly under compression.
~~~
