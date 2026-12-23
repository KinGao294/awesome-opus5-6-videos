# Opus 5.6 video by @keplrrrr

[Original post](https://x.com/keplrrrr/status/2135256447529386417)

- **Author:** [@keplrrrr](https://x.com/keplrrrr)
- **Followers:** 45
- **Posted:** 2026-12-22 14:09 (北京时间)
- **Metrics:** 347 views · 1 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The interface, robot, room, chat wording and joint trajectory text are visible in the frames; low effort, 1x playback and the kstack harness come from the post. The two user messages quoted below appear on screen; everything else in the prompt is reconstructed.

## 反推 prompt

~~~text
You control a simulated Unitree G1 humanoid, full body, inside a physics world. There is no walking policy: you write joint targets directly. The room has a wooden table with small coloured objects, a bookshelf, a dark cube, a small stool and a white ball on a grey tiled floor.

Tools:
- LOOK: get a camera image from outside or from the agent camera
- CLOCK: read simulation time
- READ / WRITE motion.traj: timed keyframes with named joints (hip pitch/roll/yaw, knee, ankle pitch/roll), angles in degrees, plus optional stiffness and damping
The world keeps running in real time while you think.

Current state: you have fallen and are lying on your back near the table legs.

Task 1, "get up": roll away from the table, get onto hands and knees, bring the feet under you, stand, then hold still. Confirm both feet carry weight and the hands are off the floor.

Task 2, "great now try to walk a little bit please": earlier falls came from leaning slowly until all the weight was on one foot. Shift only about 4 cm, lift and place the foot quickly, and let the body settle in the middle before the next step. Take one step, look, correct, then mirror it. Chain further steps only when two in a row have landed level.

Working rules:
- Look before and after each motion, and compare what you see with what you intended.
- Keep a short comment above each trajectory block stating its purpose.
- If you start tipping, step toward the fall instead of stiffening.
- Report plainly in the first person what worked, what failed and what you will change. Never claim a step you have not verified.

Present it in a dark terminal-style dashboard with cyan corner brackets: a COMMS log of thoughts, tool calls and thumbnails on the left; a large live WORLD view on the right; AGENT OPTICS and STATUS counters for requests, actions, looks and edits below. Record at 1x with no cuts.
~~~
