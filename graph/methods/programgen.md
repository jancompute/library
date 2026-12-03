---
id: method:programgen
type: method
title: ProgramGen
category: training-systems
status: active
sota_for: []
supersedes: []
do_not_use_for:
- when: 'data/env construction for coding-agent RL from source code'
  reason: 'CodeMidas remains the source-code-only env factory; ProgramGen is forward+reverse construction from real repos'
  use_instead: method:codemidas
- when: 'from-scratch program reproduction envs / Program-Agent (not issue-to-patch, not OSS source factory)'
  reason: 'ProgramGym is from-scratch reproduction; ProgramGen starts from real repositories'
  use_instead: method:programgym
- when: 'long-horizon terminal-agent data engine / pre-completed work detection (TerminalHorizon)'
  reason: 'TerminalHorizon is a terminal data engine; ProgramGen is an env factory with hidden tests'
  use_instead: method:terminalhorizon
- when: 'GitHub issue to patch / SWE harness'
  reason: 'mini-SWE-agent remains the issue-to-patch loop'
  use_instead: method:mini-swe-agent
assumptions:
- 'Forward (spec to repo, hidden tests) plus reverse (black-box tests, no source) from real repositories. 2,585 trajectories. Distinct from CodeMidas / ProgramGym / TerminalHorizon. Paper claims open source; no public GitHub as of 2026-12-03.'
last_reviewed: '2026-12-03'
papers:
- paper:programgen
recipes:
- recipe:programgen
claims:
- benchmark: 'Qwen3.8-27B NL2Repo / ProgramBench / DeepSWE / TB 2.1 / SWE-bench Pro V2 Hard'
  metric: 'Pass@1 / resolved'
  value: '39.3 to 46.6 / 48.0 to 61.0 / 41.6 to 60.2 / 60.7 to 70.8 / 76.5 to 84.3'
  baseline: 'same Qwen3.8-27B before ProgramGen trajectories'
  date: '2026-12-03'
  verified: true
  evidence_level: preprint
  source_url: 'https://arxiv.org/abs/2612.03336'
  notes: '2,585 trajectories. Distinct from CodeMidas source-only / ProgramGym from-scratch / TerminalHorizon. Code announced.'
tags:
- coding-agent
- env-construction
- long-horizon
- active
---

# ProgramGen

## Method Overview
ProgramGen builds long-horizon coding-agent environments from real repositories in two directions. Forward maps a specification onto a repository with hidden tests. Reverse keeps black-box tests and withholds source.

## When to Use
- Coding-agent RL env construction when you have real repositories and need both spec-to-repo and test-only tasks.

## When NOT to Use
Source-only factory remains `method:codemidas`. From-scratch reproduction remains `method:programgym`. Terminal data engine remains `method:terminalhorizon`. Issue-to-patch remains `method:mini-swe-agent`.

## Relation to Existing SOTA
Active plug-in (`sota_for: []`) on `task:coding-agent-rl-environment-construction`. Distinct from CodeMidas / ProgramGym / TerminalHorizon. Does **not** replace CodeMidas.

## Gotchas & Failure Modes
- Paper claims open source; no public GitHub as of 2026-12-03 (`code_status: announced`).
- Transfer numbers are Qwen3.8-27B after the 2,585-trajectory mix, not a CodeMidas bake-off.
