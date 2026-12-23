# Opus 5.6 video by @irinatoxi

[Original post](https://x.com/irinatoxi/status/2135310507045269881)

- **Author:** [@irinatoxi](https://x.com/irinatoxi)
- **Followers:** 4222
- **Posted:** 2026-12-22 17:44 (北京时间)
- **Metrics:** 236 views · 8 likes · 0 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The gate, walls, ziggurat and city views come from the frames; Blender, Python, Geometry Nodes, instancing, the 30-second length and the 0:18 pull-back come from the post. Exact counts and render settings are guesses.

## 反推 prompt

~~~text
Reconstruct Babylon around 600 BC in Blender and render a 30-second cinematic flythrough. Build everything procedurally with Python and Geometry Nodes: no downloaded models. 16:9, no people, no text.

Architecture:
- Ishtar Gate: double gate with square flanking towers and stepped triangular merlons, faced in deep cobalt glazed brick. Alternating rows of relief bulls in ochre and mushhushshu dragons in white, framed by gold bands and rosette borders around a round arch.
- Processional Way: broad pale limestone slabs with reddish brick strips along the edges. Side walls carry a glazed blue frieze of striding white and ochre lions beneath a band of white daisy rosettes with yellow centers, with plain mudbrick above.
- Defensive walls: long, high, buttressed mudbrick walls with stepped crenellations.
- Etemenanki: a massive stepped ziggurat in tan brick with a small blue-glazed temple on top.
- City: thousands of instanced flat-roofed courtyard houses with varied footprints and heights, narrow lanes, a straight canal or river, scattered date palms.

Materials: physically based. Glazed bricks have individual tone variation, visible joints, slight gloss and chips; reliefs actually project from the wall. Mudbrick is matte, stained and eroded. Avoid visible texture tiling.

Light: clear morning sun from one side, long merlon shadows on the paving, pale blue sky, dusty atmospheric haze that thickens with distance.

Camera, one flowing move at human scale first:
- 0-7s: glide low along the Processional Way, lion frieze close at right, toward the blue gate.
- 7-12s: pass into the dark vaulted passage, reliefs catching side light, the bright arch ahead; let exposure adjust.
- 12-18s: emerge and rise beside the crenellated wall, the ziggurat appearing above it.
- 18-30s: pull up and back until thousands of rooftops, the canal, the city walls and the ziggurat fill the view to the hazy horizon. Hold on the scale.

Smooth eased motion, 35mm-like lens, subtle motion blur. Test frames at each beat and fix floating, clipping or repeated geometry before the final render.
~~~
