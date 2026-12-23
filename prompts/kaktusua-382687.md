# Opus 5.6 video by @KaktusUA

[Original post](https://x.com/KaktusUA/status/2135300033960382687)

- **Author:** [@KaktusUA](https://x.com/KaktusUA)
- **Followers:** 53
- **Posted:** 2026-12-22 17:02 (北京时间)
- **Metrics:** 23 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The webcam overlay, spell names, percentages and traced gestures come from the frames; voice plus wand control and unmodified game files come from the post. The libraries, key mapping and thresholds are guesses.

## 反推 prompt

~~~text
Build a Windows companion app that lets me play Hogwarts Legacy with a real wand. I say a spell and draw its gesture in front of my webcam, and the game casts it. Do not modify game files, inject code or read game memory. The app may only send ordinary keyboard and mouse input.

Input
- Webcam: find the wand in my hand and track its tip at 30 fps or better, in ordinary room light, with a plain wall behind me. Smooth the path without adding noticeable lag. Include a short calibration for my wand and lighting.
- Microphone: offline speech recognition limited to the spell list, tolerant of my accent. Start with Diffindo, Flipendo and Leviosa and make it easy to add more.

Casting logic
1. Hearing a spell name arms it and shows a prompt to draw the shape.
2. Compare the drawn path with that spell's template, normalised for size, position and speed. Return a match percentage.
3. Above the threshold, cast. Below it, show the score and let me retry. Disarm after a few seconds.
4. Casting maps to the game's spell sets: switch to the correct set, then press slot 1 to 4. Keep the mapping in a simple config file that mirrors my in-game loadout.
Add cooldowns and a global pause hotkey, and only send input when the game window is focused.

Overlay
A small always-on-top panel in the top-right corner, click-through, over the borderless game:
- mirrored live webcam picture
- a glowing trail following the wand tip, with the target gesture drawn faintly as a guide
- one status line beneath, green for success such as "Diffindo! (motion 85%)", yellow while waiting such as "Leviosa: trace the shape"
- a tiny row of microphone, wand and game status indicators and a timeout bar
It must not cover the minimap, health or spell slots.

Test each stage separately with recorded clips, log end-to-end latency, and aim for a cast that feels immediate. Finish with a demo in a castle courtyard: aim at a stone planter with lavender, cast three different spells by voice and movement, and keep the webcam panel visible so viewers can match my motion to the result.
~~~
