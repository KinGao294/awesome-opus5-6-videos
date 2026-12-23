# Opus 5.6 video by @croizz_twitch

[Original post](https://x.com/croizz_twitch/status/2135299706322305127)

- **Author:** [@croizz_twitch](https://x.com/croizz_twitch)
- **Followers:** 1839
- **Posted:** 2026-12-22 17:01 (北京时间)
- **Metrics:** 386 views · 18 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The village, dialogue, touch controls and day/night states come from the frames; the post says a rough request for an HD-2D prototype produced it. Quest structure, engine and performance targets are inferred.

## 反推 prompt

~~~text
Build a prototype of an HD-2D RPG that I can play on a phone in the browser. Pixel-art characters inside a real 3D diorama world, with modern lighting. Portrait layout, Three.js, all sprites and textures generated in code.

Visual target: 16-bit-style billboard sprites with crisp nearest-neighbor pixels, standing in a 3D village made of chunky pixel-textured geometry. Tilt-shift depth of field that blurs the near foreground and far background, warm bloom, dynamic shadows, drifting dust and light fog. The camera looks down at a shallow angle and follows the player smoothly.

Village:
- a round cobbled plaza with a tiered stone fountain and running water, a striped fruit stall, notice board, strings of colored pennants and lamp posts
- a half-timbered bakery with a hanging bread sign and a baker outside
- wide stone steps leading up to a grey stone chapel (聖堂) with a blue roof, a round stained-glass window and a nun by the door
- cottages with orange tiled roofs, blue shutters and flower boxes, a covered workshop, a red-roofed well
- lanes, flower beds, grass that moves in the wind, a farm with a red barn and a wheat field at the edge of the woods

Player: a red-haired young traveler with a cape and pale tunic, with four-direction walk animation and a small shadow. Villagers idle, turn and walk short routes.

Play:
- floating virtual joystick at lower left, round action button at lower right that changes with context, such as しらべる near a door
- WASD and a key for desktop
- dialogue box in dark green with a pale name tab, typewriter Japanese text and choices. A girl called ミミ asks: クルミをさがしてくれる？ with the answers もちろん and あとでね. Accepting starts a short search quest that can be completed
- collision with buildings, props and water
- place name appears at entrances

Time of day: a round button at the top right cycles dawn, day, evening and night. Blend the sun direction, color, fog and shadows. At night the scene turns deep blue-green, windows and lamps glow, and the player still reads clearly. A menu button sits next to it.

UI should be minimal: dark green, cream pixel font, thin pale borders. Add footsteps, fountain, birds and night insects, plus a simple melody made in code. Aim for 60 fps on a recent phone, with safe-area margins and no page scrolling.
~~~
