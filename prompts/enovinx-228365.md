# Opus 5.6 video by @Enovinx

[Original post](https://x.com/Enovinx/status/2135269161488228365)

- **Author:** [@Enovinx](https://x.com/Enovinx)
- **Followers:** 38
- **Posted:** 2026-12-22 15:00 (北京时间)
- **Metrics:** 70 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The grayscale eye texture, wireframe creature, wireframe terrain, red diagonal wipe and finished hell altar scene come from the frames; "PS2 style graphics by hand, without post remeshing" comes from the post. Polygon budgets, texture sizes and the editing order are inferred.

## 反推 prompt

~~~text
Create a hell-themed 3D scene with authentic PlayStation 2 era graphics, and a vertical video that reveals how it was made. Build every mesh deliberately, vertex by vertex in code, at its final low polygon count. Do not generate dense meshes and decimate or remesh them afterward.

SCENE
- A ritual ground of black volcanic rock with a glowing red summoning circle carved into it, lines pulsing like embers.
- At the far edge, an altar: a dark stone slab dripping with red, resting on bone feet, a shallow bowl on top, tall curved tusks at each side, melted candles below.
- Tall totems made of stacked skulls, horns, ribs and red sinew on both sides, their bases covered in candles. Clawed hands reach out of the foreground rocks.
- Behind it: a lava lake, jagged dark mountains and a row of giant teeth.
- In the red clouded sky, instead of a sun, a colossal eye with a red iris and vertical black slit looks down over the ridge.
- One creature: hunched, thin and long-armed, with a crest of spines on the head and back, long claws, digitigrade legs and a spiked tail.

PS2 RULES
- Creature about 2,000 to 3,000 triangles, props in the low hundreds, terrain as an irregular triangle grid.
- Hand-made textures at 64 to 256 px, bilinear filtered, slightly smeared. Shading painted into textures and vertex colors; no PBR, normal maps or real-time global illumination.
- Low internal resolution, slight edge shimmer, distance fog, simple additive glows, sprite embers.
- Palette limited to blood red, near-black and bone.

BREAKDOWN VIDEO (4:5)
On a near-black background, a thin glowing red diagonal line sweeps across the frame. Each sweep changes the stage of what it crosses:
1. Start on the source for the giant eye: a circular grayscale retina image with branching vessels. The line wipes it away.
2. The creature appears as flat grey geometry with a white wireframe, rotating slowly, and the wipe removes the wire to leave the shaded model.
3. The terrain goes from pure wireframe to grey shading.
4. The final wipe reveals the finished scene in full red color, eye above the altar. Move forward slowly through the circle and hold.
Keep the line at one constant angle and speed so the stages feel like a single gesture. Hard industrial ambience, a scrape on each wipe, a low drone on the final reveal.

Also deliver the scene as a small first-person walkable game with fog, collision and flickering candles.
~~~
