# Opus 5.6 video by @BubbleBrain

[Original post](https://x.com/BubbleBrain/status/2135324165125423475)

- **Author:** [@BubbleBrain](https://x.com/BubbleBrain)
- **Followers:** 14121
- **Posted:** 2026-12-22 18:38 (北京时间)
- **Metrics:** 101 views · 0 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The cockpit, dashboard readouts, rival car and night-to-sunrise light come from the frames; the AE86, Mt. Akina, tunnel, toolchain, synthesized sound and Suno track come from the post text.

## 反推 prompt

~~~text
Build a first-person downhill drive in a Toyota AE86 on Mt. Akina, running from deep night to sunrise. Everything is made in code: model the cars with Blender Python scripts, export them, then build the road, tunnel, sky and lighting in three.js with custom GLSL. No downloaded models or textures. 16:9, plays automatically as one continuous run.

Cockpit, seen from the right-hand driver's seat:
- boxy 80s black dashboard, round air vents, thin three-spoke wheel, two hands on the rim
- green digital cluster with a sweeping tach arc, gear indicator and large amber speed digits, all driven by the real car state
- a paper cup in a holder on the dash, small green clock, red warning lights
- thick A-pillar, wipers, side mirror and a rear-view mirror with a working reflection and a small red-and-white charm hanging from it

Road: a narrow two-lane Japanese mountain pass with a yellow centre line, white edge lines, metal guardrail on the outside, concrete retaining wall with tufts of grass on the inside, dense cedar and autumn trees, yellow curve signs, isolated sodium streetlights.

Sequence:
1. Stationary at night, stars overhead, N and 0 on the cluster. A rival coupe waits ahead, its round tail lights staining the fog red.
2. Launch and chase. Second gear, 68. Headlights pick out the back of the rival car and the painted road markings; streetlights sweep across the dash.
3. Through a tunnel, lamps strobing over the hands and wheel.
4. Out into pre-dawn: violet sky, pink cloud streaks, fourth gear, 121. The right hand moves to the shifter and back.
5. The view lifts towards the windscreen as the sun clears the treeline. Orange haze, wet-looking tarmac, guardrail catching the light. Hold and end.

Driving feel: the car has weight. The camera leans in corners, dips under braking, shakes with the surface, and the wheel angle always matches the road. Exposure adapts slowly between dark and light. Volumetric fog, headlight cones, bloom, light film grain and motion blur outside the car only.

Sound: synthesize a high-revving four-cylinder engine, gear changes and tire squeal in Python, locked to the rpm and slip in the animation. Leave a music bus for a fast Eurobeat track that kicks in at the launch.
~~~
