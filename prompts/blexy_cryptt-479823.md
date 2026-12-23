# Opus 5.6 video by @blexy_cryptt

[Original post](https://x.com/blexy_cryptt/status/2135288103900479823)

- **Author:** [@blexy_cryptt](https://x.com/blexy_cryptt)
- **Followers:** 2524
- **Posted:** 2026-12-22 16:15 (北京时间)
- **Metrics:** 846 views · 33 likes · 8 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The city, raindrop, water molecules, proton scene and scale ruler come from the frames; the continuous zoom from a rainy city into one raindrop comes from the post. The levels between sampled frames are inferred.

## 反推 prompt

~~~text
Build a continuous zoom simulation in code: one unbroken camera move from a rainy city at night down into a single raindrop, through its molecules and atoms, ending inside a proton. No cuts, no crossfade that reads as a cut. WebGL, 16:9, auto-playing.

Scale instrument, always on the left edge: a thin vertical logarithmic ruler with ticks labeled 1 km, 1 m, 1 mm, 1 µm, 1 nm, 1 pm, 1 fm. A marker slides down it with a large light-weight readout of the current scale (260 m, 8.2 mm, 1.2 nm, 1.5 fm) and a small line such as "view width 8.2 × 10⁻³ m". Drive it from the actual camera width. Bottom left: the stage name, and under it a short honest note on how literal the picture is.

Stages:
1. "Rain over the city" / "Realistic scale and geometry". High oblique view over a dense downtown at dusk: thousands of dark blocks with small warm and cool windows, towers fading into violet haze, long avenues glowing with amber streetlights and traffic, fine rain. A small dotted outline marks the rooftop spot the camera will dive toward.
2. "A raindrop on a leaf" / "Realistic scale, ray-traced optics". Fall between the buildings to one hanging drop. It refracts the whole city upside down, with curved window grids, a bright bent avenue, slight color dispersion and a dark rim. Background is soft brown and grey blur.
3. Pass through the surface into clear water, with the refraction resolving into darkness and drifting particles.
4. "One water molecule". Crowded H2O molecules as glossy spheres, teal oxygen with two white hydrogens at the correct angle, jostling thermally, faint dotted hydrogen bonds, deep teal fog and shallow focus. Center on one molecule.
5. Into the oxygen atom: soft electron probability cloud, then a long near-empty fall to the nucleus.
6. "Inside a proton" / "Abstract: three quarks held by the gluon field". Three glowing points joined by a bright Y-shaped filament, with blue and amber turbulent haze pulsing around it.

Zoom at a steady rate in log space, easing slightly at each stage so it can be read. Each new level must already be visible as a tiny detail in the previous one. Use floating-origin or nested coordinate spaces to avoid jitter. Cinematic grade, restrained bloom, thin geometric sans type in white.
~~~
