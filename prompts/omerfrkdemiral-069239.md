# Opus 5.6 video by @omerfrkdemiral

[Original post](https://x.com/omerfrkdemiral/status/2135334442533069239)

- **Author:** [@omerfrkdemiral](https://x.com/omerfrkdemiral)
- **Followers:** 1681
- **Posted:** 2026-12-22 19:19 (北京时间)
- **Metrics:** 108 views · 3 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The watches, exploded view, caseback and Turkish captions come from the frames; the same-prompt comparison and the launch watch demo as inspiration come from the post. The prompt describes the watch scene common to both sides, leaning on the 5.6 version.

## 反推 prompt

~~~text
Build a photoreal interactive wristwatch in Three.js, in a single page, with no external models or textures. One attempt, so check your own work closely. It should look like a macro product photograph and be mechanically believable.

Invent a small Turkish brand and use it on the dial, for example "MERİDYEN, KURMALI".

Watch:
- round brushed and polished steel case with a slim stepped bezel, curved lugs and a knurled crown
- warm cream dial with very fine guilloché, applied dark blue baton markers, a double marker at 12, a printed minute track, and a small seconds subdial at 6
- blued steel leaf-shaped hour and minute hands with bevels, showing the real time
- domed sapphire crystal with faint reflections and slight edge refraction
- tan leather strap with grain, cream stitching, thickness and a steel buckle
- display caseback with engraved text around the ring (KURMALI MEKANİZMA, PASLANMAZ ÇELİK, SAFİR CAM, 5 ATM), and behind it a hand-wound movement: striped bridges, blued screws, red jewels, brass gears, mainspring barrel and an oscillating balance with hairspring

The gear train is connected: sensible ratios, meshing teeth, and the hands driven by it.

Scene: the watch lies on a green pebbled leather mat on a pale wooden table. Late sun comes through a window, putting soft bars of light and shadow across the wood. Contact shadows must sharpen near the surface and soften as an object rises, so write your own shadow filtering instead of a fixed-width preset.

Interaction and sequence:
1. low macro view of the dial, highlight sliding over the bezel
2. scroll or drag to explode it: crystal, bezel, hands, dial, plates, gears, jewels and case float up on one vertical axis in assembly order, evenly spaced, with shadows on the table changing accordingly
3. reassemble, flip to the caseback, watch the balance beat
4. return to a wide three-quarter beauty view
Include a speed control up to 60x. At high speed the balance would alias against the screen refresh, so show blur instead of a frozen or backwards wheel.

Camera eases with weight, shallow depth of field, dark vignette, restrained highlights. Real-world scale throughout. No plastic-looking metal, no parts intersecting while exploding, no text distortion.
~~~
