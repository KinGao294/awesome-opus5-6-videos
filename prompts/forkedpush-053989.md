# Opus 5.6 video by @ForkedPush

[Original post](https://x.com/ForkedPush/status/2135294658268053989)

- **Author:** [@ForkedPush](https://x.com/ForkedPush)
- **Followers:** 2377
- **Posted:** 2026-12-22 16:41 (北京时间)
- **Metrics:** 510 views · 10 likes · 0 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The aircraft, landscape, clouds, HUD text and control hints come from the gameplay frames. The post says the A-10 was modelled in Blender and the game made in Godot; wave rules and enemy behaviour are partly inferred.

## 反推 prompt

~~~text
Model an A-10 Warthog in Blender, then make an air combat game around it in Godot 4. Do the modelling through Python scripting, export as glTF and build the full playable project, including a web export I can put on itch.io.

Aircraft: accurate proportions and instantly recognisable. Long straight wings with drooped tips, twin turbofans in nacelles high on the rear fuselage with visible fan faces, twin tail fins at the ends of the tailplane, bubble canopy, nose cannon offset as on the real one, wheel pods under the wings. Weathered two-tone grey paint with panel lines, rivets, soot behind the engines and light edge wear. Pylons carry Sidewinders and stores as separate objects. Separate, correctly pivoted ailerons, elevators and rudders that move with input.

World: a wide valley at low sun. Dry golden-brown ridges with eroded folds and scattered scrub, a patchwork of green and tan fields, a winding river lined with trees, blue haze toward distant mountains. Deep blue sky with large volumetric-looking cumulus at different heights and a cloud layer on the horizon. The terrain must hold up both from altitude and in low passes.

Flight: weighty but accessible. Mouse steers, A/D roll, W/S throttle, click to fire, hold C to look around. The aircraft banks into turns, bleeds speed when pulling hard and shudders near stall. Chase camera lags and swings with the manoeuvre; holding C frees it to orbit, including a close view along the wing.

Combat: five waves of enemy aircraft, starting with a single bandit. The cannon has a heavy burst, tracers, smoke and limited rounds. AIM-9M missiles lock with a tone, leave curling white smoke trails and can be dodged with flares. Enemies use evasive turns, contrails and flares of their own. Damage affects the airframe and each engine separately.

HUD: thin green vector style. Heading tape at top, speed and altitude ladders either side, G and throttle readouts, target diamond with range and a red "SHOOT" cue, small radar at lower left, and at lower right gun rounds, AIM-9M count, flares, airframe percentage and left/right engine status. Orange wave message at upper left ("WAVE 1: 1 BANDIT INBOUND"), score and kills at upper right, faint control hints at the bottom.

Add engine whine, wind, the cannon's distinctive roar with a distance delay, missile and warning tones. Finish with a title screen, pause, game over and restart. Compare the model against known A-10 dimensions from several angles, fly every wave yourself and keep a steady 60 fps.
~~~
