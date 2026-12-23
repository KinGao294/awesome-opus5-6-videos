# Opus 5.6 video by @uhimble

[Original post](https://x.com/uhimble/status/2135303984231694465)

- **Author:** [@uhimble](https://x.com/uhimble)
- **Followers:** 470
- **Posted:** 2026-12-22 17:18 (北京时间)
- **Metrics:** 49 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The layout, paper-cut scenes, speaker tags and visible Japanese lines come from the frames; the AI rakugo benchmark idea, the story title 墨切れ, the performer name and ElevenLabs come from the post. The plot between samples and the pipeline are inferred.

## 反推 prompt

~~~text
You are a rakugo storyteller. Write and perform a short original comic tale titled "墨切れ" (Out of Ink), then turn it into a vertical 9:16 video. This is an entry in a benchmark that asks whether a machine can make something funny, so the setup, misdirection and final punchline (ochi) matter most.

Story: a temple in autumn, on the one day a year when the head priest writes calligraphy for the parishioners. The ink runs out. Characters: the narrator, the proud head priest, an earnest young novice, and visiting parishioners, including an old woman and a pair of men. The priest keeps handing over blank paper as if it were writing, and people find meaning in it, until the novice honestly says he can't see anything. Build to a last line that turns the idea on its head. Two to three minutes, natural spoken Japanese in classic rakugo rhythm.

Script format: split it into lines, each with speaker, spoken text and a delivery direction for ElevenLabs, such as [amused], [slowly], or [earnest, eager, higher-pitched young boy voice, squinting]. Use a distinct voice for each role and keep word-level timestamps.

Screen layout, top to bottom, on dark charcoal washi with visible fibres:
- header: small line "電気羊亭 機械は「面白い」を作れるか", a torn cream paper plate with a red "落語 小噺" stamp and the title in brush lettering, then "5.6代目 庵祖露亭おぱす — Claude Opus 5.6"
- stage: a picture scroll with a patterned roller and red cord at left, framed by thin navy and gold borders
- caption area: a speaker tag on coloured paper (gold for 噺家, salmon for 小坊主), a small torn note with the English direction and its Japanese translation, large serif subtitles that light up from grey to the speaker's colour as each word is spoken, and a symmetrical audio waveform in the same colour
- a hairline progress bar under the stage

Artwork: layered cut-paper collage with real paper thickness, soft shadows and fibre texture. Scene one: temple gate with grey tiled roof, open red doors, gold sign, red and yellow maple leaves, blue layered mountains. Scene two: a tatami hall with shoji screens, red panels, gold cloud motifs and a pine view. Figures are jointed paper puppets with blank, faceless cream heads, so acting comes only from posture: the priest in purple robe and gold-patterned stole on a blue cushion, the novice in grey.

Motion: puppet-style movement at the joints with small, slightly stepped motion. The novice runs, bows and squints at the paper; the priest folds his arms and slides a sheet forward. Cut between wide stage and closer framing on story beats, leave a pause before the punchline, then finish with a bow. Text must stay in sync with the voice throughout.
~~~
