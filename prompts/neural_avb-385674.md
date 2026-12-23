# Opus 5.6 video by @neural_avb

[Original post](https://x.com/neural_avb/status/2135281260394385674)

- **Author:** [@neural_avb](https://x.com/neural_avb)
- **Followers:** 15776
- **Posted:** 2026-12-22 15:48 (北京时间)
- **Metrics:** 1065 views · 18 likes · 1 reposts · 3 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The post says the same prompt went to Fable 5 and Opus 5.6 for a live in-browser GPT-2 activations visualizer; the layout, story text, heatmaps and ablation switches come from the Opus side of the frames. The exact small checkpoint and the libraries are guesses.

## 反推 prompt

~~~text
Build an interactive, cinematic visualizer of a small GPT-2 style language model thinking, running live in the browser. The model must really run client-side (transformers.js or ONNX Runtime Web, a tiny 4-layer story model is fine), and every visual must be driven by its actual activations. No canned data.

Scene, in WebGL on a near-black background with faint dust and nebula haze:
- The model is a vertical stack of four floating horizontal rings, one per layer. Bottom to top: pale mint, periwinkle blue, violet-pink, hot coral. Each ring is a circular waveform of thin vertical spikes whose height is the real activation of its neurons, so it crackles with every token and glows with additive bloom.
- The prompt "Once upon a time, there was a tiny dragon who was afraid of fire." orbits the base as small serif words on a curved path, receding into the dark.
- When a token is processed, a pulse of light rises through the stack ring by ring, with particles streaming between layers.
- At the top, the candidate next words hover as a small cloud, sized and lit by probability. The sampled word flares warm gold, then drops down and joins the orbiting sentence.

Attention view: scrolling the camera into a layer turns it into rows of floating triangular attention heatmaps, one per head, built from small square cells from deep blue to white. Hovering a cell shows a label such as: H6 → "dragon" 0.42.

Ablation: a compact panel with one toggle per component, "L1 ATTN" to "L4 ATTN" and "L1 MLP" to "L4 MLP", each showing ON or OFF. Turning one off marks it red, dims that part of the scene and really zeroes its output, so the generated story visibly falls apart.

Interface: keep it nearly empty. The running story sits centered at the bottom in an elegant serif, prompt in grey, generated words in white, newest word in gold. Small keycap hints read "Scroll" and "Drag". Drag orbits, scroll dives between the overview and the inside of a layer with smooth eased camera motion.

Pace generation slowly enough to follow, about one token per second, and let the idle state breathe. Text must stay sharp and never be swallowed by bloom. Keep 60 fps by running inference in a worker, and make the layout work in a tall portrait panel.
~~~
