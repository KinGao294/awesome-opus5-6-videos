# Opus 5.6 video by @kurabelab

[Original post](https://x.com/kurabelab/status/2135329439689134151)

- **Author:** [@kurabelab](https://x.com/kurabelab)
- **Followers:** 50
- **Posted:** 2026-12-22 18:59 (北京时间)
- **Metrics:** 9 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says the author's own instruction text is in a reply, which was not available here; this is a separate reconstruction. The noren, controls and Japanese labels come from the frames, and the wind, grab, cut and reset behaviour is confirmed by the post.

## 反推 prompt

~~~text
Build an interactive 3D noren (Japanese shop curtain) for a New Year storefront display. One self-contained HTML file with Three.js, Japanese interface, running smoothly on an ordinary PC and by touch.

The noren: three separate panels of deep indigo cotton hang by cloth loops from a dark metal pole on two upright posts. White brush-style mincho characters read 謹賀新年 across the panels, with the middle panel carrying two characters. The lettering is dyed into the cloth, so it bends, folds and tears with it. Matte woven surface with soft folds, slightly visible thickness, both sides rendered. Pale grey-white empty background, soft shadow on the ground that follows the real cloth shape, including holes.

Cloth physics:
- each panel is a proper cloth simulation with stretch, shear and bend resistance, gravity and air drag
- wind arrives in gusts and travels across the panels so they never move in unison
- panels must not explode, jitter or stretch like rubber, even at the strongest wind

Two tools, selected with a segmented switch in a white bar at the bottom:
- つかむ: grab any point of the cloth and pull it, release and it swings back
- 切る: drag a line across the cloth and it tears exactly along that path. Split the mesh there, leave slightly ragged edges, let hanging strips flap, and let pieces that are fully detached fall. Show the stroke as a thin blue line while dragging.

Other controls in the same bar:
- 風の強さ: slider with a word next to it, from 弱い to とても強い
- 風の向き: a small round dial with a blue arrow and a text such as 右の手前へ
- 元に戻す: restores the intact cloth
Right-drag orbits the view. One line of small help text at the top changes with the selected tool. Active buttons are solid blue, everything else white with thin borders.

Then record a 16:9 demo: a plain white title card, "Claude Opus 5.6 に1回だけ指示 / 風になびく3Dののれん", with a short blue bar above the text. Next, the cloth in strong wind, several cuts through the characters, an orbit to a steep side angle while the torn strips stream in the wind and the direction dial turns, and finally a click on 元に戻す that brings the greeting back whole. Show the pointer as an orange circle.
~~~
