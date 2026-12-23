# Opus 5.6 video by @whyankush07

[Original post](https://x.com/whyankush07/status/2135301884743442536)

- **Author:** [@whyankush07](https://x.com/whyankush07)
- **Followers:** 1181
- **Posted:** 2026-12-22 17:10 (北京时间)
- **Metrics:** 146 views · 3 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The floating flower orb, its Listening/Working states and the desktop apps come from the screen recording; the name Skydive and the two managed agents come from the post. The voice commands and internal architecture are inferred.

## 反推 prompt

~~~text
Build "Skydive", a small always-on-top voice companion for Windows that lets me supervise several AI coding agents without switching windows. I use GPT-6.3 Astra in the ChatGPT desktop app and Opus 5.6 in the Claude desktop app, with VS Code open on the project.

The overlay:
- A soft, translucent blue flower-like orb, about 50 px wide, floating near the top center of the screen with a transparent background. Layered petals, a pale center and a faint glow.
- Directly under it, a tiny dark pill with the current state, "Listening" or "Working", and a round stop button.
- It stays above every app, can be dragged, remembers its position and never takes keyboard focus. Clicks outside the orb and pill pass straight through.

Motion: petals breathe slowly when idle, open and react to microphone level while listening, and rotate gently while working. State changes cross-fade in about 200 ms. Respect reduced motion.

Behavior:
- Push-to-talk by a global hotkey, plus an optional hands-free mode. Always show clearly when the microphone is on.
- I can say things like "ask Opus for a one-line description of this repo", "what is Astra doing right now?" or "open index.py in the rag folder".
- Route each request to the named agent. If I name none, use the focused window and tell me which one was chosen.
- Track each agent as idle, working, waiting for approval or finished, and give a short spoken summary when one finishes or needs me.
- Never approve commands, commit, push or delete on my behalf. Read the request aloud and wait for my explicit yes.
- The stop button cancels the current action immediately.

Implementation: Electron or Tauri with TypeScript, a separate adapter for each agent, official interfaces where they exist and UI automation only as a fallback. Keep a local action log and store no audio by default.

Demo to verify: Astra building a fitness app in one window, Opus answering a question about a RAG repository in another, then browsing that repository in VS Code while the orb stays visible and switches states correctly.
~~~
