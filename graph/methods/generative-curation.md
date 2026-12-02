---
id: method:generative-curation
type: method
title: Generative Curation
category: data-curriculum
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'open pretrain mix / Dolma-3 recipe'
  reason: 'OLMo-3 remains the open mix default; GC-LLM/GC-Cascade is HTML-to-text curation of Common Crawl'
  use_instead: method:olmo-3
- when: 'fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds'
  reason: 'SYNTH is seed-grounded synthetic; Generative Curation extracts web HTML'
  use_instead: method:synth
assumptions:
- 'Spec-driven Qwen3-8B curator then FastText+26M+68M cascade. Distinct from OLMo-3 / Dolma-3. Code marin-community/generative-curation as of 2026-12-02.'
last_reviewed: '2026-12-02'
papers:
- paper:generative-curation
recipes:
- recipe:generative-curation
claims:
- benchmark: 'DCLM-400M-1x Common Crawl pool, 157M / 1B / 2.9B'
  metric: 'tokens vs DCLM / Nemotron-CC; bpb vs both'
  value: '13.5× / 1.3× tokens; up to 12.9% lower bpb; cascade 94.6% filter agreement, −5.3–9.1% bpb on 1B/2.9B'
  baseline: 'DCLM / Nemotron-CC'
  date: '2026-12-02'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.02061'
  notes: 'Atlantic-CC 17.1T. Distinct from OLMo-3. Code marin-community/generative-curation.'
tags:
- open-data
- pretraining
- curation
- active
---

# Generative Curation

## Method Overview
GC-LLM follows a natural-language spec to turn raw HTML into training text or discard the document. GC-Cascade distills that curator into FastText, a 25.9M pooled transformer, and a 68.4M BERT, plus a Resiliparse extractor, for a full Common Crawl pass.

## When to Use
- Web-scale HTML extraction and filtering when heuristic pipelines drop useful math/code pages.

## When NOT to Use
Open mix default remains `method:olmo-3`. Seed-grounded synthetic remains `method:synth`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:open-data-recipe`. Distinct from OLMo-3 / Dolma-3. Does **not** replace OLMo-3.

## Gotchas & Failure Modes
- GC-LLM can hallucinate extraction; the cascade uses Resiliparse to avoid that.
- Curation compute for a full LLM pass is large; the cascade is the practical path.
