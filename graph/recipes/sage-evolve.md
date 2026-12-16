---
id: recipe:sage-evolve
type: recipe
title: Sage Evolve
method: method:sage-evolve
task: task:agentic-rsi-routing-posttrain
target_hardware: 'Paper: Sage-Evolve-35B-A3B production-cluster RSI'
framework: PyTorch
repo_url: https://github.com/InternLM/Sage-Evolve
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- sage-evolve
---

# Sage Evolve

## Hardware & Environment Setup
- Code: `https://github.com/InternLM/Sage-Evolve`.
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations


def atlas_plateau(scores: list[float], window: int = 3, eps: float = 0.01) -> bool:
    if len(scores) < window:
        return False
    recent = scores[-window:]
    return max(recent) - min(recent) <= eps
```

Do not retarget locked SOTA from this recipe.
