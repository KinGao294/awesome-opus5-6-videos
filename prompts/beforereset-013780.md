# Opus 5.6 video by @BeforeReset

[Original post](https://x.com/BeforeReset/status/2135240134711013780)

- **Author:** [@BeforeReset](https://x.com/BeforeReset)
- **Followers:** 1
- **Posted:** 2026-12-22 13:04 (北京时间)
- **Metrics:** 12 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The biology, camera presets, scale bar and strand-like timeline are read from the Opus 5.6 half of the comparison. The post says only that both models got the same mitosis simulation prompt; the inspection behaviour and hidden settings are guesses.

## 反推 prompt

~~~text
Build an interactive 3D mitosis simulation in the browser, good enough to use in a biology class. One cell becomes two in a single continuous process that I can play, pause, scrub and look at from any side.

The cell: a large translucent sphere with a soft violet rim on a near-black navy background. Inside: a violet nucleus, orange-red mitochondria with visible folded inner membranes, clear round vesicles, a golden pair of centrioles. Show a small number of chromosome pairs, each pair in its own colour: pink, periwinkle, light blue, peach. Keep the colours the same from the first frame to the last so that every chromosome can be followed.

Phases:
1. Interphase: loose tangled threads fill the nucleus; the DNA is copied and the centrosome duplicates.
2. Prophase: threads coil into thick ribbed chromosomes made of two sister chromatids; the centrosomes move apart.
3. Prometaphase: the nuclear envelope breaks into curved fragments; pale green microtubules grow from both bright poles and catch the glowing kinetochores.
4. Metaphase: all chromosomes line up on the middle plane.
5. Anaphase: sister chromatids separate and travel to opposite poles, centromere first, arms trailing in a V shape; the cell gets longer.
6. Telophase and cytokinesis: new envelopes form, chromosomes loosen into threads again, an actin ring pinches the membrane until two complete cells sit side by side.

Nothing may pop in or out. Threads must turn into chromosomes and back again as the same geometry. Fibers stay attached to the kinetochores and shorten as they pull. Both daughter cells receive the same set.

Interface:
- upper left: phase name and one or two plain sentences explaining it
- top bar: a highlighted "Director's Cut" button, then Overview, Inside the cell, Metaphase plate, Pole view, Auto-orbit, and icons for settings, hiding the interface and full screen
- bottom: round pause button and a wide timeline drawn as coloured strands that bundle, split and part along with the chromosomes, with a playhead and phase names. Speeds 0.5x, 1x, 2x, 4x, 8x and a Loop switch
- lower left: a scale bar in µm that stays correct while zooming

Director's Cut moves the camera automatically to the most useful view in each phase, slow and smooth. Dragging takes over at once. Clicking a structure highlights and names it.

Look: soft scientific illustration, subsurface glow, gentle depth of field, additive light only on fibers and poles. Labels must not cover the action.

Check the biology of every phase, scrubbing backward, and performance on an ordinary laptop.
~~~
