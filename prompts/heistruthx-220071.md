# Opus 5.6 video by @heistruthX

[Original post](https://x.com/heistruthX/status/2135258829378220071)

- **Author:** [@heistruthX](https://x.com/heistruthX)
- **Followers:** 6580
- **Posted:** 2026-12-22 14:19 (北京时间)
- **Metrics:** 1315 views · 55 likes · 6 reposts · 2 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Two videos show the same teardown brief; the post says GPT-6.3 Astra took 19 minutes and Opus 5.6 took 1h 6m, but the frames do not label which clip is which. The prompt covers the names, chapters, HUD and timecodes both share.

## 反推 prompt

~~~text
Build an 18- to 20-second cinematic teardown of a fictional mid-engine supercar, the VANGUARD RS. It sits on a circular workshop lift, comes apart system by system down to the chassis, then rebuilds itself and starts up. Real-time 3D in code, fully procedural, zero imported meshes. 16:9, plays automatically and is deterministic for a given time.

Car: low, wide and original in design. Glossy yellow paint with clearcoat, black canopy and trim, slim LED headlights, side intakes, a large rear wing, staggered dark multi-spoke wheels and yellow brake calipers. Underneath there must be real parts: two seats, steering wheel, V8 with intake and exhaust, transaxle, driveshafts, tubular frame, wishbones, coil-over springs, discs, fuel tank and floor.

Chapters, shown in a sequence list on the left:
01 Wheels, 02 Doors, 03 Lids, 04 Canopy, 05 Body, 06 Interior, 07 Engine, 08 Drivetrain, 09 Chassis, 10 Exploded, 11 Rebuild, 12 Start-up.

Removal must look mechanical. Wheels slide off along their axles, doors hinge before they leave, the canopy lifts in one piece, panels separate outward, the engine rises out. Parts move clear of frame or hover in order, and none pass through each other. In chapter 10 everything hangs in one aligned exploded view. The rebuild reverses the order in about two seconds, ending with the wheels. At start-up the lights come on, the rev counter leaps and the body shakes slightly.

Setting: a dark industrial bay with a round turntable, tick marks around its rim and faint floor markings. Overhead softboxes give long moving highlights on the paint. Charcoal and near-black, with yellow as the only accent.

Camera: a slow continuous orbit with a purpose at every chapter, low front three-quarter for the wheels, rear and side for the canopy, higher for the bare frame, back to the front for the finish. No random cuts.

HUD, like an engineering broadcast:
- top left: logo, "VANGUARD RS", "Mid-engine V8 · Teardown"
- top right: mass on lift, oil temperature, downforce, engine rpm and a status that switches from TEARDOWN to REBUILD
- right: a spec card per chapter with three values and a small plan-view outline highlighting the active parts
- lower left: large yellow chapter number, condensed uppercase title and one short line
- bottom: a timeline with chapter ticks, a mass curve that falls and recovers, timecode and "Next · Doors"
- footer: "Procedural model · 1 V8 · 2 seats · 4 wheels · 0 imported meshes"
- thin leader labels pinned to the moving parts

The mass reading must be the real sum of the parts still fitted, from about 1,640 kg down to the bare frame and back. Use condensed bold sans plus monospace, and keep small text legible at 1080p. Check every chapter for intersecting parts, labels over the car and gaps after the rebuild.
~~~
