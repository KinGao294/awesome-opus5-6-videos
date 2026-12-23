# Opus 5.6 video by @graywhale_cn

[Original post](https://x.com/graywhale_cn/status/2135271268803104850)

- **Author:** [@graywhale_cn](https://x.com/graywhale_cn)
- **Followers:** 3221
- **Posted:** 2026-12-22 15:08 (北京时间)
- **Metrics:** 294 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The three phone panels and their labels come from the frames; the post says the same prompt was used for all and that the result is pure code. This is reconstructed from the structure the panels share, with visual specifics taken from the Opus 5.6 one.

## 反推 prompt

~~~text
Build an interactive mobile onboarding screen in code, shown inside a realistic iPhone frame on a white page. It has two states linked by a swipe, and the whole thing should feel physical and tactile. The brand is "opus" and the theme is looking closely at nature.

State 1, entry:
- Very pale mint-white background with the wordmark "opus" in a refined black serif at the center.
- At the bottom, rising like a planet's horizon, a huge sphere covered in iridescent green beetle shell: tiny dimples, gold and emerald sheen, highlights that move with the pointer or device tilt.
- Over it a clear glass lens with real refraction, bright rim, slight chromatic fringe and magnification of the shell beneath.
- Small text on the sphere: "Swipe up to focus".

Transition: dragging upward is directly tied to the finger. The lens lifts and grows, the wordmark blurs and dissolves as if going out of focus, and green light bleeds in from the screen edges. Releasing past the threshold completes the move with a spring; releasing early returns it.

State 2, discovery:
- The lens shrinks into a small round glass button with a plus sign at the upper middle.
- Specimen cut-outs burst out of it and float with light physics: a green jewel beetle, ladybug, red flower, clover, leaves, mushroom, moth, shell, magnifying glass, glass cloche, and little handwritten speech bubbles. Each has a sticker-like edge and soft shadow. They tumble, bump into each other, get pulled back into the button and burst out again in new combinations.
- Centered copy in a clean sans: "See the ~~surface~~ finer detail", with a hand-drawn strike through "surface". The third line rotates: "down to every dimple", "one specimen at a time".
- The shell horizon stays at the bottom with a dark pill button, "Look closer".

Interaction: items can be flicked, tapping the plus triggers another burst, swiping down returns to the entry. Draw all objects in code with shaders, canvas or SVG rather than external images. Every movement uses springs and inertia, with no linear easing. Hold 60 fps on a phone, respect the Dynamic Island and safe areas, and let the demo auto-play through both states and loop when nobody touches it.
~~~
