# Opus 5.6 video by @helderadev

[Original post](https://x.com/helderadev/status/2135283291271962774)

- **Author:** [@helderadev](https://x.com/helderadev)
- **Followers:** 13
- **Posted:** 2026-12-22 15:56 (北京时间)
- **Metrics:** 22 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. Game rules, cat name, mousetraps, thieving mouse and tail physics come from the post; the room, HUD, timer, magnet power-up and quilt rug come from the frames. Controls and later levels are assumptions.

## 反推 prompt

~~~text
Build a cozy 3D browser game in Three.js called Retalho. You play a small patchwork cat who must carry balls of yarn to a wicker basket before the time runs out.

Setting: a sewing room corner seen from a raised three-quarter camera. Warm varnished floorboards, a big quilt rug made of stitched squares (crimson, mustard, denim blue, emerald, cream wool, green gingham, tweed) with visible white running stitches. Around it: an old wooden chest of small drawers with brass label pulls, a spinning wheel, a glass cabinet of yarn, a three-legged stool, a worn cream pouf, a potted succulent, a small accordion, thread spools. Late sunlight comes through a window on the left in dusty shafts. Realistic PBR materials, soft shadows, gentle depth of field, so it feels like a toy brought to life in a real room.

Retalho: a slim upright cat sewn from orange, red, cream and patterned fabric scraps, with visible seams, pointed ears and a long tail. The tail is a physics chain that swings, drags and overshoots when the cat turns or stops. He runs on two legs, balances a yarn ball on his head when carrying it, and celebrates with arms out.

Rules:
- Level 1: "Take the yarn to the basket. Goal: 12 yarn balls", 45 seconds. Touch a ball to pick it up, reach the basket to drop it in.
- yarn balls in blue, red, green, yellow, magenta and white roll with real physics and respawn around the room
- mousetraps sit inside red dashed warning rings; stepping on one snaps it, stuns the cat and drops the yarn
- a mouse sneaks out, grabs loose yarn and runs for its hole unless you chase it off
- a tin inside a yellow dashed ring gives a Magnet power-up that pulls nearby yarn for a few seconds, with a draining red bar
- a dashed oval on the floor marks the play area and glows yellow when the cat is near its edge
- extra yarn beyond the goal gives bonus score; each later level adds traps, a faster mouse and a higher goal

Controls: WASD or arrows, space to jump, touch joystick on mobile. The camera follows smoothly, leans in near the basket and never clips through furniture.

HUD: cream fabric labels with red stitched borders, chunky rounded numerals. Yarn count and progress bar top left, countdown top center, level card at the start. The timer pulses in the last 10 seconds.

Add soft paw steps, a yarn thud, a trap snap, purring on success and a light acoustic waltz. Include title, win and retry screens. Aim for 60 fps on a laptop.
~~~
