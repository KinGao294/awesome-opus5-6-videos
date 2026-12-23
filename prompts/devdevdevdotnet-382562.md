# Opus 5.6 video by @DevdevdevDotnet

[Original post](https://x.com/DevdevdevDotnet/status/2135287691340382562)

- **Author:** [@DevdevdevDotnet](https://x.com/DevdevdevDotnet)
- **Followers:** 218
- **Posted:** 2026-12-22 16:13 (北京时间)
- **Metrics:** 115 views · 2 likes · 1 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The winter scene, gnomes, logo and French interface come from the frames; CodeAlta v5.4.1, Opus 5.6 support and animated themes come from the post. The theme file format and performance limits are guesses.

## 反推 prompt

~~~text
Create an animated Christmas theme for CodeAlta, the desktop coding-agent app. It has two parts: a color theme for the interface and a looping live background behind the main session area. First inspect the app's theme documentation and an existing theme, then follow that format exactly.

Background scene, wide landscape:
- Night sky in deep indigo with a diagonal violet Milky Way, many small twinkling stars and gentle snowfall at several depths.
- Rolling blue-white snow hills with a row of tiny dark conifers on the horizon and a curved trail of footprints crossing the foreground.
- A tall snow-laden fir right of center, topped by a brilliant white star with long cross-shaped rays that slowly pulse.
- Two bearded gnomes in front of the tree, their tall pointed hats covering their eyes: one in white and cream on the left, one in rust red on the right.

Animation: the gnomes have a friendly snowball fight. One leans back, throws, the ball follows an arc, and it bursts into powder on the other, who wobbles, shakes it off and answers. Alternate throws with pauses and small idle motions such as breathing and hat sway. Loop seamlessly over 15 to 20 seconds. Soft storybook 3D look, moonlit shading, contact shadows on the snow.

Interface colors: very dark green-teal for the sidebar, tab bar and prompt box, pale mint text, muted teal selection, small red and gold accents. Panels over the scene are slightly translucent dark teal with thin borders. The pixel-style "CodeAlta" logo in the central welcome card keeps "Code" in icy white while "Alta" cycles smoothly between a pink-to-gold and a teal-to-violet gradient.

Constraints:
- text must stay readable everywhere, including the French welcome text, session list, tabs and prompt field; aim for WCAG AA
- keep the busiest motion away from the center card and the prompt box, which cover part of the scene
- adapt to window sizes by anchoring the tree and gnomes to the lower right
- low CPU and GPU use, pause when the window is hidden, and offer a still version for reduced motion

Do not change the app's layout or behavior. Install the theme locally, check it at two window sizes and give me the files plus short installation steps.
~~~
