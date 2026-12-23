# Opus 5.6 video by @tirthaexe

[Original post](https://x.com/tirthaexe/status/2135277987432214796)

- **Author:** [@tirthaexe](https://x.com/tirthaexe)
- **Followers:** 4024
- **Posted:** 2026-12-22 15:35 (北京时间)
- **Metrics:** 616 views · 24 likes · 0 reposts · 1 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The video is a screen recording of a prompt being sent in the Claude app, followed by a "Switched to Opus 5.5" notice. The opening lines and sections 4-7 follow text legible on screen; sections 1-3 and everything after 7 are inferred, not transcribed.

## 反推 prompt

~~~text
I want to build and pretrain a frontier-class large language model from scratch that can compete with Claude Mythos 5.2 in reasoning, software engineering, mathematics, scientific research and autonomous agentic capabilities.

Assume I have access to institutional funding, a dedicated AI research team and large-scale GPU infrastructure.

Act as my chief scientist and principal distributed systems architect.

Give me a comprehensive, technically rigorous, step-by-step engineering blueprint covering the following:

1. Model architecture
Compare the main architecture options, recommend one, and explain the trade-offs in attention, context length and parameter count.

2. Training data
Describe data sourcing, licensing, filtering, deduplication, contamination checks and the mix across text, code, math and science.

3. Tokenizer
Explain how to design and train a custom tokenizer, determine vocabulary size and evaluate tokenization efficiency.

4. Compute infrastructure
Calculate the required training FLOPs, GPU count, memory, networking bandwidth, storage, power consumption, training duration and infrastructure costs.

5. Distributed training
Design the parallelization strategy covering tensor, pipeline, data, context and expert parallelism. Include communication optimization, checkpointing and fault tolerance.

6. Training methodology
Specify optimizer selection, learning rate schedules, batch sizes, initialization, precision formats, gradient clipping, curriculum design and training stability monitoring.

7. Scaling laws
Explain how to determine the optimal relationship between model size, training tokens and compute. Design experiments to validate scaling assumptions before committing to the full training run.

8. Post-training
Outline instruction tuning, preference learning, reasoning and tool-use training.

9. Evaluation and safety
Define the benchmark suite, held-out tests, red-teaming and release criteria.

10. Roadmap
Lay out phases, team roles, budget ranges, main risks and go/no-go checkpoints.

Show the assumptions behind every number, separate established results from estimates, cite public sources where they exist, and say clearly where the answer is uncertain.
~~~
