# Opus 5.6 video by @theoardley

[Original post](https://x.com/theoardley/status/2135355255521190311)

- **Author:** [@theoardley](https://x.com/theoardley)
- **Followers:** 9210
- **Posted:** 2026-12-22 20:42 (北京时间)
- **Metrics:** 96 views · 4 likes · 3 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Opus 5.6 and GPT-6.3 panels share the same dragon, castle, catapults, autopilot and controls, so the prompt is rebuilt from that overlap; "one prompt each" is from the post. The title Emberhold appears only in the Opus panel, so it is left for the model to choose.

## 反推 prompt

~~~text
Make a 3D dragon-flying game in a single HTML page with Three.js. One shot, no external models, textures or audio files. It must run as soon as it opens.

Idea: I am a dragon defending a castle under siege. Catapults in the countryside are throwing rocks at it. Burn all of them before the castle falls.

The dragon: big, readable from behind, and the best thing on screen. Long neck and tail that follow with delay, horned head, spines down the back, leathery wings with visible finger bones and a membrane that bends on each beat. It flaps when climbing, glides when level, tucks its wings in a dive and banks its whole body in turns.

The land: a fairytale valley in early autumn at golden hour. A castle with many towers and blue conical roofs on a rocky hill, a village of small houses with a church and windmill, ploughed fields, winding dirt roads, a river, forests mixing dark conifers with orange and yellow trees, high mountains around the edge. Light haze for depth, but keep the dragon and the targets clearly visible, and don't let the sun wash out the picture.

Controls: mouse or arrow keys to fly, Space to breathe fire, Shift for a speed boost, M for sound. Show them in one quiet line at the bottom. If nobody touches anything, the dragon flies itself on autopilot and attacks catapults, with the line "The dragon is flying itself. Move the mouse to take the reins." Any input hands control over smoothly.

Gameplay:
- Five to seven catapults that visibly wind up and launch boulders in an arc. Hits shake the castle and reduce its health.
- Fire breath is a real stream of flame with glow, sparks and smoke. It ignites grass and wood. Destroyed catapults collapse in flames and give +100.
- Red diamond markers show targets, and there is an aiming ring in front of the dragon.
- Win when all catapults are gone, lose when castle health is zero. Both give a short end screen and a restart.

HUD: score at top left, castle health bar at top center, catapults remaining at top right. Elegant serif type, gold and cream, small. The title and a one-line goal fade in over the first seconds of flight.

Camera: chase view with soft lag, wider when boosting, a little shake near explosions. Sound made with Web Audio: wing beats, wind, fire roar, distant impacts.

Test a full session from start to win and to defeat. The screen must never go black or freeze, including after the last catapult and on restart. Aim for a steady 60 fps.
~~~
