---
id: method:sage-evolve
type: method
title: Sage Evolve
category: rl-alignment
status: active
sota_for: []
supersedes: []
do_not_use_for:
  - when: agentic RSI / routing-harness post-train (NeoHorse-1)
    reason: NeoHorse-1 remains the routing-guided OPD hop; Sage Evolve is SFT-first RSI with blackbox Atlas
    use_instead: method:neohorse-1
  - when: data-free Challenger-Solver-Judge self-evolution
    reason: J-Zero remains the zero-external-data hop; Sage Evolve uses public data plus Atlas
    use_instead: method:j-zero
  - when: recursive self-rewrite of a research-agent harness
    reason: AIDE2 rewrites the harness; Sage Evolve mainly SFT-updates weights plus cross-round harness patches
    use_instead: method:aide2
assumptions:
  - Evaluation items, recipes, and rubrics stay walled off from the training loop.
  - SFT is the primary capability-improvement entry (not GRPO-first).
  - Production-cluster admission gates (license, contamination, format, quality) are in place.
last_reviewed: '2026-12-16'
papers:
  - paper:sage-evolve
recipes:
  - recipe:sage-evolve
claims:
  - benchmark: LongBench v2 (Sage-Evolve-35B-A3B)
    metric: score
    value: '66.00'
    baseline: Qwen3.5-35B-A3B 58.05 / Base 52.09
    date: '2026-12-16'
    verified: true
    evidence_level: preprint
    source_url: https://arxiv.org/abs/2612.24800
    notes: 'RULER 128K 97.78 vs 97.50 / 87.70. MRCR v2 256K 95.84 vs 39.32 / 12.92. IFBench 84.20 vs 66.66 / 46.06. LiveCodeBench v6 86.86 vs Base 69.14. Atlas three-domain macro 69.94 vs Base 36.03 (+33.91). 24 autonomous iterations.'
tags:
  - rsi
  - post-training
  - sft
---

# Sage Evolve

## Method Overview
Open-source RSI post-training with a dual loop. Sage Atlas maps items onto a capability matrix and, on plateau, fills under-covered cells and escalates difficulty behind a blackbox boundary, returning only cell-level aggregates. The training side runs a seven-stage SFT-first cycle (evaluate → experiment tree → admission gates → train → blackbox eval), with optional cross-round harness patches from verified failures.

## When to Use
- When a static RSI eval suite has saturated and peak-score selection is overfitting noise.
- When you need production-scale (35B) autonomous SFT campaigns with contamination gates.
- When evaluation must evolve independently of training feedback.

## When NOT to Use
- Routing-guided OPD from harness traces → `method:neohorse-1`.
- Zero external data → `method:j-zero`.
- Research-agent harness rewrite as the incumbent → `method:aide2`.
- Automated SFT mix research without RSI observation → `method:autosft`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does not replace NeoHorse-1, J-Zero, AIDE2, or AutoSFT. Distinct from NeoHorse-1: SFT-first plus blackbox eval, not routing-guided OPD.

## Gotchas
- Code announced, 0 stars as of 2026-12-16. arXiv author line is intern-group style (InternLM).
- Public-benchmark gains still sit next to a private Atlas; report both.
- Human experts remain on-demand in the loop; this is not fully hands-off RSI.
