---
id: task:web-search-agent-rl
type: task
title: "Web Search Agent Training"
domain: "post-training"
summary: "Train a live-web multi-hop search policy: reverse-constructed hyperlink tasks, filtered SFT, live-search RL, and SFT-RL climbing. Not AppWorld coverage, not async stragglers, not a SWE harness."
scope: "Policy training for ReAct search agents (search/scrape against the live web) with synthetic multi-hop tasks, trajectory/turn filtering, in-cluster judge/summarizer, and iterative SFT-RL climbing."
out_of_scope:
  - "AppWorld / outcome-only long-horizon coverage and anti-drift (CANOPY / DRACO)"
  - "Async tool-latency / straggler RL (SAO)"
  - "SWE issue-to-patch harness (mini-SWE-agent)"
  - "Folding a long tool trajectory into a small active context (FoldGRPO)"
  - "Single-turn dense math/code RLVR (CISPO)"
  - "Routing-harness RSI post-train (NeoHorse-1)"
redirects:
  - when: "multi-orchestration GRPO pool on Search QA (MORL; not Iris live-web SFT-RL climbing)"
    to: "method:morl"
  - when: "simulated search env co-design from document collections (DR-Anything; not Iris live-web SFT-RL climbing)"
    to: "method:dr-anything"
  - when: "frozen-weight 7-layer search harness RSI (SearchEvo; not Iris live-web SFT-RL climbing)"
    to: "method:searchevo"
  - when: "evidence-only document potential credit (ECA; not Iris SFT-RL climbing)"
    to: "method:eca"
  - when: "AI-designed RLVR scaffolds / AutoScaffold (not Iris SFT-RL climbing)"
    to: "method:autoscaffold"
  - when: "controllable tool-call efficiency / anchored reference budget (CARE-PO)"
    to: "method:care-po"
  - when: "FALCA deep-search agent RL (propose-falsify hierarchical credit)"
    to: "method:falca"
  - when: "evidence-guided step credit for deep-search agents (EG-GRPO)"
    to: "method:eg-grpo"
  - when: "grounded credit assignment for search vs answer tokens (GCA)"
    to: "method:gca"
  - when: "OPD curriculum for long-horizon multimodal search (easy↔hard Refine)"
    to: "method:mmsearch-opd"
  - when: "outcome-only long-horizon agent RL (AppWorld coverage / anti-drift or rubric credit)"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "variable environment latency / async stragglers, not search-agent climbing"
    to: "task:agentic-async-rl"
  - when: "build a SWE / issue-to-patch harness rather than train a search policy"
    to: "task:software-engineering-agent-harness"
  - when: "the problem is context folding of a long tool trajectory, not the search train recipe"
    to: "task:long-horizon-tool-agent"
  - when: "single-turn math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "agentic RSI / routing-harness post-train, not search-agent climbing"
    to: "task:agentic-rsi-routing-posttrain"
current_sota:
  - method: method:iris
    as_of: "2026-09-08"
    benchmark: "BrowseComp / BrowseComp-ZH / DeepSearchQA / HLE-text, discard-all CM, open-source same-size"
    metric: "accuracy / F1 (DeepSearchQA)"
    value: "Iris-mini 82.2/84.8/86.9/52.3; Iris-pro 88.6/85.1/92.9/56.4"
    notes: "Iris (2609.04304). Strongest overall among reported open-source search agents in the 30-35B and ~400B ranges with CM. Does not replace CANOPY, SAO, mini-SWE-agent, FoldGRPO, or CISPO. DeepSearchQA mini loses to Aquila-mini 89.5. Frontier (Kimi-K3 91.2 BrowseComp) still ahead."
methods:
  - method:morl
  - method:searchevo
  - method:dr-anything
  - method:eca
  - method:autoscaffold
  - method:care-po
  - method:falca
  - method:eg-grpo
  - method:gca
  - method:mmsearch-opd
  - method:iris
  - method:sao
  - method:canopy
  - method:foldgrpo
  - method:mini-swe-agent
  - method:cispo
  - method:neohorse-1
