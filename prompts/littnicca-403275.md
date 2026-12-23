# Opus 5.6 video by @littnicca

[Original post](https://x.com/littnicca/status/2135335730507403275)

- **Author:** [@littnicca](https://x.com/littnicca)
- **Followers:** 350
- **Posted:** 2026-12-22 19:24 (北京时间)
- **Metrics:** 11 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Capturoll name, checkout page, code window and dark stage come from the frames; the one-shot claim comes from the post. The end line is cut off on "Give your agent", so its completion and the product description are guesses.

## 反推 prompt

~~~text
Create a 20-second launch film for Capturoll, a tool that lets a coding agent record its own screen demos. Make it in HTML and code only, rendered to 16:9 at 60 fps. No stock footage and no slideshow of fades.

Visual language: a near-black stage with a faint radial glow and subtle grain. Real interface panels are the only objects, floating in 3D perspective. Warm off-white web page, charcoal code window, one brick-red accent, white grotesk display type with tight tracking. Restrained and expensive looking.

Sequence:
1. Darkness. A bright white page whips in from the left edge, tilted in perspective, with real multi-sample motion blur on its leading edge.
2. The camera catches up with it: a small shop checkout. Product rows on the left; on the right an "Order summary" card with coupon field and black Apply button, Subtotal, Shipping: Free, Discount: None, a large "$60.00" total and a brick-red pay button. A black recording pill at the top right shows a red dot and a running timer, 0:04.
3. A white-outlined arrow cursor travels to the coupon field, types a code and clicks Apply. The discount does not land and the total stays wrong. Camera pushes toward the number.
4. The page swings away and its momentum carries in a dark code editor, tilted the other way, with a file tab for the checkout total. Large monospace text types on:
   export function total(cart, coupon) {
     const sum = subtotal(cart)
     return sum - coupon.value
   }
   A red error strip glows along the bottom, then the fix is typed and it clears.
5. Swing back to the checkout for the corrected total: the proof has been recorded.
6. Hard settle to black. A white hexagonal logo with a play-shaped cut assembles beside the wordmark "Capturoll". Beneath it, the line "Give your agent a camera." rises word by word from behind a clipping mask.

Motion: fast attack, long soft settle, slight overshoot on panels only. Every move hands its direction to the next. Text must be crisp whenever the camera rests. Sound: whooshes matched to panel speed, dry key clicks, a record beep, one low hit on the logo.

Sample frames across each transition and fix any illegible hold, empty beat or abrupt stop.
~~~
