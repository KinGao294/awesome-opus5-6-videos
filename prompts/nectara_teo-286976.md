# Opus 5.6 video by @nectara_teo

[Original post](https://x.com/nectara_teo/status/2135299377707286976)

- **Author:** [@nectara_teo](https://x.com/nectara_teo)
- **Followers:** 2792
- **Posted:** 2026-12-22 17:00 (北京时间)
- **Metrics:** 136 views · 2 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The floor plan, room labels, tour interface and furnished rooms come from the frames. The post says a single flat plan was supplied and the model added the missing furniture and guided the tour from the entrance.

## 反推 prompt

~~~text
I am attaching one 2D floor plan of a Japanese apartment. Turn it into a complete, furnished 3D home that I can walk through in the browser, and give me an automatic guided tour that starts at the front door and visits every room.

Read the plan carefully and keep its layout: entrance at the top opening onto a central hallway, Western room 1 (6 mats) on the left, Western room 2 (5.5 mats) on the right, washroom and bathroom, toilet, closet, a large LDK of about 14 mats with the kitchen along the left wall, a 6-mat tatami room beside it, and a balcony across the full width at the bottom. Walls, door positions, swing directions and windows must match the drawing. Use believable real-world dimensions.

The plan shows no furniture, so decide what each room needs:
- entrance: dark wood-panel door with a long metal handle and an intercom outside
- Western room 1: a comfortable bedroom
- Western room 2: pale wood desk, monitor with code on it, keyboard, orange mug, grey office chair, bookshelf, single bed, soft green curtains
- LDK: blue-grey sofa with a mustard cushion, low wood table, TV on a walnut unit against a slatted wood wall, floor lamp, large plants, air conditioner, dining area and working kitchen
- tatami room: sliding fusuma doors and simple Japanese furniture
- bathroom, washroom and toilet: complete fittings
- balcony: railing, slippers, city buildings beyond

Style: bright, clean, realistic architectural visualization. Warm white walls, light oak floors, soft daylight coming through the windows, gentle contact shadows.

Tour: eye-level camera, smooth walking pace, doors open as it approaches, slow look around in each room, no passing through walls or furniture.

Interface in Japanese: a small white card at bottom left with the room name, size and a one-sentence description; a mini floor plan at bottom right with the current position and the path walked; a thin progress bar along the bottom; three buttons at top right: 一時停止, 自由に歩く, 最初から. Free walk uses WASD and mouse with collision.

Use Three.js in a single HTML file, with all furniture modeled in code. Test the entire route before finishing.
~~~
