# Opus 5.6 video by @BrakesAreDLC

[Original post](https://x.com/BrakesAreDLC/status/2135283047352213966)

- **Author:** [@BrakesAreDLC](https://x.com/BrakesAreDLC)
- **Followers:** 44
- **Posted:** 2026-12-22 15:55 (北京时间)
- **Metrics:** 73 views · 4 likes · 0 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mountain bike rider, trail, jumps, crashes and overlay labels come from the frames; two weeks of development with Gemini Neon, Astra 6.3 and then Opus 5.6 comes from the post. The engine and physics approach are not stated and are inferred.

## 反推 prompt

~~~text
Continue developing my downhill mountain bike game. Focus on believable riding, jumping and crashing, then record a set of labeled test clips that show it off.

Rider and bike: a rider in a dark green jersey, tan shorts, dark sleeves and knee pads, and a green full-face helmet. A full-suspension bike with a dark frame, a gold fork, disc brakes, visible spokes and chunky tan-wall tires. Fork and rear shock must visibly compress, the wheels spin at the correct speed, and the hands and feet stay locked to the bars and pedals.

Physics:
- Simulate the bike with two wheels, suspension, tire grip that depends on load and surface, and a rider whose body mass shifts. The rider crouches before a jump, extends in the air, absorbs the landing, and leans the bike separately from the body in corners.
- Fast direction changes at around 57 km/h should feel heavy but controllable. Loose gravel lets the tires drift slightly before gripping.
- Jumps follow the real take-off speed and ramp angle. A bad pitch or a sideways landing causes a crash.
- Crashes switch smoothly from animation to an active ragdoll: the rider separates from the bike, puts out the arms, tumbles and slides with friction. The bike keeps its own momentum. No snapping, stretching or sinking into the ground.

World: a sunny alpine bike park. Pale gravel and packed dirt trails, wooden take-off ramps with a sharp edge, mossy slopes, grey boulders, reddish low shrubs, dense dark conifers, hazy mountains and a bright blue sky with small clouds. Crisp sun shadows, dust from the tires, and small stones kicked up in turns.

Test video, 16:9, with a replay system so every clip is a real recorded run. Put a small plain label on a dark strip at the upper left:
- "Fast left and right, 57 km/h": side tracking shot through patches of tree shade.
- "Jump and landing, 65 km/h (slowed down 3 times)": side view from below the wooden ramp as the bike leaves the edge.
- "Fast corner and the first fall (slowed down 3 times)": the front wheel washes out and the rider slides down the slope.
- "Jump and the third fall (slowed down 3 times)": the bike hangs nose-down over the gravel with its shadow below, and then the landing goes wrong.

Cameras track smoothly at bike height, keep the whole rider in frame and stay clear of trees and terrain. In slow motion, render real intermediate physics steps rather than repeated frames.

Watch the clips frame by frame and list every visible fault: foot slip, wheel penetration, shadow gaps, joints bending the wrong way. Fix them, re-record the same runs, and report what changed.
~~~
