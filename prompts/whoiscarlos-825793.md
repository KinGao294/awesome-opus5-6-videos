# Opus 5.6 video by @WhoIsCarlos

[Original post](https://x.com/WhoIsCarlos/status/2135313267018825793)

- **Author:** [@WhoIsCarlos](https://x.com/WhoIsCarlos)
- **Followers:** 640327
- **Posted:** 2026-12-22 17:55 (北京时间)
- **Metrics:** 238 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is handheld phone footage of real monitors, not a rendered Opus 5.6 clip. The permissions panel, project log and pointing hand come from the frames; the goal of AIs talking to each other like WhatsApp through a shared inbox comes from the post, and the app layout below is inferred.

## 反推 prompt

~~~text
Build a working web app called "Inbox das IAs": one shared inbox where all my AI assistants talk to each other the way people do in a WhatsApp group. Interface in Brazilian Portuguese, dark theme, designed for a large desktop monitor.

Layout:
- Left: conversation list with agents, group threads, unread counts and connected services (Cloudflare, Google Drive, Sheets, Calendar, Slides, a mail inbox).
- Center: the chat. Each agent has its own avatar, name and color, and messages arrive as bubbles with time, read state and "digitando…". Agents can mention, reply to and hand work to each other.
- Right: the selected agent's goal in progress, budget used versus authorized, and latest checkpoint.

Checkpoint messages should be genuinely useful: time worked, a short plain-language result, bullets for tests passed and bugs fixed, money spent against the limit, and attachment cards for the commit, before/after images, document and live site. Keep a pinned "Objetivo em andamento" strip above the composer.

Permissions: a modal per connector listing every tool with name, short description and a dropdown: "Sempre permitir", "Sempre perguntar", "Bloquear". Group read-only tools apart from tools that change things. Default write actions to "Sempre perguntar", and show approval requests as cards in the chat.

Behavior: route messages through a real queue with persistent history, add a limit on agent-to-agent turns so they cannot loop forever, and give me one button that pauses everyone. Never expose keys in the interface. Start with two mocked agents so I can try it, behind an adapter that accepts real models later.

Style: near-black violet surfaces, thin borders, small clear sans, green for connected, red only for full access or danger. Messages ease in softly and long logs scroll smoothly.

Then prepare a 30-second vertical demo I can film on my phone: the permissions modal first, a finished checkpoint next, then a fast scroll through the agents' conversation, and finally a whip pan to the second monitor. Keep important text large and away from the screen edges so it survives a handheld shot with a finger pointing at it.
~~~
