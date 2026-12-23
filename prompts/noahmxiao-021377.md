# Opus 5.6 video by @noahmxiao

[Original post](https://x.com/noahmxiao/status/2135301315618021377)

- **Author:** [@noahmxiao](https://x.com/noahmxiao)
- **Followers:** 9
- **Posted:** 2026-12-22 17:08 (北京时间)
- **Metrics:** 112 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mech design, weapons and the split Blender viewport/render layout come from the frames; "pure code + Blender" and the game motive come from the post. Shot order follows the sheet, while mesh and rig details are inferred.

## 反推 prompt

~~~text
Using only Python code in Blender, model, rig, texture and animate a hero mech for my game. No downloaded meshes or AI mesh generators. The object is named "Seraph": an angelic war machine.

Design:
- tall, slim humanoid with a narrow waist, long legs and oversized shoulders
- layered white ceramic armour with fine panel lines, small chips, red pinstripes and tiny decals, over a dark gunmetal inner frame with pistons, cables and ribbed joints
- sharp crested helmet with swept-back fins and narrow glowing red eyes
- a thin floating golden halo above the head
- chest plate with a round orange-lit core, faceted emblem on the shoulder
- two huge folding wings of overlapping blade feathers, white and black with red edges and small cyan lights
- a pair of cylindrical thrusters on the back
- weapons: a long blue sniper cannon with scope, muzzle brake and cyan energy vents, normally carried on the back, plus a sheathed katana with a wrapped grip
- black feet with red soles

Detail should be real geometry, with bevels that catch light. Use a clear hierarchy: large clean shapes, then panels, then small mechanical parts packed into the joints. Mirror the base but break symmetry with the weapons and markings.

Rig it so the wings fold and spread feather by feather, the arms hold the cannon with both hands, and the plates slide without intersecting.

Presentation video, 16:9, split vertically into two synchronised halves with identical cameras and timing:
- left: the Blender interface, solid grey clay viewport with outliner, properties and a running timeline, proving the mesh is real
- right: the finished render on a seamless white studio background with soft shadows, light bloom on the halo, eyes and cyan parts

Shots:
1. Close-up of head and chest, slow orbit, halo flickering on.
2. Full body from behind, wings half open, cannon stowed on the back.
3. Profile. It raises the long cannon to the shoulder, leans into the stance and aims out of frame left.
4. Low, fast angle. Wings flare, the cannon vents blue-white energy, and one hand goes to the sword, with motion blur.

Smooth heavy mechanical movement, fast starts with a weighted settle. Render test frames from every angle and correct floating parts, clipping and empty areas before the final render. Keep the scene organised so the model can later be reduced and exported as a game asset.
~~~
