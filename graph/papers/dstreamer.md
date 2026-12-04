---
id: paper:dstreamer
type: paper
title: 'DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR'
authors:
- Nikhil Bhendawade
- Chris Bartels
- Lokesh Boominathan
- Seyed Mohsen Moosavi Dezfooli
- Moin Nabi
- Irina Belousova
year: 2026
month: 12
arxiv_id: '2612.04814'
url: https://arxiv.org/abs/2612.04814
methods:
- method:dstreamer
cites:
- paper:miles
- paper:uno
- paper:s3r
- paper:ngramrl
- paper:specopd
tags:
- speculative-decoding
- rlvr
- serving
- diffusion
- active
---

# DStreamer

## Abstract Summary
DStreamer drafts with a diffusion adapter on the target KV cache and verifies losslessly, with no separate draft KV. DStreamer++ realigns the adapter to an evolving RLVR policy with acceptance-aligned GRPO while keeping exact on-policy rollouts. Distinct from Uno / S3R / NgramRL / SpecOPD.

## Key Contributions
1. Single-pass diffusion streaming adapter that reuses the target KV.
2. Acceptance-aligned GRPO of complete proposal paths against the verifier used at rollout.
3. DStreamer++ tracks speculative drift during online RLVR without changing the rollout distribution.

## Empirical Highlights
Up to 3.8x aggregate serving throughput vs AR at matched per-request rate, outer frontier vs DFlash and EAGLE-3. DStreamer++ 1.93–2.15x end-to-end RLVR on Qwen3-4B/8B/14B under synchronous 8xH100 GRPO, quality preserved. Code apple-aiml-research/ml-dStreamer (`code_status: released`).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.04814`
- Code: `https://github.com/apple-aiml-research/ml-dStreamer`
