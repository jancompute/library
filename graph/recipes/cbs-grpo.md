---
id: recipe:cbs-grpo
type: recipe
title: CBS-GRPO
method: method:cbs-grpo
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen2.5-Math-1.5B-Instruct GRPO on DAPO'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- cbs-grpo
---

# CBS-GRPO

## Hardware & Environment Setup
- No public GitHub as of 2026-12-07.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def prefer_prompt_axis(prompts: int, rollouts: int, prompt_cap: int = 3600, rollout_cap: int = 60) -> str:
    if prompts < prompt_cap:
        return "scale_prompts"
    if rollouts < rollout_cap:
        return "scale_rollouts"
    return "past_cbs"
```

Do not retarget locked SOTA from this recipe.
