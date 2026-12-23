# Opus 5.6 video by @dangreenheck

[Original post](https://x.com/dangreenheck/status/2135278060924457453)

- **Author:** [@dangreenheck](https://x.com/dangreenheck)
- **Followers:** 13655
- **Posted:** 2026-12-22 15:35 (北京时间)
- **Metrics:** 110 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The locations, times of day, vehicle and debug panels come from the frames; the custom WebGPU renderer, path-traced reflections, SSGI, meshlets, baked lighting and 50-60 FPS come from the post. Data sources and build order are assumptions.

## 反推 prompt

~~~text
Build an explorable, photorealistic Manhattan that runs in the browser on a WebGPU renderer written from scratch. No Three.js, no Babylon, no game engine. TypeScript and WGSL only, served locally. Target 60 FPS at 1080p on a high-end desktop GPU.

World:
- Real street grid, building footprints and heights from open city data, streamed in tiles.
- Midtown: dense stone, brick and glass towers with window bays, setbacks, cornices, rooftop equipment and water tanks.
- Times Square: large animated billboards that act as real light sources, storefronts, traffic lights, parked and moving cars, and crowds of pedestrians with varied clothes and natural walk cycles.
- Central Park: thousands of trees, lawns, ponds, winding paths and roads, with rows of apartment buildings along the edge.
- Use only fictional brands on signs and billboards.

Renderer:
- GPU-driven pipeline with meshlets, cluster culling, hierarchical depth culling and automatic levels of detail.
- Physically based materials with varied brick, limestone, concrete, asphalt and glass, and no obvious tiling.
- Path-traced reflections on glass and wet ground with temporal and spatial denoising, falling back to screen-space where that is enough.
- Screen-space global illumination, baked indirect light, cascaded sun shadows, ambient occlusion, temporal anti-aliasing, volumetric haze, bloom and filmic tone mapping.
- Continuous time of day, plus a wetness control that goes from dry pavement to a rain-soaked mirror.

Interface, small dark translucent panels over a full-screen view:
- Top left: FPS, frame time and per-pass GPU timings.
- Top right: sliders for time of day, wetness and exposure, a quality preset, and a checkbox for every rendering feature.
- Bottom: camera modes (orbit, fly, drive, walk) and quick jumps to landmarks.

Drive mode uses a white sedan with a chase camera, working brake lights, weight transfer and collisions with curbs.

Showcase route for the recording:
1. Glide between Midtown rooftops in low afternoon sun, long shadows cutting across the towers, billboards glowing in the canyon below.
2. Street level in Times Square at night after rain, colored signs stretched across the wet plaza while people walk past.
3. High flight over Central Park in daylight with the city wall along its side.
4. Behind the sedan on a tree-lined park road.

Work in stages: renderer core, one finished block, streaming, lighting, crowds and traffic, then the park. After each stage take screenshots from fixed cameras, compare them with reference photos, profile the GPU and fix the worst problem first. Watch for ghosting on moving people, shimmering windows, popping trees and noisy reflections.
~~~
