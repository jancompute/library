---
id: task:coding-agent-rl-environment-construction
type: task
title: "Coding-Agent RL Environment Construction"
domain: "post-training"
summary: "Turn implemented OSS functionality into executable coding-agent RL environments using source code as the only task-specific input, then filter for leak-resistant verifiers."
scope: "Data and environment factories for coding-agent RL (explore → behavioral specs → execution-grounded tests → filter). First hop is CodeMidas. Not the SWE loop, not AppWorld coverage, not async stragglers, not a production trainer."
out_of_scope:
  - "Programmatic-checker outcome-only agent RL (CANOPY / AppWorld TGC)"
  - "Variable tool latency / async stragglers (SAO)"
  - "GitHub issue → patch harness (mini-SWE-agent)"
  - "Production post-train engine (Miles)"
  - "Single-turn math/code Pass@1 RLVR (CISPO)"
  - "Live-web multi-hop search-agent training (Iris)"
  - "Category-aware SWE expert RL on already-executable tasks (Category-Aware SWE Experts)"
  - "Mechanism-first stateful tool envs from solved math dynamics (VHD-Play)"
redirects:
  - when: "adaptive online task rewrite from traces (ArtRL; not CodeMidas source-only / not TMin / not RTE)"
    to: "method:artrl"
  - when: "recursive task evolution / skill+state grafting (RTE; not CodeMidas source-only / not ProgramGen / not TMin)"
    to: "method:rte"
  - when: "forward+reverse env factory from real repos (ProgramGen; not CodeMidas source-only / not ProgramGym from-scratch)"
    to: "method:programgen"
  - when: "adaptive env-pool / academic-compute terminal RL (TMin; not CodeMidas factory / not T1 / not TerminalHorizon)"
    to: "method:tmin"
  - when: "tool-centric env synthesis from MCP traces (ToolSpace; not the source-code env factory)"
    to: "method:toolspace"
  - when: "history-guided SWE trajectory collection (SWE-Trail; not the env factory)"
    to: "method:swe-trail"
  - when: "controllable synthetic tool-use env scaling (SynthAPI)"
    to: "method:synthapi"
  - when: "error-targeted RL for terminal-agent misbehaviors (MiRL)"
    to: "method:mirl"
  - when: "stateful data-centric agentic RL / SQL env isolation (BIRD-RL)"
    to: "method:bird-rl"
  - when: "compute-optimal agentic RL env/task/trajectory allocation (not the env factory)"
    to: "method:agentic-rl-data-scaling"
  - when: "evolving SWE trajectory filters (MetaCurate), not env construction from source"
    to: "method:metacurate"
  - when: "scalable SWE issue synthesis from historical bug fixes (SWE-at-Scale)"
    to: "method:swe-at-scale"
  - when: "programmatic checker exists and sparse outcome RL is the protocol (AppWorld TGC)"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "variable environment latency / async stragglers"
    to: "task:agentic-async-rl"
  - when: "GitHub issue to patch / SWE harness"
    to: "task:software-engineering-agent-harness"
  - when: "production post-train stack rather than env construction"
    to: "task:frontier-rl-posttrain-stack"
  - when: "single-turn math/code Pass@1 RLVR"
    to: "task:math-code-rl-dense"
  - when: "category see-saw on heterogeneous SWE RL (already-executable tasks)"
    to: "task:swe-agent-category-expert-rl"
  - when: "mechanism-first stateful tool envs (not OSS source)"
    to: "task:mechanism-grounded-agentic-rl-env"
  - when: "from-scratch program reproduction envs / Program-Agent (not issue-to-patch, not OSS source factory)"
    to: "method:programgym"
  - when: "long-horizon terminal-agent data engine / pre-completed work detection (TerminalHorizon)"
    to: "method:terminalhorizon"
  - when: "fork RL rollouts from the agent's own failure states (ReTerm / recovery training)"
    to: "method:reterm"
current_sota:
  - method: method:codemidas
    as_of: "2026-09-21"
    benchmark: "DeepSWE v1.1 / ProgramBench Almost Solved / Terminal-Bench v2.1, MiMo-V2.5 GRPO"
    metric: "pass rate vs initial MiMo-V2.5"
    value: "DeepSWE 10.0→21.7; ProgramBench AS 4.5→21.5; TB v2.1 +8.5pp (63.7→72.2)"
    notes: "CodeMidas (2609.22068). Active env factory. Method status active (not sota). Does not replace CANOPY / SAO / Miles / mini-SWE-agent."
methods:
  - method:artrl
  - method:rte
  - method:tmin
  - method:programgen
  - method:toolspace
  - method:swe-trail
  - method:synthapi
  - method:mirl
  - method:bird-rl
  - method:agentic-rl-data-scaling
  - method:metacurate
  - method:swe-at-scale
  - method:reterm
  - method:terminalhorizon
  - method:t1-terminal-rl
  - method:programgym
  - method:codemidas
  - method:canopy
  - method:sao
  - method:mini-swe-agent
  - method:miles
  - method:category-aware-swe-experts
  - method:vhd-play
last_reviewed: '2026-12-15'
tags:
  - post-training
  - agentic
  - coding-rl
  - environments
  - codemidas
---

# Coding-Agent RL Environment Construction

