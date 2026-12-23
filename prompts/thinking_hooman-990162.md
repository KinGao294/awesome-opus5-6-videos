# Opus 5.6 video by @thinking_hooman

[Original post](https://x.com/thinking_hooman/status/2135271324276990162)

- **Author:** [@thinking_hooman](https://x.com/thinking_hooman)
- **Followers:** 0
- **Posted:** 2026-12-22 15:08 (北京时间)
- **Metrics:** 6 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The canyon, wingsuit, gates and HUD come from the frames; the single HTML file, Three.js, Web Audio and the 14-minute build time come from the post. Exact controls and scoring rules are inferred.

## 反推 prompt

~~~text
Build a wingsuit canyon flying game in one HTML file. Three.js for graphics, Web Audio for all sound, no game engine, no external models, textures or audio files. It should be fun within ten seconds of loading.

World:
- A deep, winding canyon about 1.6 km long. Tall layered rock walls with cracks and ledges, mossy grass slopes at the base, and pine trees clinging to the cliffs.
- A fast turquoise river below with white foam, dark boulders and rapids that follow the canyon's curve.
- Several waterfalls down the walls, with mist where they land. Hazy blue-grey distance, distant peaks, overcast light with patches of warm sun on the rock.

Player: a pilot seen from behind in a red, black and white wingsuit with "SLIPSTREAM" across the back. Fabric ripples with speed, arms and legs adjust as you steer, and thin white trails stream from the wing tips when boosting.

Flight:
- Mouse or arrow keys to bank and pitch, with W/S supported, and Space to boost.
- Real energy trade: diving gains speed, pulling up spends it. Banking turns the flight path. Typical speed 170 to 220 km/h.
- Flying close to rock without touching refills boost and gives points. Hitting rock, trees or water ends the run with a quick slow-motion crash and an instant restart.

Course: 12 glowing yellow ring gates placed along a flowing line, the next one bright and later ones faint. Passing through gives a pulse of light, a chime and "GATE CLEARED". Missing one costs score but does not stop the run. The finish shows time, gates, score and best result.

HUD, white and orange bold italic sans, placed at the edges: gates "3/12" and score at top left; meters to go with a thin progress line, distance to next gate, and P Pause / M Mute at top right; large speed in km/h at bottom left; boost bar at bottom right that reads "BOOSTING" in use. Short prompts such as "PULL UP" when too low.

Camera: chase view with smooth lag, slight roll into turns, wider field of view and mild shake at high speed.

Audio: synthesized wind that rises with speed, river noise by height, waterfall whoosh panning past, gate chimes and a light rhythmic pulse.

Play through the entire course yourself, confirm every gate is reachable, and keep 60 fps on a normal laptop.
~~~
