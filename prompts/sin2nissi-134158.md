# Opus 5.6 video by @sin2nissi

[Original post](https://x.com/sin2nissi/status/2135354370221134158)

- **Author:** [@sin2nissi](https://x.com/sin2nissi)
- **Followers:** 451
- **Posted:** 2026-12-22 20:38 (北京时间)
- **Metrics:** 22 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Snow slope, trees, snowboarder, tracks and speed HUD are from the frames; the post says Astra handled tree transparency and track shape while Opus 5.6 refined the cedar trees. The prompt therefore describes an iteration on an existing game, with technical details inferred.

## 反推 prompt

~~~text
Continue working on my browser snowboarding game set on Mt. Hyonosen (氷ノ山) in Japan. Keep the current terrain, controls and HUD. This pass is about making the backcountry forest and the snow look believable.

Current view: a third-person chase camera high behind a small rider in a dark helmet and yellow jacket, looking down a wide powder face with a forested valley below. Bottom left are two dark translucent pills: the area name ("氷ノ山のあたり", or "林の中（木に注意）" with a green tree icon when in the forest) and a large speed readout in km/h.

1. Cedar trees (main task). Replace the generic conifers with Japanese sugi:
- tall straight trunk with reddish-brown bark, narrow conical crown, drooping layered branches with dense clumped needles
- snow sits on the upper side of each branch in uneven pads, with dark green showing beneath and in the gaps
- at least five variants with random height, lean, rotation and snow load, no visible repetition
- place them upright against gravity regardless of slope, in natural clusters that thin out toward the open face
- instanced, with three levels of detail and a matching distant impostor so the valley can hold thousands without popping

2. Trees hiding the rider. When a tree comes between camera and rider, fade just that tree with dithered transparency over about 200 ms and restore it afterwards. Keep its shadow. The rider must never be lost.

3. Tracks. The board leaves one continuous carved groove that follows the real path: narrow and deep on edge, wide and shallow when sliding, with a raised lip on the outside of the turn and soft blue shading inside. It must hug the terrain with no gaps, flicker or floating strips, and stay visible behind the rider.

4. Powder spray. Replace the flat white blobs with a soft plume thrown from the edge in the direction of the turn. Its size follows speed and edge angle, and it billows, thins and settles.

5. Light. Cool overcast morning, gentle blue shadows that reveal the bumps and rolls in the snow, fine sparkle up close, pale haze in the valley.

Collision uses the trunk only, not the foliage. Brushing branches drops a small snow burst.

Hold 60 fps on a mid-range laptop and report draw calls before and after. Work in this order and show me a screenshot of the cedars from close, middle and far range before moving on. Do not change the riding physics.
~~~
