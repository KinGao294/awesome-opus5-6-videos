# Opus 5.6 video by @ilkerates_tr

[Original post](https://x.com/ilkerates_tr/status/2135299959284994430)

- **Author:** [@ilkerates_tr](https://x.com/ilkerates_tr)
- **Followers:** 558
- **Posted:** 2026-12-22 17:02 (北京时间)
- **Metrics:** 49 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The layout, Turkish copy, figures, repo ranking and 57.5-second length come from the frames, and the post repeats the main argument and star counts. The figures are the video's own and were not checked; animation details between frames are inferred.

## 反推 prompt

~~~text
Create a 57.5-second vertical 4:5 explainer in Turkish for the series "AI Radar", answering one question: did Opus 5.6 kill Blender? The answer: no, it ended the manual vertex clicking. Build it in HTML/CSS/JS with a deterministic timeline and render to video.

Design: developer-tool aesthetic inspired by GitHub dark mode. Near-black blue background with faint green and blue glows, thin grey card borders, rounded corners. Clean white sans for headlines, monospace for labels, commands and numbers. Blue, green, orange, purple and amber are functional accents.

Always visible: a header pill with the Claude and Blender icons and "AI RADAR · OPUS 5.6 + MCP", a green date pill "22 ARA 2026", and a footer with "@ilkerates_tr · CANLI GITHUB API VERİSİ", the elapsed time out of 57.5s and a gradient progress bar.

Scenes:
1. Hook (0-14s): tag "$ git status --3d-industry". Headline "Opus 5.6 Blender'ı gerçekten öldürdü mü?" A red line strikes out "öldürdü mü?" and a tilted green stamp lands: "HAYIR." Below, Claude and Blender cards joined by an animated dashed "MCP KÖPRÜ" line. A terminal types a check that ends in "Elle 400 vertex tıklama → DEPRECATED". A last card summarizes the viral X list with its thumbnail and stats.
2. Mechanism (14-28s): "Claude kendi 3D render'ını görüyor". A green scan line passes over a returned image beside a rotating wireframe gear marked "TARANIYOR · HATALAR BULUNDU". A four-step loop lights up in order: 01 PROMPT, 02 3D RENDER, 03 GÖRSEL OKUMA, 04 OTO DÜZELTME. A git diff window types the light and geometry fix, and the gear turns from amber to green.
3. Data (28-45s): the counter runs up to "229.111 ★", subtitle "12 başlık altında 13 gerçek açık kaynak repo". Ranked horizontal bars grow one at a time with icon, repo name, category tag and stars: mcp-for-blender 40.588, FreeCAD 36.786, sculta 35.489, genesis 30.502, solidcraft 22.513, mujoco 19.151, OrcaSlicer 17.001. A highlight moves down the list while matching repo cards change below.
4. Conclusion (45-57.5s): "Programlar ölmedi. Hamallık bitti." Two stat cards, "229.111★" and "$0", a row of tool logos, then the question "İlk hangi parçayı Claude'a tasarlardın?" and the handle.

Fetch repository names and star counts from the GitHub API at build time, save them with a timestamp, scale all bars from the same zero baseline and make sure the total agrees with the listed data. If a number cannot be verified, leave it out.

Motion: quick 200-400 ms card entrances with small vertical movement, typed commands with a blinking cursor, counting numbers, subtle glow pulses. Something changes every two seconds, but reading time comes first. No overlapping or clipped text, correct Turkish characters, light keyboard and tick sounds under a quiet electronic track.
~~~
