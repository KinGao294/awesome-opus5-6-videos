# Opus 5.6 video by @Pablo_v4ldivia

[Original post](https://x.com/Pablo_v4ldivia/status/2135272016689115522)

- **Author:** [@Pablo_v4ldivia](https://x.com/Pablo_v4ldivia)
- **Followers:** 35
- **Posted:** 2026-12-22 15:11 (北京时间)
- **Metrics:** 13 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. This is a Claude Code tutorial recording; the novoads/agent-skills setup, reference files and finished 12-second T-shirt ad with two music versions are visible in the frames. The spoken script and shot directions are invented to complete the workflow, and the key shown on screen is replaced with a placeholder.

## 反推 prompt

~~~text
https://github.com/novoads/agent-skills help me set this up in this folder.
Key: <MY_NOVOADS_API_KEY>. Save it in a local .env that git ignores, never print it back, and confirm the connection with a free call.

Once it works, make a UGC video ad for a Nike T-shirt.

References in this folder:
- references/influencers: the photo of the blonde woman. She is the presenter, so keep her face, hair and age consistent in every shot.
- references/products: the Nike shirt image. Keep the cut, the white fabric and the small black chest logo exactly as they are.

The ad:
- 12 seconds, vertical 9:16, made with Muse Video 2.
- It should feel like a real person filmed it at home on a phone: front camera at arm's length, window light from one side, a plain white wall with a warm brick-colored edge, tiny hand movement, natural skin, no studio polish.
- She wears the shirt and talks straight to camera, relaxed and slightly amused.
  0-3s, hook: "I wasn't going to post this, but people keep asking about my shirt."
  3-8s: she pinches the fabric at the shoulder and turns a little so the logo and fit are clear: "It's just a white Nike tee. It's soft, and it holds its shape."
  8-12s: she shrugs and smiles: "So yeah. That's the shirt."
- Lip sync has to match, hands must have five fingers, and the logo can't warp when she moves.

Finish:
- Glass-style subtitles: short phrases on a translucent blurred pill in the lower third, clear of her face and the app buttons, timed to the words.
- Two music options at low volume under the voice, one warm and mellow, one with a light beat. Everything else stays identical.

Before generating, show me the script, the still frame you'll start from, the settings and the full credit cost, then wait for my approval.

Afterwards, check the clip for face drift, logo errors and caption typos. Save it as nike-ugc-muse-12s-music-1.mp4 and nike-ugc-muse-12s-music-2.mp4, show both here, and tell me in two lines what you made and what it cost.
~~~
