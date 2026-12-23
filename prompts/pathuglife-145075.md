# Opus 5.6 video by @pathuglife

[Original post](https://x.com/pathuglife/status/2135274797345145075)

- **Author:** [@pathuglife](https://x.com/pathuglife)
- **Followers:** 393
- **Posted:** 2026-12-22 15:22 (北京时间)
- **Metrics:** 89 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface labels, controls and example characters are read from the frames; the 1-4 image input, one-minute build and downloadable result come from the post. How the model is generated internally is inferred.

## 反推 prompt

~~~text
Build an artifact called "Character maker" with the subtitle "Upload a picture. Get a 3D character that can act." The user uploads 1 to 4 pictures of a character and gets a rigged, animated, downloadable 3D character in about a minute.

How it works: send the pictures to Claude and have it return a structured character description: body proportions, head shape, hair or ears, face, glasses, clothing layers, props and colors. Build the character from that description in Three.js using parametric rounded parts on one shared skeleton, so every character can use the same moves. The style is a smooth, matte, slightly toy-like figure, simplified but clearly recognizable from the reference.

Layout, dark green background, cream text, amber buttons, rounded friendly font:
- Left column: picture slots with remove buttons and "+ Add a side or back view", a large "Build it in 3D" button that becomes "Build it again", a "Double-check it (slower, closer)" checkbox, a Characters row with New plus saved thumbnails, and "Download bundle" with the line "3D model with moves, pictures, and a playable stage." Add a small "Advanced editing" link.
- Main stage: the character on a plain two-tone backdrop with a color that suits it. Name tag top left. Front / Side / Back and Whole / Half / Close-up switches top right. "Drag to turn" hint. Pause button and scrubbable timeline with time readout along the bottom.
- Under the stage, move buttons: Wave, Walk, Dance, Sip, Think, Nod, Shrug, Laugh, Facepalm, Shock, Pose, Point left, Point right, Fall. Next to them a "Make it say..." field with a Say button that moves the mouth.
- Bottom: a text box "Tell Claude what to change about [name]", with Undo, "Re-check with pictures", the hint "Try: bigger ears, a red scarf, make it look older" and a "Change it" button.

Behavior:
- While building, dim the stage and show "Reading your 2 pictures", a progress bar, a changing status such as "Measuring the legs and clothes..." and a Stop button.
- With double-check on, render the result, compare it with the uploaded pictures, fix the differences, then show a short note listing what changed, for example turning a pullover into an open grey hoodie.
- Text edits change only what was asked and can be undone.
- Moves blend into each other. Hands must actually reach the face in Facepalm and the cup must reach the mouth in Sip.

Include two ready examples so the page is never empty: Fox, a fox in a cream shirt with a crossbody strap and a cup, on amber; and Bolt, a small robot on yellow. Export a GLB with all animation clips. Handle bad images and failed builds with a clear message.
~~~
