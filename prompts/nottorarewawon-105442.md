# Opus 5.6 video by @nottorarewawon

[Original post](https://x.com/nottorarewawon/status/2135306084198105442)

- **Author:** [@nottorarewawon](https://x.com/nottorarewawon)
- **Followers:** 149
- **Posted:** 2026-12-22 17:26 (北京时间)
- **Metrics:** 11008 views · 186 likes · 13 reposts · 51 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mech, HUD labels, beam and split sea are visible in the frames, and the post confirms it is a robot game where the sea parts. The engine and the simulation approach are guesses.

## 反推 prompt

~~~text
Build a playable third-person mech action game set on open ocean, in the browser with Three.js/WebGPU. The centrepiece is a charged beam cannon so powerful that it splits the sea.

Player: a dark gunmetal combat mech with angular armour, thin jointed legs and two long cannons mounted on its shoulders. It hovers and skates just above the surface, leaving a broad trail of white foam. Chase camera behind and slightly above, with the mech left of centre or low in frame.

World: deep blue ocean with layered swells, sharp sun glitter and foam; rocky islands on the horizon; large cumulus clouds in a late-afternoon sky. The target is a distant ocean carrier with several enemy markers and range readouts in metres.

The beam, in stages:
1. Charge: blue-white light gathers at the cannon muzzles, the sky and exposure darken.
2. Fire: a jagged electric blue-white beam with a hot orange core runs from the mech to the horizon. The surface flashes and reflects the light.
3. Split: the water is physically pushed apart along the beam line. Two towering walls curl outward with translucent turquoise crests, a deep trench opens between them, and vapour and spray erupt along both edges.
4. Impact: an explosion on the horizon sends up a tall steam column lit orange from inside, which grows into a thick billowing cloud.
5. Collapse: the walls fall back, the trench closes, and a ring wave and a wide foam patch spread outward. The mech rocks on the returning swell.

The trench must be real displaced geometry in the same height field as the ocean, not a flat decal. Spray should read as mist, steam should be volumetric and self-shadowed.

HUD: thin white minimalist lines. Top left, objective 「海洋母艦を撃沈せよ」, counter 00 / 03 and a mission timer. Top right, 「出撃設定」. Bottom left, AP 166 with a bar, speed in m/s and altitude. Bottom centre, a BOOST bar. Bottom right, weapons with key hints and cooldown bars: BEAM (R), SWARM (Q), RIFLE (LMB), FIELD (C), ARC (E). A thin circular reticle follows the aim.

Controls: WASD movement, mouse aim, boost, weapon keys as labelled. Add heavy camera shake and a brief FOV kick when the beam fires. Hold 60 fps on a decent GPU.
~~~
