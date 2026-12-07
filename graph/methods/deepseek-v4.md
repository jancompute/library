---
id: method:deepseek-v4
type: method
title: "DeepSeek-V4 MoE Architecture"
category: "architecture"
status: sota
sota_for:
  - task:pretrain-moe-frontier
supersedes:
  - method:deepseek-v3
do_not_use_for:
  - when: "MiniMax Sparse Attention 2 / MSA2 native sparse attn (not V4 / not SAS gated budget)"
    reason: "DeepSeek-V4 remains the MoE pretrain template; MSA2 is sparse attention inside MiniMax-M4"
    use_instead: "method:minimax-sa2"
  - when: "inference deactivation must match train-time weight rule"
    reason: "Gotcha on expert-deactivation PPL; does not retarget DeepSeek-V4"
    use_instead: "paper:moe-expert-deactivation-weight-rule"
  - when: "nested sparsity for scalable pretraining and continual learning (NESTOR)"
    reason: "NESTOR is nested sparsity; DeepSeek-V4 / Kimi-K3 remain the MoE template"
    use_instead: "method:nestor"
  - when: "training-free MoE compression via groupwise subspace sharing and pruning (GS-MoE)"
    reason: "DeepSeek-V4 remains the MoE pretrain template; GS-MoE is post-hoc expert compression"
    use_instead: "method:gs-moe"
  - when: "training-free MoE expert prune by routing entropy (SPARE)"
    reason: "DeepSeek-V4 remains the MoE pretrain template; SPARE allocates a prune budget from routing entropy"
    use_instead: "method:spare-moe"
papers:
  - paper:moe-expert-deactivation-weight-rule
  - paper:deepseek-v4
recipes:
  - recipe:deepseek-v4
claims:
  - benchmark: "Frontier MoE Benchmarks & Compute Scaling"
    metric: "compute-optimal loss & inference throughput"
    value: "Frontier SOTA MoE Architecture Template"
    baseline: "DeepSeek-V3"
    date: "2026-08-26"
    verified: true
    notes: "Advanced Multi-Head Latent Attention (MLA), dynamic multi-token prediction heads, and ultra-fine-grained expert routing."
tags:
  - architecture
  - moe
  - frontier
  - deepseek-v4
  - sota
---

# DeepSeek-V4 MoE Architecture

## Method Overview
DeepSeek-V4 establishes the state-of-the-art sparse Mixture-of-Experts architecture:
1. **Multi-Head Latent Attention (MLA)**: Low-rank key-value projection compression reducing KV cache footprint during generation.
2. **Fine-Grained Expert Routing**: Expanded expert pool with auxiliary-loss-free load balancing.
3. **Multi-Token Prediction**: Speculative prediction heads trained natively to accelerate inference throughput.
4. **Manifold-Constrained Hyper-Connections (mHC)**: Residual stream expanded to \(n \times d\) (\(n=4\)) with doubly stochastic Sinkhorn projection (`method:mhc`).

## Systems & Megakernel Training
- Distributed pretraining on Blackwell NVL72 clusters is accelerated using **Mixture-of-Kittens** (`method:mixture-of-kittens`), fusing dispatch, SwiGLU FFN, and combine into a single deterministic megakernel.

## When to Use
- Default SOTA architecture template for pretraining large-scale sparse MoE models. Co-default with Kimi-K3 for frontier deployments.

## Relation to Existing SOTA
- Remains the frontier MoE architecture co-default with `method:kimi-k3`. `method:qwen38-next` is an adjacent Qwen-style hybrid residual recipe; `method:ce-moe` is an optional expert-layout niche; `method:smelt` is a compute-matched looped-MoE recipe on `task:compute-matched-moe-looped-pretrain`. None of those replace DeepSeek-V4. `method:deepseek-v41-flash` is a different family (input-heavy agentic / KV-compressed CED serving), not a replacement of this pretrain template. `method:recurrent-looped-transformer` is an experimental recurrent CED LM, not this MoE stack.

## Supersession
- Supersedes `method:deepseek-v3` as the canonical architecture template.
