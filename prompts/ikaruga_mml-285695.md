# Opus 5.6 video by @ikaruga_mml

[Original post](https://x.com/ikaruga_mml/status/2135317220553285695)

- **Author:** [@ikaruga_mml](https://x.com/ikaruga_mml)
- **Followers:** 141
- **Posted:** 2026-12-22 18:11 (北京时间)
- **Metrics:** 17 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The monitor, player screen, channel list and timer come from the frames; the post says the model exported song data, which the author converted for a homemade player on a real X1 turbo Z with two OPM chips plus SSG, 19 voices. The player is the author's own work, so the prompt covers the song data and its handover.

## 反推 prompt

~~~text
You composed an FM-synth piece for the video we made. Now give me the music as real performance data, not only as rendered audio, so I can convert it for my own player and hear it on vintage hardware: a Sharp X1 turbo Z with two YM2151 (OPM) chips and an SSG.

TARGET
- 19 voices in total: OPM 1 with FM 01-08, OPM 2 with FM 09-16, and SSG 1-3
- length about 56 seconds, no loop, clean ending
- no PCM samples; both PCM banks stay empty

ARRANGEMENT
Open sparsely with a single FM voice, then bring in the others until all sections are active by about 20 seconds. Assign clear roles: lead and doubled lead with slight detune, counter-melody, arpeggios, chords spread over several channels, bass, and FM percussion. Use the SSG for light high notes and noise accents. Spread chords and echoes across left, centre and right, keeping bass and lead in the centre. Leave the final seconds for a short release.

HARDWARE RULES
Respect the chips. Eight voices per OPM, one note per channel at a time, hard L/R/C panning only, four operators and eight algorithms, valid register ranges, and SSG limits of three square-wave channels with shared noise. Reuse patches where possible, avoid register-write bursts that a slow CPU cannot handle, and state the chip clock and tick rate you assume.

DELIVER
1. A documented, plain-text event list: tick, channel, note, length, volume, pan, patch.
2. All FM patches with complete operator parameters.
3. A standard register log such as VGM, so I can check it in an emulator.
4. A compact binary version with its format described byte by byte, plus the small converter script.
5. A rendered WAV from the same data for comparison.

Validate by reading the exported data back, rendering it, and comparing note counts, channel use and duration with the source. Report any voice that was dropped or simplified. The handover should let a text-mode player show each channel's current note and pan, elapsed time against 00:56, and play, pause and seek without glitches.
~~~
