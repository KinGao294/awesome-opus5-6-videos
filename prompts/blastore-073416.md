# Opus 5.6 video by @Blastore

[Original post](https://x.com/Blastore/status/2135279728278073416)

- **Author:** [@Blastore](https://x.com/Blastore)
- **Followers:** 185
- **Posted:** 2026-12-22 15:42 (北京时间)
- **Metrics:** 32 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character, control panel, poses and movement clips come from the frames; the post says it began with a reference image and took a couple of hours of agentic loop work. The engine and file formats are assumptions.

## 反推 prompt

~~~text
Turn my reference image into a rigged, real-time 3D character and build a browser-based character studio around it. Work in a loop: build, take screenshots from fixed cameras, compare with the reference, fix the largest difference, repeat.

Character: "Faith", an adult athletic woman in a stylized semi-realistic anime look. Chin-length teal-grey bob with separate strands and pointed bangs, white ribbon bows on both sides, small hoop earrings, defined brows and natural skin shading. Fit, muscular build. She wears a mint sports top with a white side panel, dark navy training leggings with fabric sheen and seams, and white sneakers. Anatomy must stay natural in every pose, especially shoulders, elbows, hands and knees.

Viewport: neutral pale grey studio with a subtle floor grid and one soft directional shadow. Camera shortcuts along the top: Full body, Face, Side, Back, Three-quarter. Free orbit and zoom. A slim playback bar at the bottom with scrubbing, time and speed.

Control panel: fixed dark navy column at right, small white type, rounded buttons, mint for the active state. Name at top with Undo and Reset all. Tabs:
- Animate: Idle, Walk, Start walking, Sneak walk, Run, Wave, Head turn check. Still poses: Standing, Sitting, Hand to face, Body twist, Fist, Mid-stride, Arms forward, T-pose. Expressions: Neutral, Soft smile, Smile, Talking, Laugh, Surprised, Sad, Angry, Eyes closed, Wink. Toggle for automatic blinking.
- Pose: collapsible groups for head and neck, body, each arm, hand and leg, and hair, with sliders that add to the current clip. Double-click resets a slider. Save this pose.
- Face, Clothes and Look: facial proportions, garment colors, materials and lighting.

Movement: hold W, A, S or D to walk her around, Shift to run, release to return to idle. Blend clips over about 0.2 seconds, plant the feet without sliding, and turn the body before accelerating. Hair, ribbons and loose fabric follow with light spring physics.

Demo recording: natural walk toward camera, cut to a face close-up with eyes closed and hand to chin, adjust the head sliders, then a side-view run. Test every pose for skin or clothing intersections, and keep controls responsive at 60 fps.
~~~
