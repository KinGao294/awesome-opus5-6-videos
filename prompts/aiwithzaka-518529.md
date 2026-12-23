# Opus 5.6 video by @aiwithzaka

[Original post](https://x.com/aiwithzaka/status/2135295702062518529)

- **Author:** [@aiwithzaka](https://x.com/aiwithzaka)
- **Followers:** 222
- **Posted:** 2026-12-22 16:45 (北京时间)
- **Metrics:** 1 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Interface text, menu and highlights come from the frames; the smart-glasses idea comes from the post. The overlay appears to be added to point-of-view restaurant footage as a concept demo, and the tracking method is assumed.

## 反推 prompt

~~~text
Turn my first-person video from a Japanese curry restaurant into a concept demo of smart glasses with Claude Opus 5.6 inside. I sit at the counter, pick up the menu and hold it in front of me. Add a believable AR interface that translates the menu in place and then helps me order. Vertical format close to 3:4, 20 to 25 seconds. Keep the real footage untouched underneath.

HUD style: dark translucent rounded panels, thin mint-green borders, clean white sans-serif, one accent color (#4ADE80). Fixed to the view, never covering the menu.
- Top left: status panel with an "A" icon, "Translator OFF / Japanese to English" and a toggle.
- Top right: pill with a green dot, "Opus 5.6".
- Under the status panel: voice line with moving green sound bars; my words type out as I speak.

Sequence:
1. Looking across the counter with water jugs, sauces and menu stands. Translator is off. Voice line: "Translate the menu".
2. The menu comes up. The toggle flips to green, status changes to "Translating the page" with a thin progress line. Green corner brackets snap to the edges of the page and stay attached.
3. A soft light band sweeps from top to bottom. Behind it, Japanese becomes English in the same place, with matching type weight, color, size and background: "HOW TO ORDER your curry", "Pick a sauce", "Pick a rice size", "How spicy?", "Pick sauce amount", "Pick extra toppings", plus the small labels. Photos and prices stay as they are. It should look printed, not pasted.
4. Voice line: "Something with chicken, kinda spicy, under ¥1,500".
5. The page dims slightly. Green boxes light up one after another on the menu: chicken cutlet curry, 300 g rice, spice 1, half cheese. Each one adds a checked line to an order card at top left: Chicken cutlet curry ¥1,042; Rice, 300 g included; Spice 1, hot +¥25; Cheese, half +¥132. Total with tax ¥1,199 in green. Hold.

Technique: track the four page corners in every frame, compute a homography, warp the overlay with it, and match blur, grain, lighting and glare. My fingers must stay in front of the overlay. Zero sliding or jitter. Translate from the actual menu, and check that the items add up to the total. Animations are quick and quiet, 200 to 300 ms. End card or caption should say this is a concept.
~~~
