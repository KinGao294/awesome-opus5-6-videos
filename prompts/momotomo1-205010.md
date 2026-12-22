# Opus 5.6 video by @momotomo1

[Original post](https://x.com/momotomo1/status/2135245339733205010)

- **Author:** [@momotomo1](https://x.com/momotomo1)
- **Followers:** 2,487
- **Posted:** 2026-12-22 13:25 (北京时间)
- **Metrics:** 527 views · 8 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The robots, blue and red eyes, the house in the rain and the cat are read from the frames; about 3,200 lines of C++ for picture and effects, music from Suno and cat sounds in C++ come from the post. The plot between the frames is my interpretation.

## 反推 prompt

~~~text
Make a cinematic demo film in C++. Image and sound effects must come completely from your own code: renderer, models, animation, rain, all sounds including the cat. No engine, no asset files. I supply only a music track made in Suno; cut the film to it. About 90 seconds, 2.39:1 picture inside 1920×1080, no dialogue and no text.

Story: thousands of identical household robots roll off the line. One of them gets a home, and a cat. When all the others are switched to obedience, that one remembers.

Robot: slim humanoid with white, glossy shell plates, black joints and cables at the neck, a narrow calm face with nearly closed lips, a vertical light strip on the chest, and a transparent skull through which a glowing brain of fine fibers can be seen. Eyes are luminous rings that light up the cheeks around them. Blue means it is itself, red means it is controlled. The face never changes; feeling comes only from posture, head movement and light.

Cat: small, slender, synthetic too, with fine glowing lines in the ears, but with completely real cat movement.

Scenes:
1. Factory. Endless rows of robots beneath rows of white ceiling lights. Slow push toward one face in the front. Eyes come on, blue. Behind it, blurred, hundreds of others.
2. Night, rain. A brick house with a warm lamp beside the door. The cat sits in the lit window. The robot stands outside the open door. A few short moments of life together.
3. The change. The same face, now in rain against a gray sky with a floodlight behind it: the eyes turn red. Red spreads backward from robot to robot, row by row.
4. A wide wet square at night with red lane markings. The army stands in rank and file, motionless. The cat walks alone through the legs.
5. One robot with a blue brain steps out of line, kneels slowly and holds out its hand. The cat comes, sniffs, and presses its head against it. Around them, everybody stands still. Then one pair of eyes in the background turns from red to blue. Cut to black. A quiet meow.

Look: cold gray and black, blue against red, and warm lamp light only at the house. Filmic contrast, anamorphic flares used sparingly, shallow depth of field, wet asphalt with true reflections, rain as fine streaks with splashes on ground and shoulders, slight grain. Slow dolly shots, long takes, one fast montage at the change.

Technical: a deterministic frame-by-frame renderer, GPU accelerated if available, instancing for crowds, area shadows, screen-space or traced reflections. Output frames and WAV, combine them with ffmpeg. Synthesize rain, servo sounds, footsteps, electric hum and the cat's voice with formants, so that it really sounds like a cat. Keep the code structured, and check contact between the hand and the cat's head frame by frame.
~~~
