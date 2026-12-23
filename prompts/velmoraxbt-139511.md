# Opus 5.6 video by @velmoraxbt

[Original post](https://x.com/velmoraxbt/status/2135315499911139511)

- **Author:** [@velmoraxbt](https://x.com/velmoraxbt)
- **Followers:** 31
- **Posted:** 2026-12-22 18:04 (北京时间)
- **Metrics:** 26 views · 3 likes · 1 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The reference helmet, step labels and both build sequences come from the frames; the 170 balls and the comparison come from the post. This targets the Opus 5.6 sculpt and the video layout around it.

## 反推 prompt

~~~text
Recreate the attached reference image as a 3D model in Blender through Python, and record the build as a step-by-step animation.

Reference: a late medieval knight's armet in polished steel, three-quarter view facing left, with a red and white feather plume.

Build it the way a sculptor works, not as a stack of primitives:
1. Block-in: place about 170 small grey clay balls, one group at a time, to map the skull, pointed visor, cheeks, neck and flared collar. Compare the silhouette with the reference.
2. Fuse: remesh the balls into one continuous lump and smooth it until skull, jaw and neck flow into each other.
3. Form: pull out the beak-like visor, cut the long narrow eye slit with raised lips, define the seam between visor, skull and cheek plate, and stack three or four overlapping flared rings for the gorget.
4. Detail in four passes: raised comb over the crown, rows of small rivets along the brow band and collar, round hinge rosettes at the temples, breathing holes low on the visor, rolled edges, plume socket.
5. Plume: many thin, curved, tapering feather strands rising from the socket and falling backwards, with varied length, twist and spread. Not a cone.
6. Paint: dark blue-grey polished steel with soft scratches and darker recesses, warm gold trim, rivets and hinges, black inside the slit, crimson feathers with a few pale ones.

After each stage, render from the reference angle, put it next to the image, list the largest differences and correct them before continuing.

Video, 16:9 or close to it:
- White header with the model's logo and "Claude Opus 5.6 + Blender". Dark panel below split in two: the fixed reference at left ("ref: armet with plume"), the live build at right, on the same mid-grey background and lighting.
- A small monospace status line at top left states the real step: "block-in: 64/170 balls of clay", "detail: visor, rivets, plume, pass 1/4", "paint: steel, gold trim, red plume", "final sculpt, 360°".
- Balls pop in quickly, the fusion happens in one satisfying melt, details appear pass by pass, color sweeps over the grey clay, then the finished helmet makes a slow full turn.
- If a second model's run is supplied, show it in an identical panel below with the same reference, camera, light and duration, and its own true steps.

Keep the camera fixed until the final turn. Small author handle at bottom right. Save the .blend file and the script.
~~~
