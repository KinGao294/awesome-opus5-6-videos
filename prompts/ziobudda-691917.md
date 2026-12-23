# Opus 5.6 video by @ziobudda

[Original post](https://x.com/ziobudda/status/2135284536300691917)

- **Author:** [@ziobudda](https://x.com/ziobudda)
- **Followers:** 343
- **Posted:** 2026-12-22 16:01 (北京时间)
- **Metrics:** 37 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The split layout, checklist cards, step diagram and Italian captions come from the frames; the overall news topics come from the post. Treating the presenter as supplied footage, and the automated pipeline, are assumptions.

## 反推 prompt

~~~text
Build a reusable pipeline that turns my daily Italian AI news recording into a finished 9:16 video. Input: one talking-head clip of me and its word-level transcript. Output: 1080x1920 with synchronized graphics and captions. Do not alter my face or voice.

Frame layout, constant throughout:
- background: very light cool grey with a faint technical grid and a soft vignette
- top: a topic title in black monospace, with a small pale blue step badge such as "2/3"
- upper half: a white card with soft shadow and thin corner crop marks, holding the graphic
- middle: live captions
- lower half: my video in a square-cornered frame with matching crop marks, head and shoulders, against a blurred cafe with pendant lamps, plants and an espresso machine

Palette: white, near-black navy, one clear blue. Clean modern sans for card content, monospace only for titles.

Card types, picked automatically from what is being said:
1. Checklist: three or four rows start greyed out with empty circles. When I say an item, its row turns pale blue, the text goes black and a blue check pops in; the badge advances. Example "Skill · rischio": Migliaia di estensioni, Password rubate, Cookie rubati. Example "GPT-6.2 Cyber": Cerca vulnerabilità, Prepara correzioni, Verifica la tenuta, Solo clienti selezionati.
2. Process: numbered blue circles with white line icons joined by a dashed line that draws itself. Example "Fisica · teoria": Universo, Particelle, Preliminari, each with a small grey subtitle.
3. Also provide a big number, a two-column comparison and a quote card in the same style.

In titles, the key word after the dot can be highlighted as white text on a blue block.

Captions: two to four words at a time, heavy tight sans in navy, with the word being spoken inverted to white on a navy box. Keep Italian accents, apostrophes and product names correct.

Rhythm: one card per news item, each entering with a short slide and settling before I finish the first sentence; swap cards exactly at topic changes. Motion under 300 ms, small overshoot at most. Nothing covers my face.

First output a plan as JSON (topics, card type, rows, trigger words and times) so I can correct it, then render. Only use facts that are in the transcript. Finish by checking for text overflow, missed triggers and captions out of sync.
~~~
