# Opus 5.6 video by @ramijayd

[Original post](https://x.com/ramijayd/status/2135355607276216522)

- **Author:** [@ramijayd](https://x.com/ramijayd)
- **Followers:** 8841
- **Posted:** 2026-12-22 20:43 (北京时间)
- **Metrics:** 66 views · 1 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The depth and wireframe-to-material stages, the ARS engraving and the red UZI title shot come from the frames; the in-game rig and dynamic gunsmith system come from the post. The author's custom workflow is not described, so the modelling steps here are inferred.

## 反推 prompt

~~~text
Create a game-ready 3D model of an UZI for my first-person shooter, then make a short square (1:1) reveal video of it. This is a visual game asset only: exterior shape and the parts that animate on screen.

Model, built in Blender via Python from my reference images:
- Stamped steel receiver with long horizontal ribs, top cover, ribbed fore-end, short barrel with knurled nut, front and rear sights with rounded protective ears, sling loop, pistol grip with grooves, trigger and guard, magazine in the grip, folding metal stock.
- Separate named parts with correct pivots for bolt handle, trigger, magazine, selector and stock, so it can be rigged. Clean topology, bevelled edges, a sensible polygon count, one tidy UV layout.
- Attachment sockets for muzzle, sight, fore-end, magazine and stock, so it plugs into my dynamic gunsmith system.
- PBR textures: worn black painted steel, rubbed bare metal on edges, fine scratches, shallow dents in the cover, slightly different roughness on the plastic grip. Engrave "ARS" and three selector marks on the side plate.

Reveal video, about 15 seconds, dark studio with faint smoke and dust:
1. Depth. The gun floats in side view as a smooth relief colored by depth, blue at the back to warm yellow at the front, slowly turning. Small white caption at the bottom: "Depth".
2. Wireframe. The surface gives way to glowing pale-blue mesh lines.
3. Materials. Close, moving camera along the receiver. A ragged glowing orange edge burns across the wireframe and leaves finished metal behind it. Caption: "Materials".
4. Detail. Macro shots with shallow depth of field, the light turning red: the ARS engraving, selector, screw heads, scratches, grip texture. Highlights slide slowly across the metal.
5. Hero. Cut to a three-quarter view of the full gun with stock extended, in front of enormous solid red letters "UZI" that glow through haze. Slow drift, then hold.
6. Two or three seconds of the gun in first person inside the game, swapping attachments in the gunsmith screen.

Captions in a condensed, spaced sans serif. Palette: near-black blue in the build stages, strong red for the finale. Filmic contrast, light bloom, fine grain, motion blur on fast moves. Cuts land on heavy metallic hits. Check the silhouette and proportions against the references before texturing.
~~~
