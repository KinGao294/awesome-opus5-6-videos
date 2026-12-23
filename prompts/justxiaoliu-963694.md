# Opus 5.6 video by @JustXiaoLiu

[Original post](https://x.com/JustXiaoLiu/status/2135327121165963694)

- **Author:** [@JustXiaoLiu](https://x.com/JustXiaoLiu)
- **Followers:** 648
- **Posted:** 2026-12-22 18:50 (北京时间)
- **Metrics:** 21 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The two sheets show a Song-dynasty river city and the Tiananmen/Forbidden City axis; Blender, the Tiananmen model and Along the River During the Qingming Festival are named in the post. Bridge and street action between the sampled frames, durations and render settings are inferred.

## 反推 prompt

~~~text
Using Blender through Python scripts only, model, light, animate and render two separate cinematic films of historic Chinese architecture. No downloaded models or images. Each about 30 to 45 seconds, 16:9, no text.

FILM A: "Along the River During the Qingming Festival" as a living place
Setting: a Northern Song river capital in early morning. Hazy, low golden sun, pale blue-green water, thin mist, muted natural colour.
1. Rise slowly from behind a weeping willow whose fine green strands sway in front of the lens, revealing a moored river boat with a curved woven canopy, and mist over the far bank.
2. Glide low under the dark timber arch of the great woven-beam bridge. Heavy interlocking logs pass overhead, sunlight blinks through the gaps, and the river opens ahead with sailing boats and sloping banks.
3. Follow a camel caravan and its handlers from behind through a deep, dark city gate. They are near-silhouettes; the bright street with a two-storey timber shop grows in the opening.
4. Crane up over a grey tiled roof ridge with curled end ornaments, to a panorama of red timber halls, watchtowers on a crenellated wall, pagodas in the haze, green trees and drifting kitchen smoke.
Populate streets and boats with simple figures in Song clothing with varied, unsynchronised walks. Use correct Song features: bracket sets, gentle roof curves, grey tile, no Qing ornament.

FILM B: the Tiananmen axis, empty and monumental
Setting: clear early morning, warm side light, long shadows, crisp blue sky, no crowds or vehicles.
1. High aerial over the gate, the curved moat, the rows of white marble bridges, and layers of golden roofs and dark pines behind.
2. Descend to eye level on the central bridge, perfectly symmetrical: carved balustrade posts on both sides, two dragon-wrapped marble huabiao columns, the red wall with five arched gateways, the double-eaved golden hall above.
3. Move straight up to the central arch until the rough red plaster and white stone base fill the frame.
4. Continue through the dark vaulted tunnel, light sliding along polished paving, and emerge toward the next gate framed exactly in the opening.
Model individual tile ridges, painted blue-green brackets, red columns, lattice doors, balusters and worn flagstones.

TECHNIQUE FOR BOTH
Real-world scale in metres, geometry-node instancing for tiles, trees and railings, procedural PBR materials with edge wear and dirt, physically based sky, volumetric haze, subtle film grading, natural motion blur. Camera moves are slow, eased and collision-free. Render still previews of each shot first, inspect proportions, floating parts and clipping, fix them, and only then render the final animation.
~~~
