# Opus 5.6 video by @Andante_liberal

[Original post](https://x.com/Andante_liberal/status/2135280586453610516)

- **Author:** [@Andante_liberal](https://x.com/Andante_liberal)
- **Followers:** 746
- **Posted:** 2026-12-22 15:45 (北京时间)
- **Metrics:** 315 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Three clips show a ninja village stealth game titled 忍の里の卒業試験, with its scroll counter, lantern-carrying teachers and Japanese hints. The post says Claude started making it unprompted after being asked whether it could make games now; the exact rules here are inferred.

## 反推 prompt

~~~text
Make a first-person stealth game for the browser called "忍の里の卒業試験" (Graduation Exam of the Ninja Village). All text in Japanese. Three.js, everything procedural, playable right away as a single page.

Premise: I am a ninja student. On the night of the final exam I must sneak through the village, collect five scrolls and slip away without being caught by three teachers who patrol with lanterns.

Village: a compact, hand-crafted settlement in a forest clearing at night. Wooden houses with grey tile roofs, some with thatch or stone-weighted shingles, glowing paper shoji and slatted windows, raised verandas, paper lanterns, noren curtains. A tall timber watchtower with a fire burning on top stands in the center as a landmark. Add stone lanterns, a well with a roof, a red arched bridge at the entrance, a blooming cherry tree, a bamboo grove, a handcart, stacked straw-wrapped barrels, a mortar, baskets, stepping stones, grass and bushes. Dark blue cloudy sky and tall conifers all around.

Style: stylized low-poly with painterly textures. Warm orange light pools against cool blue-green shadow. Light and dark must be readable at a glance because they matter for play.

Teachers: three figures in wide straw hats and simple kimono, one red, one blue (藍の先生), one green (若草の先生). Each has its own route, pauses, looks around and carries a lantern that really lights the ground. They have a view cone and hearing.

Stealth rules:
- crouching makes me quieter and harder to see; tall grass and shadows hide me; lantern light exposes me
- a "?" appears over a teacher who is getting suspicious, with a ring that fills up; "!" means I am seen
- a curved arc near the screen center points toward the teacher who notices me, in that teacher's color, turning red when I am spotted
- when chased, the screen edges glow red and a short hint appears, for example "若草の先生に見つかった。家の裏へ逃げろ"
- while suspicious: "藍の先生が気づきかけている。しゃがんで、灯りから離れろ"
- break line of sight and hide to calm them down. Being caught sends me back to the start with the scrolls I had

HUD: five small scroll icons at top left that fill in, a tiny bell icon at bottom center for alert state, the word "しゃがんでいる" when crouched, a sound toggle. Nothing else.

Opening shot: from the red bridge toward the watchtower, with the three teachers lined up facing me as they announce the exam. Ending: a graduation scene at the same spot, with time and number of times spotted.

Controls: WASD, mouse look, Shift or C to crouch, E to take a scroll, touch controls on phones. Soft night insects, footsteps that change by surface, a taiko hit when I am seen. Tune it so a first-time player feels real tension but can finish in about five minutes.
~~~
