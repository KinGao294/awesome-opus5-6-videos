# Opus 5.6 video by @TheFinalPatch

[Original post](https://x.com/TheFinalPatch/status/2135290555655737823)

- **Author:** [@TheFinalPatch](https://x.com/TheFinalPatch)
- **Followers:** 52
- **Posted:** 2026-12-22 16:25 (北京时间)
- **Metrics:** 18 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The car, environment, camera views and HUD come from the frames; Blender, Three.js and the sim-racing goal come from the post. Physics details, controls and the event format beyond the distance and timer readouts are inferred.

## 反推 prompt

~~~text
Build a sim-racing game prototype for the browser. Model and bake the assets in Blender through Python scripts, export compressed GLB, and run the game in Three.js. Goal: a point-to-point drive of 2.8 km that looks close to a modern console racer.

Car, an original design with no badges: a low 1980s wedge supercar with a long flat nose, dark glass, louvered engine cover, black lower body and flat multi-slot turbine wheels. Paint is a deep midnight purple that shifts between blue and wine red with the angle. A single thin red light bar runs across the whole tail, with a yellow accent on the rear wing. Real panel gaps, separate brake discs, working suspension and steering wheels.

Interior: fully modeled, not a flat picture. Black leather with red stitching, flat-bottomed steering wheel with a center mark, orange-lit analog gauges with working needles, silver console with toggle switches and a gated shifter with a ball knob, a rear-view mirror that really reflects the road, and the driver's gloved arms turning the wheel and changing gear.

Route: a Scandinavian country road in early autumn. Birches turning yellow among dark spruces and pines, dry pale grass, crash barriers, a bridge over water, white and grey wooden houses, red barns, a village and low forested hills behind. Yellow center line, white edge lines, patched asphalt. Clear blue sky with thin high cloud and low sun giving long, crisp shadows. Scatter vegetation with instancing and wind sway.

Driving: tire slip model, weight transfer, engine torque curve, manual or automatic gears, traction control with an indicator. It should be progressive and catchable on a keyboard, with analog support for gamepad and wheel.

HUD, thin and italic: distance and time centered at the top ("0.0 / 2.8 KM", "00:01.82"); round route map bottom left; bottom right, speed in km/h beside a large gear number, wrapped by a cyan rev arc with a red end zone.

Cameras, switchable: chase, cockpit, and a cinematic mode without the HUD. For the trailer, cut in this order: chase launch from standstill, side tracking shot at door height, cockpit crossing the bridge at about 100 km/h in third, then a camera bolted low beside the rear wheel with gravel and grass streaking past as the village approaches. Motion blur on wheels and road, reflections updating on the paint, engine note rising with the revs.

Work in stages: drivable grey box first, then car, route, light and polish. After each stage, take screenshots from every camera and fix floating wheels, texture tiling and pop-in before moving on. Target 60 fps at 1080p.
~~~
