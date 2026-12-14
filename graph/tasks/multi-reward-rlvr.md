---
id: task:multi-reward-rlvr
type: task
title: "Multi-Reward RLVR Aggregation"
domain: "post-training"
summary: "Group-relative RLVR when several reward components are optimized jointly: correlated large-scale rewards must not suppress smaller ones, and sparse/slow rewards must not starve under batch density imbalance."
scope: "Multi-objective GRPO-family advantage aggregation (sum-then-normalize vs reward-wise then density-correct). First hop is CorrGRPO (correlation scale) + DARA (active-group density). Not single-reward Pass@1, not a CISPO replacement."
out_of_scope:
  - "Single-turn dense math/code Pass@1 with one verifier reward (CISPO)"
  - "MoE/VL RLVR loss rather than multi-reward aggregation (SAPO)"
  - "MoE train–infer engine mismatch IS (CIS-RL)"
  - "Cancellation-aware off-policy sequence masking (CARM)"
  - "Outcome-only long-horizon agent RL (CANOPY)"
redirects:
  - when: "concave power utilities for multi-objective RL (PowerRL; not Pearson/density aggregation / not Harmony)"
    to: "method:powerrl"
  - when: "calibrated reward-extrapolation multi-teacher OPD of flow-matching (CARE-OPD-flow; not Pearson/density aggregation / not prefix-replay CARE-OPD)"
    to: "method:care-opd-flow"
  - when: "weight-free dominance-volume multi-reward RL (Harmony; not Pearson/density aggregation)"
    to: "method:harmony"
  - when: "partial-order likelihood over Pareto rankings (POLPO; not Pearson aggregation)"
    to: "method:polpo"
  - when: "two-stage OT baseline + budget-neutral token credit (TACE)"
    to: "method:tace"
  - when: "grader-noise coefficient-set calibration on rubric GRPO (SetGRPO)"
    to: "method:setgrpo"
  - when: "gated-auxiliary projection so auxiliaries cannot reverse the primary (CONCUR)"
    to: "method:concur"
  - when: "priority-preserving primary/auxiliary advantage fusion (PAPO)"
    to: "method:papo"
  - when: "group Pareto-dominance reuse of conflict-filtered rollouts (GPDPO)"
    to: "method:gpdpo"
  - when: "reward-specific token-level credit (leave-one-out verifier replay; MRTPO)"
    to: "method:mrtpo"
  - when: "single-turn dense math/code Pass@1 RLVR (one verifier reward, not multi-reward aggregation)"
    to: "task:math-code-rl-dense"
  - when: "MoE/VL RLVR loss rather than multi-reward aggregation"
    to: "task:math-code-rl-moe"
  - when: "MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement)"
    to: "method:cis-rl"
  - when: "cancellation-aware off-policy response mask (absolute token log-ratios)"
    to: "method:carm"
  - when: "outcome-only long-horizon interactive agent RL"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "lexicographic priority multi-objective OPD from reward-specialist teachers (not scalarized multi-reward RL)"
    to: "method:lmopd"
  - when: "protocol-level rubric grouping so criteria cannot compensate (not Pearson/density aggregation)"
    to: "method:prorubric"
  - when: "preference-conditioned per-objective LoRA GRPO (LambdaMix; not Pearson/density aggregation)"
    to: "method:lambdamix"
current_sota:
  - method: method:corrgrpo
    as_of: "2026-10-02"
    benchmark: "Qwen2.5-Coder-7B-Instruct coding Avg Pass@1 (LeetCodeDataset / HumanEval / MBPP / LCB v6)"
    metric: "Pass@1 average vs GRPO / GDPO"
    value: "51.49 vs GRPO 47.28 / GDPO 48.88 / base 47.64"
    notes: "CorrGRPO (2609.36820). Pearson-normalizes multi-reward covariances. Dual-active with DARA (no head-to-head). Method status active. Does not replace CISPO."
  - method: method:dara
    as_of: "2026-10-02"
    benchmark: "Tool calling format compliance / math length compliance vs GDPO"
    metric: "steps to high / near-saturated compliance"
    value: "up to 26% fewer steps (tool format) / 65% fewer steps (math length); competitive final score"
    notes: "DARA (2610.00574). Inverse-sqrt density on advantage energy. Dual-active with CorrGRPO. GDPO is prior art, not a library node. Does not replace CISPO."
methods:
  - method:powerrl
  - method:care-opd-flow
  - method:harmony
  - method:polpo
  - method:lambdamix
  - method:tace
  - method:setgrpo
  - method:concur
  - method:papo
  - method:gpdpo
  - method:mrtpo
  - method:prorubric
  - method:corrgrpo
  - method:dara
  - method:cispo
  - method:grpo
  - method:dr-grpo
  - method:carm
  - method:lmopd
last_reviewed: '2026-12-14'
tags:
  - post-training
  - rl-alignment
  - multi-reward
  - grpo
  - corrgrpo
  - dara
---

# Multi-Reward RLVR Aggregation

