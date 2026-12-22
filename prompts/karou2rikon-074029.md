# Opus 5.6 video by @karou2rikon

[Original post](https://x.com/karou2rikon/status/2135249713180074029)

- **Author:** [@karou2rikon](https://x.com/karou2rikon)
- **Followers:** 5,065
- **Posted:** 2026-12-22 13:42 (北京时间)
- **Metrics:** 317 views · 19 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post only says the stove was a one-shot result. The existing にゃっとルーム interface, the before/after state and the cats gathering come from the frames; the message ticker's purpose and the stove's click behavior are guesses.

## 反推 prompt

~~~text
My web app にゃっとルーム has a pixel art cat room. Add a winter stove to it, in one go, matching the existing art so well that it looks as if it had always been there. Do not change the rest of the interface.

What exists: a cream panel with rounded cards, a paw icon and title, green pill tabs (ふれあう, もようがえ, あそぶ), a ねこずかん counter, a ねこポスト button, and tools below the room (なでる, つまむ, 鳥, ねこじゃらし). The room is a wide pixel scene: wooden floor and walls, a snowy window with teal curtains, framed pictures, a MYATTO ROOM sign with small Christmas figures, a wreath, and a large oval blue rug with a snowflake pattern. Four cats, purple-gray, orange, black and white, walk around on it.

The stove:
- a small old-fashioned Japanese kerosene stove: cream enamel body, brass trim, short feet, a little window with an orange flame, and a round golden kettle on top
- drawn as pixel art at the same pixel size, palette and outline weight as the cats and furniture, no smooth gradients and no blurry scaling
- the flame flickers in a few frames, the kettle lets out small puffs of pixel steam, and a faint warm glow falls on the rug around it
- it stands on the left half of the rug, with a proper contact shadow. Cats in front are drawn over it and cats behind are hidden by it, sorted by floor position.

Behavior:
- a few seconds after the stove appears, the cats notice it, walk over one after another and settle close by. Each picks its own spot and changes to a sitting, lying or stretched-out pose facing the warmth. They never overlap the stove or stack on the same point.
- they stay relaxed there, with small breathing, ear and tail movements, and sometimes one gets up and comes back
- petting, picking up, the bird and the cat toy still work. A cat that is put down elsewhere wanders back to the stove by itself.
- clicking the stove gives a small reaction, such as a burst of steam

Keep the picture frames, scrolling messages and existing room decoration working as before. Respect reduced motion, save the stove's state, and keep it light enough that the page does not slow down on a phone. Test it at the current panel width and on mobile before you finish.
~~~
