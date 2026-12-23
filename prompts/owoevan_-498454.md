# Opus 5.6 video by @owoevan_

[Original post](https://x.com/owoevan_/status/2135303085094498454)

- **Author:** [@owoevan_](https://x.com/owoevan_)
- **Followers:** 7
- **Posted:** 2026-12-22 17:15 (北京时间)
- **Metrics:** 33 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Falling notes, keyboard and particle bursts come from the frames. The post says this video was made by Fable 5.2, with an Opus 5.6 version to come later; MIDI input, rendering stack and controls are guesses.

## 反推 prompt

~~~text
Build a piano-roll music visualiser that turns a MIDI file into a dark, atmospheric falling-note video. Render at 16:9, 60 fps, in sync with the audio, with both a live browser preview and frame-accurate video export.

Layout: a full 88-key keyboard runs edge to edge along the bottom, about one seventh of the frame height. It is very dim, dark navy keys with barely visible separators, so that only the played notes draw attention. A thin blue-grey line marks the strike edge. Above it is a near-black background with a faint midnight-blue glow rising from the keys.

Notes: no rounded rectangles. Each note is a narrow falling streak of light, bright and slightly wider at its lower tip and tapering to a fine point at the top, like a slow meteor. Length equals duration, so held notes become tall thin columns. Position matches the exact key. Colour separates the voices: warm gold for the melody, cool periwinkle for the accompaniment, pale teal for inner harmony. White-hot core, soft coloured halo, no hard outline.

Impact: when a streak meets the line, its key lights up in the note colour, and a soft beam reflects down over the keyboard and fades as the note releases. The strike also throws a burst of hundreds of tiny glowing specks. They rise and spread through a curl-noise flow, forming branching, coral-like wisps that hang, thin out and die. Loud melody notes produce a large golden cloud; quiet accompaniment notes leave only a few blue sparks. Scale count, speed and lifetime with velocity.

Motion: constant fall speed, about three seconds from the top edge to the keys. Particles are driven by fluid-like motion and drag, not plain gravity fireworks. Sustained notes keep shedding a trickle of sparks while held.

Camera is fixed. No title, no logo, no note names. Keep bloom restrained so neighbouring notes stay distinct, and add slight dithering to avoid banding in the dark gradient. Expose fall time, voice colours, particle amount and glow as settings.
~~~
