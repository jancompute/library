---
id: recipe:mimimo
type: recipe
title: MiMiMo
method: method:mimimo
task: task:compute-matched-moe-looped-pretrain
target_hardware: 'Paper: 700B HySparse2 SFT, 87B tokens'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- mimimo
---

# MiMiMo

## Hardware & Environment Setup
- No public GitHub as of 2026-12-10.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def expert_tied_params(block: int, experts: int, shared_frac: float = 1.0) -> float:
    return experts * shared_frac / max(block + experts, 1)
```

Do not retarget locked SOTA from this recipe.
