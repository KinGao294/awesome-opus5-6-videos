# Opus 5.6 video by @terechee

[Original post](https://x.com/terechee/status/2135278331624866197)

- **Author:** [@terechee](https://x.com/terechee)
- **Followers:** 204
- **Posted:** 2026-12-22 15:36 (北京时间)
- **Metrics:** 100 views · 3 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The bird, cutaway, headlines, two-note tracker and credits come from the frames. The post says Claude chose to make a cuckoo whistle and that it was 3D printed; this prompt covers both the object and its video, with dimensions and tooling assumed.

## 反推 prompt

~~~text
Design a 3D-printable cuckoo whistle that really plays the bird's two-note call, then make a short square video presenting it.

Part 1, the whistle
- A stylized songbird that doubles as a vessel flute. Smooth rounded body, carved overlapping wing feathers with long grooves, scalloped feather edges on the breast, ring-shaped eyes and a slightly open pointed beak. The tail is the mouthpiece.
- Grey-brown body, yellow beak and eye rings, white mouthpiece tip, printed as separate parts or with filament changes.
- Inside: a narrow windway through the tail, a sharp-edged sound window underneath and one closed air chamber filling the body. A single finger hole on the back switches between the notes: open for the high "KU", closed for the low "ku".
- Calculate chamber volume, window size and hole diameter for a falling interval close to a real cuckoo, around a third. Show the math, the predicted frequencies and how much each depends on print tolerance.
- Printable without supports inside the chamber, walls thick enough to be airtight, comfortable to hold. Parametric source plus STL. After my first print I will send a recording so you can measure the pitch and correct the model.

Part 2, the video (1:1, about 25 seconds)
- Audio is my own phone recording of the whistle. Detect the notes and use them to drive everything.
- Along the bottom runs a hand-drawn pitch line: one little brush stroke per note taken from the real pitch curve, "KU" labels above the high notes and "ku" below the low ones. Strokes start grey and turn yellow with a moving dot exactly as each note sounds.
- Headlines at the top left in an elegant high-contrast serif, cream with one phrase in yellow.

Shots:
1. "This bird is a whistle." The bird in profile on a dark forest-green studio backdrop, warm rim light, soft contact shadow, visible fine print layers, very slow push-in.
2. "It calculated both notes before printing." Flat teal background. A clean cross-section in grey with the air chamber in salmon pink. Handwritten labels with thin lines: "blow here", "finger hole", "the air inside sets the pitch". Air flows in from the tail as the notes play.
3. "Real cuckoos almost agree." The bird stands upright on its mouthpiece, showing the sound window and finger hole, with a simple comparison of the whistle's interval and real cuckoos in cents. Small note: "100 cents = one semitone". Use measured values only.
4. "The real one, straight from my phone." The untouched phone photo on a dark wooden table against a plain wall, with small credits for design, whistling and photo relighting.

Gentle cross-dissolves on note boundaries, no music over the whistle. Keep the bird's shape identical between the studio shots and the real photo.
~~~
