# Opus 5.6 video by @codewzada

[Original post](https://x.com/codewzada/status/2135292101470675233)

- **Author:** [@codewzada](https://x.com/codewzada)
- **Followers:** 2461
- **Posted:** 2026-12-22 16:31 (北京时间)
- **Metrics:** 436 views · 3 likes · 1 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The sampled frames are heavily compressed; a running avatar, a truck at 59 speed, a minimap, objective text and a "Tea counter" interior can be made out. Roblox and the joint use of Astra 6.3 and Opus 5.6 come from the post; the setting's story and mechanics are inferred.

## 反推 prompt

~~~text
Build a playable open-city Roblox experience in Luau, set in a neon Japanese-inspired district at night. The core loop is travel: move through the city on foot or by vehicle, reach marked shops and use what is inside them. Provide the full Studio project structure with server, client and shared modules.

City: long wide avenues between dense mid-rise blocks, stacked signs, awnings and shop lights in cyan, red, magenta and white, under a deep blue-violet sky. Raised sidewalks, road markings with yellow edge lines, crossings, barriers and overhead structures. Generate blocks from modular kits with varied facades, and use StreamingEnabled so it runs on phones.

Movement:
- On foot: third-person run and sprint, with a stamina bar at bottom left. Sprinting leaves a bright yellow energy trail behind the avatar and widens the field of view slightly.
- Vehicle: a small boxy teal utility truck with red tail lights. Arcade handling, suspension bounce, light trails from the tail lights at speed, and a speed readout with a small gauge at bottom center.

HUD: rounded minimap at top left showing streets, the player arrow and a cyan route line. Beneath it, a dark card naming the current destination and distance. Compact action buttons at right, a small hotbar at lower right. Dark translucent panels, thin cyan accents, no clutter over the center.

Interiors: seamless walk-in shops. Make one complete: a tea shop with cream walls, navy counters, orange shelf trim, a sink, and a big sign reading お茶 / "Tea counter", plus a smaller "お茶 TEA" stand on the counter. Approaching the counter opens a "Galley cupboard" storage panel with item slots, a selected-slot outline and a capacity bar. Items can be moved between it and the player's inventory, validated on the server.

Polish: smooth camera handoff between running, driving and interiors; footsteps, engine pitch by speed, city ambience, shop chime. Keyboard, gamepad and touch input. Test with multiple players, check that storage cannot be duplicated, and fix any truck collision snags before calling it done.

Show it with a short run: sprint down the avenue, drive the truck, sprint again, then enter the tea shop and open the cupboard.
~~~
