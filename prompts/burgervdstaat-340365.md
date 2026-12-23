# Opus 5.6 video by @burgervdstaat

[Original post](https://x.com/burgervdstaat/status/2135297079182340365)

- **Author:** [@burgervdstaat](https://x.com/burgervdstaat)
- **Followers:** 0
- **Posted:** 2026-12-22 16:51 (北京时间)
- **Metrics:** 7 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The three generated reference images and the Astra 6.3 + Opus 5.6 pairing come from the post; the character, layout and turntable come from the frames. Blender and the modelling steps are assumptions.

## 反推 prompt

~~~text
Model this character's head in Blender directly from the three attached reference images: front, three-quarter and right profile. Work through Python, build real geometry, and do not project the images onto a simple shape or use an image-to-3D service.

Character: a stylised, slightly exaggerated middle-aged man, completely bald. Long face, very large straight nose with a rounded tip, heavy angular jaw, cleft chin, thin lips in a faint one-sided smile, big simple ears, thick muscular neck ending in a clean sculpted bust cut. Low, bushy reddish-brown eyebrows angled into a stern look, green eyes.

Process:
1. Set the references up as aligned image planes and match a camera to each one.
2. Block out skull, jaw, nose and neck. Compare silhouettes with all three views before adding detail.
3. Refine with clean, animation-friendly loops around eyes, mouth and nostrils. Model proper eyelids with thickness, separate eyeballs with cornea, and ears with real inner folds.
4. Sculpt secondary forms: forehead wrinkles, crow's feet, folds beside the mouth, neck tendons.
5. Build the eyebrows as separate sculpted clumps of hair, not a painted patch.
6. After each pass, render from the three reference cameras, place the result beside the originals, list the biggest differences and fix them. Repeat until the profile, nose length and jawline match.

Material: warm tan skin with subsurface scattering, redder on nose, cheeks and ears, yellower around the jaw, fine pores and scattered freckles, soft satin sheen. It should look like a hand-painted animated-film character, not a photo.

The parts not shown in the references, the back of the head, nape and left side, must be finished just as cleanly and be anatomically believable.

Output: a smooth 360-degree turntable on a plain dark slate-teal background with a soft vignette, warm key light, gentle fill and subtle rim. Keep the three references stacked in small framed panels down the left side for the whole video, and the model large on the right. Constant speed, seamless loop, no text.
~~~
