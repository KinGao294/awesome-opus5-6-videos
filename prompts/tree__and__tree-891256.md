# Opus 5.6 video by @tree__and__tree

[Original post](https://x.com/tree__and__tree/status/2135242937063891256)

- **Author:** [@tree__and__tree](https://x.com/tree__and__tree)
- **Followers:** 152
- **Posted:** 2026-12-22 13:16 (北京时间)
- **Metrics:** 45 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The submarine, depth counter, zone labels, anglerfish and seabed are read from the frames. The post says it was a single chat request at medium effort, rendered from scratch without Blender or a GPU; the creatures between the sampled depths, the ending and the sound are guesses.

## 反推 prompt

~~~text
Make a video of a small submarine diving from the surface of the sea to the deepest point of the ocean. You only have this chat's sandbox, with no Blender and no GPU, so write your own renderer in code and give me a finished MP4. About 40 seconds, 16:9, as cinematic as you can get it.

Submarine: a cute, compact research sub with an orange body, a big clear glass dome at the front with a pilot seat inside, a dark ring around the dome, three small headlamps on top, white tubular skids below, a round thruster and fins at the back. Same model in every shot.

The dive, as one continuous descent:
1. Surface. The sub floats in gentle turquoise swell under a bright hazy sun with thin clouds and a glittering reflection. It tips and goes under.
2. Around 200 m: clear blue water with soft light shafts from above, fading darker below, with a few small fish.
3. Around 1,000 m: the last blue is gone, the headlamps switch on and particles drift through the beams.
4. Around 3,300 m: black water. Glowing chains of deep-sea animals in pink and cyan, and translucent jellyfish. A huge anglerfish comes out of the dark with a greenish lure, tiny eyes and long needle teeth, facing the little sub. A tense pause, then the sub slips past.
5. Around 6,000 m: almost nothing, just marine snow and silence.
6. 10,900 m: the lamps find the bottom of the trench. A pale, rough plain of sediment and stones appears in the light cone, the sub settles just above it and stirs up dust. A few tiny creatures move at the edge of the light. Hold.

Overlay: at lower left, a depth counter in thin white numerals with a small "m", for example "3,334 m", and the Japanese name of the ocean zone below it in small type: 表層, 中深層, 漸深層, 深海層, 超深海層. The number runs continuously and always matches the scene; zone names fade when they change. No other text.

Light tells the story: brightness and color follow real depth, and below 1,000 m the only light comes from the sub and living things. Use soft light cones, falloff in water, gentle bloom and dark areas without banding.

Movement: slow, heavy and floating, with small bubbles from the thruster. The camera drifts around the sub and never loses it. Sound, if you can synthesize it: waves at the start, then muffled water, creaking hull and a sonar ping.

Render quick low-resolution tests first, plan the compute time, then render the full version at the highest quality that finishes.
~~~
