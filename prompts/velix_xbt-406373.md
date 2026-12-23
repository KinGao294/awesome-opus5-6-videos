# Opus 5.6 video by @velix_xbt

[Original post](https://x.com/velix_xbt/status/2135299965354406373)

- **Author:** [@velix_xbt](https://x.com/velix_xbt)
- **Followers:** 21124
- **Posted:** 2026-12-22 17:02 (北京时间)
- **Metrics:** 5862 views · 12 likes · 1 reposts · 4 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The boat, sea, camera angles and overlay come from the three stacked panels; the run times also appear in the post. Three.js and the exact shot lengths are guesses.

## 反推 prompt

~~~text
Build a real-time 3D animation of a rescue boat crossing a rough northern fjord, in a single HTML file with Three.js. All geometry, water, sky and spray generated in code. 16:9, autoplay, no UI.

BOAT
A compact cabin RIB, fully modelled and readable from every side because the camera will go all the way around:
- red deep-V hull with a dark lower bow, fat black collar around the whole gunwale, thin white stripe below it
- red cabin with raked windscreen, dark glass on all sides, white cross on the rear side panel, white and yellow diagonal livery stripes
- roof: white radar on an A-frame, two whip antennas, blue-green flashing beacon
- deck a survivor could actually hold on to: white bow rail, side grab rails, orange life ring by the cabin, red equipment locker aft
- two big black outboard engines on the transom, lower units in the water

SEA AND WEATHER
Deep teal water built from several directional waves, with steep swells, fine normal detail, foam patches and lighter colour on thin crests. Steep grey-green rock walls on both sides fade into haze. Fast layered storm cloud with one bright gap. The red hull reflects softly in the water.

MOTION
Sample the wave height under bow, stern and both sides to drive heave, pitch and roll, with some inertia. The bow lifts clear, then drops. On each drop emit spray from the contact line as fine soft droplets and mist, not visible spheres. The engines leave a broad white wake that drapes over the swells and fades with distance.

SHOTS (cut between them, camera travels with the boat)
1. Port or starboard profile, level with the deck, boat climbing a wave to the right.
2. Directly behind and slightly above, both outboards large in frame, wake running toward the lens.
3. Opposite profile from a little higher, showing the whole deck layout.
4. Low front three-quarter, bow coming over a crest toward us, bright sky behind.

Grade it cold and dramatic; red is the only saturated colour. Check a still from every shot and fix any floating hull, water inside the cabin, jagged wave facets or hard foam edges before finishing.
~~~
