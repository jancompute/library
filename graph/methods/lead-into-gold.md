---
id: method:lead-into-gold
type: method
title: Lead into Gold
category: data-curriculum
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'open pretrain mix / Dolma-3 recipe rather than deduction mix-in'
  reason: 'OLMo-3 remains the open mix / instruct first hop; Lead into Gold replaces a small fraction of an instruct mix with program-generated proofs'
  use_instead: method:olmo-3
- when: 'fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds'
  reason: 'SYNTH is seed-grounded synthetic pretrain; Lead into Gold is a post-train mix replacement'
  use_instead: method:synth
- when: 'agentic automated SFT data research (proportion / prune / repair / replace / synthesize)'
  reason: 'AutoSFT researches SFT mixes with a teacher loop; Lead into Gold is a no-model generator'
  use_instead: method:autosft
- when: 'LLM+spec HTML to train text then distilled FastText cascade (GC-LLM / GC-Cascade)'
  reason: 'Generative Curation is HTML web-text; Lead into Gold is symbolic deduction'
  use_instead: method:generative-curation
assumptions:
- 'Replace 5-25% of a fixed-size instruction mix with program-generated multi-hop proofs. No teacher model. Distinct from OLMo-3 / SYNTH / AutoSFT / Generative Curation. No public GitHub as of 2026-12-04.'
last_reviewed: '2026-12-04'
papers:
- paper:lead-into-gold
recipes:
- recipe:lead-into-gold
claims:
- benchmark: 'Qwen2.5-7B Dolci mix; ProofWriter / FOLIO / BBH multi-step / GPQA-Diamond quantitative'
  metric: 'accuracy lift vs instruct mix at matched example count'
  value: 'up to +16 / +6 / +7 / +13; 13-bench avg +7.1; 1% checker-accepted long derivations'
  baseline: 'same-size Dolci instruct mix without generated proofs'
  date: '2026-12-04'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.04365'
  notes: 'Body: ProofWriter d3 +15.9 / FOLIO +6.4 / BBH-chain +6.9 / GPQA-quant +12.8. BranchProof 1% mix 93% accepted at length 25. Distinct from OLMo-3 / SYNTH / AutoSFT. No public code.'
tags:
- data-recipe
- synthetic
- deduction
- instruct
- active
---

# Lead into Gold

## Method Overview
Lead into Gold replaces a small fraction of a fixed-size instruction mix with multi-hop deduction problems a short program generates with no model in the loop. The documents are correct by construction and name constants abstractly. The mix still holds the example count fixed.

## When to Use
- Instruct / post-train mixes where multi-hop deduction and checker-accepted derivations matter and a teacher model is not wanted.

## When NOT to Use
Open mix / instruct default remains `method:olmo-3`. Seed-grounded synthetic pretrain remains `method:synth`. Agentic SFT mix research remains `method:autosft`. HTML web-text curation remains `method:generative-curation`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:open-data-recipe` with a mention on `task:instruct-sft-alignment`. Distinct from OLMo-3 / SYNTH / AutoSFT / Generative Curation. Does **not** replace OLMo-3.

## Gotchas & Failure Modes
- Formal rendering can hurt OLMo-2 ProofWriter (−12.2) by pushing answers onto "unknown"; English rendering helps every model in the study.
- Gains on Tulu 3 are smaller than on Dolci because the Tulu 3 baseline is already more accurate at depth 3.
- Shuffling proof lines removes most of the FOLIO effect and all accepted derivations.
