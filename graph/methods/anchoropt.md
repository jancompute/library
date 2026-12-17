---
id: method:anchoropt
type: method
title: AnchorOpt
category: agent-harness
status: active
sota_for: []
supersedes: []
do_not_use_for:
  - when: 'multi-objective harness RSI via evolving Pareto frontier + NavSkill (NavRSI; not local runtime controllers)'
    reason: AnchorOpt installs local runtime controllers in a fixed loop; NavRSI rewrites harness hooks
    use_instead: method:navrsi
  - when: production kernel (rewind, sandbox, remote, TUI)
    reason: omp² remains the production kernel; AnchorOpt installs local runtime controllers inside a fixed loop
    use_instead: method:omp2-harness
  - when: harness curriculum as a non-stationary bandit over failure-pattern arms
    reason: ActiveSaddler schedules training scenarios; AnchorOpt searches runtime interventions
    use_instead: method:activesaddler
  - when: CLIP / prompt-tuning AnchorOPT
    reason: Unrelated 2511.21188 method; do not confuse the slug
    use_instead: method:omp2-harness
assumptions:
  - The agent loop and its runtime boundaries are already exposed.
  - Residual failures can be traced to earlier consequential decisions.
  - Downstream task value, not local proxy loss, is the accept criterion.
last_reviewed: '2026-12-17'
papers:
  - paper:anchoropt
  - paper:navrsi
recipes:
  - recipe:anchoropt
claims:
  - benchmark: BFCL Agent Memory (Gemma 4 12B TEST)
    metric: success
    value: 30.0%
    baseline: native harness 19.0% (+11.0)
    date: '2026-12-16'
    verified: true
    evidence_level: preprint
    source_url: https://arxiv.org/abs/2612.25069
    notes: 'MiniMax M2.5 TEST 42.7→46.7 (+4.0). Granite 4.2-8B TRAIN+DEV 38.9→49.8. AppWorld MiniMax TEST +5.4pp; Granite 4.1-30B 26.7→30.0. GEPA composition Granite 4.2-30B 36/84 vs GEPA 30/84 vs AnchorOpt 29/84. τ-bench airline Granite 4.1-30B pass1 +16.2 / pass4 +35.0. Qwen often retains H0.'
tags:
  - agent-harness
  - runtime
---

# AnchorOpt

## Method Overview
Structured runtime optimization inside a *fixed* agent loop. Backward localization traces residual failures to earlier decision boundaries. Each boundary constrains observable signals and feasible interventions. The optimizer searches local policies under a fixed signal representation, expands the signal when search stalls, and installs accepted controllers sequentially against a moving incumbent. Distinct from CLIP-era AnchorOPT (`arXiv:2511.21188`).

## When to Use
- When the loop is already chosen and you need conditional runtime control (tool, memory write, recovery).
- When global prompt search (GEPA) leaves residual failures that a local controller can catch.
- When repeated-execution reliability (pass⁴) matters more than a single-run mean.

## When NOT to Use
- Building the production kernel → `method:omp2-harness`.
- Failure-pattern training curriculum → `method:activesaddler`.
- Pareto quality+cost full-harness search → `method:paretosaddler`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`). Does not replace omp², ActiveSaddler, ParetoSaddler, RRSI, or Self-HPO. Complementary to GEPA: composition can beat either alone (Granite 4.2-30B 36/84).

## Gotchas
- No public code as of 2026-12-16.
- Qwen hosts often retain the native harness (H0); do not expect uniform transfer.
- MiniMax airline pass⁴ can fall even as pass¹ rises. Reliability is cell-specific.
- AppWorld Granite +3.3pp is sensitive to 2–5 task noise on 90-task passes.
