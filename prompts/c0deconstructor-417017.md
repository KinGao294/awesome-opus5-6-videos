# Opus 5.6 video by @c0deConstructor

[Original post](https://x.com/c0deConstructor/status/2135293054722417017)

- **Author:** [@c0deConstructor](https://x.com/c0deConstructor)
- **Followers:** 101
- **Posted:** 2026-12-22 16:35 (北京时间)
- **Metrics:** 21 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The night cockpit, gauges and telemetry come from the frames. The post supplies the existing Three.js simulator, the new country highway with bumps and patches, and the shader upgrade; road specifics beyond the headlights' reach are inferred.

## 反推 prompt

~~~text
We already have a realistic Three.js driving simulator. Add a new route: a realistic country highway, and make it feel different through the wheel, not only look different. Keep the existing car physics, cockpit and telemetry working.

Road
- Two lanes, double yellow centre line, solid white edge lines, narrow gravel shoulders. Long sweeping bends, crests and dips that hide the road ahead.
- Real wear: tar-filled cracks, square asphalt patches of different ages, sunken wheel tracks, bumps, frost heaves, broken edges. These must exist in the surface height used by the tyres, so each patch gives a small kick to the suspension, steering and camera.
- Paint is worn and slightly retroreflective.

Roadside
Wood-post guardrails with reflectors, yellow curve chevrons and warning diamonds that flare in the headlights, utility poles and wires, dense tree lines, open fields, bare trees, and a few distant farm or town lights. Vary the stretches so it never looks tiled.

Night
Show it off after dark. A nearly black landscape under a dim cloudy sky with faint moonlit cloud edges. Low beams light only a limited pool of road, with realistic falloff and cutoff; reflectors appear as points far beyond it. Reuse the newest shader work from this project on the road, vegetation, car body and older routes too.

Driver view
Inside the car from the left seat: dark A-pillar, side mirror, hood edge catching a thin highlight, glowing white analogue speedometer (0-180 mph) and tachometer with orange-red needles, warning lamp, subtle head movement.

Keep the telemetry overlay small and out of the road view:
- top left: temperature and grip for each tyre, plus a car damage diagram
- bottom left: steering wheel angle with brake, gas and handbrake bars
- bottom right: large mph number, gear, rpm
- top right: brief coaching messages, for example when stability control brakes one wheel

Test at 60, 80 and 100 mph. The car should stay controllable over the patches but get nervous on rough bends, and the frame rate must not drop compared with the current road.
~~~
