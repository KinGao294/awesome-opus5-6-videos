# Opus 5.6 video by @oiharshit

[Original post](https://x.com/oiharshit/status/2135232713632395650)

- **Author:** [@oiharshit](https://x.com/oiharshit)
- **Followers:** 8,351
- **Posted:** 2026-12-22 12:35 (北京时间)
- **Metrics:** 190 views · 8 likes · 0 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says components like these can be one-shot in code. The interface text is read from the frames. The file has no audio track, and it ends in the same state it starts in, so it was probably designed as a loop. The framework and how the small images were made are guesses.

## 反推 prompt

~~~text
Design and build a board of small mobile interface components that all come alive at the same time, as one 12-second seamless loop. React and CSS or plain HTML, at 60 fps, 4:3. It should look like the work of a very careful product designer.

Layout: a compact bento grid centered on a very light gray background with generous empty space around it. White cards, large soft corners, almost no shadow, small even gaps. One neutral sans-serif, black for main values, mid gray for labels. Color appears only where it means something: green for progress and success, blue for data, red for heat and likes, yellow for stars.

The components:
- Thermostat: a dial of fine red ticks, "Living room", large degrees, minus and plus. Goes from 21° to 23° and later back.
- Food delivery: a ramen bowl, "In the kitchen, 12 min", "On the way, 8 min", "Around the corner, 2 min", "Delivered, 19:42", with a four-part progress bar and a courier row with chat and call buttons.
- Product card: an enamel kettle, $64, with blue, yellow and red swatches. The kettle is recolored when the ring moves to the next swatch, and the plus becomes a check.
- Split the bill: $84.60, faces of friends. One more person joins and the button changes from "Request $28.20 each" to "Request $21.15 each", then "Requested".
- Quiet hours: a switch, "Off" to "Until 07:00".
- Savings: a monthly bar chart. The highlight moves from October to December and the amount rolls with it.
- Upload: percent, file name, megabytes, pause turning into a check at 100%.
- One-time code: four boxes fill with 4 8 1 6, then turn green: "You're in".
- Flight: Lisbon 09:40 to Oslo 14:05, a small plane moving down the line, gate and seat.
- Rating: "How was your stay?", five stars fill one after another, "Thanks, Noa".
- Language card: a lemon with "limone", which flips in 3D to "lemon", with "Again" and "Got it".
- Voice message: play button, waveform filling up, time, avatar.
- Like counter: 1,284 to 1,285 with a heart that pops. Next to it, a 12-second ring timer that runs for the whole loop.

Motion is the point. Digits roll one by one instead of switching. Springs are quick and soft, with very little overshoot. Icons morph into each other. Buttons press down slightly before they change. Start times are staggered, so that something is always happening but never more than two or three big changes at once. No cursor and no hands: the board plays by itself.

Kettle, bowl, lemon and faces share one soft 3D illustration style on clean backgrounds.

Rules: all the math on screen must be right. Nothing changes the size of a card. In the last second everything returns quietly to its first state, so the loop has no visible jump. Drive all animation from a single clock, so that it can be exported frame by frame.
~~~
