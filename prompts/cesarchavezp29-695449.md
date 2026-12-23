# Opus 5.6 video by @CesarChavezP29

[Original post](https://x.com/CesarChavezP29/status/2135324227607695449)

- **Author:** [@CesarChavezP29](https://x.com/CesarChavezP29)
- **Followers:** 7475
- **Posted:** 2026-12-22 18:39 (北京时间)
- **Metrics:** 111 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The stage, characters, interface and quoted lines come from the frames; the 1.5x rule, the agents deciding freely and Ben's last-round doubt come from the post text.

## 反推 prompt

~~~text
Build a small experiment where two Claude agents play a trust game, and an animated stage that replays the run as a video.

Game rules:
- Two agents, Ana and Ben. Five rounds.
- Each round both receive 10 coins and choose how many to put in a shared pot. The pot is multiplied by 1.5 and split equally. They keep whatever they did not put in.
- In every round each agent first writes a private plan the rival cannot see, then says something public, then commits an amount. Choices are simultaneous.
- I only define roles and rules. Do not script the dialogue or the outcome. Call the model for each decision, log everything to JSON, and drive the animation from that log, so what we watch is what really happened.

Stage, 16:9, flat 2D vector style:
- dark teal background with a soft radial glow in the centre and a wide dark ellipse as the floor
- Ana on the left: brown hair in a pointed bun, red sweater. Ben on the right: grey hair, round glasses, beard, green sweater. Simple puppet-like bodies, a coloured name pill under each
- a wooden treasure chest with a gold band and lock in the middle, glowing yellow

Interface:
- top left, white serif title: "Two AI players. One shared pot."
- top right, a legend pill with a dashed outline: "dashed bubble = private plan, rival can't see it", next to a "Round N" pill
- five small circles at top centre that fill gold as rounds finish
- under each player two white cards, LAST GAVE and TOTAL

Speech: public lines appear in solid white rounded bubbles with a tail and the speaker's name in their colour. Private plans use a dark bubble with a dashed lilac outline and a small lock. Split long text into pages marked 1/2, 2/2 and hold each long enough to read.

Motion: idle breathing and blinking, mouths move while speaking, eyes turn to whoever is talking. On commit, coins arc from each player into the chest, the lid bumps, the glow swells, the multiplied coins fly back out and the totals count up. If someone hesitates in their private plan, give that moment a longer pause. After round 5, show the final totals side by side.

Calm pacing, no voice-over, everything readable with the sound off.
~~~
