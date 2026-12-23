# Opus 5.6 video by @ruben_kostard

[Original post](https://x.com/ruben_kostard/status/2135333009872097711)

- **Author:** [@ruben_kostard](https://x.com/ruben_kostard)
- **Followers:** 4332
- **Posted:** 2026-12-22 19:13 (北京时间)
- **Metrics:** 183 views · 7 likes · 2 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The folding stool, its poses, joint values and the ForgeCAD interface come from the frames; the photo-to-CAD workflow comes from the post text. Dimensions and hidden hardware are guesses.

## 反推 prompt

~~~text
I'm attaching several photos of a folding wooden slat stool. Study them until you understand how it is built and how it folds, then model it in ForgeCAD as a real assembly with working joints, not as a static shape.

Before modelling, write down what you see: which slats belong to which half of the seat, which legs form the outer frame and which the inner frame, where each pivot is, and what has to slide past what when it folds. If two photos seem to disagree, resolve it before you draw anything.

Parts:
- a seat of parallel, evenly gapped wooden slats, split into two interleaved groups: an outer seat and an inner seat, each carried on its own rails under the slats
- two pairs of straight legs crossing in an X when seen from the side, an outer frame and a slightly narrower inner frame nested inside it
- flat stretcher boards joining each leg pair low down
- a turned, ribbed wooden handle/spindle between the rails under the seat
- visible round pins and screw heads at every pivot and slat fixing
Slats have softly eased edges and real thickness. Warm mid-brown wood, with one slat in a redder tone so the orientation is easy to follow. Leg feet are cut at an angle so they sit flat on the floor when the stool is open.

Joints, all in degrees:
- Legs: the driving joint
- Inner legs: follows Legs with the opposite sign
- Seat: the driving joint for the seat halves
- Inner seat: follows Seat with the opposite sign
Give each a slider with sensible limits.

Named poses: "Open", "Legs half closed", "Legs closed, seat flat", "Folded". Add one animation clip that runs from open to folded, and keep the explode slider working so the parts separate cleanly.

Check the result: no slat, rail or leg may intersect another in any pose or halfway between poses; pivot holes must line up on both parts; the folded stool should be a compact flat bundle. Render each pose from the same angles as my photos, compare them side by side, and fix the differences before you say it is done.
~~~
