# Opus 5.6 video by @Magota_H

[Original post](https://x.com/Magota_H/status/2135282514260558162)

- **Author:** [@Magota_H](https://x.com/Magota_H)
- **Followers:** 8
- **Posted:** 2026-12-22 15:53 (北京时间)
- **Metrics:** 31 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The night lake, fireworks, glowing title and Japanese greeting come from the frames; the use of C++ comes from the post, which also says it was finished in 45 seconds. Video length, renderer structure and sound are inferred.

## 反推 prompt

~~~text
Write a C++ program that renders a vertical 9:16 celebration video: a fireworks show over a night lake announcing Claude Opus 5.6. Standard library only for the rendering, multithreaded on the CPU, piping raw frames to ffmpeg for a 1080x1920, 60 fps MP4. About 15 seconds. No game engine, no images, no video assets. A system serif font may be used for the text shapes.

Scene: a deep indigo sky fading to violet near the horizon, fine faint stars, low black hills across the lower third with tiny warm town lights along the shore, and below them a wide calm lake reflecting everything.

Timeline:
- 0 to 2 s: silence and darkness. One small golden shell climbs from the lake with a thin wavering trail, its reflection wriggling below.
- 2 to 5 s: it bursts into a huge sphere of gold sparks with a turquoise inner core, filling the width. Thousands of fine sparks gather out of the explosion into the words "Opus 5.6" in a large elegant high-contrast serif, first as shimmering grains, then as solid warm cream light with a golden halo.
- 5 to 9 s: "Claude" fades in small above it and "公開おめでとう" (congratulations on the release) in a spaced Mincho typeface below. Shells rise from both sides and open in emerald green and magenta with yellow centers.
- 9 to 15 s: the finale. Overlapping chrysanthemums, golden willow bursts with long drooping trails, small orange and cyan shells low over the hills, white flashes. The smoke picks up pink and green tints. Let the last willow fall while the title keeps glowing.

Physics: each spark has its own velocity, drag, gravity, cooling color, twinkle and lifetime, and is drawn as a short streak along its motion. Shell sizes and timings vary so nothing looks stamped.

Light: accumulate in linear HDR with additive sparks, then use wide soft bloom and filmic tone mapping. Bursts briefly light the sky, the smoke and the hills. The title stays readable against every explosion.

Water: mirror the finished sky image and displace it with moving horizontal ripples that grow toward the viewer. Reflections are darker, stretched and broken into bands, including those of the text.

Synthesize the audio in the same program: launch whistles, booms delayed slightly after the flash, crackle, and a quiet echo over the lake. Print the render time, and check stills at 1, 4, 8 and 13 seconds.
~~~
