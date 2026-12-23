# Opus 5.6 video by @thisisyhr

[Original post](https://x.com/thisisyhr/status/2135325624562774266)

- **Author:** [@thisisyhr](https://x.com/thisisyhr)
- **Followers:** 70
- **Posted:** 2026-12-22 18:44 (北京时间)
- **Metrics:** 10 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The Farmist menus, tutorial cards, HUD and map come from the screen recording; the post only says the author is not a game dev. Crop timings, economy and network design are inferred, and the Minmeow homepage that also appears is left out except for style.

## 反推 prompt

~~~text
Build "Farmist", a pixel-art farming game for the browser for one to four players. The tagline is "Grow the richest farm before your friends do." It is a race: whoever has the highest net worth when the year ends wins.

Title screen: a bright lime-green meadow with chunky pixel trees, flowers and drifting petals. On the left, a large white "Farmist" wordmark with a dark outline, the tagline, and three stacked buttons: "Create a match" (orange-red), "Join a match" and "Play alone" (cream). Small print underneath: "One to four farmers. Go on, pick something." On the right, a living diorama: a cream barn with a red tiled roof above a tilled plot of wheat, sunflowers, grapes, tomatoes, corn and leafy greens, with four little farmers working and ripe crops sparkling.

World: top-down scrolling map, consistent 16 px tile art scaled up with hard edges. Each farmer owns a fenced plot with a barn and a small soil patch. The land around it is littered with stumps, logs and grey rocks to clear. There is a blue pond with a sandy shore, dirt roads, pines and bushes, and a paved market square with a red-roofed MARKET stall and lamp posts in the middle of the world.

Play: WASD to walk, click to act on the tile in reach. Clear land, till, buy seed at the market, plant, wait, harvest, store in the barn, sell. Chop and mine for space. Buy animals: a hen eats grain from the barn and lays an egg after a moment. Machines unlock later. Actions cost energy, and food restores it.

HUD, small dark-brown rounded panels with cream text:
- top left: season, year and time left
- top right: energy bar, cash, barn contents, and a net-worth ranking of all farmers
- bottom left: minimap
- bottom center: hotbar with tabs for Seeds, Animals, Machines and Dig, showing price and count, plus a one-line hint such as "Nothing in hand: pick a seed to plant"

Tutorial: a cream card at the top center with progress dots, a short title ("Buy seed", "Keep a hen"), one plain sentence, key icons and a "Skip tutorial" link. Each step advances only when the player really does the action.

Multiplayer uses a short room code, with server-side state so nobody can edit their cash. Solo mode runs the same rules. Camera follows smoothly and snaps to whole pixels. Add small feedback everywhere: soil puffs, bouncing coins, squash on harvest, a clucking hen. Include sound and music toggles. Play a full season yourself and rebalance prices so that no single crop dominates.
~~~
