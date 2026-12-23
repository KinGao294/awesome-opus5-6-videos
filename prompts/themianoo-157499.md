# Opus 5.6 video by @themianoo

[Original post](https://x.com/themianoo/status/2135285961114157499)

- **Author:** [@themianoo](https://x.com/themianoo)
- **Followers:** 21203
- **Posted:** 2026-12-22 16:06 (北京时间)
- **Metrics:** 432 views · 3 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mantis, rainbow gradient, car interior and rainy forest road come from the frames; Blender, and the joke that heavier rain makes the colors wilder, come from the post. Whether the cabin is footage or a render is not clear from the frames, so the prompt treats it as a supplied background plate.

## 反推 prompt

~~~text
Use Blender (Python, headless) to replace the driver in my rainy driving shot with a giant glowing praying mantis. I will supply the interior clip. The joke works only if the car looks completely real and the driver completely absurd, and nobody in the film reacts to it.

Shot: 16:9, fixed camera at the passenger side of a left-hand-drive sports car, looking across the cabin. Black leather and carbon dashboard, round air vents, orange-lit switches, red dial by the gear lever, digital tachometer behind the wheel. Outside, a wet forest road in grey fog, blurred pines and a few autumn trees. Drops on the glass, a single wiper sweeping. Muted, almost colorless grade.

Driver: an anatomically believable mantis, human-sized, upright in the seat. Triangular head with large compound eyes, moving mouthparts, two long thin antennae touching the roof, slender thorax, big folded raptorial forelegs with clear spines. The forelegs hook over the steering wheel and turn it, the middle legs rest lower down, the abdomen fills the seat.

Material: the whole body is emissive, covered by a smooth full-spectrum gradient that flows from the head down to the legs. Hue cycles continuously, so the head goes from green to violet to red over a few seconds. Keep faint surface shading so segments, spines and eyes still read and it does not become a flat cutout.

Reaction to the weather: link the rain intensity to the effect. Light rain gives a slow, softer cycle; when the rain gets heavier the colors saturate, the cycle speeds up and the glow pulses.

Integration:
- match camera lens, perspective and grain of the plate
- colored light spills onto the wheel, seat, door panel, roof edge and side window, and shifts with the body hue
- reflections of the glow in the side mirror and wet glass
- correct occlusion by the steering wheel and seat; clean mask edges with no stray colored blocks on the windows
- contact shadows where claws touch the rim

Animation: small steering corrections timed to the bends, head tilts and a slow turn toward the mirror, antennae lagging and trembling with road vibration, mouthparts working now and then. Everything deadpan.

About 10 seconds, 24 fps, sound of rain, wiper and engine. Render four test stills in light and heavy rain and check the mask and light spill before the final render.
~~~
