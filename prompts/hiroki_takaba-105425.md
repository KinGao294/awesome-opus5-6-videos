# Opus 5.6 video by @hiroki_takaba

[Original post](https://x.com/hiroki_takaba/status/2135300359967105425)

- **Author:** [@hiroki_takaba](https://x.com/hiroki_takaba)
- **Followers:** 8174
- **Posted:** 2026-12-22 17:04 (北京时间)
- **Metrics:** 505 views · 10 likes · 2 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The reference turntable is on the first sheet and the viewer with its controls on the second; video-to-3D, the VRM T-pose and lip sync come from the post. The export format details and Three.js are guesses.

## 反推 prompt

~~~text
The attached video is a turntable of a blocky voxel knight. Recreate this character as a real 3D model that matches the video as closely as possible, rig it, and put it in an interactive browser viewer.

Study first: extract frames for front, both sides, back and three-quarter views. Work out the voxel grid, proportions and colour of each part from those frames. Do not guess hidden sides when another frame shows them.

Character, to be verified against the video:
- oversized head, short body; large white-grey helmet with stepped edges, five dark vertical visor slots, a red gem block, square ear plates and ridges down the back
- red plume of chunky blocks leaning backward
- tan face, dark eyes under heavy brows, brown moustache and goatee
- layered silver shoulder plates, black sleeves, red tunic with gold trim and silver belt plates, black trousers, big silver boots
- right hand: sword with pale blade and stepped gold guard; left arm: small square silver shield
Keep subtle brightness variation between neighbouring voxels, as in the source. Build real cubes, merged for performance, not a texture on smooth meshes.

Rig: humanoid bones compatible with VRM, including a clean T-pose. Rigid weighting so blocks never stretch. Blink shapes and five mouth shapes for あ, い, う, え, お. Sword and shield are separate attachments. Export the model as VRM as well.

Viewer
Left: white studio background with soft contact shadow. Title ヒーローナイト in a pixel font, and the hint ドラッグで回転、ホイールかピンチで拡大.
Right: a deep red panel with dark red buttons that turn mustard yellow when active:
- ポーズ: 構え / Tポーズ / 歩く / 剣を振る
- まばたき: 自動 / 目を閉じる
- 口の形: あ い う え お
- 表示: 剣 / 盾 / 骨格 / 自動回転
- 視点: 正面 / 左側面 / 背面 / 右側面
Poses blend smoothly, view buttons ease the camera, and everything also works by touch.

Verification: render the model from the same angles as the source frames, place the pairs side by side, list the differences, and correct them until silhouette and colours match. Then test every button for clipping, especially the sword arm in T-pose.
~~~
