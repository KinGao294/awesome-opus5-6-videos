# Opus 5.6 video by @profpicsou

[Original post](https://x.com/profpicsou/status/2135289314959302853)

- **Author:** [@profpicsou](https://x.com/profpicsou)
- **Followers:** 11567
- **Posted:** 2026-12-22 16:20 (北京时间)
- **Metrics:** 2798 views · 21 likes · 1 reposts · 5 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The six junctions, counters, final figures and disclaimers come from the frames; the name "Labo trafic", IDM model, zero dependencies and 30-second video come from the post. The simulator's control panel is not visible and is inferred.

## 反推 prompt

~~~text
Build "Labo trafic", an interactive road-traffic simulator that runs directly in the browser with zero dependencies, then use it to produce a 30-second vertical explainer in French on which junction blocks traffic the least.

Simulator:
- top-down 2D canvas, each car simulated individually with the Intelligent Driver Model (desired speed, safe time gap, acceleration, comfortable braking)
- six junction types on the same four-arm layout: Priorité à droite, Stop, Feux classiques, Feux adaptatifs et voies de gauche, Petit giratoire, Grand giratoire
- real right-of-way logic: gap acceptance at stops and roundabouts, signal phases with amber, conflict checks for left turns, no overlapping cars
- same demand and same random seed for every junction, so the comparison is fair
- controls for vehicles per hour, share per branch, turning mix, driver behavior and simulation speed; live figures for average wait, stopped cars and throughput
- a batch mode that averages many traffic situations without drawing

Visual design: strong cobalt-blue page, near-black rounded cards, mid-grey roads with thin white markings, rounded bold sans type. Cars are small rounded rectangles colored by speed: green moving, orange slowing, red stopped. Each card shows its name at the top and at the bottom a large count followed by "à l'arrêt", shifting green, orange, red as it grows.

Video, filmed from the live simulation:
1. Title "Quel carrefour bloque le moins ?", subtitle "Même trafic : 1 500 véhicules par heure. Mêmes conducteurs." Six cards in a 3 by 2 grid start together. Footer: "Six formes. Regardez les files se former."
2. Speed up. Red queues build on the priority, stop and signal cards while the roundabouts keep moving. A yellow outline marks the best: "Ici, le grand giratoire ne bloque presque jamais."
3. New title "La meilleure sur un terrain limité". Two larger cards, "Feux classiques" against "Giratoire de 48 m", start empty and fill.
4. The winner gets the yellow outline and two huge yellow results count in below: reduction in "d'attente" and in "de voitures à l'arrêt".
End with a small honest note: average of 18 traffic situations, limited extra land, one lane per branch, pedestrians, bikes and safety not scored, model not calibrated on a real junction.

Every number must come from the simulation. Keep motion simple: cards slide in, counters tick, no decorative effects.
~~~
