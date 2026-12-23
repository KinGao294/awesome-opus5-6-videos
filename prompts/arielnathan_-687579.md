# Opus 5.6 video by @arielnathan_

[Original post](https://x.com/arielnathan_/status/2135297204197687579)

- **Author:** [@arielnathan_](https://x.com/arielnathan_)
- **Followers:** 87
- **Posted:** 2026-12-22 16:51 (北京时间)
- **Metrics:** 1001 views · 12 likes · 0 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The browser-based simulation of a standard sidearm comes from the post; the exploded, cutaway and transparent views come from the frames. Three.js, controls and the simulation details are inferred.

## 反推 prompt

~~~text
Build an interactive browser visualisation that explains how a modern striker-fired service pistol works, in the style of a museum or engineering cutaway. Use Three.js. This is a visual teaching model only: no manufacturing dimensions, no fabrication or modification information, no downloadable part files.

Scene: a neutral mid-grey seamless studio with a soft floor shadow. The object floats at a slight angle. No background props.

Materials: matte black textured polymer frame, dark blue-grey steel slide with fine edge highlights, lighter steel barrel and small parts, bright coiled springs, brass cartridges with copper-jacketed bullets, orange magazine follower. Any surface sliced by the cutaway is painted flat brick red on the frame and pale metal on the steel, so viewers can tell cut faces from real ones.

Views, connected by smooth camera moves:
1. Exploded: slide, barrel, recoil spring, frame and magazine separate along their natural axes, then reassemble.
2. Cutaway: a lengthwise section exposing chamber, spiral rifling, spring and magazine. Macro framing shows the cartridge as a cross-section with case, grains and bullet core.
3. X-ray: the outer shell turns to clear glass with thin bright edges, leaving the internal parts and the stacked cartridges visible.
4. Cycle: play one complete operating cycle in extreme slow motion. Slide travels back, spring compresses, the empty case tumbles out, the next cartridge rises and is fed, everything returns to rest.

All moving parts belong to one linked mechanism driven by a single cycle value, with contact, spring force and momentum behaving believably. Springs compress coil by coil, parts never pass through each other, and the ejected case spins under gravity.

Controls: minimal bar with play, pause, a scrub slider for the cycle, playback speed, view selector, orbit and zoom. Hovering a part highlights it and shows its name with a one-sentence purpose. Hide the interface when idle so the scene is clean for recording.

Soft area lighting, ambient occlusion, sharp close-ups, gentle depth of field, 60 fps. For the recording, begin wide on the exploded view, move into the chamber macro, follow the ejected case, and finish on the transparent view. No people, targets, blood or muzzle-flash spectacle.
~~~
