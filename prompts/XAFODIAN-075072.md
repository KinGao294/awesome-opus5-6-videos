# Opus 5.6 video by @XAFODIAN

[Original post](https://x.com/XAFODIAN/status/2135333373602075072)

- **Author:** [@XAFODIAN](https://x.com/XAFODIAN)
- **Followers:** 1752
- **Posted:** 2026-12-22 19:15 (北京时间)
- **Metrics:** 25 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The forest lake, boats, duckweed swirls and autumn view come from the frames; the video-to-Three.js workflow comes from the post. Season controls beyond the visible "Autumn" label are inferred.

## 反推 prompt

~~~text
I'm attaching one video of a flooded redwood forest where people row wooden boats through bright green duckweed. Rebuild the place as a real-time 3D scene in Three.js that runs in the browser. Not video playback and not a flat backdrop: I want to be able to move through it. Portrait 9:16 layout.

First go through the video frame by frame and note the layout, tree spacing, boat design, colours and each camera angle. Then build:

Forest: tall, straight dawn redwoods standing in water in long rows, forming a clear channel that runs to a distant low bridge under a pale lilac-grey sky. Trunks have flared, fluted bases, vertical fibrous bark and small dead twigs; branches carry flat feathery needle sprays. Instance the trees but vary height, lean, bark and branches.

Water: a continuous carpet of vivid yellow-green duckweed with fine grain, over dark green-black water. Run a GPU fluid simulation for it. The hull and paddle inject velocity, the carpet tears into ragged islands, dark water opens behind the boat, and marbled swirls curl off the paddle before slowly closing. Soft pale reflections of the sky gap lie on the surface.

Boats: narrow orange-brown plank boats with flat square ends, bench seats, visible nails and worn varnish. In the main one, a woman with long black hair in white and a man in a white shirt sit and row; a canvas bag lies by his feet. More boats drift further back. Paddle strokes must match the arms and the disturbance in the water.

Boardwalk: a curving walkway of weathered reddish planks with green posts and a wooden handrail, winding between the trunks.

Camera sequence:
1. high three-quarter view of the boat crossing, trees above
2. close over the rower's shoulder on the paddle and swirling duckweed
3. low, empty, quiet view down the tree rows
4. the boardwalk, changing to autumn: copper and orange needles, warm mist, clear dark water with leaf reflections, and a small "Autumn" label lower left

Then hand over to orbit controls and a season switch. Overcast soft light, strong ambient occlusion where trunks meet water, distance haze. Compare your renders with matching video frames and keep correcting until composition and colour agree.
~~~
