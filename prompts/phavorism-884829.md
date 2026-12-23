# Opus 5.6 video by @Phavorism

[Original post](https://x.com/Phavorism/status/2135315107634884829)

- **Author:** [@Phavorism](https://x.com/Phavorism)
- **Followers:** 27728
- **Posted:** 2026-12-22 18:02 (北京时间)
- **Metrics:** 320 views · 5 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a timelapse credited on screen to @Michaelskywal, comparing GPT-6.3 Astra and Opus 5.6. The board task, KiCad, times and costs come from the labels and post; hub specifications are not legible, so those below are plausible assumptions.

## 反推 prompt

~~~text
Design a complete USB-C hub board in KiCad, from an empty project to fabrication files, working on your own through scripts and the command line. Then make a timelapse video of the routing.

PART 1 - The board
- A desktop USB-C hub: one upstream USB-C port, several downstream USB ports along the opposite edge, a power input, USB-PD handling, hub controllers, per-port power switching, ESD protection and status LEDs. Choose real, available parts and state the final spec and assumptions first.
- Four or more layers with solid ground reference, mounting holes in the four corners, connectors on the board edges, and functional blocks grouped so signals flow from the upstream port through the hub chips to the ports.
- Route high-speed pairs first: differential, impedance-controlled, length-matched, few vias, no crossing of plane splits. Then power with adequate width, then slow signals. Add ground stitching vias.
- Try an autorouter if it helps, but judge the result. If it leaves detours or unrouted nets, write your own router or rework the tracks, then straighten and widen them.
- Finish with clean ERC and DRC, a list of any remaining warnings with reasons, BOM, Gerbers, drill and placement files. Save a timestamped snapshot of the board after every meaningful step.

PART 2 - The video
Portrait 4:5, pale blue-white background, dark navy bold humanist sans, blue secondary text.
- Title: "One prompt, one USB-C hub board". Subtitle: "Same KiCad, both at high effort, one run each".
- Two board panels side by side, one per model run, drawn from the saved snapshots: grey pads and outlines, red top tracks, blue bottom tracks, green inner tracks. Legend included, with the note "Filled copper areas are not drawn".
- Tracks appear in the order they were really made. Below each board, a short status line changes with the work ("Trying the Freerouting autorouter", "Straightening and widening the tracks") and becomes "Finished in ..." when done.
- A large elapsed-time clock runs at 300x speed over a thin progress bar. The faster board freezes in its finished state while the other continues.
- Open with a two-second flash of both finished boards, then restart from empty. End on both boards with total time and cost, plus "Cost: tokens used, at list prices".

Use logged times and costs only. No invented numbers, no winner declared. Keep line work crisp enough to zoom in on.
~~~
