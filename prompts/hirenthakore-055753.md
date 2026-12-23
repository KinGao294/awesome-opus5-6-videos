# Opus 5.6 video by @hirenthakore

[Original post](https://x.com/hirenthakore/status/2135370273084055753)

- **Author:** [@hirenthakore](https://x.com/hirenthakore)
- **Followers:** 2370
- **Posted:** 2026-12-22 21:42 (北京时间)
- **Metrics:** 14 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The rainy rig, rifle, gloves and lightning come from the gameplay shown inside a screen-recorded X post by @RezAIT00; the 48 minutes and three subagents come from the post text. The browser stack, controls and enemy behaviour are guesses, and the purple cel-shaded clip in the first frame is treated as unrelated feed content.

## 反推 prompt

~~~text
Build a playable first-person shooter set on an offshore oil platform during a violent night storm. It should run in the browser with Three.js and custom shaders, with all geometry, textures and sound generated in code. Use three subagents in parallel: one for the environment and weather, one for the weapon, hands and shooting feel, one for enemies, game loop and audio. Integrate their work yourself and play it before calling it finished.

Setting
- A steel platform in open sea: wet grating walkways with yellow safety railings, stacks of drill pipe, a red corrugated container, pale cylindrical storage tanks, rusted crates and a tall lattice derrick.
- Beyond the railings, a black-teal ocean with heavy swells and whitecaps under low, torn cloud.
- Work lights on poles are the main light source, each with a bloom halo and a visible cone in the rain. One side of the rig burns orange, so the scene is split between cold teal and hot firelight.

Weather
- Dense slanted rain streaks at several depths, drops splashing on metal, thin puddles reflecting the lamps.
- Branching lightning that strikes the derrick, lights the whole deck for a few frames and throws a burst of sparks. Thunder follows after a short delay.

First-person view
- A black modern carbine with a boxy red-dot sight, rail details and wet specular highlights.
- Orange hi-vis sleeves with reflective bands and dark gloves. Take particular care with the hands: correct finger count, fingers wrapped around the grip and handguard, wrists in line with the forearms, no clipping through the gun.
- Aiming down sights brings the optic to screen centre with a readable reticle through the glass and a softly blurred gun body.

Gameplay
- WASD, mouse look, sprint, jump, left click to fire, right click to aim, R to reload.
- Recoil that kicks and settles, a warm muzzle flash that lights the gun and nearby rain, ejected brass, sparks on steel, weapon sway and footstep bob.
- Armed enemies move between containers, take cover and return fire, arriving in waves.

Image: photoreal, filmic contrast, light motion blur, drifting mist, a restrained vignette. Keep the HUD minimal. Hold 60 fps on a normal laptop.

Finish by recording a 50-second playthrough: walk out along the railed catwalk, fight through the pipe deck by the fire, then aim up at the derrick as lightning hits it.
~~~