## Problem Definition
Coding-agent RL needs diverse tasks with leak-resistant verifiers. Most pipelines seed those tasks from issues, PRs, commits, existing tests, or documentation. This task is the factory that starts from source code alone: explore implemented functionality, write a behavioral specification, build tests whose expected values come from executing the original code, then filter.

This is **not** the SWE loop, not AppWorld coverage, and not an async trainer.

## Evaluation Protocol
- **Primary Benchmarks**: DeepSWE, ProgramBench Almost Solved, Terminal-Bench v2.1, SWE-bench Pro, RepoZero C2Rust after training on the constructed pool.
- **Evaluation Pitfalls**: Do not treat a DeepSWE lift as an AppWorld TGC result. Unfiltered scale can lose to a smaller cleaned pool.

## SOTA Recommendation (as of 2026-09-21)

- **Optional recursive task evolution (not this source-code factory)**: `method:rte` (`arXiv:2612.10994`). Skill grafting plus state grafting; 5.8k reviewed trajectories SFT. Qwen3.5-27B TB2.1 pass@1 42.70→62.64 / pass@4 61.80→76.40 vs RST-27B 48.31/59.55. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm. No public code. Does not replace CodeMidas.
- **Optional academic-compute terminal RL / ZPD env-pool rotation (not this source-code factory)**: `method:tmin` (`arXiv:2612.04874`). TMin-4B 100-step AVG 47.6 vs TMax-4B 48.4 (~20× cheaper); TB-Lite 31.4→44.9 vs TMax 46.3. Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. Code joykirat18/Tmin. Mentions on `task:outcome-only-long-horizon-agent-rl` / `task:agentic-async-rl`. Does not replace CodeMidas.
- **Optional forward+reverse env factory from real repos (not this source-code factory)**: `method:programgen` (`arXiv:2612.03336`). Spec→repo with hidden tests plus black-box tests without source. Qwen3.8-27B NL2Repo 39.3→46.6 / ProgramBench 48.0→61.0 / DeepSWE 41.6→60.2 / TB 2.1 60.7→70.8 / SWE-bench Pro V2 Hard 76.5→84.3. Distinct from CodeMidas / ProgramGym / TerminalHorizon. Code announced. Does not replace CodeMidas.
- **Optional MCP-trace tool envs (not this source-code factory)**: `method:toolspace` (`arXiv:2611.05036`). Qwen3.6-35B-A3B 23.0→41.0 (43.2 RL); GLM-5.2 44.6→56.6. Code dongguanting/ToolSpace. Does not replace CodeMidas.
- **Optional history-guided trajectory collection**: `method:swe-trail` (`arXiv:2611.02074`). 124B +2.33 / +1.60 pp vs independent sampling on SWE-bench Multilingual / Pro. No public code. Does not replace CodeMidas.
- **Primary Method (this task only)**: **CodeMidas** (`method:codemidas`, `paper:codemidas` `arXiv:2609.22068`). Status `active`. Listed here as first hop; method `sota_for` stays empty.
- **Not This Task**: `method:canopy` remains checker-protocol outcome-only RL; `method:sao` remains async stragglers; `method:mini-swe-agent` remains the issue-to-patch loop; `method:miles` remains the frontier post-train engine; `method:cispo` remains Pass@1.
- **Not this task (category-aware SWE expert RL)**: `method:category-aware-swe-experts` on `task:swe-agent-category-expert-rl`. Trains experts on already-executable SWE tasks; not a source-only env factory.
- **Not this task (mechanism-first tool envs)**: `method:vhd-play` on `task:mechanism-grounded-agentic-rl-env`. Solved math mechanism → stateful tools. Does not replace CodeMidas.
- **Optional from-scratch program-reproduction gym (not this first hop)**: `method:programgym` (`arXiv:2610.13395`) 1,648 C/C++/Go/Rust envs; Qwen3.8-27B 34.87%→42.84% SFT / Program-Agent 55.71%. `code_status: announced`. Does not replace CodeMidas or mini-SWE-agent.
- **Optional long-horizon terminal data engine (not this first hop)**: `method:terminalhorizon` (`arXiv:2610.13166`) 1,535 envs / 2,852 traj / avg 52.8 turns; detects pre-completed work and rebuilds. SFT Qwen3.5-27B: TB1.0 55.0 (+8.7); TB2.0 55.8 (+14.2); TB2.1 46.82→60.67; AutomationBench Pass 5.5→17.2. Project zs1314.github.io/TerminalHorizon. Does not replace CodeMidas. Related 122B recipe is `method:t1-terminal-rl`.
- **Optional recovery-fork terminal RL (not this env-factory first hop)**: `method:reterm` (`arXiv:2610.18484`). ReTerm-9B TB2.0 Pass@1 34.8 (+14.6); SWE-Verified 58.4%. Code twothsnd/ReTerm. Does not replace CodeMidas, T1, or TerminalHorizon.

- **Optional issue synthesis from historical fixes**: `method:swe-at-scale` (`arXiv:2610.21359`). Code cslsolow/SWE-at-scale. Does not replace CodeMidas.
- **Optional agentic RL data-axis allocation**: `method:agentic-rl-data-scaling` (`arXiv:2610.23946`, NeurIPS 2026). D_E* ∝ C^0.34, D_T* ∝ C^0.27, D_τ* ∝ C^0.13, N* ∝ C^0.26. Does not replace CodeMidas or CANOPY.
