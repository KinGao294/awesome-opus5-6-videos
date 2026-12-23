# Opus 5.6 video by @0xNaezoDev

[Original post](https://x.com/0xNaezoDev/status/2135270045689266266)

- **Author:** [@0xNaezoDev](https://x.com/0xNaezoDev)
- **Followers:** 54
- **Posted:** 2026-12-22 15:03 (北京时间)
- **Metrics:** 35 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The whole interface, controls and labels come from the frames; the name "battito", two-hour build from two sentences, 8 genres, 4 visualizers, 16-step sequencer, Save WAV and cursive "ciao" come from the post. The original request was only two sentences without a design spec, so this is a detailed specification of the result, not of the wording used.

## 反推 prompt

~~~text
Build "battito", a drum machine and synthesizer that runs in the browser and feels like a desirable piece of Italian hardware from the 1970s. One self-contained page, Web Audio API, every sound synthesized live, no samples. It must be genuinely good to play, not a mockup.

DESIGN
A glossy tomato-red chassis filling the page. Cream and black keycaps, black knobs with white pointer and tick marks, amber backlit buttons when active, thin cream outlines around control groups. Rounded lowercase cream logo "battito" with the line "Drum machine and synthesizer". Small bold sans-serif labels. Physical depth through light and shadow, without wood or fake dirt.

TOP PANEL
- Undo, redo, WAV export, help, large cream Play/Stop button, red seven-segment tempo display, Tempo and Swing knobs, Rec and Tap.
- A dark green-black glass screen that writes "ciao" in cursive when idle, then shows one of four visualizers: Wave (tangled phosphor lines), Spectrum, Orbit, Ridges (stacked white contour lines).
- An analog VU meter with a cream dial, red zone and a needle with realistic inertia, and a Volume knob.
- Genre buttons that load a complete beat with its own tempo and sound: Italo, Acid, Deep house, Lo-fi, Electro, Trap, Garage, Jungle.
- Pattern slots 1 to 4, Follow, Loop bar, Copy, Paste, Reset beat.

DRUMS
16 steps by 8 voices: Kick, Snare, Clap, Hat, Open hat, Tom, Rim, Cowbell. Each row has a selectable name key and mute. Edit modes Step, Accent, Roll, and All bars, plus Dice and Clear. Lit steps glow amber, accents brighter, quiet hits a darker orange. A red marker and pale column show the playhead. The selected voice has knobs: Tune, Decay, Bend, Drive, Nudge, pan, Echo, Room, Level. Below, eight large cream pads that light up when hit, playable from keys 1 to 8.

SYNTH
Bass, Chords and Lead parts, each with mute. Choose root and scale (such as G Phrygian); the 16-step note grid shows root rows in red. Oscillator shapes, Strike, Spread, Sub, Glide; filter Cutoff, Peak, Env; envelope sliders; Motion with rate, depth and destination; output with Chorus, Echo, Room and Level. A playable piano keyboard with octave buttons, computer-key letters printed on the keys, and dots marking notes in the scale.

BEHAVIOR
- Sample-accurate look-ahead scheduling; changes apply without clicks or dropouts.
- Drag to paint steps, drag knobs vertically, double-click to reset, fine control with Shift.
- Buttons depress, lamps fade like bulbs, the needle and visualizer follow the actual audio.
- Export the loop as a clean WAV. Save the session locally. Work on touch and by keyboard.

Make each genre preset a beat someone would actually want to keep. Test by playing every preset, switching while running, and comparing the exported WAV with what is heard.

DEMO
Screen-record a Trap beat with the Wave view, switch to Garage with Ridges, scroll down, play the pads, then play the synth keyboard.
~~~
