# Opus 5.6 video by @MaleOreo

[Original post](https://x.com/MaleOreo/status/2135247786711146983)

- **Author:** [@MaleOreo](https://x.com/MaleOreo)
- **Followers:** 486
- **Posted:** 2026-12-22 13:35 (北京时间)
- **Metrics:** 19 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The dual revolvers, gloves, gray test level, muzzle flash and sky are read from the frames; the post only mentions one hour of work. The look suggests Unreal Engine, but the engine, controls and physics details are guesses.

## 反推 prompt

~~~text
Set up a first-person dual-revolver prototype in my Unreal Engine project. I only care about how the guns feel, so keep the level a plain gray box: a large floor with the default grid tiles, a few tall white walls and blocks for targets and cover, blue sky with moving clouds, a hard sun with long shadows.

View model: two hands, one revolver in each. Long-barreled polished steel revolvers with a ribbed barrel, fluted cylinder, visible hammer and rear sight, scratched metal with sharp reflections. Black leather gloves, dark red sleeves. The guns sit low on both sides and point slightly inward toward a tiny center dot. The middle of the screen stays free.

Shooting:
- left mouse fires the left gun, right mouse fires the right gun, fully independent, so I can alternate or fire both
- on each shot the hammer falls, the cylinder turns one chamber, the barrel kicks up high and the wrist and forearm follow, then settle back with a small overshoot. Slight random variation, so no two shots look the same.
- a short, bright, star-shaped orange and white muzzle flash that lights the glove, the gun and nearby walls for one or two frames, followed by a thin wisp of smoke from the barrel
- tracers, impact sparks, dust and bullet holes on the walls
- six shots per gun, with a counter only in the cylinder itself. Reload flips the cylinder out, drops the shells, refills and snaps shut. Each hand can do it while the other keeps shooting. An idle key spins the guns on the finger.

Movement: quick, with sprint, jump and slide. The weapons sway with the mouse, lag behind fast turns, bob when I run and dip when I land. All of this is procedural, with springs, and additive, so it never fights the shot animation.

Feel: camera punch that recovers by itself, a tiny field of view kick, layered gun sounds with a heavy low end and a metallic click when empty. Motion blur on the weapons only during fast movement.

Put every value (kick, spring stiffness, damping, sway, fire rate) into one data asset with clear names, so I can tune it while playing. Compile, run it, watch the recoil frame by frame and fix clipping of hands and guns before you show it to me.
~~~
