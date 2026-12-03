---
id: recipe:dr-anything
type: recipe
title: DR-Anything
method: method:dr-anything
task: task:web-search-agent-rl
target_hardware: 'Paper: Qwen3.5-4B RL-only; DR-Tulu2-4B'
framework: PyTorch
repo_url: https://github.com/allenai/dr-tulu2
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- dr-anything
---

# DR-Anything

## Hardware & Environment Setup
- Official: `https://github.com/allenai/dr-tulu2`.
- `code_status: released` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def simulated_hit(doc_id: str, query: str, corpus: dict[str, str]) -> str:
    return corpus.get(doc_id, "")
```

Do not retarget locked SOTA from this recipe. Does not replace Iris.
