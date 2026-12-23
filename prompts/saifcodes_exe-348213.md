# Opus 5.6 video by @saifcodes_exe

[Original post](https://x.com/saifcodes_exe/status/2135302399531348213)

- **Author:** [@saifcodes_exe](https://x.com/saifcodes_exe)
- **Followers:** 144
- **Posted:** 2026-12-22 17:12 (北京时间)
- **Metrics:** 333 views · 6 likes · 1 reposts · 4 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The canvas, Exploded watch component, property sliders, labels and neighbouring Tower come from the screen recording; the post names Wirepane, parametric components and the watch teardown. Part sub-labels are too small to read reliably, so their wording is inferred.

## 反推 prompt

~~~text
Using the connected Wirepane canvas, build a parametric 3D component called "Exploded watch" on its own artboard. I want to take a wristwatch apart by dragging sliders in the Properties panel.

Artboard: pale grey-green background, title "Exploded watch" at top left, one small line beneath it: "Explode, tilt, turn, time, zoom, dial and labels". Leave generous empty space around the watch.

The watch: a classic round piece in brushed and polished steel with curved lugs, a crown at the side, a domed crystal, slim silver hands and hour markers, and a deep green sunburst dial. Shade it as real metal with soft highlights and a light ground shadow.

Exposed properties:
- explode, 0-100%: separates the parts along the watch's own vertical axis with even, eased spacing. At 0 it is a complete, sealed watch.
- tilt and turn, in degrees: orbit the whole assembly.
- time, 0-719 minutes: moves the hour and minute hands correctly through 12 hours.
- zoom.
- dial, default #12463F, and line, default #55645F: color inputs.
- labels: on/off.
- stage width and height in pixels.

Order from top to bottom when exploded: crystal, bezel, case, hands, dial, main plate, going train, bridge, rotor, case back. Give each one real detail: jewels and screws on the plate, golden toothed wheels in the going train, striped finishing on the bridge, a weighted gold rotor and a ringed case back.

Labels: a thin line from each part to a column at the right, with the part name in dark text and a short material or function note in grey. They fade in only once the parts are far enough apart, follow their parts at any tilt and never overlap.

All parameters must combine freely and update live while dragging, with correct front-to-back ordering from every angle. Changing the dial color must also recolor its highlights. Save it as a reusable component with sensible defaults (tilt 43, turn 31, zoom 1.6).

Test explode at 0, 40, 79 and 100, each at low and high tilt, and fix clipped parts, crossed label lines and hands that detach from the dial center.
~~~
