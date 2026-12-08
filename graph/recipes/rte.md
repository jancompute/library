---
id: recipe:rte
type: recipe
title: RTE
method: method:rte
task: task:coding-agent-rl-environment-construction
target_hardware: 'Paper: Qwen3.5-27B Terminal-Bench 2.1'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- rte
---

# RTE

## Hardware & Environment Setup
- No public GitHub as of 2026-12-08.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def graft(skill: str, state: str) -> str:
    return f"{skill}\n{state}"
```

Do not retarget locked SOTA from this recipe.
