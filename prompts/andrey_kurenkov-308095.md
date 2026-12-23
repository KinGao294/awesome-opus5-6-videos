# Opus 5.6 video by @andrey_kurenkov

[Original post](https://x.com/andrey_kurenkov/status/2135301731974308095)

- **Author:** [@andrey_kurenkov](https://x.com/andrey_kurenkov)
- **Followers:** 6272
- **Posted:** 2026-12-22 17:09 (北京时间)
- **Metrics:** 115 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The storyboard viewer, controls, frame counts and artwork come from the video; the post only says the author is starting with storyboards for something real. What generated the images is not visible, so they are treated here as supplied files.

## 反推 prompt

~~~text
Build a dark, distraction-free storyboard walkthrough tool for a branching sci-fi game or film. It is a local web app that reads a folder of storyboard images plus a JSON file describing sheets, frames, notes and branches. I will supply the images; use labelled placeholders until then.

Layout, 16:9 desktop:
- Near-black background (#101010), no panels or gradients. The current frame sits large and centered, about two thirds of the width.
- Top left: a tiny amber monospaced label "WALK", then two compact dropdowns, "Your route" and "Sheet 01". Top right: "Show notes" and a close X.
- Bottom row: left arrow, "Frame 01" in monospace with "of 84" smaller beneath it, a long scrubber, "+ Note", right arrow.
- The scrubber has a white pill handle, a dark grey track and a warm sand-colored fill behind the handle.

Behavior:
- Dragging the scrubber flips through all 84 frames instantly, like an animatic. Preload neighbours so there is no flash or layout shift. The sheet dropdown updates as the frame crosses into another sheet.
- Arrow keys and on-screen arrows step one frame. The left arrow is dimmed on frame 1.
- At a branching frame, show small outlined choice buttons directly under the image, for example "Pass behind it" and "Step into the light". The forward arrow becomes an up arrow until a choice is made. The choice is stored in "Your route" and decides which frames follow.
- "+ Note" attaches a text note to the current frame; "Show notes" toggles them. Save notes and route locally.

Placeholder story, so the pacing can be tested: a hooded armored figure with two glowing vertical slits for a visor grips a cable in heavy rain; a horned machine with one red eye surfaces from black water beside a broken gun barrel; a huge plated machine cuts through a railing in a shower of orange sparks; a tiny lone figure stands under a colossal concrete wedge beside a thin column of white light. Image direction: desaturated charcoal and umber, painterly concept art, wet metal, rain streaks, with warm light as the only accent.

Keep the interface quiet so the drawings carry everything. Test it by scrubbing quickly from frame 1 to 84 and taking both branches.
~~~
