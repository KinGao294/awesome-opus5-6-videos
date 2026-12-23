# Opus 5.6 video by @tagcatman1

[Original post](https://x.com/tagcatman1/status/2135314432007999873)

- **Author:** [@tagcatman1](https://x.com/tagcatman1)
- **Followers:** 88
- **Posted:** 2026-12-22 18:00 (北京时间)
- **Metrics:** 73 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The colors, fractal shapes and title come from the frames; the idea of a single formula with changing numbers, and three.js, come from the post. The exact fractal family is an educated guess.

## 反推 prompt

~~~text
Create a full-screen website called 「一式」 (subtitle: "One Formula") where one mathematical formula keeps turning into different living creatures. Use three.js with a raymarched fragment shader.

Core rule: there is only one distance-estimated 3D fractal in the whole piece, for example a hybrid Julia / box-fold / sphere-inversion iteration. Never swap meshes or crossfade between scenes. Every form comes from smoothly changing the same handful of parameters. The viewer should think "that's a shell", then notice it has become a flower, then something with no name.

Forms to find by exploring the parameter space:
- a huge jade-turquoise field of spiral arms like nautilus shells and octopus tentacles, edges beaded with ever smaller curls
- a pink, coral-like bloom of swollen petals and crusty grey pores
- a small orange creature with a smooth glowing body and a trailing limb, like a sea slug
- violet curled organisms with seahorse tails, repeating into a drifting group
Search for at least six stable, beautiful parameter sets, and paths between them that never collapse into noise or empty space.

Material: looks organic and wet. Smooth translucent areas with fake subsurface glow, next to rough mineral crust. Colour by orbit trap so smooth and rough zones separate. Soft key light, strong rim light, ambient occlusion, faint bloom, gentle film grain. Background nearly black, tinted slightly by the current creature's hue.

Motion: slow and continuous, like breathing. Hold each form for a few seconds, then morph for eight to ten with eased, slightly offset parameters so parts change at different times. The camera drifts and slowly orbits, sometimes very close so the form fills the screen, sometimes far back so it floats alone.

Interface: almost none. Opening title in thin white Mincho, set vertically in the center, with small spaced Latin text below, fading after a few seconds. Drag to rotate, scroll to move closer. A tiny optional readout can show the current numbers of the formula.

Performance: adaptive resolution and step count, target 60 fps on desktop and a lighter mode on phones. No shimmering at the edges, no banding in the dark background.
~~~
