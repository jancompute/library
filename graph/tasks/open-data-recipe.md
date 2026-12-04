---
id: task:open-data-recipe
type: task
title: "Open Foundation Data Recipe & Pretraining Mix"
domain: "pretraining"
summary: "Curating, filtering, and scheduling multi-trillion token open-source pretraining datasets and annealing curricula."
current_sota:
  - method: method:olmo-3
    as_of: "2026-08-26"
    benchmark: "Dolma-3 Open Token Mix"
    metric: "open pretraining representation quality"
    value: "Default SOTA open data recipe"
    notes: "OLMo-3 / Dolma-3 (2512.13961)."
methods:
  - method:lead-into-gold
  - method:generative-curation
  - method:multimodal-data-mixtures
  - method:specialists-learn-faster
  - method:repetition-count-selection
  - method:repeated-token-worth
  - method:olmo-3
  - method:olmo-2-curriculum
  - method:demix
  - method:causalmix
  - method:op-mix
  - method:ncp-archpreview
  - method:tiny-aya-l2-thinker
  - method:synth
  - method:self-play-pretraining
redirects:
  - when: "LLM+spec HTML→train text then distilled FastText/transformer/BERT cascade (GC-LLM / GC-Cascade / Atlantic-CC; not OLMo-3 default)"
    to: "method:generative-curation"
  - when: "symbolically generated deduction mix (Lead into Gold; not OLMo-3 / not SYNTH / not AutoSFT)"
    to: "method:lead-into-gold"
  - when: "domain inductive biases still matter in foundation pretraining mixes"
    to: "paper:domain-inductive-biases"
  - when: "synthetic rewrite scaling under compute and data constraints"
    to: "paper:synthetic-rewrite-laws"
  - when: "unique-token epoch / repetition geometry under a finite pretrain corpus (not the open mix)"
    to: "task:data-constrained-pretrain"
  - when: "in-language (L2) reasoning SFT rather than a pretrain mix"
    to: "task:multilingual-l2-reasoning-sft"
  - when: "fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds (no web mix)"
    to: "task:synthetic-single-stage-pretrain"
  - when: "zero-natural-data self-play pretraining (generator proposes UTM programs)"
    to: "task:zero-natural-data-self-play-pretrain"
  - when: "chronological pretraining knowledge / specialists that need fewer update steps"
    to: "method:specialists-learn-faster"
  - when: "text/vision/audio MoE mixing laws rather than the open text mix"
    to: "method:multimodal-data-mixtures"
last_reviewed: '2026-12-04'
tags:
  - pretraining
  - open-data
  - data-curriculum
  - olmo3
---

# Open Foundation Data Recipe & Pretraining Mix

## Problem Definition
Constructing transparent, reproducible, and open multi-trillion token pretraining corpora with optimal domain mixing and staged annealing.

## SOTA Recommendation (as of 2026-08-26)
- **Optional symbolically generated deduction mix (not this mix default)**: `method:lead-into-gold` (`arXiv:2612.04365`). Replace 5–25% of a fixed-size instruct mix; ProofWriter up to +16 / FOLIO +6 / BBH multi-step +7 / GPQA-quant +13. Distinct from OLMo-3 / SYNTH / AutoSFT. No public code. Mention on `task:instruct-sft-alignment`. Does not replace OLMo-3.
- **Optional LLM+spec HTML curation then distilled cascade (not this mix default)**: `method:generative-curation` (`arXiv:2612.02061`). GC-LLM then GC-Cascade (FastText + 26M transformer + 68M BERT). 13.5× tokens vs DCLM, 1.3× vs Nemotron-CC; up to 12.9% lower bpb; GC-Cascade 94.6% filter agreement. Code marin-community/generative-curation. Distinct from OLMo-3 / SYNTH. Does not replace OLMo-3.
- **Gotcha (domain inductive biases)**: `paper:domain-inductive-biases` (`arXiv:2611.03756`, NeurIPS 2026 position). Does not retarget OLMo-3.
- **Primary Data Recipe**: **OLMo-3 / Dolma-3** (`method:olmo-3`, 2512.13961).
- **Dynamic Mixing**: **DeMix** (`method:demix`, 2602.00747), **CausalMix** (`method:causalmix`, 2607.01104), **OP-Mix** (`method:op-mix`, 2605.15220).
- **Not a 7B substitute**: Consumer-GPU ~2B pretrain with a proxy-guided mix is `method:puro-2b`, not a replacement for Dolma-3.
- **Latent-space LM that used Dolma-3 (not this mix default)**: `method:ncp-archpreview` on `task:latent-space-lm-pretrain`.
- **L2 reasoning SFT mix (not this pretrain mix)**: `method:tiny-aya-l2-thinker` on `task:multilingual-l2-reasoning-sft`.
- **Fully synthetic single-stage pretrain (not this mix)**: `method:synth` on `task:synthetic-single-stage-pretrain`. Wikipedia/Wikibooks seeds, no Dolma-3 replacement.
- **Zero-natural-data self-play pretrain (not this mix)**: `method:self-play-pretraining` on `task:zero-natural-data-self-play-pretrain`.
- **Gotcha (specialists learn faster)**: `method:specialists-learn-faster` (`arXiv:2610.13835`) chronological knowledge ordering so specialists need fewer update steps. Data-ordering gotcha on Dolma-style mixes, not a replacement of OLMo-3. Project horizon-lab.org/specialist/.
- **Optional multimodal MoE mixing laws (not this text mix)**: `method:multimodal-data-mixtures` (`arXiv:2610.14423`, NeurIPS 2026 spotlight). 268 MoE runs 457M–8.3B; vision/audio saturate ~2×. No public code. Does not replace OLMo-3.
