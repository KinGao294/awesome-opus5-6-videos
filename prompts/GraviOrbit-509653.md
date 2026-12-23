# Opus 5.6 video by @GraviOrbit

[Original post](https://x.com/GraviOrbit/status/2135373077395509653)

- **Author:** [@GraviOrbit](https://x.com/GraviOrbit)
- **Followers:** 7
- **Posted:** 2026-12-22 21:53 (北京时间)
- **Metrics:** 5 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The gearbox, Turkish labels, tooth counts and turn counters are read from the frames. Remotion, Three.js, Sculta for the parts and rendering without a GPU come from the post, where the author says they only told it to "give it a go"; this is therefore a much fuller brief than the original.

## 反推 prompt

~~~text
Make a vertical 9:16 explainer animation of a planetary gearbox, about 20 seconds, with all on-screen text in Turkish. Use Remotion with Three.js for motion, camera and light. Generate the parts as real solid geometry from text descriptions, with accurate gear teeth. It has to render on a server without a graphics card, so keep materials and shadows efficient.

Parts and exact numbers:
- Sun gear: 12 teeth, golden yellow, with a tall round input shaft
- Planet gears: 3 pieces, 18 teeth each, light grey
- Ring gear: 48 internal teeth, dark navy, fixed
- Carrier: coral red disc with three pins and round openings, this is the output
- Top and bottom covers: flat navy rings with screw holes
- Six light grey hex screws

Mechanics must be right. The teeth mesh without cutting into each other, the ring stays still, and the ratio is 1 + 48/12 = 5:1, so the carrier turns once for every five turns of the sun. Planets spin on their own axes while they orbit.

Style: warm cream background, matte solid colours, clean bevelled edges, one soft sun from the upper right throwing a large flat grey shadow to the left. Looks like a premium printed technical illustration. Bold dark navy sans-serif, generous empty space.

Sequence:
1. The closed gearbox seen from a three-quarter angle, turning gently. Title top left in two lines: "Planet dişli kutusu".
2. The screws unscrew and lift, then every layer rises on one vertical axis into an exploded view, one after another with small delays. Thin leader lines draw out to labels on the right: "Vidalar / 6 adet", "Üst kapak", "Güneş dişli / 12 diş · giriş", "Planet dişliler / 3 × 18 diş", "Halka dişli / 48 diş · sabit", "Taşıyıcı / çıkış", "Alt kapak".
3. Labels retract, the parts drop back together in reverse order and the screws tighten.
4. The camera moves higher to look into the mechanism, and it starts to run. At the top, two live counters: "Güneş dişli 0,4 tur" in navy and "Taşıyıcı 0,1 tur" in red. Numbers use Turkish decimal commas and are calculated from the actual rotation, ending at 5,0 and 1,0 so the ratio explains itself.
5. Hold on the finished turn for a second.

Smooth eased camera, no flashy transitions, nothing cropped, labels never covering the model.
~~~
