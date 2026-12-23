# Opus 5.6 video by @ErwanCodes

[Original post](https://x.com/ErwanCodes/status/2135325395348271484)

- **Author:** [@ErwanCodes](https://x.com/ErwanCodes)
- **Followers:** 63
- **Posted:** 2026-12-22 18:43 (北京时间)
- **Metrics:** 102 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The city views, glider, boat, night view and French captions come from the frames; the 8 km cylinder, walking, tram, glider, browser and sound come from the post text.

## 反推 prompt

~~~text
Build me a city inside an 8 km long rotating space cylinder that I can explore in the browser. When you look up there is no sky, just the other side of the city. Three.js, everything procedural, with sound.

World:
- The ground wraps all the way around the inside of the cylinder. Streets, blocks, parks, farmland and forest follow the curve and meet again overhead, several kilometres away, visible through the haze.
- A dense European-style city: pale stone and ochre apartment buildings with mansard roofs and regular windows, a cluster of slim ribbed skyscrapers, tree-lined quays along a straight river with low stone bridges and a white tour boat.
- Outside the city, a patchwork of green and yellow fields and dark woods climbing up the walls.
- Clouds float around the central axis, so you see them from below and the opposite city through the gaps.
- Light comes from a glowing source along the axis. Full day and night cycle: warm golden haze by day; at night, hundreds of thousands of lit windows form a tunnel of lights around a dark centre, with the circular end cap glowing in rings at the far end.

Physics: gravity always points away from the axis. Up is wherever the centre is. Walking all the way around brings you back to where you started. It gets lighter as you fly towards the axis.

Ways to move:
- on foot at street level, with pointer lock and WASD
- the tram: board at a stop, look out while it follows its line around the curve
- a glider: long white wings with red tips, third-person camera, banking, lift, and free flight right across to the other side
Switch between them easily, with a small prompt when something is available.

Atmosphere: slightly painterly rendering, thick aerial perspective to sell the distance, soft bloom, people, trees moving, boats. Spatial sound: footsteps, river, tram bell, wind that grows with speed, city hum fading with altitude.

Performance: instancing, distance levels and one shared curved-space function in the shaders, 60 fps on a normal laptop.

Also make a trailer mode with short French captions in white at the bottom: start at street level, tilt up on "Sauf que la ville continue au-dessus.", follow the glider past the towers on "Ou tu prends un planeur.", glide low over the river, and end with a slow look down the axis at night.
~~~
