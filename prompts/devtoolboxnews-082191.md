# Opus 5.6 video by @devtoolboxnews

[Original post](https://x.com/devtoolboxnews/status/2135175604295082191)

- **Author:** [@devtoolboxnews](https://x.com/devtoolboxnews)
- **Posted:** 2026-12-22 08:48 (北京时间)
- **Metrics:** 254 views · 2 likes · 0 reposts · 2 bookmarks

> Note: 根据画面推测（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a screen recording of the GitHub Copilot app with Claude Opus 5.6 selected, so the prompt below targets the pinball game built in the demo, not the recording itself. In the frames the user first gets several concept directions and then starts typing "I like contribution q…"; this version merges those steps into one prompt.

## Prompt (inferred from frames)

~~~text
Build a playable GitHub-themed pinball game for the browser called "Contribution Quest". The feel is a classic 90s desktop pinball game: a tilted table on the left, a score panel on the right, and a grey menu bar on top with Game, Options and Help.

Table:
- Dark navy space background with stars and small green planets, red rails, grey metal frame. "GITHUB" in the bottom left corner and "EST. 2008" in the bottom right.
- Two white flippers, two slingshots with green lightning bolts, a plunger lane on the right that feeds a curved ramp at the top.
- Three round bumpers in a cluster near the top, plus a green side pocket on the left with three smaller bumpers.
- A contribution graph grid in the middle of the playfield. Hitting targets fills in green squares, and filled squares build a streak.
- A glowing round Octocat emblem below the grid, with lights around it.

Side panel, top to bottom:
- Pixel art poster: the "CONTRIBUTION QUEST" title, an Octocat astronaut riding a rocket over a green planet made of contribution squares, and the current ball number.
- Multiplier and score.
- A message line for events such as "First Commit".
- The streak in days.

Palette is black, navy and contribution-graph green with red accents, and a monospaced arcade font for all the readouts.

The physics matter most. The ball needs real weight, clean bounces off rails and bumpers, flippers that transfer momentum, and no tunnelling at high speed. Keyboard controls for the flippers and plunger, listed under Help. Three balls per game.

Run it on a local dev server, open it in the browser, play it yourself, and fix anything that gets the ball stuck before you hand it over.
~~~
