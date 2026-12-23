# Opus 5.6 video by @afterthewinddev

[Original post](https://x.com/afterthewinddev/status/2135289140061282730)

- **Author:** [@afterthewinddev](https://x.com/afterthewinddev)
- **Followers:** 1663
- **Posted:** 2026-12-22 16:19 (北京时间)
- **Metrics:** 1986 views · 27 likes · 1 reposts · 11 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The character, outfit, dance poses, meadow and side-by-side labels come from the frames; the unrigged model, rigging skill and dance reference come from the post. Those source files are not available, so the tool choice is a guess.

## 反推 prompt

~~~text
You are given three things: an unrigged 3D character model, a rigging skill to follow, and a reference video of a dance. Rig the character, animate her performing that dance, and render the result. Do not change the model's design, proportions or textures.

Character: a stylized anime-proportioned adventurer with white bobbed hair and thin braids, amber eyes, warm brown skin, cheek markings and a large red-tipped feather ornament at one side of the head. She wears a short red hooded cape edged with white feathers, a brown leather top with a round clasp, a red patterned wrap skirt with a long hanging sash, belt pouches, leather bracers, leg straps and laced sandals.

Rig:
- clean deformation skeleton with twist joints in the forearms and upper arms, IK/FK arms and legs, foot roll
- every finger with three joints plus palm spread, since hand detail is a priority
- facial controls for blinks, a one-eyed wink, brows and several mouth shapes
- separate chains or simulation for hair, braids, head feathers, cape, feather trim, skirt panels and sash, with collision against the body
Check weights at shoulders, hips, knees and wrists in extreme poses and fix collapses before animating.

Animation: study the reference frame by frame and match its timing, weight shifts and hand shapes, not only the big poses. Include the light side steps with one foot lifting behind, the hand brought up beside the eye, the open-palm gesture to the side, and the close-up pose with one arm raised behind the head, the other hand on the waist, a head tilt and a wink. Hips lead, chest and head follow, fingers finish last. Feet must not slide and hands must not cut through the face or cape. Cloth and feathers lag, swing through and settle.

Scene: a sunny painted meadow path with tall grass and small flowers, teal hills, snowy mountains and large lilac-shaded clouds. Soft toon shading with gentle painted shadows, light floating pollen.

Camera: mostly full body and front-on with slight drift, plus one closer waist-up shot for the wink. Portrait 4:5 panel, smooth playback, ready to sit beside another version for comparison with a small model name in the top left corner.
~~~
