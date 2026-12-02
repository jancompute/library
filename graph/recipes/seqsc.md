---
id: recipe:seqsc
type: recipe
title: SeqSC
method: method:seqsc
task: task:fp4-rl-train-rollout-alignment
target_hardware: 'Paper: Qwen3 0.6B–30B including Qwen3-30B-A3B without routing replay'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- seqsc
---

# SeqSC

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-02.

## Quickstart Implementation

```python
from __future__ import annotations


def running_ratio_factor(token_ratio: float, a: float, mu: float) -> float:
    return (token_ratio ** a) / mu
```

Do not retarget locked SOTA from this recipe.
