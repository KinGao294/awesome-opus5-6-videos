# Opus 5.6 video by @shadcnlabs

[Original post](https://x.com/shadcnlabs/status/2135253443854189036)

- **Author:** [@shadcnlabs](https://x.com/shadcnlabs)
- **Followers:** 6,466
- **Posted:** 2026-12-22 13:57 (北京时间)
- **Metrics:** 217 views · 8 likes · 0 reposts · 8 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The logo, curved line field, phone page, blue SNAPCN.DEV frame and wordmark reveal are read from the frames. The post only says it took a couple of prompts, so the component demos in the middle and the sound are guesses.

## 反推 prompt

~~~text
Make a 20-second launch video for snapcn.dev in Remotion, 1920×1080, 60 fps. snapcn is a set of copy-paste Remotion components for product demo videos, installed the shadcn way. The film should show the quality of the components by using them.

Brand: the logo is a blocky video camera made from one thick C-shaped square and a triangle lens. Colors are near-black #08090A, warm off-white #FAF9F7 and one electric blue #2468FA. Type is a clean neo-grotesque, medium weight and tight, plus an extra heavy cut for the big moment. No gradients, no glow, no stock icons.

Scenes:
1. Black. Thin white horizontal lines fill the screen and bend as if stretched over a large sphere. They move in a slow wave, then pull toward the centre and the white logo snaps out of them. The lines pass behind the logo, never across it at the end.
2. Hard cut to off-white. A realistic phone with a thin metal frame rises on the right, status bar at 9:41. On it is the real landing page: snapcn.dev and a menu icon, the logo in a rounded tile next to "snapcn", the headline "Product demo videos, in React." and the text "Copy-paste Remotion components for the shots a software demo is made of". The page scrolls once with natural inertia. On the empty left side, short lines of type appear one at a time.
3. Fast run of four components, about a second each: cursor click with zoom, typing terminal with an install command, browser window tilting into place, code block turning into its rendered result. Each starts from the end position of the one before.
4. Blue. SNAPCN.DEV in huge heavy dark navy letters, wider than the frame, in rows at the top and bottom that slide in opposite directions. The white logo is still in the exact centre.
5. Black. The logo moves a little to the left while the word "snapcn" is revealed from behind it, letter by letter through a straight mask. Hold for two seconds.

The logo stays the same size and in the same place in scenes 1, 4 and 5, so the cuts feel locked. Spring motion with little overshoot, motion blur only on fast moves, cuts on the beat. Minimal electronic track with clicks for each interaction.

Build each scene as its own composition with typed props, keep timings in one file, and check stills at every cut for clipped text and jumps. Render the final MP4.
~~~
