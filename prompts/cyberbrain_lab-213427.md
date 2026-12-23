# Opus 5.6 video by @CyberBrain_Lab

[Original post](https://x.com/CyberBrain_Lab/status/2135303984739213427)

- **Author:** [@CyberBrain_Lab](https://x.com/CyberBrain_Lab)
- **Followers:** 2
- **Posted:** 2026-12-22 17:18 (北京时间)
- **Metrics:** 15 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface, counters, input text and streamed story come from the frames; Opus 5.6 at medium effort and the OBS screen capture come from the post. The backend wiring through Claude Code is inferred from the on-screen labels.

## 反推 prompt

~~~text
Build a small local web app that shows how fast Claude Opus 5.6 responds, designed to be screen-recorded with OBS. It must measure real streaming output. No simulated typing, no faked numbers.

Backend: a tiny local server that sends my message to Claude Code in streaming mode with model claude-opus-5-6 at medium effort, and forwards each text chunk to the page as soon as it arrives. Keep the process warm so startup time does not distort the result. Support cancelling.

Layout, 16:9, one screen, no page scroll:
- Top bar, very pale pink with a dotted pink line under it. At left a huge magenta timer with one decimal and a small 秒. Next to it, in dark plum, three stats with tiny labels underneath: 文字数 (characters so far), 文字/秒 (characters per second), 開始までの秒数 (seconds until the first character). Show "–" before there is data. At right a magenta status, 待機中, 生成中… or 完了, with the model name below it.
- Middle: one large white card with rounded corners and a thin pink border on a light pink background. Output streams here in a playful, bold rounded Japanese font, dark plum, generous line spacing. Show the raw text, including Markdown marks.
- Bottom: a wide rounded white input field and a solid magenta button that reads 生成開始 when idle and 中止 while running.

Idle state: the card shows "瞬き禁止" (no blinking) in giant magenta letters, filling most of the width.

Behaviour:
- Enter or the button starts a run. The large text disappears at once, the timer starts on send, and the first-character time locks the moment text arrives.
- Characters per second is calculated from the first character on, not from the send time.
- The card follows the newest line automatically, without jumps or flicker, even at more than 100 characters per second.
- The timer runs smoothly on animation frames, independent of the chunks. Digits use tabular figures so nothing shifts sideways.
- On finish, freeze all values. On error, show a clear message in Japanese.
- Handle Japanese IME correctly: confirming a conversion with Enter must not send the message.

Demo to record: the idle screen, type "なろう系の小説を書いてみて", send, and let a comic web novel stream for about 20 seconds in one unedited take with a fixed view. Apart from the running text and numbers there is no decorative animation; the speed itself is the show.
~~~
