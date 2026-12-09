---
id: recipe:harmony
type: recipe
title: Harmony
method: method:harmony
task: task:multi-reward-rlvr
target_hardware: 'Paper: SD3.5-M DiffusionNFT; Safe RLHF'
framework: PyTorch
repo_url: https://github.com/ma-xu/Harmony
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- harmony
---

# Harmony

## Hardware & Environment Setup
- Code announced: `https://github.com/ma-xu/Harmony`.
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations


def dominance_volume(sample: list[float], pool: list[list[float]]) -> float:
    count = 0
    for other in pool:
        if all(s >= o for s, o in zip(sample, other)) and any(s > o for s, o in zip(sample, other)):
            count += 1
    return float(count) / max(len(pool), 1)
```

Do not retarget locked SOTA from this recipe.
