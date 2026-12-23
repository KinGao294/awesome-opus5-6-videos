# Opus 5.6 video by @yurshevv

[Original post](https://x.com/yurshevv/status/2135326062187852116)

- **Author:** [@yurshevv](https://x.com/yurshevv)
- **Followers:** 5152
- **Posted:** 2026-12-22 18:46 (北京时间)
- **Metrics:** 130 views · 10 likes · 0 reposts · 7 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The dashboard, chapters, particle visuals and all listed figures come from the frames; the jigsaw result, effort scores and per-task costs also appear in the post. The WebGL approach, motion between frames and roughly 17-second length are inferred, and the numbers are the author's claims.

## 反推 prompt

~~~text
Create a dense, beat-driven data film about Claude Opus 5.6 in Claude Code. Vertical 4:5, about 17 seconds at 60 fps, 143 bpm, built in WebGL and HTML and rendered deterministically. It should look like a live instrument panel running a demo, not a slide deck.

Fixed frame:
- header: "OPUS 5.6 / CLAUDE CODE" in monospace, running timecode with a green dot, and seven chapter tabs with progress lines: SWITCH, LIVE, SHELL, JIGSAW, COST, BENCH, RUN
- top 60 percent: the stage, one system of 260K particles that becomes every visual, with thin targeting circles and a small camera readout
- a prompt line with a typing block cursor and a status pill (done, solving, measuring, ready)
- bottom: eight small live panels in a 4 by 2 grid

Panels:
01 MODEL: Opus 5.6, input $4 / M, output $20 / M, effort medium
02 EFFORT: low 58.7, medium 58.9, high 61.2, xhigh 62.0, max 64.8, dashed marker for 5.5 max
03 JIGSAW: two 144-cell grids with counters for 5.5 and 5.6
04 5.5 > 5.6: BenchCAD 91.4, AutomationBench 63.0, FrontierCode 57.6, Terminal-Bench 73.0
05 LOG: scrolling terminal lines
06 COST/TASK: $1.44 for 5.6 low, bars for 5.5 max and 5.6 max
07 SOUND: spectrum bars and beat counter driven by the real soundtrack
08 WENT DOWN: GDPval-AA 1866 to 1766, AA-Briefcase 1789 to 1758, PhysicianBench 68.8 to 57.8, with red arrows. Do not hide the regressions.

Stage sequence:
- SWITCH and LIVE: old model unloads, particles burst into a fibrous orange-green iris filling the stage, with horizontal glitch slices
- SHELL: particles assemble into a detailed winged beetle that opens its wings
- JIGSAW: prompt "solve this puzzle. mouse only". Two puzzles side by side, grey for 5.5 and green for 5.6. The old model leads 17 to 0, then 5.6 catches up and finishes 144 to 24. Real interlocking piece shapes and a match clock.
- COST: prompt "what does low effort cost?". Particles form a score-versus-price curve with spiky markers at low, high, xhigh and max. Callouts: "5.6 low / 58.7 $1.44" and "5.5 max / 55.1 $12.22", a red pill "8.5x less", headline "Low beats 5.5 on max."
- BENCH: gains land one by one in stage and log
- RUN: particles collapse into a glowing green-yellow mass, prompt empty, status ready, so the end loops to the start

Look: the theme flips on chapter changes between near-black green and clean white. Accent ramp from deep green through lime and yellow to orange, red reserved for the key point. Monospace for data, one elegant serif for the model name and headlines.

Whenever the stage makes a point, its matching panel lights up and updates in the same frame. Cuts, flips and bursts land on beats. Keep small numbers readable at phone size and @yurshevv in a pill at bottom right.
~~~
