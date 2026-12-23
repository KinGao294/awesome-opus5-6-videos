# Opus 5.6 video by @Jkr_demigod

[Original post](https://x.com/Jkr_demigod/status/2135315304087781533)

- **Author:** [@Jkr_demigod](https://x.com/Jkr_demigod)
- **Followers:** 41
- **Posted:** 2026-12-22 18:03 (北京时间)
- **Metrics:** 5 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Tumble interface, four pixel worlds and round characters come from the frames; the post gives no process details. The rolling and dragging behaviour is inferred from the name, the cursor position and the characters moving between ends of the toggle.

## 反推 prompt

~~~text
Build "Tumble", a playful web toy made of oversized toggle switches, where each switch is a tiny pixel-art world and the knob is a character that rolls from side to side.

Layout: one very large horizontal pill-shaped toggle in the center of an otherwise empty page, with a thick white rim, a deep inner shadow and a soft drop shadow, so it feels like a physical object set into the page. To its right, a smaller vertical pill works as a reel selector, showing three miniature themes on knitted, striped ribbon tiles, with small yellow arrows marking the active one. Header: small green "Tumble" logo at left, a "Toys / Buttons" segmented control in the middle, round icon buttons for sound, shuffle, settings and fullscreen at right.

The knob: a big ball almost as tall as the toggle, built from tiny raised dots or beads so the pixel pattern has real texture. It has a simple blushing face, spherical shading and its own shadow.

Themes, each with a matching page background:
- Bread: pink page. Dough-ball knob. Kitchen with gingham curtains, bunting, hanging utensils, a baker cat and a pink toaster. Switched on, the dough bakes into golden toast colors.
- Day and night: sky-blue page. Smiling sun over a meadow with cow, sunflowers, windmill, hot-air balloon and mountains. Switched on, the page turns navy, the sun rolls over and becomes a sleeping cratered moon with "Zzz", stars come out, house windows light up and a UFO beams up the cow.
- Beach: sandy yellow page. Beach-ball knob, sea, lighthouse, sandcastle, parasol, rubber duck, crab and palm tree. Give it an equally surprising other state.

Behaviour:
- Click, tap, press space, or drag and throw the ball. It rolls with true rotation matched to distance, squashes against the end, bounces a little and settles. The face looks toward the cursor and reacts when held.
- The scene changes progressively with the ball's position, not in one crossfade: each prop flips, pops or changes color as the ball passes it.
- Spin the reel by scroll, drag or arrow keys. It clicks into place, and the main toggle rolls to the new world while the page color blends.
- Short synthesized sounds: soft roll, tick, boing, one signature sound per theme. Muted until the first interaction.

Pixel art stays on a strict grid with crisp edges and a limited palette per theme; the frame and UI around it are smooth and modern. Implement as an accessible switch with keyboard support, reduced-motion mode and a phone layout. 60 fps.
~~~
