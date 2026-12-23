# Opus 5.6 video by @MelihKarakelle

[Original post](https://x.com/MelihKarakelle/status/2135292909834399799)

- **Author:** [@MelihKarakelle](https://x.com/MelihKarakelle)
- **Followers:** 36126
- **Posted:** 2026-12-22 16:34 (北京时间)
- **Metrics:** 12243 views · 88 likes · 4 reposts · 60 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The bridge, periscope, deck gun and HUD come from the frames. The Silent Killer title, no ready-made assets, the 15 m periscope limit and five US/UK/German missions come from the post. The author says the real prompt is in the replies; this is an independent reconstruction, not that text.

## 反推 prompt

~~~text
Build "Silent Killer", a WWII submarine hunting game for the browser. One self-contained web project, real-time 3D, no ready-made assets: generate every model, texture and sound, and research and choose the ocean, sky and post shaders yourself.

CAMPAIGN
Five missions in five different waters, split between American, British and German submarines. Each has its own time of day, weather and objective, for example "Sink 15,000 tons of shipping" at night under a moon, or "Sink two liners" at sunset. Show the objective and progress at top left.

VIEWS
1. Bridge: standing on the conning tower looking over the narrow bow, wet steel, binocular mount and brass compass dial in the foreground.
2. Periscope: circular view in a black mask, fine crosshair with degree marks, zoom levels. Only available at 15 m depth or shallower.
3. Deck gun: looking over the barrel through a ring sight, range ladder at the side, a loading bar between shots.

SIMULATION
- Freighters, troop liners and escorting destroyers sail in convoy with range, course and speed.
- Locking a target builds a firing solution as a percentage; an orange aim mark shows where to fire so the torpedo meets the ship.
- Numbered torpedo tubes with reload, limited torpedoes and gun rounds, battery drain underwater, hull damage.
- Detection moves from Undetected to Hunted. Destroyers turn in, search and drop depth charges. Short crew lines appear: "They have found us".
- Time compression x1, x2, x4, x8.

LOOK
Physically believable sea reaching a clean horizon, with a long moonlit glitter path or warm sunset reflections. Volumetric-looking clouds, silver at night and peach at dusk. Restrained film grading, light haze over distant ships.

HUD
Thin white type on near-black translucent panels, amber accents, red only for danger. Compass tape at top; round radar/bearing dial on the left; engine telegraph dial with knots at bottom left; torpedoes, gun rounds, battery and hull at bottom right beside a vertical depth gauge with ordered depth. Bracket each contact with name and distance. Target data card at top right.

Keys: A/D turn, Q/E depth, F lock, Space fire, X raise or lower scope, G gun, mouse to look. Show only the hints relevant to the current view. Include pause, mute, mission select and debrief.
~~~