## Problem Definition
GRPO-family trainers often sum several reward components (format, correctness, efficiency, safety, tool schema) then std-normalize the total. Pairwise covariances make that denominator; large-scale correlated rewards dominate and shrink advantages on smaller signals. Reward-wise GDPO-style normalization removes some collapse but still leaves batch-level imbalance: sparse or nearly saturated rewards are active in fewer groups, so their advantage energy is starved. This task owns **how multi-reward advantages are aggregated**, not the Pass@1 loss and not train–infer IS.

This is **not** single-reward CISPO, not SAPO, and not CARM's off-policy sequence mask.

## Evaluation Protocol
- **Primary Benchmarks**: coding with multi-component rewards (Pass@1 + efficiency), tool calling (accuracy + format), agent utility vs security; learning-speed (steps to compliance) when density is the complaint.
- **Evaluation Pitfalls**: Do not treat a CISPO Pass@1 number as this task. GDPO is prior art in both papers and is **not** a library method. CorrGRPO and DARA have **no head-to-head**; they fix different residuals (Pearson scale vs active-group density).

## SOTA Recommendation (as of 2026-10-02)
- **Optional concave power utilities (not this Pearson/density hop)**: `method:powerrl` (`arXiv:2612.17821`). Rewrites group advantages with \(p^{r-1}\), default \(r=0.5\). AIME24/25/MMLU-Pro HV 0.356/0.275/0.395 vs ORBIT 0.319/0.243/0.377; mid AIME25 29.0 at 3.3K vs ORBIT 26.0 at 4.9K. Mention on `task:math-code-rl-dense`. Distinct from Harmony / CorrGRPO / DARA / LambdaMix. GitHub Zanette-Labs/PowerRL HTML-only. Does not replace CorrGRPO / DARA.
- **Related calibrated reward-extrapolation flow OPD (not this Pearson/density hop; not prefix-replay CARE-OPD)**: `method:care-opd-flow` (`arXiv:2612.16783`) on `task:posttrain-diffusion`. SD3.5-M LoRA r=32 dense Pick / OCR / GenEval 23.70 / 95.09 / 97.00 vs teachers 23.70 / 93.77 / 95.08. MUST NOT reuse slug `care-opd`. Distinct from Harmony / LMOPD / CorrGRPO / DARA. Does not replace CorrGRPO / DARA.
- **Optional weight-free dominance volume (not this Pearson/density hop)**: `method:harmony` (`arXiv:2612.11922`). Never scalarizes; trains to enlarge dominance volume. SD3.5-M DiffusionNFT PickScore 23.83 / ImageReward 1.41 vs CorrGRPO-norm 22.64 / 1.19; weakest-reward 0.93 vs 0.72/0.67; Safe RLHF most helpful 75.3%; over-refusal 1.2% vs weighted 60.0% / CorrGRPO 98.4%. Mention on `task:posttrain-diffusion`. Code announced ma-xu/Harmony. Distinct from CorrGRPO / DARA / POLPO / LambdaMix. Does not replace CorrGRPO / DARA.
- **Optional Pareto listwise likelihood (not this Pearson/density hop)**: `method:polpo` (`arXiv:2611.19064`). Maximizes probability of rankings consistent with Pareto dominance across verifiers. Distinct from `method:gpdpo`. No public code. Does not replace CorrGRPO / DARA.
- **Primary (correlation / scale, this task only)**: **CorrGRPO** (`method:corrgrpo`, `paper:corrgrpo` `arXiv:2609.36820`). Keep the centered total reward; replace covariance-sum std with Pearson-correlation-sum. Status `active`. Dual-active with DARA.
- **Primary (density / sparse rewards, this task only)**: **DARA** (`method:dara`, `paper:dara` `arXiv:2610.00574`). Inverse-sqrt active-group density on GDPO-style reward-wise advantages. Status `active`. Dual-active with CorrGRPO.
- **Not This Task**: `method:cispo` remains dense Pass@1; `method:sapo` remains MoE/VL; `method:cis-rl` remains train–infer IS; `method:carm` remains off-policy sequence masking.
- **Optional priority-ordered multi-teacher OPD (not this scalarized RL task)**: `method:lmopd` (`arXiv:2610.02359`) on `task:student-distillation`. Lexicographic specialist OPD, not Pearson/density GRPO aggregation. Does not replace CorrGRPO or DARA.
- **Not this task (protocol-level rubric structure)**: `method:prorubric` (`arXiv:2609.38847`) on `task:outcome-only-long-horizon-agent-rl`. Additive sums let criteria compensate. Does not replace CorrGRPO / DARA.

- **Optional reward-specific token credit**: `method:mrtpo` (`arXiv:2610.21439`). Leave-one-out verifier replay. Qwen2.5-Coder-7B SQL avg 73.15 vs GDPO 71.55. Code zhaihaotian/MRTPO. Does not replace CorrGRPO / DARA.
- **Optional preference-conditioned LoRA family (not this aggregation default)**: `method:lambdamix` (`arXiv:2611.09634`). One LoRA per objective; preference vector mixes adapters and weights separately normalized rewards. Qwen3.5-9B PKU-SafeRLHF HV $0.8735$ vs prompt $0.7760$; GSM8K-IF HV $0.8099$ vs GRPO $0.6947$. Code ckarouzos/lambdamix. Does not replace CorrGRPO / DARA.
