# Opus 5.6 video by @Creator_Toolbox

[Original post](https://x.com/Creator_Toolbox/status/2135177617888436547)

- **Author:** [@Creator_Toolbox](https://x.com/Creator_Toolbox)
- **Posted:** 2026-12-22 08:56 (北京时间)
- **Metrics:** 38 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 根据画面推测（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a screen recording of the GitHub Copilot app running Claude Opus 5.6; this prompt targets the pinball game built in the demo, not the recording. In the frames the work happens over several turns (concept images first, then a chosen direction), condensed here into one prompt.

## Prompt (inferred from frames)

~~~text
Build a playable GitHub-themed pinball game for the browser, in the spirit of the classic pinball that shipped with 90s desktop PCs. Call it "Contribution Quest".

Start with three quick concept images for different table themes so I can compare them. Then build the Contribution Quest direction: a green palette with a contribution graph in the middle of the table, where you fill in squares and build a streak.

Table:
- Slightly tilted perspective view, dark navy starfield playfield, red rails, grey metal frame
- Contribution graph grid in the center that lights up green square by square as you hit targets
- Glowing Octocat emblem in a round dial below the grid
- Three green-and-white bumpers up top, a side pocket with orange bumpers, drop targets, and a curved launch lane with a spring plunger on the right
- Two white flippers, slingshots with lightning bolts, and a green starburst around the drain
- Small yellow lights, stars and a trophy scattered as pickups, with "GITHUB" and "EST. 2008" in the bottom corners

Side panel:
- Pixel-art poster of the Octocat in a space helmet riding a rocket over a green planet made of contribution squares, with the "CONTRIBUTION QUEST" title
- Ball number, multiplier and score in a green pixel font
- A message display for events such as "First Commit"
- A streak counter in days

Add a retro grey menu bar with Game, Options and Help. Use GitHub's real icon shapes, not lookalikes.

The physics matter most: a fast, weighty ball, snappy flippers, no tunnelling through walls and no spots where the ball gets stuck. Support keyboard controls, with retro sound effects.

Run it on a local dev server, open it in the browser, play a few balls yourself, and fix whatever feels wrong before you call it done.
~~~
