# Opus 5.6 video by @najemwehbe1

[Original post](https://x.com/najemwehbe1/status/2135319468490322301)

- **Author:** [@najemwehbe1](https://x.com/najemwehbe1)
- **Followers:** 0
- **Posted:** 2026-12-22 18:20 (北京时间)
- **Metrics:** 12 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The portrait game view, astronaut, black hole, HUD and warning text come from the frames; the bike-pedal concept, keyboard prototype and Blender-built astronaut come from the post. Exact scoring and difficulty rules are inferred.

## 反推 prompt

~~~text
Make a portrait 9:16 arcade game prototype for an exercise bike: your legs are the jetpack. An astronaut flies away from a black hole, and if you stop pedalling it catches you. One run lasts 60 seconds. Runs in the browser, keyboard for now, with the input layer separate so a real cadence sensor can replace it later.

View: fixed third-person camera from behind and above. The astronaut is in the middle of the screen flying up toward a dark vanishing point. The black hole fills the bottom of the frame and rises toward the player.

Colour: only black, deep crimson, hot red and white, plus electric violet used solely for the player's energy (thruster flames, boost bar, suit trims).

Astronaut: write a Blender Python script that builds and exports it. White-and-charcoal suit seen from the back, domed helmet, a ribbed central pack with a glowing white strip, two large round turbines with blue fan blades and riveted rims, violet jets below them, ridged boot soles. The legs pedal in the air at the player's real cadence, and turbine speed and flame length follow the same value.

World: radial red speed streaks, stars, and dashed white lane lines converging in the distance. Five lanes. Streak speed scales with effort.

Black hole: a pure black disc with a thin bright rim, surrounded by swirling bands of red and white light in fine strands. It bends the lane lines near its edge. When it gets close, the glow grows, the screen shakes and the sound drops low. When it wins, the rings close over the astronaut.

Mechanics:
- pedalling (tap or hold Up) creates thrust. The gap to the hole is shown as a small bracket under the boots with metres, such as "17 m". Slow down and the hole climbs.
- Left/Right changes lane. Asteroids come down a lane, announced by a red lane strip with downward chevrons. A hit costs distance.
- steady pedalling fills the boost bar. When it is full the button turns white. Two charges shown as diamonds, one press gives a violent surge.
- in the last 15 seconds the hole speeds up: "POINT OF NO RETURN" in big red condensed caps, with "Pedal!" below.
- score grows with distance and near misses.

HUD: tall condensed white numerals, TIME top left counting down, SCORE top right. Three black rounded buttons at the bottom: LEFT, BOOST, RIGHT. Everything readable from a bike saddle two metres away.

Synthesize all sound: turbine whine tied to cadence, sub rumble tied to the hole's distance, chevron alarm, boost blast, and a heartbeat near the end. Hide the HUD for the escape or swallow finale, then show the score.
~~~
