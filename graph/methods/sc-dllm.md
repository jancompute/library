---
id: method:sc-dllm
type: method
title: SC-dLLM
category: architecture
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'continuous diffusion LM from scratch (SemiCat / DoubleCat)'
  reason: 'SemiCat remains the from-scratch continuous-DLM hop; SC-dLLM converts an AR checkpoint'
  use_instead: method:semicat
- when: 'Large Flow Language Models (Lafa blockwise flow from AR init)'
  reason: 'Lafa is blockwise flow; SC-dLLM is semi-continuous interpolant conversion'
  use_instead: method:lafa
- when: 'recycle an AR post-training weight delta onto a converted discrete dLLM (A2D)'
  reason: 'A2D recycles an AR delta onto a discrete dLLM; SC-dLLM converts the backbone itself'
  use_instead: method:a2d
- when: 'AR→discrete-dLLM on-policy distillation (JustOPD)'
  reason: 'JustOPD is discrete OPD; SC-dLLM is a conversion recipe'
  use_instead: method:justopd
- when: 'LoRA-only AR to masked DLM conversion (BYOD; not a weight-delta recycle)'
  reason: 'BYOD is LoRA-only discrete conversion; SC-dLLM trains full semi-continuous states'
  use_instead: method:byod
assumptions:
- 'Start from Qwen2.5-Instruct. ~1.1B extra tokens. Code xyangzhou/SC-dLLM (`code_status: released`). Distinct from A2D / JustOPD / SemiCat / Lafa / Fast-dLLM v2 / BYOD.'
last_reviewed: '2026-12-11'
papers:
- paper:sc-dllm
recipes:
- recipe:sc-dllm
claims:
- benchmark: 'Qwen2.5-1.5B / 7B nine-task average vs Fast-dLLM v2 / Fast-dLLM v2-FT (Table 1, \(\tau=1.0\))'
  metric: 'overall score'
  value: '1.5B 46.8 vs Fast-dLLM v2 45.0 / FT 45.3; 7B 63.89 vs 60.3 / 61.0'
  baseline: 'Fast-dLLM v2 / Fast-dLLM v2-FT'
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16310
  notes: 'Primary task:continuous-diffusion-lm-pretrain. Mention on task:diffusion-lm-ar-delta-recycle. Does not replace SemiCat or A2D.'
- benchmark: 'Qwen2.5-7B HumanEval Plus / MBPP Plus vs Fast-dLLM v2 at \(\tau=0.9\)'
  metric: 'pass@1 and throughput'
  value: '+1.83 / +8.47 at 1.27× / 1.14× throughput'
  baseline: Fast-dLLM v2
  date: '2026-12-11'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.16310
  notes: 'Table 1 \(\tau=1.0\) HumanEval Plus 64.8 vs 58.5. Conversion budget ~1.1B tokens, ~1/41 of ELF OpenWebText.'
tags:
- diffusion
- dllm
- conversion
- active
---

# SC-dLLM

## Method Overview
Convert an AR checkpoint into a blockwise semi-continuous diffusion LM. Each block starts from MASK, unresolved positions keep a continuous state, and confident tokens commit. One predictor is trained on MASK reconstruction, interior continuous denoising, and clean-token context.

## When to Use
- You already have a Qwen-class AR checkpoint and want continuous-state block generation without a from-scratch continuous DLM budget.

## When NOT to Use
From-scratch continuous DLM remains `method:semicat`. Blockwise flow from AR remains `method:lafa`. Discrete AR-delta recycle remains `method:a2d`. Discrete OPD remains `method:justopd`. LoRA-only masked conversion remains `method:byod`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:continuous-diffusion-lm-pretrain` with a mention on `task:diffusion-lm-ar-delta-recycle`. Distinct from SemiCat / Lafa / A2D / JustOPD / BYOD / Fast-dLLM v2. Does **not** replace SemiCat or A2D.

## Gotchas & Failure Modes
- **code: released** xyangzhou/SC-dLLM as of 2026-12-11.
- Abstract 1.83 / 8.47 Plus gains are the \(\tau=0.9\) throughput-matched comparison, not Table 1 \(\tau=1.0\).
- Fast-dLLM v2 + MLFM under the same 1.1B budget collapses (HumanEval Plus 8.10 / MBPP Plus 7.03).
