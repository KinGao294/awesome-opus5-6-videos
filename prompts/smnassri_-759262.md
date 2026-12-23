# Opus 5.6 video by @smnassri_

[Original post](https://x.com/smnassri_/status/2135298296595759262)

- **Author:** [@smnassri_](https://x.com/smnassri_)
- **Followers:** 243
- **Posted:** 2026-12-22 16:56 (北京时间)
- **Metrics:** 51 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The route, stages, 42 ms request, single HTML file and no-plugin constraint come from the post; the visual treatment, HUD layout and on-screen labels come from the frames. Intermediate stages not sampled in the frames (NIC, kernel, gates, transistors) follow the post's list and are visually guessed.

## 反推 prompt

~~~text
Make a single continuous zoom that follows one HTTPS request from Paris to Virginia and back, 42 milliseconds in total, from planet scale down to a transistor. One self-contained HTML file, WebGL, no libraries, plugins or external assets. Autoplay, 16:9, about 60 seconds. No cuts, no fades to black: every scale must physically sit inside the one before it.

Stages:
1. Orbital Earth, 10^7 m. Realistic globe with clouds, blue atmosphere rim, daylight over the Americas and golden city lights over night-time Europe. A glowing cyan arc leaves Paris and lands at a label "Virginia".
2. Fall through the clouds to the datacenter campus and through its roof.
3. Datacenter hall. Dark aisle of tall black racks with hundreds of tiny blinking LEDs. The request becomes a bright cyan-white fiber dropping into one open server; yellow patch cables hang nearby.
4. NIC. The light pulse enters the port and turns into packets and bits.
5. Linux kernel. The packet climbs through driver, TCP/IP, TLS and socket, shown as real architecture you fly through and not as a slide.
6. CPU package and cores, 10^-3 m. A purple silicon die with green cache arrays, dense blocks and glowing cyan traces turning at right angles. A stack of copper interconnect layers marks the next way in.
7. Logic gates, then a single transistor, its channel switching as electrons cross. This is the turning point.
8. Return trip. The signal color changes from cyan to green, "200 OK" is carried out, and the camera pulls back through every stage much faster with strong radial motion blur, ending on Earth with the arc arriving in Paris.

HUD, small white monospace: stage name and scale in the top left; elapsed request time in milliseconds in the top right, cyan going in and green coming back, reaching 42.00 at the end; a scale bar with unit and power of ten in the bottom left, updating continuously ("1,000 KILOMETERS", "10 CENTIMETERS", "1 MILLIMETER"). Time must run in proportion to where a real request spends it, so the ocean crossing takes most of the milliseconds and the CPU only a fraction of one.

Camera: exponential zoom with constant perceived speed, easing slightly at each stage so it can be read, with small rolls and tilts so it feels flown. The signal is always near the center and always the brightest thing on screen. Dark, realistic, filmic, with bloom only on the signal. Use floating origin and per-scale rendering to avoid jitter.
~~~
