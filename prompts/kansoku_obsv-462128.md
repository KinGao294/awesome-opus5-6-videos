# Opus 5.6 video by @kansoku_obsv

[Original post](https://x.com/kansoku_obsv/status/2135324761815462128)

- **Author:** [@kansoku_obsv](https://x.com/kansoku_obsv)
- **Followers:** 2
- **Posted:** 2026-12-22 18:41 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character and viewer behaviour come from the frames; the turntable and three-view reference workflow and the "high" effort setting come from the Japanese post. The attached references are assumed.

## 反推 prompt

~~~text
I am attaching a turntable and a three-view sheet (front, side, back) of an anime character. Model her head and shoulders in 3D purely from code and show the result in a browser viewer I can orbit. Work mostly on your own: build, render from the same angles as the references, compare, fix, repeat until the silhouettes match.

Character:
- a cat-eared girl with a chin-length, messy, layered bob, dark plum at the roots fading to bright violet at the tips, with loose curled strands on top and small flicks at the sides
- large cat ears in the same plum with pink inner skin and tufts of white fur
- sharp green eyes with vertical slit pupils, thin brows, a small closed cat-like smile
- three red whisker marks painted on each cheek
- two torn parchment talismans hanging in her hair, one by each side, with glowing purple swirling glyphs and burnt, stained edges
- a twisted red cord running around the head, knotted into a bow at the side, with a long red tassel
- a dark red leather collar with gold eyelets and a big round gold bell

Modelling: hair is built from individual tapered locks with real thickness and overlap, not one shell. The head must hold up in profile: a proper nose, lips and chin line, and eyes that sit correctly when seen from the side. Talismans, cord, tassel and bell are separate geometry. Finish the neck and shoulders with a clean cut.

Shading: cel look with two or three tones, a soft hair highlight band, warm shadow on the skin, thin dark outlines of varying width including inner lines between locks. Fix face shadows with custom normals so no ugly triangles appear.

Viewer: plain pale lilac-grey background, no interface clutter. Drag to orbit, scroll to zoom, smooth damping. It should look like a drawing from the front, three-quarter, side and back, and stay clean when zoomed in on the eyes. Add small secondary motion to the tassel, talismans and bell if it does not hurt the shapes.
~~~
