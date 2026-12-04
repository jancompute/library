---
id: method:dstreamer
type: method
title: DStreamer
category: training-systems
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'production post-train stack rather than speculative RL rollouts'
  reason: 'Miles remains the production engine; DStreamer is a lossless in-model speculative adapter for serving and online RLVR'
  use_instead: method:miles
- when: 'lossless multi-token / diffusion-augmented AR serving (Uno default)'
  reason: 'Uno remains that first hop; DStreamer is acceptance-aligned diffusion streaming with no separate draft KV'
  use_instead: method:uno
- when: 'fast RL rollouts via self-sparse speculative decoding (same-policy sparse draft, dense verify)'
  reason: 'S3R is same-policy sparse-draft / dense-verify; DStreamer reuses the target KV with a diffusion adapter'
  use_instead: method:s3r
- when: 'rollout-aware n-gram speculative decoding for structured-generation RL (NgramRL)'
  reason: 'NgramRL is n-gram speculation; DStreamer is a diffusion in-model adapter'
  use_instead: method:ngramrl
- when: 'branch-parallel OPD for speculative drafters (SpecOPD; not serving)'
  reason: 'SpecOPD distills speculative drafters; DStreamer is serving/RLVR speculation, not OPD'
  use_instead: method:specopd
assumptions:
- 'Lossless speculative decoding with a single-pass diffusion adapter on the target KV. DStreamer++ adds acceptance-aligned adapter GRPO while task rewards update the frozen-proposal policy. Distinct from Uno / S3R / NgramRL / SpecOPD. Code apple-aiml-research/ml-dStreamer as of 2026-12-04.'
last_reviewed: '2026-12-04'
papers:
- paper:dstreamer
recipes:
- recipe:dstreamer
claims:
- benchmark: 'Qwen / GPT-OSS serving frontier; Qwen3-4B/8B/14B synchronous 8xH100 GRPO'
  metric: 'aggregate throughput vs AR at matched per-request rate / E2E RLVR speedup vs AR-GRPO'
  value: 'up to 3.8x serving; DStreamer++ 1.93-2.15x E2E RLVR'
  baseline: 'AR / DFlash / EAGLE-3 / frozen DStreamer'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.04814'
  notes: 'No separate draft KV. Adapter updates do not change the current-policy rollout distribution. Distinct from Uno / S3R / NgramRL. Code released.'
tags:
- speculative-decoding
- rlvr
- serving
- diffusion
- active
---

# DStreamer

## Method Overview
DStreamer is a lossless speculative decoder that drafts with a single-pass diffusion adapter attending to the target model's KV cache. There is no separate draft KV. DStreamer++ keeps the same verification and trains the adapter with acceptance-aligned GRPO while task rewards update the policy, so rollouts stay exact samples from the current policy as it moves.

## When to Use
- Throughput-oriented serving or synchronous online RLVR where generation dominates step time and a separate draft KV is too expensive.

## When NOT to Use
Production stack remains `method:miles`. Diffusion-augmented AR serving remains `method:uno`. Same-policy sparse-draft RL remains `method:s3r`. N-gram structured RL remains `method:ngramrl`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:frontier-rl-posttrain-stack` with a mention on `task:diffusion-augmented-ar`. Distinct from Miles / Uno / S3R / NgramRL / SpecOPD. Does **not** replace Miles or Uno.

## Gotchas & Failure Modes
- Frozen DStreamer still sees speculative drift as the RLVR policy moves; DStreamer++ is the online adapter.
- Headline 3.8x is aggregate serving throughput at matched per-request rate, not a locked bake-off against Uno.
