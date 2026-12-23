# Opus 5.6 video by @oguzhankocakli

[Original post](https://x.com/oguzhankocakli/status/2135354624831832543)

- **Author:** [@oguzhankocakli](https://x.com/oguzhankocakli)
- **Followers:** 137187
- **Posted:** 2026-12-22 20:39 (北京时间)
- **Metrics:** 30 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The sampled frames are identical to the author's earlier post 2135353608749072437, so this is an alternative reconstruction of the same video, organised by production stage. The visuals come from the frames, the post only names Opus 5.6 + Blender, and pipeline details are inferred.

## 反推 prompt

~~~text
Act as technical director for a short racing film made in Blender with bpy scripts. Story in one line: after 24 hours of racing in the rain at the Nürburgring, two cars reach the finish line at the same instant. Finished piece: 15 to 20 seconds, 1920x1080, looking like genuine night-time sports coverage.

Work in stages, rendering stills for review after each one.

Stage 1, assets. Build two fictional front-engined GT racers from subdivision surfaces with true panel lines, vents, splitter, rear wing, lamp internals and detailed wheels. Car 56 is orange with a black, white-edged stripe and louvred bonnet. Car 63 is deep green with acid-yellow graphics and a yellow nose. Make up all sponsors (OSKELLO, TORVESK, VEXO, TALMIRA) and place decals so they follow the bodywork. Add dirt, water beads and streaks driven by airflow direction.

Stage 2, circuit. Only build what the cameras see: a downhill sweep, a narrow straight between kerbs and barriers, a crest, and the start-finish line with worn chequered paint. Asphalt needs a puddle mask, fine aggregate and strong wet reflections. Behind the fences, dark spectators, campsite lights and red-yellow boards.

Stage 3, dynamics. Animate the cars on paths with secondary suspension, body roll, steering corrections and slight slides. The gap closes in every shot until it reaches zero. Rain is instanced streaks; tyre spray is volumetric plus droplets, lit by headlights from behind and tail lights in red.

Stage 4, cameras.
A. Telephoto pan from behind the barrier, green ahead, orange a ghost of light in its spray
B. Overhead tracking view looking back at both noses, door to door between white lines
C. Low pan over the crest, both cars light on their springs, floodlight trails in the background
D. High-speed camera fixed at the line: time almost stops, orange fills the foreground, green just beyond it, both bumpers touching the edge of the paint, droplets suspended
Give A to C heavy panning blur, small framing errors and focus hunting. D is razor sharp, with visible scratches and water on the paint.

Stage 5, broadcast package, composited in 2D: compact black timing tower with yellow accents (event, LAST LAP, positions, car numbers in green and orange boxes, live gap, corner name), red LIVE tag, a split-time box at Pflanzgarten showing four thousandths between them, then PHOTO FINISH with equals signs and a HIGH SPEED CAMERA label.

Stage 6, finish: AgX tone mapping, grain, mild compression softness, rain on the lens, engine and crowd audio with a hard drop into slow motion at D. End on the unresolved tie; do not reveal a winner.
~~~
