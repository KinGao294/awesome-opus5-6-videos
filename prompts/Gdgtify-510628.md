# Opus 5.6 video by @Gdgtify

[Original post](https://x.com/Gdgtify/status/2135344852988510628)

- **Author:** [@Gdgtify](https://x.com/Gdgtify)
- **Followers:** 7917
- **Posted:** 2026-12-22 20:01 (北京时间)
- **Metrics:** 47 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface, poster layouts and tracked examples come from the frames; the "works with any uploaded video" requirement comes from the post. The post says an image prompt was used as reference, which is not shown, so the tracking method and exact behaviors are inferred.

## 反推 prompt

~~~text
Build a browser tool called "Understudy" that turns motion in a video into kinetic typography. Objects tracked in a clip act as stand-ins for letters: when the object moves, its letter moves the same way on a poster next to the footage. It must work with any video the user uploads, entirely client-side.

LAYOUT
- Left, about three quarters of the width: the poster stage, a transport row, and a motion timeline. The whole left side takes the background color of the current poster.
- Right: a white inspector with tabs Cast, Motion, Look, Export, plus undo and redo.
- Top bar: heavy grotesque wordmark "Understudy", demo buttons "Shell game", "Kick it", "Pour", "Fetch", then "Open a clip", "Camera", "By hand". Uploaded clips appear as extra tabs.
- Flat rectangular buttons, black when selected. No gradients, no shadows on controls.

POSTER STAGE
Combine the footage and one flat field of color in a single Swiss-style poster, with tiny two-line captions along the bottom showing live facts (touches, letters, seconds, frames).
- Shell game: footage of three red cups shuffled on a white table on top, crimson field below, big amber cut-paper letters E, T, A. Each letter follows one cup, so the shuffle spells ETA, TEA, ATE, EAT. Caption keeps a "Spelled so far" list.
- Kick it: a person juggling a ball on the left, navy field on the right, chunky rounded lime lettering "kick it". The dot of the first i is the ball and bounces with it as a white circle.
- Uploaded clip: yellow field, black heavy "MOVE", with the red O driven by the tracked object.

TRACKING
- User draws a box on an object; track it frame by frame with template matching or optical flow and re-acquire after occlusion. "Re-aim" corrects a lost track, "Track another object" adds more, each with its own color.
- With Markers on, draw colored corner brackets, a small name tag and a short fading motion trail over the footage.
- "By hand" lets the user drag a path when tracking fails.

CAST PANEL
- Text field for the word.
- "Who plays whom": list of objects with letter counts, then a row of letter tiles colored by the object assigned to them. An i splits into stem and dot. Buttons: All letters, One each, Clear. Letters can also be tapped on the poster.
- "Where the letter goes": "From its place" keeps the letter in the word and copies the relative motion; "On the object" puts it exactly where the object is in the picture.
- "Letter by letter" or "As one piece", and "Reset this take".

TRANSPORT AND TIMELINE
Pause, -1, +1, speed, time readout, Set in, Set out, Full, Raw motion, Markers, Sound. Below, plot each object's motion as thin black curves with draggable in and out handles, a playhead with colored dots on each curve, and labels wherever a word is spelled.

MOTION
Smooth the tracked data just enough to remove jitter but keep the snap of real movement. Letters tilt slightly with velocity and settle with a little weight. Sound toggles small hits on contacts. Export the poster as video.

Open on the shell game already playing, so the idea is clear in three seconds.
~~~
