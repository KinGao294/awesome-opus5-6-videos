# Opus 5.6 video by @ANAKOS_OFFICIAL

[Original post](https://x.com/ANAKOS_OFFICIAL/status/2135339060277416177) · [Prompt source](https://x.com/ANAKOS_OFFICIAL/status/2135339630417633312)

- **Author:** [@ANAKOS_OFFICIAL](https://x.com/ANAKOS_OFFICIAL)
- **Followers:** 3
- **Posted:** 2026-12-22 19:37 (北京时间)
- **Metrics:** 7 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 作者公开了提示词，按原文收录。

## Prompt

~~~text
Make a ~30-second 1920x1080 30fps narrated explainer, drawn entirely in code
(SVG/Canvas/WebGL, optionally Blender scripted in code). No AI image/video,
no stock or downloaded photos.

TOPIC: "How instant ramen conquered the world"

LOOK: editorial explainer collage. Halftoned cut-out objects, torn paper with
real shadows, tape, graph paper, maps, yellow highlighter, marker circles and
arrows, bold condensed headlines, an animated chart, 12fps paper jitter under
smooth camera moves.

ORIGINALITY: own script, design and title. No existing channel's logo, name or
intro. No real brands or packaging. Show the inventor only from behind.
No invented quotes or fake newspapers.

FACTS: verify every claim on the web with at least two reliable sources. Drop
or soften anything contested. Put a source line on screen for statistics and
save SOURCES.md with claim, URL and date checked.

STORY: a striking number in the first 2 seconds, no title card. Then the
puzzle, the invention (best shot: a noodle cross-section in hot oil, steam
leaving tiny holes, hot water rushing back in), going global on a map, a chart
that lands, and a final line that reframes it all. 70-80 words.

AUDIO: record narration first with a local open-source TTS (Kokoro) and time
the visuals to the words. Burn in short synced captions. Synthesise original
music and effects with numpy, ducked 10 dB under speech, peak -3 dBFS.

TECH: index.html exposes window.renderFrame(t), a pure function of t with
seeded randomness. Write a Playwright script that screenshots every frame and
muxes PNGs + audio.wav into out.mp4 with ffmpeg. No network at render time.

QUALITY: at least 6 distinct shots, text readable on a phone, accurate map.
Render stills across the whole clip, look at them, critique honestly, fix
overlap, clipping and unreadable text, and repeat at least twice before the
final render. Finish with a list of known flaws.

thanks me later
~~~
