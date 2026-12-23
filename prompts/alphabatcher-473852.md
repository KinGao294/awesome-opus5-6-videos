# Opus 5.6 video by @alphabatcher

[Original post](https://x.com/alphabatcher/status/2135280220412473852)

- **Author:** [@alphabatcher](https://x.com/alphabatcher)
- **Followers:** 49838
- **Posted:** 2026-12-22 15:44 (北京时间)
- **Metrics:** 1009 views · 3 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The table, wording, buttons and post-hand explanations come from the frames; self-play training on the last betting round, the 17-minute build and the 3-chips-per-1,000-hands figure come from the post. The choice of CFR is an inference.

## 反推 prompt

~~~text
Build a web page where I play the river, the last betting round of heads-up Texas Hold'em, against a bot that taught itself to bluff.

The bot: do not script its strategy. Train it by self-play with counterfactual regret minimization on a river-only game: pot of 20 chips, 60 chips behind for each player, five community cards already dealt, two private cards each. Allowed actions: check, a few bet sizes, all-in, call, fold. Group hands by strength and blockers so it can be trained quickly. Store the average strategy and have the page sample from it, so the bot truly mixes its actions. Then measure how exploitable it is by computing a best response, and report how many chips per 1,000 hands a perfect opponent would win from it. The bot must never look at my cards.

Page: pale grey-green background, one centered column. Title at left: "Play the river against a bot that learned to bluff". At right, a running result such as "-50 chips for you after 19 hands", with losses in dark red.

Table: a wide pill-shaped burgundy felt with a thick dark green-black rim. From top to bottom: "Bot 60 chips left", the bot's two cards face down with a dark green striped back, its last action, the five community cards, "Pot 80", my last action, my two cards, "You 60 chips left". Cards are simple white rounded rectangles with a large rank over a suit symbol, black or red. A small yellow chip icon marks betting actions.

Controls under the table are plain outlined buttons that show only legal moves, for example "Fold" and "Call 60". While the bot decides, show "The bot is thinking..." with a short natural pause.

After each hand, reveal the bot's cards, dim a folded hand, show a dark "Next hand" button and a pale explanation panel:
- a result headline, for example "You folded: -10 chips"
- both hands in plain words, how strong the bot's hand was as a percentage of possible hands, and who really had the better one
- each bot action with its real frequency from the trained strategy, for example "All-in 60: it does this 36% of the time with these cards in this spot", with a yellow "Bluff" tag when it was one

Motion is quiet: cards slide and flip, chips move to the pot, the page scrolls smoothly to the explanation. No casino glitter, no sound by default. Verify hand ranking, pot math and chip totals with tests.
~~~
