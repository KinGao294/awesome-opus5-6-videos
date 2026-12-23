# Opus 5.6 video by @BrakesAreDLC

[Original post](https://x.com/BrakesAreDLC/status/2135345630742733117)

- **Author:** [@BrakesAreDLC](https://x.com/BrakesAreDLC)
- **Followers:** 46
- **Posted:** 2026-12-22 20:04 (北京时间)
- **Metrics:** 22 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The forest, trail features, rider and camera angles are from the frames; the real opening two seconds, Unreal Engine 5 and the weeks of work with several models are from the post. The post stresses this was not one-shot, so treat this as a condensed brief rather than a single prompt.

## 反推 prompt

~~~text
Help me build a downhill mountain bike game in Unreal Engine 5 that can be mistaken for a real riding film. We will work on it over many sessions. Goal for this milestone: a cut that opens with two seconds of my real footage and continues in-game without viewers noticing the switch.

FOREST
A steep Pacific Northwest hillside on an overcast day. Tall conifers with rough bark, dead lower branches and hanging lichen. Dark loam, moss, exposed roots, fallen twigs, loose stones, yellow-green shrubs. Scatter everything by slope, moisture and distance to the trail, with no visible repetition. Use Nanite for rock, wood and trunks, and Lumen for soft sky light under the canopy.

TRAIL
A hand-built freeride line: pale granite slabs, a narrow dirt chute, a tall wooden ladder drop on log supports, a curved plank bridge between two trees with a worn blue stripe, a skinny log ride, rocky ledges. Boards are uneven, scuffed and slightly bent. The dirt is packed where tires actually go.

RIDER AND BIKE
Full-face helmet, bright yellow jersey, dark pants, modern full-suspension bike. Physics-based: fork and shock compress separately, tires deform and slip, wheels follow the ground. The rider's body is active: hips back on drops, elbows out, head looking down the trail, legs soaking up landings, small corrections all the time. Blend motion data with procedural IK so hands and feet never leave the bike.

CAMERAS, as a real film crew would shoot
- long lens from across the gully, with tree trunks sliding past in the foreground
- a static camera under the wooden drop as the rider comes over the edge
- a side pan following a slab-to-log transfer
- a low angle looking up at a rocky ledge, in black and white
Operators react slightly late, reframe, and lose focus for a moment. No floating game camera in the cut.

IMAGE
Match the reference clip: muted greens, lifted blacks, soft highlights, natural motion blur, light grain, lens breathing, and the odd pillarboxed film-format shot. No bloom, no saturated grading, no HUD.

HOW TO WORK
Compare each build side by side with my reference footage and list the three things that most give it away as a game. Fix those, then repeat. Usual suspects: foliage lighting, foot and hand contact, bike weight, too-smooth camera movement. Playable controls and a stable 60 fps matter as much as the look.
~~~
