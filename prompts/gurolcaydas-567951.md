# Opus 5.6 video by @gurolcaydas

[Original post](https://x.com/gurolcaydas/status/2135268971146567951)

- **Author:** [@gurolcaydas](https://x.com/gurolcaydas)
- **Followers:** 1741
- **Posted:** 2026-12-22 14:59 (北京时间)
- **Metrics:** 371 views · 5 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The chord page, 3D hand viewer, finger badges and view buttons come from the frames; that the feature was added to the site with Opus 5.6 comes from the post. The framework, hand rig approach and chord data format are guesses.

## 反推 prompt

~~~text
Add an interactive 3D hand-position viewer to the chord pages of my guitar tab website, so learners can see exactly how each chord is fretted.

EXISTING SITE STYLE
Near-black background with a faint violet tint, white rounded sans-serif type, lavender chord names, dark rounded cards, purple highlight for active controls. The chord index has large cards for common chords (Am, C, G, Em, D, A, E, Dm, F, Bm), then rows of small chips grouped by root note. Clicking a chord opens its page. Match this style.

THE VIEWER
Place a "3D hand position" section below the 2D chord diagrams.
- Tabs above the canvas pick the voicing, with the fret pattern in small grey text: "Open position 022000", "Barre x79987".
- A wide rounded canvas shows the headstock and neck of an acoustic guitar: warm honey wood, dark fretboard, metal frets, inlay dots, white nut, six strings of differing thickness, tuners with cream buttons.
- A stylized but anatomically believable left hand in a purple sleeve holds the chord: smooth skin, visible nails, natural knuckle bends, thumb behind the neck.
- Colored numbered badges float over the fretting fingers (1 index, 2 middle, 3 ring, 4 little), e.g. magenta 2 and green 3 for Em. They always face the camera.
- Round buttons at the top right: play sound, zoom in, zoom out.
- Buttons under the canvas: "From the front", "Player's view", "From behind (thumb)", and a "See-through hand" toggle.
- Helper text: drag to turn it; the model shows a left hand; yours doesn't have to match exactly, whatever is comfortable and sounds clean is right.

BEHAVIOR
- Generate the pose from chord data (string, fret, finger, barre) with inverse kinematics, so it works for every chord. Fingertips land just behind the fret, touch the string, and never pass through the neck or each other. Unused fingers hover relaxed.
- View buttons glide the camera over about 600 ms. Dragging orbits freely with damping.
- See-through mode fades the hand to translucent so the strings, fretboard and thumb placement are visible.
- Changing the voicing morphs the hand smoothly along the neck.
- The sound button strums the chord and vibrates the strings slightly.

Use Three.js, soft studio lighting with a faint violet glow behind the neck. Lazy-load the viewer, support touch, and keep it smooth on phones. Test open, barre and four-finger chords from every view and fix any clipping.

RECORDING
Capture a demo: hover the chord index, open Em, drag the neck around, switch to the front view, then the view from behind with the see-through hand on.
~~~
