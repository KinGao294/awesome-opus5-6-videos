# Opus 5.6 video by @SAN_AI_FACTS

[Original post](https://x.com/SAN_AI_FACTS/status/2135346090903998680)

- **Author:** [@SAN_AI_FACTS](https://x.com/SAN_AI_FACTS)
- **Followers:** 4664
- **Posted:** 2026-12-22 20:05 (北京时间)
- **Metrics:** 27 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The board, player bars, highlights and sampled positions come from the frames; the post only asks who wins. How moves were obtained from the two models and the final result are not shown, so the match logic is inferred.

## 反推 prompt

~~~text
Build a chess match viewer in which two AI models play each other, and record the full game as a near-square video. White: GPT Astra 6.3. Black: Claude Opus 5.6.

MATCH LOGIC
- Send each model the position as FEN plus the move list and the legal moves, and ask for one move in standard notation. Same prompt and settings for both.
- Check every move with a real chess rules library: castling, en passant, promotion, check, repetition, fifty-move rule. If a move is illegal, ask again with the reason; after three failures the side forfeits.
- Save the game as PGN so the video can be re-rendered without calling the models again. Do not script or alter the result.

SCREEN
- The board fills the full width, seen from White's side. Cream and warm brown squares, slightly rounded outer corners, no coordinates.
- Classic flat piece set with crisp dark outlines, white pieces with a soft gray gradient, solid black pieces with thin white details, and a small drop shadow.
- A dark navy-black bar above for the Black player and one below for White. Each has a rounded tile with a small gold knight icon, the model name in a clean medium-weight sans, and a tiny spaced label, BLACK or WHITE.
- The side to move gets a glowing gold strip on the left edge of its bar and a faint warm tint.
- Nothing else: no evaluation bar, no clocks, no chat.

MOVE ANIMATION
- Pieces slide from square to square in about 250 ms with a gentle ease-out, lifted slightly with a larger shadow while moving.
- Origin and destination squares are tinted olive gold until the next move.
- Captured pieces shrink and fade as the attacker lands. Castling moves both pieces together.
- A check gives the king's square a soft red pulse.

PACING
About one move per second in the opening, a little slower in the middlegame when pieces are traded, and faster again through long endgame shuffles so the video never drags. The game runs from a full board to a sparse endgame with kings and only a few pieces left. Hold the final position for two seconds, then show the result and the reason (checkmate, resignation, draw) in a small panel over the dimmed board.

SOUND
Dry wooden taps for moves, a heavier one for captures, a subtle tone for check.

Include play, pause, step and speed controls for live viewing, and hide them in the export.
~~~
