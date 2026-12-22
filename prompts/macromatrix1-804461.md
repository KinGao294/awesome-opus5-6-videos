# Opus 5.6 video by @MacroMatrix1

[Original post](https://x.com/MacroMatrix1/status/2135177442700804461)

- **Author:** [@MacroMatrix1](https://x.com/MacroMatrix1)
- **Posted:** 2026-12-22 08:55 (北京时间)
- **Metrics:** 71 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 根据画面推测（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a 2:41 vertical talking-head news short. The presenter is real camera footage and the clips shown above them are other people's posts, two of them labelled "Created by Claude Opus 5.6". The prompt therefore covers the edit and assumes the footage is supplied.

## Prompt (inferred from frames)

~~~text
Edit my talking-head recording into a vertical news short about the Claude Opus 5.6 release. 720x1280, about 2 minutes 40 seconds. I'm giving you the camera footage and a folder of post clips with their author names, handles and avatars. Use HTML for the graphics and ffmpeg for the assembly.

Layout, fixed for the whole video:
- bottom 3/8 of the frame: me talking to camera, cropped so my head and the microphone stay in shot. Don't retouch or alter my face or my words.
- top 5/8: pure black, holding one post card at a time

Post card: round avatar, display name in bold white, blue check, grey handle, one or two lines of post text cut off with "…", then the clip in a 16:9 window with softly rounded corners. The clip plays while I talk about it. When the clip was made by the model, add a small centered line below it with the orange starburst icon: "Created by Claude Opus 5.6". Only use that label where my notes say it's true.

Captions sit between the card and my video. Transcribe my speech, show two to four words at a time, bold white rounded sans, centered, timed to the word. Highlight one key word per phrase in yellow-green, only when it deserves it. Check product names and numbers by hand.

Pacing: cut dead air, breaths and repeated takes. Change the card whenever I move to a new point, and match each card to the sentence it supports: simulations while I talk about simulation, the product announcement while I talk about the product. Quick clean swaps, no flashy transitions. Slight punch-ins on my footage for emphasis.

Keep my voice clear and level, clip audio muted or very low. Watch the full export once and fix any caption that covers a face, drifts out of sync or runs past the frame.
~~~
