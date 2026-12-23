# Opus 5.6 video by @SeiraHisada

[Original post](https://x.com/SeiraHisada/status/2135273135754956830)

- **Author:** [@SeiraHisada](https://x.com/SeiraHisada)
- **Followers:** 310
- **Posted:** 2026-12-22 15:16 (北京时间)
- **Metrics:** 104 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post describes the premise and pipeline: a one-minute walk through a Showa 30s Tokyo shopping street, assets built in Blender by code, rendered in three.js with custom shaders, plus MPFB/MakeHuman, Poly Haven, Suno, ElevenLabs and GPT-Images. Character looks, props and the wireframe reveal are from the frames; the story order is inferred.

## 反推 prompt

~~~text
Create a 60-second short film rendered in three.js: an old man does his shopping along a shitamachi shopping street in Tokyo in the late 1950s (Showa 30s). Build the street and goods in Blender with Python and export to GLB. Start the people from MPFB/MakeHuman base meshes, use free Poly Haven materials where helpful, and animate everything in code. Letterboxed widescreen.

The old man: around 75, grey moustache, round wire glasses, brown flat cap, dark brown knitted cardigan over a white collared shirt, grey trousers, slightly stooped. He carries a woven basket that fills up as the film goes on: a folded newspaper, leeks, fruit.

The street: narrow, packed earth, two-story wooden shopfronts with sliding doors and hand-painted signs (hardware store 金物, tobacco, sweets). Enamel-shaded bulbs over the counters, kettles and pans hanging outside the hardware shop, shelves of brown bottles and colored tins, glass candy jars, paper flags and red lanterns overhead. Neighbors in work clothes in the background.

Scenes:
1. Side tracking shot. He walks past the hardware shop, looking over polished kettles and hanging pans.
2. Close-up at the greengrocer. He lifts a shiny red tomato to the light and studies it, background fully out of focus.
3. Over his shoulder. A little girl in a dark red cardigan and plaid skirt waves at him; he stops and leans down.
4. He pays, nods to the shopkeeper, and walks on in late-afternoon light.
5. Final reveal. A vertical line wipes across the frame and turns the finished image into its construction: teal wireframe for the street, golden dense mesh for the people. Then it wipes back.

Rendering: write custom shaders for skin, wool and metal, plus depth of field, lens flare, anti-aliasing and a warm film grade with faded blacks and light grain. Tungsten bulbs against dusty golden daylight.

Performance matters most. Natural weight shift while walking, feet that never slide, fingers that wrap around objects, eyes that lead the head, blinking, small pauses. Leave gaps for Japanese dialogue, footsteps and a gentle period-style score.
~~~
