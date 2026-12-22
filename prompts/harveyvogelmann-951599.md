# Opus 5.6 video by @HarveyVogelmann

[Original post](https://x.com/HarveyVogelmann/status/2135240052229951599)

- **Author:** [@HarveyVogelmann](https://x.com/HarveyVogelmann)
- **Followers:** 4,635
- **Posted:** 2026-12-22 13:04 (北京时间)
- **Metrics:** 198 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The page title, six panels, sound words, code labels and drag instructions are read directly from the frames. The post says it shows the author's own code as an interactive manga comic; how the geometry is derived from door.py is partly inferred from the on-page text.

## 反推 prompt

~~~text
Read the attached door.py and turn it into an interactive manga page that explains what happens to one message as it goes through the code. Write for someone who has never seen the file.

The central idea: the program is a machine, and its shape comes from the code itself. Every function is a part threaded on one long vertical shaft. One ring is one line of code, and the ring's teeth and width follow that line's indentation and length. The message is the amber piece moving through it. Casing, shaft, drum and stand are only there to hold it, and the page should say so. All panels show the same single 3D model from different cameras.

Page: warm cream paper, black geometric sans-serif type. Title: "One message goes through the front door". Below it: "Six shots of the same machine, grown from door.py. The amber piece is the message. Tap a panel to open it."

Six panels in a real manga layout with slanted gutters and thick black frames:
1. "hear opens": low view up the whole tower, ウィーン / WHIRR
2. "an_agent_sent checks who sent it": looking down the rings like a staring eye with a red pupil, ジロッ / GLARE
3. "split cuts the words": the shaft on its side, discs flying apart over speed lines, ズバッ / SLICE
4. "save stamps the receipt": the block slams on a red plate, radiating lines, ガシャン / SLAM
5. "nag pipes up": a small chattering stack, ガミガミ / NAG NAG
6. "hear hands it back": the big drum turning shut, カチッ / CLICK

Style: live 3D with a comic shader. Bold ink outlines of uneven weight, halftone dots in the shadows, slight misprint between colour plates, focus lines. Only teal, dark blue-green, amber, yellow, vermilion, cream and black. Sound words are big tilted black katakana with a cream outline and a tiny English translation.

Opened panel: it grows to full width. Drag turns the machine. Thin leader lines connect real code fragments, such as os.O_CREAT | os.O_EXCL or parts = split(text), to the exact rings that represent them, and labels stay attached and readable while turning. Under it: the step title, two or three plain sentences about what the function does and why, left and right arrow buttons, and "Back to the page".

Motion: small looping movement in every panel, a quick punch when opened, smooth return. Pause off-screen panels.

Rules: every statement and line count must match the file. No invented behaviour. Works with touch and keyboard, on a narrow phone too, in one HTML file.
~~~
