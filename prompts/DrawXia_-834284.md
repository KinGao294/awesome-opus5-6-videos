# Opus 5.6 video by @DrawXia_

[Original post](https://x.com/DrawXia_/status/2135340606339834284)

- **Author:** [@DrawXia_](https://x.com/DrawXia_)
- **Followers:** 3839
- **Posted:** 2026-12-22 19:44 (北京时间)
- **Metrics:** 250 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The four themes, lettering, lanes and HUD come from the frames; "bomb" (ボム), meaning the note-hit explosion, comes from the post. The file format, sprite sizes and frame counts are assumptions.

## 反推 prompt

~~~text
Create a set of "bomb" effects (the explosion that plays when a note is hit) and matching judgement lettering for a 7-key plus scratch BMS rhythm game skin, in the style used by LR2 and beatoraja. Generate everything with code and export it as ready-to-use sprite sheets with transparent or additive-black backgrounds.

Make four complete themes. Each has its own bomb animation and its own judgement font covering GREAT, GOOD, BAD, POOR and the digits 0 to 9 for the combo count.

1. LR: classic arcade blue. A white-hot core, a thin expanding ring, short light spikes and fine blue dust that drifts up. Angular techno capitals with a white to blue gradient and a dark outline.
2. CRT: phosphor green. A bright centre, a rounded-square shockwave drawn with scanlines and long thin diagonal and vertical rays ending in dots. Blue segmented letters crossed by horizontal scanlines with a slight glow.
3. Neon City: electric yellow. Jagged lightning crawls outward, with square pixel debris and a few magenta and cyan glitch fragments. Cyan letters sliced and shifted horizontally as if glitching.
4. Steampunk: a burst of white-gold sparks like metal on a grinding wheel, falling embers and a puff of grey steam afterwards. Each letter is a glowing amber filament inside its own small glass tube with a brass base.

Animation rules: full brightness in the first frame so the hit feels instant, biggest shape within 3 frames, then a quick decay, gone in about 250 to 300 ms. The centre must stay on the judgement line. Effects must overlap cleanly when several lanes are hit at once and never hide incoming notes for long. Add a looping variant for held long notes.

Build a preview player too: black background, dark grey lanes, white and blue notes, a red scratch lane at left, a cyan glow above a solid blue judgement line, and "GREAT 1239" floating mid-lane with the combo increasing. Around it, place a small condensed HUD with EX SCORE, FAST/SLOW, RATE, HAZARD GAUGE and HI-SPEED. Show the theme name at the upper left, for example "Steampunk_notenmetsu / Steampunk".

Play the same dense note pattern for each theme, a few seconds each, at 60 fps with key sounds, so they can be compared directly. Deliver the sheets, frame layout, timings and the skin definition snippets.
~~~
