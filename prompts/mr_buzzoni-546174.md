# Opus 5.6 video by @Mr_Buzzoni

[Original post](https://x.com/Mr_Buzzoni/status/2135312137136546174)

- **Author:** [@Mr_Buzzoni](https://x.com/Mr_Buzzoni)
- **Followers:** 30895
- **Posted:** 2026-12-22 17:51 (北京时间)
- **Metrics:** 984 views · 19 likes · 0 reposts · 14 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Layout, wording and states are read directly from the frames, and the setup steps also appear in the post. Loop length and easing are estimated.

## 反推 prompt

~~~text
Make a looping animated infographic, 4:5 portrait, about 20 seconds, showing how Hermes Agent connects to an Obsidian vault and work apps through MCP servers. One fixed dashboard on screen the whole time; only the states inside it change. Build in HTML/CSS and canvas or WebGL, then render to MP4.

Style: amber monochrome terminal. Near-black brown background, thin orange borders, glowing orange fills for active states, white for key text, monospace bold everywhere. Faint scanlines, light bloom.

Layout, top to bottom:
- Header: small orange line-art portrait icon, title "Connect your second brain to Hermes Agent with MCP servers" with "second brain" and "Hermes Agent" in orange, and a badge at right with a coral starburst and "Claude Opus 5.6"
- Ticker labelled HOW IT WORKS: "you ask in plain words > one command per server > tools load on demand > every answer lands in your note"
- Left panel YOU ASK with an "01 / 05" counter, a typed question, and three chained chips: tool_search > tool_describe > tool_call
- Right panel TERMINAL, "one per server", listing five "hermes mcp add" commands for vault, ateve, notion, linear and n8n
- Large center stage: on the left, a tilted holographic stack of pages titled "Agent stack.md" above a glowing projector base labelled "your note in Obsidian". On the right, a slowly rotating wireframe sphere of nodes and lines with a bright core and starburst, labelled "Hermes Agent". Five app icons orbit it. Golden particles stream from the sphere to the note
- BEFORE -> AFTER checklist: "notes sit in folders -> found by one question", "facts get old -> checked on the live web", "copy and paste docs -> the page is in the note", "tasks typed by hand -> the plan becomes issues", "start flows yourself -> the agent runs them"
- MCP TOOLS IN CONTEXT: a giant 3, the three tool names, a grid of dim squares, "the rest load on demand"
- Five step cards: 01 Vault, 02 Live web, 03 Team docs, 04 Tasks, 05 Workflows, each with a status and progress bar

Run five cycles of about 4 seconds, one per step. In each cycle, in this order: the question types in; the matching terminal line highlights; the three chips light one after another; a white beam goes from the core to the right app icon, which gets a ring and a "calling Notion" style tag; particles flow to the note; the matching section of the note fills in; a "saved" tag appears; the old habit is struck through while its replacement resolves from scrambled characters and gets a tick; the step card goes from next to running to done.

Questions: "What do my notes say about agent loops?", a web fact check, "Add the brief from our team page", "Turn this plan into tasks", "Run my weekly digest from this note".

All panels must describe the same step at the same moment. No text may overflow its box. The loop should restart cleanly by clearing each row only when its turn comes.
~~~
