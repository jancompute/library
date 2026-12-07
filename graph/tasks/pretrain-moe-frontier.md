---
id: task:pretrain-moe-frontier
type: task
title: "Pretrain Mixture-of-Experts (MoE) Architecture at Scale"
domain: "pretraining"
summary: "Frontier pretraining of sparse Mixture-of-Experts (MoE) architectures with multi-head latent attention and multi-token prediction."
scope: "Frontier MoE pretrain architecture template. Co-default is DeepSeek-V4 + Kimi-K3."
out_of_scope:
  - "Input-heavy agentic / KV-compressed CED serving (DeepSeek-V4.1-Flash)"
  - "Compute-matched looped MoE (SMELT)"
  - "Recurrent CED all-token recurrence (RLT)"
  - "Communication-efficient expert layout as the architecture default (CE-MoE stays niche)"
  - "NVL72 fused dispatch megakernel (Mixture-of-Kittens)"
  - "Olympiad specialist post-train (Nemotron IMO Gold)"
redirects:
  - when: "MiniMax Sparse Attention 2 / MSA2 native sparse attn (not V4 / not SAS gated budget)"
    to: "method:minimax-sa2"
  - when: "local ortho + on-demand global (Muon-LoGo; not V4 / not Muon2 / not EnergyCal)"
    to: "method:muon-logo"
  - when: "grouped Hyper-Connection residual read/write (GHC; not V4 / not cmHC / not TPHC)"
    to: "method:ghc"
  - when: "contract mHC permutation bases toward the Birkhoff barycenter (cmHC; not V4 / mHC default)"
    to: "method:cmhc"
  - when: "TP-grouped Hyper-Connections (TPHC; not V4 / mHC default)"
    to: "method:tphc"
  - when: "Hyper-Connection simplification without residual mixing (SimpleHC; not V4 / mHC default)"
    to: "method:simplehc"
  - when: "inference deactivation must match train-time weight rule"
    to: "paper:moe-expert-deactivation-weight-rule"
  - when: "Muon raises first MoE layer routing-bias span (not the architecture template)"
    to: "paper:muon-first-moe-layer"
  - when: "Muon MoE routed-expert loss-spike attenuation (EnergyCal; not the architecture template)"
    to: "method:energycal"
  - when: "nested sparsity for scalable pretraining and continual learning (NESTOR)"
    to: "method:nestor"
  - when: "training-free MoE compression via groupwise subspace sharing and pruning (GS-MoE)"
    to: "method:gs-moe"
  - when: "training-free MoE compression via groupwise subspace sharing and pruning (GS-MoE)"
    to: "method:gs-moe"
  - when: "training-free MoE expert prune by routing entropy (SPARE)"
    to: "method:spare-moe"
  - when: "distributionally robust MoE load-balancing objective (DRMoET / FLAME-MoE)"
    to: "method:drmoet"
  - when: "dense-to-MoE upcycling via learned binary-mask experts over a frozen FFN"
    to: "task:dense-to-moe-upcycling"
  - when: "per-expert Muon step-size multipliers from update–gradient alignment (ExpertMuon-Compass)"
    to: "method:expertmuon-compass"
  - when: "input-heavy agentic / KV-footprint / CED serving, not general MoE pretrain template"
    to: "task:input-heavy-agentic-moe-serving"
  - when: "compute-matched looped MoE (middle layers twice), not V4/K3 architecture"
    to: "task:compute-matched-moe-looped-pretrain"
  - when: "recurrent CED-style architecture (all-token recurrence / encoder memory / SWA decoder), not NTP MoE V4"
    to: "task:recurrent-encoder-decoder-lm"
  - when: "NVL72 fused dispatch+SwiGLU+combine megakernel"
    to: "task:train-moe-nvl72"
  - when: "olympiad-style natural-language proofs / IMO TTC rather than architecture"
    to: "task:olympiad-math-posttrain"
  - when: "text/vision/audio mixing laws on a multimodal MoE (not the architecture template)"
    to: "method:multimodal-data-mixtures"
current_sota:
  - method: method:deepseek-v4
    as_of: "2026-08-26"
    benchmark: "Frontier MoE Benchmarks & Throughput"
    metric: "compute-optimal loss"
    value: "Frontier Pareto SOTA"
    notes: "DeepSeek-V4 (2606.19348) + Kimi-K3 (2607.24653)."
  - method: method:kimi-k3
    as_of: "2026-08-26"
    benchmark: "Frontier MoE Benchmarks & Long-Context Throughput"
    metric: "Pareto FLOP-to-accuracy efficiency"
    value: "Frontier Co-Default SOTA"
    notes: "Kimi-K3 (2607.24653) architecture co-default with DeepSeek-V4."
methods:
  - method:minimax-sa2
  - method:muon-logo
  - method:ghc
  - method:cmhc
  - method:tphc
  - method:simplehc
  - method:energycal
  - method:nestor
  - method:gs-moe
  - method:gs-moe
  - method:spare-moe
  - method:multimodal-data-mixtures
  - method:expertmuon-compass
  - method:deepseek-v4
  - method:kimi-k3
  - method:deepseek-v3
  - method:nemotron-3-ultra
  - method:nemotron-3-super-latentmoe
  - method:mixture-of-kittens
  - method:apertus
  - method:glm-5
  - method:muonclip-kimi-k2
  - method:qwen38-next
  - method:ce-moe
  - method:moe-sparsity-hp-scaling
  - method:moe-data-repetition
  - method:nemotron-imo-gold
  - method:smelt
  - method:deepseek-v41-flash
  - method:recurrent-looped-transformer
  - method:drmoet
  - method:maskerade
