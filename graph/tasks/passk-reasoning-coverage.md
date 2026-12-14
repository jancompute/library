---
id: task:passk-reasoning-coverage
type: task
title: "Math/Code RLVR for Pass@K Coverage without Backward Pass"
domain: "post-training"
summary: "Verifiable math/code post-training when the objective is Pass@K / reasoning-path coverage or a no-backward memory budget, rather than Pass@1 alone."
current_sota:
  - method: method:es-reasoning
    as_of: "2026-08-31"
    benchmark: "GSM8K Easy Setting averages and DeepScaleR Hard Setting math average (AIME24/AIME25/AMC23/MATH500)"
    metric: "Pass@1 / Pass@16 / Pass@32"
    value: "ES beats GRPO on Pass@16/@32 while still lifting Pass@1 over base; ES then GRPO keeps most of GRPO Pass@1 and the best Hard Pass@32"
    notes: "ES-reasoning (2608.27351). CISPO remains the Pass@1 dense RLVR default on task:math-code-rl-dense. GRPO stays retired."
methods:
  - method:bdrl
  - method:cair
  - method:team-grpo
  - method:roam-grpo
  - method:es-reasoning
  - method:cispo
  - method:grpo
  - method:dapo
  - method:datpo
  - method:dart-es
redirects:
  - when: "train expected success under a distribution over test-time sampling budgets (BDRL; not ES-reasoning / not Pass@1 CISPO)"
    to: "method:bdrl"
  - when: "intra-group consensus reward plus extrinsic outcome (CaIR; not ES-reasoning / not ExpDis / not ROAM-GRPO)"
    to: "method:cair"
  - when: "group-dependent coverage rewards / Team-GRPO (not ES-reasoning)"
    to: "method:team-grpo"
  - when: "routed off-mode GRPO diversity (ROAM-GRPO; not ES-reasoning)"
    to: "method:roam-grpo"
  - when: "pass@1 vs pass@k no-free-lunch under RLVR"
    to: "paper:rlvr-no-free-lunch"

last_reviewed: '2026-12-14'
tags:
  - post-training
  - rl-alignment
  - passk
  - evolution-strategies
  - es-reasoning
---

# Math/Code RLVR for Pass@K Coverage without Backward Pass

## Problem Definition
Post-train a dense reasoner on verifiable math/code rewards when repeated-sampling coverage (Pass@K) matters, or when backward-pass memory is unavailable. GRPO-style policy gradients often raise Pass@1 while collapsing entropy and dropping large-K versus the base model. This is not the default labeled Pass@1 RLVR task.

## Evaluation Protocol
- **Primary Benchmarks**: Easy setting — GSM8K post-train, Pass@K on GSM8K/CSQA/HotpotQA/Countdown/GPQA/MBPP. Hard setting — DeepScaleR on DeepSeek-R1-Distill-Qwen-1.5B, math average over AIME24/AIME25/AMC23/MATH-500.
- **Evaluation Pitfalls**: FLOP-match uses N=32 ES directions versus GRPO G=8. Do not revive GRPO as the library default. Pass@1-first labeled RLVR stays `method:cispo`.

## SOTA Recommendation (as of 2026-09-09)

- **Related expected success under a budget distribution (not this Pass@K default)**: `method:bdrl` (`arXiv:2612.18022`). Reweights prompts by success probability under a mixture of test-time budgets. Qwen3-4B BeyondAIME GRPO pass@1 4.0→9.4 but pass@4096 65.0→55.0; BDRL-K8 9.6 / 83.0. Mention on `task:math-code-rl-dense`. Distinct from ES-reasoning / CISPO / CaIR / ROAM-GRPO. No public code. Does not replace ES-reasoning or CISPO.
- **Related intra-group consensus plus outcome reward (not this Pass@K default)**: `method:cair` (`arXiv:2612.16560`) on `task:math-code-rl-dense`. AIME2025 Qwen3-8B Pass@256 81.6 vs GRPO 67.8 / DAPO 77.4. Code shi-rq/CaIR. Distinct from ES-reasoning / ExpDis / ROAM-GRPO. Does not replace ES-reasoning.
- **Optional group-dependent GRPO (not this Pass@K default)**: `method:team-grpo` (`arXiv:2611.02404`) on `task:math-code-rl-dense`. Does not replace ES-reasoning.
- **Optional routed off-mode GRPO diversity (not this Pass@K default)**: `method:roam-grpo` (`arXiv:2611.25926`). pass@16 +4.7%; embedding cosine distance 1.5–2× on MATH lvl5. No public code. Mention on `task:math-code-rl-dense`. Distinct from Team-GRPO / DART-ES / DATPO. Does not replace ES-reasoning.
- **Primary Method (Pass@K / coverage / no-backward)**: **ES-reasoning** (`method:es-reasoning`, `paper:es-reasoning` `arXiv:2608.27351`). Unchanged.
- **Tree-rollout coverage sibling**: `method:datpo` (`arXiv:2609.08650`) difficulty-adaptive sentence-entropy trees. Active. Does not replace ES-reasoning or CISPO.
- **Optional difficulty-aware ES plug-in**: `method:dart-es` (`arXiv:2610.06993`) reweight + targeted replay. GSM8K 73.53 vs ES 72.07. Code szs777/DART-ES-Code. Does not replace ES-reasoning or CISPO.
- **Gotcha (sharpening vs coverage)**: `paper:sharpening-tax` (`arXiv:2610.01509`). RL post-training can raise Pass@1 while collapsing Pass@K, including on agentic tasks. Diagnostic, not a trainer. PTGS in that paper is not a library method. Does not replace ES-reasoning or CISPO.
- **Pass@1 default when labels exist**: **CISPO** (`method:cispo`) on `task:math-code-rl-dense`. Sequential ES then GRPO is a Pareto composition in the ES paper, not a GRPO revival.
