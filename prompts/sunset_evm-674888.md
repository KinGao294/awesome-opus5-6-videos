# Opus 5.6 video by @sunset_evm

[Original post](https://x.com/sunset_evm/status/2135321528564674888)

- **Author:** [@sunset_evm](https://x.com/sunset_evm)
- **Followers:** 1678
- **Posted:** 2026-12-22 18:28 (北京时间)
- **Metrics:** 56 views · 1 likes · 0 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Both panels share the same HUD, car and Provence setting, which suggests a very detailed common prompt or reference image; the post confirms the same prompt was used for Opus 5.6 high and Astra 6.3. Reconstructed from what the two versions have in common.

## 反推 prompt

~~~text
Build a playable third-person driving game in the browser with Three.js: a relaxed golden-hour drive through the rose fields of Provence. All assets procedural. It should look like a warm, painterly adventure game with a finished interface.

Car: a rounded vintage two-door in powder blue, curved roof, bulging fenders, chrome bumpers, round red tail lights, French-style number plate. Brown leather suitcases are strapped to a chrome rack at the back. Soft suspension, slight body roll, steering front wheels, pale dust rising from the tires.

World: a winding dirt road with wheel ruts and grassy verges between dense rows of rose bushes in pink, coral, red and cream. Rolling hills, vineyards, olive trees, tall dark cypresses, stone farmhouses with terracotta roofs and shutters, split-rail fences, hand-painted wooden signs pointing to "GRASSE" and "ROUTE DES ROSES". Hazy blue ridges fade into a peach and cream sky with brushed clouds. Low warm sun, long shadows, atmospheric haze.

Mission, "ROUTE TO GRASSE":
- Collect Rose Oil Samples (0/3): drive to three marked harvest points in the fields
- Deliver harvest to Distillery: unlocks after the third, with a live distance
Floating map pins show name and distance in meters. Completed items get a check and dim. End with a short arrival moment at the distillery and an option to keep driving.

HUD:
- top left: dark translucent objective card
- top center: slim compass strip with a gold destination pin
- top right: "4:15 PM · Golden Hour" and a now-playing line, "La Vie En Rose – Radio Provence". Compose an original accordion waltz for it, do not reproduce the real recording
- bottom left: round vintage paper-style minimap with N/E/S/W studs, road, car icon and pins, with a cream tag "PROVENCE • ROSEGARDEN TRAILS"
- bottom right: a black-and-cream analog speedometer to 80 with red needle, gear, digital speed and odometer, overlapped by a small fuel gauge

Controls: WASD or arrows, Space for handbrake, C to cycle cameras, R to reset. Cameras: chase, low cinematic close to the ground, and hood view looking over the blue bonnet. Show the camera name briefly in a small pill. Movement between them is smooth and the chase camera lags slightly in corners.

Audio: engine tied to RPM and gear, gravel, wind, cicadas, and the radio.

Density of flowers matters most, so use instanced bushes with level of detail and wind sway, no visible pop-in, 60 fps. Drive the full mission yourself, and confirm all three samples can be reached, the pins match the minimap and the text is legible at 1080p.
~~~
