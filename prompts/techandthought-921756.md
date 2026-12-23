# Opus 5.6 video by @techandthought

[Original post](https://x.com/techandthought/status/2135277079851921756)

- **Author:** [@techandthought](https://x.com/techandthought)
- **Followers:** 0
- **Posted:** 2026-12-22 15:31 (北京时间)
- **Metrics:** 4 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The app, chat text and stand design are read from the frames; the post gives no detail about the project. Everything about how the physics is calculated is inferred from the visible readouts.

## 反推 prompt

~~~text
I am designing a 3D-printed desk stand for a small ESP32 display device called PICO, with a screen, a red push dial and a speaker. Build one interactive 3D page where I can follow the design, try the stand on a desk and learn how to assemble it. Update the same page as you change the design.

The object: a retro-computer-looking stand. Cream, slightly rounded side shells, a dark slate front frame with a teal screen, a ribbed red dial at the top corner, a tilting body on a visible hinge bolt and a flat splayed base in cream.

Three tabs:
1. Editor: near-black background, clean CAD-like shading with thin dark edges, a ground line, and controls for reset, section, layers, wireframe and a parts list. Tools for select, measure and "Change", so I can click a part and ask for an edit. Show where you are working with a labelled cursor on the part, such as "Adding a dial skirt", and a "Follow Claude" button that moves my view there.
2. Try it: the stand at true size on an oak desk in a bright, friendly room. Window with blurred green trees, sage wall, green desk lamp, potted plants, blue mug, a stack of colorful books, a framed print. I can orbit, zoom in close, and pick up and drag objects with an outline on hover. They fall, slide and collide properly.
   A small panel has a slider "Press: 100 grams on a scale". Pressing the dial applies that force and shows how many degrees the stand tips back and how many millimetres it slides. Add Restart, sound on/off and Change. "Compare tipping" shows the earlier version next to this one.
3. Build it: step-by-step assembly with parts moving into place, plus screws, print orientation and tools.

The physics should use the real weight, center of gravity, contact points and friction of the design, and state its assumptions. Ask me for a simple measurement if you need one, for example pressing the dial on a kitchen scale.

Next, design a skirt for the red dial that hides the metal nut and shaft, and a proper holder for the speaker. Check fit, press travel and printability, then show me both. Keep a short visible checklist of these steps, and explain each result in plain words.

Look: soft daylight, gentle shadows, slightly illustrated textures, dark compact interface. Smooth camera transitions between the room and close-ups, and no lag while dragging.
~~~
