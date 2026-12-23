# Opus 5.6 video by @juancruzz

[Original post](https://x.com/juancruzz/status/2135344625086873836)

- **Author:** [@juancruzz](https://x.com/juancruzz)
- **Followers:** 3201
- **Posted:** 2026-12-22 20:00 (北京时间)
- **Metrics:** 167 views · 10 likes · 0 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The room, sheeted figure, webcam inset and light response come from the frames. The stack (WebGPU via vgpu, Blender, TypeScript) and phone-flash idea come from the post; the detection method and scare logic are inferred.

## 反推 prompt

~~~text
Build a web horror experience where the visitor's real phone flashlight lights up the scene. TypeScript and WebGPU, with the room modelled and baked in Blender through scripts.

Interaction: ask for webcam access. The visitor points their phone torch at the camera. Detect the brightest compact spot in the video, smooth its position and estimate its strength. Map it to a spotlight in the 3D room: moving the phone moves the beam, bringing it closer makes it brighter, turning it off drops the room into near darkness. Ignore lamps and windows with a short calibration step. Process video locally and never upload it. Offer the mouse as a fallback.

Show the mirrored webcam feed in a small rounded box at bottom right, with a thin ring around the detected light.

Room: an abandoned hospital ward seen from one end. Peeling, mould-stained green wallpaper hanging in strips, dark wood wainscot, cracked and blistered ceiling, wet brown floorboards with debris and broken glass. Two rusted white iron beds with stained mattresses on the right, an overturned wooden chair in front, an old wheelchair in the middle, a closed door on the left, a faint blue window at the far end. Near the back stands a human-sized figure under a dirty sheet.

Light: the torch is the only real source. Warm off-white beam, soft falloff, real-time shadows stretching across the walls, visible dust in the air, wet highlights on the floor. With the torch off, keep only the dim blue window so shapes are barely readable. Response must feel instant, under about 80 ms.

Fear: be patient. The sheeted figure never moves while lit. Each time the light goes away and returns, something is slightly different: its angle, its distance, the wheelchair, the door. No loud jump scare in the first minute.

Camera: fixed at eye height with a slight breathing sway and a small parallax from the light position. Muted colours, grain, vignette. Sound: room tone, drips, creaking wood, fabric moving somewhere in the dark.
~~~
