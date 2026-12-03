---
id: method:dr-anything
type: method
title: DR-Anything
category: rl-algorithm
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'train a live-web multi-hop search agent (SFT-RL climbing)'
  reason: 'Iris remains the live-web first hop; DR-Anything trains in simulated search envs built from document collections'
  use_instead: method:iris
- when: 'outcome-only long-horizon interactive agent RL'
  reason: 'CANOPY remains coverage default; DR-Anything is simulated-env deep-research RL'
  use_instead: method:canopy
- when: 'variable environment latency / async stragglers'
  reason: 'SAO remains async stragglers; DR-Anything is simulated search env co-design'
  use_instead: method:sao
assumptions:
- 'Simulated search envs from document collections. Qwen3.5-4B RL-only, no SFT. Trained model DR-Tulu2-4B. Distinct from Iris live-web SFT-RL climbing. Does not replace Iris. Code allenai/dr-tulu2 as of 2026-12-03.'
last_reviewed: '2026-12-03'
papers:
- paper:dr-anything
recipes:
- recipe:dr-anything
claims:
- benchmark: 'ten open Deep Research benches; BrowseComp / FinSearchComp / FrontierScience-Research; DR-Tulu2-4B'
  metric: 'ten-bench avg / BrowseComp / FinSearchComp / FrontierScience-Research'
  value: '49.3 vs 39.6; 44.6% / 57.8% / 39.0%'
  baseline: 'prior open 4B-class deep-research avg 39.6'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.02821'
  notes: '9 of 10 open Deep Research SOTA. 233-fold search-wait cut; no measured sim-to-real gap. RL-only, no SFT. On par with general models nearly 100 times its size. Iris-pro BrowseComp 88.6 is a different size/protocol. Code released.'
tags:
- web-search
- simulated-env
- deep-research
- rl
- active
---

# DR-Anything

## Method Overview
DR-Anything builds simulated search environments from document collections. A Qwen3.5-4B policy is RL-trained with no SFT stage. Search wait drops 233-fold with no measured sim-to-real gap. The released checkpoint is DR-Tulu2-4B.

## When to Use
- Deep-research agent RL when a document collection can stand in for the live web and wall-clock search wait is the bottleneck.

## When NOT to Use
Live-web SFT-RL climbing remains `method:iris`. Coverage default remains `method:canopy`. Async stragglers remain `method:sao`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:web-search-agent-rl`. Distinct from Iris. Does **not** replace Iris. Iris-pro BrowseComp 88.6 is a different size/protocol.

## Gotchas & Failure Modes
- Do not quote a 260-fold API wait cut; the paper's headline wait reduction is 233-fold search wait.
- BrowseComp 44.6% is not a bake-off against Iris-pro 88.6.
