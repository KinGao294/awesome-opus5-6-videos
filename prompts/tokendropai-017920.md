# Opus 5.6 video by @TokenDropAI

[Original post](https://x.com/TokenDropAI/status/2135319974483017920)

- **Author:** [@TokenDropAI](https://x.com/TokenDropAI)
- **Followers:** 52
- **Posted:** 2026-12-22 18:22 (北京时间)
- **Metrics:** 22 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The four pelican shots (close-up, desert road, pier, flight) come from the frames; the post only asks how Opus 5.6 can produce video this crisp. The connecting story, rendering stack and sound are inferred.

## 反推 prompt

~~~text
Create a photorealistic short film, 16:9, 1080p or higher, about 30 seconds: a pelican crosses the country by bicycle to rejoin its flock. Modelled, animated and rendered entirely from code in Blender with Cycles (or an equivalent path tracer). No stock footage or downloaded models. It should pass as a nature documentary with a very odd subject.

Pelican: a great white pelican at true proportions. Real feather groups, not a textured blob: fine hair-like feathers on the head and nape, overlapping body feathers, black primaries. Yellow bare skin around a dark blue-grey eye with a wet highlight, a long ridged bill with a small hook at the tip, a leathery orange pouch with visible veins and light shining through it.

Bicycle: an old pale green city bike with a wicker basket in front, thin tyres, slightly rusty chrome. The bird sits on the saddle, wings on the handlebar, orange webbed feet turning the pedals.

Shots:
1. Extreme close-up in profile, bill crossing the frame. Hazy pale sky, a low sun disc behind the pouch so it glows. The eye blinks, feathers move in the wind, a dark railing slides past in the blur.
2. Long telephoto on a cracked desert highway. The pelican pedals toward us, small in the frame, heat shimmer over the asphalt, a row of leaning telegraph poles, scrub and faded mountains. A tumbleweed rolls across and the bird turns its head to watch it.
3. The end of a wooden pier at golden hour. Side view, bike stopped, one foot on the planks. The sea glitters under a low sun and backlit clouds, and far away a line of birds is flying. It looks at them.
4. In the air. The pelican flies at last, wings wide with spread black fingertips, legs still pedalling out of habit. Another pelican enters at the left edge. Camera tracks at the same height against warm clouds.

Image quality is the point of this piece:
- physically based materials, subsurface scattering on pouch, feet and eyelids
- real lens choices: 100mm macro, 400mm telephoto, 50mm, 200mm, with matching depth of field and compression
- one consistent warm, slightly desaturated grade, soft highlight rolloff, light haze, very fine grain
- 180-degree shutter motion blur on wheels and wingtips
- enough samples and denoising that feathers don't flicker

Render test stills of every shot, compare them with how real pelicans look, and fix anatomy and contact points before the final render. Sound: wind, chain, a loose basket creaking, waves, then wingbeats and a simple warm piano theme. No text.
~~~
