# Geonhang Heo · 허건행

I’m an undergraduate at UNIST working on **LLM inference and training efficiency**. I build and benchmark systems on NVIDIA H200 GPUs, from pretraining runs to the gateways that deliver generated tokens.

## What makes an inference system faster?

In a [Qwen3-8B experiment](https://github.com/hang154/h200-llm-inference-optimization) with 32,768-token prompts at 8 requests per second, the public EAGLE-3 drafter increased output throughput from **461 to 805 tokens/s**. Median time to first token also rose, from 124 to 134 ms. I keep both measurements because they answer different questions for a team serving real users.

## Selected work

| Project | What you can explore |
| --- | --- |
| [H200 inference experiments](https://github.com/hang154/h200-llm-inference-optimization) | Speculative decoding, FP8 KV cache, workload sweeps and reproduction scripts |
| [Qwen serving systems](https://github.com/hang154/qwen-serving-systems) | Routing requests across two resident 27B backends under concurrent load |
| [H200 pretraining lab](https://github.com/hang154/h200-pretraining-optimizer-lab) | Training from scratch, AdamW experiments, scaling and recovery |
| [Math reasoning post-training](https://github.com/hang154/math-reasoning-posttraining) | SFT and GRPO experiments with Qwen and Nemotron |

## Research interests

I’m interested in how input representations change the compute required to learn a task, and how to measure agent success beyond a successful API response.

I welcome reproductions and technical questions in the relevant repository’s issues. 한국어와 영어로 소통할 수 있습니다.
