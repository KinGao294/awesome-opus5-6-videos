# Opus 5.6 video by @marckohlbrugge

[Original post](https://x.com/marckohlbrugge/status/2135323728925864115)

- **Author:** [@marckohlbrugge](https://x.com/marckohlbrugge)
- **Followers:** 92625
- **Posted:** 2026-12-22 18:37 (北京时间)
- **Metrics:** 633 views · 5 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The top-down streets, touch controls, HUD, weapon pickups and payphone hint come from the frames; the iOS target, GTA reference and single prompt come from the post. SceneKit or Metal, mission details and city size are guesses.

## 反推 prompt

~~~text
Make a GTA game for iOS, in the spirit of the original top-down ones. Native Xcode project in Swift, SceneKit or Metal, landscape, iPhone and iPad. Original names, characters and art only. Everything generated in code, nothing to download. It should be playable from the first launch.

View: camera straight above the player with real 3D perspective, so walls lean outward toward the screen edges and roofs slide as you move. It zooms out with speed and looks slightly ahead.

City: a compact open world with distinct areas. Red brick downtown blocks with striped awnings, rooftop vents and planters; a suburb with tiled roofs, lawns and garden paths; parks; a waterfront road with open blue water. Two-lane roads with worn asphalt, cracks, dashed lines, crosswalks, manholes, street lamps, benches and trees. Late dusk light: warm pools under the lamps, headlight cones, soft shadows.

Play:
- Walk, run, punch, shoot, and enter or leave any car. Car classes differ in speed, weight and grip, and show their name and the street on entry, for example "Brawler, Tannery Lane".
- Traffic keeps lanes and stops at junctions. Pedestrians stroll, panic and run.
- Tire marks, sparks, dents, smoke. Cars can go into the water.
- Weapon pickups glow on the pavement: "Pistol, 40 rounds", "Stutter Gun, 120 rounds". Keep violence cartoonish, no gore.
- Police respond to a wanted level of up to five siren icons. Losing them takes distance, time or a respray.
- Ringing payphones give out jobs: deliver a car, lose a tail, collect a package, beat the clock. Pay goes up with each one. First-time hint: "Ringing payphones have work".

Touch controls: a floating joystick wherever the left thumb lands. On the right, large translucent round buttons that change with context. On foot: fire with aim assist, swap weapon, enter car. Driving: brake, handbrake, horn, shoot, exit. Targets need to be big enough to hit without looking. Add haptics for crashes and shots, and support game controllers.

HUD: rounded minimap with a health bar beneath in the upper left; cash, pause, current weapon and ammo in the upper right. Orange arrows with distance in meters point to objectives. Bold condensed italic-feeling labels on dark slanted plates.

Save progress automatically. Respect the notch and home indicator. Hold 60 fps on a three-year-old iPhone by streaming and pooling city blocks.

Build it, run it in the simulator, play through the first job yourself, and fix whatever gets in the way: cars stuck on corners, blocked doors, unreachable phones.
~~~
