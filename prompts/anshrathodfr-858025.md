# Opus 5.6 video by @anshrathodfr

[Original post](https://x.com/anshrathodfr/status/2135265282486858025)

- **Author:** [@anshrathodfr](https://x.com/anshrathodfr)
- **Followers:** 2380
- **Posted:** 2026-12-22 14:44 (北京时间)
- **Metrics:** 347 views · 4 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mannequin, six labelled clips, grid and frame counters come from the frames; the post only says Opus 5.6 is good at animation. The export targets and Blender workflow are inferred.

## 反推 prompt

~~~text
Animate a "scared" locomotion set for a game character in Blender through Python, on a standard humanoid mannequin rig, and render a comparison sheet as video. Everything is animated by script on the existing skeleton: no motion capture, no imported clips.

Clips, all looping seamlessly and in place:
1. IDLE: relaxed neutral stand, arms down, slow breathing, slight weight shift. This is the reference.
2. SCARED IDLE: knees bent, shoulders raised, torso hunched and turned slightly away, both hands drawn up in front of the chest with nervous fingers. Quick shallow breathing, small trembles, sudden head turns to check left and right.
3. SCARED FORWARD: cautious hurried steps, body low, weight held back as if ready to retreat, trailing leg kicking up behind.
4. SCARED BACKWARD: backing away, eyes still forward, feet feeling for the ground toe-first.
5. SCARED LEFT: sidestep with a believable alternation of crossing and wide steps, hips turning less than the feet, chest facing the threat.
6. SCARED RIGHT: its counterpart, authored properly, not just mirrored, so the leading arm stays the same.

Quality rules:
- The scared clips share one upper-body pose language so they blend in a directional blend space. Match foot phase at the start of every loop.
- Feet stay locked during contact, with no sliding relative to the intended movement speed. Heel, ball and toe roll clearly.
- Hips lead, spine follows, head and hands settle last. Overlap everything by a few frames.
- Fear comes from timing: hesitate, then move quickly. Add low-amplitude noise that also loops.
- No knee popping, hyperextended elbows, hands through the chest, or pops at the loop point.

Presentation: 13 seconds, 5:4 frame, 3 columns by 2 rows. Each cell shows the same light-grey matte mannequin, a smooth faceless head and visible joint seams, from the same fixed three-quarter camera. Dark grey studio, floor grid with a few thicker lighter lines, soft key light and gentle contact shadow. White capital label at the upper left of each cell, small blue frame counter and playback information at the lower left. Play all six at once in real time, looping, no camera movement, no music.

Finish by checking each clip frame by frame for foot slide and loop continuity, then export the actions with clean names for use in a game engine.
~~~
