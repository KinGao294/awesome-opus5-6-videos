# Opus 5.6 video by @askKlaus

[Original post](https://x.com/askKlaus/status/2135314828789153879)

- **Author:** [@askKlaus](https://x.com/askKlaus)
- **Followers:** 3383
- **Posted:** 2026-12-22 18:01 (北京时间)
- **Metrics:** 252 views · 8 likes · 1 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The station hall, rusted train, ivy, clock and puddles come from the frames; Three.js, custom shaders and textures, and GLSL lighting come from the post. The camera order follows the contact sheet, and exact timing is inferred.

## 反推 prompt

~~~text
Create a realistic abandoned railway station in pure code with Three.js. No downloaded models, images or HDRIs: write your own procedural textures, material shaders and GLSL lighting. Deliver a real-time scene plus a 30-second cinematic fly-through in 16:9.

Place: a grand 19th-century train shed. A long barrel-vaulted roof of iron ribs and hundreds of glass panes, many dirty, cracked or missing. At the far end, a huge arched window wall above the open track exit, bright with hazy light and bare trees outside. Brick side walls with arched windows and peeling plaster, heavy riveted columns, a double-faced station clock, a few weak warm lamps still burning, benches, crates and a small kiosk.

Hero object: a string of old passenger carriages standing at the platform. Cream paint over steel, eaten by rust in layered patches: flaking paint edges with thickness, orange bloom around the holes, dark pitted metal, rust runs under rivets and seams, broken windows. It must hold up when the camera is half a meter away.

Nature: ivy climbing the columns with individually shaped leaves that follow the surface, grass and weeds between sleepers and paving cracks, moss in the damp corners. Leaves move slightly in the draught.

Ground: irregular broken flagstones with worn edges, grit in the joints and shallow puddles that reflect the roof and window grid accurately, with wet-to-dry transitions around them.

Light: late golden sun comes through the roof in visible shafts, throwing the pattern of the glazing bars over the floor, train and walls. Dust floats in the beams. Warm haze gives depth, shadows stay soft brown, never pure black. Use shadow maps, volumetric scattering in GLSL, ambient occlusion, restrained bloom and filmic tone mapping.

Camera, slow and weighty with a trace of handheld movement:
1. low wide shot down the platform with the train on the right, receding to the bright arch
2. close pass along the rusted carriage corner, past the buffer and over the rails
3. drift past ivy-covered columns toward the clock
4. turn to the great end window, puddle reflection in the foreground, sun flooding in, and hold

No text, no people. Check close-ups for texture repetition, blurry surfaces, floating ivy and shadow shimmer, and rework them before the final render.
~~~
