# Opus 5.6 video by @itsArnz

[Original post](https://x.com/itsArnz/status/2135242016573538352)

- **Author:** [@itsArnz](https://x.com/itsArnz)
- **Followers:** 136
- **Posted:** 2026-12-22 13:12 (北京时间)
- **Metrics:** 35 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The HUD, rider names, worms, tuning-fork gates and ringed planet are read from the recording, including the tab title "KEELWORM"; the Dune idea comes from the post. The controls, the use of "Tones" and the rival AI are guesses.

## 反推 prompt

~~~text
Build a racing game for the browser in Three.js called KEELWORM. You ride a giant sandworm across a desert planet inspired by Dune, against five other riders. All models, textures, sounds and effects are made in code.

World: endless orange dunes with fine wind ripples, long soft shadows, dark rock outcrops and hazy red ridges in the distance. A huge blue-gray planet with wide pale rings hangs in a dusty teal sky. The look is painterly, like concept art with visible brush texture, warm sand against cold teal.

Worms: very long, segmented bodies as thick as a train. Each rival has its own design: pale cream with teal plates, dark purple, one with a row of yellow spines, one in blue and white. The body follows the head's path with real weight, rolls through turns, dives into slopes and bursts out again. Riders stand on the neck in colorful cloth, holding reins. Every worm pushes up a wall of dust and leaves a deep trail in the sand.

Race:
- 6 riders, 2 laps, start in last place
- gates are pairs of tall golden tuning forks joined by a faint cyan light. The next one is marked by a tall cyan beam and its distance in meters.
- passing cleanly through a gate makes the forks ring and gives a Tone. Collected Tones can be spent on a boost.
- worms can shove each other and ride in each other's wake. Sand type matters: hard ridges are fast, soft hollows slow you down.
- speed ranges from about 160 at the start to well over 300 when boosting

Controls: A/D or arrows to steer, W to push, S to brake, Space to dive under the sand and leap out, Shift to boost. Gamepad support.

HUD, minimal, off-white condensed type: position ("6 of 6"), race time and "Lap 1 of 2" at upper left, with the live order of riders under it and my name in gold: Oru Venn, Tamsin Rook, Kell Adare, Sevii Kaal (me), Bexa Thorne, Isk Morrow. Tones at upper right, large speed number at bottom center, round terrain minimap at lower right.

Camera: low behind the rider, wider and shakier at speed, never buried in dust or another worm for more than a moment. Sound: deep ground rumble, rushing sand, ringing forks, drums that build in the last lap.

Give it a start countdown, a finish table and instant restart. Rivals must race fairly and make mistakes. Hold 60 fps on a laptop, and play full races yourself to tune the handling.
~~~
