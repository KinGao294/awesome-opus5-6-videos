# Opus 5.6 video by @MisonicomiF

[Original post](https://x.com/MisonicomiF/status/2135339657277952045)

- **Author:** [@MisonicomiF](https://x.com/MisonicomiF)
- **Followers:** 48
- **Posted:** 2026-12-22 19:40 (北京时间)
- **Metrics:** 23 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The shuffled vertical strips, narrowing sort region, sparkles and simple line-drawn face come from the frames. The post explains the sound-sorting idea, drawing or pasting an image, video export and the single HTML file; the algorithm list and controls are inferred.

## 反推 prompt

~~~text
Make a tool for those satisfying "sorting" shorts, where a scrambled picture is put back in order while every step makes a sound. A single HTML file that runs in the browser, offline, no libraries needed. Interface in Japanese.

How it works: take an image, cut it into many thin vertical strips, shuffle them, then run a sorting algorithm on the strips' original positions. Each comparison and swap is drawn and heard, and the picture gradually reappears.

Input:
- Paste an image from the clipboard, drop a file, or draw your own on a built-in canvas with a simple black pen, eraser, undo and clear. Even a rough doodle, such as a lopsided round face with two dots and a small V-shaped mouth, must work.
- Choose the number of strips, from about 20 up to one per pixel column, and the output format: 16:9, 9:16 or 1:1.

Sorting:
- Offer bubble, cocktail shaker, insertion, selection, merge, quick, heap, shell and radix sort. Implement each algorithm for real; do not fake the progress.
- Speed control or a target duration: enter "30 seconds" and the steps are paced to fit exactly.
- Adjustable shuffle with a visible scrambling phase at the start.

Visuals:
- The image fills the frame on a white background. Unsorted strips carry a translucent blue-grey tint with fine light and dark lines, like a barcode or brushed metal, so the scrambled zone reads as one shimmering block.
- As strips reach their final position the tint disappears and the clean drawing remains. With a sort that works from both ends, the finished areas grow inward from left and right while the tinted band shrinks to the center.
- Small white sparkles pop at the active strips and along the edges of the band and drift away. Subtle glow on the strips being compared.
- On completion, run a quick left-to-right confirmation sweep, then hold the finished picture.
- Options to turn tint, particles and the algorithm name with step counters on or off.

Sound: Web Audio. Pitch follows the strip's target position, low on the left to high on the right, quantised to a pleasant scale. Several timbres, short envelopes, limited simultaneous voices and a limiter so thousands of steps per second still sound good. A rising run for the final sweep.

Export: one button records canvas and audio together and downloads a video at 1080p and 60 fps, perfectly in sync, with a progress indicator and automatic stop after the end hold. Prefer MP4 and fall back to WebM.

Layout: large preview, compact control panel at the side, play / pause / step / reset, sensible defaults so that pasting an image and pressing start already gives a good result. Test with a doodle and with a photo.
~~~
