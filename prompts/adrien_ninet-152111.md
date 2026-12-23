# Opus 5.6 video by @adrien_ninet

[Original post](https://x.com/adrien_ninet/status/2135283833784152111)

- **Author:** [@adrien_ninet](https://x.com/adrien_ninet)
- **Followers:** 1358
- **Posted:** 2026-12-22 15:58 (北京时间)
- **Metrics:** 544 views · 1 likes · 0 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The brick lemon, clay lemon tunnel, 2D-to-3D character and chat section come from the frames; the scroll ideas, 40 styles and the Limora MCP come from the post. The author says they shared their own full prompt in a reply; this is an independent reconstruction, not that text.

## 反推 prompt

~~~text
Design and build a scroll-driven landing page for Limora, a tool that generates artwork in a consistent style. The whole page is about one subject: a lemon. Use the Limora MCP to create every piece of art, and write all layout and animation code yourself. Desktop first, but it must work on phones.

Art direction: loud, playful and graphic. Full-bleed flat color sections: lemon yellow, sky blue, bubblegum pink, leaf green, with cream, dark plum text and vivid violet buttons. Tight grotesque sans for headings, one ultra-heavy rounded slab for giant words. No gradients, glass cards or generic SaaS sections.

Sections, all pinned and scrubbed by scroll:
1. Hero: a floating lemon in front of a giant word naming its style, with a prompt bar below: "A lemon, floating", a style chip and a Generate button. As you scroll or press Generate, the lemon, the word and the background change together. Example: a lemon of toy bricks, the word BRICKS in white, sky blue background, small corner copy "Same lemon. Same prompt." and "No instructions." The word sits partly behind the lemon.
2. Forty lemons in forty styles fly in from all sides and snap together into one giant lemon mosaic.
3. Fly inside: zoom through the cut face of the lemon, past the segments, into nested worlds. A plasticine sea with yellow waves, a purple sailboat, pink paper boats and clay clouds; through its center a turquoise coral town; through that, another lemon. An infinite zoom with one continuous path and no visible seams. A small label names each world.
4. Meet the character: a flat ink drawing of a lemon mascot lies on a white sheet. As you scroll it peels off the paper, stands up and becomes a 3D character with a leaf stem, black hand-drawn contour lines, big smile and pink sneakers, turning to look at you.
5. A lemon explodes frame by frame under scroll control, with juice, seeds and peel, and goes back together in reverse.
6. "Already in a chat? Make it there." Pink section with a chat mockup, tabs for ChatGPT and Claude. The user asks for a header image for a summer menu in their Pip style, the lemon on a pink swim ring appears, then "Now the same thing as an icon." Button: "Connect Limora".
7. A short closing call to action and footer.

Engineering: pre-render image sequences and draw them to canvas, preload in order of need, smooth the scroll value, animate transforms only. Everything is reversible and never hijacks scroll speed. Real text in HTML, keyboard focus, reduced-motion fallback with still images. Keep the character identical across all generated art. Test at 390, 1024 and 1440 px and fix any overlap or stutter.
~~~
