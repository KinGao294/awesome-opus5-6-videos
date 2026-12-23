# Opus 5.6 video by @nayu_pkpk

[Original post](https://x.com/nayu_pkpk/status/2135314187433979904)

- **Author:** [@nayu_pkpk](https://x.com/nayu_pkpk)
- **Followers:** 213
- **Posted:** 2026-12-22 17:59 (北京时间)
- **Metrics:** 48 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The avatar, chat interface, emotion and action readouts and room background come from the frames; the fully local setup, voice input and companion purpose come from the post. The post credits Opus 5.6 with helping on the 3D avatar; the technical stack below is inferred.

## 反推 prompt

~~~text
Build my 3D avatar character Yukiha (有紀葉) and put her into my local AI assistant as a talking companion for when I am working alone. Everything runs on my own PC: language model, speech recognition, voice and memory. No conversation data may leave the machine.

Avatar: original anime girl in clean toon-shaded 3D. Very long wavy golden-blonde twin tails shading to sky blue at the tips, pale blue streaks in the fringe, big royal-blue ribbons, violet eyes, red half-rim glasses. White puff-sleeve blouse with black trim, brown bodice front, blue and white striped tie, navy high-waisted corset skirt with gold buttons and buckle. Rig the face, eyes, head, arms and fingers, with spring physics on hair, ribbons and tie. Keep the glasses and fringe from clipping.

Her room: a dim teal-lit den at night with shelves of figures, curtains, a desk and a PC glowing purple. Slightly blurred so she stands out. Waist-up framing, eyes toward the user.

Interface: soft white and pink web app, two columns. Header with "有紀葉", a small program tag, an ONLINE dot and "システム設定". Left: the avatar window, with a status strip below for MODE, EMOTION and ACTION. Right: the chat, her replies in pale pink bubbles with a replay-voice icon, mine in pale blue on the right. Above the input, a pink waveform moves with her voice. Input row: microphone, keyboard toggle, text box, send button, plus a smart-enter switch that sends after an adjustable silence.

Behavior:
- the model returns text plus structured emotion and action, for example HAPPY/WAVE, THINKING/TILT_HEAD, SURPRISED, FLAT
- expressions blend over about 300 ms; gestures play once and return to idle
- lip sync follows the generated audio; she blinks, breathes and glances around when idle
- replies stream word by word, and speech starts on the first full sentence
- I can interrupt her by speaking
- speech recognition makes mistakes, so she should infer what I meant from context and ask only when it is really unclear
- if I correct her, she admits it cheerfully, without long apologies
- she knows the real local date and can check my mailbox read-only if I enable it

Personality: warm, a bit clumsy, casual Japanese, calls me by my nickname, reminds me to rest. She is a companion, not a doctor: if I sound in serious trouble, she gently points me to real people and services.

Show CPU/GPU use in settings, degrade gracefully on a slow machine, and provide one button to export or erase all memory.
~~~
