# Opus 5.6 video by @humanish_ai

[Original post](https://x.com/humanish_ai/status/2135330454719115678)

- **Author:** [@humanish_ai](https://x.com/humanish_ai)
- **Followers:** 70
- **Posted:** 2026-12-22 19:03 (北京时间)
- **Metrics:** 14 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The characters, village and four sampled scenes come from the frames; the 4-minute length, 24 still images, Python animation, coded music and absence of a video model come from the post. The story links between scenes are inferred.

## 反推 prompt

~~~text
Turn 24 supplied still illustrations into a 4-minute animated short film using only Python (numpy, OpenCV, Pillow, ffmpeg). Do not use a video generation model. Compose and synthesize the music in code too.

The stills: warm, stylized 3D-animation look, set in a small Indian village with red earth, hills, tiled roofs and big shade trees. The hero is a boy of about nine with large brown eyes, big ears, a curl of hair standing up on his head, a blue-grey school shirt and an olive canvas satchel. The second character is a kind grey-haired man with a mustard shirt, a red checked cloth on his shoulder and a black umbrella. Keep both faces and outfits exactly as drawn.

Story arc from the images:
- golden morning: children in uniform walk to school past a tea stall with a steaming pan
- violet dusk: the boy peeks around a peeling wall with a shy smile
- monsoon rain: he stands soaked beside the wall until the old man shares his umbrella and talks to him
- warm sunset: he looks up in wonder and begins to speak

Animate each still as a layered shot:
- separate foreground, characters and background with masks, fill the gaps and move the layers at different speeds
- add blinks, small eye movements, breathing, head tilts, moving hair and simple mouth shapes, using smooth mesh warps
- add life: steam, fire flicker, swaying leaves, drifting mist, dust in sunbeams, falling rain, splashes, drips from the umbrella
- slow pushes, pans and pull-backs with eased motion, never a flat zoom on a picture

Protect faces and hands: keep deformations small, and check for tearing, doubled edges, extra fingers or sliding features. Repair any shot that shows them.

Edit: 6 to 12 seconds per image, cut closer as emotion rises, dissolves only when time passes. Score: gentle bansuri-like flute, plucked strings and soft hand percussion, sparse in the rain, full at sunset. Add rain, birds and village ambience. Export 1080p at 24 fps with synchronized audio.
~~~
