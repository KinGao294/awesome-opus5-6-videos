# Opus 5.6 video by @elessarxi

[Original post](https://x.com/elessarxi/status/2135308953512731082)

- **Author:** [@elessarxi](https://x.com/elessarxi)
- **Followers:** 1141
- **Posted:** 2026-12-22 17:38 (北京时间)
- **Metrics:** 848 views · 30 likes · 0 reposts · 24 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The layout, stages, labels and timeline come from the frames; the repo list, categories and star counts come from the post and the final grid. The render method and total duration are inferred, partly from the on-screen frame ruler.

## 反推 prompt

~~~text
Create a square-to-portrait motion graphic (about 4:5, under 20 seconds) titled "Opus Anime Studio". It presents 20 free GitHub repos as one anime production pipeline driven by Claude Code. Build it in HTML and render it with HyperFrames or Remotion. Use the demo images and clips from each repo's own README, which I will place in /assets, and credit each repo on screen.

Style: an editing app crossed with a manga page. Warm off-white rounded card with a faint grid, black heavy grotesque headlines, hot pink (#FF4F87) as the accent, monospaced small labels. Media panels are slanted manga frames with thick black borders and pink square selection handles.

Fixed elements:
- top bar: file name "episode_01.anime", steps Draw, Layers, Rig, Act, Shots, Finish with the active one highlighted, and a black status pill ("4 SHOTS", "Running", "Copied ✓")
- title "Opus Anime Studio" with "Anime" in pink, line "Claude Opus 5.6 · Claude Code · drawing, layers, rigs, acting, 4K", a black "5.6 OPUS" badge and a logo tile
- segmented pink progress bar
- bottom timeline with frame numbers, one block per section and a black playhead that moves with the actual frame; "★372K, 20 REPOS" on the left, "$0 STACK COST" on the right
- footer note on sources, date and curator

Scenes:
1. "4 Anime Shots Live at Once": a four-panel manga page, all panels moving: a talking character (Open-LLM-VTuber), one drawing split into up to 23 layers (See-through), webcam to anime face (Kalidokit), blurry frame to clean 4K (Video2X). A speech bubble pops: "4 repos. 1 prompt." and a pink blossom spins at the panel corner.
2. Six stage scenes, "Layer 1" to "Layer 6". A large slanted demo panel shows input and result; a right column lists the six stages, with status changing from QUEUED to LIVE to DONE. Below, a black terminal styled as a speech bubble types a matching request, e.g. claude "split hero.png into layers with See-through, fill in what is hidden and save a PSD", then a pink check with the result. Stage tools: AniDoc; See-through; Mesh Avatar + LangCore; Kalidokit + EasyVtuber; AniSora + FramePack; Video2X + HyperFrames.
3. "The Full 20-Repo Anime Stack": a 4 by 5 grid of thumbnails with name, category and star count, cascading in. Closing black bar: "Start with 3: Claude Animation Base · See-through · HyperFrames" and "COPY → CLAUDE CODE".

Motion: snappy panel slides along their slanted edges, small overshoot, typing at a readable speed, the playhead linking everything. Fetch star counts at build time and make sure the total equals the sum. Keep small text legible on a phone.
~~~
