# Opus 5.6 video by @faizanless

[Original post](https://x.com/faizanless/status/2135338769066975441)

- **Author:** [@faizanless](https://x.com/faizanless)
- **Followers:** 54
- **Posted:** 2026-12-22 19:36 (北京时间)
- **Metrics:** 8 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Every widget, label and state described is readable in the frames, and the post states 16 components made in one shot without Figma. The order of interactions and spring behavior are inferred.

## 反推 prompt

~~~text
Design and build a dark-mode UI component set as one interactive bento board: 16 small widgets for an imaginary home-and-life app. Single HTML file, no design files, no stock images; objects such as the lamp, moon, drink and city are made in code. Then record an automatic demo loop of the board being used.

System: near-black violet background, charcoal cards with 1px low-contrast borders, large soft radii, tight even gutters, faint inner highlights. Clean geometric sans with white primary and grey secondary text. Lavender is the main accent; use mint for success, aqua for water, hot pink for food and warm peach for lamp light. Prices in euros.

Components:
1. Net worth: €24,180, green delta, smooth line chart with a dotted baseline, 1M / 6M / 1Y switch that morphs the curve.
2. Reading lamp: glossy 3D mushroom lamp with a brightness slider. On, it glows pink-peach and tints neighboring cards; at zero it turns matte violet and reads "Off".
3. Ride home: isometric night city with a lit route and tiny car, "Arrives in 4 min" changing to "Here".
4. Night market: slide-to-pay €23.50, filling into a green "Paid".
5. Front door: hold to unlock with a progress ring; Locked / Hold on / Unlocked.
6. Quick toggles: Wi-Fi, Bluetooth, do not disturb, flashlight.
7. Stacked notifications that push in from behind.
8. Taro milk tea: a 3D cup with pearls; Small / Medium / Large changes the cup size and price.
9. Music player: spinning vinyl, moving tonearm, "Half past violet" by Odd Lantern.
10. Moon phase: detailed 3D moon with a date ruler to scrub from waxing crescent to full.
11. Water tracker: animated liquid level, + adds 0.2 L with a falling drop, goal of 2 litres.
12. January calendar: drag to select a date range, with a live "5 nights" badge.
13. Wake up: two-wheel time picker and an alarm button that turns green when set.
14. Chat: bubbles, typing state and a heart reaction.
15. Ask your home: prompt field that answers "Lights out, door locked." and actually changes the lamp and lock.
16. Quick ask: two 3D keycaps, ⌘ and K, that press down.

The widgets must share state: unlocking the door posts a notification, paying does too, the lamp's glow affects the whole board.

Motion: physical springs, numbers that roll, no linear easing, 60 fps. Demo: fixed straight-on camera, board centered with generous margins, one or two interactions at a time spread across the grid, moving from evening-on to lights-out and looping back to the opening state.
~~~
