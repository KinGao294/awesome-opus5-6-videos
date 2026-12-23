# Opus 5.6 video by @tagiriya

[Original post](https://x.com/tagiriya/status/2135342683313021439)

- **Author:** [@tagiriya](https://x.com/tagiriya)
- **Followers:** 14
- **Posted:** 2026-12-22 19:52 (北京时间)
- **Metrics:** 14 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The board, HUD, captions and results screen come from the frames; the character names, the three regions and the rescue count are confirmed by the post text. The post describes Claude playing the game, so this prompt reconstructs the game and its replay video, and the engine is a guess.

## 反推 prompt

~~~text
Build a small turn-based tactics game in the browser about escorting refugees out of a blighted island, then record a captioned replay of a winning run. All UI text in Japanese.

Look: retro isometric pixel art on a pure black background. Each battle is a single floating diorama of about 10x10 tiles with visible thick earth sides. Regions: a mossy forest with bare dead trees and a strip of murky water along one edge, a swamp, and a red-rock mountain with stepped terraces, cracked slabs, boulders and black pits. Crisp nearest-neighbour sprites with dark outlines, slightly large compared with the tiles.

Units:
- Ogunu, a burly green orc in leather. Throws an axe in a straight line up to 4 tiles, stops at the first target and knocks it back.
- Gagu, a hooded dark goblin who throws a net and attacks adjacent tiles.
- Aruma, a blonde swordswoman in a white coat and a wide white feathered hat, with a double slash.
- Refugees: small huddled figures with teal dashed arrows showing where they will move next.
- Enemies: pink, fleshy, maggot-like creatures that crawl out of black rifts.

Rules: the objective is to get every refugee to the exit. Enemies announce their attack one turn ahead with a red/orange marked tile, so the player wins by pushing, blocking and repositioning. A row of 5 lanterns is the shared life of the run; losing refugees puts lanterns out.

HUD, thin olive borders on near-black panels, bitmap Japanese font:
- top left: "ターン終了" button, with party portraits and small HP bars under it
- left: enemy action order list, each row showing attacker, arrow, target
- top right: glowing lantern row with "灯 5/5", then turn number, objective and refugees remaining
- bottom left: selected unit card with portrait, HP, attack, range
- bottom right: terrain description card and a coloured minimap
- on the board: cyan outline for the selected tile, yellow outline for the target, dashed line for the throw path, a damage tag such as "-2" over the victim

Replay video, 16:9: fixed isometric camera, visible mouse cursor, hard cuts between key turns. Put one short caption in a rounded dark box at the bottom for each key move: "斧で押し出す", "避難民を狙う敵を、背後から", "最後の一投". Moves play as short hops, axe throws spin along the dashed line, hits flash and shove the enemy one tile.

Finish by fading to black with the caption "4周目で、クリア", then a plain white pixel-font record screen: "旅の記録", total rescued 33, deaths 2, companions listed by name.
~~~
