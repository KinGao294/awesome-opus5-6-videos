# Opus 5.6 video by @shub_vedi

[Original post](https://x.com/shub_vedi/status/2135283840306577429)

- **Author:** [@shub_vedi](https://x.com/shub_vedi)
- **Followers:** 80
- **Posted:** 2026-12-22 15:58 (北京时间)
- **Metrics:** 19 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The snowboarder, mountains, webcam inset and SNOWBODY title come from the frames; the post credits @maxleiter with building the camera-controlled game inside a Claude artifact. The pose-tracking method and gesture mapping are assumptions.

## 反推 prompt

~~~text
Build a snowboarding game called SNOWBODY that you play with your body. It runs as a single self-contained page inside a Claude artifact and uses only the webcam as a controller. No keyboard needed during play.

Body control: track the player's pose in real time in the browser. Never record or upload video. Start with a quick calibration: "Step back until I can see you, stand sideways like you're on a board", then a three-second countdown. Mapping:
- lean forward or back over your toes and heels to carve left and right
- crouch to tuck and gain speed
- crouch then stand up quickly to jump
- in the air, twist your shoulders to spin, reach down to grab the board
- raise both arms to start or restart
Smooth the signal, but keep the delay low enough that the rider feels attached to you. The on-screen rider also copies your general posture: knees, torso lean and arms. If tracking is lost, ease into a neutral stance and show a small hint. Offer keyboard fallback when no camera is available.

Rider: burnt-orange puffy jacket with a cream, yellow and teal chest stripe, loose purple trousers, knitted bobble hat, goggles, mustard gloves, a long yellow patterned scarf that streams behind with cloth physics. The board is deep teal with a cream winding line and an orange tip.

World: a high alpine run above a sea of clouds. Smooth powder slopes, walls of turquoise glacier ice, black rock spires, distant ranges, low bright sun. A slightly painterly 3D style with clean shapes and rich blue shadows on the snow. The slope is endless and generated ahead, with rollers, natural kickers, ice corridors and drops.

Snow should respond: carved tracks remain behind you, powder sprays from the active edge, big landings throw a cloud.

Camera: low chase view behind the rider, swinging wide on carves, dropping under the board for big airs so you see its graphic against the sky, and pushing close to the edge on hard turns. Brief slow motion at the top of the largest jumps.

Screen: hand-drawn white "SNOWBODY" title with a looping swoosh under it that looks like a board track. During play show only distance, speed and trick names, plus a small rounded webcam preview at the bottom left so the player can see themselves.

Sound: edge scrape that follows carve angle, wind that rises with speed, silence in the air, soft thump on landing, relaxed lo-fi beat. Keep rendering at 60 fps and run pose tracking separately so it never blocks the frame.
~~~
