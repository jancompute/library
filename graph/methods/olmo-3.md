---
id: method:olmo-3
type: method
title: "OLMo-3 / Dolma-3 Open Recipe & Dolci Stack"
category: "data-curriculum"
status: sota
sota_for:
  - task:open-data-recipe
  - task:instruct-sft-alignment
  - task:direct-preference-alignment
supersedes:
  - method:olmo-2-curriculum
  - method:tulu3-rlvr
do_not_use_for:
  - when: 'LLM+spec HTML→train text then distilled GC-Cascade (Generative Curation; not the open mix)'
    reason: 'OLMo-3 remains the open mix default; Generative Curation is LLM+spec HTML filtering then a distilled cascade'
    use_instead: method:generative-curation
  - when: 'assistant-turn replay during factual FT (InstructReplay; not DCO / not OLMo-3 default)'
    reason: 'OLMo-3 remains the open instruct stack; InstructReplay matches frozen M0 on saved assistant turns during factual FT'
    use_instead: method:instructreplay
  - when: "sycophancy is established at SFT not DPO (Don't Blame The Preferences)"
    reason: 'Gotcha: sycophancy is already in the SFT checkpoint; does not retarget OLMo-3'
    use_instead: paper:sycophancy-from-sft
  - when: "SFT forgets less at lower LR and batch (Tune for Retention)"
    reason: "Gotcha on SFT LR/batch vs forgetting; does not retarget OLMo-3"
    use_instead: paper:tune-for-retention
  - when: 'skill-conditioned teacher rollouts then SFT (AutoMaster / Skill-FT; not Dolci)'
    reason: 'OLMo-3 remains the open instruct stack; AutoMaster is skill-guided teacher SFT'
    use_instead: method:automaster
  - when: 'domain inductive biases still matter in foundation pretraining mixes'
    reason: 'Gotcha: domain biases are not obsolete at foundation scale; does not retarget OLMo-3'
    use_instead: paper:domain-inductive-biases
  - when: 'steering-vector residual-stream hook in SFT/distill (SV-Training)'
    reason: 'OLMo-3 remains the open instruct stack; SV-Training is a residual-stream hook'
    use_instead: method:sv-training
  - when: 'leverage of a weight update across SFT / RL / DPO; bf16 freeze without fp32 master'
    reason: 'Gotcha on stage-wise leverage / master weights; does not retarget OLMo-3'
    use_instead: paper:weight-update-leverage
  - when: 'intervention-certified / sigma-weighted SFT-RL amplification gate'
    reason: 'Gotcha on hybrid SFT/RL amplification; does not retarget OLMo-3'
    use_instead: paper:intervention-certified
  - when: "SFT sample weighting by contribution and diversity with a prior regularizer (DRIVE)"
    reason: "OLMo-3 remains the open instruct stack; DRIVE reweights inaccessible-source SFT to limit forgetting"
    use_instead: "method:drive-ft"
  - when: "synthetic rewrite scaling under compute and data constraints"
    reason: "Gotcha on rewrite spend vs rewriter quality; does not retarget OLMo-3"
    use_instead: "paper:synthetic-rewrite-laws"
  - when: "preference-optimization vocabulary collapse from common-mode hidden offsets (ECHO)"
    reason: "Gotcha on DPO-family ranking-vs-generation collapse; does not retarget OLMo-3"
    use_instead: "paper:echo-vocab-collapse"
  - when: "DPO hyperparameter landscape and transfer across scale"
    reason: "OLMo-3 remains Dolci; DPO HPs do not transfer across scale or datasets"
    use_instead: "paper:dpo-hp-landscape"
  - when: "evolving SWE trajectory filters (MetaCurate)"
    reason: "OLMo-3 remains the open instruct stack; MetaCurate evolves SWE trajectory filters"
    use_instead: "method:metacurate"
  - when: "post-training tunes a pretrained cue-routing circuit"
    reason: "Gotcha on instruct SFT; does not retarget Dolci"
    use_instead: "paper:posttrain-cue-routing"
  - when: "unique-token epoch / repetition geometry under a finite pretrain corpus"
    reason: "OLMo-3 remains the open mix; data-constrained pretrain owns epoch/r schedules"
    use_instead: "task:data-constrained-pretrain"
  - when: "SFT-free RL-only domain adaptation from a base model"
    reason: "OLMo-3 remains the open instruct stack; OnePO is RL-only domain adaptation"
    use_instead: "method:onepo"
papers:
  - paper:generative-curation
  - paper:tune-for-retention
  - paper:instructreplay
  - paper:sycophancy-from-sft
  - paper:domain-inductive-biases
  - paper:weight-update-leverage
  - paper:intervention-certified
  - paper:synthetic-rewrite-laws
  - paper:echo-vocab-collapse
  - paper:dpo-hp-landscape
  - paper:olmo-3
  - paper:metacurate
  - paper:posttrain-cue-routing
recipes:
  - recipe:olmo-3
claims:
  - benchmark: "Dolma-3 Open Token Mix / MMLU / GSM8k / Dolci Instruct"
    metric: "open foundation & instruct SOTA"
    value: "Leading open data recipe and open instruct SFT baseline"
    baseline: "OLMo-2 Curriculum / Tülu-3 Stack"
    date: "2026-08-26"
    verified: true
    notes: "Dolma-3 multi-trillion token open mix + Dolci curated SFT and verifiable reward alignment."
last_reviewed: '2026-12-02'
tags:
  - pretraining
  - open-data
  - data-curriculum
  - instruct
  - dolci
  - sota
---

# OLMo-3 / Dolma-3 Open Recipe & Dolci Stack

## Method Overview
OLMo-3 provides the comprehensive open foundation model pretraining and alignment stack:
1. **Dolma-3 Open Data Recipe**: Multi-trillion token open pretraining dataset with transparent mixture proportions and filtering pipelines.
2. **Curriculum Annealing**: Staged pretraining transitioning from broad web data to high-signal synthetic reasoning tokens.
3. **Dolci Instruct Stack**: Curated SFT and verifiable reward post-training pipeline establishing the open instruct standard.

## When to Use
- Default SOTA open data pretraining recipe.
- Default SOTA open instruct SFT and alignment pipeline.
- Partial/truncated reasoning traces (`method:partial-reasoning-traces`) can shape reasoner SFT on top; they do not replace this stack.
- NCP-ArchPreview trained on Dolma-3 (`method:ncp-archpreview`) does not replace this mix.
- Noisy pairwise DPO (`method:plc-dpo`) and sequential-agent coverage (`method:ddo`) are active notes on `task:direct-preference-alignment`; they do not replace Dolci or SimPO.
- In-language L2 reasoning SFT (`method:tiny-aya-l2-thinker`) is a different task; it does not replace this instruct stack.

## Supersession
- Supersedes `method:olmo-2-curriculum` for open data recipes.
- Supersedes `method:tulu3-rlvr` for open instruct SFT and alignment.
