# Opus 5.6 video by @AIMevzulari

[Original post](https://x.com/AIMevzulari/status/2135354667345301935)

- **Author:** [@AIMevzulari](https://x.com/AIMevzulari)
- **Followers:** 15121
- **Posted:** 2026-12-22 20:40 (北京时间)
- **Metrics:** 257 views · 2 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The instruments, room, Turkish UI labels and signal panels come from the frames; the solenoid rig, the song Erik Dalı and the camera-matching from a real video come from the post. Three.js and the exact control behavior are inferred.

## 反推 prompt

~~~text
I'm attaching a video of a real mechatronic rig that plays the Turkish folk tune "Erik Dalı" with solenoids. Go through it frame by frame, estimate the camera position, angle and focal length, and rebuild the whole rig as an interactive 3D scene in the browser (Three.js, all geometry built in code). My opening view must line up with the video.

The rig, standing against a plain off-white wall on a grey wood-plank floor:
- A bamboo flute held at a slight tilt on a black stand, with a row of five small silver solenoids on a wooden bracket pressing the finger holes. A glossy bright green air hose runs from the mouthpiece down to a small black blower box on the floor.
- A bağlama / saz hung vertically: long fretted neck with a column of blue solenoids along it, white mounting plates top and bottom with wing bolts, a teardrop body in orange-to-brown sunburst, and a solenoid plucker over the strings.
- A round frame drum leaning on the wall with a solenoid beater.
- A plywood box with two pairs of red-brown wooden spoons or castanets that clap.
- The electronics on the floor: red relay boards, a breadboard, a black power supply, and a loose tangle of white, black and purple wires that sag naturally between parts.

Materials: real wood grain, brushed metal, printed labels on the solenoids, soft plastic. Neutral indoor light from one side with soft contact shadows on the wall. It should look like a phone photo of a workshop, not a clean product render.

Sound and motion: synthesize every instrument with Web Audio. Each note fires its own solenoid: the plunger visibly moves, the finger hole closes, the string is plucked, the beater hits. Sound and movement must come from the same event, never two separate timelines.

Interface in Turkish, dark bottom bar: red "Durdur" button, "Başa sar", "Tempo" slider (default 96), "Ses" slider, "Ezgi" dropdown set to "Erik Dalı", "MIDI / nota aç" to load my own file, a bar and beat counter ("Ölçü 13 / 35, vuruş 1"), and "Sinyaller" and "Ayarlar" buttons. Top left: title "Mekatronik Orkestra" and the current section, for example "Erik Dalı, Söz bölümü (ölçü 9-12)".

"Sinyaller" opens a lower panel in two halves: on the left a piano roll with orange note blocks and a red playhead, on the right a logic-analyzer view with one line per solenoid channel, colored by instrument, pulsing as the coils fire.

Camera: free orbit and zoom, plus smooth moves between the full rig, a flute close-up, the fretting solenoids on the neck, and a low angle looking up the strings past the plucker. Close-ups must hold up, so model the screws, brackets and cable ends.
~~~
