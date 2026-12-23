# Opus 5.6 video by @heyadeel

[Original post](https://x.com/heyadeel/status/2135339506652119246)

- **Author:** [@heyadeel](https://x.com/heyadeel)
- **Followers:** 2645
- **Posted:** 2026-12-22 19:39 (北京时间)
- **Metrics:** 71 views · 4 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The split screen compares Astra 6.3 and Opus 5.6, both labelled Extra, on one prompt; this is rebuilt from the states both sides share. Those states come from the frames, while spring settings and state order are inferred.

## 反推 prompt

~~~text
Recreate Apple's Dynamic Island animations as faithfully as you can in a single HTML file. No phone frame, only the island itself, floating in the center of a very light grey, softly vignetted background with a faint shadow beneath it. It should play through all states automatically and loop, 60 fps.

What matters is the motion. The island is one continuous piece of black material that changes shape. It never fades out and gets replaced by another box.

States, in order:
1. Idle: a small, pure-black pill.
2. Now playing: the pill stretches wide. Left, a rounded-square album cover with an abstract colorful gradient. Middle, an invented song title in white with the artist in grey below. Right, a small audio waveform in blue-violet tones taken from the cover, its bars moving independently.
3. Timer: it contracts to a medium pill. An amber circular progress ring on the left and a countdown from 05:00 in tabular figures, so digits change without shifting the layout.
4. Success: it morphs into a near-square with large continuous corners. A green ring draws itself, then the check mark strokes in, with "Done" below in white and a very subtle green glow.
5. Return to the idle pill and pause before looping.

Motion details:
- Animate width, height and corner radius together with springs, using velocity from the previous state. Slight overshoot when expanding, tighter and faster when closing.
- Width leads height by a few milliseconds so the shape feels elastic, like liquid being pulled.
- Content is separate from the container: old content blurs, scales down to about 90% and fades quickly; new content arrives a moment later from blurred and small to sharp. Text must never be stretched by the morph.
- Use a true superellipse for the corners rather than a plain border radius.
- Hold each state for around 1.5 to 2 seconds so it can be read, with transitions of roughly half a second.

Use SF Pro or the system font, and make icons and artwork in SVG or CSS. Let the user click the island to advance manually, and respect prefers-reduced-motion. Compare your result with the real behavior and refine timing before you finish; avoid generic ease-in-out.
~~~
