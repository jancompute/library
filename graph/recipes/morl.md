---
id: recipe:morl
type: recipe
title: MORL
method: method:morl
task: task:agentic-async-rl
target_hardware: 'Paper: Qwen2.5-3B-Ins / 7B Search QA, ALFWorld, WebShop'
framework: PyTorch
repo_url: https://github.com/zzjweb/AgentMORL
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- morl
---

# MORL

## Hardware & Environment Setup
- Code announced: `https://github.com/zzjweb/AgentMORL` (404 as of 2026-12-16).
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations

from typing import Sequence


def dmorl_select(arms: Sequence[str], k: int, scores: Sequence[float]) -> list[str]:
    if not arms or k <= 0:
        return []
    ranked = sorted(range(len(arms)), key=lambda i: scores[i] if i < len(scores) else 0.0, reverse=True)
    n = min(k, len(arms))
    return [arms[i] for i in ranked[:n]]
```

Do not retarget locked SOTA from this recipe.
