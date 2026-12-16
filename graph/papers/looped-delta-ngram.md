---
id: paper:looped-delta-ngram
type: paper
title: 'Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory'
authors:
- Hao Wu
year: 2026
month: 12
arxiv_id: '2612.24932'
url: https://arxiv.org/abs/2612.24932
methods:
- method:looped-delta-ngram
cites:
- paper:ace
- paper:chorus
tags:
- agent-memory
- n-gram
- active
---

# Looped Delta N-gram

## Abstract Summary
Forward-only sparse N-gram writes into a frozen backbone fail at read-back unless the query repeats write-time phrasing. Looped Delta N-gram recites first: each generated token addresses 1–3-gram rows before decoder layer 2. Distinct from Chorus (pretrain shared n-gram tables).

## Key Contributions
1. Recite-then-answer readout as the memory address of a forward-written table.
2. Bucket-Delta vs Mean-Slot overwrite diagnostics.
3. Code announced at `af-74413592/looped-delta-ngram`.

## Empirical Highlights
Frozen Qwen3-8B 499/1307 memory vs 21 closed-book vs 916 full-context (53.4% of full-context memory gain); recitation +17.5pp vs direct readout; bAbI QA2 66.7% vs 40.0% full context; drift 0.0037 nats/token, 2.16% flips. Bucket-Delta 95.8% vs Mean-Slot 25.0% at 16-round overwrite. Qwen3.8-Flash-Next native table 38→135/1307 (9.1% of 1065 net full-context gain).

## Open Source Repository & Resources
- Paper: `https://arxiv.org/abs/2612.24932`
- Code: announced `https://github.com/af-74413592/looped-delta-ngram` (`code_status: announced`)
