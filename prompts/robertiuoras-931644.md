# Opus 5.6 video by @robertiuoras

[Original post](https://x.com/robertiuoras/status/2135130686717931644)

- **Author:** [@robertiuoras](https://x.com/robertiuoras)
- **Posted:** 2026-12-22 05:49 (北京时间)
- **Metrics:** 128 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 根据画面推测（非作者公开原文）。Inferred from video frames; not an author-published prompt. The zero-dependency constraint comes from the post text, which also credits @leonvz's earlier volleyball test as inspiration; the rest is read from the on-screen UI.

## Prompt (inferred from frames)

~~~text
Build a 3D volleyball match simulation in a single HTML file with zero dependencies. No Three.js, no external assets, no CDN: write the renderer yourself and keep the file small.

Two teams of three, TIDE in teal and EMBER in coral, play continuous rallies on their own in an indoor arena. Polished wooden court with white lines and soft reflections of the players, a proper net with posts and antennas, teal floor around the court, alternating TIDE VC / EMBER VC boards, a dark stand full of simple colored spectators, and a truss of spotlights with visible beams.

A full rally runs through: serve, dig, set, spike, dive save, set, counter-spike, dig, set, pipe spike. Rallies can end early, and the score must follow what actually happened.

Physics and animation matter most. The ball follows real ballistic arcs and leaves the hands at the moment of contact. Players read the ball, move to where it will land, and arrive on time. Give them jointed bodies with a ready stance, approach steps, jump, arm swing, platform dig and full-stretch dive. No sliding feet, no ball passing through hands or the net. Add a glowing trail behind the ball, brighter on fast hits, and a small ring on the floor marking the landing spot.

Broadcast UI, dark and clean:
- Top left: team names, score, current set.
- Top right: live ball speed in km/h with a bar, rally touches, rally number, ball height, fastest hit.
- Bottom: a timeline of the rally phases that lights up in the color of the team touching the ball.
- Buttons: Broadcast, Net Cam, Overhead, Free Orbit, 0.25x Slow-Mo Replay, Sound on/off.

Broadcast camera sits high on the sideline and pans gently with the play. Synthesize the sound with Web Audio: ball hits, shoe squeaks, whistle, crowd swelling on big spikes.

It should run at 60 fps on a laptop. Watch several full rallies yourself and fix anything that looks wrong before you call it done.
~~~
