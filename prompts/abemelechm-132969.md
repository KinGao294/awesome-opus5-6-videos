# Opus 5.6 video by @AbemelechM

[Original post](https://x.com/AbemelechM/status/2135265783727132969)

- **Author:** [@AbemelechM](https://x.com/AbemelechM)
- **Followers:** 29
- **Posted:** 2026-12-22 14:46 (北京时间)
- **Metrics:** 219 views · 2 likes · 0 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The outfit and the four turnaround angles come from the frames; the character sheet input, 100k+ polygons, detailed textures and full-body rig come from the post. The author says their prompt is attached in the thread, and this is an independent reconstruction, not that text.

## 反推 prompt

~~~text
Using the attached character sheet, build a finished, rigged 3D anime character that matches it from every angle. The character is Ookami Mio in a tattered black gothic gown. Work in Blender through Python and check renders against the sheet as you go.

Target: more than 100,000 polygons, clean silhouette, high-detail hand-painted style textures, soft toon shading.

Match these features:
- Long black hair with choppy ends and one red streak, black wolf ears, pink-red eyes, a small calm mouth
- A small thorny rose-pink crown worn off-centre, and a two-part veil: sheer black fading to grey on one side with a lace edge, ragged white with thin red line patterns on the other
- Fitted black bodice with a white ruffled collar, pale vertical panels, puffed shoulders and long sleeves; one hand in a long red glove, the other bare with a black ruffled cuff
- A huge floor-length bell skirt, open at the front, with a crimson lining. Pleated ruffle tiers trimmed with satin ribbon, jagged torn hems, ripped holes showing red, corset-style lacing and a column of black four-point stars down the back
- Thin rose-gold chains with cross and star charms draped around the skirt
- Black straps on the thighs, grey fade on the lower legs, laced ankle shoes with red soles
- A thick, layered grey-black wolf tail that comes out above the skirt

Build it properly: model hair, tail, ruffles, chains and torn edges as geometry, not as a flat texture. Give cloth some thickness, put separate parts on separate meshes, and avoid the body poking through the clothes. The outfit is asymmetric, so do not mirror it.

Rig the whole body: spine, limbs, fingers, head, eyes and basic expressions, plus chains of bones for hair, ears, veil, tail and skirt. Test the weights with a few poses.

Deliver the model file and a turntable video: 4:5 frame, plain light grey background, even shadowless lighting, relaxed A-pose, full figure always in frame, one smooth 360-degree rotation with no camera shake. Compare front, side and back renders to the sheet and fix differences before finishing.
~~~
