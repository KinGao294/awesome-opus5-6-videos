# Opus 5.6 video by @SangHuynhXuan

[Original post](https://x.com/SangHuynhXuan/status/2135345350231957929)

- **Author:** [@SangHuynhXuan](https://x.com/SangHuynhXuan)
- **Followers:** 72
- **Posted:** 2026-12-22 20:02 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The mobile site, its copy, sections and visuals come from the frames; the post says an existing website was recreated in one prompt. The original site is not named, so the layout below describes only the result, and the mechanics between sections are inferred.

## 反推 prompt

~~~text
Rebuild the landing page for my fishing game "Sea Calling" as one scroll-driven 3D experience. Mobile first, and it must run smoothly in a phone browser. The whole page is a single dive: scrolling takes the visitor from the sky above the boat, through the surface, down to the reef, and back up.

HEADER
Fixed, dark navy fading into the scene. Leaping-fish app icon, "Sea Calling" in a warm cream slab serif, a gold-rimmed pill with an orange orb that toggles "Music on / Music off". Below it a row of links: How to play, Waters, Tackle, Fish Book, Modes. A thin gold scroll indicator on the right edge.

SECTIONS
1. Surface: bow of a weathered wooden boat seen from the angler's seat, dark green water with rippling reflections, fishing lines running into it.
2. Below the boat: "You are below the boat now." A coral reef in violet and blue light with sandy floor, moving caustics, corals and anemones in many shapes, and several species of fish swimming their own paths at different depths. This is live 3D, not a video.
3. Waters: change the location and the weather. Buttons for Sunrise Harbor, Mossy Rocks, Sunset Reef and others, and a second row for Clear, Dusk, Glowing night, Storm. The sky, light, water color and one-line description change with the choice ("Big tide: bigger and warier fish"), plus a "Visit this water" link. Half the screen is above water, half below, with a wobbling waterline and droplets on the lens.
4. Tackle: "13 baits, and every fish is picky." A grid of gold-framed tiles with realistic lures. Tapping one highlights it in red and drops it on a line into deep dark blue water, where it sinks with its own wobble.
5. Fish Book and Modes, then a clear call to play.

VISUAL STYLE
Painterly realism: rich brushy textures on boat, clouds and rocks, realistic fish. Buttons look like lacquered game plaques, dark green or red with gold borders, corner studs and small wave ornaments. Cream text straight on the scene, no white cards.

MOTION
Scroll position drives one continuous camera path with soft inertia. Crossing the surface needs a real moment: water washes over the lens, sound becomes muffled, the color shifts from warm to blue. Fish react a little to touch. Section text fades in only when the camera settles.

PERFORMANCE
Compressed textures, instanced corals, capped pixel ratio, lazy-loaded sections, no layout jump when the browser bar collapses, reduced-motion fallback. Music starts only after a tap.

Do it in one pass, then check every section at 390 px wide and on desktop.
~~~
