---
id: recipe:lookaheadopd
type: recipe
title: LookAheadOPD
method: method:lookaheadopd
task: task:outcome-only-long-horizon-agent-rl
target_hardware: 'Paper: ALFWorld / ScienceWorld / WebShop'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- lookaheadopd
---

# LookAheadOPD

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

def weight_from_progress(teacher_progress: float, student_progress: float) -> float:
    return max(0.0, teacher_progress - student_progress)
```

Do not retarget locked SOTA from this recipe.
