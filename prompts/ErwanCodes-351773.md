# Opus 5.6 video by @ErwanCodes

[Original post](https://x.com/ErwanCodes/status/2135353247724351773)

- **Author:** [@ErwanCodes](https://x.com/ErwanCodes)
- **Followers:** 63
- **Posted:** 2026-12-22 20:34 (北京时间)
- **Metrics:** 7 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. "One prompt, one HTML file", per-pixel light bending, time dilation and sound come from the post; the French HUD, probe and title "Dernière orbite" come from the frames. Mission rules and controls are partly inferred.

## 反推 prompt

~~~text
Build a black hole game in a single HTML file. No libraries, no external files. Interface in French, title "Dernière orbite". Sound included, generated with Web Audio.

Rendering: a WebGL fragment shader that traces a curved light path for every pixel through Schwarzschild spacetime. I want the real effects, not a painted picture: black shadow, thin photon ring, the far side of the accretion disk lifted over the top and folded underneath, and background stars smeared into arcs. The disk is made of fine turbulent filaments, from white-hot near the centre through gold to dark red outside, and the side rotating toward us is clearly brighter. Dense starfield with faint grey-violet nebula.

Game: I pilot a small probe-ship seen from behind, with a grey cylindrical body, two solar panels, engine nozzles and tiny navigation lights. Fly through orbits using limited fuel and collect five lost probes, then escape. Gravity really pulls: low orbits are fast and save fuel, but going too deep needs more thrust than the engine has. Crossing the horizon ends the run.

Time dilation is the key idea: the closer I get, the faster Earth's clock runs compared with mine. Show both clocks and make the final score the time that passed on Earth.

HUD, small translucent black panels, thin white sans-serif:
- top left: "Distance à l'horizon" in millions of km and Schwarzschild radii, "Vitesse" in km/s and % of light speed
- top right: "Temps du vaisseau", "Temps sur Terre" and the current ratio
- bottom left: "Carburant" and "Gravité / poussée max" as bars
- bottom centre: target probe, distance, relative speed, "En rapprochement"
- bottom right: orbital mini-map with predicted trajectory
- top centre: five mission segments in mint green

Flow: title over a slow drift past the disk, short instructions, play, then a result screen. Camera follows smoothly and tilts toward the hole as gravity rises.

Audio: a deep drone that gets lower and louder near the horizon, engine rumble, docking tone, warning pulse. Adapt render resolution to hold 60 fps, and support mouse, keyboard and touch.
~~~
