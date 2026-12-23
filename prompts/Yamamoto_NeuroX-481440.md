# Opus 5.6 video by @Yamamoto_NeuroX

[Original post](https://x.com/Yamamoto_NeuroX/status/2135329973330481440)

- **Author:** [@Yamamoto_NeuroX](https://x.com/Yamamoto_NeuroX)
- **Followers:** 1151
- **Posted:** 2026-12-22 19:01 (北京时间)
- **Metrics:** 164 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The brain viewer, Japanese region list and highlight behavior come from the frames; the comparison to Elements neurosurgical planning software comes from the post. The data source and technology are inferred.

## 反推 prompt

~~~text
Build an interactive 3D brain atlas as a web app, in Japanese, with the visual quality of professional neurosurgical planning software. Use Three.js and an openly licensed, anatomically segmented brain mesh set (for example FreeSurfer-style cortical parcellation plus subcortical structures). Do not fake the anatomy with noise. It is for education only, not for clinical use.

Layout: a dark teal page with a soft radial glow. The 3D view fills the left two thirds. A darker scrolling panel on the right lists all regions. Title at top left: 「脳の3Dアトラス」, with a small hint below: 「ドラッグで回転、ホイールやピンチで拡大、クリックで領域名」.

Model:
- both hemispheres with clear gyri and sulci, in matte pinkish beige
- cerebellum in a warmer salmon with fine folds, cream brainstem
- deep structures in distinct colors: blue, cyan, red, magenta, orange and green
- soft studio light, ambient occlusion in the sulci, a gentle sheen, no harsh specular

Region list: grouped under 前頭葉, 頭頂葉, 側頭葉, 後頭葉, 帯状回, 島 and deep structures. Each row has a colored dot by lobe and a name with side, for example 「左 下前頭回 三角部」, 「右 下側頭回」, 「左 下頭頂小葉（角回周辺）」.

Interaction:
- drag to rotate with light inertia, wheel or pinch to zoom
- hovering over a region shows a small dark tooltip with its name
- clicking on the mesh or a row selects it: the region turns bright yellow, a white label with a thin leader line follows it, the row turns coral and scrolls into view
- selecting from the list rotates the camera smoothly so the region faces the viewer
- regions can be hidden to expose the deep structures underneath
- a button 「表示を最初に戻す」 restores the initial view

Left and right must be correct from every angle, labels must never drift off their region, and rotation must stay smooth on a laptop. Verify each region name against the atlas labels before finishing.
~~~
