---
id: method:trsd
type: method
title: TRSD
category: distillation
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'general chat / instruct SFT (OLMo-3 Dolci)'
  reason: 'OLMo-3 remains the open instruct stack; TRSD is a trust-region self-distill plug-in on domain FT'
  use_instead: method:olmo-3
- when: 'drift-budget instruct FT (DCO)'
  reason: 'DCO is layer-selective probe under anchored-KL; TRSD is trust-region constrained self-distillation'
  use_instead: method:dco
- when: 'assistant-turn replay during factual FT (InstructReplay)'
  reason: 'InstructReplay replays frozen M0 assistant turns; TRSD constrains self-distill during domain SFT'
  use_instead: method:instructreplay
- when: 'SFT forgets less at lower LR and batch (Tune for Retention)'
  reason: 'Tune for Retention is an LR/batch gotcha; TRSD is a constrained self-distill trainer'
  use_instead: paper:tune-for-retention
assumptions:
- 'Domain SFT of an instruct model where unconstrained SDFT or plain SFT drops IF. Distinct from DCO / InstructReplay / SynthSelf / Tune for Retention. Code: RicharMd/TRSD (`code_status: released`).'
last_reviewed: '2026-12-08'
papers:
- paper:trsd
recipes:
- recipe:trsd
claims:
- benchmark: 'Qwen2.5-7B-Instruct Medical FKL / Tool Use Hellinger / sequential Science retain'
  metric: 'IFEval / Acc vs SFT; sequential retain vs SFT 0.99'
  value: 'Medical IFEval 48.56→60.91, Acc 40.20→40.90; Tool Acc 62.89→72.16; Science retain ≥67.26'
  baseline: 'Unconstrained SFT / SDFT'
  date: '2026-12-08'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.08430'
  notes: '80.7% of 311 configs improve joint vs SDFT. Distinct from DCO / InstructReplay / SynthSelf. Code RicharMd/TRSD.'
tags:
- sft
- self-distillation
- continual-learning
- active
---

# TRSD

## Method Overview
Trust-Region Constrained Self-Distillation Fine-Tuning keeps domain SFT inside a trust region of the instruct policy so sequential Medical→Science updates retain IFEval.

## When to Use
- Domain factual FT of an instruct model that otherwise drops instruction following.

## When NOT to Use
Open instruct default remains `method:olmo-3`. Layer-selective drift-budget FT remains `method:dco`. Frozen assistant-turn replay remains `method:instructreplay`. Lower LR/batch retention remains `paper:tune-for-retention`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:instruct-sft-alignment`. Mention on `task:agent-continual-learning`. Distinct from DCO / InstructReplay / SynthSelf / Tune for Retention. Does **not** replace OLMo-3.

## Gotchas & Failure Modes
- Unconstrained SDFT is not TRSD. The trust region is the method.
- Code: github.com/RicharMd/TRSD as of 2026-12-08.
