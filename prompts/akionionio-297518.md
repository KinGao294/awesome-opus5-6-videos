# Opus 5.6 video by @akionionio

[Original post](https://x.com/akionionio/status/2135316348163297518)

- **Author:** [@akionionio](https://x.com/akionionio)
- **Followers:** 3295
- **Posted:** 2026-12-22 18:07 (北京时间)
- **Metrics:** 106 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. All dimensions, checks and slide text come from the frames; the post explains that one hand-drawn-style demo sketch went in and that a STEP file and design warning came out. The request wording is inferred, and the video is an explainer built around that result.

## 反推 prompt

~~~text
Attached is one hand-drawn-style sketch of a temporary cable support bracket for φ48.6 mm scaffold pipe. Turn it into a manufacturable 3D model, and check the design before I send it out for fabrication.

MODEL
Read all dimensions from the sketch and build at real scale in millimetres with CadQuery:
- SS400 steel plate, 6 mm thick
- L-shaped bracket, overall 180 (projection) x 100 (width) x 120 (height)
- back plate with four φ12 through holes for U-bolts, 64 mm horizontal and 60 mm vertical pitch
- horizontal shelf with two 12 x 30 mm slots for cable ties
- a small upturned lip at the front edge
- one triangular gusset in the centre
Export one valid solid as cable_bracket_48.6.step.

VERIFY
Reload the STEP and report: solid count, validity, bounding box against the sketch, hole and slot sizes, volume and estimated mass.

REVIEW
Do not silently correct the sketch. Look up commercially available U-bolts for this pipe size and compare their pitch and thread diameter with my holes. Tell me clearly if standard parts may not fit, by how many millimetres per side, and what pitch would work. Also list anything ambiguous, such as pipe direction differing between views or where the 180 mm projection is measured from. Cite the source for any catalogue dimension.

Then make a short 16:9 Japanese explainer video of the result:
1. Sketch on the left, finished 3D bracket on the right, headline "Uボルト穴 64 mm / 市販Uボルト 60 mm" and a red warning strip.
2. The review text beside three numbered check points.
3. The STEP open in FreeCAD with a column of measured values, including 0.00 mm size error.
4. Cross-section of a hole with the U-bolt offset 2 mm, the overlap in red, the interference volume, and the same check at 60 mm pitch showing zero.
Dark navy panels, white Japanese gothic text, cyan for facts, amber for cautions, red for interference. One full-width conclusion sentence at the bottom of each slide, a segmented progress bar, simple cuts. Every number on screen must come from the actual model.
~~~
