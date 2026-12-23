# Opus 5.6 video by @nakazakifam

[Original post](https://x.com/nakazakifam/status/2135346313877159938)

- **Author:** [@nakazakifam](https://x.com/nakazakifam)
- **Followers:** 3407
- **Posted:** 2026-12-22 20:06 (北京时间)
- **Metrics:** 36 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The market, locomotive, step captions and before/after inset are read from the frames; Blender, code-made smoke, cut-out Santa and signs, and the no-AI-video rule come from the post, whose text is cut off. Steps 1, 2 and 4 are not visible in the frames and are inferred.

## 反推 prompt

~~~text
I filmed a locomotive-shaped food stall at a German Christmas market with my phone. In reality it never moves. Make it lift off and fly away through the sky, so convincingly that it looks like movie VFX on real footage. Use Blender and code only, no AI video generation.

SOURCE
My handheld phone clip: cobblestone square, white historic church building with a rose window, wooden stalls with fairy lights and fir garlands, people in winter coats with their backs to us, flat gray daylight. The stall is a red steam engine with a black funnel ringed in bulbs, green wheels, gold-lettered sign, light garlands, a glowing wreath on the front and a small Santa on top.

WORK
1. Track the camera from the footage, with lens distortion and scale. Verify it by pinning test objects to the ground.
2. Remove the real stall. Rebuild the wall, windows and paving behind it from other frames, matching grain and exposure. Leave the small things next to it, such as the sack and the little snowman sign, where they were.
3. Model the locomotive in code: cab, boiler, funnel, rivets, buffers, spoked wheels, planks on the underside, fir garlands with real needles, individual bulbs. Cut Santa and the signs out of the original video and use them as textures, so they are the real ones.
4. Light and composite. Build the lighting from the clip itself: soft overcast sky plus warm bounce from the stalls. Match black level, sharpness, noise, compression, rolling shutter and motion blur. People in front must cover the train correctly, and contact shadows must weaken as it rises.

THE FLIGHT
- It sits still long enough to be believed. The lamps flicker, steam leaks from below, the funnel puffs.
- It shudders, strains, tips its nose up and lifts, heavy at first, wheels turning, garlands swinging late.
- It passes right over the camera, showing the dark red planked underside.
- It curves above the square between gabled facades, over the carousel, stalls and statue, leaving a long curl of white smoke, and shrinks into the gray sky.
- Nobody in the crowd notices. That is the joke, so do not animate reactions.

SMOKE
Generated in code as a proper volume: dense at the funnel, stretched by speed, drifting and thinning, lit by the same sky.

EDIT, 16:9 with Japanese titles
- Opening title over the stall in bold rounded type, orange and white: Opus 5.6が この屋台を 飛ばします.
- The finished flight first, then a short making-of with large orange step numbers and white captions, including 3 コードで機関車を作る with a gray clay turntable, and the note サンタや看板は実写から切り抜き.
- 5 完成 with the caption だれも気づいていない and a small inset of the original clip (元の映像) playing in sync.

Blur the faces of bystanders. Compare each composite frame with the raw clip at full size, and keep fixing whatever still looks like CG: edges, blacks, reflections, weight.
~~~
