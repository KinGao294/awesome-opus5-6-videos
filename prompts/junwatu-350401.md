# Opus 5.6 video by @junwatu

[Original post](https://x.com/junwatu/status/2135354214503350401)

- **Author:** [@junwatu](https://x.com/junwatu)
- **Followers:** 5179
- **Posted:** 2026-12-22 20:38 (北京时间)
- **Metrics:** 43 views · 0 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character, poses and button labels are from the frames; the post supplies the Panjat Pinang theme and the code + SDF + Three.js, no-Blender approach. The frames show a character test page, not gameplay, so the prompt targets that; mesh and rig details are inferred.

## 反推 prompt

~~~text
I'm making a browser game about Panjat Pinang, the Indonesian Independence Day contest where teams climb a greased areca palm trunk to reach the prizes. Build the main character and an interactive test page for him. Code only: Three.js plus signed distance functions. No Blender, no downloaded models, no image textures.

Character: a cheerful Indonesian village kid in a stylised, high-quality cartoon look. Warm brown skin, spiky black hair in thick clumps, big round white eyes with dark irises, expressive eyebrows, broad nose, large ears and a wide toothy grin. Plain bright red T-shirt, loose black shorts, bare feet. Long arms, sturdy calves, properly formed hands and feet with separate fingers and toes that can grip.

Construction: define the body from smoothly blended SDF shapes, polygonise it once at load into a clean mesh, and bind it to a skeleton with smooth weights. Shoulders, elbows, hips and knees must bend without pinching or collapsing. Shirt and shorts are separate shapes with thickness, openings and soft folds. Skin gets a subtle warm subsurface tint and soft sheen; cloth is matte.

Test page: neutral grey studio, seamless floor, strong sun-like key light with a crisp shadow, soft fill. Three rows of dark buttons along the bottom, the active one red:
- Pose: neutral, stand, hug, climb, reach, grip, squat, shoulders, panic, mud
- Clip: idle, cheer, laugh, wipe face, get up
- Face: grin, blink L, blink R, wide eyes, look scared, strain, laugh, shout, puffed cheeks, dizzy

Selecting hug, climb or grip brings in a smooth wooden pole. Use inverse kinematics so palms, forearms and soles really wrap around it and never float or sink in. "Shoulders" is the stance for carrying a teammate. "Panic" throws the arms wide with one leg kicking and the mouth open. "Mud" adds wet brown patches to skin and clothes. "Wipe face" drags a hand over the eyes while the face stays visible around it.

Body, clip and face are independent layers that can be combined, each blending over about 250 ms with a little overshoot. Idle includes breathing, weight shifts, blinks and small eye darts. "Dizzy" makes the pupils circle and the head wobble.

Drag to orbit, scroll to zoom, and frame the full head and feet by default without the buttons covering them. Keep it at 60 fps, and structure the character as a module I can drop into the game with four or five recoloured teammates.
~~~
