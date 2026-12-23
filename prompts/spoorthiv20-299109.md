# Opus 5.6 video by @spoorthiv20

[Original post](https://x.com/spoorthiv20/status/2135352278102299109)

- **Author:** [@spoorthiv20](https://x.com/spoorthiv20)
- **Followers:** 43
- **Posted:** 2026-12-22 20:30 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The task (a cyclist whose feet stay on the pedals) and the timings come from the post; scene details and controls come from the frames. Described here is the Opus 5.6 panel, and the SVG implementation is an assumption.

## 反推 prompt

~~~text
Draw an animated cyclist riding a road bike in side view, in one self-contained HTML file with SVG and plain JavaScript. The important part: both feet must stay on the pedals through the full crank rotation.

Mechanics:
- Drive everything from one crank angle. The two pedals sit exactly 180 degrees apart and stay roughly level as they turn.
- Solve each leg with two-bone inverse kinematics from a fixed hip to the pedal. Thigh and shin lengths never change, knees always bend forward, ankles flex slightly.
- Far leg goes behind the frame and is a bit darker; near leg goes in front of the crank.
- Chain, chainring, rear cog and wheels turn in the correct ratio, and the road scrolls at the matching speed so nothing appears to slide.

Rider: leaning forward with hands on drop bars, red jersey with a cream and navy chest band, navy shorts, white cycling shoes with red stripes, white vented helmet with dark stripes, wraparound sunglasses. Slight upper-body bob with the pedal stroke.

Bike: slim dark blue frame, black saddle, silver chainring with visible teeth, thin spokes, a water bottle on the down tube, and red reflective segments on the wheels so rotation is easy to read.

Scene: flat modern illustration with gentle gradients. Teal sky fading to warm cream at the horizon, pale round sun, simple flat-bottomed clouds, two layers of misty green hills, round trees and tall cypresses, a golden wheat field with small red and white flowers, a dark asphalt road with dashed line and a green grass strip in front. Each layer scrolls at its own parallax speed and loops without a seam.

Controls: a cream rounded pill at the bottom centre with a navy Pause button, a red "Cadence" slider and a live readout, defaulting to 45 rpm. Changing cadence eases smoothly without a jump in pose.

Check the pose at eight crank positions before finishing: no gap between shoe and pedal, no knee flip, no stretched limb.
~~~
