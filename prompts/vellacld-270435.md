# Opus 5.6 video by @vellacld

[Original post](https://x.com/vellacld/status/2135330929778270435)

- **Author:** [@vellacld](https://x.com/vellacld)
- **Followers:** 6023
- **Posted:** 2026-12-22 19:05 (北京时间)
- **Metrics:** 484 views · 17 likes · 1 reposts · 14 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The editor, GLSL code, preview and head-building stages come from the frames; the 187 lines of math, the starting sphere and the lack of photo, camera or 3D software come from the post. The exact motion between stages and the ending are inferred.

## 反推 prompt

~~~text
Create a 16:9 screen-recording-style film in which a portrait bust of Elon Musk is sculpted live out of pure math. One GLSL fragment shader, raymarched signed distance fields, about 187 lines. No photo, no mesh, no texture, no Blender. Keep the depiction neutral and respectful, clearly a digital sculpture.

Frame: a macOS-like desktop. The left 45 percent is a dark code editor with the tab "musk.glsl", line numbers, syntax colors and a blue status bar. The right side is a live preview, "preview — localhost:8080", with a dark grey studio backdrop and a small green "reloaded" note at each update. A clock in the menu bar jumps from late evening to after 2 a.m. to show time passing.

The code is typed in commented blocks, and each block changes the model as soon as it is finished:
1. "helpers": hash, noise, fbm, smooth min and max. The preview shows a plain matte clay sphere.
2. "skull and jaw": the sphere stretches into a cranium, cheeks and a strong chin.
3. "brow and eye sockets", then "nose": hollows sink in, and the ridge and nostrils grow out.
4. mouth, "eyes" and "ears": closed lips with a slight smile, eyelids and eyeballs, ears blended to the skull.
5. "skin and light": clay becomes skin with warm subsurface tone, redness, faint stubble, brows, pale green-grey eyes and catchlights.
6. Hair: short brown strands swept up from the forehead. Then a black jacket with a high collar.

Every shape must morph smoothly through a uniform that eases from 0 to 1. No popping. The displayed code must be the real code that produces the image.

Light: large soft key from the upper left, weak fill, subtle rim, soft shadows and ambient occlusion that show the form while it is still clay.

Motion: the head turns slowly between three-quarter views, and the mouse cursor occasionally drags it. Typing speeds up on long lines and pauses before big changes. End with the finished portrait held in a slow turn. Quiet key clicks and a low ambient tone.
~~~
