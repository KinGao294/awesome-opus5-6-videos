# Opus 5.6 video by @threediveai

[Original post](https://x.com/threediveai/status/2135250165162467785)

- **Author:** [@threediveai](https://x.com/threediveai)
- **Followers:** 516
- **Posted:** 2026-12-22 13:44 (北京时间)
- **Metrics:** 31 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says this was a single attempt of about 25 minutes using Claude Code and Three.js. The San Francisco hill, the signs, the painted look and the live-camera overlay come from the frames; cameras other than CAM2 and CAM4 are guesses, and traffic behavior is based on the author's remark about cars on the slope.

## 反推 prompt

~~~text
Build a San Francisco street corner in Three.js that looks like a painted animation background, and film it like a live outside broadcast. One attempt, everything procedural, no downloaded models or textures.

Place: the top of a very steep hill in the Hyde and Lombard area. The street drops away from us toward the bay, with sailboats, a low island with a pale building and soft gray-green hills behind it. Cable car tracks with a center slot run down the middle, and a red cable car waits far below.

Buildings:
- a large red brick corner block with cream window frames, a stone base, front steps and a black iron fire escape
- a row of Victorian houses stepping down the hill in cream, mint, coral, pink and lilac, with bay windows, gables, garages and small stairs
- across the street a tan clapboard house with a round corner tower and pointed roof, and a shop, HYDE CORNER MARKET, with a dark green sign and a green and white striped awning

Street details: wide zebra crossings on all sides, manhole covers, a red-painted curb, yellow tactile paving, street name stamped into the sidewalk, a white and blue fire hydrant, a blue mailbox, red, blue and yellow newspaper boxes, green street signs, a green curved lamp post, a yellow diamond HILL sign with a grade plate, utility poles with wires, round green street trees. Parked cars along the slope, a red station wagon, a white SUV.

Style: clean simplified shapes, flat color with slight brush variation, soft painted shadow edges, no photo textures. Clear morning, blue sky fading to pale at the horizon, warm sun from one side and long cool building shadows across the asphalt.

The steep ground is the difficult part. Houses stay vertical while their bases follow the slope. Cars must sit with all four wheels on the road and tilt with it, both parked and driving, also when they cross the edge at the top of the hill.

Broadcast layer: a small black bar at the top center with a red LIVE tag, camera name, move and a running timecode, for example "CAM4 CRANE 00:00:37:02", and thin white corner marks. Switch automatically between cameras: CAM2 pans slowly from the brick block across the bay view to the market, CAM4 is a crane that sinks from above the crossing almost to the asphalt, plus two more of your choice. Moves are slow, with soft starts and stops, and changes are hard cuts.

Add traffic, a passing cable car and light ambient street sound. Keep it at 60 fps and check every camera for floating or intersecting objects.
~~~
