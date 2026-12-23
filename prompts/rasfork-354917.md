# Opus 5.6 video by @rasfork

[Original post](https://x.com/rasfork/status/2135281082933354917)

- **Author:** [@rasfork](https://x.com/rasfork)
- **Followers:** 169
- **Posted:** 2026-12-22 15:47 (北京时间)
- **Metrics:** 16 views · 0 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The plate, sand, tiled room and all measured readouts come from the frames; particles forming true physical patterns from sound, the roughly 2.5-hour build and code-only production come from the post. The numerical method is an inference.

## 反推 prompt

~~~text
Create a film of about 55 seconds showing sand on a vibrating round plate forming Chladni patterns, driven by real physics. Everything in code: simulation, 3D rendering and sound. The patterns must emerge from the simulation and must never be drawn or faked.

Physics:
- Model a thin circular metal plate. Compute its vibration modes from plate theory, with nodal diameters and nodal circles, and drive it with the actual frequency content of the music, exciting each mode according to resonance, damping and where the plate is driven.
- Simulate well over 100,000 sand grains. A grain is thrown up when the local acceleration exceeds gravity, flies ballistically, bounces and lands with slight randomness. Grains therefore leave fast regions and gather along the still lines by themselves.
- Start with two halves of sand, pink and mint green, so mixing is visible.

Score: a sparse piece that climbs from a very low D1 (36.7 Hz) through A3 and A#5 to C7 (about 2150 Hz). Low notes lift the whole layer in a cloud. Middle notes make broad islands and rings. High notes produce fine lace: six lines through the center crossed by two inner rings. Synthesize the sound from the same signal that drives the plate.

Set: a nostalgic, jewel-like room in dusty pink, cream and dark green. Hexagonal and diamond floor tiles, green cabinetry with brass trim. The dark, polished plate sits in a round brass-edged frame inlaid with pink and green triangular tiles and small diamonds. Warm lamp from one side, cool green light from the other, soft reflections on the plate, each grain catching light.

Camera: begin in macro, low over the plate as the pink sand erupts and fills the frame. Pull back to a three-quarter view as the first figures form. Drift slowly around, then rise to straight overhead for the final, most intricate pattern and hold.

Overlay, elegant like a scientific instrument, cream text on darkened edges:
- top left: "HEARD NOW", the note name in a large serif with its octave as subscript, and the frequency in Hz
- below it: "HOW THE PLATE MOVES", a small round gold heat map from still to fast with a sentence such as "6 lines through the centre, 2 inner rings"
- right column: grains in the air, height that 99% of them stay under in cm, fastest point of the plate in m/s, strongest shake in multiples of gravity, sand on the stillest fifth of the plate in percent with a small graph and the 20% expected by chance, and how mixed pink and green are
- bottom: "WHAT WAS PLAYED", a gold spectrogram with a moving time marker
Every number is read from the running simulation.

Shallow depth of field in close shots, fine film grain, no glow effects on the sand. Validate that nodal lines match theory before rendering the final film.
~~~
