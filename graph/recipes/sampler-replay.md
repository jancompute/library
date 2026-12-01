---
id: recipe:sampler-replay
type: recipe
title: Sampler Replay
method: method:sampler-replay
task: task:fp4-rl-train-rollout-alignment
target_hardware: 'Paper: RLVR sampler/trainer split; replay hidden/logits/routing'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- sampler-replay
---

# Sampler Replay

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

def replay_sampler(hidden, logits, routing):
    return hidden, logits, routing
```

Do not retarget locked SOTA from this recipe.
