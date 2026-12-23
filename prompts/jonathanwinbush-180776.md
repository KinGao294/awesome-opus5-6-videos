# Opus 5.6 video by @JonathanWinbush

[Original post](https://x.com/JonathanWinbush/status/2135278631480180776)

- **Author:** [@JonathanWinbush](https://x.com/JonathanWinbush)
- **Followers:** 9979
- **Posted:** 2026-12-22 15:37 (北京时间)
- **Metrics:** 840 views · 22 likes · 0 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The castle, lighting and shot order come from the frames; the Cinema 4D modeling, Unreal Engine, Megascans and Niagara pipeline comes from the post. In the post, the author did the Unreal stage themself, so the finishing notes here describe the look to aim for.

## 反推 prompt

~~~text
Using the connected Cinema 4D session, model a complete medieval Scottish-style castle that I can bring into Unreal Engine for a short cinematic. You build the geometry in Cinema 4D through Python; I will finish it in Unreal with Megascans surfaces and Niagara effects. Prepare everything for that handoff.

Castle:
- Gatehouse: two round towers with battlements and arrow slits on either side of a pointed-arch gateway, a carved stone panel above the arch, a raised portcullis and heavy wooden doors.
- A long outer wall with a walkway, stepping up and down with the rocky ground.
- Inside the gate, a cobbled road climbs a grassy slope.
- Main keep: tall, plain and square, with a few small barred windows and a corbelled top.
- Great hall beside it with a steep slate roof, stepped gables and tall chimneys.
- A side entrance with outer steps and a stone parapet, and a second smaller tower at the far end.
- Iron wall torches at the gate, steps and battlements.

Modeling rules:
- Real-world scale in centimeters, plausible wall thickness, and interiors where the camera can see through openings.
- Uneven silhouettes: slightly leaning walls, chipped battlements, larger dressed stones at corners and arches, rubble at the base. Nothing perfectly straight.
- Clean geometry, sensible UVs, separate materials by surface (rubble wall, dressed stone, slate, wood, iron, cobbles), clear names, instances for repeated parts.
- Mark torch positions, ivy areas, puddle areas and chimney smoke points with named nulls.
- Export for Unreal with correct axes and pivots.

Target look in Unreal: a stormy evening. Heavy blue-grey clouds, steady rain, dark soaked stone with streaks and moss, ivy on the walls, wet cobbles reflecting the sky. The only warm light comes from torches and a few glowing windows. Chimney smoke bends in the wind and a small flag flaps on the keep. Slight film grain and a soft vignette.

Camera plan, about 20 seconds, like a low drone or a visitor arriving:
1. Low wide shot looking up at the gatehouse, torches burning on both sides, the keep behind. Push forward.
2. Fly through the arch, under the portcullis, toward the cobbled road and the light beyond.
3. Come around the side steps, with firelight on wet stone and the parapet sliding past close to the lens.
4. Rise to reveal the hall, the keep with one lit window and the far tower against the clouds.

Set these up as animated cameras in Cinema 4D so I can export them. Block out the whole castle first and show me each camera view. After I approve the proportions, add detail where those cameras actually look, and render a check image after each major pass.
~~~
