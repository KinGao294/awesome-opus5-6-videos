# Opus 5.6 video by @Zenverityai

[Original post](https://x.com/Zenverityai/status/2135371830940606733)

- **Author:** [@Zenverityai](https://x.com/Zenverityai)
- **Followers:** 13
- **Posted:** 2026-12-22 21:48 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The board, panels, unit rules and scores are read from the frames; the match-up, 24-turn fog-of-war format and final 90–9 result come from the post. The engine architecture is inferred.

## 反推 prompt

~~~text
Build FAULTLINE v2, a browser war game where two language models command opposing armies, plus a live spectator view and replay system.

Rules
- 61-hex board called Fortress Valley, blue HQ at the bottom, red HQ at the top, mirrored terrain: mountains, forests, neutral depots.
- 24 turns. Both sides submit orders secretly, then they resolve simultaneously. Fog of war: each model only receives what its own units can see.
- Infantry, 3 HP: the only unit that captures depots and breached HQs; can dig in. Tanks, 6 HP: move 2 and strike. Artillery, 3 HP: range 2 to 3, its barrage is announced one turn and lands the next. Recon drone, 2 HP: flies over mountains and reveals units hidden in forest. Tank plus infantry attacking together deal bonus damage.
- Supply is the core idea. Units need an unbroken chain of controlled hexes back to HQ. Cut the road and tanks stall.
- Points for depots, kills and HQ breaches. Validate every order and log the invalid ones.

Agents: Claude Opus 5.6 as blue, GPT-6.3 Astra as red. Each returns structured orders, a named stance such as Flank Strike or Defend HQ, and a scratchpad of at most 120 tokens that carries over to its next turn.

Spectator screen, 16:9, near-black navy with thin borders and a tactical feel. Cyan for blue, coral for red, amber for events. Top: model names, large score, turn counter, unit and production counts, phase label, and a one-line event banner. Left: the hex board with softly tinted territory, circular glowing unit tokens with icons and HP, dashed supply lines, golden depot diamonds. Right: both commanders' scratchpads, a timestamped live war-room feed, and a compact field guide. Bottom: Omniscient, Blue POV and Red POV switches, plus ghosts and unit IDs. Nav: Live, Match, Ladder, Replays.

Motion: on "orders locked, simultaneous reveal", draw all movement arrows at once, then slide units, pulse red target rings where artillery will land, flash hits, and sever supply lines visibly with a stall marker. Territory colour should spread hex by hex.

Then produce a sped-up narrated replay of one full match. Fixed board framing, a small "Sped-up replay" badge, short pauses on ambushes, supply cuts and the HQ breach, final score at the end. Every number on screen must come from the game log.
~~~
