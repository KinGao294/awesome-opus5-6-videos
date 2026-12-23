# Opus 5.6 video by @yachimat_manga

[Original post](https://x.com/yachimat_manga/status/2135334869450305853)

- **Author:** [@yachimat_manga](https://x.com/yachimat_manga)
- **Followers:** 25745
- **Posted:** 2026-12-22 19:21 (北京时间)
- **Metrics:** 473 views · 9 likes · 0 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The on-screen chat visibly asks for a customizable below-the-elbow prosthesis based on good open-source designs; that request is paraphrased here. The engineering details come from the visible 3D Builds panels, and the final scene of children is labeled as AI-generated imagery in the video, so it is not part of this prompt.

## 反推 prompt

~~~text
In 3D Builds, design a prosthetic arm for below the elbow that I can 3D print. Research high-quality open-source prosthetics first, use them as the reference for a solid base design, and make that base easy for me to customize.

Research: compare well-regarded open designs such as the e-NABLE forearm devices. Tell me which one you drew on, what you borrowed, and its license. Model new parts instead of copying files with restrictive terms.

Design:
- Body-powered, no battery or electronics: bending the elbow pulls cables that close the fingers, and they reopen on release
- Forearm socket, forearm cover, upper-arm cuff, wrist, palm, thumb and four jointed fingers
- Clean rounded off-white shells, dark cuff, red accent parts
- Parameters for left or right hand, forearm length and width, palm size and finger length, with all parts updating together
- Separate modules, so socket, cover and fingertips can be swapped, with the hand bolted on at the wrist

Interactive views, in tabs:
1. Editor: orbit the assembled model and change the parameters
2. Try it: bend the elbow and watch the cables, joints and fingers move; flag any collision
3. Build it: animated exploded view with a scrubber, numbered steps, shopping list, every printed part listed and downloadable
4. Load tests: hold 5 kg with the arm level, and pinch with 30 N at the fingertips. Show stress as a blue-to-red heat map on a translucent model, with force arrows, clamp points, peak stress, the safety factor and exaggerated bending

Assume PETG and state wall count and infill. If a test fails, fix the geometry or print orientation and run it again, then tell me what changed. Lay out the final parts for a normal desktop printer.

Say clearly what the simulation does not cover: drops, repeated loading, hinge wear, skin pressure. Treat it as a prototype that a prosthetist must check before anyone wears it. Reply in Japanese.
~~~
