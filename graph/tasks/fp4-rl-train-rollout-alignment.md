---
id: task:fp4-rl-train-rollout-alignment
type: task
title: "FP4 RL Train–Rollout Quantization Alignment"
domain: "post-training"
summary: "Stabilize native FP4 / NVFP4 reinforcement learning when the train-side rounding grid disagrees with rollout-side quantization, especially on MoE LMs."
scope: "Low-precision RL train–rollout mismatch. Dual-active first hops are TRACE (rollout-guided QAT that caches mantissa/scale) and TRIAGE (direction-aware mismatch stabilization). Not native FP4 pretrain from scratch, not the Pass@1 loss, not the production RL engine."
out_of_scope:
  - "Native FP4 forward/backward hardware training from scratch (Quartet-II / MXFP4)"
  - "Dense math/code Pass@1 RLVR loss (CISPO)"
  - "MoE/VL RLVR algorithm (SAPO)"
  - "Frontier RL post-train engine (Miles)"
  - "W4A4 PTQ noise law (KBBQ)"
redirects:
  - when: "end-to-end NVFP4/MXFP8 RL with stochastic rounding at weight-sync (not TRACE/TRIAGE default / not BF16+SR / not Fair Cast)"
    to: "method:e2e-lowprec-rl"
  - when: "sampler-side transport KL / HCT (Transport KL; not TRACE/TRIAGE default / not Grace / not Gumbel)"
    to: "method:transport-kl"
  - when: "refresh vs reweight for lag vs engine discrepancy / leak from top-K logp (Grace; not TRACE/TRIAGE default / not DLC)"
    to: "method:grace"
  - when: "sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not TRACE/TRIAGE default / not RSC)"
    to: "method:seqsc"
  - when: "train the sampler not the trainer / replay hidden states logits routing (Sampler Replay; not TRACE/TRIAGE default / not Gumbel)"
    to: "method:sampler-replay"
  - when: "shared-Gumbel sampler/trainer token substitution (Gumbel Substitution; not TRACE/TRIAGE default)"
    to: "method:gumbel-substitution"
  - when: "stochastic rounding on FP32→BF16 RLVR shadow (BF16+SR; not TRACE/TRIAGE default)"
    to: "method:bf16-sr"
  - when: "symmetric residual-corrected FP4 MoE RL (MoeResQ; not TRACE/TRIAGE default)"
    to: "method:moeresq"
  - when: "discrepancy-lag correction of sampler/trainer mismatch (DLC)"
    to: "method:dlc"
  - when: "unbiased fp32 to bf16 export of the served copy (Fair Cast)"
    to: "method:fair-cast"
  - when: "end-to-end MXFP8 RL train-rollout grid matching on Blackwell"
    to: "method:mxfp8-rl"
  - when: "rounding-location alignment between inference and train for RL (not NVFP4 QAT)"
    to: "method:rounding-align-rl"
  - when: "rounding-location alignment between inference and train for RL (not NVFP4 QAT)"
    to: "method:rounding-align-rl"
  - when: "native NVFP4 RL execution alignment (miniTE)"
    to: "method:minite"
  - when: "native FP4 forward/backward hardware training from scratch, not RL train–rollout mismatch"
    to: "task:fp4-hardware-training"
  - when: "single-turn dense math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "MoE/VL RLVR loss rather than FP4 train–rollout alignment"
    to: "task:math-code-rl-moe"
  - when: "production post-train stack rather than FP4 RL numerics"
    to: "task:frontier-rl-posttrain-stack"
  - when: "INT4 KV-cache async RLVR rollouts with INT8 sink/recent protection (not NVFP4 train–rollout mismatch)"
    to: "method:kv4-rl"
current_sota:
  - method: method:trace
    as_of: "2026-10-07"
    benchmark: "Qwen3.5-35B-A3B / 122B-A10B / Qwen3.8-Flash-Next FP4 RL"
    metric: "rollout speedup vs unaligned FP4 RL"
    value: "up to 5.4× rollout speedup"
    notes: "TRACE (2610.07767). Dual-active with TRIAGE. Method status active. Does not replace Quartet-II."
  - method: method:triage
    as_of: "2026-10-07"
    benchmark: "Qwen3-4B / Qwen3-30B-A3B native NVFP4 RL, >34500 GPU-h B300"
    metric: "rollout throughput vs BF16"
    value: "up to 2.3×"
    notes: "TRIAGE (2610.07043). Dual-active with TRACE. Method status active. No head-to-head vs TRACE."
methods:
  - method:e2e-lowprec-rl
  - method:transport-kl
  - method:grace
  - method:seqsc
  - method:sampler-replay
  - method:gumbel-substitution
  - method:bf16-sr
  - method:moeresq
  - method:dlc
  - method:fair-cast
  - method:mxfp8-rl
  - method:rounding-align-rl
  - method:rounding-align-rl
  - method:minite
  - method:kv4-rl
  - method:trace
  - method:triage
  - method:quartet-ii
  - method:mxfp4-mi355x
  - method:sapo
  - method:cispo
last_reviewed: '2026-12-14'
tags:
  - post-training
  - quantization
  - fp4
  - nvfp4
  - rl-alignment
  - moe
---

# FP4 RL Train–Rollout Quantization Alignment

## Problem Definition
Native FP4 / NVFP4 RL is not the same problem as training from scratch in FP4. The train-side rounding grid can disagree with rollout-side quantization; MoE routing amplifies the mismatch. This task owns **aligning or stabilizing that grid**, not the kernel of Pass@1 RLVR and not Quartet-II pretrain.

This is **not** native FP4 hardware training from scratch.

