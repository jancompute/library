---
id: recipe:dstreamer
type: recipe
title: DStreamer
method: method:dstreamer
task: task:frontier-rl-posttrain-stack
target_hardware: 'Paper: serving Qwen / GPT-OSS; RLVR Qwen3-4B/8B/14B on 8xH100 FSDP2'
framework: PyTorch
repo_url: https://github.com/apple-aiml-research/ml-dStreamer
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- dstreamer
---

# DStreamer

## Hardware & Environment Setup
- Official: `https://github.com/apple-aiml-research/ml-dStreamer`.
- `code_status: released` as of 2026-12-04.

## Quickstart Implementation

```python
from __future__ import annotations


def accept_prefix(proposed: list[int], verified: list[int]) -> int:
    n = min(len(proposed), len(verified))
    k = 0
    while k < n and proposed[k] == verified[k]:
        k += 1
    return k
```

Do not retarget locked SOTA from this recipe.
