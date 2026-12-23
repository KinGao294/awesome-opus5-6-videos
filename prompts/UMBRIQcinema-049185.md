# Opus 5.6 video by @UMBRIQcinema

[Original post](https://x.com/UMBRIQcinema/status/2135344902066049185)

- **Author:** [@UMBRIQcinema](https://x.com/UMBRIQcinema)
- **Followers:** 0
- **Posted:** 2026-12-22 20:01 (北京时间)
- **Metrics:** 2 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Water, rider, islands, spray and camera are read from the frames; the one-hour budget, no-engine rule and browser target come from the post. Controls and scoring are not visible and are my assumptions.

## 反推 prompt

~~~text
Build a playable big wave surfing game that runs live in the browser. No game engine and no downloaded assets: write the renderer, water, physics and rider yourself in raw WebGL and JavaScript. Take about an hour, and spend most of it on the wave.

THE WAVE
- A huge travelling wall of deep teal water that stretches across the horizon, with a clean, thick lip. Sunlight passes through the upper part of the face so the crest glows turquoise while the base stays dark navy.
- Define the wave as a math function of position and time. Rendering, board physics and spray all sample that same function, so the board never floats or sinks through the surface.
- Layer smaller chop, wind ripples and drifting foam patches on the open water. Behind the break, leave rough whitewater.

THE RIDER
- A small shirtless surfer in dark shorts on a white and red board, low stance, arms out, leaning into every carve. Keep them small in frame so the wave feels enormous.
- The board accelerates down the face, loses speed on the flat, and turns by leaning. Hitting the lip fast launches the rider high into the air for spins; bad landings are wipeouts.
- Arrow keys or A/D to carve, down to tuck, space to jump, R to restart.

SPRAY
The tail throws a long, dense plume of fine mist that drifts, thins out and catches the sun. Show a faint rainbow in it when the sun is behind the camera. Leave a churned white trail on the water. Droplets land on the lens, refract the scene and slide away.

SETTING
Tropical coast in late afternoon: steep, jagged green mountains behind a line of white surf, small rock islets offshore, sculpted cumulus clouds in a saturated blue sky, thin streaky cirrus around a low warm sun. Facing the sun, the sea turns to bright silver glitter with soft haze on the horizon.

CAMERA
A chase camera like a drone, low and wide, trailing behind and to the side. It lags on hard turns, rolls slightly with the carve, widens with speed and swings around so the light changes from blue side light to full backlight. On a big air it stays near the water and lets the rider become a silhouette against the sun.

Finish with filmic tone mapping, light motion blur, restrained bloom. Keep the ride free of HUD clutter. Target 60 fps on a normal laptop and scale resolution down before dropping frames.
~~~
