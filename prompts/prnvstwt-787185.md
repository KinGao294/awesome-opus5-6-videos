# Opus 5.6 video by @prnvstwt

[Original post](https://x.com/prnvstwt/status/2135271425820787185)

- **Author:** [@prnvstwt](https://x.com/prnvstwt)
- **Followers:** 3115
- **Posted:** 2026-12-22 15:09 (北京时间)
- **Metrics:** 9322 views · 90 likes · 2 reposts · 16 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The footage is a streamer playing two versions of a mouse-on-cheese balance game, and the prompt is built from the game visuals and on-screen controls. The post says the versions come from Opus 5.6 and Astra 6.3, but the frames do not reliably label which is which; the "ROLLY" name is read off the cheese wheel.

## 反推 prompt

~~~text
Make a polished 3D browser game called "ROLLY": a tiny mouse balances on top of a rolling wheel of cheese and rides it through an obstacle course. Physics-based, funny when you fail, hard to put down. Three.js with a proper physics engine, all models made in code.

Hero: a small plush-like mouse with big round ears, pink paws, a red neckerchief and optional chef's hat. It stands on the edge of an upright cheese wheel with holes, an orange rind and "ROLLY" stamped on the side. It runs backward on top as the wheel rolls, waves its arms when losing balance and clings on in panic.

Two courses:
1. Sky deck: broad wooden plank platforms with yellow edge trim floating above a sea of clouds. Steps, ramps, gaps, rope posts, striped gates, rows of pegs, narrow bridges.
2. Kitchen counter: the mouse at true scale among a rolling pin, flour, garlic, tomatoes, wine bottles, enamel pots and stacked cookbooks. A steel spatula acts as a ramp, a cloth as a runway, and a pan as a banked turn.

Controls, shown in a slim bar at the bottom:
- W to roll forward, A/D to steer, S to brake, hold to reverse
- Q/E to shift balance left and right
- Space, hold to charge a jump and release
- C view, F retry from checkpoint, R reset

HUD: dark rounded panels. A center-top BALANCE meter with Q and E at the ends and a marker sliding between blue and red; timer and speed in m/s at top right.

Physics: the wheel has real momentum and gyroscopic feel. It leans into turns, wobbles when slow, and tips if balance is ignored. The mouse's weight visibly affects the lean. Small bumps matter. Falling triggers a short ragdoll and a respawn in under a second. Tune it so a beginner reaches the first checkpoint within a minute, while a clean fast run takes practice.

Look: warm sunlight, soft shadows, detailed wood grain, gentle depth of field, toy-photography feel. Chase camera behind the mouse that widens with speed and never clips into props.

Sound: hollow rolling that changes by surface, squeaks, a wobble warning, crowd-like cheer at the finish. Save best times and show a ghost of the best run. Playtest both courses from start to finish and fix every spot where the wheel gets stuck.
~~~
