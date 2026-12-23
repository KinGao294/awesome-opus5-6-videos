# Opus 5.6 video by @kaloyaness

[Original post](https://x.com/kaloyaness/status/2135353746825846844)

- **Author:** [@kaloyaness](https://x.com/kaloyaness)
- **Followers:** 23
- **Posted:** 2026-12-22 20:36 (北京时间)
- **Metrics:** 10 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Termisio interface, Bulgarian text and halftone search animation are from the frames; the post only praises the animations. Stack, timings and accessibility details are inferred.

## 反推 prompt

~~~text
Design and implement the search animation for the "Справочник" (reference) page of Termisio, our web app for road-haulage companies. The page covers tolls, bans and requirements in every EU country, each with an official source. Next.js, React, TypeScript, Tailwind. UI copy in Bulgarian.

Layout: light warm-grey background, slim left sidebar with grouped navigation, page title and subtitle, a wide search field, and on the right a flat map of Europe in soft greys whose edges fade into the page. Countries we operate in are darker grey. Black "Покажи ми промените" button at top right. Clean rounded sans type, thin borders, almost no shadow. Orange is the only accent.

Idle state: placeholder "Търсете или попитайте нещо", three underlined example questions, then "Какво се променя", a dated list of upcoming changes with flag, country, old rate → new rate and the number of affected orders, plus a "Моите държави / Всички" toggle.

When the user clicks "Колко поскъпва толът от януари?":
1. The question fills the field, the examples and list fade up and away, and the map stays put.
2. The field border lights up orange. A halftone glow made of tiny square dots, pale yellow to red-orange, travels around the edge like heat.
3. Status text: "Търся в правилата на 27 държави".
4. The same dot-matrix heat leaves the field and sweeps toward the map as a broad curved wavefront. It bends around the coast of Europe, breaks into two or three drifting crescents, and passes back and forth while the request runs. Dots vary in size and opacity on a fixed grid, driven by noise, so it feels like a scan and not a spinner.
5. When the answer arrives, the wave collapses into the relevant countries. Austria, Lithuania and the Netherlands fill solid orange and get labels, and the map eases into a closer crop.
6. The answer builds from top to bottom: bold two-line summary, short explanation, then a bar row per country with grey for today's rate and an orange extension for the increase from 1 January, and the extra cost per 1000 km in red (+20 €, 118 €, +50 €). Finish with a legend, "Проверено на 22 декември" with source links, two follow-up questions and "Сравни всички държави →".

Draw the dots in one canvas or WebGL layer behind the text, never intercepting clicks. Loop the scan for as long as loading takes, and make it interruptible: clearing the field reverses cleanly to idle. Bars grow in 500 ms with a small stagger, no bounce. Respect reduced motion with a simple fade, and hold 60 fps.
~~~
