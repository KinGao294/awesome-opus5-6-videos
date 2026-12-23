# Opus 5.6 video by @fMinZhou

[Original post](https://x.com/fMinZhou/status/2135319214944817189)

- **Author:** [@fMinZhou](https://x.com/fMinZhou)
- **Followers:** 1173
- **Posted:** 2026-12-22 18:19 (北京时间)
- **Metrics:** 248 views · 6 likes · 2 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Weapons, enemies, HUD and warehouse look come from the frames; the AAA sci-fi warehouse brief comes from the post, which says the weapon designs, enemy mechanics and effects were not specified. The author says their real prompt is in the replies, so this more detailed version is only a reconstruction.

## 反推 prompt

~~~text
Make a AAA-style first-person shooter in the browser with Three.js, set in a dark shipping warehouse at night, with sci-fi weapons and strange aliens. One playable arena with waves, all geometry, textures, effects and sound generated in code.

Theme: the player works the night shift at Depot 7, and the aliens are defective goods to be "returned". Carry this through the whole UI. Waves are called batches ("Batch five", "14 left to return"). Kills appear top right as red rubber stamps: "Returned +3 Lantern".

Arena: concrete floor with worn yellow markings and wet reflections, stacked red shipping containers with big stencilled "DEPOT 7", racks, conveyor belts, cardboard boxes, round ceiling lamps, a green exit sign, haze. Dark base lighting so weapons and enemies light the room in magenta, violet, green and orange.

Weapons, keys 1-4, each with its own model, recoil and reload animation:
1. Firefly: fast shots that leave small homing sparks
2. Cicada: a rapid resonating beam that builds up and bursts
3. Crescent: disc launcher, spinning blades that ricochet, 3 discs
4. Abyss: singularity cannon, 2 shots, a black ring-shaped barrel with glowing magenta strips. It fires a black hole with a bright photon ring that pulls enemies, boxes and debris in, bends the image around it, then collapses in a shockwave.

Enemies, each readable by silhouette and light:
- Lantern: floating teal jellyfish with trailing tentacles
- Grinder: a violet machine creature made of rotating slabs with glowing square glyphs, charges the player
- Obelisk: a tall monolith that opens into plates and sweeps a laser
- Eyeballs: glossy pink spheres with slit pupils, rolling and splitting
- clusters of orange explosive pods stuck to the floor
Give them small health bars, clear attack tells and hit reactions. They break into physical glowing pieces that stay on the floor for a while.

HUD designed as shipping labels: bottom left, a white label "To: Night shift" with a barcode that empties as health drops, the number, and dash charges. Bottom right, a white label with the weapon name in its own colour, type, ammo bar and slots 1-4. Tiny crosshair.

Controls: WASD, mouse look, click to fire, R reload, Shift dash, Space jump. Movement is fast and weighty, with camera kick, hit-stop on big kills, FOV push on dash. Use bloom, chromatic aberration on impact, volumetric haze and motion blur, but enemies must stay readable. Hold 60 fps.
~~~
