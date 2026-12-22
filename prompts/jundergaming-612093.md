# Opus 5.6 video by @JunderGaming

[Original post](https://x.com/JunderGaming/status/2135242619005612093)

- **Author:** [@JunderGaming](https://x.com/JunderGaming)
- **Followers:** 89
- **Posted:** 2026-12-22 13:14 (北京时间)
- **Metrics:** 18 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The rocket, launch tower, floodlights, dark tree, water tower and Blender object names are read from the viewport recording. The post confirms that the source was a photo of Artemis 2 and that it took 20 minutes; the photo itself is not shown, so its framing is inferred from the camera view.

## 反推 prompt

~~~text
I am attaching a night photo of the Artemis 2 rocket on its launch pad. Recreate it as a full 3D scene in Blender through Python. Matching the photo from the camera view matters most, but it must be a real scene that I can orbit and look at from any side, not a flat backdrop.

First study the photo: estimate the lens, camera height, horizon line and distance, and set up the camera with the photo as background reference. Then build.

Rocket (SLS), correct proportions:
- orange core stage with cable tunnels and markings
- two white solid boosters with their segment bands and red lettering
- white upper stage, Orion spacecraft and the thin launch abort tower on top

Pad:
- the mobile launcher: a gray platform on a base with many supports, and the tall lattice tower beside the rocket, with real cross bracing, floors, railings, pipes, access arms, stairs, work lights and equipment boxes inside. It has to hold up when I fly in close.
- floodlight masts around the pad, each with a small panel of bright white lamps
- slim lattice lightning towers standing in the dark behind it

Setting: a low, dark terrain mound under the pad, a flat foreground with a strip of still water, dark bushes, the silhouette of a leafy tree framing the left side, a water tower silhouette on the right, and the large, dim orange moon low in the sky just behind the tower.

Light: deep blue-black night. The rocket is the only bright subject, lit by white floodlights from below, with light spilling onto the ground and a little haze around the lamps. Everything else is almost black, but keep a faint edge on the silhouettes. Realistic exposure, no added stars or lens flares.

Organization: clear object names by part (Booster Near, Booster Far, Booster Lettering, Core Stage, Core Stage Cable Trays, Core Stage Markings, Terrain and so on), grouped into collections, true metric scale, no stray objects.

Render from the photo camera, put the result next to the original, list the differences, and correct shape, placement, color and brightness until they match closely. Do this at least three times. Then save the .blend file and tell me what you had to guess.
~~~