## Evaluation Protocol
- **Primary Benchmarks**: MoE LM RL rollouts under FP4/NVFP4 (Qwen3.5-35B-A3B / 122B-A10B; Qwen3-4B / 30B-A3B); rollout throughput and end-to-end step time versus unaligned FP4 RL.
- **Evaluation Pitfalls**: TRACE and TRIAGE have **no head-to-head**. TRACE caches rollout mantissa/scale into QAT; TRIAGE rebalances amplifying negative-advantage/negative-gap updates. Do not retarget Quartet-II.

## SOTA Recommendation (as of 2026-10-07)
- **Optional end-to-end NVFP4/MXFP8 with SR at weight-sync (not this first hop)**: `method:e2e-lowprec-rl` (`arXiv:2612.18291`). Round-to-nearest drops small RL updates on a released 4-bit grid. Inkling 2 Mini 26B TMax FP4-SR 8.0±1.1 vs FP4-RN 3.3±0.7 vs BF16-RN 3.6±0.9. MUST NOT reuse slug `bf16-sr`. Mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE. No public code. Does not replace TRACE / TRIAGE.
- **Optional sampler-side transport KL (not this first hop)**: `method:transport-kl` (`arXiv:2612.08976`). HCT transports the sampler toward the trainer. Qwen3-4B TACO/DeepCoder → LiveCodeBench 279 cycle 300 HCT 43.37/52.69 vs No KL +2.51/+1.43; HCT-SG peak cycle 275 44.53/53.76. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. No public code. Mention on `task:agentic-async-rl`. Does not replace TRACE / TRIAGE.
- **Optional refresh vs reweight on leak (not this first hop)**: `method:grace` (`arXiv:2612.02058`). Center every step; refresh when lag leak exceeds budget; truncate when engine discrepancy grows. Highest in 9/9; 7–9× fewer refreshes vs on-policy under stale sampler; +up to 4.4 pts vs SC+TIS under NVFP4. Distinct from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel. No public code. Mention on `task:agentic-async-rl`. Does not replace TRACE / TRIAGE.
- **Optional sequence-level score centering (not this first hop)**: `method:seqsc` (`arXiv:2612.02448`). Optional stopping on a mean-one running ratio. +14.6 / +12.7 / +6.6 vs token-level SC for Seq-TIS / GSPO / TOPR. Distinct from RSC / Grace / TRACE. No public code. Mentions on `task:math-code-rl-moe` / `task:math-code-rl-dense` / `task:agentic-async-rl`. Does not replace TRACE / TRIAGE.
- **Optional sampler replay (not this first hop)**: `method:sampler-replay` (`arXiv:2611.41862`). Train the sampler by replaying hidden states, logits, and routing; Score Centering is the logits-only special case. Outperforms TIM baselines under quantization / perturbation / staleness. Mentions on `task:math-code-rl-dense` / `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / Gumbel Substitution / DLC / RSC. No public code. Does not replace TRACE / TRIAGE.
- **Optional shared-Gumbel token substitution (not this first hop)**: `method:gumbel-substitution` (`arXiv:2611.27375`). Sampler/trainer share public Gumbel; trainer substitutes \(v^*=\arg\max(\ell^p+G)\). Lab uncorrected drift 170–4800×. 9B Reliquary 158 steps / 15.75B tokens match 0.979, 1.21% substituted. SWE-bench 17.3→43.6. Code reliquadotai/reliquary. Mention on `task:agentic-async-rl`. Does not replace TRACE / TRIAGE.
- **Optional BF16 stochastic rounding (not this first hop)**: `method:bf16-sr` (`arXiv:2611.13545`). FP32-shadow→BF16 SR matches FP16 RLVR speed; raising LR also matches speed but increases KL. Distinct from Fair Cast. No public code. Does not replace TRACE / TRIAGE.
- **Optional residual-corrected FP4 MoE RL (not this first hop)**: `method:moeresq` (`arXiv:2611.04376`). Qwen3-30B-A3B GRPO AMC23 84.45 vs BF16 85.10 vs HiF4 65.23. Simulated HiF4; routers BF16. No public code. Does not replace TRACE / TRIAGE.
- **Primary (rollout-guided QAT, this task only)**: **TRACE** (`method:trace`, `paper:trace` `arXiv:2610.07767`). Status `active`. Dual-active with TRIAGE.
- **Primary (direction-aware NVFP4 mismatch, this task only)**: **TRIAGE** (`method:triage`, `paper:triage` `arXiv:2610.07043`). Status `active`. Dual-active with TRACE.
- **Not This Task**: `method:quartet-ii` remains native FP4 hardware training; `method:cispo` / `method:sapo` remain the RL losses.
- **Optional INT4 KV rollout cache (not this first hop)**: `method:kv4-rl` (`arXiv:2610.14448`). 1.80× rollout vs BF16 KV on Qwen3-8B-Base GRPO; naive INT4 −5.24pp MATH-500 even with TIS. No public code. Does not replace TRACE / TRIAGE.
- **Optional native NVFP4 RL execution path**: `method:minite` (`arXiv:2610.23928`). Qwen3-30B-A3B 33540 tok/s, 1.39x BF16. Weight/format match is not enough. Dual-active with TRACE/TRIAGE. Does not replace Quartet-II.
- **Optional discrepancy-lag correction**: `method:dlc` (`arXiv:2610.40945`). Centers numerical discrepancy, clips lag ratio, ESS<0.5 resync. Code Skylanding/Training-Inference-Mismatch. Does not replace TRACE / TRIAGE.
- **Optional unbiased bf16 export**: `method:fair-cast` (`arXiv:2610.41073`). 18/25 seed-pairs ahead, mean +6.1. Code andrewgcodes/faircast. Distinct from Rounding-Align RL. Does not replace TRACE / TRIAGE.
