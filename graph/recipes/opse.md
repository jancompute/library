---
id: recipe:opse
type: recipe
title: OPSE
method: method:opse
task: task:data-free-self-evolution
target_hardware: 'Paper: Qwen3-4B / OLMo-3-7B / Ministral-3-8B'
framework: PyTorch
repo_url: https://github.com/GasolSun36/OPSE
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- opse
---

# OPSE

## Hardware & Environment Setup
- Official: `https://github.com/GasolSun36/OPSE`.
- `code_status: released` as of 2026-12-02.

## Quickstart Implementation

```python
from __future__ import annotations


def hint_reward(kl: float, majority_preserved: bool, vote_share_up: bool) -> float:
    if not majority_preserved or not vote_share_up:
        return 0.0
    return kl
```

Do not retarget locked SOTA from this recipe.
