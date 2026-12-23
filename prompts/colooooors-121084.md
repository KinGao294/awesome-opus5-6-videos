# Opus 5.6 video by @colooooors

[Original post](https://x.com/colooooors/status/2135285539339121084)

- **Author:** [@colooooors](https://x.com/colooooors)
- **Followers:** 9
- **Posted:** 2026-12-22 16:05 (北京时间)
- **Metrics:** 1259 views · 23 likes · 2 reposts · 26 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The overhead piano, hands, falling notes and glow come from the frames; MIDI drag-and-drop, the 300+ piece library and the mixed Astra 6.3 / Opus 5.6 workflow come from the post. The fingering and rendering methods are inferred.

## 反推 prompt

~~~text
Build a browser app in which a photorealistic pianist performs any MIDI file. The user picks from a library of public-domain pieces or drops in a .mid file, and two real-looking hands play it note for note.

View: fixed overhead camera, 16:9, looking straight down at a full 88-key keyboard that spans the frame. Black background, black lacquered piano case with faint soft reflections, slightly worn ivory-white keys with real gaps, bevels and contact shadows. Forearms enter from the bottom of the frame, the edge of a dark sleeve just visible.

Hands: this is where the realism is won or lost. Rigged left and right hands with natural skin: subsurface scattering, knuckle creases, veins and tendons, nails, slight redness at the joints. Key light from above so the fingers cast soft shadows on the keys.

Playing: write a fingering solver that splits notes between hands and assigns fingers by minimizing stretch, crossings and travel, looking ahead several notes. Fingers prepare above a key before the beat, press it to its real depth, hold for the note length and release. Wrists rotate, the hand opens for octaves and tucks the thumb in runs. Forearms follow the wrists. Velocity affects finger lift and speed. In long rests the hands relax and hover, never freeze. No finger may pass through a key or land between two keys.

Falling notes: thin outlined rounded rectangles drop toward the keys, amber for the left hand and hot pink-red for the right, their length equal to the duration. On contact the outline fills with light, the key glows in the same color, a small burst of sparks rises, and colored smoke drifts up into the dark. Keep the glow restrained so the hands stay the subject, and let it spill a little color on nearby skin.

Audio: high-quality sampled grand piano with velocity layers, sustain pedal and light room reverb. Audio is the master clock, so key contact and sound must agree within a frame.

Interface: hidden during playback. On mouse move, show a slim bar with play, seek, tempo, piece search and "drop a MIDI file". Handle dense and unplayable MIDI gracefully by dropping the least important notes from the hands while still sounding them. Test with a slow nocturne, a fast scale study and wide chords.
~~~
