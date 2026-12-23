# Opus 5.6 video by @nakazakifam

[Original post](https://x.com/nakazakifam/status/2135286056232653139)

- **Author:** [@nakazakifam](https://x.com/nakazakifam)
- **Followers:** 3408
- **Posted:** 2026-12-22 16:07 (北京时间)
- **Metrics:** 547 views · 6 likes · 1 reposts · 4 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The girl, train, making-of stages and captions come from the frames; Blender, the GPT Image reference and window scenery, ElevenLabs voice, Soniox timing and HyperFrames come from the post. The narration and camera path between sampled frames are inferred.

## 反推 prompt

~~~text
Recreate the attached illustration as a real 3D scene in Blender, driven by Python, so that it still looks like a hand-drawn anime frame when the camera moves. Then make a short making-of video in Japanese that shows how it was built.

Character: a girl with a black bob and blunt bangs, brown eyes, large cream over-ear headphones, a thick dark-red knitted scarf and a mustard duffle coat with leather tabs and rope-tied toggles. Calm, a trace of a smile. Model all of it as actual geometry, including separate hair strands, headphone band and scarf folds.

Place: inside a commuter train at sunset. Hanging ring straps, luggage rail, window frames, and outside a burning orange and violet sky over hills and town silhouettes. Use the supplied painted scenery image outside the windows, scrolling at the right speed.

Anime rendering:
- two or three flat tones per material with clean shadow shapes, warm orange rim on hair and cheek from the window side
- ink outlines of varying width from geometry, thinner inside the face
- control the face shadow by hand, with edited normals or a mask, so it never turns muddy
- the nose and mouth lines depend on camera angle: draw different lines for profile, three-quarter and front, and blend between them without popping
- shapes corrected per view when the pure 3D form looks wrong as a drawing

Acting: slow breathing, blinks at irregular intervals, eyes that lead small head turns, straps swinging together with the train's sway, sunlight bands passing across her.

Video structure, 16:9, about a minute:
1. Finished shot, presented as if it were a drawing. Then the camera orbits and reveals that it is 3D.
2. Cream background with big Mincho headings. 形: grey clay model. 動き: the clay model moves while the actual act.py code scrolls at left. 色: "ふつうに光を当てる" shows ordinary lighting looking like a plastic doll.
3. Switch to cel shading and outlines, one step at a time. Close-up of the nose with a red circle: "だから 角度に合わせて描き分ける".
4. Put her in the train, turn on the sunset, return to the finished shot with a slow camera move.

Captions: white Japanese text in dark boxes, one short phrase at a time, synced to a natural ElevenLabs narration, with quiet acoustic music. Assemble in HyperFrames. Compare renders with the reference at the same angle and fix differences before the final pass.
~~~
