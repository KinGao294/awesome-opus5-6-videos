# Opus 5.6 video by @codewith_neha

[Original post](https://x.com/codewith_neha/status/2135294859732759005)

- **Author:** [@codewith_neha](https://x.com/codewith_neha)
- **Followers:** 2028
- **Posted:** 2026-12-22 16:42 (北京时间)
- **Metrics:** 682 views · 14 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The surfer, giant wave, spray, sun and green coastline are visible in compressed gameplay frames. The post gives 1.5 hours, no engine, raw code and math in the browser; controls, scoring and wave model are inferred, since no HUD appears.

## 反推 prompt

~~~text
Build a big wave surfing game that runs in the browser with no game engine and no libraries: raw WebGL2, JavaScript and mathematics. No external assets. The whole point is the wave, so spend most of the effort there.

The wave: a towering open-ocean swell that rises, steepens, throws its lip and peels along its length, continuously and endlessly. Define it as a parametric surface that can overturn, so a real barrel forms, not only a height field. Its shape must be available to both the renderer and the physics, so the surfer truly rides the surface you see. Add smaller wind chop, foam streaks drawn up the face, a churning whitewater zone behind the break and a flat shoulder ahead.

Water: deep teal-blue in the trough, glowing turquoise where sunlight passes through the thin crest. Fresnel reflections of the sky, sharp sun glitter, foam that forms at the lip, stretches and fades. Spray is fine drifting mist lit from behind, with a faint rainbow at the right sun angle. A few droplets land on the camera lens and slide off.

Setting: bright tropical afternoon, large painterly cumulus, a hazy low sun over the horizon on one side, steep jungle-green mountains and a white line of shore break on the other, tiny islands far away.

Surfer: small against the wave to sell the scale. Board shorts, bare back, red-tipped board. Crouches, leans, trims, drags a hand on the face, throws a fan of spray on hard turns and leaves a white wake. Animate procedurally from physics, with balance reactions and a proper wipeout tumble.

Physics: gravity along the slope, planing lift, drag, rail grip and wave push. Dropping in builds speed, turning up the face spends it, going too far onto the shoulder loses power, being too deep gets you caught.

Play: arrow keys or A/D to carve, up/down to shift weight, space to pump or launch off the lip. Reward time in the barrel, big turns, airs and staying near the breaking edge. On wipeout, the camera is swallowed by whitewater, surfaces and offers an instant restart. Keep the HUD to almost nothing during play.

Camera: low chase view behind and slightly above, swaying like a jet-ski cameraman, moving in tight inside the barrel and pulling back for the giant wall.

Sound, synthesised: deep roar that changes with distance to the break, hiss of the board, wind, muffled underwater. Aim for 60 fps on an average laptop with automatic quality scaling. Playtest long rides and remove popping, gaps in the wave and particles that look like squares.
~~~
