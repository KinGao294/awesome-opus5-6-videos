# Opus 5.6 video by @projectmuse_ai

[Original post](https://x.com/projectmuse_ai/status/2135299161230913996)

- **Author:** [@projectmuse_ai](https://x.com/projectmuse_ai)
- **Followers:** 2600
- **Posted:** 2026-12-22 16:59 (北京时间)
- **Metrics:** 228 views · 3 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The editor layout, tracks and preview modes come from the frames and the feature list from the post. The author says the tool was made with Opus 5.5 and that the dance footage is CapCut/Seedance 2.5 output; Opus 5.6 is only suggested as able to build something similar.

## 反推 prompt

~~~text
Build "コレオエディター" (Choreo Editor), a local web app for arranging dance choreography clips against a song by bars and beats, not seconds. Japanese UI. It runs in the browser with a small local backend using ffmpeg, and saves projects as readable JSON in a local folder.

Purpose: I have many short videos of choreography ideas, each filmed to a different tempo. I want to snap them together like puzzle pieces on my own song, export a reference video, generate a finished dance video from it elsewhere, then bring that video back and compare it with the choreography in perfect sync.

Features:
- Song setup: load audio, detect BPM and the first beat, allow manual correction, show bar numbers. Mark sections (Verse, Pre-Chorus, Chorus), lyrics per phrase, singer or formation labels.
- Clip library: register a video, detect the BPM of its soundtrack and its beat positions, store in-point and length in beats. List with thumbnail, name, beat count, speed and a 置く button, plus search.
- Timeline: drop a clip and it automatically gets the playback speed that matches the song BPM and snaps its beats to the song's beats. Snap options such as half-beat. Move, trim, split, duplicate, delete, loop a range, metronome.
- Generation units: a dedicated lane for marking ranges (for example "#8 25秒"), each exported as its own reference video.
- Takes: import generated videos onto their own track. Detect their beats too, so an offset start still lines up.
- Comparison preview: choreography only, take only, overlay, half-transparent, side by side, top and bottom, and picture-in-picture with adjustable corner and size. Also a blur slider for the choreography video, for privacy.
- Export: whole song, selected range or per unit, as MP4 with the original audio. JSON includes clip positions, speeds and lyrics so other tools can rebuild the timeline.

Layout: dark charcoal-violet theme. Top bar with project name and a pink-violet gradient 書き出し button. Left: clip library with parts, material and take counts. Center: preview with mode buttons below it. Right: inspector and short usage steps with keyboard shortcuts. Bottom half: transport, then a timeline of stacked lanes: bar ruler, pink section blocks, violet lyric blocks, green, yellow and pink label blocks, lavender waveform, outlined generation-unit bars, several choreography tracks with thumbnail strips, and a yellow playhead through everything.

Playback must stay frame-accurate, and scrubbing must be smooth with dozens of clips. Shortcuts: Space play, arrows to move by beat, S split. Include undo and redo and autosave. Test with clips at 100, 120 and 150 BPM on a 134 BPM song and verify beats align within one frame.
~~~
