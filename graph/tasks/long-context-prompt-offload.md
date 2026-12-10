---
id: task:long-context-prompt-offload
type: task
title: "Long-Context Prompt Offload"
domain: "agents"
summary: "Dense dumped input much larger than the window. The prompt is sliced outside the transformer, not stuffed or compact-summarized."
scope: "Dumped corpus ≫ context window. RLM REPL offload. Not a SWE harness and not trajectory folding."
out_of_scope:
  - "Ordinary SWE issue-to-patch without a dumped 10M prompt"
  - "Long tool/web trajectory folding (small active context)"
  - "Training SAO"
  - "Recursive summary as the only strategy"
  - "Post-train sparse attention under a fixed budget (SAS)"
redirects:
  - when: "behavior-distortion compaction RL for long-horizon agents (RECAP; not dumped-corpus offload)"
    to: "method:recap"
  - when: "textbook-study RL / BookNavigator (studying a book, not dumped-corpus offload)"
    to: "method:booknavigator"
  - when: "compaction without retraining a native window (You Don't Need Long Context)"
    to: "paper:you-dont-need-long-context"
  - when: "trained compaction notes inside a 20K window (MEMENTO)"
    to: "method:memento"
  - when: "window-boundary adaptive KV refresh during RLVR (RefMem; not dumped-corpus offload)"
    to: "method:refmem"
  - when: "GitHub issue to patch without a dumped corpus"
    to: "task:software-engineering-agent-harness"
  - when: "long tool/web/SWE trajectory with folding"
    to: "task:long-horizon-tool-agent"
  - when: "post-train sparse attention / context ranking under a fixed budget"
    to: "task:posttrain-attention-sparsification"
  - when: "trained self-call + range-read harness (8K window matching a 1M native model on long docs)"
    to: "method:tacm"
last_reviewed: '2026-12-10'
current_sota:
  - method: method:rlm
    as_of: "2025-12"
    benchmark: "GPT-5 Table 1 OOLONG-Pairs / BrowseComp+ 1K (depth=1)"
    metric: "score"
    value: "OOLONG-Pairs 58.0 vs compaction 0.1 vs Claude Code offload 6.5; BrowseComp+ 1K 91.3 vs compaction 70.5 vs base 0.0 OOM"
    notes: "Depth 1 working setting. Do not cite unofficial BrowseComp+ 47.3. Do not replace mini-SWE-agent."
methods:
  - method:recap
  - method:booknavigator
  - method:memento
  - method:refmem
  - method:rlm
  - method:coding-agent-file-offload
  - method:lambda-rlm
  - method:rah
  - method:tacm
tags:
  - agents
  - agent-recursion
  - long-context
  - rlm
---

# Long-Context Prompt Offload

## Problem Definition
The input is a dense dumped string far larger than the model window. Do not compact it (OOLONG-Pairs F1 0.1). Do not treat this as a SWE harness.

## Evaluation Protocol & Benchmarks
- OOLONG-Pairs, BrowseComp+ 1K, paper Table 1. Depth 1.
- Complementary filesystem+grep (2603.20432 / RAH citation 71.75 vs RLM 64.38) is a different shape: files on disk, not a 10M prompt.

## SOTA Landscape

- **Related behavior-distortion compaction RL (not this dumped-prompt default)**: `method:recap` (`arXiv:2611.31258`) on `task:long-horizon-tool-agent`. Jointly trains agent summaries so compact history preserves post-compaction actions. Code eth-medical-ai-lab/recap. Does not replace RLM.
- **Related textbook-study RL (not this dumped-prompt default)**: `method:booknavigator` (`arXiv:2610.39671`) on `task:olympiad-math-posttrain`. Page/section study interface, not a 10M dump. Does not replace RLM.
- **Gotcha (compaction without retrain)**: `paper:you-dont-need-long-context` (`arXiv:2611.05306`). Compaction can replace a long native window for many dumped-document jobs. Does not retarget RLM or MEMENTO.
- **Optional trained compaction (not this dumped-prompt default)**: `method:memento` (`arXiv:2611.00244`). Qwen3-8B book QA 36.9%→67.8% at ≤20K over books to 2.5M tokens. No public code. Does not replace RLM.
- **Optional window-boundary KV refresh (not this dumped-prompt default)**: `method:refmem` (`arXiv:2612.10052`). Qwen3-4B-Thinking RLVR +5.4 vs full +6.1 (p=0.2); H200 479k vs 163k (3×). Code atom-llm/atom. Mention on `task:posttrain-attention-sparsification`. Distinct from RLM / MEMENTO / RECAP / SAS. Does not replace RLM.
- **current_sota**: RLM (`method:rlm`).
- **Active**: coding-agent file offload.
- **Optional trained 8K harness (not this dumped-prompt default)**: `method:tacm` (`arXiv:2610.02404`). Qwen3.6-35B-A3B 8K vs GPT-5.4 1M on OOLONG-synth 80K 0.561 vs 0.539. Code brycesandlund/infinite-context. Does not replace RLM.
- **Niche**: λ-RLM, RAH (no public code).
- Recursion depth >1 is not default (3.6s → 344.5s).
