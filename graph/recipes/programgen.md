---
id: recipe:programgen
type: recipe
title: ProgramGen
method: method:programgen
task: task:coding-agent-rl-environment-construction
target_hardware: 'Paper: Qwen3.8-27B; 2,585 trajectories'
framework: PyTorch
repo_url: none found
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- programgen
---

# ProgramGen

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: announced` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def reverse_task(tests: str) -> dict[str, str]:
    return {"prompt": "pass the hidden tests", "tests": tests, "source": ""}
```

Do not retarget locked SOTA from this recipe.
