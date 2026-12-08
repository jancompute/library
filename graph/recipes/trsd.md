---
id: recipe:trsd
type: recipe
title: TRSD
method: method:trsd
task: task:instruct-sft-alignment
target_hardware: 'Paper: Qwen2.5-7B-Instruct Medical / Tool Use'
framework: PyTorch
repo_url: https://github.com/RicharMd/TRSD
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- trsd
---

# TRSD

## Hardware & Environment Setup
- Code: `https://github.com/RicharMd/TRSD`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def inside_trust_region(kl: float, radius: float) -> bool:
    return kl <= radius
```

Do not retarget locked SOTA from this recipe.
