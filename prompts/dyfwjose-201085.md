# Opus 5.6 video by @dyfwjose

[Original post](https://x.com/dyfwjose/status/2135338990165201085)

- **Author:** [@dyfwjose](https://x.com/dyfwjose)
- **Followers:** 11
- **Posted:** 2026-12-22 19:37 (北京时间)
- **Metrics:** 21 views · 4 likes · 3 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The autumn forest, wing edges, plunging view, rolled chase and small pale-tailed animal are seen in the frames. The falcon, rabbit and Three.js come from the post, which gives no prompt text; the shot order after the dive is inferred.

## 反推 prompt

~~~text
Build a first-person simulation in Three.js: you are a falcon hunting a rabbit through an autumn valley. One continuous POV shot of about 20 seconds, 16:9, cinematic quality, everything procedural, no external assets, no HUD.

World: late afternoon in peak autumn. Dense woods in burnt orange, crimson and gold with a few green conifers, dark trunks and branching limbs, a carpet of red leaves under the trees. Between them a long open meadow of yellow-green grass. Low hills behind, sun near the horizon breaking through soft clouds, strong god rays through the trees and warm haze in the clearings. Long shadows from every tree must fall across the meadow.

The bird: we look through its eyes. The dark, barred leading edges of both wings sit at the lower left and right of the frame, feathers trembling in the wind. They beat, spread to glide, and fold back out of sight in the dive.

The rabbit: small, brown, white tail, a convincing bounding gait. It sprints, zigzags, uses bushes for cover and kicks up leaves. It should be hard to spot at first.

Flight path:
1. Skim fast and low over the meadow toward the sun, wings in frame, grass streaking below.
2. Pull up hard above the canopy, tilt over, and look straight down: treetops, shadows, the clearing far below. A beat of near-weightlessness as the target is spotted.
3. Fold the wings and stoop. Speed builds until the forest is pure radial streaks around one sharp point.
4. Level out just above the ground and chase through the trees, banking 45 degrees or more between trunks, with the rabbit jinking ahead.
5. Final strike: the talons swing forward, the view bursts into dust, leaves and golden blur, then cut before anything graphic.

Camera physics: simulate velocity, gravity, drag and bank angle rather than keyframing a smooth spline. Field of view widens with speed. Add buffeting, tiny head-stabilising corrections and wind-driven leaves passing the lens.

Rendering: per-pixel motion blur based on real camera velocity, strongest at the edges with the target kept readable, plus volumetric light, filmic tone mapping, warm grade and slight depth of field. Use instancing and LODs for trees, grass and leaves so nothing pops at high speed. Sound: rising wind roar, wing beats, and near silence at the top of the climb.
~~~
