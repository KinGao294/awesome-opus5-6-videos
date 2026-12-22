# Opus 5.6 video by @thebuggeddev

[Original post](https://x.com/thebuggeddev/status/2135252666335027206)

- **Author:** [@thebuggeddev](https://x.com/thebuggeddev)
- **Followers:** 16,765
- **Posted:** 2026-12-22 13:54 (北京时间)
- **Metrics:** 496 views · 10 likes · 0 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Station, props, HUD text and controls are read from the frames; Three.js, the browser and the single-shot build come from the post. The puzzle steps, the behaviour of the distant figure and the sound are guesses.

## 反推 prompt

~~~text
Build a first-person horror exploration game in Three.js that runs in the browser and looks close to a modern AAA engine. One level: an abandoned, half-flooded subway station, Halden Street, Line 4. Everything is procedural, with no external models or textures.

Places, connected without loading:
- Ticket hall. Black and white checkered floor, white brick tiles with a green and ochre band, large patches where tiles have fallen and left brown plaster. A wall payphone, two green ticket machines with lit yellow headers, benches, crates and rubbish in the corners.
- Platform. Long wet concrete floor with a worn yellow edge line, rows of riveted green steel columns with peeling paint and rust, vertical HALDEN name plates, low ceiling with beams, pipes and hanging cables. Red wooden benches, an oil drum, a tipped sign, newspapers on the floor. Old posters, including a red advert and a dark blue film poster for THE DEEP.
- A derelict train at the platform. Dirty cream body with an orange stripe, doors half open, dark seats inside, one weak lamp still on.
- The far end. Red emergency light, a green EXIT sign over a locked door, a ladder, an empty wheelchair in the fog.

Light and mood: most fluorescent tubes are dead, a few flicker. Cold gray-green fog, one red pool of light at the end, long reflections of the tubes in the puddles. The player's torch gives a warm cone with real shadows and dust in it. Use PBR materials with wet and dry areas, ambient occlusion, restrained bloom, slight grain. Dark, but the shapes stay readable.

Play: the objective "Find a way out" is in small white text at the top left, the controls at the top right: WASD walk, Shift run, E use, F torch. Subtitles are centred near the bottom, for example "Halden Street. Line 4." when the player arrives. The exit needs three steps: answer the ringing payphone, restore power from inside the train, then open the door. A human silhouette stands far away in the fog, and is gone when the light flickers. No gore and no cheap screaming faces.

Feel: head bob, footsteps that change on tile, concrete and water, soft camera inertia, solid collision. Sound is synthesised: dripping, electrical hum, distant metal, a train that never comes.

Bake or cache what you can, limit shadow-casting lights and keep 60 fps. Walk the whole route yourself, check for holes, floating props and light leaks, and make sure it can be finished.
~~~
