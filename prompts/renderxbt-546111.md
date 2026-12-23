# Opus 5.6 video by @renderxbt

[Original post](https://x.com/renderxbt/status/2135372878149546111)

- **Author:** [@renderxbt](https://x.com/renderxbt)
- **Followers:** 31
- **Posted:** 2026-12-22 21:52 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The player layout, labels, graph and gaze line are visible in the frames, including the on-screen label "Simulated sightline"; the joke about where the man is looking comes from the post. The implementation steps are inferred, and the source footage is treated as supplied by the user.

## 反推 prompt

~~~text
I'm attaching a 9.7-second street interview clip (291 frames, 30 fps) filmed outside a football stadium. Two people are talking: a tall man in a burgundy zip-neck sweater and an interviewer holding a small microphone. Build an eye-tracking analysis player around this clip and render the result as a video. Do not alter the footage or the people in it, only add graphics on top.

Tracking:
- follow the man's face and visible eye through every frame, with light smoothing so the marker does not jitter
- estimate horizontal and vertical gaze direction from head pose and iris position
- leave a gap in the data when he blinks or the eye is hidden, don't invent values
- this is an estimate, so label it clearly as "SIMULATED SIGHTLINE"

Overlay on the footage: a small white ring with a dark centre on his eye, a thin white line with little tick marks running from it, and a larger crosshair reticle at the estimated gaze point. The line stretches and swings as his attention shifts.

Interface: light, calm product design. Very pale grey-green background, white rounded cards, soft shadows, clean black sans-serif.
- Top: the video in a large rounded frame, a "1x" speed pill top left, caption "FAN INTERVIEW / EMIRATES" bottom left, the simulated label bottom right.
- Middle left: card "Eye detail" with a "3.0x" badge, showing a stabilised close crop of the eye with two tiny white triangles marking the eyelids.
- Middle right: card "Eye movement" with a fine grid and two curves, blue for Horizontal and orange for Vertical. The part already played is solid, the rest is faded. A vertical playhead carries a dot on each curve.
- Bottom: a transport bar with previous, pause and next buttons, time in seconds, a filmstrip of thumbnails with a white scrub handle, and a frame counter like "F 145 / 291".

Everything is driven by the same frame number: overlay, eye crop, graph, scrub handle and counters must stay exactly in sync. Dragging the filmstrip scrubs all of them.

Play the clip once at normal speed, with no extra camera moves or effects. The comedy comes from how serious and clinical the interface is. After the analysis, cut to a plain full-width closing shot from the supplied footage on black, without any overlay.
~~~
