# Opus 5.6 video by @vikasjkn

[Original post](https://x.com/vikasjkn/status/2135330784836001919)

- **Author:** [@vikasjkn](https://x.com/vikasjkn)
- **Followers:** 3030
- **Posted:** 2026-12-22 19:05 (北京时间)
- **Metrics:** 533 views · 14 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The board, player bars and sampled positions come from the frames; the model matchup and "watch until the end" framing come from the post. The final result is not visible in the sampled frames, and the match runner is inferred.

## 反推 prompt

~~~text
Build an AI chess arena and record a complete game between two language models as a near-square vertical video.

Players: GPT Astra 6.3 has White and sits at the bottom. Claude Opus 5.6 has Black and sits at the top. A Python or Node runner sends each model the current FEN, recent moves and legal moves, and accepts one move. Check legality with a chess library, retry with the error message if needed, and log every move, thinking time and the final PGN. The game must be real, with no scripted result.

Interface: a dark, elegant look.
- Page and player bars in near-black navy (#12131A).
- Each bar has a small rounded square avatar with a gold knight icon, the model name in medium white sans and "BLACK" or "WHITE" below in small spaced grey capitals.
- The side to move is marked by a gold vertical strip on the left edge and a faint warm glow in its bar.
- The board fills the full width: cream (#E2D7B8) and walnut brown (#7C6044) squares, thin gold-brown border, no coordinates, no evaluation bar, no captured-piece tray.
- Classic Staunton-style vector pieces with light gradients and a soft drop shadow.

Move animation: the piece lifts slightly with a larger shadow, slides for about 250 ms with ease-in-out, and settles. The origin and destination squares receive a translucent olive-gold tint that stays until the next move. Captured pieces shrink and fade. A king in check gets a brief red glow.

Video rhythm: cut out the thinking time. Run opening moves at two per second, give the crowded middlegame about one second per move, and slow down when queens and rooks leave the board. In the late endgame, with a few pieces on an almost empty board, let every king step breathe to build suspense.

Do not reveal the winner early. After the last legal move, freeze for two seconds, then show the actual outcome and reason in a small gold and black card. Static camera, crisp pieces, wood tap on moves and a deeper sound on captures.
~~~
