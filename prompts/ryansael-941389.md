# Opus 5.6 video by @RyanSael

[Original post](https://x.com/RyanSael/status/2135297892994941389)

- **Author:** [@RyanSael](https://x.com/RyanSael)
- **Followers:** 13273
- **Posted:** 2026-12-22 16:54 (北京时间)
- **Metrics:** 762 views · 9 likes · 0 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The remade launch film, 19 scenes, one HTML file, no footage and playable scenes come from the post. Four scenes and the player interface are visible in the frames; the remaining scenes and exact interactions are inferred.

## 反推 prompt

~~~text
Remake the Claude Opus 5.6 launch film as code. One self-contained HTML file, 19 scenes, no footage, photos or video. Every image is generated live with WebGL shaders and simulations, and the viewer can stop the film and play with any scene.

The visual thread: every scene contains a large curved horizon arching across the frame, so completely different subjects match when they cut. Treat each as real macro, microscope or scientific imagery on a dark background, with believable optics, grain, focus and imperfections. Not generic abstract art.

Include these scenes:
- Fingerprint: glowing blue and violet ridges made of tiny wet dots under a 455 nm lamp, with sparkling dust above. Pressing leaves a dark print that slowly recovers.
- Light through water: a violet caustic web folding and sharpening. Drag to move the lamp and stir the surface.
- Crystals in polarised light: orange, gold and blue crystals growing in jagged fronts against fibrous olive bands. Drag to rotate the polariser and shift the colours; tap to melt a patch and watch it grow back.
- Brain scan: a greyscale MRI slice with skull and folded tissue, slightly pixelated. Drag to move through the depth.
Create the other fifteen in the same spirit, for example an insect wing, a soap film, an iris, frost, a planet limb, magnetic liquid, a leaf, woven thread, ink in water, sand ripples, a cell dividing, a vinyl groove, lava, feathers and city lights from orbit. Give each its own rendering method and a meaningful interaction.

Film mode: plays automatically with match cuts along the shared curve, quick at first and slower toward the end, with subtle camera drift. White book-serif titles appear in the space above the arc, ending with "Opus 5.6 and Sonnet 5.6".

Player: scene name at lower left, a one-line instruction such as "Drag to turn the light. Tap to melt", and a small monospaced live reading taken from the simulation. At bottom centre, a dashed curved timeline that echoes the horizon, one dash per scene, with a draggable dot. Below it, small round controls for reset, scene list, "Hold here" or "Play film", sound and full screen. An info button sits at top right. The cursor becomes a hand over the picture. Touching the image pauses the film on that scene; "Play film" continues without a jump.

Synthesise the soundtrack and a responsive sound for every scene with Web Audio. Compile shaders ahead of time, only run the current and next scene, scale resolution to hold 60 fps, support touch and keyboard, and test all 19 scenes individually.
~~~
