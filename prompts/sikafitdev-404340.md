# Opus 5.6 video by @sikafitdev

[Original post](https://x.com/sikafitdev/status/2135245942907404340)

- **Author:** [@sikafitdev](https://x.com/sikafitdev)
- **Followers:** 1
- **Posted:** 2026-12-22 13:27 (北京时间)
- **Metrics:** 16 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The two art styles, the split slider and the town layout are read from the frames; the post only says the clip shows iteration with Opus 5.6, so the shared-map requirement is a guess.

## 反推 prompt

~~~text
I have a small top-down pixel art RPG town that runs in the browser. Restyle it completely, keep the old version, and let me compare the two live.

Version A, the current look: bright handheld-era tiles. Flat lime green grass with tiny tufts, cream square-tile paths crossing at right angles, houses with solid red or blue shingle roofs and white walls, a heart sign on one shop, a blue vending machine, wooden bench and signpost, white picket fence, a small fountain, clover patches. Characters are tiny chibi sprites with a black outline.

Version B, the new look: a detailed 16-bit fantasy village.
- worn gray-brown cobblestone streets with uneven, mossy edges blending into dark olive grass
- half-timbered cottages with brown thatched or dark green slate roofs, dormer windows, flower boxes, hanging signs, stone foundations and a smoking chimney
- the same heart shop, now with a carved sign, wooden crates and a red vending machine stocked with bottles
- a stone windmill with a balcony, red cone cap and four canvas-and-wood sails that turn slowly
- a stone fountain with moving water, purple and yellow wildflowers, a rustic log fence, dense leafy bushes in the foreground that overlap the player
- taller, better proportioned characters with shaded hair and clothes: a hero in a red cap, red jacket and brown backpack, a woman with dark blue hair in a bun, a green-haired villager in a blue cap

Both versions use exactly the same map, collisions, camera and character positions. Only the art changes, so a building in A is always the same building in B.

Comparison control: a thin white vertical line with a round white handle showing left and right arrows. Dragging it wipes between A on the left and B on the right in real time while the game keeps running. At either end only one version fills the screen.

Movement: four directions with a proper walk cycle, camera centered on the player, NPCs strolling on their own paths. Sort sprites by their feet so the player passes behind roofs and bushes correctly.

Draw every sprite and tile in code. Crisp nearest-neighbor pixels, one consistent pixel size within each version, light from the upper left, limited palette, no blur, no visible tile seams and no jitter when the camera scrolls.
~~~
