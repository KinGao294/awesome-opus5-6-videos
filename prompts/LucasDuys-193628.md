# Opus 5.6 video by @LucasDuys

[Original post](https://x.com/LucasDuys/status/2135349040162193628)

- **Author:** [@LucasDuys](https://x.com/LucasDuys)
- **Followers:** 39
- **Posted:** 2026-12-22 20:17 (北京时间)
- **Metrics:** 26 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The robot, split screen, timers and attempt marks come from the frames; the simulated robot, the 8-minute success and Opus 5.5's 30-minute limit come from the post. The simulator and training method are not stated, so MuJoCo is a guess.

## 反推 prompt

~~~text
You have a simulated humanoid robot in a physics simulator (MuJoCo or similar). Make it do a standing backflip and land on its feet. You have 30 minutes.

Rules:
- Real physics only: respect joint limits, torque limits, gravity and contacts. No external forces, no teleporting, no edited poses, no changes to the robot's mass or the world.
- Start standing still on flat ground. It must leave the floor with both feet, rotate a full 360 degrees backwards, touch down feet first with nothing else hitting the ground, and stay standing for at least two seconds.
- Choose your own method: trajectory optimisation, a tuned phase controller with feedback, or reinforcement learning. Start with crouch, arm swing, take-off, tuck, open and landing absorption, and measure height and rotation before tuning.
- Log every attempt with elapsed time, result and reason for failure. Watch rendered frames, don't trust the score alone. Verify the successful run by replaying it from scratch.

Then make a vertical 4:5 comparison video from the logged runs of two models, about 20 seconds:
- Render the robot realistically: glossy white shell, black joints, dark face, five-fingered hands, in a studio with a mottled grey concrete wall and floor. Side camera, soft light, true contact shadows, motion blur.
- Split screen with a thin white divider: Opus 5.5 on the left in cool blue-grey, Opus 5.6 on the right in warm grey, names in heavy italic type, silver and orange.
- Open on both robots mid-flip with "WHICH AI LANDS THE BACKFLIP?" in white and yellow.
- A large timer and progress bar race through the 30 minutes. Each failed attempt plays briefly, gets a big red X, tints the scene, and adds a small X to that side's tally.
- At 08:10 the divider vanishes and the successful flip fills the frame in slow motion. Landing, green tick, a green mark on the bar.
- Return to split screen: the winner stands calmly while the other keeps falling until time runs out.
Impact thuds, ticking, and a beat of silence before the landing.
~~~
