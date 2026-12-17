---
id: task:agent-harness-runtime
type: task
title: "Agent Harness Runtime"
domain: "agents"
summary: "Architecture of a production coding-agent harness that must survive multiplexed local workspaces, remote drivers, spectators, and untrusted autonomous factory jobs."
scope: "Architecture of a production coding-agent harness that must survive multiplexed local workspaces, remote drivers, spectators, and untrusted autonomous factory jobs (the four envelope tests in the Stencil Harness Playbook)."
out_of_scope:
  - "SWE-bench eval loops and issue-to-patch start loops"
  - "Training an agent policy (SAO)"
  - "Outcome-only long-horizon agent RL (CANOPY / DRACO)"
  - "Dumped 10M-token prompts (RLM)"
  - "MCP as the product protocol (MCP stays agent-communication)"
  - "Recurrent CED-style architecture (RLT)"
  - "Harness distillation into weights under a fixed target harness (Harness-Zero)"
  - "Recursive self-rewrite of a research-agent harness (AIDE2)"
  - "Harness curriculum as a non-stationary bandit over failure-pattern arms (ActiveSaddler)"
redirects:
  - when: "multi-objective harness RSI via evolving Pareto frontier + NavSkill (NavRSI; not the production kernel / not ParetoSaddler)"
    to: "method:navrsi"
  - when: "structured runtime optimization of local harness controllers (AnchorOpt; not the production kernel / not CLIP AnchorOPT)"
    to: "method:anchoropt"
  - when: "recursive policy-harness evolution of a memory manager (MemRSI; not the production kernel)"
    to: "method:memrsi"
  - when: "learnable Compression+Steering over typed State during GRPO (ModHarness-RL; not the production kernel)"
    to: "method:modharness-rl"
  - when: "sibling-harness rescue of all-fail GRPO groups (Harness-S; not the production kernel)"
    to: "method:harness-s"
  - when: "online KEEP/EVOLVE meta-skill for harness RSI (Meta2; not the production kernel)"
    to: "method:meta2"
  - when: "MCTS full-harness search (HarnessFlow; not the production kernel)"
    to: "method:harnessflow"
  - when: "Pareto harness quality+cost search (ParetoSaddler; not failure-pattern curriculum)"
    to: "method:paretosaddler"
  - when: "population co-evolution of executable harnesses with a shared policy (CoHARL)"
    to: "method:coharl"
  - when: "harness skill rewrite to match executor capability (Skill Adaptation)"
    to: "method:skill-adaptation"
  - when: "harness token efficiency via guarded decision reuse / RSI (HarnessMM)"
    to: "method:harnessmm"
  - when: "composable framework for comparing agent-evolution / RSI methods (RSIHub)"
    to: "method:rsihub"
  - when: "harness evolution via successive scale racing (SSR)"
    to: "method:ssr"
  - when: "harness self-evolution for long-horizon terminal agents (RiseHarness)"
    to: "method:riseharness"
  - when: "MaD-RSI model-as-data harness RSI across heterogeneous LLMs"
    to: "method:mad-rsi"
  - when: "harness optimization elicitation vs expansion"
    to: "paper:harness-elicitation-expansion"
  - when: "first-vs-last RSI comparisons mislead on web-search (RHI)"
    to: "paper:rhi-web-search"
  - when: "just-in-time rubric training harness co-evolving with the policy (HarnessRL)"
    to: "method:harnessrl"
  - when: "alternating harness+policy optimization (Self-HPO)"
    to: "method:self-hpo"
  - when: "hypothesis-tree recursive scientific RSI (DiscoveryRSI)"
    to: "method:discoveryrsi"
  - when: "terminal-agent RSR + RPR recursive self-improve (TB-GAE / FDR / SPR)"
    to: "method:terminal-rsi"
  - when: "formal Harness RSI framework + PAC admission bounds (frozen weights)"
    to: "method:harness-rsi"
  - when: "issue-to-patch / locked eval"
    to: "task:software-engineering-agent-harness"
  - when: "train agent RL"
    to: "task:agentic-async-rl"
  - when: "outcome-only long-horizon agent RL (coverage / anti-drift or rubric credit)"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "dumped long prompt"
    to: "task:long-context-prompt-offload"
  - when: "how to talk to tools/agents as a protocol"
    to: "task:agent-communication"
  - when: "recurrent CED-style architecture, not a harness kernel"
    to: "task:recurrent-encoder-decoder-lm"
  - when: "regularized harness RSI (annealed edit budget / anti-memorization critic)"
    to: "method:rrsi"
  - when: "distill optimized-harness behaviors into weights under a fixed target harness"
    to: "task:harness-distillation"
  - when: "recursive self-rewrite of a research-agent harness (accepted rewrite is the next incumbent)"
    to: "method:aide2"
  - when: "harness curriculum as a non-stationary bandit over failure-pattern arms"
    to: "method:activesaddler"
  - when: "recurrent textual harness for agentic continual learning (not the production kernel)"
    to: "method:reharness"
  - when: "frozen-weight 7-layer search harness RSI (SearchEvo; not the production kernel / not Iris)"
    to: "method:searchevo"
