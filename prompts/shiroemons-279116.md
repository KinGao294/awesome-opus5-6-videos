# Opus 5.6 video by @shiroemons

[Original post](https://x.com/shiroemons/status/2135243594332279116)

- **Author:** [@shiroemons](https://x.com/shiroemons)
- **Followers:** 1,929
- **Posted:** 2026-12-22 13:18 (北京时间)
- **Metrics:** 117 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Japanese copy, layouts, soil-layer artwork and demo page are read from the frames; the post only says that Opus 5.6 made an introduction video for sqlite-silt. Scene order between the sampled frames, music and length are guesses.

## 反推 prompt

~~~text
Make an introduction video in Japanese for my open source project sqlite-silt, a read-only full-text search engine written in Rust that runs as a SQLite extension and handles Japanese well. Read the repository and the demo site first, and only claim what they support. About 60 seconds, 1920×1080, made in code.

Visual idea: silt, layers of sediment. The background is a pale gray-green with fine drifting grains. Along the bottom lie wavy strata with a sandy, grainy texture: cream, ochre, terracotta, dark brown and a blue-gray layer at the base. Grains fall and settle into these layers, and the ground rises or sinks between scenes. Text is near-black green in a bold rounded Japanese gothic. One accent only: vermilion red for matches and highlights. Monospace for typed terms.

Scenes:
1. Title. Grains gather into a large "sqlite-silt". Below: 「SQLite に、日本語の全文検索を。」 and a small line 「Rust 製の、読み取り専用の検索エンジン。SQLite の拡張として動きます。」
2. 「打ち間違えても、見つかる。」 A wide search field with a black outline. "mabcook" is typed with a red cursor. Underneath, the word rearranges into "macbook" with the swapped letters "cb" in red, and the note 「隣どうしの入れ替わり ＝ 間違い 1 つ」 plus the small rule about how many typos are allowed by word length. On the right, results slide in with row ids: MacBook Pro 14インチ M4, MacBook Air 13インチ M4, with MacBook in a red box.
3. One more scene for kana and spelling variants, in the same layout.
4. 「得意が違うので、使い分ける。」 A fair two-column comparison of FTS5 (書き込みが多いデータに) and sqlite-silt (更新が少なく、人が打ち込む検索欄に), three short points each, with small square bullets; ours are textured like the strata. Do not make FTS5 look bad.
5. 「ブラウザの中だけで、動いています。」 The real demo page in a dark browser frame with its URL. "shibyua" is typed and 渋谷 still appears. Draw red rounded outlines around the search field and then the result cards. Mention 50,000 place names and no search server.
6. End on the name and the repository address, with the strata complete.

Motion: calm and precise, one idea per scene, text rises a few pixels and settles, nothing bounces. Each headline stays long enough to be read twice. Use natural line breaks for Japanese and never split a word. Quiet, light music with soft typing sounds. Check every frame for overlapping text.
~~~
