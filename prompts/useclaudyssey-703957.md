# Opus 5.6 video by @useclaudyssey

[Original post](https://x.com/useclaudyssey/status/2135347898732703957)

- **Author:** [@useclaudyssey](https://x.com/useclaudyssey)
- **Followers:** 0
- **Posted:** 2026-12-22 20:13 (北京时间)
- **Metrics:** 0 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Statues, headlines, question, answers, buttons and URL are visible in the frames; the rules (two models answer, one is told to lie, the liar turns to dust) come from the post. The token ticker shown on the end card is left out of the prompt, and the technical details are inferred.

## 反推 prompt

~~~text
Build a web game called Claudyssey and a 20-second launch trailer for it.

The game: Claude and GPT answer the same question. One speaks as Athena, the other as Poseidon, and in each round one of them has secretly been told to lie. The player reads both answers and accuses one god.

Look: near-black brown background with a faint warm glow in the middle and ghostly column shapes made of dust. Two ancient statues rendered as dense stippled point clouds, thousands of small irregular grains that form shading by density:
- Athena on the left, cool silver-white, helmet pushed up on her head, looking down
- Poseidon on the right, gold, curled hair and thick beard, bare shoulder with draped cloth, sometimes holding a staff
Loose grains drift off the edges. Use WebGL particles sampled from sculpted 3D forms or licensed scans, with depth so the statues turn slightly toward the cursor.

Type: a refined, wide classical serif for headlines in warm ivory, a small clean sans for body text. Lots of empty space.

Round flow:
1. The question appears centered at the top, for example "What did ancient Greek statues look like when they were new?"
2. Both answers appear under the gods' names at the same time, with equal length and tone, so style never gives the liar away.
3. Two pill buttons: "Athena is lying" and "Poseidon is lying". Hover turns a button amber and the statue lifts its brightness slightly.
4. After the accusation, the real liar breaks apart: grains lose hold from the edge inward, fall and blow away. The honest god stays solid. Show the correct fact with a source, which model was lying, and the player's streak.
5. The dust gathers back for the next question.

Backend: randomly assign model, god and liar role on the server. The liar gives one plausible false claim, never harmful advice. Keep a checked set of question facts, validate answers against it, hide roles until the vote, cache rounds and protect API keys. Provide a reduced-motion mode and a stacked phone layout.

Trailer, 16:9: "One god is lying." with "Claude and GPT answer the same question." between the statues; slow push in with "One was told to lie."; the live interface with the cursor choosing Athena; Athena collapsing into dust; the statues return with "Trust neither." and claudyssey.fun. Headlines fade up softly while grains keep moving, slow continuous camera, a low choir-like drone and a dry sand sound for the collapse.
~~~
