# Opus 5.6 video by @DailyRabbitFeed

[Original post](https://x.com/DailyRabbitFeed/status/2135276136880087534)

- **Author:** [@DailyRabbitFeed](https://x.com/DailyRabbitFeed)
- **Followers:** 5
- **Posted:** 2026-12-22 15:27 (北京时间)
- **Metrics:** 96 views · 0 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Both interfaces, the card order and the scores are read from the frames. The footage was evidently supplied to the models, and the "predictions" may simply be a designed overlay; the prompt treats it that way.

## 反推 prompt

~~~text
I am attaching a top-down video of two hands shuffling an UNO deck and dealing 7 cards face down to an opponent (top row) and 7 face up to me (bottom row). At the end the opponent's cards are turned over one by one. Edit it into a polished "computer vision" video where the AI seems to read the shuffle and predict the opponent's hand. It is a visual effect, so take the true cards from the reveal, but keep the overlays locked to the real footage.

Layout: near-black 16:9 frame. Footage on the left, slightly over half the width, with thin lime-green corner brackets. Information panel on the right in white bold sans with small lime monospace notes.

Phase 1, "Reading the shuffle": slow the footage to 0.5x, darken it, trace card edges with glowing green outlines, attach small tracking boxes with card IDs and confidence values, sweep a horizontal scan line, and count up "TRACKED 84/108" with a frame number. Note: "> mapping every card edge...". On the right, seven empty slots with question marks.

Phase 2, "Predicting his hand": speed the deal up to about 8x with a percentage counter. As each opponent card lands, one slot flips from "?" to a clean drawn UNO card, for example red 7, yellow 2, green 9, wild, red reverse. Note: "> deck order solved, dealing...".

Phase 3, "Flipping his cards": return to normal speed. When a real card is turned, bracket it in the footage and label it "CARD 3/7 -> YELLOW 2". Compare it with its slot: a green check for a match, a red cross for a miss. A large "MATCHED 0/7" counter goes up, and any misses are listed in red beside it.

Draw the cards crisply as vector graphics: tilted white oval, correct symbol, small corner marks, correct colors. Compare color as well as symbol: a blue skip is not a red skip. Overlays must follow the cards without drifting and never cover the hand flipping them.

Motion: quick card flips, a soft pulse on each match, smooth speed ramps between phases. Sound: light ticks while scanning, a click per card, a clean tone for a match. Hold the final score for two seconds.
~~~
