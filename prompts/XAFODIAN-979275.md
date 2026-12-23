# Opus 5.6 video by @XAFODIAN

[Original post](https://x.com/XAFODIAN/status/2135334280590979275)

- **Author:** [@XAFODIAN](https://x.com/XAFODIAN)
- **Followers:** 1752
- **Posted:** 2026-12-22 19:18 (北京时间)
- **Metrics:** 10 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The paired views and labels come from the frames; the original-versus-Three.js layout and duckweed fluid simulation come from the post. This version focuses on matching the source footage shot by shot.

## 反推 prompt

~~~text
Match this footage in Three.js, shot for shot, and give me a side-by-side comparison video: my original on the left, your real-time render on the right. Each half is portrait, labelled "Original video" and "Three.js" in small white text at the lower left. Both halves start and end each shot together.

The footage shows a water forest: rows of dawn redwoods rising from a lake covered in luminous green duckweed, with wooden rowing boats. Four setups to solve:

1. Boat passing. Camera looks down at about 35 degrees along the central channel. An orange plank boat with two people in white crosses in front of a large trunk; a second boat sits behind. Match hull angle, trunk positions, horizon height and the bright sky slot between the trees.
2. Straight-down aerial. Crowns become pale lime feathery rosettes leaning outwards with perspective, split by a winding dark green channel with two or three tiny boats. The trees need to hold up from above, not only from the side.
3. Low view between trunks. No boats. Fluted trunk bases in calm green water, pale sky glare lying on the surface and fading towards the viewer.
4. Curved boardwalk. Weathered pinkish-brown planks, green metal posts and a round wooden handrail sweep from lower right to the left behind a big trunk.

For each one, solve the camera from the video first: focal length, height, pitch and path. Place the foreground objects by projecting them back into the frame, then fill the distance with instanced trees.

The duckweed is the hard part. Do a real 2D fluid simulation on the GPU, not a scrolling texture:
- a density field for the weed, carried by a velocity field with vorticity
- hull and paddle are moving obstacles that push the weed aside and drag it along
- opened water is near-black green with torn, speckled edges and curling filaments
- gaps drift and close slowly after the boat has gone
Paddle strokes drive it, so a swirl appears where and when the blade enters.

Light is flat and overcast. Match exposure and the slightly oversaturated phone-camera green of the source, with soft contact darkening at each trunk and light haze in the distance.

After each pass, take both images at the same timestamp, look at the biggest difference and fix that first. Work through silhouette, then colour, then detail. One scene, real time, no footage or photos used as textures on the right side.
~~~
