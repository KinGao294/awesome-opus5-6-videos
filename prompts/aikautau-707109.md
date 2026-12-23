# Opus 5.6 video by @aikautau

[Original post](https://x.com/aikautau/status/2135313625816707109)

- **Author:** [@aikautau](https://x.com/aikautau)
- **Followers:** 927
- **Posted:** 2026-12-22 17:56 (北京时间)
- **Metrics:** 63 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Hakodate map, red plane, paper-cut overlay, artwork card and flight controls come from the frames; the playable paper-cut map idea and OpenStreetMap credit come from the post. The mapping library and the details of each effect are inferred.

## 反推 prompt

~~~text
Build a playful browser app called Sorato: fly a little red propeller plane over a real 3D map and discover the places where I made hand-cut paper maps. Japanese interface, desktop and mobile. Start in Hakodate, over the star-shaped fort Goryokaku.

Map: real OpenStreetMap streets, buildings and water with elevation data, styled like a bright papercraft model. Cream land, white roads, thousands of small extruded buildings in white, terracotta and pale blue, fresh green parks, glowing turquoise rivers and moats, deep blue sea with a light shoreline edge. Distant blocks dissolve into pale blue haze. Always show the required credits for elevation data and "© OpenStreetMap contributors".

Plane: a toy-like red aircraft with white wing bands and a spinning propeller, seen from behind and above. It banks into turns, bobs lightly and casts a soft shadow. Steer by keyboard, drag or touch; autopilot tours the stops, with a clear "停止" button.

Paper-cut moment: near a stop, the camera rises to a straight-down view. A square of the city lifts out of the map as a sheet of off-white paper, streets left as thin strips and blocks cut away, with real thickness and a drop shadow. It floats above the matching streets so the viewer can compare it with the live map, then settles back.

Artwork card: a cream dialog titled "切り絵の地図" with previous/next arrows and "1 / 17". On the left, a photo of the real piece held in a hand against blue; on the right, number and year, the title "五稜郭" in an elegant Mincho face, place, artist and a short description. Actions: "飛行マップと見比べる", nearby map chips, a large teal "飛行に戻る" button, and links to details and to order a map of any place. Use my supplied photos; never invent artworks.

Flight UI: floating white rounded controls. Logo and stamp-book location at top left; sound, camera and help at top right; round compass minimap with stamp progress at lower left; altitude with plus and minus at lower right; at bottom center, four circular presets for day, sunset, night and sea, plus layers. A numbered red pin marks each artwork.

Effects: soft clouds, sparkle and a stamp animation on discovery, smooth light changes between presets. Camera moves should ease over 1.5-2 seconds and never cause motion sickness. Stream tiles progressively, keep 60 fps on a recent phone, and offer reduced motion.
~~~