last_reviewed: '2026-12-16'
tags:
  - post-training
  - agentic
  - web-search
  - sft-rl-climbing
  - iris
---

# Web Search Agent Training

## Problem Definition
Train a single ReAct search agent that must decide what to search, how to read retrieved pages, when to continue, and when evidence is enough. Tasks are hard multi-hop web questions (often reverse-constructed from a hyperlink graph). Failure modes of nearby shelves: AppWorld coverage RL, async straggler replay, SWE harness choice, or trajectory folding without a search data recipe.

## Evaluation Protocol
- **Primary Benchmarks**: BrowseComp, BrowseComp-ZH (accuracy); DeepSearchQA (F1); HLE text-only (accuracy). Pass@1, one rollout, official LLM judge.
- **Evaluation Pitfalls**: Report with and without context management under a fixed tool set / context / judge. Do not mix discard-all + retry with the default discard-all table. Do not mix frontier heavy-compute (Apodex-H, Kimi-K3) with same-size open-source. DeepSearchQA is F1, not accuracy.

## SOTA Recommendation (as of 2026-09-08)
- **Related frozen-weight search harness RSI (not this climbing default)**: `method:searchevo` (`arXiv:2612.15230`) on `task:agent-harness-runtime`. Qwen3.5-9B DRACO 52.85 (+10.09); 27B BrowseComp100 73.00. Does not train Iris-style weights. No official GitHub. Does not replace Iris.
- **Optional simulated search env co-design (not this climbing default)**: `method:dr-anything` (`arXiv:2612.02821`). Document-collection envs; Qwen3.5-4B RL-only, no SFT; DR-Tulu2-4B. 233-fold search-wait cut; ten-bench avg 49.3 vs 39.6; BrowseComp 44.6%. Code allenai/dr-tulu2. Distinct from Iris. Iris-pro BrowseComp 88.6 is a different size/protocol. Does not replace Iris.
- **Optional evidence-only document credit (not this climbing default)**: `method:eca` (`arXiv:2611.23824`). Φ(D) evidence-only potential; ECA-Horizon vs GRPO Qwen2.5-3B/7B macro EM +1.03 / +4.80 (45.80 vs 44.77 / 51.60 vs 46.80). Distinct from GCA / EG-GRPO. No public train code. Does not replace Iris.
- **Related AI-designed RLVR scaffolds (not this climbing default)**: `method:autoscaffold` (`arXiv:2611.14515`) on `task:math-code-rl-dense`. Search QA $+4.0$ EM on a GiGPO host. Does not replace Iris.
- **Primary Method**: **Iris** (`method:iris`, `paper:iris` `arXiv:2609.04304`) reverse-constructed tasks → traj/turn filter → SFT → live-search RL → SFT-RL climbing. Code/weights: AllSpark-Research/Iris.
- **Optional tool-budget efficiency (not this climbing default)**: `method:care-po` (`arXiv:2611.12125`) on `task:outcome-only-long-horizon-agent-rl`. Anchored call-count vs a learned efficiency reward that collapsed to zero calls. Does not replace Iris.
- **Not This Task**: `method:canopy` remains AppWorld outcome-only; `method:sao` remains async stragglers; `method:mini-swe-agent` remains the SWE harness; `method:foldgrpo` remains folding; `method:cispo` remains dense Pass@1 RLVR; `method:neohorse-1` remains routing-harness RSI post-train.

- **Optional multimodal search OPD curriculum**: `method:mmsearch-opd` (`arXiv:2610.22240`). 9B avg 60.2 vs Qwen3.5-9B workflow 44.9. No public code. Does not replace Iris.
- **Optional grounded search credit**: `method:gca` (`arXiv:2610.23148`). +5.7 / +6.3 EM vs Search-R1; evidence-supported share 76.9%→93.4%. Does not replace Iris.
- **Optional evidence-claim search credit**: `method:eg-grpo` (`arXiv:2610.25269`). Mixes discounted step advantage with GRPO. Does not replace Iris or GCA.
