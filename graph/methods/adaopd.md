---
id: method:adaopd
type: method
title: AdaOPD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'style-gap adaptive OPD/SFT mix for medical VLMs (AdaOPD-style; not prefix-replay AdaOPD)'
  reason: 'This AdaOPD is prefix replay of teacher histories (arXiv:2612.00078); AdaOPD-Style mixes OPD and SFT from a medical-VLM language-style gap (arXiv:2612.02892)'
  use_instead: method:adaopd-style-gap
- when: 'same-tokenizer single-teacher matching distillation'
  reason: 'OPD remains the matching default; AdaOPD is adaptive prefix replay of teacher histories'
  use_instead: method:opd
- when: 'prefix-replay OPD (CARE-OPD; not SWE-OPD / not CARE-PO)'
  reason: 'CARE-OPD completes student prefixes; AdaOPD replays teacher histories and weights the current student turn'
  use_instead: method:care-opd
- when: 'outcome-only long-horizon interactive agent RL'
  reason: 'CANOPY remains coverage default; AdaOPD is multi-turn OPD with prefix replay'
  use_instead: method:canopy
assumptions:
- 'Teacher GRPO replay pool. Adaptive history sampling plus token-prefix weights. Distinct from CARE-OPD / ReOPD (ReOPD is not a library node). Code announced as of 2026-12-02.'
last_reviewed: '2026-12-03'
papers:
- paper:adaopd
recipes:
- recipe:adaopd
claims:
- benchmark: 'Qwen3-30B-A3B-Instruct → Qwen3-8B, six-bench math+Python, 100 updates'
  metric: 'macro-average accuracy'
  value: '58.7 vs ReOPD 57.4 vs published online OPD 56.5'
  baseline: 'ReOPD / published online OPD (Liao et al. 2026)'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.00078'
  notes: '+1.3 to +1.8 pp vs ReOPD at 60/100/140/200 updates. Estimated 75% lower rollout time vs fully online OPD including amortized pool scoring. Distinct from CARE-OPD. Code announced.'
tags:
- distillation
- opd
- prefix-replay
- agentic
- active
---

# AdaOPD

## Method Overview
AdaOPD keeps prefix replay of teacher histories. Adaptive history sampling chooses which records to replay. Adaptive token weighting scales KL supervision inside the student's current turn. Both weights come from a KL projection over states that pair a replayed history with the tokens already generated in that turn.

## When to Use
- Multi-turn tool-use OPD when live student rollouts dominate wall-clock and a teacher trajectory pool exists.

## When NOT to Use
Matching default remains `method:opd`. Student-prefix replay remains `method:care-opd`. Coverage default remains `method:canopy`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:student-distillation` with a mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from CARE-OPD / ReOPD (not a library node). Does **not** replace OPD, Open-MOPD, or CANOPY.

## Gotchas & Failure Modes
- ReOPD's pool already biases toward earlier turns; AdaOPD reweights on top of that.
- Code announced, not released, as of 2026-12-02.
