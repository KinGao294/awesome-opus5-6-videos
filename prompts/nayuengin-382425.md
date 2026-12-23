# Opus 5.6 video by @nayuengin

[Original post](https://x.com/nayuengin/status/2135350421338382425)

- **Author:** [@nayuengin](https://x.com/nayuengin)
- **Followers:** 9856
- **Posted:** 2026-12-22 20:23 (北京时间)
- **Metrics:** 2582 views · 40 likes · 4 reposts · 8 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post gives the rules (3v3 teapots pouring glaze, 90 seconds, kiln firing, kintsugi revival, everything generated in code); the look, HUD, map and result screen come from the frames. Three.js and exact tuning values are guesses.

## 反推 prompt

~~~text
Build a complete 3D browser game: a 3-vs-3 turf battle between living teapots that pour glaze. Use Three.js with everything generated in code: models, textures, animation, music and sound effects. No external assets. Work on it until it is finished and polished.

Concept: the arena is a giant ceramic plate floating on a calm celadon-green sea with a crackle-glaze pattern. Two teams, cobalt blue (瑠璃組) and vermilion red (柿組), have 90 seconds to cover the plate in their color. The team with more coverage wins.

Characters: small round Japanese teapots (kyusu) with big glossy eyes, a lid with a knob, a spout and stubby feet. They are unglazed cream clay that gets splashed with whichever color hits them. They pour and spray glaze from the spout, and move fast by sliding through their own color. When hit too much, a teapot shatters into shards, then comes back repaired with visible gold kintsugi seams. The player controls one with keyboard and mouse; the other five are AI that paint, chase and retreat.

Abilities: right-click for a lid ability, and F for 沸騰 (boil), a charged special with steam, a rattling lid and a large burst.

Arena: speckled off-white stoneware with a dark scrollwork rim. Obstacles and high ground are pottery: a huge upturned bowl with throwing rings, stacked plates, jars, vases, and plank ramps. Giant pots stand in the sea on the horizon.

Glaze: the key visual. It must look like thick wet liquid with raised edges, irregular splats, drips down vertical faces and sharp sky reflections. It paints persistently on every surface, including walls and objects.

HUD: round minimap of the plate at top left, a center timer in a dark circle flanked by three teapot icons per team, a small progress bar below, ability buttons at bottom right with key hints. Chunky, rounded Japanese lettering with thick outlines.

Match flow:
- opening: clay shards fly through the air as the 90-second timer appears
- last seconds: the timer turns red and the light warms toward sunset
- ending: the camera pulls up to a top view of the whole plate, both percentages count up (for example 45.4% vs 39.1%) and a 勝 stamp lands on the winner
- finally the plate is fired in a kiln and shown as a finished decorative plate

Style: bright, toy-like but physically rendered, soft clouds, warm sun, long shadows, gentle depth of field. Third-person camera with smooth follow. Keep it at 60 fps on a normal laptop.
~~~
