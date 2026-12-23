# Opus 5.6 video by @artiscipher

[Original post](https://x.com/artiscipher/status/2135333229456773472)

- **Author:** [@artiscipher](https://x.com/artiscipher)
- **Followers:** 1916
- **Posted:** 2026-12-22 19:14 (北京时间)
- **Metrics:** 12 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The eras, captions, code snippets and character counts come from the frames; the 63 KB total comes from the post. Only four moments were sampled, so the scenes between dinosaurs and the ending are guesses.

## 反推 prompt

~~~text
Make a film of the history of the universe computed entirely by code, with the whole source under 63 KB. One HTML file, WebGL fragment shaders and raymarching, no images, models, fonts or libraries. The smallness is the point, so the film shows its own code as it plays.

Structure: a chronological run of full-screen scenes, a few seconds each. Suggested order:
1. 13.8 billion years ago, the Big Bang: camera flying through violet, electric blue and orange plasma filaments, radially blurred outwards
2. first stars and galaxies
3. 4.5 billion years ago, Earth: a blue globe in a star field with swirling cloud, thin atmosphere rim, a night side, and a large impactor glowing where it meets the limb
4. first life in the ocean
5. 160 million years ago, Mamenchisaurus: three long-necked sauropods wading through a mirror-still lake at sunrise, backlit, birds overhead, treeline in haze, legs leaving ripples in the reflection
6. early humans, cities, and a present-day night
7. ending: pull back until the scene breaks into a vast grid of tiny glowing characters and sparks, as if everything seen was made of text

Captions, in Chinese with small English:
- lower left: time in pale gold ("138 亿年前"), a large serif title ("大爆炸"), and the English name beneath ("The Big Bang")
- lower right: one plain sentence about the trick, for example "宇宙膨胀的速度，就这一行", then a dark rounded code box that types out the actual line used in the scene with a block cursor, then the scene's code size in characters
The code shown and the character counts must be real, taken from the source at build time.

Craft: smooth-minimum blending for animal bodies with believable skin and a weighty walk; domain-warped noise for plasma and clouds; coastlines packed into a short string and decoded; volumetric light at sunrise; filmic tone mapping, soft bloom and light grain. Each scene has one slow camera move, and transitions carry a shape or a light source from one era to the next.

Synthesise the soundtrack in WebAudio inside the same budget: a deep swell for the bang, sparse tones after. Print the final byte count, and keep playback smooth at 1080p.
~~~
