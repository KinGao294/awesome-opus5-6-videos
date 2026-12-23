# Opus 5.6 video by @Borcioo

[Original post](https://x.com/Borcioo/status/2135285190453027152)

- **Author:** [@Borcioo](https://x.com/Borcioo)
- **Followers:** 2
- **Posted:** 2026-12-22 16:03 (北京时间)
- **Metrics:** 2 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The desert, trucks, dust, start gate, telemetry panels and HUD come from the frames; the browser target and iterative one-night build come from the post. The physics details and Three.js are inferred.

## 反推 prompt

~~~text
Build "Trophy Truck", a desert off-road racing sim that runs in the browser. Three.js/WebGL, all vehicles, terrain and effects generated in code. I will test-drive and give feedback, so get a drivable truck first, then the race.

Vehicle: a long-travel trophy truck with an exposed roll cage, big knobby tires, roof light bar, headlights and red tail lights. Simulate each wheel separately: raycast or spring-damper suspension with long travel, load transfer, tire slip, torque curve, automatic gearbox with a manual option, handbrake. The body should squat, dive and roll, and the truck should slide on loose ground without feeling like ice.

World: a wide open desert at sunset. Low orange sun on a hazy horizon, pink and violet streaked clouds, soft distant ridges, gravelly red-brown ground with small stones, dry shrubs and gentle dunes. Long raking shadows. Headlights throw visible warm pools on the dirt.

Dust is the signature effect: each driven wheel kicks up thick orange dust that hangs, widens and catches the backlight. Trucks ahead should partly blind you. Leave persistent tire tracks in the dirt.

Race: a closed winding circuit marked by red and white stakes and small cones, with a truss START / FINISH gate carrying a checkered banner. Several AI trucks start in a pack, follow a racing line, avoid each other and make mistakes. Track laps, position, gates, last and best time, with a key to return to the last gate.

HUD: small and functional. Bottom right: gear, green rev bar, speed in km/h, steering wheel indicator, throttle and brake bars. Bottom left: circuit outline with the truck's position. Top right: position, lap, time. Top left: a toggleable monospace telemetry panel with per-wheel load, suspension, slip and surface, plus the key list. Add a second debug panel with scripted test maneuvers (figure eight, brake test, jump, slalom) so handling can be checked repeatably.

Cameras: low chase cam that lags and widens with speed, high, free, and a fixed trackside view. Engine, gravel and suspension audio synthesized from the live physics values. Hold 60 fps with the full field on screen.
~~~
