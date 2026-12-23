# Opus 5.6 video by @hirenthakore

[Original post](https://x.com/hirenthakore/status/2135370454114226567)

- **Author:** [@hirenthakore](https://x.com/hirenthakore)
- **Followers:** 2370
- **Posted:** 2026-12-22 21:42 (北京时间)
- **Metrics:** 52 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The landscape, animals, pickaxe, stone blocks and hotbar come from gameplay inside a screen-recorded X post by @RezAIT00; "photorealistic Minecraft in a few hours" is the post wording. Controls, crafting and rendering technique are inferred.

## 反推 prompt

~~~text
Make a playable voxel sandbox game that looks photorealistic while still being unmistakably built from one-metre blocks. It should run in the browser on WebGPU or Three.js with procedural assets only. Original textures and creatures.

The central idea: the world keeps its cubic grid, but every material is treated as real matter.
- Stone blocks are weathered rock with lichen, moss, chipped edges, irregular cracks and loose pebbles lying on top.
- Earth forms stepped terraces covered in dense, individually swaying grass with small flowers.
- Trees have thick, squared bark trunks and block-shaped crowns, but the crowns are made of thousands of separate leaves. Mix deep green with fiery orange and red autumn maples.
- Water is a calm reflective river following the grid. Rocky mountains stand beyond it under a bright, cloudy sky.

Light: low warm sun, long crisp shadows, light filtering through leaves, bounced green and orange colour, contact shadows between blocks, soft haze under the forest canopy and natural exposure changes from shade to sun.

Player view: a realistic hand in a chunky dark grey striped knit sleeve, holding a wooden-handled tool with a worn iron head. An axe and a pickaxe are both available. The tool has weight: wind-up, strike, small rebound.

Mining: striking a stone block makes cracks spread out from the hit point in stages. Chips and dust fly, pebbles roll, and the block finally breaks into chunks that settle and are collected. Sound differs for stone, wood, soil and leaves.

World and play
- Infinite seeded terrain with river valleys, forest, cliffs and ruins-like block formations.
- Break and place blocks, switch tools and materials in a small centred hotbar with miniature 3D block icons. Nothing else on screen by default.
- Horned brown deer-like animals and heavy cattle graze by the river, lift their heads when you approach and walk off with planted feet.
- WASD, mouse look, jump, sprint, left click to mine, right click to place.

Performance: chunk streaming, greedy meshing where hidden, instanced vegetation with distance levels, and temporal antialiasing. Placing or removing a block must update light and grass immediately.

Record a 23-second demo: approach the animals across the grass with an axe, walk to a rock outcrop, mine a cracked block with the pickaxe, look down at the debris, then end in the backlit autumn grove.
~~~
