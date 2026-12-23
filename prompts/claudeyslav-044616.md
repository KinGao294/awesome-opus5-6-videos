# Opus 5.6 video by @claudeyslav

[Original post](https://x.com/claudeyslav/status/2135319439105044616)

- **Author:** [@claudeyslav](https://x.com/claudeyslav)
- **Followers:** 500
- **Posted:** 2026-12-22 18:20 (北京时间)
- **Metrics:** 126 views · 6 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The knot screen, window washing, giraffe mural, HUD and city view come from the frames; the carabiner fall, the 40 meter drop and Three.js come from the post. Rules not shown, such as pay and scoring, are inferred.

## 反推 prompt

~~~text
Build a browser game in Three.js about industrial climbing. You rig your own ropes on the roof, go over the edge and do jobs on the side of tall buildings. Playful, but the safety steps really matter.

Look: a chunky stylised city, like a handmade animated film. Warm late-afternoon light, lavender sky with big puffy peach clouds, brick apartment blocks, skyscrapers in haze, small streets with trees and cars far below. Soft ambient occlusion, slightly painterly textures. UI is cream paper cards with thick dark navy outlines, orange accents and a wide bold sans-serif.

Loop:
1. Rigging on the roof. A card opens over the blurred view, "Step 2/3, Figure-eight on a bight, Hold to tighten, let go in the green". It shows a large red-and-white rope knot and a vertical gauge with white, yellow, green and red zones. Tie the knot by following the rope path, hold to tighten, release in the green. A "Good enough" button lets the player skip quality at their own risk. Next, clip the steel carabiner and screw its lock shut.
2. Going over the edge. The climber wears a yellow helmet, a harness and a teal backpack and hangs on one red and one blue rope, seen from behind. The body swings, feet push off the wall, tools hang from the belt.
3. The work, moving down floor by floor.

If a knot is poor, it slips and drops you a little. If you forgot to lock the carabiner, you fall 40 meters, ragdoll, get up, and go again. Make it funny, never gory.

Jobs:
- "Sunny Street 9": wash windows on a red brick building with green frames. Soap first, then squeegee, with real streaks, foam and dirt that comes off exactly where you wipe. Residents live behind the glass: someone at a computer, an old person watching, someone in the shower who is shocked to see you. Air conditioners and ledges get in the way.
- "Hotel Giraffe": paint a mural as tall as the building. Pressure-wash moss and dirt off the concrete, then fill the blue dashed outlines with a roller. Up close you only see odd shapes, like a pizza slice or a shoe. At the end the camera flies out and reveals a giant giraffe in sunglasses under a sun and moon.

HUD: job card top left with name, money earned, progress bar and current task. On the right, a vertical grid of the façade showing finished cells, your position and height in meters. Bottom bar with controls: left mouse soap or pressure washer, right mouse squeegee or roller, S down, W up, A/D sideways, Space push off, Shift faster, C look around.

Rope physics must feel right: pendulum swing, tension, momentum when you push off, wind higher up. Add city noise, squeaky glass, spray, rope creak and gusts. Keep the code clean and commented so others can extend it, and leave room for a co-op mode where a friend ties your knots.
~~~
