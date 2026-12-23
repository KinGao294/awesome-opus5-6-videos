# Opus 5.6 video by @ticket_wtf

[Original post](https://x.com/ticket_wtf/status/2135308420152463449)

- **Author:** [@ticket_wtf](https://x.com/ticket_wtf)
- **Followers:** 23596
- **Posted:** 2026-12-22 17:36 (北京时间)
- **Metrics:** 956 views · 5 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Both panels, the vessel, lightning, lighthouse and buoy come from the frames; "a storm at sea" and the model comparison come from the post. Interactivity and controls are assumed from the chase-camera view.

## 反推 prompt

~~~text
Build a playable storm at sea in the browser with Three.js. The player rides a small powered rescue craft through huge night waves. One HTML page, everything procedural.

Ocean: this matters most. Long rolling swells several meters high, with medium waves and wind chop on top. Deep blue-black water with teal light glowing through thin crests, sharp moonlit glints, foam streaks stretched along the wind, whitecaps that form and dissolve. The surface must fill the view to the horizon with no flat gray areas, seams or pitch-black patches. Exposure should keep wave shapes readable even between lightning flashes.

Craft: a compact orange and black rigid boat with a red tail light, and a rider in an orange and black survival suit gripping the controls. It uses the same height function as the water: buoyancy at several hull points, so it climbs faces, tips over crests, leaves the water, slams down and rolls in cross seas. It must never hover or sink through the surface. The engine churns a bright wake that follows the waves, and every landing throws a wide burst of spray that briefly whites out the view.

Sky and landmarks: torn, layered storm clouds lit from behind by a cold moon. Branching lightning that lights cloud interiors, the sea and the boat together, with delayed thunder. Slanting rain and droplets on the lens. Black sea stacks on the horizon, a lighthouse with a sweeping warm beam, and red flashing buoys as waypoints.

Controls: W/S throttle, A/D steer, Shift boost, mouse to look around, R to reset. Keep the interface out of the image.

Camera: chase view behind and slightly above, with spring lag, widening at speed. It dips into troughs so the next wave towers over the rider, and it never goes underwater by accident. Add radial motion blur on boost and a restrained shake on impact.

Palette: navy, slate and teal, with orange as the only warm note besides the beacons. Target 60 fps. Before finishing, take screenshots at calm, peak wave, lightning and landing moments, and fix anything that looks detached from the water.
~~~
