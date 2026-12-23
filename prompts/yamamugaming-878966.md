# Opus 5.6 video by @YamamuGaming

[Original post](https://x.com/YamamuGaming/status/2135285387509878966)

- **Author:** [@YamamuGaming](https://x.com/YamamuGaming)
- **Followers:** 7242
- **Posted:** 2026-12-22 16:04 (北京时间)
- **Metrics:** 2264 views · 16 likes · 0 reposts · 7 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The author states this was made with GPT-6.3 Astra, not Opus 5.6. The board, side panel, card names, stats and materializing 3D cannon come from the frames; the idea of cards coming to life comes from the post, and the sequence between sampled frames is inferred.

## 反推 prompt

~~~text
Build a digital card battler called "REWRITE" where cards physically come to life when they act. For this pass, make a showcase that plays the battle effects one after another. Japanese UI, 16:9, browser-based WebGL. No sound yet.

Board: a round celestial table seen from above, deep navy with fine gold and pale-blue astrolabe lines, star specks and a small hourglass emblem in the center. Opponent (相手) has five card slots at the top, the player (自分) five at the bottom. Leaders are circular portraits with an HP badge, 18 and 21. Small counters show field size (5/5) and the upcoming "未来" cards.

Cards: painterly anime fantasy art in thin metallic frames. Green cost gem top left, Japanese name across the lower art, blue attack and red health circles at the bottom, keyword between them (守護, 速攻, 連動, 顕現, 遺言). Active cards glow at the edge.

Right panel: REWRITE logo, a tag for the effect type (3D / 原画+3D), large art of the acting card, effect number, category and duration in seconds, effect title in a Mincho serif, a two-line description, then result rows such as "攻撃 凍れる魔女 HP 4 → 1" and "反撃 ... 退場".

Effects, each about 3.5 to 4 seconds:
- 日輪砲 "太陽の眼": the camera tilts from top-down to a low angle over the table. A golden openwork cannon with a carved sun face and red spoked wheels rises out of its card, the sun's eyes light up, and it fires a beam at the enemy leader. 9 damage, then heal 3.
- 明日を待つ白竜 "暁天の白翼": white flowers bloom around the card, a white dragon unfolds its wings and breathes light at the target.
- 秒針の剣士 "零秒の一閃": time freezes, clock-hand lines appear, a single slash crosses the board, then time resumes and the damage lands with a counterattack.
- 夢を曳く鮫 "雲海の曳航": the table fills with violet clouds, a shark towing a small sailing ship swims through them and bites the target.

Every effect follows the same rhythm: card lifts and glows, camera moves in, the creature or object emerges from the art in real 3D, impact, large damage number, card shake, defeated cards dissolve, camera returns to top-down. The 3D objects must cast light and shadow on the cards around them and match the painted illustration in color and design. Drive everything from a data table so new cards can be added easily.
~~~
