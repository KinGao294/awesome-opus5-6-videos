# Opus 5.6 video by @godsavetheWC

[Original post](https://x.com/godsavetheWC/status/2135275314888778086)

- **Author:** [@godsavetheWC](https://x.com/godsavetheWC)
- **Followers:** 271
- **Posted:** 2026-12-22 15:24 (北京时间)
- **Metrics:** 292 views · 6 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The anime teacher composite and the red akabeko toy both come from the frames; the post jokes that the neck moves like an akabeko and that one-shot compositing is not enough. The cutout-rig workflow is inferred.

## 反推 prompt

~~~text
Animate a still anime character and composite her over my existing classroom clip so she delivers the supplied Japanese audio. 16:9, same length as the clip.

Character: an adult teacher in clean anime style. Dark hair in a loose side bun with thin bangs, small drop earrings, a deep burgundy blazer and a white open-collar shirt. She leans forward with both hands planted on the desk, looking at the class, stern and tired of repeating herself.

Background: keep the supplied lecture-room footage, a blackboard full of handwritten calculus with a desk in front, including its blurred border, the flame-shaped logo at the top right and the yellow progress bar at the bottom. She should fully cover the original speaker and sit behind the front edge of the desk, with matching scale, slight softness and a contact shadow under her hands.

Rig: split the drawing into hair front, hair back, head, neck, torso, arms, eyes, brows and mouth, and paint in the areas hidden behind each part.

The neck is the main risk. It must not look like an akabeko, the red papier-mâché cow whose head bobs loosely from a hole in the body. So:
- place the pivot at the base of the skull and deform the neck as a soft mesh joined to both head and collar
- limit head rotation to a few degrees, and let shoulders and chest move first with the head following a little later
- never slide the head as a separate layer or swing it on a constant loop
- move only on stressed words, then hold still

Acting: start with a flat unimpressed look on 「おまえな？」, then frown and lean in slightly. Raise the brows and open the mouth wider on emphasized words such as 「金払ってるうちに」. Blink at irregular intervals. Drive five or six mouth shapes from the audio, timed to Japanese vowels, with the mouth closed in pauses. Hands stay fixed to the desk.

Subtitles: large bold white rounded Japanese text with a dark outline, centered low, one phrase at a time and matched to the speech, always inside the frame.

Render a five-second test first. Check the neck and collar at every head pose, compare the movement with a real person leaning on a desk, fix it, and only then render the full clip.
~~~
