# Opus 5.6 video by @travelerkitty

[Original post](https://x.com/travelerkitty/status/2135280597111054821)

- **Author:** [@travelerkitty](https://x.com/travelerkitty)
- **Followers:** 1066
- **Posted:** 2026-12-22 15:45 (北京时间)
- **Metrics:** 75 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The climber, cliff, workout HUD and webcam pose overlay come from the frames; turning Olympic ring routines into a climbing game, and this being version two, come from the post. The mapping from reps to height is inferred.

## 反推 prompt

~~~text
Build a mobile-first web app that turns a gymnastic rings workout into a climbing game. My phone camera watches me train, and every completed set takes my climber higher up a sea cliff. Portrait layout.

Scene: a stylized but richly lit 3D world. A tall red-brown sandstone cliff with deep carved texture, small caves, tufts of grass and nesting birds fills the right side. Below and to the left is a calm turquoise sea with sun glitter, under hazy golden late-afternoon light. The world should get different as I climb: water, ledges, clouds, summit.

Climber: a lean, muscular man in side view with a slightly caricatured, sculpted look. White sleeveless shirt with a red and a green stripe, mustard trousers, black belt with a teal chalk bag, dark climbing shoes, short black hair and a red headband whose tails stream in the wind. He hangs from two wooden gymnastic rings on long teal straps that run up out of frame. He copies the exercise I am doing: false-grip hang, support hold with locked arms, tucked L-sit, ring rows, dips. While I rest he swings loosely. Use proper inverse kinematics so hands stay on the rings and straps stay taut.

Camera tracking: run pose detection on the device (MediaPipe or similar), never upload video. Show a small mirrored preview at bottom left with a skeleton overlay on shoulders, elbows and wrists. Its border and label give the state: "I see you" when I am in frame, "Counting" with a green skeleton when my form is correct. The timer runs only while the hold is valid. Raising both arms overhead for one second starts the next set early, so I never have to touch the phone.

HUD in large cream condensed bold type, readable from three meters away:
- top left: total height "6 ft", with "+6 ft today" beneath, then a giant countdown such as "14s" and the exercise name "False-grip hang"
- bottom: "Set 2 of 2: 15 seconds" and one coaching cue, for example "Arms locked, rings turned out, shoulders pushed down"
- one dark button: "Skip set", or "Start now" during rest
- during rest: "Rest", the countdown and "Next: 12 seconds"
- right edge: a slim vertical meter with a red target line showing progress in the hold
- pause at top right

Progress: a finished set triggers a pull upward on the straps and adds feet to a height that is saved between days. Provide beginner, intermediate and advanced routines with editable sets, hold times and rest. Spoken countdown and cues, haptics, and a mode without camera using timers only. Respect safe areas so no text is cut off or covered by the preview.
~~~
