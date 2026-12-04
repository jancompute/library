---
id: recipe:lead-into-gold
type: recipe
title: Lead into Gold
method: method:lead-into-gold
task: task:open-data-recipe
target_hardware: 'Paper: Qwen2.5-7B Dolci / Tulu 3 mixes; 3B-32B transfer'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- lead-into-gold
---

# Lead into Gold

## Hardware & Environment Setup
- No public GitHub as of 2026-12-04.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def mix_replace(instruct: list[str], proofs: list[str], frac: float) -> list[str]:
    n = len(instruct)
    k = min(len(proofs), max(0, int(round(n * frac))))
    return proofs[:k] + instruct[k:]
```

Do not retarget locked SOTA from this recipe.
