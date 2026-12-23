# Opus 5.6 video by @srikanthvaluri

[Original post](https://x.com/srikanthvaluri/status/2135293054269755521)

- **Author:** [@srikanthvaluri](https://x.com/srikanthvaluri)
- **Followers:** 908
- **Posted:** 2026-12-22 16:35 (北京时间)
- **Metrics:** 293 views · 4 likes · 0 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The stacked comparison, both HUDs, helicopter and three scenes come from the frames; the scene names and feature list also appear in the post. The prompt describes the shared brief, leaning on the top (Opus 5.6) panel for layout; physics values are inferred.

## 反推 prompt

~~~text
Build a browser-based 3D Coast Guard sea-rescue helicopter simulator in Three.js. Single page, everything procedural, playable immediately.

Helicopter
A twin-engine medium rescue helicopter in white with bright red-orange nose, tail and diagonal stripe, "RESCUE" on the fuselage. Four-blade main rotor with motion blur, spinning tail rotor, wheels, glazed cockpit, side door, rescue hoist with cable and basket, red and green navigation lights. It banks, pitches with acceleration, drifts and settles; it should feel heavy.

Sea and rescue props
A deep animated ocean with swell, chop and foam. A red lattice buoy burning an orange smoke flare whose plume bends with the wind, and an orange life raft with a survivor. Both ride the waves. Rotor downwash scales with altitude: it flattens a dark circle in the water, pushes foam rings outward and throws up mist at the rim.

Three scenes, switchable from tabs at top left
1. Golden Hour Patrol: low sun, lilac and gold clouds, a glittering path on teal water.
2. North Sea Storm: huge grey-green waves, torn cloud, driving rain and spray, poor visibility, strong gusts.
3. Midnight Rescue: near-black sea, the searchlight and flare as the main light sources. The volumetric beam finds the raft, the foam ring glows amber around it, and the hoist goes down.

HUD, small white type on dark translucent plates
- compass tape at top centre with heading and distance to the buoy
- airspeed in knots at bottom left, altitude in feet at bottom right
- bottom centre: Control (Auto-hover / You fly), Camera, Hoist, Searchlight, each with its key
- sound toggle at top right

Controls: WASD or arrows to fly, Space/Shift for up and down, Z/X to turn on the spot, F auto-hover, C camera, H hoist, L light. Cameras: free orbit, chase, sea level where waves nearly cover the lens.

Transitions between scenes should blend light, fog, waves and sound over about two seconds. Load into auto-hover beside the buoy so the first frame already looks like a rescue. Stay smooth at 1080p and keep the aircraft visible even in the storm and at night.
~~~
