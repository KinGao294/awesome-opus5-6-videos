# Opus 5.6 video by @MindblownAiOfcl

[Original post](https://x.com/MindblownAiOfcl/status/2135296950539018267)

- **Author:** [@MindblownAiOfcl](https://x.com/MindblownAiOfcl)
- **Followers:** 12
- **Posted:** 2026-12-22 16:50 (北京时间)
- **Metrics:** 35 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Cutroom, its faceless-content purpose and the 'editing team' idea come from the post; the layout, tabs, presenter preview and timeline come from phone footage of a monitor. The agent roles, export pipeline and Remotion architecture are inferred, partly from Remotion code visible on the second screen.

## 反推 prompt

~~~text
Turn my lightweight AI video editor, Cutroom, into a full editing workspace for vertical short-form video, run by a team of agents. Use React, TypeScript and Remotion, so preview and export share the same composition.

Layout, dark theme with near-black panels, violet accent and teal playhead:
- Top bar: project name, workflow tabs "1 Assets", "2 Compose", "3 Review", "4 Virality", an Easy / Advanced / Free layout switch, 9:16 and 16:9 toggles, Audio mixer, Export scene and a primary Export button.
- Left: asset bin with thumbnails, dates and an Import button, plus an animation panel. A narrow vertical tool rail sits beside the canvas.
- Centre: large 9:16 preview with undo, redo, view options, preview quality, zoom and a Platform guide overlay showing safe areas.
- Bottom: a dense multi-track timeline with a ruler, a filmstrip row of thumbnails, a render-status line in green and red, and many short amber clips for captions, graphics and effects. Clips can be dragged, trimmed, snapped and keyframed. An "Ask the agent" field sits just above it.

Agents: a director that plans the cut, and specialists for captions, motion graphics, B-roll, sound and review. They work in parallel and every action becomes ordinary editable clips on the timeline, never a flattened video. Show who is working on what, and make each agent's changes undoable as one step.

Demo project: a 57-second talking-head short using the presenter clip I supply (black T-shirt, purple and blue room). Demonstrate:
- word-timed captions at chest height, white with the key word in magenta, such as "Need a voice?"
- oversized headline type placed behind the presenter's head using a subject mask, solid white with an outlined magenta echo
- small coloured chat bubbles popping in on both sides on "all working"
- a cyan glow outline around the presenter
- a picture card with a neon cyan frame holding an archive photo above the presenter

Playback must stay smooth with dozens of layers: cache rendered ranges, virtualise the timeline and keep scrubbing frame accurate. Test one complete project from import to exported MP4 before you finish.
~~~
