# Opus 5.6 video by @hakan_adiyaman

[Original post](https://x.com/hakan_adiyaman/status/2135317847479910451)

- **Author:** [@hakan_adiyaman](https://x.com/hakan_adiyaman)
- **Followers:** 253
- **Posted:** 2026-12-22 18:13 (北京时间)
- **Metrics:** 71 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post describes an iterative process and says the author's own prompt appears further down the thread; that text was not available here, so this is a separate reconstruction. The Sketchfab model, three.js, synthesized audio and still-first workflow come from the post; shots, liveries and the timing tower come from the frames.

## 反推 prompt

~~~text
Make a 10-second photorealistic motorcycle race film on a soaking wet track, rendered frame by frame with three.js at 30 fps (300 frames). It should look like a television broadcast shot on long telephoto lenses, not like a video game.

Assets: I am giving you a free road-bike model from Sketchfab (2010 Suzuki GSX-R 750 by Res1n, CC BY 4.0). Turn it into a race bike: blank off the headlights, remove the mirrors and road equipment, add aerodynamic winglets, a race tail and slick-style wet tires. Keep the credit in the output notes. I will also give you a few race photographs as references for light and framing.

Three bikes with matching riders in full leathers and helmets, in tight racing tucks:
- number 17, red and white
- number 63, blue with red numerals and blue wheels
- number 8, yellow and black
Paint original liveries and invented sponsor marks. Riders shift their weight and hang off slightly; suspension and wheels move.

Shots:
1. Head-on, very long lens: the three bikes side by side coming toward us, almost swallowed by a huge pale wall of spray behind them. Heat-flattened perspective, slow apparent movement.
2. Side pan at track level: yellow chasing blue with red just hidden behind. Bikes sharp, wheels spinning, red and white barriers and green verge smeared into horizontal streaks.
3. Rear three-quarter chase: red rain lights glowing through the mist, spray fanning off the rear tires, blue fading into it.
4. Head-on again from the other side, order changed, bikes nearly level, long colored reflections on rippling water.

Wet track: dark asphalt with a thin uneven film of water, stretched vertical reflections, fine ripples, a kerb line in red and white. Spray must be volumetric mist with soft lighting and droplets near the tires, tied to speed, never visible sprites. Gray overcast light, low contrast, distant trees dissolving in rain.

Overlay: a small dark timing tower top left, "TUR 24 / 24", with positions, numbers, color chips and gaps that change with the race.

Audio: synthesize it all in code: engines with gear changes and Doppler, tire hiss, rain. No samples.

Work order: first show me one still of each shot and wait for my comments. Fix bikes, spray and depth of field at that stage. Only render all 300 frames after I approve. No GPU is available, so tell me the expected render time first.
~~~