last_reviewed: '2026-12-17'
current_sota:
  - method: method:omp2-harness
    as_of: "2026-09-02"
    benchmark: "Pi official extension examples (Appendix A) + four envelope tests"
    metric: "journal-honest stateful examples / architecture envelope"
    value: "2 correct of 78 Pi examples (60 stateless, 17 stateful); journal covering message tree only ⇒ rewind/fork/resume lie"
    notes: "Self-reported blog architecture, not a SWE-bench number. Does not replace mini-SWE-agent, CCA, OpenHands, SAO, FoldGRPO, RLM, MAGIC, CISPO, Muon2, MCP, or ACE."
methods:
  - method:navrsi
  - method:anchoropt
  - method:memrsi
  - method:modharness-rl
  - method:harness-s
  - method:harnessflow
  - method:meta2
  - method:paretosaddler
  - method:coharl
  - method:skill-adaptation
  - method:harnessmm
  - method:rsihub
  - method:ssr
  - method:riseharness
  - method:mad-rsi
  - method:searchevo
  - method:harnessrl
  - method:self-hpo
  - method:discoveryrsi
  - method:terminal-rsi
  - method:harness-rsi
  - method:reharness
  - method:omp2-harness
  - method:harness-onpolicy-correction
  - method:sol-pi
  - method:rrsi
  - method:harness-zero
  - method:aide2
  - method:activesaddler
tags:
  - agents
  - agent-harness
  - harness
  - omp
  - omp2
  - stencil
---

# Agent Harness Runtime

## Problem Definition
Build the **harness kernel** for a durable coding-agent engine: one authoritative session, a trusted control plane, bounded cancellable work, explicit model/provider compatibility, and views that are projections. The four envelope tests (Stencil Harness Playbook, 2026-09-02) are the architecture bar: multiplexed local workspace, remote driver, spectator, and untrusted autonomous factory (Factorio).

This is **not** the SWE-bench start/eval loop. Issue → patch / locked mini harness remains `task:software-engineering-agent-harness` (`method:mini-swe-agent`).

## Evaluation Protocol & Benchmarks
- **Envelope tests**, not SWE-bench: multiplexed workspace, remote driver, spectator, Factorio. A design that only works for the first case smuggles the controller into the TUI.
- **Journal honesty**: rewind, fork, resume, replication, and inspection must derive from one journaled session. Pi official examples: 78 total, 60 stateless, 17 stateful, 2 correct (Appendix A).
- **Hazards**: treating this card as a SWE-bench ranking scaffold; stuffing MCP into the permanent tool grammar; copying Pi's three-callback tool API (`renderCall` / `execute` / `renderResult`) or dual authorities.

## SOTA Landscape

