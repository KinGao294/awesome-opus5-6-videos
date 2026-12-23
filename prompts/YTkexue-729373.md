# Opus 5.6 video by @YTkexue

[Original post](https://x.com/YTkexue/status/2135335314994729373)

- **Author:** [@YTkexue](https://x.com/YTkexue)
- **Followers:** 8400
- **Posted:** 2026-12-22 19:23 (北京时间)
- **Metrics:** 126 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. This follows the upper Opus 5.6 panel; the post says it was made in one hour with Blender plus web rendering, and that the lower GPT-Ada clip is an official demo. Using that demo as the reference, and any control beyond the HUD, are assumptions.

## 反推 prompt

~~~text
Build a drivable rally game seen from the co-driver's seat, in the rain. Model and bake the car interior, driver and props in Blender, then render in real time in the browser with Three.js. Match the realism of the reference cockpit clip I give you, but make it playable.

View: a fixed camera inside the car, right of the driver, looking through a wide windshield. The driver fills the left edge: navy and red helmet with white zigzag stripes, number 27, tinted visor and a red radio cable; red and navy suit with orange and white sleeve bands; gray gloves on the wheel.

Cockpit: black dash with a thin yellow line, small racing wheel with yellow center mark and colored buttons, a digital display with shift lights, gear and speed, a panel full of toggle switches with green LEDs, red, green and blue push buttons, a looped white cable, white roll-cage tubes, a working rear-view mirror and side mirror. Four round auxiliary lamps on the hood are visible through the glass.

Outside: a narrow wet asphalt road through a misty conifer forest, bright grass verges, thin white marker posts, gray daylight. The road shines and reflects the sky.

Rain: drops land on the windshield, merge, run upward and sideways with speed, and refract the scenery. Two wipers sweep in sync and leave cleared arcs that slowly fill again.

Physics and animation: speed, gear, revs, shift lights and engine sound share one simulation. Hands turn with the wheel; the driver's helmet and the camera react to braking, cornering and bumps.

HUD, small and clean: stage time top left, next-corner arrow with severity number top center, a track outline bottom left, gear and large speed in km/h bottom right. Chinese labels.

Controls: arrow keys or WASD, C to switch camera, R to reset. Generate a closed winding course with varied corners.

Priorities: glass and rain first, then interior materials, then forest density. Keep the cabin dark but readable, with 60 fps on a decent GPU.
~~~
