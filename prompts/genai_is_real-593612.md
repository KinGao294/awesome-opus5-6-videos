# Opus 5.6 video by @GenAI_is_real

[Original post](https://x.com/GenAI_is_real/status/2135299179962593612)

- **Author:** [@GenAI_is_real](https://x.com/GenAI_is_real)
- **Followers:** 22009
- **Posted:** 2026-12-22 16:59 (北京时间)
- **Metrics:** 756 views · 10 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface and gameplay come from the frames; architecture, latency and model roles come from the post. According to the post, Opus 5.6 only drives the autonomous Minesweeper mode, while Fable 5.2 plays Plants vs. Zombies, so this prompt describes the overall system and demo.

## 反推 prompt

~~~text
Build a real-time voice computer-use agent called SGLive, and record an unedited demo of it playing two games. I speak naturally; it listens, looks at the screen and acts with the mouse. It may only use screenshots and simulated mouse events, never a game's internal API or page DOM.

Architecture: a cascade of independent stages, each behind an OpenAI-compatible endpoint so any model can be swapped by config.
- Speech recognition: streaming, with endpoint detection that lets me interrupt at any time.
- Router: a fast model that decides whether an utterance is a direct command, a change to the current task, an interruption, a resume or small talk. Very short commands skip the router. Routing and screen capture run in parallel.
- Executor: a vision model that receives the screenshot, the task and memory and returns clicks. Support a command mode and an autonomous mode, with a different model for each.
- Click accuracy: detect controls and grid cells and snap the click to the nearest valid center.
- Session memory: keep recent turns in full, fold older ones into a summary, and store interrupted tasks so "继续刚才的任务" resumes the right plan.
- Self-corrections: "bottom right, no, bottom left" must produce only the bottom-left click.

Demo 1, tower-defense lawn game, night level 2-8. Commands such as "第一列种满阳光菇，第四列种满小喷菇" are expanded into a sequence of card and tile clicks, collecting sun and waiting for cooldowns. New orders can break in during a wave, then the old plan continues.

Demo 2, browser Minesweeper, Easy. First, single spoken commands with fast response. Then autonomous mode on "你自己完成这局游戏": read the numbers, deduce safe cells, click, look again, and finish without help.

Demo screen: dark navy background, game on the left. On the right, a panel titled "SGLive" with a running recording timer, the subtitle "voice computer use", a live 会话记忆 SessionMemory log in small monospace (user lines in yellow, clicks with coordinates in white, completions in green, interruptions in red) and a 模型动作 Model actions list with latency per step. My spoken command appears at the bottom as a large Chinese subtitle with a smaller English translation. For Minesweeper use a left card with 自主模式 / Autonomous mode, the model name, the ASR name and "实时录制，未加速 / Real time, no speed-up", plus a blue "思考 / 操作中 Acting" status at the top right.

Log the latency of every stage, stop immediately on "停", and verify each action against the next screenshot, retrying if the board did not change. Record in real time without cuts or acceleration.
~~~
