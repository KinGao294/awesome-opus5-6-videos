# Opus 5.6 video by @expo_nulltetra

[Original post](https://x.com/expo_nulltetra/status/2135292924934123733)

- **Author:** [@expo_nulltetra](https://x.com/expo_nulltetra)
- **Followers:** 0
- **Posted:** 2026-12-22 16:34 (北京时间)
- **Metrics:** 2 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The three-panel comparison, character and outline overlay come from the frames; the Japanese panel labels are quoted as shown. The post mentions laborious fine-tuning in "Dots"; the source footage, 3D method and iteration loop are inferred.

## 反推 prompt

~~~text
I am giving you a turnaround video of an anime character's head. Rebuild it as a real 3D model in code that matches the reference from every angle, and prove the match with a comparison video.

Reference character: a cheerful girl, chestnut-brown hair, large brown eyes, small open smile. Pointed cat ears with pink inner skin and fluffy white fur, loose bangs, long side locks, a high ponytail tied with a dark red ribbon that hangs in two tails. Bust cropped at the neck, white background.

Model requirements
- Actual geometry that holds up through a full 360 degrees, not a set of swapped drawings or a flat billboard.
- Separate parts: skull and face, ears, bangs, side locks, back hair, ponytail, ribbon, neck. Sculpt the hair as overlapping tapered clumps.
- Anime rendering: soft two-step shading, painted strand lines, a gentle highlight band across the crown, thin dark brown contour lines, slight blush. Eyes and mouth must stay flat and readable in front view yet foreshorten correctly toward profile.
- Clean profile: small nose, lips and chin in the right place, ponytail volume behind the head.

Matching process
1. Extract frames across the whole rotation and estimate the camera angle and scale for each.
2. Render the model at the same angles.
3. Compare silhouettes, ear tips, eye position, ribbon position and hair ends. Find the worst angle, correct the geometry, and repeat. Do not fix one view by breaking another. Number each version.

Final output: a seamless looping video on a pale grey page with three equal white panels, turning in perfect sync.
- Left, titled "元の回転": the original rotation.
- Middle, titled "作成モデルの回転" plus the version number: my model.
- Right, titled "重ねて回転": both blended semi-transparently, with the original's outline in blue and the model's in red, and a small legend "青＝元 赤＝モデル".

Constant slow turntable speed, locked camera, no zoom, no extra effects. Differences should be easy to see, not hidden.
~~~
