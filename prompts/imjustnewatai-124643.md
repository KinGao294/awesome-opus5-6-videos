# Opus 5.6 video by @imjustnewatai

[Original post](https://x.com/imjustnewatai/status/2135346743357124643)

- **Author:** [@imjustnewatai](https://x.com/imjustnewatai)
- **Followers:** 29814
- **Posted:** 2026-12-22 20:08 (北京时间)
- **Metrics:** 267 views · 9 likes · 2 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The board design, move labels, captured-piece rows and the sampled positions come from the frames; the one-hour engine contest comes from the post. The engine requirements and the match runner are inferred, since the video only shows the resulting game.

## 反推 prompt

~~~text
You have one hour. Build a chess engine from scratch, as strong as you can make it, then a replay renderer so a full game against a rival engine can be published as a vertical video.

Part 1, the engine:
- write your own move generation, search and evaluation; no Stockfish, no chess engine libraries, no copied evaluation weights, no online calls
- legal play in every case: castling, en passant, promotion, repetition, fifty-move rule, stalemate. Verify move generation with perft counts before tuning anything
- iterative deepening alpha-beta with a transposition table, quiescence search, good move ordering and sensible pruning, plus an evaluation covering material, piece activity, pawn structure, passed pawns and king safety
- speak UCI and respect the clock with a safety margin; never crash or lose on time
- spend the remaining time on self-play tests and keep only changes that gain strength

Part 2, the match: a small runner that plays my two UCI engines against each other under equal time control and hardware, and saves the game as PGN.

Part 3, the replay video, 4:5 portrait, rendered from the PGN:
- near-black green background. A large flat 2D board fills the width, muted sage green and warm cream squares with a faint paper grain, tiny coordinates inside the edge squares
- chunky illustrated pieces with thick dark outlines: ivory white, charcoal slate black, simple highlights, soft drop shadow
- header strip for Black and footer strip for White. Each has a rounded square avatar with a knight, coral for one engine and mint for the other, the engine name in bold white, a small spaced caption "MAX REASONING" in the accent color, a row of tiny captured-piece icons, and the current move at the far right such as "31... Bf5+"
- the side that just moved gets its move text in its accent color, the other turns grey

Motion: each piece lifts slightly, slides with a tiny tilt and lands with a soft wooden click. The from and to squares tint olive-yellow, captures flash warmer yellow and the taken piece pops into the captured row. Play the opening quickly, slow down for checks, sacrifices and the final attack, then hold on the last position and show the result. Keep the board completely static so the game is easy to follow.
~~~
