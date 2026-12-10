---
id: method:searchevo
type: method
title: SearchEvo
category: agent-harness
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'train a live-web multi-hop search agent (SFT-RL climbing)'
  reason: 'Iris trains weights; SearchEvo evolves a frozen-weight search harness'
  use_instead: method:iris
- when: 'agentic RSI / routing-harness post-train (NeoHorse-1)'
  reason: 'NeoHorse-1 is routing-guided OPD of weights; SearchEvo is harness RSI'
  use_instead: method:neohorse-1
- when: 'building a production engine (rewind, sandbox, remote, TUI)'
  reason: 'omp² remains the production kernel; SearchEvo is a search-scaffold RSI loop'
  use_instead: method:omp2-harness
assumptions:
- 'Frozen weights. 3 locked eval layers + 4 evolvable execution layers. Distinct from Iris / NeoHorse-1 / omp2. kc0ed/SearchEVO is unrelated. No official GitHub (`code_status: none`).'
last_reviewed: '2026-12-10'
papers:
- paper:searchevo
- paper:rhi-web-search
recipes:
- recipe:searchevo
claims:
- benchmark: 'Qwen3.5-9B / Qwen3.8-27B / DeepSeek-V4.1-Flash vs strongest external harness'
  metric: 'DRACO / ResearchRubrics / BrowseComp100'
  value: '9B DRACO 52.85 (+10.09) / ResearchRubrics 54.67 (+7.03); 27B DRACO 74.12 / ResearchRubrics 70.51 / BrowseComp100 73.00; Flash Table 1 DRACO 77.69 / BrowseComp100 92.00; uncapped Flash ResearchRubrics 82.4 / BrowseComp 88.3 / DRACO 86.4'
  baseline: 'strongest external harness / Opus 5'
  date: '2026-12-10'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.15230'
  notes: 'Zero-shot transfer +15.9 (9B DRACO 37.2→53.1). Tool calls −6.9×; cost −57%. Mentions on task:web-search-agent-rl / task:agentic-rsi-routing-posttrain. Does not replace Iris, NeoHorse-1, or omp2.'
tags:
- harness-rsi
- web-search
- frozen-weights
- active
---

# SearchEvo

## Method Overview
SearchEvo splits a seven-layer search harness into three locked eval layers and four evolvable execution layers. The backbone stays frozen; only the execution scaffold is rewritten.

## When to Use
- Open-web search where the weights are already strong and the bottleneck is the search loop.

## When NOT to Use
Weight training of a live-web agent remains `method:iris`. Routing-harness OPD remains `method:neohorse-1`. Production kernel remains `method:omp2-harness`. `kc0ed/SearchEVO` is a different project.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:agent-harness-runtime` with mentions on `task:web-search-agent-rl` / `task:agentic-rsi-routing-posttrain`. Distinct from Iris / NeoHorse-1 / omp2. Complements `paper:rhi-web-search`. Does **not** replace Iris or omp2.

## Gotchas & Failure Modes
- First-vs-last RSI comparisons can look like progress when RHI is not accumulating (`paper:rhi-web-search`).
- Uncapped Flash numbers and Table 1 Flash numbers are different protocols; do not mix them.
- No official GitHub as of 2026-12-10.
