# Opus 5.6 video by @IHayato

[Original post](https://x.com/IHayato/status/2135282350913413204)

- **Author:** [@IHayato](https://x.com/IHayato)
- **Followers:** 482694
- **Posted:** 2026-12-22 15:52 (北京时间)
- **Metrics:** 4974 views · 17 likes · 0 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character, outfit, run cycle and three-angle turntable come from the frames; building it in Blender alone without Tripo comes from the post. Polygon budget, rig details and export format are inferred.

## 反推 prompt

~~~text
Using only Blender and Python (bpy), model, texture, rig and animate an anime-style game avatar. Do not use any image-to-3D service, downloaded base mesh or asset pack.

Character: a young adult kunoichi, athletic, about 6.5 heads tall, with a calm and determined expression.
- Hair: near-black, in a very long high ponytail reaching the hips and fading to magenta at the tips. Straight bangs, thin side locks, a red ribbon at the tie with two hanging tails.
- Face: clean anime proportions, large reddish-brown eyes with highlights, small nose and mouth, smooth shading without lumps.
- Outfit: a short-sleeved crimson-pink wrap tunic with black collar and trim, split hem panels, a wide black obi with a thin gold cord tied in front, black shorts, black forearm guards, and tall black boots with pink soles.

Build:
- Real geometry for the hair strands, collar, belt, cord, guards and boots, with visible thickness at the edges. Clean quads, edge loops at the shoulders, elbows, hips, knees and face, mirrored where possible.
- 20k to 35k triangles in total, one material set, UV unwrapped, hand-painted-style textures generated in code.
- Toon shading in two or three steps with a soft rim light and a glossy band on the hair. Avoid grey, dirty shadows on the skin.

Rig: a humanoid skeleton with standard bone names, fingers, eye bones, and extra chains for ponytail, ribbon and tunic hem. Clean weights, no collapsing knees or elbows, no cloth passing through the thighs.

Animation: a subtle breathing idle and a seamless run cycle with a clear flight phase, strong arm swing, forward lean and delayed follow-through in the ponytail and hem. Feet must not slide.

Presentation video: three equal vertical panels side by side showing the same moment from the back, side and front, while the camera orbits. Start with the idle, switch to the run, return to the idle. Blue-grey studio with a large grid floor, a pale sky backdrop and one hard sun casting a long clear shadow.

After each stage, render front, side, back and face close-ups, compare them with this description, and fix proportions, gaps, clipping and hair shape before moving on. Deliver the .blend, a GLB or FBX for Unity, and the build script.
~~~
