# Opus 5.6 video by @AnkanXplorer

[Original post](https://x.com/AnkanXplorer/status/2135283544750752004)

- **Author:** [@AnkanXplorer](https://x.com/AnkanXplorer)
- **Followers:** 5593
- **Posted:** 2026-12-22 15:57 (北京时间)
- **Metrics:** 635 views · 20 likes · 2 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The snow-globe town, cassette, crank, counter, tube and interface text are read directly from the frames; the post supplies the idea of recording a rainstorm on a cassette, with sound. Implementation details are inferred.

## 反推 prompt

~~~text
Build an interactive web toy called Weather Cassette: you record a rainstorm onto a cassette tape by turning a crank, then play it back and let the storm out again. Single page, portrait 4:5 layout, SVG or canvas, with sound.

Object: a large dark teal cassette, front view, with corner screws and a white paper label. Red header strip reading "Weather Cassette" and "Side A", an empty ruled line for handwriting, and thin red, yellow and blue stripes at the bottom. In the dark window: two white toothed reels, a three-digit mechanical counter, and a metal crank with a shiny yellow knob on the right reel. On top of the cassette stands a glass globe on a black base. A clear flexible tube runs from the globe's metal cap, arcs over to the right and plugs into the cassette.

Inside the globe: a small illustrated village with a clock tower, colorful gabled houses, a water tower, trees and a winding path with two tiny people. Crisp vector style with soft gradients and glass highlights.

Storm state: dark layered clouds, dense rain, lit yellow windows, puddles, the people under umbrellas. The page background is rainy teal with faint streaks.
Clear state: blue sky, a couple of white clouds, a rainbow, green hills, umbrellas folded. The page background becomes warm coral.

Recording: drag the crank in circles. Each turn sucks raindrops up through the cap, along the tube as visible beads and into the cassette. The tube bulges as they pass. The counter climbs to 520, the right reel fattens with silvery tape, clouds shrink one by one, and the background moves from teal through mauve to coral. At the same time "I recorded a rainstorm." is handwritten on the label in blue ink, letter by letter, tied to progress. Turning slower or stopping must pause everything.

Playback: Play becomes Stop, the crank turns by itself, the counter runs down, drops flow back up the tube and spray from the cap, clouds gather, windows light up, and the handwriting is unwritten.

Bottom bar: a status line plus dark rounded Play and Sound buttons. Text: "Drag the crank to wind up the storm", "331 of 520 drops on tape", "Your storm is getting out".

Sound with Web Audio: rain and distant thunder that thin out as you record, birds when it clears, ratchet clicks tied to crank angle, water gurgling in the tube, tape hiss, and on playback the rain returns with slightly warbly tape character.

One progress value from 0 to 1 must drive every element, so it is fully reversible. The knob needs inertia and generous hit area, and must work with touch and arrow keys.
~~~
