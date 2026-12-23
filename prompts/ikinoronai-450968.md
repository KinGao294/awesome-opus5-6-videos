# Opus 5.6 video by @ikinoronai

[Original post](https://x.com/ikinoronai/status/2135316937408450968)

- **Author:** [@ikinoronai](https://x.com/ikinoronai)
- **Followers:** 1
- **Posted:** 2026-12-22 18:10 (北京时间)
- **Metrics:** 0 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The food, knives, Turkish interface and live readouts come from the frames; the custom physics engine and browser delivery are stated in the post. Solver design details are inferred.

## 反推 prompt

~~~text
Create a knife cutting and chopping simulator for the browser with a physics engine you write yourself. No physics library. The name is "Keskin" and the whole interface is in Turkish. It must feel satisfying enough to play with for no reason.

CUTTING
The mouse controls a large 3D knife seen from the player's side of a cutting board. Objects are cut exactly where the blade passes, at any angle, any number of times. Each piece becomes a new solid with a correct interior surface, mass and collision shape, then tips, rolls or slides naturally. Resistance depends on material, blade type, contact area and slicing motion: a cucumber gives way easily, watermelon rind resists and then releases. Show slice thickness in millimetres beside the blade before cutting.

MATERIALS
Interiors must be procedural and continuous through the volume, so any cut looks right: seeds in cucumber, red flesh, pale rind and seeds in watermelon, layers in cabbage and onion.
Categories as tabs:
- Mutfak: tomato, cucumber, bread, salmon, orange, watermelon, cheese, onion, carrot, kiwi, avocado, egg, steak, dragon fruit, red cabbage
- Sushi
- Kum ve sabun: kinetic sand, layered sand, soap, slime, jelly
- Pastane
- Fantastik: crystal stone with banded purple geode slices, galaxy jelly

TOOLS
Chef's knife, serrated knife, cleaver, slim knife, wire cutter, plus hand and scrape modes for moving pieces.

INTERFACE
Compact dark-brown translucent panels with white type. Top left: name and last slice with thickness and weight. Top right: live force in newtons, a small red force graph, cut area, piece count, draw ratio, solver time and fps. Bottom: category tabs, rendered item thumbnails, tool row, and buttons for replay, export to video, zen mode, sharpness test, daylight, slow motion, sound, settings and clear.

LOOK AND SOUND
Glossy wet skins, juice drops, crumbs and soft contact shadows. Each category has its own set: warm wooden board on a dark counter, pastel pink with a white board, black reflective surface with violet light for the fantasy items. Synthesise material-specific cutting and board-tap sounds. Keep the solver under about 2 ms and the picture at 60 fps.
~~~