last_reviewed: '2026-12-07'
tags:
  - pretraining
  - moe
  - frontier
---

# Pretrain Mixture-of-Experts (MoE) Architecture at Scale

## Problem Definition
Training sparse Mixture-of-Experts models enables scaling parameter capacity into hundreds of billions of parameters while keeping active FLOPs per token bounded.

## SOTA Recommendation (as of 2026-09-01)
- **Related on-demand full Muon ortho (not this architecture default)**: `method:muon-logo` (`arXiv:2611.39929`) on `task:llm-pretraining-optimization`. 0.4B MoE within 0.5% of Full Muon val loss; 65.0% less full-ortho comm. Code shenjiarun/Megatron-LM/tree/adaptivemuon. Does not replace DeepSeek-V4 / Kimi-K3 or Muon2.
- **Related grouped Hyper-Connections (not this architecture default)**: `method:ghc` (`arXiv:2611.31350`) on `task:llm-pretraining-optimization`. 13BA0.6B MoE 1.6775 / 43.96 vs IHC 1.6901 / 42.59. No public code. Does not replace DeepSeek-V4 / Kimi-K3 or mHC.
- **Related contracted Hyper-Connections (not this architecture default)**: `method:cmhc` (`arXiv:2611.27193`) on `task:llm-pretraining-optimization`. \(\lambda=0.97\) on first \(K=2\) layers. 6B-MoE −0.002 vs mHC at 71.5k. Code Newiz430/cmHC. Does not replace DeepSeek-V4 / Kimi-K3 or mHC.
- **Related TP-grouped Hyper-Connections (not this architecture default)**: `method:tphc` (`arXiv:2611.23026`) on `task:llm-pretraining-optimization`. Groups residual streams for tensor-parallel updates. TPHC8 beats mHC16 at 1.1B / 100B SlimPajama. Code wuyou2002/TPHC. Does not replace DeepSeek-V4 / Kimi-K3 or mHC.
- **Optional Hyper-Connection simplification (not this architecture default)**: `method:simplehc` (`arXiv:2611.05984`) on `task:llm-pretraining-optimization`. Matches mHC 15B/30B MoE with 2.4% extra train time vs vanilla. Does not replace DeepSeek-V4 / Kimi-K3 or mHC.
- **Architecture**: **DeepSeek-V4** (`method:deepseek-v4`, 2606.19348) + **Kimi-K3** (`method:kimi-k3`, 2607.24653). Unchanged.
- **Optimizer**: **MuonClip** (`paper:muonclip-kimi-k2`) / **Muon2** (`method:muon2`).
- **NVL72 Systems Megakernel**: **Mixture-of-Kittens** (`method:mixture-of-kittens`, `task:train-moe-nvl72`).
- **Adjacent Qwen-style hybrid residual recipe**: `method:qwen38-next` (`arXiv:2608.30320`). Does not replace DeepSeek-V4 / Kimi-K3 or Muon2.
- **Optional communication-efficient layout**: `method:ce-moe` (`arXiv:2608.28511`) when expert-parallel all-to-all dominates. Layout niche only.
- **Optional compute-matched looped MoE**: `method:smelt` (`arXiv:2609.01343`) on `task:compute-matched-moe-looped-pretrain`. Sibling of CE-MoE. Does not replace DeepSeek-V4 / Kimi-K3 / CE-MoE.
- **Input-heavy agentic / KV-compressed CED serving (not this template)**: `method:deepseek-v41-flash` on `task:input-heavy-agentic-moe-serving`. Different family from the V4 MoE pretrain template.
- **Experimental recurrent CED LM (not this template)**: `method:recurrent-looped-transformer` on `task:recurrent-encoder-decoder-lm`.
- **Optional LR/batch vs activation-ratio transfer**: `method:moe-sparsity-hp-scaling` (`arXiv:2609.08690`). Pretrain HP guidance. Does not replace DeepSeek-V4 / Kimi-K3.
- **Gotcha (repetition × sparsity)**: `method:moe-data-repetition` (`arXiv:2609.11917`). MoEs degrade from ~4× repeats; dense 80M tolerated 8×. Does not replace DeepSeek-V4 / Kimi-K3.
- **Gotcha (expert-deactivation weight rule)**: `paper:moe-expert-deactivation-weight-rule` (`arXiv:2611.05804`). Inference deactivation must match the train-time weight rule; matched PPL 1.4–73× intact vs mismatch 14–28,740×. Does not retarget DeepSeek-V4 / Kimi-K3.
- **Optional DRO load-balancing objective**: `method:drmoet` (`arXiv:2610.07207`, NeurIPS 2026). FLAME-MoE 10.3B seven-task avg 0.6767 vs FLAME 0.6625. Does not replace DeepSeek-V4 / Kimi-K3.
- **Not this task (dense-to-MoE upcycling)**: `method:maskerade` on `task:dense-to-moe-upcycling` (`arXiv:2610.07809`). Does not replace DeepSeek-V4 / Kimi-K3.
- **Olympiad specialist post-train on Ultra (not this architecture task)**: `method:nemotron-imo-gold` on `task:olympiad-math-posttrain`.
- **Optional multimodal mixture laws (not this architecture default)**: `method:multimodal-data-mixtures` (`arXiv:2610.14423`). Does not replace DeepSeek-V4 / Kimi-K3.
