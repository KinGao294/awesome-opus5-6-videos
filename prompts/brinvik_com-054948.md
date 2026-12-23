# Opus 5.6 video by @Brinvik_com

[Original post](https://x.com/Brinvik_com/status/2135286398127054948)

- **Author:** [@Brinvik_com](https://x.com/Brinvik_com)
- **Followers:** 14
- **Posted:** 2026-12-22 16:08 (北京时间)
- **Metrics:** 33 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The bike's design, the exploded build-up, the comparison grid, run times and captions come from the frames; the cost claim comes from the post. The exact wording given to the four models is not shown, so page behavior such as color choice and riding is inferred from the visible variants.

## 反推 prompt

~~~text
Build a single HTML page with an interactive 3D model of a classic Copenhagen-style cargo tricycle. Three.js, all geometry made in code, no external models or images. It should look like a product page render, and a cyclist should find nothing mechanically wrong.

The bike: two wheels in front carrying a large wooden box, one wheel at the back.
- Frame: red powder-coated steel tubing, low curved step-through, correct joints, matching mudguards over all three wheels
- Box: tapered, open at the top, made of separate oak planks with visible grain and red metal edging, a round front lamp and small reflectors
- Wheels: black tires with a pale sidewall line, steel rims, hubs, individually placed crossed spokes, amber spoke reflectors
- Drivetrain: chainring, cranks, pedals, chain and rear sprocket that line up
- Details: brown leather saddle, swept chrome handlebar with brown grips, brass bell, brake cables, black rear rack with tail light

Setting: a quiet Danish square. Light grey paving with bands of cobblestone, pale blue-grey haze, optionally a row of simple yellow, green, blue and red townhouses with white windows. Soft daylight, a grounded contact shadow, no harsh reflections.

Assembly animation on load: the parts begin spread out in the air around their final positions, frame first, then wheels, box planks, drivetrain, saddle and bars. They glide in one after another with a small settle, and the finished bike turns slowly.

Interaction: drag to orbit, scroll to zoom within limits, a button to replay the assembly, frame colors (red, cream, and two more), and a "Take it for a ride" mode in which the bike rolls across the square. Wheels rotate in proportion to distance, cranks turn at the gear ratio, the box and front wheels steer together.

Interface: cream background, black high-contrast serif for the headline "One prompt. One 3D bike.", clean sans for the rest, burgundy as the only accent. Labels must never cover the bike. Layout works on phone and desktop.

Performance: instanced spokes and planks, shadows that do not shimmer, smooth on an ordinary laptop. Before finishing, look at the bike from the side, front, back and above, and fix floating parts, gaps between tubes, and wheels that cut into the box or the ground.
~~~
