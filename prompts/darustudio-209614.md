# Opus 5.6 video by @darustudio

[Original post](https://x.com/darustudio/status/2135373357688209614)

- **Author:** [@darustudio](https://x.com/darustudio)
- **Followers:** 994
- **Posted:** 2026-12-22 21:54 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Every article page, the pixelated burst and its response to the cursor are visible in the frames; the post says the author enjoyed designing this hero for Every's Opus 5.6 review. How the effect is built is inferred, and the post does not say how much of it the model wrote.

## 反推 prompt

~~~text
Design and build an interactive hero for an article page on Every. The article: "Vibe Check: Anthropic's New Opus Closes In on Fable", subtitle "Opus 5.6 takes on much of what we used to save for Fable 5.2, using a fraction of the tokens", by Katie Parrott, December 21, 2026.

Layout: full-width pure black hero. Slim top bar with menu and search icons on the left, account name and a white "Create a team" button on the right. Below it the EVERY wordmark in the centre, with a thin horizontal line running out to both sides. The artwork fills the middle. The headline sits over its lower part, centred in two lines, in a classical off-white serif, with the O of "Opus" swapped for a thin, slanted script letter. Then the subtitle in small sans-serif, a round author photo with the name in small caps, and the date in a dark rounded pill.

Artwork: a Claude-style starburst with about ten thick, uneven rounded rays, made of heat. Render it in a WebGL fragment shader on a coarse grid of small square cells, so the edges break into visible pixels and dots while the core stays soft and glowing. Colour runs by intensity: black, deep ember red, orange, amber, then acid yellow in the centre. Behind it, very faint concentric rings of tiny dashes in dark orange, like a radar or a vinyl record, fading into black.

Interaction, the main point:
- the cursor is a small white arrowhead that rotates towards its direction of travel and blurs slightly at speed
- moving it through the burst pushes the heat away like a fluid: rays bend, tear apart and drift off as glowing pixel fragments
- fast strokes cut deep, slow ones only dent it
- displaced fragments cool from yellow to red as they travel along the rings
- when the cursor rests, everything flows back over about two seconds and the starburst forms again, with a slight overshoot
- without input, it breathes slowly and the rays shimmer

Implementation: velocity field in a low-resolution ping-pong buffer, used to advect the burst's density, then quantise to the grid and map to the colour ramp. Add a restrained bloom. Text stays readable at all times, so darken the artwork gently behind the headline. Support touch, reduced motion and high-density screens, at 60 fps.

For the demo recording, place the browser window on a grainy collage background: black and white photo-textured columns and striped shadows against a dusty turquoise sky. Record one take of the cursor slicing through the burst from several directions, with pauses to let it heal.
~~~
