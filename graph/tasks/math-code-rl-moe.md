---
id: task:math-code-rl-moe
type: task
title: "Mathematical and Code RL Reasoning (MoE Policies)"
domain: "post-training"
summary: "Reinforcement learning for large-scale sparse Mixture-of-Experts (MoE) reasoning models."
redirects:
  - when: "variance-aware GSPO sequence clip from group reward std (VA-SPO; not SAPO default / not GAPO / not skipped VASPO)"
    to: "method:va-spo"
  - when: "sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not SAPO default / not RSC)"
    to: "method:seqsc"
  - when: "two-stage OT baseline + budget-neutral token credit (TACE; not SAPO default)"
    to: "method:tace"
  - when: "exact-KL prefix importance-ratio clipping (EPIC)"
    to: "method:epic"
  - when: "MoE bidirectional high-k then distill-back OPD (MoEvolve)"
    to: "method:moevolve"
  - when: "hierarchical routing control for agentic RL on MoE (operation-type experts)"
    to: "method:hierarchical-moe-routing-control"
  - when: "single-turn dense math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement, not SAPO default)"
    to: "method:cis-rl"
  - when: "cancellation-aware off-policy response mask (absolute token log-ratios)"
    to: "method:carm"
  - when: "multi-reward GRPO aggregation (Pearson covariance or density-aware)"
    to: "task:multi-reward-rlvr"
current_sota:
  - method: method:sapo
    as_of: "2026-08-26"
    benchmark: "Qwen3 MoE / MATH-500 MoE RL"
    metric: "pass@1 accuracy & MoE routing stability"
    value: "Default SOTA for MoE/VL RL"
    notes: "SAPO (2511.20347); GSPO only if Qwen3.5-Omni Talker."
methods:
  - method:va-spo
  - method:seqsc
  - method:tace
  - method:epic
  - method:moevolve
  - method:sapo
  - method:gspo
  - method:qwen35-omni
  - method:dr-grpo
  - method:grpo
  - method:rpb
  - method:esrl
  - method:bpo
  - method:cis-rl
  - method:carm
  - method:hierarchical-moe-routing-control
last_reviewed: '2026-12-10'
tags:
  - post-training
  - reasoning
  - moe
  - sapo
---

# Mathematical and Code RL Reasoning (MoE Policies)

## Problem Definition
Training sparse Mixture-of-Experts policies with reinforcement learning where dynamic expert routing introduces variance in token-level importance weights.

## SOTA Recommendation (as of 2026-08-26)
- **Optional variance-aware GSPO sequence clip (not SAPO default)**: `method:va-spo` (`arXiv:2612.14253`). Asymmetric sequence clip from group reward \(\sigma_r\). Qwen3-VL-2B/8B avg 39.26/49.56 vs DAPO 38.28/47.81 / GSPO 38.22/47.75; Qwen3-1.7B/8B text 45.5/60.7 vs DAPO 44.6/59.5 / GSPO 44.4/59.7. Mentions on `task:mllm-rl-prompt-curriculum` / `task:math-code-rl-dense`. Distinct from SAPO / GAPO / skipped VASPO 2610.20516. Code shufangxun/vaspo. Does not replace SAPO.
- **Optional sequence-level score centering (not SAPO default)**: `method:seqsc` (`arXiv:2612.02448`) on `task:fp4-rl-train-rollout-alignment`. Optional stopping on a mean-one running ratio. +14.6 / +12.7 / +6.6 vs token-level SC for Seq-TIS / GSPO / TOPR. Distinct from RSC / Grace / TRACE. No public code. Does not replace SAPO.
- **Primary Method**: **SAPO** (`method:sapo`, 2511.20347, ms-swift `loss_type=sapo`).
- **Omni / Talker**: **GSPO** (`method:gspo`) only if training Qwen3.5-Omni Talker (`paper:qwen35-omni`).
- **Optional router soft-anchor**: `method:rpb` (`arXiv:2609.08115`). Active MoE post-train routing candidate. Does not replace SAPO.
- **Optional expert-space rollout exploration**: `method:esrl` (`arXiv:2609.13058`). Perturb routing like temperature; replay expert IDs. Active beside SAPO. Does not replace SAPO.
- **Optional train–infer mismatch correction**: `method:cis-rl` (`arXiv:2609.32444`) truncates log-odds displacement (confidence-dependent IS cap), not the raw ratio. Best 5-bench avg on three MoE models vs TIS/IcePop/KPop/Exact. Code: kzhao5/CIS-RL. Does not replace SAPO or CISPO.
- **Optional cancellation-aware off-policy mask**: `method:carm` (`arXiv:2610.02039`) averages absolute token log-ratios before the sequence threshold. No public code. Does not replace SAPO, CISPO, CIS-RL, or Miles.
- **Optional hierarchical routing control for agentic MoE RL**: `method:hierarchical-moe-routing-control` (`arXiv:2610.07332`) aligns experts with operation types; >10-point AppWorld / AutomationBench. Beside ESRL / RPB. Does not replace SAPO.
- **Not this task (critic-free PMD on dense math)**: `method:bpo` (`arXiv:2609.15987`) on `task:math-code-rl-dense`. Bake-off used Qwen3-30B-A3B-Base under a CISPO/GSPO/DPPO host; SAPO remains the MoE/VL default.
- **Optional MoE bidirectional OPD**: `method:moevolve` (`arXiv:2610.23185`). Up to +22.2 vs initial / +6.5 vs same-budget RLVR. Does not replace SAPO.

