# Opus 5.6 video by @owoevan_

[Original post](https://x.com/owoevan_/status/2135302466380108082)

- **Author:** [@owoevan_](https://x.com/owoevan_)
- **Followers:** 7
- **Posted:** 2026-12-22 17:12 (北京时间)
- **Metrics:** 16 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The falling lights, particle bursts, reflections and dim keyboard come from the video. The post says this version was one-shot by Fable 5.2, with an Opus 5.6 version still to come; the music choice, input format and controls are inferred.

## 反推 prompt

~~~text
Build a beautiful piano visualizer in the browser where notes fall like rain made of light. One HTML file, WebGL, no external images. It plays automatically and stays in perfect sync with the sound.

Scene: almost black, with a faint deep-blue glow gathering just above the keyboard. A full 88-key piano runs along the bottom edge, front-on, very dark, its keys barely visible until played. The strip behaves like wet glass and reflects everything above it.

Notes:
- Each note is a thin vertical streak, bright at the core with a soft halo, falling at constant speed toward its exact key. Length equals duration: short notes are small teardrops, held notes long glowing bars.
- Color separates the voices: warm gold for the melody, pale silver-cyan for the upper accompaniment, muted periwinkle for the lower one.
- Brightness and width follow velocity.

Impact:
- When a note touches the key line, its key lights up in the same color and a burst of fine particles rises from that point.
- Particles must not look like fireworks. Move them through a curl-noise flow so they curl into delicate, branching, smoke-like filaments, then thin out and fade over a second or two.
- A held note keeps feeding its plume until release. In dense passages neighbouring plumes push and blend into a low glowing mist across the keyboard.
- Reflections stretch and shimmer below each impact.

Music: synthesize an expressive solo piano with soft attack, sustain pedal and roomy reverb. Include a public-domain piece with flowing arpeggios under a slow melody, about 60 seconds, building from sparse single notes to a full climax and returning to stillness. Also let me drop in my own MIDI file and assign voices to colors.

Fixed camera and no interface apart from controls that fade away: play/pause, restart, fullscreen. No text on screen during playback.

Restraint matters: keep blacks truly black, avoid clipping the bloom to white, and dither the dark gradients so they do not band. Drive everything from the audio clock and hold 60 fps in the densest bar.
~~~
