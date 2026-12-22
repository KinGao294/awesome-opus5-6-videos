# Opus 5.6 video by @fchimpai

[Original post](https://x.com/fchimpai/status/2135248025023070348)

- **Author:** [@fchimpai](https://x.com/fchimpai)
- **Followers:** 5
- **Posted:** 2026-12-22 13:36 (北京时间)
- **Metrics:** 24 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The match, flame stages, timestamps, slow-motion factors and Chinese captions are read from the frames; the post only says it is a slow-motion test of a match being lit. The scratch at the start and the ending are inferred.

## 反推 prompt

~~~text
用代码做一段竖屏 9:16 的超慢动作短片：一根火柴从擦燃到木梗接火的全过程。画面要像微距高速摄影，并且讲清楚每一步的物理过程。

In detail (on-screen text stays in Chinese):

Subject: one wooden match, slightly tilted, close to the camera, on a pure black background. The head is a dark red egg shape with a rough surface of thousands of individual grains, small pits and tiny glassy sparkles. Below it a thin red coating ends in an uneven dripped edge on pale wood with clear grain. Warm key light, a faint blue-violet rim light on the right, very shallow depth of field.

The process, driven by one simulation time in milliseconds:
1. contact: friction heats one point on the right side of the head, a few sparks fly
2. +4.39 毫秒「第一颗药粒」: the first grains light up, the surface around them darkens, glows and gives off white smoke
3. +71 毫秒「一颗接一颗」: a ragged white-hot front eats its way across the head from grain to grain, with single hot spots jumping ahead, sparks and a rising flame with a blue edge
4. +238 毫秒「药头烧透」: the head bubbles, cracks and turns black, with orange embers glowing in the cracks, surrounded by a large yellow flame
5. +815 毫秒「木梗接火」: the flame calms into a teardrop, the wood chars downward along the grain, thin glowing lines at the edge of the char

The burn front must be a real propagation over the surface, each grain with its own burn rate. Damage stays: what has burned remains burned. The head swells and changes its geometry, not just its color. The flame is volumetric, transparent near the base with blue at the bottom, yellow above, soft at the edges, and it lights the match.

Time runs unevenly: very slow at the first grain (about 250x), then about 110x, 36x and 11x. The transitions between speeds are smooth.

Text, lower left, in white sans serif: the time since contact in bold with the current slow-motion factor in small type next to it, such as 放慢约 250 倍, below it a large bold stage title, below that one or two lines of plain explanation. The numbers must always match the simulation. Text never covers the head, and a soft dark gradient keeps it readable over the wood.

The camera pulls back slowly as the flame grows, otherwise it stays still. No cuts. Render 1080×1920, check the frames at each stage against real high-speed footage for shape and color, then export the MP4.
~~~