- **Optional multi-objective harness RSI (not this kernel)**: `method:navrsi` (`arXiv:2612.25663`). Evolving Pareto frontier plus NavSkill. Highest HV in 23/30; median +23% HV vs strongest baseline; AgentDyn/DTAP/TB2/SWE L2 1.54/1.60/1.35/1.37 vs Meta-Harness 1.47/1.53/1.20/1.33. Code UCSB-AI/NavRSI. Mention on `task:agentic-rsi-routing-posttrain`. Distinct from omp2 / ParetoSaddler / AnchorOpt / ActiveSaddler. Does not replace omp2.
- **Optional recursive policy-harness evolution of a memory manager (not this kernel)**: `method:memrsi` (`arXiv:2611.36706`) on `task:agent-memory`. SFT then SC-GRPO; keep a revision only when memory utility rises. +8.6 judge; transfer up to +11.3. Distinct from ACE / RRSI / AIDE2 / Meta2. No public code. Does not replace omp2.
- **Optional learnable Compression+Steering GRPO (not this kernel)**: `method:modharness-rl` (`arXiv:2611.18533`). Typed State blocks; Steering only for persistent failures. CodeSearch +14–24% vs a fixed harness, +5–12% vs strongest alternative. No public code. Does not replace omp2, HarnessRL, or Self-HPO.
- **Optional online KEEP/EVOLVE meta-skill (not this kernel)**: `method:meta2` (`arXiv:2611.05139`). TB2.1 81.00% / DeepSWE 1.1 44.44% GPT-5.6-Terra. No public code. Does not replace omp2.
- **Optional sibling-harness rescue (not this kernel)**: `method:harness-s` (`arXiv:2611.04277`). Frozen sibling pool during policy GRPO; rescue all-fail groups; transfer under $H_0$. Qwen3.5-4B AppWorld Pass@3 / Avg@3 $67.56\pm1.87$ / $56.87\pm1.47$ vs GRPO $60.31$ / $48.98$. Code DeepExperience/Harness-S. Distinct from HarnessFlow / CoHARL / GRAFT / Harness-Zero. Mention on `task:outcome-only-long-horizon-agent-rl`. Does not replace omp2.
- **Optional MCTS full-harness search**: `method:harnessflow` (`arXiv:2611.06254`). 15 refinements; 69.48% mean (+10.89 vanilla / +3.95 Meta-Harness); 41.4% of Codex cost. No dedicated GitHub. Sibling of ParetoSaddler / ActiveSaddler. Does not replace omp2.
- **Optional Pareto quality+cost harness search**: `method:paretosaddler` (`arXiv:2611.02079`). ClawMark 70.86→81.35% and $1.17→$1.01; GAIA2 56.22→62.89% and $0.78→$0.45. Code announced aka.ms/ParetoSaddler-website. Sibling of ActiveSaddler. Does not replace omp2.
- **Default (this task)**: **omp² harness** (`method:omp2-harness`, `paper:harness-playbook`). Spec for a production engine still being built; start with journal → session DOM.
- **Not this task**: mini-SWE-agent (issue → patch / locked eval), CCA (equal-model Pro scaffold), OpenHands/CodeAct (production OSS SWE agent), SAO (train a policy), FoldGRPO (trajectory folding), RLM (dumped long prompt), MCP (agent↔tool protocol), ACE (agent memory), MAGIC / CISPO / Muon2 (training/eval kernels).
- **Gotcha (evolved-harness SFT)**: `method:harness-onpolicy-correction` (`arXiv:2609.09134`). Does not replace omp2.
- **Active token-efficient Pi sibling (not this first hop)**: `method:sol-pi` (`arXiv:2609.20519`). Harness-layer RSI → Action Fusion / ObservationPack / Evidence-Preserving Reducer / Online Context Compact. EdgeBench parity at −44.7–49% token traffic. Does not replace omp2, mini-SWE-agent, or NeoHorse-1.
- **Active regularized harness RSI (not this first hop)**: `method:rrsi` (`arXiv:2609.24972`). Annealed edit budget, unexplored-trajectory proposer, critic+pruner against evolve-set memorization. Up to +14.1 evolve / +4.7 OOD, ~30% fewer policy tokens. Frozen backbone. Does not replace omp2, NeoHorse-1, SoL-Pi, mini-SWE-agent, or harness-onpolicy-correction.
- **Not this task (harness distillation into weights)**: `method:harness-zero` on `task:harness-distillation`. Agent-as-harness SFT so specialized-harness gains survive under a fixed target harness.
- **Active recursive harness RSI (not this first hop)**: `method:aide2` (`arXiv:2609.26457`). Outer-loop research agent rewrites its own harness; accepted rewrite becomes the next incumbent. 8-day run, 7 accepted improvements; eventually beats AIDE_human on the selection benchmark. No public GitHub. Distinct from RRSI (frozen-backbone search) and NeoHorse-1 (routing-guided weight post-train). Does not replace omp2, RRSI, NeoHorse-1, SoL-Pi, or Harness-Zero.
- **Active harness curriculum (not this first hop)**: `method:activesaddler` (`arXiv:2610.00906`). Non-stationary bandit over failure-pattern arms; +4.4 GAIA2 / +7.5 TB2.0 vs the same optimizer with a frozen scenario order. Curriculum dimension, not a new kernel. Does not replace omp2, RRSI, AIDE2, Harness-Zero, or NeoHorse-1.
- Related workflow, not this architecture: [prewalk](https://stencil.so/blog/prewalk) is a workflow on omp, not current_sota here.
- **Not this task (recurrent textual CL harness)**: `method:reharness` (`arXiv:2610.12668`) on `task:agent-continual-learning`. Backward-revises retrieved reflections; not rewind/sandbox/TUI. Does not replace omp2, ACE, or ACLArena.
- **Optional frozen-weight search harness RSI (not this first hop)**: `method:searchevo` (`arXiv:2612.15230`). 3 locked eval layers + 4 evolvable execution layers. Qwen3.5-9B DRACO 52.85 (+10.09) / ResearchRubrics 54.67 (+7.03); Qwen3.8-27B DRACO 74.12 / BrowseComp100 73.00; Flash Table 1 DRACO 77.69 / BrowseComp100 92.00. Mentions on `task:web-search-agent-rl` / `task:agentic-rsi-routing-posttrain`. Distinct from Iris / NeoHorse-1 / omp2. No official GitHub. Does not replace omp2 or Iris.
- **Gotcha (first-vs-last RSI on web-search)**: `paper:rhi-web-search` (`arXiv:2612.14010`). First-versus-last RHI scores look like progress; intermediate checkpoints do not. Complements `paper:harness-elicitation-expansion`. Does not retarget omp2, NeoHorse-1, or SearchEvo.

- **Optional terminal-agent RSI**: `method:terminal-rsi` (`arXiv:2610.22192`). RSR + RPR; TB4.0 19.84% / TB2.1 86.52%. No public code. Does not replace omp2 or RRSI.
- **Optional formal Harness RSI**: `method:harness-rsi` (`arXiv:2610.18813`). PAC admission bounds. Code zgcagi/Harness-RSI. Does not replace omp2 or RRSI.
- **Optional alternating harness-policy RSI**: `method:self-hpo` (`arXiv:2610.22791`). Qwen3.5-35B-A3B 57.8→64.8. Does not replace omp2 or Harness-RSI.
- **Optional scientific hypothesis RSI**: `method:discoveryrsi` (`arXiv:2610.23839`). DFM-Bench 4.86→5.39; code Gen-Verse/DiscoveryRSI. Does not replace omp2 or Terminal-RSI.
- **Optional just-in-time rubric harness**: `method:harnessrl` (`arXiv:2610.26426`). Qwen3.5-4B Rubric-Mix-10k 64.5 / 49.8 OOD. Code Tongyi-ConvAI/Qwen-Character/HarnessRL. Does not replace omp2, Self-HPO, or CANOPY.
