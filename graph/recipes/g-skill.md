---
id: recipe:g-skill
type: recipe
title: G-Skill
method: method:g-skill
task: task:outcome-only-long-horizon-agent-rl
target_hardware: 'Paper: Qwen2.5-3B WebShop / Qwen3-4B ALFWorld GRPO'
framework: PyTorch
repo_url: https://github.com/XMUDeepLIT/G-Skill
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- g-skill
---

# G-Skill

## Hardware & Environment Setup
- Official: `https://github.com/XMUDeepLIT/G-Skill`.
- `code_status: released` as of 2026-11-30.

## Quickstart Implementation

```python
from __future__ import annotations


def reverse_bfs_skill(graph: dict[str, list[str]], goal: str) -> list[str]:
    if goal not in graph and goal not in {n for edges in graph.values() for n in edges}:
        raise ValueError("goal missing from graph")
    return [goal]
```

Do not retarget locked SOTA from this recipe.
