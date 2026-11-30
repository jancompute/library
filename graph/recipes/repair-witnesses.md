---
id: recipe:repair-witnesses
type: recipe
title: Repair Witnesses
method: method:repair-witnesses
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen3 1.7B–32B code-repair RLVR; self-bootstrapped program bank'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- repair-witnesses
---

# Repair Witnesses

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-11-30.

## Quickstart Implementation

```python
from __future__ import annotations


def nearest_witness(failed: str, bank: list[str]) -> str:
    if not bank:
        raise ValueError("empty witness bank")
    return min(bank, key=lambda w: abs(len(w) - len(failed)))
```

Do not retarget locked SOTA from this recipe.
