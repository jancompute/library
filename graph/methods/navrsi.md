---
id: method:navrsi
type: method
title: NavRSI
category: agent-harness
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: production kernel (rewind, sandbox, remote, TUI)
  reason: omp² remains the production kernel; NavRSI searches multi-objective harness edits on a frozen backbone
  use_instead: method:omp2-harness
- when: Pareto harness quality+cost search (ParetoSaddler; not failure-pattern curriculum)
  reason: ParetoSaddler is quality+cost search; NavRSI uses the evolving frontier plus NavSkill for multi-objective RSI
  use_instead: method:paretosaddler
- when: structured runtime optimization of local harness controllers (AnchorOpt)
  reason: AnchorOpt installs local runtime controllers in a fixed loop; NavRSI rewrites harness hooks
  use_instead: method:anchoropt
- when: harness curriculum as a non-stationary bandit over failure-pattern arms
  reason: ActiveSaddler schedules training scenarios; NavRSI is multi-objective harness search
  use_instead: method:activesaddler
- when: agentic RSI / routing-harness post-train (NeoHorse-1)
  reason: NeoHorse-1 is routing-guided weight post-train; NavRSI keeps weights frozen
  use_instead: method:neohorse-1
assumptions:
- 'Frozen backbone. Equal optimization-token budget. Code UCSB-AI/NavRSI (`code_status: released`). Distinct from omp2 / ParetoSaddler / ActiveSaddler / AnchorOpt / RRSI / Meta2.'
last_reviewed: '2026-12-17'
papers:
- paper:navrsi
recipes:
- recipe:navrsi
claims:
- benchmark: 'AgentDyn / DTAP / TB2.0 / SWE-bench Verified, five backbones, matched token budget'
  metric: best-harness L2 and test hypervolume
  value: 'Highest HV in 23/30; median +23% HV vs strongest baseline; L2 AgentDyn/DTAP/TB2/SWE 1.54/1.60/1.35/1.37 vs Meta-Harness 1.47/1.53/1.20/1.33; HV 0.20/0.35/0.43/0.46 vs 0.12/0.26/0.29/0.41'
  baseline: Base Harness / Independent Best-of-N / Meta-Harness / EvoSafe
  date: '2026-12-17'
  verified: true
  evidence_level: preprint
  source_url: https://arxiv.org/abs/2612.25663
  notes: 'Does not replace omp2. Qwen3.5-9B AgentDyn 100% safety +7pp utility. SWE Gemini-4-Argon match resolve, tokens −43%, tool −26%.'
tags:
- agent-harness
- rsi
- multi-objective
- active
---

# NavRSI

## Method Overview
Frozen-weight multi-objective harness RSI. Each round the Pareto archive picks parents and target objectives; NavSkill records which hook edits helped or hurt each objective and conditions the next proposer. Distinct from ParetoSaddler, AnchorOpt, ActiveSaddler, omp2.

## When to Use
- Harness search that must trade utility, safety, tokens, and tool calls without weight updates.

## When NOT to Use
Production kernel remains `method:omp2-harness`. Quality+cost Pareto search remains `method:paretosaddler`. Routing-guided weight RSI remains `method:neohorse-1`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:agent-harness-runtime`. Mention on `task:agentic-rsi-routing-posttrain`. Does **not** replace omp2.

## Gotchas
- Code: UCSB-AI/NavRSI. daiguangzhao/NavRSI is a website.
- Proposer is Claude Code by default; equal-budget protocol is total optimization tokens, not wall-clock.
