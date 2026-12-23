# Opus 5.6 video by @QuinnBuild

[Original post](https://x.com/QuinnBuild/status/2135268579255959918)

- **Author:** [@QuinnBuild](https://x.com/QuinnBuild)
- **Followers:** 1932
- **Posted:** 2026-12-22 14:57 (北京时间)
- **Metrics:** 221 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Trick variety and yeti mode come from the post; visuals, HUD labels, both riders and the horned yeti come from the frames. Rules, scoring and most key bindings are filled in by inference.

## 反推 prompt

~~~text
Build a third-person downhill ski and snowboard game that runs in the browser with Three.js. It should feel like a real winter sports game: fast, physical and full of tricks, with a yeti mode as the surprise. Interface in Simplified Chinese. Procedural assets only.

WORLD
A long open piste falling through an alpine valley: huge snow-covered rock faces ahead, blue sky with streaked cloud, slopes lined with snow-dusted spruces. Low sun throws long tree shadows over groomed corduroy snow. Add blue-edged kickers and launch ramps, yellow grind rails, red safety netting, course flags, signposts, cliff drops and side paths through the trees.

RIDERS
- Skier: orange and navy jacket, white helmet, orange goggles, red skis with poles.
- Snowboarder: pink and purple outfit, yellow helmet, patterned board.
Both have distinct stances and animations. They lean into carves, compress before a jump, extend on takeoff, absorb landings and tumble believably.

PHYSICS
Speed comes from slope and edge angle. Carving leaves tracks and throws snow spray; skidding slows you down. Air time depends on ramp speed. Landings are judged on angle and rotation.

TRICKS
Front and back flips, spins, grabs, combinations, rail slides and switch riding. Use short key combinations, for example W plus J for a front flip with grab. Before each ramp, show a suggested trick prompt such as 「前空翻抓板 W J x2」. On completion, show its name at the bottom, for example 「换姿 正面横滑」, with score and combo multiplier.

YETI MODE
A huge shaggy white yeti with curved horns and claws hunts the player. A small rear-view window at the top shows it closing in with its distance, 「雪怪 20 米」. It leaps from cliffs, casts its shadow on the snow ahead and lands in an explosion of powder. Tricks give a speed boost to escape. Also let the player ride as the yeti and do the same tricks.

CAMERA AND HUD
Low chase camera that widens with speed and pulls out on big jumps; brief cinematic side and overhead views for major tricks. Minimal HUD: slanted dark panel at bottom left with speed in 公里/时 and a boost bar.

SOUND
Wind and edge noise tied to speed, landing thumps, distant roar. Support keyboard and gamepad, instant restart and a steady 60 fps. Playtest every ramp to make sure it can be cleared.
~~~
