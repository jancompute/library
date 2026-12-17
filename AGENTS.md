# AGENTS.md: Autonomous Agent Operating Guide for `j8ckfi/library`

This document provides exact instructions for autonomous training and research agents interacting with `j8ckfi/library`.

---

## 1. What This Library Is

`j8ckfi/library` is a machine-readable and human-navigable knowledge graph of current (2025–2026) state-of-the-art machine learning training methods, papers, and code recipes.

When you are asked to **"train model X to do Y"**, **do not rely on outdated pre-training knowledge**. Query this library to determine:
1. What the current date-stamped SOTA method is.
2. What empirical claims, benchmarks, and baselines substantiate it.
3. What primary paper authored the technique.
4. What exact runnable PyTorch/JAX recipe and dependencies execute it.

---

## 2. Agent Routing Cheat-Sheet (First-Hop SOTA Index)

Use this quick-routing table as of **2026-09-28**:

<!-- CHEAT-SHEET:START -->
```
task:agent-communication -> method:mcp (2602.11988, 2026-07)
  when building the SWE loop rather than the tool protocol -> task:software-engineering-agent-harness
  when wanting a multi-agent crew as the communication layer -> task:multi-agent-orchestration
task:agent-harness-runtime -> method:omp2-harness (2612.14010, 2026-09-02)
  when multi-objective harness RSI via evolving Pareto frontier + NavSkill (NavRSI; not the production kernel / not ParetoSaddler) -> method:navrsi
  when structured runtime optimization of local harness controllers (AnchorOpt; not the production kernel / not CLIP AnchorOPT) -> method:anchoropt
  when recursive policy-harness evolution of a memory manager (MemRSI; not the production kernel) -> method:memrsi
  when learnable Compression+Steering over typed State during GRPO (ModHarness-RL; not the production kernel) -> method:modharness-rl
  when sibling-harness rescue of all-fail GRPO groups (Harness-S; not the production kernel) -> method:harness-s
  when online KEEP/EVOLVE meta-skill for harness RSI (Meta2; not the production kernel) -> method:meta2
  when MCTS full-harness search (HarnessFlow; not the production kernel) -> method:harnessflow
  when Pareto harness quality+cost search (ParetoSaddler; not failure-pattern curriculum) -> method:paretosaddler
  when population co-evolution of executable harnesses with a shared policy (CoHARL) -> method:coharl
  when harness skill rewrite to match executor capability (Skill Adaptation) -> method:skill-adaptation
  when harness token efficiency via guarded decision reuse / RSI (HarnessMM) -> method:harnessmm
  when composable framework for comparing agent-evolution / RSI methods (RSIHub) -> method:rsihub
  when harness evolution via successive scale racing (SSR) -> method:ssr
  when harness self-evolution for long-horizon terminal agents (RiseHarness) -> method:riseharness
  when MaD-RSI model-as-data harness RSI across heterogeneous LLMs -> method:mad-rsi
  when harness optimization elicitation vs expansion -> paper:harness-elicitation-expansion
  when first-vs-last RSI comparisons mislead on web-search (RHI) -> paper:rhi-web-search
  when just-in-time rubric training harness co-evolving with the policy (HarnessRL) -> method:harnessrl
  when alternating harness+policy optimization (Self-HPO) -> method:self-hpo
  when hypothesis-tree recursive scientific RSI (DiscoveryRSI) -> method:discoveryrsi
  when terminal-agent RSR + RPR recursive self-improve (TB-GAE / FDR / SPR) -> method:terminal-rsi
  when formal Harness RSI framework + PAC admission bounds (frozen weights) -> method:harness-rsi
  when issue-to-patch / locked eval -> task:software-engineering-agent-harness
  when train agent RL -> task:agentic-async-rl
  when outcome-only long-horizon agent RL (coverage / anti-drift or rubric credit) -> task:outcome-only-long-horizon-agent-rl
  when dumped long prompt -> task:long-context-prompt-offload
  when how to talk to tools/agents as a protocol -> task:agent-communication
  when recurrent CED-style architecture, not a harness kernel -> task:recurrent-encoder-decoder-lm
  when regularized harness RSI (annealed edit budget / anti-memorization critic) -> method:rrsi
  when distill optimized-harness behaviors into weights under a fixed target harness -> task:harness-distillation
  when recursive self-rewrite of a research-agent harness (accepted rewrite is the next incumbent) -> method:aide2
  when harness curriculum as a non-stationary bandit over failure-pattern arms -> method:activesaddler
  when recurrent textual harness for agentic continual learning (not the production kernel) -> method:reharness
  when frozen-weight 7-layer search harness RSI (SearchEvo; not the production kernel / not Iris) -> method:searchevo
task:agent-memory -> method:ace (2611.16409, 2025-10)
  when recite-then-answer readout of a forward-written N-gram table (Looped Delta N-gram; not write-time playbook / not Chorus) -> method:looped-delta-ngram
  when recursive policy-harness evolution of a memory manager (MemRSI; not write-time playbook) -> method:memrsi
  when graph-grounded skill evolution (G-Skill; not write-time playbook) -> method:g-skill
  when Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not write-time playbook) -> method:acerl
  when multimodal horizontal expansion + vertical evidence composition (HiVe-Mem; not write-time playbook) -> method:hive-mem
  when history cleaning after a wrong write / completed-action rewrite (not write-time playbook) -> paper:history-cleaning-hurts
  when evidence-linked memory / WikiTrace (not write-time playbook) -> method:wikitrace
  when file-based coding-agent memory via async OPD (CAMP-II; not write-time playbook) -> method:camp-ii
  when evolving ontology relational memory + RL reasoning-state (EvoMemState; not write-time playbook) -> method:evomemstate
  when multi-view OPSD of skill memory (MDSkill; not write-time playbook) -> method:mdskill
  when memory tax / net value of agent memory vs naive RAG -> paper:memory-tax
  when lessons that carry chance from noisy outcomes into the next decision -> paper:luck-carrying-lessons
  when unified online RL of construction and retrieval for agent memory (Uni-Mem) -> method:uni-mem
  when dumped corpus ≫ window -> task:long-context-prompt-offload
  when SWE issue-to-patch without a playbook -> task:software-engineering-agent-harness
  when repository-grounded procedural skills before interaction experience -> method:code2skill
  when System-One control plane for memory ops (typing, routing, budget, traversal) -> method:jev-mem
  when read-time curation of raw trajectories (not write-time playbook) -> method:jitmem
  when recurrent textual harness that backward-revises retrieved reflections (not write-time playbook) -> method:reharness
task:computer-use-agent -> method:claude-computer-use (2606.29537, 2026-06)
  when nested open-world flywheel CUA (CUA-Master; not OSWorld 2.0 ranking) -> method:cua-master
  when experience flywheel CUA (NorthCUA; not OSWorld 2.0 ranking) -> method:northcua
  when open generalist CUA stack / harness-to-model decision transfer (OpenGCUA) -> method:opengcua
  when mocked-app GUI eval+RL platform with real-phone transfer (MAI-Gym; not OSWorld 2.0 ranking) -> method:mai-gym
  when native GUI+code CUA trained with step-balanced GSPO (OS-Helix; not OSWorld 2.0 ranking) -> method:os-helix
  when GitHub issue to patch -> task:software-engineering-agent-harness
  when training hybrid GUI+code agents -> task:hybrid-computer-use-agent-rl
  when synthesized GUI software environments for CUA training transfer (not OSWorld 2.0 ranking) -> method:softwaregym
task:harness-distillation -> method:harness-zero (2609.24974, 2026-09-22)
  when production kernel (rewind, sandbox, remote, TUI) -> task:agent-harness-runtime
  when routing RSI post-train -> task:agentic-rsi-routing-posttrain
  when plain OPD -> task:student-distillation
  when issue-to-patch -> task:software-engineering-agent-harness
  when async RL -> task:agentic-async-rl
  when recursive self-rewrite of a research-agent harness (accepted rewrite is the next incumbent) -> method:aide2
task:hybrid-computer-use-agent-rl -> method:recreationworld (2609.22000, 2026-09-21)
  when nested open-world flywheel CUA (CUA-Master; not OSWorld 2.0 ranking) -> method:cua-master
  when experience flywheel CUA (NorthCUA; not OSWorld 2.0 ranking) -> method:northcua
  when 4B five-stage hybrid CUA from evolved harnesses (Mage-VL-Cowork) -> method:mage-vl-cowork
  when automated wild-web env reconstruction (WebAnything) -> method:webanything
  when scalable mobile-agent envs / hybrid GUI+app-native tools (OpenMobile-2) -> method:openmobile-2
  when mocked-app GUI eval+RL platform with real-phone transfer (MAI-Gym) -> method:mai-gym
  when native GUI+code CUA trained with step-balanced GSPO (OS-Helix) -> method:os-helix
  when desktop/OS GUI ranking on OSWorld 2.0 paper protocol -> task:computer-use-agent
  when GitHub issue to patch / SWE harness -> task:software-engineering-agent-harness
  when programmatic checker AppWorld coverage / anti-drift -> task:outcome-only-long-horizon-agent-rl
  when data/env construction for coding-agent RL from source code -> task:coding-agent-rl-environment-construction
  when synthesized GUI software environments for computer-use agent training (not OSWorld 2.0 ranking) -> method:softwaregym
task:long-context-prompt-offload -> method:rlm (2612.10052, 2025-12)
  when behavior-distortion compaction RL for long-horizon agents (RECAP; not dumped-corpus offload) -> method:recap
  when textbook-study RL / BookNavigator (studying a book, not dumped-corpus offload) -> method:booknavigator
  when compaction without retraining a native window (You Don't Need Long Context) -> paper:you-dont-need-long-context
  when trained compaction notes inside a 20K window (MEMENTO) -> method:memento
  when window-boundary adaptive KV refresh during RLVR (RefMem; not dumped-corpus offload) -> method:refmem
  when GitHub issue to patch without a dumped corpus -> task:software-engineering-agent-harness
  when long tool/web/SWE trajectory with folding -> task:long-horizon-tool-agent
  when post-train sparse attention / context ranking under a fixed budget -> task:posttrain-attention-sparsification
  when trained self-call + range-read harness (8K window matching a 1M native model on long docs) -> method:tacm
task:long-horizon-tool-agent -> method:foldgrpo (2611.41420, 2025-10)
  when deferred summarization + suffix-compatibility local reward (SuffiCE; not FoldGRPO folding / not RECAP) -> method:suffice
  when behavior-distortion compaction RL (RECAP; not FoldGRPO folding / not RLM) -> method:recap
  when dumped corpus much larger than the window -> task:long-context-prompt-offload
  when SWE harness without folding -> task:software-engineering-agent-harness
  when outcome-only long-horizon agent RL (signal starvation / drift or outcome-blind rubrics) -> task:outcome-only-long-horizon-agent-rl
  when train a live-web multi-hop search agent (SFT-RL climbing), not folding -> task:web-search-agent-rl
  when structural credit split for tool-call vs natural-language-summary tokens (not folding) -> task:tool-agent-segment-credit
task:multi-agent-orchestration -> method:single-agent-plus-tools (2611.16206, 2026-06)
  when multi-agent communication as token-level OPSD credit (OPSD4MAS), not the MAS default -> method:opsd4mas
  when market-based post-training of decentralized agent swarms (MPT) -> method:market-posttrain
  when Leader-Searcher-Answerer hierarchical OPD (MultiAgent-OPD), not the MAS default -> method:multiagent-opd
  when GitHub issue to patch -> task:software-engineering-agent-harness
  when train asynchronous RL for a tool-use policy -> task:agentic-async-rl
task:software-engineering-agent-harness -> method:mini-swe-agent (2611.21020, 2026-09)
  when OPD for agentic coding / SWE-bench Pro distill (SWE-OPD; not the issue-to-patch loop) -> method:swe-opd
  when scalable SWE issue synthesis from historical bug fixes (not the issue-to-patch loop) -> method:swe-at-scale
  when train asynchronous RL for a tool-use policy -> task:agentic-async-rl
  when math-code RLVR with verifiable rewards -> task:math-code-rl-dense
  when GUI / OS desktop computer-use -> task:computer-use-agent
  when 10M-token dumped corpus that does not fit the window -> task:long-context-prompt-offload
  when building a production engine (rewind, sandbox, remote, TUI) -> task:agent-harness-runtime
  when train outcome-only long-horizon agent RL (coverage / anti-drift or rubric credit) -> task:outcome-only-long-horizon-agent-rl
  when train a live-web multi-hop search agent (SFT-RL climbing) -> task:web-search-agent-rl
  when production post-train stack rather than a SWE loop -> task:frontier-rl-posttrain-stack
  when agentic RSI / routing-harness post-train rather than a SWE loop -> task:agentic-rsi-routing-posttrain
  when recurrent CED-style architecture, not a SWE harness -> task:recurrent-encoder-decoder-lm
  when input-heavy agentic / KV-compressed CED serving rather than a SWE loop -> task:input-heavy-agentic-moe-serving
  when post-train gated sparse attention under a fixed budget, not a SWE loop -> task:posttrain-attention-sparsification
  when SFT on observation tokens before GRPO (consequence prediction), not the SWE loop -> task:agentic-async-rl
  when token-efficient Pi extension from harness RSI, not issue-to-patch -> task:agent-harness-runtime
  when data/env construction for coding-agent RL from source code -> task:coding-agent-rl-environment-construction
  when distill optimized-harness behaviors into weights under a fixed target harness -> task:harness-distillation
  when multi-stage agent capability stacking / continual learning -> task:agent-continual-learning
  when category see-saw on heterogeneous SWE RL -> task:swe-agent-category-expert-rl
  when token-level critic / Actor-then-Critic rather than a SWE loop -> method:pact
  when multi-turn agent OPD at pivotal mistakes / SWE-Bench Verified distill, not the issue-to-patch loop -> method:pivotopd
task:directed-sssp-nonneg -> method:bmssp (2504.17033, 2026-08)
task:1bit-extreme-quantization -> method:sparse-bitnet (2611.11223, 2026-08-26)
  when discrete binary/ternary updates without FP master (DUET; not Sparse-BitNet default / not error-diffusion) -> method:duet
  when error-diffusion residual buffers for binary-weight on-device training -> method:error-diffusion
  when Ising / Sigma-Delta sampling for binary-ternary on-edge training -> method:sigma-delta-sampler
task:fp4-hardware-training -> method:quartet-ii (2612.11732, 2026-08-26) + method:mxfp4-mi355x (2605.09825, 2026-08-26)
  when native NVFP4 sparse activation residual + activation-aware rounding (ResRound; not Quartet-II default / not CHALICE PTQ) -> method:resround
  when block-local N:M mask discovery (BLADE; not native FP4 training / not GradCodeS) -> method:blade
  when hardware-legal FP4 PTQ codes/scales (CHALICE; not native FP4 training / not DualQuant / not ResCom / not SoScale) -> method:chalice
  when Hessian-aware hierarchical FP4 scale-code search (SoScale; not native FP4 training) -> method:soscale
  when nGPT looped 4B NVFP4 recipe (Dory; not Quartet-II default) -> method:dory
  when MXFP8/NVFP4 Blackwell attention train kernels (FLAMIA; not Quartet-II default) -> method:flamia
  when MXFP4 MoE LLM train recipe that closes the gap to BF16 (ALTO) -> method:alto-mxfp4
  when MXFP4 MoE LLM train recipe that closes the gap to BF16 (ALTO) -> method:alto-mxfp4
  when activation-residual compensation for W+A PTQ (ResCom; not native FP4 training) -> method:rescom
  when 2:4 semi-structured sparsity vs dropping to the next lower precision -> paper:sparsity-24-vs-quant
  when NVFP4 pretrain recipe ingredients at 8B / 30B-A3B (not Quartet-II default) -> method:nvfp4-pretrain-recipe
  when dual-scale calibration-free W+A PTQ for AR LLMs (not native FP4 training) -> method:dualquant
  when calibration-free dLLM quantization (SoloQ; mask/step activation shift) -> method:soloq
  when FP4 RL train-side vs rollout-side quantization mismatch (TRACE / TRIAGE) -> task:fp4-rl-train-rollout-alignment
  when mixed-precision scaling law for which forward/backward pass to keep high precision -> method:mixed-precision-scaling
task:post-training-ternary-quantization -> method:scaleq-158 (2608.01078, 2026-08-26)
  when ternary 9B via online distill from a same-size teacher (Ternix; not ScaleQ-1.58 default) -> method:ternix
task:continuous-control-world-model -> method:efficienttdmpc (2605.16692, 2026-08-26) + method:dream-mpc (2605.04568, 2026-08-26)
  when structure-aware numerical stabilization for half-precision PPO (control, not LLM) -> method:ppo-fp16
  when continual RL of a frozen robot policy via world-model imagination rehearsal (D2R) -> method:d2r
task:visuomotor-servo-control -> method:td-mpc2 (2310.16828, 2026-08-26)
  when robot-use LLM RL / tree-structured curriculum + staged context annealing (Neso; not TD-MPC2 servo / not RecreationWorld GUI+code) -> method:neso
task:continuous-diffusion-lm-pretrain -> method:semicat (2610.17590, 2026-10-13)
  when AR→blockwise semi-continuous DLM conversion (SC-dLLM; not SemiCat from-scratch / not Lafa flow) -> method:sc-dllm
  when GRPO unmask/retain/remask policy on a frozen dLLM (ReMaRL; not continuous pretrain) -> method:remar
  when temporal self-conditioning inside a frozen masked dLLM (TDLM; not continuous pretrain) -> method:tdlm
  when pure self-conditioning continuous DLM (LAW) -> method:law
  when Large Flow Language Models (Lafa blockwise flow from AR init) -> method:lafa
  when 16x DLM-vs-AR pretrain compute gap under ELBO vs exact likelihood (discrete MDM/BD3LM/E2D2) -> paper:dlm-ar-compute-gap
  when AR→discrete-dLLM on-policy distillation (JustOPD), not continuous pretrain -> method:justopd
  when discrete-dLLM AR-delta recycle / converted absorbing or masked dLLM, not continuous pretrain -> task:diffusion-lm-ar-delta-recycle
  when curriculum RL for a discrete diffusion LM (canvas anneal) -> method:canvasanneal
  when aligning text-to-image diffusion or flow models with rewards -> task:posttrain-diffusion
  when lossless multi-token / diffusion-augmented AR serving -> task:diffusion-augmented-ar
task:diffusion-lm-ar-delta-recycle -> method:a2d (2610.41574, 2026-10-07)
  when AR→blockwise semi-continuous DLM conversion (SC-dLLM; not A2D / not JustOPD / not Lafa) -> method:sc-dllm
  when resolution-lifted policy optimization / shared completion-fiber potential (ReLPO; not ForkGRPO / not A2D / not JustOPD) -> method:relpo
  when insert/delete Levenshtein post-train on a masked dLLM (not lookahead-edit LED / not AR-delta recycle) -> method:levenshtein-edit-dlm
  when GRPO unmask/retain/remask policy on a frozen dLLM (ReMaRL; not AR-delta recycle / not TDLM / not ForkGRPO) -> method:remar
  when full-block unbiased ELBO for masked dLLM post-train (SEBO; not AR-delta recycle) -> method:sebo
  when LoRA-only AR to masked DLM conversion (BYOD; not a weight-delta recycle) -> method:byod
  when cross-budget self-distillation for masked dLLMs (HiLo-RD) -> method:hilo-rd
  when unified discrete-diffusion cross-paradigm OPD (NLD-Uni) -> method:nld-uni
  when temporal self-conditioning inside a frozen masked dLLM (TDLM) -> method:tdlm
  when dLLM unmasking-schedule distillation (dSpark) -> method:dspark
  when denoising token credit assignment for dLLM RL (DTCA) -> method:dtca
  when masked dLLM lookahead-edit SFT (LED; not AR-delta recycle) -> method:led
  when calibration-free dLLM quantization (not AR-delta recycle) -> method:soloq
  when aligning text-to-image diffusion or flow models with rewards -> task:posttrain-diffusion
  when curriculum RL for a discrete diffusion LM (canvas anneal), not AR-delta recycle -> method:canvasanneal
  when lossless multi-token / diffusion-augmented AR serving -> task:diffusion-augmented-ar
  when single-turn dense math/code Pass@1 RLVR -> task:math-code-rl-dense
  when continuous diffusion language model pretrain (self-conditioning / SemiCat), not AR-delta recycle -> task:continuous-diffusion-lm-pretrain
  when AR→discrete-dLLM on-policy distillation (JustOPD), not a weight-delta recycle -> method:justopd
  when 16x DLM-vs-AR pretrain compute gap under ELBO vs exact likelihood -> paper:dlm-ar-compute-gap
  when dLLM RL that forks from high-entropy intermediate states (ForkGRPO) -> method:forkgrpo
task:pixel-diffusion-pretrain -> method:representation-guidance (2610.12978, 2026-10-13)
  when Wiener-informed decoding / trainable Wiener path for pixel-space flow (WiD) -> method:wid
  when Schedule-Free / LR decay instead of constant-LR EMA for large diffusion -> method:schedule-free-diffusion
  when aligning text-to-image diffusion or flow models with rewards -> task:posttrain-diffusion
  when continuous diffusion language model pretrain (not pixel DiT) -> task:continuous-diffusion-lm-pretrain
  when recycle an AR post-training weight delta onto a converted dLLM -> task:diffusion-lm-ar-delta-recycle
task:posttrain-diffusion -> method:diffusion-opsd (2611.40610, 2026-08-27) + method:self-opd (2611.40610, 2026-08-28)
  when flow post-train as representation distribution matching (FlowRDM; not DiffusionOPSD default / not DiffusionART) -> method:flowrdm
  when calibrated reward-extrapolation multi-teacher OPD of flow-matching (CARE-OPD-flow; not prefix-replay CARE-OPD / not DiffusionOPSD default) -> method:care-opd-flow
  when weight-free dominance-volume multi-reward on a DiffusionNFT host (Harmony; not DiffusionOPSD default) -> method:harmony
  when online few-step diffusion RL via positive/negative distribution matching (DiffusionPOND; not FewStepRL host port / not DiffusionOPSD default) -> method:diffusionpond
  when on-policy endpoint-distillation of remaining velocity from frozen full rollouts (VaRL; not DiffusionOPSD default / not SERF) -> method:varl
  when prefix-sparse diffusion OPD / step-1 prefix editing rollouts (PrefixOPD; not DiffusionOPSD default / not Self-OPD) -> method:prefixopd
  when simple endpoint reward finetuning / re-noise endpoints then regress velocity (SERF; not DiffusionOPSD default) -> method:serf
  when instantaneous trajectory distribution matching for diffusion RL (iTDM; not DiffusionOPSD default) -> method:itdm
  when endpoint-only fake-score DMD for few-step distill (eDMD; not DiffusionOPSD default) -> method:edmd
  when code-as-privilege video OPSD (PhysOPSD; not DiffusionOPSD default) -> method:physopsd
  when few-step average-velocity diffusion RL (FewStepRL; not DiffusionOPSD default) -> method:fewsteprl
  when few-step shadow-posterior RL (Shadow Posterior Matching; not DiffusionOPSD default / not FewStepRL) -> method:shadow-posterior-matching
  when RL post-training in diffusion transformers is activation steering -> paper:diffusion-rl-is-steering
  when intrinsic distribution matching / EMA moment constraint on DMD (IDM) -> method:idm
  when likelihood-free RL fine-tune of diffusion/flow policies (DoobPO) -> method:doobpo
  when distributional regularization for diffusion/flow reward FT (DFR) -> method:dfr
  when Schedule-Free / LR decay vs EMA (not reward alignment) -> method:schedule-free-diffusion
  when semantic-span-bounded GRPO prompt rewriting for T2I (SCOPE) -> method:scope-t2i
  when online diffusion RL via attention routing (RPO; not score-function noise) -> method:rpo
  when aggregation-first reward tilting for diffusion RL (~12× fewer GPU-hrs vs DiffusionNFT / Flow-GRPO-Fast) -> method:diffusionart
  when recycle an AR post-training weight delta onto a converted dLLM (not image/flow alignment) -> task:diffusion-lm-ar-delta-recycle
  when flow-model RL via proximal velocity matching (~100 updates vs Flow-GRPO ~4k) -> method:mend
  when lossless multi-token / diffusion-augmented AR serving, not image-policy alignment -> task:diffusion-augmented-ar
  when training a stable video reward model / rubric-guided RM PO -> method:rewardverse
  when pixel-space DiT / flow-matching image pretrain (Representation Guidance) -> task:pixel-diffusion-pretrain
  when continuous diffusion language model pretrain (not image/flow alignment) -> task:continuous-diffusion-lm-pretrain
  when dLLM RL that forks from high-entropy intermediate states (ForkGRPO) -> method:forkgrpo
  when signed advantages + Lagrange velocity-drift budget for flow RL (SIFR) -> method:sifr
task:4bit-peft-quantization -> method:aqlora-q (2608.23816, 2026-08-26) + method:autoqra (2602.22268, 2026-08-26)
  when forward-only block-spectral phone specialists (FuRA-S; not AQLoRA-Q default) -> method:fura-s
  when NVFP4 data-flow LoRA on Blackwell consumer GPUs (PACT; not Actor-then-Critic) -> method:pact-nvfp4-lora
task:diffusion-augmented-ar -> method:uno (2610.31819, 2026-09-08)
  when acceptance-aligned diffusion streaming / in-model speculative RLVR (DStreamer; not Uno default / not S3R) -> method:dstreamer
  when KL-recovery MTP gradient / Soft-MTP (not serving) -> method:soft-mtp
  when branch-parallel OPD for speculative drafters (SpecOPD; not serving) -> method:specopd
  when multi-draft OPD for parallel diffusion drafters (MDraft) -> method:mdraft
  when speculative diffusion is not lossless AR speculative decoding -> paper:speculative-diffusion-tradeoffs
  when target regeneration shrinks draft-training objective gains -> paper:target-regeneration
  when DStill block-diffusion speculative drafting distillation -> method:dstill
  when acceptance-weighted speculative decoding losses (D-PAL) -> method:d-pal
  when causal self-recursion MTP without auxiliary heads (ECHO) -> method:echo-mtp
  when aligning text-to-image diffusion or flow models with rewards -> task:posttrain-diffusion
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when speculative draft co-train inside long-context RL (separate draft), not diffusion-augmented AR -> task:frontier-rl-posttrain-stack
  when input-heavy agentic / KV-compressed CED MoE serving -> task:input-heavy-agentic-moe-serving
  when curriculum RL for a discrete diffusion LM (canvas anneal), not AR serving -> task:posttrain-diffusion
task:full-lowbit-finetune -> method:gradcodes (2612.12170, 2026-09-01)
  when discrete binary/ternary updates without FP master (DUET; not GradCodeS default / not Sparse-BitNet) -> method:duet
  when block-local N:M mask discovery (BLADE; not GradCodeS default / not Quartet-II) -> method:blade
  when closed-loop teacher steering for quantized agents (SteerDistill; not GradCodeS default) -> method:steerdistill
  when train native SwiGLU gate as top-k FFN router (SGA-Sparse) -> method:sga-sparse
  when forward-only block-spectral phone specialists (FuRA-S; mixed adapter OK) -> method:fura-s
  when message-passing post-training quantization that does not commit a block before neighbors (MPQ) -> method:mpq
  when QAT recovery via self-generated trajectories (Right On Q) -> method:right-on-q
  when E8-QAT 2-bit QAT with implicit lattice codebooks -> method:e8-qat
  when ultra-low-bit QAT recovery via on-policy reverse-KL (OnlineQAT) -> method:onlineqat
  when memory must fit a 4-bit stack but a mixed-precision adapter at inference is acceptable -> task:4bit-peft-quantization
  when native FP4 forward/backward hardware training from scratch -> task:fp4-hardware-training
  when quality LoRA on 24GB without a fully quantized checkpoint constraint -> task:lora-quality-tuning
task:full-param-memory-efficient-pretrain -> method:scale (2611.33951, 2026-08-26)
  when activation-fitted QR projection for 24GB RLVR (PocketRL / ActGRA; not SCALE subspace / not LoGRA random sketches) -> method:pocketrl
  when principal-random subspace Muon with linear rank reallocation (DRAM; not SCALE / not PMRC) -> method:dram
  when Factored One-sided Adam-Moment SOAP (FOAM; not SCALE subspace) -> method:foam
  when in-backward MoE expert updates (Sonar-MoE; not SCALE subspace) -> method:sonar-moe
  when coupled-state replay for MoE adaptation memory (DuplexTune) -> method:duplextune
  when Adam second-moment pooling (AdamPM) -> method:adampm
  when drift-aware streaming k-PCA GaLore-family low-rank LLM training (Ori) -> method:ori
  when losslessly compressed GPU train tensors (LCT Huffman) -> method:lct
  when 4-bit AdamW optimizer-state quantization in preconditioner space (ZIP-SR) -> method:zip-sr
  when 4-bit EMA optimizer-state dithering (BReD; not SCALE subspace / not ZIP-SR) -> method:bred
  when Nyström-sketched SOAP preconditioners / linear optimizer memory (Clean / Q-Clean) -> method:clean
  when low-rank gradient sketches + predicted-KL step control for RL memory -> method:logra
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when ternary abs-max column-wise one-sparse optimizer for full-param LLM FT -> method:taco
  when native FP4 forward/backward hardware training from scratch -> task:fp4-hardware-training
  when quality LoRA on 24GB without a fully quantized checkpoint constraint -> task:lora-quality-tuning
  when mixed-precision scaling law for which pass to keep high precision (not optimizer-state memory) -> method:mixed-precision-scaling
  when structure-aware Muon on Monarch-factored weights (not SCALE subspace) -> method:monarch-muon
  when subspace Muon with residual correction (PMRC / SMRC) -> method:pmrc
task:lora-quality-tuning -> method:lr-matters-lora (2612.11733, 2026-08-26)
  when scale and placement dominate PEFT method and precision under a consumer-GPU budget (not rsLoRA + LR sweep) -> paper:peft-scale-placement
  when LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default) -> paper:lora-rlvr-rank-collapse
  when K-FAC low-curvature sequential PEFT (CurvDelta / CurvLoRA; not rsLoRA + LR sweep) -> method:curvdelta
  when frozen activation-derived basis plus layer scalars (SCALAR; not rsLoRA + LR sweep) -> method:scalar-peft
  when gate-projection binary-mask deletion (Deletion Tuning; not rsLoRA + LR sweep) -> method:deletion-tuning
  when stage-specific LoRA SFT/RL spectral updates (Stage-LoRA; not rsLoRA + LR sweep) -> method:stage-lora
  when Kronecker PEFT with quadratic rank (SaMA; not rsLoRA + LR sweep) -> method:sama
  when LoRA Stiefel landing / Muon-style ProLand (not rsLoRA + LR sweep) -> method:proland
  when simplex-projected LoRA rank allocation after a short warm-up (SimplexLoRA) -> method:simplex-lora
  when task format / LR confound in LoRA vs full FT (not rsLoRA + LR sweep) -> paper:lora-task-format
  when LoRA initialization for robust asymmetric learning rates (not rsLoRA + LR sweep) -> method:lora-init-asymmetric
  when norm-guided PEFT for reasoning-intensive tasks (NormTune) -> method:normtune
  when MuPACE Muon for LoRA (meta-learned global step size) -> method:mupace
  when block-wise Toeplitz adaptation (ToPA; not rsLoRA + LR sweep) -> method:topa
  when rank measures of fine-tuning updates need a noise baseline -> paper:rank-noise-baseline
  when stacking independently trained LoRA adapters / sequential skill add without an inference router -> task:lora-skill-composition
  when dynamic tangent LoRA branch via residual-gradient SVD (not rsLoRA + LR sweep) -> method:dt-lora
  when two-stage residual-gradient complementary LoRA (ReGRA) -> method:regra
task:lora-skill-composition -> method:read-lora (2609.31600, 2026-09-28)
  when streaming LoRA expert discovery / metadata-free (SLED-LoRA; not READ composition) -> method:sled-lora
  when single-adapter quality LoRA / rsLoRA + LR sweep rather than stacking adapters -> task:lora-quality-tuning
  when memory must fit a 4-bit PEFT stack -> task:4bit-peft-quantization
  when instruct FT under a behavioral-drift budget / layer-selective freeze of instruct models rather than LoRA composition -> task:instruct-sft-alignment
  when deployed checkpoint must stay NF4/INT4/MXFP4 with no high-precision adapter -> task:full-lowbit-finetune
task:parameter-efficient-fine-tuning -> method:lr-matters-lora (2612.11733, 2026-08-26) + method:aqlora-q (2608.23816, 2026-08-26)
  when scale and placement dominate PEFT method and precision under a consumer-GPU budget (not rsLoRA + LR sweep) -> paper:peft-scale-placement
  when LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default) -> paper:lora-rlvr-rank-collapse
  when K-FAC low-curvature sequential PEFT (CurvDelta / CurvLoRA; not LoRA quality default) -> method:curvdelta
  when frozen activation-derived basis plus layer scalars (SCALAR; not LoRA quality default) -> method:scalar-peft
  when gate-projection binary-mask deletion (Deletion Tuning; not LoRA quality default) -> method:deletion-tuning
  when stage-specific LoRA SFT/RL spectral updates (Stage-LoRA; not LoRA quality default) -> method:stage-lora
  when Kronecker PEFT with quadratic rank (SaMA; not LoRA quality default) -> method:sama
  when LoRA Stiefel landing / Muon-style ProLand rather than LoRA quality default -> method:proland
  when simplex-projected LoRA rank allocation after a short warm-up (SimplexLoRA) -> method:simplex-lora
  when instruct FT under a behavioral-drift budget / layer-selective freeze of instruct models rather than LoRA quality -> task:instruct-sft-alignment
  when stacking independently trained LoRA adapters / sequential skill add without an inference router -> task:lora-skill-composition
  when preference-conditioned jointly trained per-objective LoRA GRPO (LambdaMix; not LoRA quality default) -> method:lambdamix
task:posttrain-attention-sparsification -> method:sas (2612.10052, 2026-09-14)
  when window-boundary adaptive KV refresh during RLVR (RefMem; not SAS gated budget) -> method:refmem
  when MiniMax Sparse Attention 2 / shared-KV MQA + Index Branch + MagiSparse (not SAS gated budget / not OpenAttention / not INTRA) -> method:minimax-sa2
  when on-policy discrete hybrid layer selection (FlashMorph2; not SAS gated budget) -> method:flashmorph2
  when HiSA hidden-dimension RoPE QK sparsity from scratch (not SAS gated budget) -> method:hisa-rope
  when interleaved scatter/gather static sparse attention (INTRA) -> method:intra
  when sparse attention with a one-token tail proxy (OpenAttention) -> method:openattention
  when forward-dense backward-sparse attention for long-context fine-tuning (LazyFlash) -> method:lazyflash
  when dumped corpus ≫ window -> task:long-context-prompt-offload
  when linear-time architecture from scratch (SSM / Mamba) -> task:linear-time-sequence-modeling
  when lossless multi-token / diffusion-augmented AR serving -> task:diffusion-augmented-ar
  when GitHub issue to patch / SWE harness -> task:software-engineering-agent-harness
  when input-heavy agentic / KV-compressed CED MoE serving -> task:input-heavy-agentic-moe-serving
task:mechanistic-interpretability-dictionaries -> method:sasa (2606.06333, 2026-08-26) + method:circuitsteer (2608.05732, 2026-08-26) + method:fega (2607.24645, 2026-08-26)
task:sae-circuits -> method:circuitsteer (2608.05732, 2026-08-26)
task:sae-effect-geometry -> method:fega (2607.24645, 2026-08-26)
task:training-data-attribution -> method:magic (2504.16430, 2026-09-01)
  when surface-form-robust gradient attribution for instruction data (CIGA) -> method:ciga
  when mix-ratio search or replacing an open pretrain mix -> task:open-data-recipe
  when SAE dictionaries, circuits, or effect geometry -> task:mechanistic-interpretability-dictionaries
  when factory process / experiments-as-code / lineage -> task:industrial-model-building
  when output-layer-gradient data selection for SFT/RL (cheaper LESS/GradAlign features) -> method:lesser
task:agent-continual-learning -> method:aclarena (2611.34703, 2026-09-23)
  when trust-region constrained self-distillation (TRSD; not LoRA experts / not ACLArena) -> method:trsd
  when gate-projection binary-mask deletion (Deletion Tuning; not LoRA experts) -> method:deletion-tuning
  when streaming LoRA expert discovery / metadata-free (SLED-LoRA; not ACLArena / not READ) -> method:sled-lora
  when file-based coding-agent memory via async OPD (CAMP-II; not LoRA experts) -> method:camp-ii
  when nested sparsity for scalable pretraining and continual learning (NESTOR) -> method:nestor
  when off-policy merging / donor-checkpoint grafting instead of OPSD for continual learning -> method:off-policy-grafting
  when single-turn math Pass@1 -> task:math-code-rl-dense
  when async stragglers -> task:agentic-async-rl
  when outcome-only AppWorld -> task:outcome-only-long-horizon-agent-rl
  when production engine -> task:frontier-rl-posttrain-stack
  when SWE issue-to-patch loop -> task:software-engineering-agent-harness
  when continual synthetic self-distillation of small / on-device models (SDFT ICL rewrite fails) -> method:synthself
  when recurrent textual harness for agentic continual learning (backward-revise retrieved reflections) -> method:reharness
  when chronological pretraining knowledge / specialists that need fewer update steps -> method:specialists-learn-faster
  when quota MixRL + tri-buffer sampling for agentic skill add (Maco-RL; not LoRA experts) -> method:maco-rl
  when SFT forgets less at lower LR and batch (Tune for Retention) -> paper:tune-for-retention
task:agentic-async-rl -> method:sao (2612.02058, 2026-08-26)
  when multi-orchestration GRPO pool / D-UCB orchestration curriculum (MORL; not async stragglers / not Iris / not CANOPY) -> method:morl
  when end-to-end NVFP4/MXFP8 async RL with SR at weight-sync (not async stragglers / not TRACE / not BF16+SR) -> method:e2e-lowprec-rl
  when dense BF16 anchor plus sparse consecutive-step deltas (CoRoll; not async stragglers / not NeMo-DCR) -> method:coroll
  when sampler-side transport KL / HCT (Transport KL; not async stragglers / not TRACE / not Grace) -> method:transport-kl
  when BCE critic + proximal value smoothing (PAC; not async stragglers / not Actor-then-Critic) -> method:proximal-actor-critic
  when off-policy hindsight distillation of teacher GRPO traces (OPHD; not async stragglers / not live reverse-KL OPD) -> method:ophd
  when refresh vs reweight for lag vs engine discrepancy / leak from top-K logp (Grace; not async stragglers / not TRACE / not DLC) -> method:grace
  when observation-masked GRPO / veil latest-obs update (VeilGRPO; not async stragglers / not CANOPY coverage) -> method:veilgrpo
  when adaptive env-pool / academic-compute terminal RL (TMin; not async stragglers / not CodeMidas factory) -> method:tmin
  when original Gradient-Aware Scheduling coupling / record behavior logp then clip (GAS replication; not a method) -> paper:gradient-aware-scheduling
  when sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not async stragglers / not RSC) -> method:seqsc
  when train the sampler not the trainer / replay hidden states logits routing (Sampler Replay; not async stragglers / not TRACE) -> method:sampler-replay
  when all-fail GRPO splice salvage (SPLICE; not async stragglers) -> method:splice
  when quota MixRL + tri-buffer sampling for agentic skill add (Maco-RL; not async stragglers) -> method:maco-rl
  when shared-Gumbel sampler/trainer token substitution (Gumbel Substitution; not async stragglers) -> method:gumbel-substitution
  when Neyman task budgets plus watershed forks (Weir; not async stragglers) -> method:weir
  when reverse-KL score centering for async/off-policy IS (RSC; not async stragglers / not DLC) -> method:rsc
  when critic-free single-rollout async RL (FlashREINFORCE; not async stragglers) -> method:flashreinforce
  when colocated on-policy GPU reclaim (TIDE; not async stragglers) -> method:tide
  when state-contrast RL for multi-turn tool hallucination (StateAlign; not async stragglers) -> method:statealign
  when multi-turn RL mainly error recovery / long-horizon, not per-step quality -> paper:multi-turn-rl-budget
  when decision-plane RL for executable actions (RLiD), not async stragglers -> method:rlid
  when group-relative actor-critic bootstrap then single-rollout GAE (Li2SAO) -> method:li2sao
  when discrepancy-lag correction of sampler/trainer mismatch (DLC) -> method:dlc
  when environment-task rollout scheduling under a finite budget (EnvSched) -> method:envsched
  when turn-scale advantage plus turn-level IS (MPO), not async stragglers -> method:mpo
  when harness scaling / train through a factorized harness space (Harness Scaling) -> method:harness-scaling
  when stateful data-centric agentic RL / SQL env isolation (BIRD-RL) -> method:bird-rl
  when calibrated MCP rollout budgets / Discord harness tests (BRACE) -> method:brace
  when Qwen3.8-Flash-Next long-horizon agentic RL systems (FlashNext-RL) -> method:flashnext-rl
  when async SWE RL co-design baseline / overfit-on-small-pool (Arctic-SWE) -> method:arctic-swe
  when windowed interaction RL for autonomous MLE agents (MLExpert / WIRL) -> method:mlexpert
  when multi-session agentic RL (compaction / subagent forking; session-aware advantages) -> method:mosaic
  when sampler-anchored KL least-squares without IS clipping (KLPO) -> method:klpo
  when coupled policy-side IS and advantage-staleness TD correction (COPC) -> method:copc
  when lossless (no-staleness) overlap of GRPO/OPD gradient computation with rollout -> method:thundersyncrl
  when build an agent rather than train a policy -> task:software-engineering-agent-harness
  when outcome-only long-horizon agent RL (coverage / anti-drift), not async stragglers -> task:outcome-only-long-horizon-agent-rl
  when train a live-web multi-hop search agent (SFT-RL climbing), not async stragglers -> task:web-search-agent-rl
  when production post-train stack (SGLang / Megatron / LoRA RL / OPD), not the async algorithm -> task:frontier-rl-posttrain-stack
  when agentic RSI / routing-harness post-train, not async stragglers -> task:agentic-rsi-routing-posttrain
  when adaptive sampling until ≥1 correct on math/code prompts, not tool stragglers -> task:math-code-rl-dense
  when privileged self-OPD then retire to RL (ALFWorld/WebShop), not async stragglers -> task:outcome-only-long-horizon-agent-rl
  when data/env construction for coding-agent RL from source code -> task:coding-agent-rl-environment-construction
  when diagnose which multi-turn tool calls are trainable (nested sampling / contextual bandit) -> method:critical-state-rl
  when distill optimized-harness behaviors into weights under a fixed target harness -> task:harness-distillation
  when multi-stage agent capability stacking / continual learning -> task:agent-continual-learning
  when category see-saw on heterogeneous SWE RL -> task:swe-agent-category-expert-rl
  when Actor-then-Critic IS-aligned critic rather than async stragglers -> method:pact
  when structural credit split for tool-call vs natural-language-summary tokens, not async stragglers -> task:tool-agent-segment-credit
  when CEM-style critic-free RFT from replay when group rollouts are impractical (stateful sandboxes) -> method:ftw
  when unified EventLog lifecycle library for tool-using LLM agents (not the async algorithm) -> method:agenttune
  when replace IS weight ρ by ρ^α to hit a target ESS (TETPO) -> method:tetpo
  when INT4 KV-cache async RLVR rollouts with INT8 sink/recent protection -> method:kv4-rl
  when async single-rollout SWE recipe (Muon + token-avg loss + truncated IS) -> method:muon-lh-rl
task:agentic-rsi-routing-posttrain -> method:neohorse-1 (2612.14010, 2026-09-09)
  when multi-objective harness RSI via evolving Pareto frontier + NavSkill (NavRSI; not routing-guided OPD) -> method:navrsi
  when blackbox-observation SFT-first RSI (Sage Evolve; not routing-guided OPD / not J-Zero) -> method:sage-evolve
  when criteria exposure / verifier leakage in embodied RSI -> paper:criteria-exposure
  when first-vs-last RSI comparisons mislead on web-search (RHI) -> paper:rhi-web-search
  when frozen-weight 7-layer search harness RSI (SearchEvo; not routing-guided OPD) -> method:searchevo
  when RSI-Craft post-train env gym (RSI-Dojo; not routing-guided OPD) -> method:rsi-dojo
  when harness scaling / train through a factorized harness space (Harness Scaling) -> method:harness-scaling
  when alternating harness+policy optimization (Self-HPO), not routing-guided OPD -> method:self-hpo
  when build a SWE / issue-to-patch harness rather than post-train from routing traces -> task:software-engineering-agent-harness
  when variable environment latency / async stragglers, not RSI routing post-train -> task:agentic-async-rl
  when outcome-only long-horizon agent RL (AppWorld coverage / anti-drift or rubric credit) -> task:outcome-only-long-horizon-agent-rl
  when train a live-web multi-hop search agent (SFT-RL climbing) -> task:web-search-agent-rl
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when single-teacher text distillation without a routing harness -> task:student-distillation
  when token-efficient Pi harness mechanisms from auto-research, not routing-harness OPD -> task:agent-harness-runtime
  when regularized harness RSI with a frozen backbone, not routing-guided OPD -> method:rrsi
  when distill optimized-harness behaviors into weights under a fixed target harness -> task:harness-distillation
  when recursive self-rewrite of a research-agent harness, not routing-guided OPD -> method:aide2
  when harness curriculum as a non-stationary bandit over failure-pattern arms -> method:activesaddler
task:all-zero-verifier-groups -> method:verigate (2612.14890, 2026-08-26)
  when hindsight process RM / full-trajectory scoring mask (HPRM; not PICO / not TIPS / not VeriGate) -> method:hprm
  when nearest-verified-program SFT on failed GRPO rollouts (Repair Witnesses; not PICO / not GRAFT / not SPLICE) -> method:repair-witnesses
  when all-fail GRPO splice salvage (SPLICE; not PICO / not GRAFT) -> method:splice
  when draft-then-act all-fail salvage (TRACE-GRPO; not PICO / not GRAFT / not SPLICE / not method:trace) -> method:trace-grpo
  when policy-compatible joint decoding when all rollouts fail (PICO) -> method:pico
  when hindsight-to-foresight distillation when verifier groups are silent (SRD) -> method:srd
  when escaping the RLVR zero-advantage trap with recursive calibrated problem synthesis -> method:magicbeanstalk
  when outcome-only RL inducing process supervision / generative PRMs (TIPS) -> method:tips
task:coding-agent-rl-environment-construction -> method:codemidas (2609.22068, 2026-09-21)
  when adaptive online task rewrite from traces (ArtRL; not CodeMidas source-only / not TMin / not RTE) -> method:artrl
  when recursive task evolution / skill+state grafting (RTE; not CodeMidas source-only / not ProgramGen / not TMin) -> method:rte
  when forward+reverse env factory from real repos (ProgramGen; not CodeMidas source-only / not ProgramGym from-scratch) -> method:programgen
  when adaptive env-pool / academic-compute terminal RL (TMin; not CodeMidas factory / not T1 / not TerminalHorizon) -> method:tmin
  when tool-centric env synthesis from MCP traces (ToolSpace; not the source-code env factory) -> method:toolspace
  when history-guided SWE trajectory collection (SWE-Trail; not the env factory) -> method:swe-trail
  when controllable synthetic tool-use env scaling (SynthAPI) -> method:synthapi
  when error-targeted RL for terminal-agent misbehaviors (MiRL) -> method:mirl
  when stateful data-centric agentic RL / SQL env isolation (BIRD-RL) -> method:bird-rl
  when compute-optimal agentic RL env/task/trajectory allocation (not the env factory) -> method:agentic-rl-data-scaling
  when evolving SWE trajectory filters (MetaCurate), not env construction from source -> method:metacurate
  when scalable SWE issue synthesis from historical bug fixes (SWE-at-Scale) -> method:swe-at-scale
  when programmatic checker exists and sparse outcome RL is the protocol (AppWorld TGC) -> task:outcome-only-long-horizon-agent-rl
  when variable environment latency / async stragglers -> task:agentic-async-rl
  when GitHub issue to patch / SWE harness -> task:software-engineering-agent-harness
  when production post-train stack rather than env construction -> task:frontier-rl-posttrain-stack
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when category see-saw on heterogeneous SWE RL (already-executable tasks) -> task:swe-agent-category-expert-rl
  when mechanism-first stateful tool envs (not OSS source) -> task:mechanism-grounded-agentic-rl-env
  when from-scratch program reproduction envs / Program-Agent (not issue-to-patch, not OSS source factory) -> method:programgym
  when long-horizon terminal-agent data engine / pre-completed work detection (TerminalHorizon) -> method:terminalhorizon
  when fork RL rollouts from the agent's own failure states (ReTerm / recovery training) -> method:reterm
task:cross-tokenizer-opd -> method:cross-tokenizer-opd (2611.21020, 2026-10-07)
  when OPD for agentic coding / offline cached teacher (SWE-OPD; not the 1:1 bake-off) -> method:swe-opd
  when common-support distillation for cross-tokenizer knowledge transfer (CSD) -> method:csd
  when trace-bridged self-distillation when teacher logp is missing (not 1:1 coverage) -> method:bridged-self-distill
  when credit alignment after chunk correspondence for cross-tokenizer OPD (CAST) -> method:cast
  when same-tokenizer single-teacher matching distillation -> task:student-distillation
  when privileged same-size gold teacher OPSD -> task:privileged-teacher-opsd
  when OPD used for safety alignment / backdoor transfer risk -> paper:opd-safety-backdoor
task:data-free-self-evolution -> method:j-zero (2612.00577, 2026-08-31)
  when needs-driven synthesizer then OPD then GRPO after one 1024-problem cold-start (SENS; not J-Zero default / not OPSE) -> method:sens
  when zero-data on-policy self-evolution / synthesizer GRPO plus privileged OPSD of self-written hints (OPSE; not J-Zero default) -> method:opse
  when adaptive task refresh for zero-data multimodal RSI (A-RSI) -> method:a-rsi
  when on-policy self-training from self-generated QA pairs (no external teacher or labeled set) -> method:op-self-training
  when zero-data long-context RL from self-proposed tasks (LongZero) -> method:longzero
  when zero-natural-data self-play pretraining from random init (generator proposes UTM programs) -> task:zero-natural-data-self-play-pretrain
  when seed-grounded synthetic single-stage pretraining from Wikipedia/Wikibooks seeds -> task:synthetic-single-stage-pretrain
  when unlabeled existing math problems with majority-vote pseudo-solutions -> task:label-free-reasoner-posttrain
  when test-time adaptation on unlabeled queries -> task:label-free-test-time-reasoner
task:direct-preference-alignment -> method:olmo-3 (2612.02061, 2026-08-26)
  when single-pair delta-learning generator bias in DPO -> paper:delta-learning-limits
  when preference-optimization vocabulary collapse from common-mode hidden offsets (ECHO) -> paper:echo-vocab-collapse
  when DPO hyperparameter landscape and transfer across scale -> paper:dpo-hp-landscape
task:distill-reasoner-verifier -> method:opdvr (2608.24696, 2026-08-27)
task:fp4-rl-train-rollout-alignment -> method:trace (2612.02058, 2026-10-07) + method:triage (2612.02058, 2026-10-07)
  when end-to-end NVFP4/MXFP8 RL with stochastic rounding at weight-sync (not TRACE/TRIAGE default / not BF16+SR / not Fair Cast) -> method:e2e-lowprec-rl
  when sampler-side transport KL / HCT (Transport KL; not TRACE/TRIAGE default / not Grace / not Gumbel) -> method:transport-kl
  when refresh vs reweight for lag vs engine discrepancy / leak from top-K logp (Grace; not TRACE/TRIAGE default / not DLC) -> method:grace
  when sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not TRACE/TRIAGE default / not RSC) -> method:seqsc
  when train the sampler not the trainer / replay hidden states logits routing (Sampler Replay; not TRACE/TRIAGE default / not Gumbel) -> method:sampler-replay
  when shared-Gumbel sampler/trainer token substitution (Gumbel Substitution; not TRACE/TRIAGE default) -> method:gumbel-substitution
  when stochastic rounding on FP32→BF16 RLVR shadow (BF16+SR; not TRACE/TRIAGE default) -> method:bf16-sr
  when symmetric residual-corrected FP4 MoE RL (MoeResQ; not TRACE/TRIAGE default) -> method:moeresq
  when discrepancy-lag correction of sampler/trainer mismatch (DLC) -> method:dlc
  when unbiased fp32 to bf16 export of the served copy (Fair Cast) -> method:fair-cast
  when end-to-end MXFP8 RL train-rollout grid matching on Blackwell -> method:mxfp8-rl
  when rounding-location alignment between inference and train for RL (not NVFP4 QAT) -> method:rounding-align-rl
  when rounding-location alignment between inference and train for RL (not NVFP4 QAT) -> method:rounding-align-rl
  when native NVFP4 RL execution alignment (miniTE) -> method:minite
  when native FP4 forward/backward hardware training from scratch, not RL train–rollout mismatch -> task:fp4-hardware-training
  when single-turn dense math/code Pass@1 RLVR -> task:math-code-rl-dense
  when MoE/VL RLVR loss rather than FP4 train–rollout alignment -> task:math-code-rl-moe
  when production post-train stack rather than FP4 RL numerics -> task:frontier-rl-posttrain-stack
  when INT4 KV-cache async RLVR rollouts with INT8 sink/recent protection (not NVFP4 train–rollout mismatch) -> method:kv4-rl
task:instruct-sft-alignment -> method:olmo-3 (2612.02061, 2026-08-26) + method:nemotron-cascade-2 (2603.19220, 2026-08-26)
  when gradient-norm spike rewrite/filter at the data source (Content Clipping; not OLMo-3 default) -> method:content-clipping
  when trust-region constrained self-distillation (TRSD; not DCO / not InstructReplay / not OLMo-3 default) -> method:trsd
  when assistant-turn replay during factual FT (InstructReplay; not DCO / not OLMo-3 default) -> method:instructreplay
  when LoRA-probe SFT data selection (SFTProbe) -> method:sftprobe
  when steering-vector residual-stream hook in SFT/distill (SV-Training) -> method:sv-training
  when leverage of a weight update across SFT / RL / DPO; bf16 freeze without fp32 master -> paper:weight-update-leverage
  when SFT sample weighting by contribution and diversity with a prior regularizer (DRIVE) -> method:drive-ft
  when evolving SWE trajectory filters (MetaCurate) -> method:metacurate
  when sycophancy is established at SFT not DPO (Don't Blame The Preferences) -> paper:sycophancy-from-sft
  when SFT forgets less at lower LR and batch (Tune for Retention) -> paper:tune-for-retention
  when post-training tunes a pretrained cue-routing circuit (sycophancy heads) -> paper:posttrain-cue-routing
  when agentic automated SFT data research (proportion / prune / repair / replace / synthesize) -> method:autosft
  when symbolically generated deduction mix (Lead into Gold; not OLMo-3 / not AutoSFT) -> method:lead-into-gold
  when skill-conditioned teacher rollouts then SFT (AutoMaster / Skill-FT; not AutoSFT mix research) -> method:automaster
  when SFT-free RL-only domain adaptation from a base model (OnePO / HuatuoGPT-3) -> method:onepo
  when in-language (L2) reasoning SFT rather than general instruct -> task:multilingual-l2-reasoning-sft
  when 24GB quality LoRA rather than drift-budget instruct FT -> task:parameter-efficient-fine-tuning
  when on-policy parameter update direction SFT (OPSFT) -> method:opsft
task:label-free-reasoner-posttrain -> method:u-opsd (2611.20691, 2026-08-28)
  when spectral calibration of unsupervised RLVR advantages (SpeCal) -> method:specal
  when majority-vote unsupervised RLVR collapse from cross-task coupling -> paper:unsupervised-rlvr-collapse
task:label-free-test-time-reasoner -> method:ttpo (2608.27448, 2026-08-28)
  when multiple-solution test-time RL that breaks the frequency conflict (MS-TTRL) -> method:ms-ttrl
task:math-code-rl-dense -> method:cispo (2612.14065, 2026-08-26)
  when verifier-free think/stop self-distillation (SkipStop; not Pass@1 CISPO / not When2Think / not LoCo) -> method:skipstop
  when weight-space programming is format/termination repair, not a GRPO substitute (WSP) -> paper:wsp-vs-grpo
  when granularity-decoupled privileged OPD then RLVR (DIGE; not Pass@1 CISPO / not VISTA) -> method:dige
  when train expected success under a distribution over test-time sampling budgets (BDRL; not Pass@1 CISPO / not ES-reasoning) -> method:bdrl
  when concave power utilities for multi-objective RL (PowerRL; not Pass@1 CISPO / not Harmony / not CorrGRPO) -> method:powerrl
  when intra-group consensus reward plus extrinsic outcome (CaIR; not Pass@1 CISPO / not ExpDis / not ROAM-GRPO) -> method:cair
  when gradient-norm spike rewrite/filter at the data source (Content Clipping; not Pass@1 CISPO / not ARG / not AGN) -> method:content-clipping
  when stop until both outcomes + predictable baseline (stopped-sum; not Pass@1 CISPO / not NGU / not ThinkPrior) -> method:stopped-sum
  when variance-aware GSPO sequence clip from group reward std (VA-SPO; not Pass@1 CISPO / not GAPO / not skipped VASPO) -> method:va-spo
  when asymmetric reread / outcome-gated reread credit (ARG; not Pass@1 CISPO / not Cliff / not GMTS) -> method:arg
  when adaptive group number against endogenous forgetting (AGN; not Pass@1 CISPO / not TAR / not endogenous-forgetting-rl) -> method:agn
  when off-policy hindsight distillation of teacher GRPO traces (OPHD; not Pass@1 CISPO / not live reverse-KL OPD) -> method:ophd
  when critical batch size / prompt vs rollout GRPO CBS (CBS-GRPO; not Pass@1 CISPO / not two-clocks) -> method:cbs-grpo
  when competence-aware mixed-outcome selection + error-targeted intermediates (CASE; not MagicBeanStalk / not NGU / not Pass@1 CISPO) -> method:case
  when sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not Pass@1 CISPO / not RSC) -> method:seqsc
  when Thompson-sampled GRPO prompt curriculum / zero-variance groups (TSC; not NGU / not ThinkPrior / not Pass@1 CISPO) -> method:tsc-grpo
  when train the sampler not the trainer / replay hidden states logits routing (Sampler Replay; not TRACE / not Gumbel / not Pass@1 CISPO) -> method:sampler-replay
  when nearest-verified-program SFT on failed GRPO rollouts (Repair Witnesses; not Pass@1 CISPO / not PICO / not GRAFT) -> method:repair-witnesses
  when activation-fitted QR projection for 24GB RLVR (PocketRL / ActGRA; not Pass@1 CISPO / not SCALE) -> method:pocketrl
  when three-signal fusion of verifier + teacher discrepancy + teacher adaptation (MOPA; not Pass@1 CISPO / not OPDVR) -> method:mopa
  when endogenous forgetting in on-policy RL / successful-trajectory replay (not Pass@1 CISPO / not TAR diversity replay) -> paper:endogenous-forgetting-rl
  when attention process RM mixed into GRPO/GPG/DAPO (APRM; not TIPS / not Pass@1 CISPO) -> method:aprm
  when SAE-guided token credit on GRPO/GSPO (SAEPO; not GMTS |E·ω| / not CreditFilter) -> method:saepo
  when entropy-rank token keep-mask on DAPO/GRPO (CreditFilter; not GMTS |E·ω|) -> method:creditfilter
  when LoRA RLVR rank collapse / structure over scale (not rsLoRA + LR sweep / not CISPO default) -> paper:lora-rlvr-rank-collapse
  when hint-augmented GRPO via residual activation steering (ASH; not Pass@1 CISPO / not H2R / not Guided-RLVR / not SV-Training) -> method:ash
  when reverse-KL score centering of regularized IS (RSC; not Pass@1 CISPO) -> method:rsc
  when critic-free single-rollout async RL (FlashREINFORCE; not Pass@1 CISPO) -> method:flashreinforce
  when likelihood-gated on-policy RLVR / drop old-policy logp (LGPO; not Pass@1 CISPO) -> method:lgpo
  when trait hitchhiking / non-targeted trait drift under GRPO (not Pass@1 CISPO) -> paper:trait-hitchhiking
  when AI-designed RLVR scaffolds / AutoScaffold (not Pass@1 CISPO / not RGPO GT-rationale) -> method:autoscaffold
  when verifiable RL misalignment / reward-context shortcuts (not Pass@1 CISPO) -> paper:verifiable-rl-misalignment
  when margin-credit token reweight of GRPO advantages (MCPO; not Pass@1 CISPO) -> method:mcpo
  when dense Monte-Carlo process rewards vs outcome GRPO at matched tokens -> paper:dense-rewards-grpo
  when coverage collapse / APMD reference resets in post-train PG -> paper:coverage-collapse-reference-resets
  when adaptive entropy-sparing length control (AES; not Pass@1 CISPO) -> method:aes
  when local continue-vs-conclude length control (LoCo; not Pass@1 CISPO) -> method:loco
  when recoverable RLVR frontier / one-shot restage (ReSI-Math; not Pass@1 CISPO) -> method:resi-math
  when factored ability-difficulty RLVR scheduler (FADE) -> method:fade
  when group-dependent rewards / Team-GRPO (alpha=+1; not Pass@1 CISPO) -> method:team-grpo
  when RLVR sharpens existing paths rather than internal error probes -> paper:rlvr-sharpens
  when RLVR ID derivation collapses to brute-force under OOD -> paper:not-all-reasoning-generalizes
  when scramble-order CoT causality reward (CRoS) -> method:cros
  when steering-vector advantage-repair on all-wrong GRPO groups (SV-Training) -> method:sv-training
  when sequence confidence-aligned RL (SCARL) -> method:scarl
  when hierarchical hint-based reward for math RLVR (H2R) -> method:h2r
  when pass@1 vs pass@k no-free-lunch under RLVR -> paper:rlvr-no-free-lunch
  when steering-token exploration for RLVR (Guided-RLVR) -> method:guided-rlvr
  when conformal adaptive GRPO group size (C-GRPO; not Pass@1 CISPO) -> method:c-grpo
  when offline BAMDP GRPO rollout allocation (AdaRoll-GRPO) -> method:adaroll-grpo
  when policy-compatible joint decoding when all rollouts fail (PICO; not Pass@1 default) -> method:pico
  when policy-intrinsic exploration then self-distill (SEPO) -> method:sepo
  when rollout-agreement reward on verified-correct GRPO traces (RoAR) -> method:roar
  when budgeted strong-verifier audits on low-pass GRPO groups (Hack-Audit / LB) -> method:hack-audit
  when sign law for entropy drift under sampler mismatch -> paper:sign-law-entropy-rlvr
  when intervention-certified / sigma-weighted SFT-RL amplification gate -> paper:intervention-certified
  when Stabilized Selective Scalable Actor-Critic (S3AC), not Pass@1 -> method:s3ac
  when gradient-informed filtering of distillation tokens inside distillation-augmented RL (GIFT) -> method:gift
  when mix-policy RL under expert prefix guidance with selective rollback (MOER) -> method:moer
  when direction-aware token credit from reward-model gradients (DATC) -> method:datc
  when causal bounds / intervention-aware CoT monitorability (not Pass@1) -> paper:monitorability-causal
  when retry-aware policy optimization for RLVR (ReAPO) -> method:reapo
  when sharpness-aware RLVR against distribution sharpening (Flat-RLVR) -> method:flat-rlvr
  when exact-KL prefix importance-ratio clipping (EPIC) -> method:epic
  when unsupervised post-training for CoT monitorability -> method:monitorability-trainable
  when predicting detectable reward-hacking onset before an RL run (SimHack) -> paper:simhack
  when on-policy verifier audit collapse as the policy masters one conjunct -> paper:on-policy-audit-collapse
  when activation-space steering exploration for RLVR (ASE) -> method:ase
  when sparse RL relaxation for LLM reasoning (SpaRLax / soft-CoT) -> method:sparlax
  when reward misspecification vs CoT monitorability -> paper:reward-misspecification-cot
  when adaptive replay for RLVR reasoning diversity (TAR) -> method:tar-rlvr
  when sparse prefix probes then redistributed GRPO credit (ProbePO) -> method:probe-po
  when what RL brings to reasoning (sparse decision replace) -> paper:what-rl-brings
  when what outcome RL buys (finishing / reliability / rarely reach) -> paper:outcome-rl-buys
  when GRPO vs rejection-sampling FT controlled comparison -> paper:grpo-vs-rft
  when anatomy of off-policy PG (IS / KL / baselines) -> paper:off-policy-pg-anatomy
  when short-window RLVR via concurrent verifiable problems (CCR) -> method:ccr
  when embedding-space directional exploration / anchored noise (EDEN) -> method:eden
  when baselines and score centering under regularized importance sampling -> paper:score-centering-pg
  when rollout-level drop of high-probability positive-advantage traces (GRPODropout) -> method:grpodropout
  when novelty-rewarded explorer policies distilled into a student without novelty (ExpDis) -> method:expdis
  when semifactual prompt-stability token credit on a GRPO host (SCAPO) -> method:scapo
  when two-branch alpha-divergence sequence kernel instead of IS clip (ReSPO) -> method:respo
  when hindsight-to-foresight distillation when verifier groups are silent (SRD) -> method:srd
  when adaptive ground-truth rationale scaffolding for sparse-reward RLVR (RGPO / GA-GRPO) -> method:rgpo
  when exploration-preserving advantage shaping (surprisal + pass rate) for RLVR -> method:exppo
  when low-rank gradient sketches + predicted-KL step control for RL memory -> method:logra
  when outcome-only long-horizon interactive agent RL -> task:outcome-only-long-horizon-agent-rl
  when train asynchronous RL for a tool-use policy -> task:agentic-async-rl
  when train a live-web multi-hop search agent (SFT-RL climbing) -> task:web-search-agent-rl
  when Pass@K / coverage / no-backward rather than Pass@1 -> task:passk-reasoning-coverage
  when olympiad-style natural-language proofs / IMO TTC rather than Pass@1 -> task:olympiad-math-posttrain
  when in-language (L2) reasoning SFT rather than Pass@1 -> task:multilingual-l2-reasoning-sft
  when multimodal VL prompt scaffolding (not dense text Pass@1) -> task:mllm-rl-prompt-curriculum
  when critic-free PMD / Bellman telescoping RLVR (not CISPO default) -> method:bpo
  when Actor-then-Critic IS-aligned critic after axiomatic token credit (not CISPO default) -> method:pact
  when multi-stage agent capability stacking / continual learning -> task:agent-continual-learning
  when structural credit split for tool-call vs natural-language-summary tokens (not Pass@1) -> task:tool-agent-segment-credit
  when MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement, not Pass@1 default) -> method:cis-rl
  when asymmetric entropy×sign exploration credit (not CISPO default, not first-mistake Cliff) -> method:eapo
  when multi-model / all-fail group salvage by peer trajectory exchange (not Pass@1 default) -> method:graft
  when length-scaling tax under RLVR; route solved prompts to EMA OPD -> method:lsd
  when branchy RLVR token cost; hindsight-divergence prefix reuse -> method:hdl
  when multi-reward GRPO aggregation (Pearson covariance or density-aware) -> task:multi-reward-rlvr
  when cancellation-aware off-policy response mask (absolute token log-ratios) -> method:carm
  when MCMC / Metropolis–Hastings projection sampling of expert traces then ordinary SFT (not CISPO default) -> method:sampling-sft
  when catastrophic strategy collapse in RLVR (coach prompting + strategy-balancing heads) -> method:mesh-learning
  when on-policy parameter update direction SFT (OPSFT), not Pass@1 RLVR -> method:opsft
  when trajectory-aware policy optimization (state-distribution gap at long horizon) -> method:tapo
  when generalized PPO via f-divergence trust-region geometry (not CISPO default) -> method:gppo
  when unified regression from offline demos plus on/off-policy rollouts (CBPO) -> method:cbpo
  when escaping the RLVR zero-advantage trap with recursive calibrated problem synthesis -> method:magicbeanstalk
  when fast and faithful RL rollouts via self-sparse speculative decoding (not the Pass@1 loss) -> method:s3r
  when outcome-only RL inducing process supervision / generative PRMs (TIPS) -> method:tips
  when Neyman prefix resampling μ(s)∝d(s)σ(s) via a prefix replay buffer (VSR) -> method:vsr
  when target-ESS tempered IS (TETPO) rather than Pass@1 CISPO -> method:tetpo
  when rollout batch size vs sqrt-LR rule; two clocks of progress vs failure -> paper:two-clocks-rlvr
  when NO-THINK-mode GRPO gains that reactivate THINK-mode behavior -> paper:thinking-leakage
  when fixed-budget RLVR trades test-time scaling for in-budget accuracy (budget internalization) -> paper:budget-internalization
  when routed off-mode GRPO diversity (ROAM-GRPO; not Pass@1 CISPO) -> method:roam-grpo
  when single-rollout token credit via causal vs hindsight JSD (HP-RLVR) -> method:hp-rlvr
  when scale RLVR EMA beta with eta so eta/(1-beta) stays in a safe regime -> method:rlvr-momentum
task:math-code-rl-moe -> method:sapo (2612.14253, 2026-08-26)
  when variance-aware GSPO sequence clip from group reward std (VA-SPO; not SAPO default / not GAPO / not skipped VASPO) -> method:va-spo
  when sequence-level score centering / optional-stopping mean-one running ratio (SeqSC; not SAPO default / not RSC) -> method:seqsc
  when two-stage OT baseline + budget-neutral token credit (TACE; not SAPO default) -> method:tace
  when exact-KL prefix importance-ratio clipping (EPIC) -> method:epic
  when MoE bidirectional high-k then distill-back OPD (MoEvolve) -> method:moevolve
  when hierarchical routing control for agentic RL on MoE (operation-type experts) -> method:hierarchical-moe-routing-control
  when single-turn dense math/code Pass@1 RLVR -> task:math-code-rl-dense
  when MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement, not SAPO default) -> method:cis-rl
  when cancellation-aware off-policy response mask (absolute token log-ratios) -> method:carm
  when multi-reward GRPO aggregation (Pearson covariance or density-aware) -> task:multi-reward-rlvr
task:mechanism-grounded-agentic-rl-env -> method:vhd-play (2609.27321, 2026-09-24)
  when source-code coding RL envs -> task:coding-agent-rl-environment-construction
  when AppWorld coverage -> task:outcome-only-long-horizon-agent-rl
  when async stragglers -> task:agentic-async-rl
task:mllm-finegrained-perception-rl -> method:vision-rl2 (2609.19745, 2026-09-21)
  when latent reward landing field from cross-modal geometry (Gaze-RL; not RoI / Vision-RL2) -> method:gaze-rl
  when cycle GRPO coupling region understanding and localization (CycleGRPO) -> method:cyclegrpo
  when online adaptive prompt selection / teacher scaffolding for image/VL GRPO -> task:mllm-rl-prompt-curriculum
  when video annotation-as-rollout / fine-grained video perception RL -> task:rl-video-mllm
  when single-turn dense text math/code Pass@1 RLVR -> task:math-code-rl-dense
  when MoE/VL RLVR loss rather than region proposal -> task:math-code-rl-moe
  when MLLM privileged OPSD with textual spatial guidance from synthetic scenes (not crop-zoom teachers) -> method:where-opd
task:mllm-rl-prompt-curriculum -> method:eps-prompt-scaffolding (2609.15051, 2026-09-15)
  when variance-aware GSPO sequence clip from group reward std (VA-SPO; not prompt scaffolding / not SAPO / not GAPO) -> method:va-spo
  when latent reward landing field from cross-modal geometry (Gaze-RL; not prompt scaffolding) -> method:gaze-rl
  when video annotation-as-rollout / fine-grained video perception RL -> task:rl-video-mllm
  when single-turn dense text math/code Pass@1 RLVR -> task:math-code-rl-dense
  when MoE/VL RLVR loss rather than prompt curriculum -> task:math-code-rl-moe
  when outcome-only long-horizon agent RL (coverage / anti-drift or rubric credit) -> task:outcome-only-long-horizon-agent-rl
  when region-level RL / fine-grained MLLM perception (not prompt scaffolding) -> task:mllm-finegrained-perception-rl
task:multi-reward-rlvr -> method:corrgrpo (2612.11922, 2026-10-02) + method:dara (2611.09634, 2026-10-02)
  when concave power utilities for multi-objective RL (PowerRL; not Pearson/density aggregation / not Harmony) -> method:powerrl
  when calibrated reward-extrapolation multi-teacher OPD of flow-matching (CARE-OPD-flow; not Pearson/density aggregation / not prefix-replay CARE-OPD) -> method:care-opd-flow
  when weight-free dominance-volume multi-reward RL (Harmony; not Pearson/density aggregation) -> method:harmony
  when partial-order likelihood over Pareto rankings (POLPO; not Pearson aggregation) -> method:polpo
  when two-stage OT baseline + budget-neutral token credit (TACE) -> method:tace
  when grader-noise coefficient-set calibration on rubric GRPO (SetGRPO) -> method:setgrpo
  when gated-auxiliary projection so auxiliaries cannot reverse the primary (CONCUR) -> method:concur
  when priority-preserving primary/auxiliary advantage fusion (PAPO) -> method:papo
  when group Pareto-dominance reuse of conflict-filtered rollouts (GPDPO) -> method:gpdpo
  when reward-specific token-level credit (leave-one-out verifier replay; MRTPO) -> method:mrtpo
  when single-turn dense math/code Pass@1 RLVR (one verifier reward, not multi-reward aggregation) -> task:math-code-rl-dense
  when MoE/VL RLVR loss rather than multi-reward aggregation -> task:math-code-rl-moe
  when MoE/VL RLVR train–infer engine mismatch (calibrated IS on log-odds displacement) -> method:cis-rl
  when cancellation-aware off-policy response mask (absolute token log-ratios) -> method:carm
  when outcome-only long-horizon interactive agent RL -> task:outcome-only-long-horizon-agent-rl
  when lexicographic priority multi-objective OPD from reward-specialist teachers (not scalarized multi-reward RL) -> method:lmopd
  when protocol-level rubric grouping so criteria cannot compensate (not Pearson/density aggregation) -> method:prorubric
  when preference-conditioned per-objective LoRA GRPO (LambdaMix; not Pearson/density aggregation) -> method:lambdamix
task:multilingual-l2-reasoning-sft -> method:tiny-aya-l2-thinker (2609.10445, 2026-09-14)
  when open pretrain mix / Dolma-3 recipe -> task:open-data-recipe
  when general chat / instruct SFT without L2 language fidelity -> task:instruct-sft-alignment
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when olympiad-style natural-language proofs / IMO TTC -> task:olympiad-math-posttrain
  when teachable prefixes + recoverability verification against Teacher Drift (TOPSD; not L2 SFT) -> method:topsd
task:olympiad-math-posttrain -> method:nemotron-imo-gold (2609.10712, 2026-09-11)
  when textbook-study RL / BookNavigator (not IMO TTC default / not RLM) -> method:booknavigator
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when general chat / instruct SFT -> task:instruct-sft-alignment
  when choosing the Nemotron 3 Ultra / frontier MoE architecture -> task:pretrain-moe-frontier
task:outcome-only-long-horizon-agent-rl -> method:canopy (2612.14890, 2026-09-04)
  when hindsight process RM / full-trajectory scoring mask (HPRM; not CANOPY coverage / not TIPS / not VeriGate) -> method:hprm
  when progress-aware partial-rollout curriculum from execution feedback (PACE; not CANOPY coverage / not ReTerm / not method:pace) -> method:pace-curriculum
  when multi-orchestration GRPO pool / D-UCB orchestration curriculum (MORL; not CANOPY coverage / not SAO) -> method:morl
  when adaptive online task rewrite from traces (ArtRL; not CANOPY coverage / not CodeMidas / not TMin) -> method:artrl
  when off-policy hindsight distillation of teacher GRPO traces (OPHD; not CANOPY coverage / not live reverse-KL OPD) -> method:ophd
  when BCE critic + proximal value smoothing (PAC; not CANOPY coverage / not Actor-then-Critic) -> method:proximal-actor-critic
  when reasoning-induced action lock-in / reconsideration marker (ReActOPSD; not CANOPY coverage / not ActionOPD / not PivotOPD) -> method:reactopsd
  when robot-use LLM RL / tree-structured curriculum + staged context annealing (Neso; not CANOPY coverage / not TD-MPC2) -> method:neso
  when observation-masked GRPO / veil latest-obs update (VeilGRPO; not CANOPY coverage / not RECAP / not SuffiCE) -> method:veilgrpo
  when adaptive env-pool / academic-compute terminal RL (TMin; not CANOPY coverage / not CodeMidas factory) -> method:tmin
  when adaptive OPD for multi-turn agents / prefix replay of teacher histories (AdaOPD; not CANOPY coverage / not CARE-OPD) -> method:adaopd
  when deferred summarization + suffix-compatibility local reward (SuffiCE; not CANOPY coverage / not FoldGRPO / not RECAP) -> method:suffice
  when short-horizon lookahead at teacher-student action disagreements (LookAheadOPD; not CANOPY coverage / not Delta-OPD) -> method:lookaheadopd
  when progress-aware FKL/RKL from answer-readiness (Delta-OPD; not CANOPY coverage / not LookAheadOPD) -> method:progress-aware-opd
  when graph-grounded skill evolution without extra LLM generation (G-Skill; not CANOPY coverage / not ACE playbook) -> method:g-skill
  when preregistered TreeOPSD replication / posterior vs clipped TreePO -> paper:treeopsd-replication
  when all-fail GRPO splice salvage (SPLICE; not GRAFT / not Harness-S / not CANOPY coverage) -> method:splice
  when draft-then-act all-fail salvage (TRACE-GRPO; not CANOPY coverage / not SPLICE / not method:trace) -> method:trace-grpo
  when prefix-replay OPD (CARE-OPD; not CANOPY coverage / not CARE-PO) -> method:care-opd
  when RL with verifiable beliefs / simulator posterior commit-vs-continue (RLVB; not CANOPY coverage) -> method:rlvb
  when behavior-distortion compaction RL (RECAP; not CANOPY coverage) -> method:recap
  when action-only distill with empty think block / CoT-proxies (CoT-Proxy; not CANOPY coverage) -> method:cot-proxy
  when hide student thoughts from the OPD teacher / tail-only reverse-KL (Muted Distillation; not CANOPY coverage) -> method:muted-distillation
  when Neyman task budgets plus watershed forks (Weir; not CANOPY coverage) -> method:weir
  when black-box NL consult then privileged OPSD+RL (COPD; not CANOPY coverage) -> method:copd
  when skill-conditioned teacher rollouts then SFT (AutoMaster; not CANOPY coverage) -> method:automaster
  when reverse-KL score centering for off-policy agent IS (RSC; not CANOPY coverage) -> method:rsc
  when experience-calibrated OPD for multi-turn agents (ECOD; not CANOPY coverage) -> method:ecod
  when Experience-Handoff RL of ACE actor/reflector/curator (ACE-RL; not CANOPY coverage) -> method:acerl
  when state-contrast RL for multi-turn tool hallucination (StateAlign; not CANOPY coverage) -> method:statealign
  when AI-designed RLVR scaffolds / AutoScaffold (not CANOPY coverage) -> method:autoscaffold
  when verifiable RL misalignment / reward-context shortcuts (not CANOPY coverage) -> paper:verifiable-rl-misalignment
  when failure-only LCS action-sequence OPD (LCS-OPD; not CANOPY coverage) -> method:lcs-opd
  when environment-calibrated command-only OPSD (ECOS; not CANOPY coverage) -> method:ecos
  when controllable tool-call efficiency / anchored reference budget (CARE-PO) -> method:care-po
  when mine discarded GRPO checkpoints via HCN+LAD (Agentic-OPD; not coverage) -> method:agentic-opd
  when sibling-harness rescue of all-fail GRPO groups (Harness-S; not CANOPY coverage) -> method:harness-s
  when multi-view OPSD of skill memory (MDSkill; not AppWorld coverage) -> method:mdskill
  when subgoal-graph privileged OPSD (SGR-OPSD) -> method:sgr-opsd
  when decision-plane RL for executable actions (RLiD) -> method:rlid
  when tree Root/Branch allocator plus sibling/observation-group advantages (TSBPO) -> method:tsbpo
  when critical-step OPSD for agents (SCOPE; not Fisher SCOPE-OPSD, not T2I SCOPE) -> method:scope-agent-opsd
  when pairwise + rubric-criteria curriculum for non-verifiable domains (RcRL) -> method:rcrl
  when inactive rubric recovery (Teacher for unreachable, Critic for saturated; RuACT) -> method:ruact
  when capability-aware policy+rubric co-evolution (CoCA) -> method:coca
  when reward-adaptive co-evolution of policy and rubric (RACE) -> method:race-rubric
  when continuation-sharing action-value calibration (ConCal) -> method:concal
  when rubric precision objective against coverage-only verbosity (FORK; not ForkGRPO) -> method:fork-precision
  when progress-aware advantage shaping / Agentic Reference Graph (ProAS) -> method:proas
  when turn-scale advantage plus turn-level IS (MPO) -> method:mpo
  when when fine-grained process credit helps vs hurts (video-edit horizon) -> paper:credit-helps-hurts
  when conflict-aware joint RL and distillation (CORD) -> method:cord
  when effect-marginal policy optimization for long-horizon agents (EMPO) -> method:empo
  when Self-Credit agentic RL credit assignment (intra-group citation rescaling) -> method:self-credit
  when TrajEvolve hindsight credit assignment / trajectory evolution -> method:trajevolve
  when AtomSD self-distillation for agents (procedural atoms) -> method:atomsd
  when success-preserving agentic OPD overshoot (SPOD), not AppWorld coverage -> method:spod
  when just-in-time rubric training harness (HarnessRL), not CANOPY coverage -> method:harnessrl
  when tree-aware posterior self-distillation for long-horizon agent RL (TreeOPSD) -> method:treeopsd
  when Lean4 multi-level process rewards for SWE/terminal agent RL (Lean4AgenticRL) -> method:lean4-agentic-rl
  when executable oracle continuations from policy-reached states (SERO) -> method:sero
  when variable environment latency / async stragglers, not sparse-outcome coverage -> task:agentic-async-rl
  when the problem is context folding of a long tool trajectory, not the RL signal -> task:long-horizon-tool-agent
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when build an agent loop rather than train a policy -> task:software-engineering-agent-harness
  when production engine (rewind, sandbox, remote, TUI) -> task:agent-harness-runtime
  when train a live-web multi-hop search agent (SFT-RL climbing) -> task:web-search-agent-rl
  when production post-train stack rather than sparse-outcome coverage -> task:frontier-rl-posttrain-stack
  when agentic RSI / routing-harness post-train, not AppWorld coverage -> task:agentic-rsi-routing-posttrain
  when noisy pairwise preference labels (PLC-DPO), not outcome-only agent RL -> task:direct-preference-alignment
  when data/env construction for coding-agent RL from source code -> task:coding-agent-rl-environment-construction
  when multi-stage agent capability stacking / continual learning -> task:agent-continual-learning
  when multi-turn agent OPD at pivotal early mistakes (prevent reverse-KL + recover forward-KL) -> method:pivotopd
  when act-first / reason-later multi-turn OPD (inverse dynamics + async full-response distill) -> method:actfirst-opd
  when branchy RLVR token cost; hindsight-divergence prefix reuse -> method:hdl
  when per-state shrinkage of step-level advantage for agentic RL (GiGPO-style groups) -> method:adastep
  when structured planning/subtask credit + local-context distillation for long-horizon agents -> method:scad
  when learning rubric rewards for rubric-based RL (vacuous credit) -> method:metarubric
  when hierarchical MoE routing control during agentic RL (operation-type experts) -> method:hierarchical-moe-routing-control
  when state-grounded on-policy distillation for multi-turn agents (matched interaction state, not student CoT) -> method:state-opd
  when matched-context group policy optimization (pairwise credit on sibling agent rollouts) -> method:mcgpo
  when hindsight-guided tree exploration and turn-level credit for multi-turn LLM agents -> method:treehca
  when branch-and-resample OPD at uncertain / teacher-disagreement tokens (protocol-boundary repair) -> method:branchopd
  when protocol-level rubrics so criteria cannot compensate (ProRubric) -> method:prorubric
  when Neyman prefix resampling on GiGPO-style agent groups (VSR) -> method:vsr
  when fork RL rollouts from the agent's own failure states (ReTerm) -> method:reterm
  when privileged representation OPSD after GRPO (PR-OPD / invisible advantage) -> method:pr-opd
  when action-level OPD without teacher token probabilities -> method:actionopd
  when single-rollout token credit via causal vs hindsight JSD (HP-RLVR) -> method:hp-rlvr
  when self-distillation methods vs GRPO on agent benches (no consistent win) -> paper:agentic-self-distill-reality
  when multi-turn RL mainly error recovery / long-horizon, not per-step quality -> paper:multi-turn-rl-budget
task:passk-reasoning-coverage -> method:es-reasoning (2610.39295, 2026-08-31)
  when train expected success under a distribution over test-time sampling budgets (BDRL; not ES-reasoning / not Pass@1 CISPO) -> method:bdrl
  when intra-group consensus reward plus extrinsic outcome (CaIR; not ES-reasoning / not ExpDis / not ROAM-GRPO) -> method:cair
  when group-dependent coverage rewards / Team-GRPO (not ES-reasoning) -> method:team-grpo
  when routed off-mode GRPO diversity (ROAM-GRPO; not ES-reasoning) -> method:roam-grpo
  when pass@1 vs pass@k no-free-lunch under RLVR -> paper:rlvr-no-free-lunch
task:privileged-teacher-opsd -> method:vista (2612.00577, 2026-08-31)
  when granularity-decoupled privileged OPD then RLVR (DIGE; not gold-solution VISTA) -> method:dige
  when black-box teacher locates earliest wrong step then placebo-calibrated self-teacher (MinCPSD; not gold-solution VISTA / not RC-OPD / not Air-OPD) -> method:mincpsd
  when reasoning-induced action lock-in / reconsideration marker + action continuation (ReActOPSD; not VISTA / not ActionOPD / not PivotOPD) -> method:reactopsd
  when routing-preserving IS for MOPD (VISTA-MOPD; not gold-solution VISTA) -> method:vista-mopd
  when zero-data on-policy self-evolution / synthesizer GRPO plus privileged OPSD of self-written hints (OPSE; not VISTA / not J-Zero default) -> method:opse
  when training-free residual-stream offset after privileged OPSD (OPSD Recentering; not VISTA / not NSD / not Steer-Teacher / not TRA) -> method:opsd-recentering
  when time-reversal OPD for Video-LLMs (TROD; not gold-solution VISTA / not PhysOPSD / not OraRL) -> method:trod
  when privileged teachers as thinking switches / reverse alignment (TRA; not VISTA / not NSD / not Steer-Teacher) -> method:teacher-reversal-alignment
  when OPSD does not require verified privileged info / incorrect expert traces still help -> paper:opsd-incorrect-pi
  when more informed RAG teachers, less reliable OPD (gold evidence vs answer-only) -> paper:privileged-opd-rag
  when termination-aware OPSD / stop-continue plus repetition unlikelihood (TA-OPSD) -> method:ta-opsd
  when MLLM crop-filter privileged OPSD (VisAlloc; not gold-solution VISTA / not Where-OPD) -> method:visalloc
  when OPSD without GT via self-generated problem briefs (B-OPSD; not bootstrapped BOPD) -> method:b-opsd
  when code-as-privilege video OPSD (PhysOPSD; not gold-solution VISTA) -> method:physopsd
  when bootstrapped OPSD then OPD (BOPD; not gold-solution VISTA) -> method:bopd
  when environment-calibrated command-only OPSD (ECOS; not gold-solution VISTA) -> method:ecos
  when reachability-aligned privileged self-distill (Self-Steered Reasoner; not successive scale racing) -> method:self-steered-reasoner
  when teachable prefixes + recoverability verification against Teacher Drift (TOPSD) -> method:topsd
  when teacher-evolution self-distillation (TESD) -> method:tesd
  when token-level multi-teacher adaptive OPSD (MTA-OPSD) -> method:mta-opsd
  when multi-mask selective self-distillation (MASS) -> method:mass-opsd
  when steered-teacher OPSD against reference hallucination / reconsideration suppression -> method:steer-teacher
  when stage-matched privileged OPSD for localize/reproduce/patch (SWE-Ladder) -> method:swe-ladder
  when multi-view privileged OPSD that reduces reference sensitivity (One Teacher, Many Views) -> method:multi-view-opsd
  when bidirectional preference OPSD so the teacher learns how to teach (TeachBack) -> method:teachback
  when privileged retrospective distillation without GT or verifier rewards (RSD) -> method:rsd
  when predicting privileged-information effectiveness for OPSD (KL / Δd_err protocol) -> paper:privileged-pi-effectiveness
  when progressive misalignment from benign recursive self-distillation -> paper:progressive-misalignment
  when gated RL policy-shift OPD using an intermediate teacher checkpoint (not gold-solution OPSD) -> method:waypoint-opd
  when rollout-free step-aligned privileged distillation of a reference solution (SAPD) -> method:sapd
  when hindsight-to-foresight distillation when verifier groups are silent (SRD) -> method:srd
  when privileged-context content (demo vs feedback vs rephrase) as OPSD drift, not a trainer -> method:privileged-context-drift
  when outcome-guided FKL/RKL OPSD with entropy prefix cutoff -> method:og-opsd
  when OPSD entropy overshoot (student entropy past the teacher; exemplar-guided + entropy-aware KL) -> method:e2-opsd
  when TSD calibration of teacher–student discrepancy during OPD (not teacher update) -> method:cal-opd
  when Adaptive Retirement of a privileged self-OPD teacher then pure agent RL -> task:outcome-only-long-horizon-agent-rl
  when privileged teacher co-evolves with the student (DCE) plus shorter verified rewrites (SRCL) -> method:dce-srcl
  when privileged OPSD gains collapse at scale; verified on-policy scaffolds -> method:oasis
  when MLLM privileged OPSD with textual spatial guidance from synthetic scenes (not crop-zoom teachers) -> method:where-opd
  when neighborhood expert privileged OPSD (frozen local perturbations) -> method:n-opsd
  when MCMC projection sampling of expert traces then ordinary SFT (not a privileged-teacher update) -> method:sampling-sft
  when adaptive iterative error-to-repair guidance for OPSD -> method:air-opd
  when root-cause diagnosis of the student's own failed reasoning then differentiated prefix/error distillation -> method:rc-opd
  when critique-conditioned privileged OPSD (teacher critiques then scores, not scoring-only) -> method:cc-opsd
  when hidden-state privileged OPSD after GRPO (PR-OPD / invisible advantage) -> method:pr-opd
  when system-prompt verbal regularization of a privileged teacher (VRSD) -> method:vrsd
  when self-distillation OOD: SDPO/OPSD gains largely do not transfer -> paper:self-distillation-ood
task:reasoning-rl-alignment -> method:cispo (2612.14065, 2026-08-26) + method:sapo (2612.14253, 2026-08-26)
  when NO-THINK-mode GRPO gains that reactivate THINK-mode behavior -> paper:thinking-leakage
task:student-distillation -> method:opd (2612.23878, 2026-08-26) + method:open-mopd (2611.34397, 2026-08-28)
  when sign-stratified |A_t| keep-mask on reverse-KL OPD (DSD; not global |A_t| ranking / not IER / not library TIDE) -> method:dsd
  when anti-OPD defense via student-conditioned signal decoupling (SASR; not a training method / not SP-OPD) -> paper:sasr-opd-defense
  when student continuation outcomes tilt teacher targets at Q2 prefixes (SCOUT-OPD; not OPD default / not SCOUT teacher RL) -> method:scout-opd
  when granularity-decoupled privileged OPD then RLVR (DIGE; not OPD default / not VISTA) -> method:dige
  when needs-driven synthesizer then OPD then GRPO after one cold-start (SENS; not OPD default / not J-Zero) -> method:sens
  when black-box teacher locates earliest wrong step then placebo-calibrated self-teacher (MinCPSD; not OPD default / not VISTA) -> method:mincpsd
  when safety-preserving token mask on OPD (SP-OPD; not OPD default / not OPSA) -> method:sp-opd
  when calibrated reward-extrapolation multi-teacher OPD of flow-matching (CARE-OPD-flow; not prefix-replay CARE-OPD / not CARE-PO / not Open-MOPD default) -> method:care-opd-flow
  when off-policy hindsight distillation of teacher GRPO traces (OPHD; not live reverse-KL OPD / not Rollout Reuse / not CARE-OPD) -> method:ophd
  when K-way restricted FKL + windowed rollouts / lagged sync (DWC; not Flash-OPD / not SH-OPD / not Sparse Teacher Support / not ResOPD) -> method:dwc
  when routing-preserving IS for MOPD (VISTA-MOPD; not gold-solution VISTA / not Open-MOPD default / not MOPD-Router) -> method:vista-mopd
  when style-gap adaptive OPD/SFT mix for medical VLMs (AdaOPD-style; not prefix-replay AdaOPD) -> method:adaopd-style-gap
  when adaptive OPD for multi-turn agents / prefix replay of teacher histories (AdaOPD; not CARE-OPD / not ReOPD) -> method:adaopd
  when time-reversal OPD for Video-LLMs (TROD; not OraRL / not PhysOPSD) -> method:trod
  when sampled-token OPD at decision forks + Bradley-Terry (FPD; not BranchOPD / not SAKI / not RouteOPD) -> method:fork-preference-distillation
  when progress-aware FKL/RKL from answer-readiness (Delta-OPD; not PivotOPD / not LookAheadOPD) -> method:progress-aware-opd
  when short-horizon lookahead at teacher-student action disagreements (LookAheadOPD; not Delta-OPD) -> method:lookaheadopd
  when privileged teachers as thinking switches / reverse alignment (TRA; not VISTA / not NSD) -> method:teacher-reversal-alignment
  when three-signal fusion of verifier + teacher discrepancy + teacher adaptation (MOPA; not Open-MOPD default / not OPDVR) -> method:mopa
  when more informed RAG teachers, less reliable OPD (gold evidence vs answer-only) -> paper:privileged-opd-rag
  when uniform merge then short full-vocab reverse-KL MOPD (Uni-MOPD; not Open-MOPD default / not BaC-MOPD) -> method:uni-mopd
  when prefix-replay OPD (CARE-OPD; not SWE-OPD / not CARE-PO) -> method:care-opd
  when action-only distill with empty think block / CoT-proxies (CoT-Proxy; not ActionOPD / not Muted Distillation) -> method:cot-proxy
  when branch-and-consolidate multi-teacher OPD of drifted specialists (BaC-MOPD; not Open-MOPD default) -> method:bac-mopd
  when verifier-grounded dense OPD via teacher implicit reward (VOPD; not OPDVR ReLU gating / not gold-solution VISTA) -> method:vopd
  when dual-branch strong/weak teacher contrast at student prefixes (cOPD; not COPD communicative OPD / not Open-MOPD) -> method:contrastive-opd
  when hide student thoughts from the OPD teacher / tail-only reverse-KL (Muted Distillation; not OPD-EOS) -> method:muted-distillation
  when convert the student to cross-token recurrence during OPD (Recurrent Student OPD; not ELR / not Concertina) -> method:recurrent-student-opd
  when reuse teacher GRPO traces as SFT/DPO instead of regenerating (Rollout Reuse; not live reverse-KL OPD) -> method:rollout-reuse
  when state-conditioned FKL/RKL OPD from student coverage of teacher top-p (State-KL OPD; not Cal-OPD / not AOPD) -> method:state-kl-opd
  when black-box NL consult then privileged OPSD+RL (COPD; not matching default / not ActionOPD) -> method:copd
  when skill-conditioned teacher rollouts then SFT (AutoMaster / Skill-FT; not matching default) -> method:automaster
  when MLLM crop-filter privileged OPSD (VisAlloc; not matching default / not Where-OPD) -> method:visalloc
  when which tokens / order / reverse-KL vanishing in OPD objectives -> paper:opd-token-order
  when VLM GSPO teachers then MOPD then MixRL (M3OPD-Reasoner; not Open-MOPD / not Reframe observation mix) -> method:m3opd-reasoner
  when OPD for agentic coding / offline cached teacher (SWE-OPD) -> method:swe-opd
  when shared-batch stochastic horizons OPD (SH-OPD; not Flash-OPD first-passage) -> method:sh-opd
  when experience-calibrated multi-turn teacher weights (ECOD; not matching default) -> method:ecod
  when OPD as a teacher-SFT backdoor propagation channel -> paper:opd-backdoor-propagation
  when pretraining optimizer gains do not transfer to short-horizon KL distill -> paper:optimizer-kl-distill
  when fold N teacher layers into a shared loop then FKL+CE (Concertina; not reverse-KL OPD) -> method:concertina
  when forward-KL from teacher's highest-prob vocab fraction (Sparse Teacher Support; not reverse-KL OPD) -> method:sparse-teacher-support
  when multi-agent communication as token-level OPSD credit (OPSD4MAS; not matching default) -> method:opsd4mas
  when on-policy mid-training distillation (OPMD-CPT; not post-train mechanism OPMD) -> method:opmd-cpt
  when bootstrapped OPSD then OPD (BOPD; not matching default) -> method:bopd
  when failure-only LCS action-sequence OPD (LCS-OPD; not matching default) -> method:lcs-opd
  when file-based coding-agent memory via async OPD (CAMP-II; not matching default) -> method:camp-ii
  when observation-aligned MOPD for VL agents (Reframe) -> method:reframe
  when DRO domain-mixture scheduling for multi-teacher OPD (RDS-MOPD) -> method:rds-mopd
  when mine discarded GRPO checkpoints via HCN+LAD (Agentic-OPD) -> method:agentic-opd
  when OPD train-inference mismatch / FP8 first-last BF16 -> paper:opd-train-infer-mismatch
  when prefix-20% overlap-gated α-divergence OPD (O2PD; not default reverse-KL) -> method:o2pd
  when parameter-prior MOPD (experts as trainable mixing coefficients; P2-MOPD) -> method:p2-mopd
  when failure profiling + branching-point reachability SFT (FPRT; not OPD matching) -> method:fprt
  when strong-to-weak OPD vs GRPO FLOPs (external teacher loses; self-GRPO + MOPD wins) -> paper:opd-grpo-flops
  when branch-parallel OPD for speculative drafters (SpecOPD; not text matching) -> method:specopd
  when (M)OPD IND consolidation vs OOD forgetting after RL -> paper:opd-ood-consolidation
  when observation-coordinated reverse/forward KL OPD (OC-OPD) -> method:oc-opd
  when Bernoulli token-prob matching OPD (high-confidence student tokens) -> method:bernoulli-opd
  when ordinal top-K OPD without probability values (O3PD) -> method:order-only-opd
  when knowledge-injection OPD under information asymmetry (APD) -> method:adaptive-policy-distill
  when evidence-paired document OPD against evidence bypass (EP-OPD) -> method:ep-opd
  when black-box step queries then SFT when the teacher hides CoT (Stepwise Querying) -> method:stepwise-querying
  when EMA teacher-student displacement replaces Muon momentum (Muon-RT) -> method:muon-rt
  when steering-vector residual-stream hook in SFT/distill (SV-Training) -> method:sv-training
  when adaptive teacher prefix splice for long-sequence OPD (ATI-OPD) -> method:ati-opd
  when calibrated multi-teacher OPD for dynamic MoE (C-MOPD) -> method:c-mopd
  when entropy-shape correlation predicts the OPD teacher (ESC) -> paper:opd-entropy-shape
  when teacher-guided geometric-mixture OPD rollouts (MPOPD) -> method:mpopd
  when unified discrete-diffusion cross-paradigm OPD (NLD-Uni; not text OPD default) -> method:nld-uni
  when rollout-free multi-task consolidation from domain-RL history (DoubleFree) -> method:doublefree
  when gradient-informed filtering of distillation tokens inside distillation-augmented RL (GIFT) -> method:gift
  when advantage-gated on-policy distillation (AOPD / when to follow the teacher) -> method:aopd
  when minimal-edit on-policy distillation for multimodal reasoning (Edit-OPD) -> method:edit-opd
  when frontier / learning-edge on-policy distillation for multi-turn agents (Frontier-OPD) -> method:frontier-opd
  when reverse-KL OPD statistical guarantees and coverage limits -> paper:reverse-kl-limits
  when hierarchical on/off-policy level for LLM agent distillation -> paper:hier-agent-distill
  when common-support distillation for cross-tokenizer knowledge transfer (CSD) -> method:csd
  when conflict-aware joint RL and distillation (CORD) -> method:cord
  when family-native reasoning traces when the teacher hides CoT (TraceForge) -> method:traceforge
  when capability-aware multi-teacher OPD (CA-MOPD) -> method:ca-mopd
  when synthesize data for OPD (Ask-to-Distill) -> method:ask-to-distill
  when projected distillation of failed student attempts into close correct targets -> method:projected-distillation
  when on-policy transition distillation (layer-to-layer logp increments) -> method:optd
  when adaptive pullback at OPD penalty jumps (AP-OPD) -> method:ap-opd
  when reward-free teacher repair for agentic OPD (R2S) -> method:r2s
  when native safety reuse via OPD (small-to-large safety pretrain transfer) -> paper:native-safety-opd
  when success-preserving agentic OPD overshoot (SPOD) -> method:spod
  when credit-aware tool-use OPD (ToolOPD) -> method:toolopd
  when contextual-digest takeover OPD (CD-OPD) -> method:cd-opd
  when recovery-aligned iterative layer prune via OPD (LOOP) -> method:loop-opd
  when trace-bridged self-distillation when teacher logp is missing -> method:bridged-self-distill
  when OPD learning vs forgetting / teacher-source retention (OPDArena) -> paper:opdarena
  when group-relative sequence credit for OPD (GR-OPD) -> method:gr-opd
  when relational / similarity OPD (SimOPD) -> method:simopd
  when on-policy mechanism distillation beyond output supervision (OPMD) -> method:opmd
  when Leader-Searcher-Answerer hierarchical OPD (MultiAgent-OPD) -> method:multiagent-opd
  when MoE bidirectional high-k then distill-back OPD (MoEvolve) -> method:moevolve
  when gated policy-shift OPD using an intermediate teacher checkpoint (Waypoint-OPD) -> method:waypoint-opd
  when OPD curriculum for long-horizon multimodal search (easy↔hard Refine) -> method:mmsearch-opd
  when training-free / forward-only fusion of same-base specialists -> method:training-free-opd
  when skill-decoupled OPD for unified VLMs (SCOPED) -> method:scoped
  when bilevel learned token weights from post-update validation loss (MetaOPD) -> method:metaopd
  when probability-space token keep-mask that downweights low-low tokens (DIAL-OPD) -> method:dial-opd
  when offline initial-student rollouts instead of live on-policy sampling (Semi-OPD) -> method:semi-opd
  when multi-teacher OPD via teacher-minus-base logit shifts (Delta-MOPD) -> method:delta-mopd
  when ultra-low-bit QAT recovery via on-policy reverse-KL (OnlineQAT) -> method:onlineqat
  when rollout-free step-aligned privileged distillation of a reference solution (SAPD) -> method:sapd
  when OPD vanishing learning signals / larger-scale teacher plateaus -> paper:opd-vanishing-signals
  when reverse-KL OPD transfers compositional skill but not new facts -> paper:opd-skill-not-knowledge
  when cross-tokenizer OPD (strict 1:1 coverage / student-selected top-16 shared-vocab reverse-KL) -> task:cross-tokenizer-opd
  when negative-policy rollouts complement teacher OPD when overlap is low -> method:np-opd
  when safety-preserving token mask / SP-OPD (not poison-ASR warning / not small-to-large safety reuse) -> method:sp-opd
  when OPD used for safety alignment / backdoor transfer risk -> paper:opd-safety-backdoor
  when MOPD vs tuned off-policy SFT/Soft-KD confound (training design / GPU-hour cost) -> paper:rethink-mopd
  when SMC / sequence-level power distillation from a frozen teacher (one generation) -> method:oppd
  when difficulty-gated mixing of OPD teacher signal with GRPO outcome reward -> method:diffgate
  when RL-train the teacher on fixed student prefixes then freeze before distillation (prepare-then-freeze) -> method:prep-opd
  when adaptive per-trajectory OPD rollout horizon via first-passage of low teacher–student compatibility -> method:flash-opd
  when unbiased full-vocab reverse-KL under sparse Top-k / sampled-token OPD payloads (tail residualization) -> method:resopd
  when privileged OPD TSD calibration (residual discrepancy during OPD, not teacher retirement) -> method:cal-opd
  when Adaptive Retirement of a privileged self-OPD teacher then pure agent RL -> task:outcome-only-long-horizon-agent-rl
  when sparse OPD token selection by gradient-estimation reliability (IER), not usefulness keep-mask only -> method:ier-opd
  when distill optimized-harness behaviors into weights under a fixed target harness (action-space mismatch) -> task:harness-distillation
  when multi-stage agent capability stacking (MMOPD / SDFT / LoRA experts, not Open-MOPD default) -> task:agent-continual-learning
  when label-routed multi-teacher OPD of SWE category experts -> task:swe-agent-category-expert-rl
  when latent OPD collapse / last-layer crossfade into token OPD -> method:lastopd
  when Direct-OPD / weak-to-strong policy-shift token selection by teacher–ref JSD -> method:s2d-opd
  when token-level ExpertAlign routing over unlabeled multi-teacher pools (no domain labels, no separate router train) -> method:mopd-router
  when domain-feedback-scale calibration of labeled MOPD advantages (not token-share budget or ExpertAlign routing) -> method:dn-mopd
  when sample-efficient / off-policy OPD (Huber quadratic student–teacher logp matching + replay) -> method:lspd
  when maximal-coupling-routed teacher supervision / TRB accept-correction routing (not default OPD) -> method:saki
  when multi-teacher OPD subspace protection / task cycling (not token-share or domain-scale) -> method:pmopd
  when adapting the OPD teacher on student prefixes / off-policy teacher, not frozen-teacher OPD -> method:scout
  when distilling RL gains via representation residuals rather than logits -> method:ride
  when multi-task OPD and teacher can be wrong on some tasks -> method:duoopd
  when slow (EMA) / fast student coupling in multi-teacher OPD for capability preservation -> method:sf-mopd
  when lexicographic priority multi-objective OPD from reward-specialist teachers -> method:lmopd
  when representation-level (hidden-state) multi-teacher OPD -> method:latent-mopd
  when rubric-privileged OPD warm start before rubric-based RL -> method:rp-opd
  when relative policy-difference transfer of OPD (expert-minus-reference log-ratio residuals) -> method:rpd-opd
  when contrastive vision OPD for VLMs (positive/negative crops, visual-token gate) -> method:cv-opd
  when state-grounded multi-turn agent OPD (matched interaction state, not frozen-teacher text OPD) -> method:state-opd
  when continual synthetic self-distillation of small / on-device models (SDFT rewrite fails) -> method:synthself
  when cross-tokenizer chunk credit alignment (CAST), not 1:1 coverage -> method:cast
  when branch at uncertain / teacher-disagreement tokens then resample student continuations (BranchOPD) -> method:branchopd
  when MC reasoning-tree process uncertainty / contract corpus / online routing during CoT-SFT (UGPC) -> method:ugpc
  when AR→discrete-dLLM on-policy distillation rather than AR student matching -> method:justopd
  when OPD restricted to problems the student fails (accuracy drops while KL drops) -> paper:opd-failure-problems
  when one-step prefix-augmented OPD for continued pretrain (PA1-OPD) -> method:pa1-opd
  when cross-teacher guarding of domain-routed MOPD (Road MOPD) -> method:road-mopd
  when critique-guided rewrite of incorrect rollouts then privileged scoring (CriticOPD) -> method:criticopd
  when action-level OPD without teacher token probabilities -> method:actionopd
  when where the teacher's advantage lives along student trajectories (token-flip diagnostic) -> paper:opd-teacher-advantage
task:swe-agent-category-expert-rl -> method:category-aware-swe-experts (2611.34703, 2026-09-23)
  when failure-conditioned recovery (reuse failed patch + verifier feedback) -> method:fc-swe
  when env construction from source only -> task:coding-agent-rl-environment-construction
  when async algorithm -> task:agentic-async-rl
  when issue-to-patch harness loop -> task:software-engineering-agent-harness
  when production stack -> task:frontier-rl-posttrain-stack
task:teacher-free-on-policy-self-adaptation -> method:opsa (2608.31046, 2026-09-01)
  when weakening-induced OPSD via quant/prune (WISD; no privileged info) -> method:wisd
  when verifiable labels exist and the goal is Pass@1 RLVR -> task:math-code-rl-dense
  when a strong teacher is available and the goal is intentional distillation -> task:student-distillation
  when unlabeled existing math problems with majority-vote pseudo-solutions -> task:label-free-reasoner-posttrain
  when test-time adaptation on unlabeled queries -> task:label-free-test-time-reasoner
  when zero external problems, including unverifiable domains -> task:data-free-self-evolution
  when flow matching or continuous diffusion post-training -> task:posttrain-diffusion
  when verifier-grounded same-model self-improvement with privileged hindsight -> task:math-code-rl-dense
  when zero-natural-data self-play pretraining from random init (UTM programs) -> task:zero-natural-data-self-play-pretrain
task:token-level-critic-rl -> method:bpco (2608.23566, 2026-08-27)
  when hindsight process RM / full-trajectory scoring mask (HPRM; not Actor-then-Critic / not BPCO default) -> method:hprm
  when BCE critic + proximal value smoothing (PAC; not Actor-then-Critic / not BPCO default) -> method:proximal-actor-critic
  when Stabilized Selective Scalable Actor-Critic for long-CoT (S3AC) -> method:s3ac
  when sparse prefix probes then redistributed GRPO credit (ProbePO), not a learned critic -> method:probe-po
  when Actor-then-Critic IS-aligned critic after axiomatic token credit -> method:pact
  when structural credit split for tool-call vs natural-language-summary tokens (not Actor-then-Critic) -> task:tool-agent-segment-credit
  when cumulative log-odds value parameterization (TPPO / Tracking-Value PPO) -> method:tppo
task:tool-agent-segment-credit -> method:slca-grpo (2609.29050, 2026-09-25)
  when credit-aware tool-use OPD (ToolOPD), not tool vs summary split -> method:toolopd
  when context folding of a long tool trajectory -> task:long-horizon-tool-agent
  when variable environment latency / async stragglers -> task:agentic-async-rl
  when Actor-then-Critic IS-aligned critic after axiomatic token credit -> method:pact
  when diagnose which multi-turn tool calls are trainable (nested sampling / contextual bandit) -> method:critical-state-rl
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when per-state shrinkage of step-level advantage for agentic RL (GiGPO-style groups) -> method:adastep
  when hindsight-guided tree exploration and turn-level credit (not tool vs summary split) -> method:treehca
task:web-search-agent-rl -> method:iris (2612.15230, 2026-09-08)
  when multi-orchestration GRPO pool on Search QA (MORL; not Iris live-web SFT-RL climbing) -> method:morl
  when simulated search env co-design from document collections (DR-Anything; not Iris live-web SFT-RL climbing) -> method:dr-anything
  when frozen-weight 7-layer search harness RSI (SearchEvo; not Iris live-web SFT-RL climbing) -> method:searchevo
  when evidence-only document potential credit (ECA; not Iris SFT-RL climbing) -> method:eca
  when AI-designed RLVR scaffolds / AutoScaffold (not Iris SFT-RL climbing) -> method:autoscaffold
  when controllable tool-call efficiency / anchored reference budget (CARE-PO) -> method:care-po
  when FALCA deep-search agent RL (propose-falsify hierarchical credit) -> method:falca
  when evidence-guided step credit for deep-search agents (EG-GRPO) -> method:eg-grpo
  when grounded credit assignment for search vs answer tokens (GCA) -> method:gca
  when OPD curriculum for long-horizon multimodal search (easy↔hard Refine) -> method:mmsearch-opd
  when outcome-only long-horizon agent RL (AppWorld coverage / anti-drift or rubric credit) -> task:outcome-only-long-horizon-agent-rl
  when variable environment latency / async stragglers, not search-agent climbing -> task:agentic-async-rl
  when build a SWE / issue-to-patch harness rather than train a search policy -> task:software-engineering-agent-harness
  when the problem is context folding of a long tool trajectory, not the search train recipe -> task:long-horizon-tool-agent
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when agentic RSI / routing-harness post-train, not search-agent climbing -> task:agentic-rsi-routing-posttrain
task:budget-consumer-pretrain -> method:puro-2b (2608.27370, 2026-08-31)
task:compute-matched-moe-looped-pretrain -> method:smelt (2612.13385, 2026-09-01)
  when expert-tied 700B HySparse2 SFT looping (MiMiMo; not SMELT Chinchilla) -> method:mimimo
  when gated Core looped MoE plus extra experts (Gated-Loop MoE; not SMELT Chinchilla) -> method:gated-loop-moe
  when parameter revisit buys almost nothing in looped LLM pretrain (LoopTitan) -> paper:looptitan
  when KV-as-memory looping / U-MoLT encoder-decoder readout (MoLT; not middle-layer looping) -> method:molt
  when FLOP-matched dense looped pretrain via progressive depth copy (UpLoop) -> method:uploop
  when Huginn-style dense fixed-point looped LMs (learned depth prior / terminal KV sharing) -> method:looped-models-done-right
  when choosing the frontier MoE architecture template -> task:pretrain-moe-frontier
  when expert-parallel all-to-all layout rather than looping -> task:pretrain-moe-frontier
  when NVL72 fused dispatch+SwiGLU+combine megakernel -> task:train-moe-nvl72
  when recurrent CED-style architecture / all-token recurrence -> task:recurrent-encoder-decoder-lm
  when input-heavy agentic / KV-compressed CED serving -> task:input-heavy-agentic-moe-serving
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when elastic mixed-depth looped LM (gated state update / mixed loop counts) -> task:elastic-depth-looped-lm
  when asymmetric compute across looped MoE visits (compress first, full-res second) -> method:latentloop
task:data-constrained-pretrain -> method:repeated-token-worth (2610.05591, 2026-10-06) + method:repetition-count-selection (2610.05126, 2026-10-06)
  when late-time FineWeb logit-averaging ensembles (not unique-token epoch pricing) -> method:multi-epoch-ensemble
  when HP-transfer power laws + ensembling under a unique-token budget -> method:data-constrained-hp-ensemble
  when open pretrain mix / Dolma-3 recipe rather than unique-token epoch geometry -> task:open-data-recipe
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when MoE sparsity × data-repetition overfit (not dense epoch pricing) -> method:moe-data-repetition
  when fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds -> task:synthetic-single-stage-pretrain
  when zero-natural-data self-play pretraining (generator proposes UTM programs) -> task:zero-natural-data-self-play-pretrain
  when batch size / packing / tying / embedding WD under multi-epoch (not unique-token epoch pricing) -> method:scaling-repeated-data
task:dense-to-moe-upcycling -> method:maskerade (2610.19232, 2026-10-07)
  when choosing the frontier MoE architecture template rather than upcycling a dense FFN -> task:pretrain-moe-frontier
  when MoE/VL RLVR loss rather than dense-to-MoE conversion -> task:math-code-rl-moe
  when communication-efficient expert layout rather than mask-expert upcycling -> method:ce-moe
  when static sparse upcycling via token-indexed embedding residuals (not routed mask experts) -> method:staple
  when heterogeneous per-layer expert utilization on a converted dense FFN -> method:spectral-moe
task:elastic-depth-looped-lm -> method:elr (2612.13385, 2026-10-13)
  when gated RMS-rescaled feedback + two-stream multiplexing / depth+token superposition (Recurloop; not mixed-depth ELR) -> method:recurloop
  when KV-as-memory looping / U-MoLT encoder-decoder readout (MoLT; not mixed-depth ELR) -> method:molt
  when gated Core looped MoE plus extra experts (Gated-Loop MoE; not mixed-depth ELR) -> method:gated-loop-moe
  when expert-tied 700B HySparse2 SFT looping (MiMiMo; not mixed-depth ELR / not SMELT Chinchilla) -> method:mimimo
  when convert the student to cross-token recurrence during OPD (Recurrent Student OPD; not mixed-depth ELR / not Concertina) -> method:recurrent-student-opd
  when residual looped pretrain / Loopback Transformer (not mixed-depth ELR) -> method:loopback-transformer
  when fold N teacher layers into a shared loop then FKL+CE (Concertina; not mixed-depth ELR) -> method:concertina
  when nGPT looped 4B with difficulty-aware loop curriculum (Dory; not ELR default) -> method:dory
  when train all depths as a candidate set (Best-of-Depth; not ELR default) -> method:best-of-depth
  when FLOP-matched dense looped pretrain via progressive depth copy (UpLoop) -> method:uploop
  when post-train loops on a finished checkpoint (no-free-loop) -> paper:no-free-loop
  when Huginn-style dense fixed-point looped LMs (learned depth prior / terminal KV sharing) -> method:looped-models-done-right
  when compute-matched MoE looping of middle layers (FLOPs/params/KV matched) -> task:compute-matched-moe-looped-pretrain
  when experimental CED all-token recurrence, not mixed-depth looping -> task:recurrent-encoder-decoder-lm
  when standard dense ~7B NTP from scratch -> task:pretrain-dense-7b
  when nested width-elastic supernet rather than mixed-depth looping -> method:shell-elastic
task:latent-space-lm-pretrain -> method:ncp-archpreview (2609.10715, 2026-09-11)
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when open pretrain mix / Dolma-3 recipe -> task:open-data-recipe
  when standard dense ~7B NTP from scratch -> task:pretrain-dense-7b
  when frontier MoE architecture -> task:pretrain-moe-frontier
  when lossless multi-token / diffusion-augmented AR serving -> task:diffusion-augmented-ar
  when recurrent CED-style architecture, not next-concept latent LM -> task:recurrent-encoder-decoder-lm
task:linear-time-sequence-modeling -> method:mamba-2 (2611.34051, 2024-05)
  when on-policy discrete hybrid layer selection (FlashMorph2; not Mamba-2 from scratch) -> method:flashmorph2
  when Canon layers / local token mixing on GLA/GDN (not Mamba-2 from scratch) -> method:canon-layers
  when near-zero untied embeddings stall gated models (GroupClip / GateFloor; not Mamba-2 default) -> method:groupclip
  when GGA mixed-precision + Pure-Write window for GDN recurrent-state quant -> method:gga-pw
  when periodic 4-bit recurrent-state quantization (PACE) -> method:pace
  when Kronecker delta rule linear attention (KronLSTM; not an LSTM) -> method:kronlstm
  when post-train sparse attention on a dense Transformer under a fixed budget -> task:posttrain-attention-sparsification
  when checkpoint + recent-input buffer for hybrid SSM decode (ReplaySSM) -> method:replayssm
  when symmetric GDN-2 erase / decay-regulated residual write (Stable GDN-2; not Mamba-2 from scratch / not GGA-PW / not PACE) -> method:stable-gdn-2
task:llm-pretraining-optimization -> method:muon2 (2611.41906, 2026-08-26)
  when local ortho + on-demand global (Muon-LoGo; not Muon2 / not Polar Switch / not EnergyCal) -> method:muon-logo
  when when and why Muon wins vs SGD / operator-nuclear norms / spectral noise concentration -> paper:muon-wins
  when embedding table exempt from weight decay / table-gain mismatches -> paper:selective-weight-decay
  when grouped Hyper-Connection residual read/write (GHC; not cmHC / not SimpleHC / not TPHC) -> method:ghc
  when principal-random subspace Muon with linear rank reallocation (DRAM; not Muon2 / not SCALE subspace) -> method:dram
  when contract mHC permutation bases toward the Birkhoff barycenter (cmHC; not SimpleHC / not mHC default) -> method:cmhc
  when shared n-gram tables with layer-wise rescale (Chorus; not Muon2 / not the 7B optimizer) -> method:chorus
  when Canon layers / local token mixing (not Muon2 / not the 7B optimizer) -> method:canon-layers
  when TP-grouped Hyper-Connections vs mHC (TPHC; not SimpleHC / not mHC default) -> method:tphc
  when pretraining optimizer gains do not transfer to short-horizon KL distill -> paper:optimizer-kl-distill
  when residual looped pretrain / Loopback Transformer (not Muon2 / not ELR default) -> method:loopback-transformer
  when temporary Muon weight decay looks worse at removal (evaluate at the intended budget) -> paper:muon-temporary-wd
  when Factored One-sided Adam-Moment SOAP (FOAM; not Muon2 / not KL-SOAP default) -> method:foam
  when Hyper-Connection simplification without residual mixing (SimpleHC; not mHC default) -> method:simplehc
  when stochastic rounding on FP32→BF16 RLVR shadow (BF16+SR; not the 7B optimizer) -> method:bf16-sr
  when domain inductive biases still matter in foundation pretraining -> paper:domain-inductive-biases
  when Muon scaled-WD gain is mostly a tuning gap -> paper:muon-sw-tuning-gap
  when pretrain data scale reverses Muon vs AdamW after fine-tune -> paper:muon-adamw-ft-gap
  when hinted downstream accuracy scaling laws -> paper:hinted-scaling-laws
  when EMA teacher-student displacement replaces Muon momentum (Muon-RT) -> method:muon-rt
  when affine 1/sqrt(t) effective-LR schedule under weight-normalized training (AIR) -> method:air-elr
  when Muon raises first MoE layer routing-bias span -> paper:muon-first-moe-layer
  when leverage of a weight update across pretrain / SFT / RL / DPO; bf16 freeze without fp32 master -> paper:weight-update-leverage
  when AdamW moment-history retain-v reconstruct-m (not Muon2 default) -> paper:adamw-moment-histories
  when LM-head quantization time-bomb loss spikes; SGD-momentum on the head -> paper:quantization-loss-spikes
  when Gram-Schmidt radial projection for Muon without fixing weight norm (MuonGS) -> method:muongs
  when Muon MoE routed-expert loss-spike attenuation (EnergyCal) -> method:energycal
  when sharpness-aware Muon / momentum-guided SAM perturbation (MuSAM / MoMuSAM) -> method:musam
  when Edge of Stability / Edge of Convexity in LLM pretrain (quadratic LR pitfalls) -> paper:edge-of-stability-llm
  when tensor-aware mix-then-polarize optimizer (TUON; not T-MUON) -> method:tuon
  when last-iterate finite Newton-Schulz Muon stationarity -> paper:muon-last-iterate-ns
  when Muon polar update on quadratics / Newton-Schulz pitfalls -> paper:muon-quadratic-polar
  when Muon preconditioning vs isotropic gradient noise -> paper:muon-structured-noise
  when why Muon orthogonalization fits the neural Hessian (gradient self outer-product at init) -> paper:muon-hessian-ortho
  when joint data-mix and LR schedules for pretrain then mid-training -> paper:data-lr-schedules
  when long-context continual pretrain token-budget scaling (don't stop LCCP too early) -> paper:lccp-scaling
  when hybrid momentum methods (HyMUON linear-plus-EMA then Newton-Schulz) -> method:hymuon
  when Muon constant step sizes on strongly convex quadratics (gain/length regimes) -> paper:muon-constant-step
  when fast Muon polar-factor polynomial circuits (Polar Switch) -> method:polar-switch
  when t-SVD tensorized Muon for pretraining (T-MUON) -> method:t-muon
  when Muon spectral budget for structured MLP prune (BMuon) -> method:bmuon
  when optimizer-stage mismatch cost when switching AdamW and Muon -> paper:optimizer-switch-cost
  when mask-aware distributed attention kernel (FlashMask-3) -> method:flashmask-3
  when 4-bit AdamW optimizer-state quantization in preconditioner space (ZIP-SR) -> method:zip-sr
  when 4-bit EMA optimizer-state dithering (BReD; not Muon2 / not ZIP-SR) -> method:bred
  when thresholded Muon orthogonalization of small vs large singular values -> method:spectrally-targeted-muon
  when pilot-run cubic rule for Adam's shared beta (β1=β2=β) -> method:adam-beta-cubic
  when two-band Marchenko-Pastur spectral reweighting for Muon (BulkBoost) -> method:bulkboost
  when unique-token epoch / repetition geometry under a finite pretrain corpus -> task:data-constrained-pretrain
  when NorMuon adaptivity is orthogonalization geometry; decoupled geometry-aligned scaling (DGA-Muon) -> method:dga-muon
  when Nyström-sketched SOAP preconditioners / linear optimizer memory (Clean / Q-Clean) -> method:clean
  when per-expert Muon step-size multipliers from update–gradient alignment (ExpertMuon-Compass) -> method:expertmuon-compass
  when temporary strong soft-orthogonality early in Muon-family pretrain, then remove (ORCA) -> method:orca
  when lossless multi-token / diffusion-augmented AR serving rather than the pretrain optimizer -> task:diffusion-augmented-ar
  when latent-space / next-concept LM architecture rather than the optimizer -> task:latent-space-lm-pretrain
  when full-param FT optimizer-state memory (ternary column-wise one-sparse) -> method:taco
  when fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds -> task:synthetic-single-stage-pretrain
  when zero-natural-data self-play pretraining (UTM programs, no natural text) -> task:zero-natural-data-self-play-pretrain
  when Muon-style norm-aware update for embedding tables (1->2) and LM head (2->inf) instead of AdamW -> method:muonio
  when multi-stream attention residuals vs vanilla / mHC / AttnRes (MSAR) -> method:msar
  when hierarchical cross-layer KV reconstruction as pretrain regularizer (DepthGraft; not Muon2 / not V4.1-Flash serving) -> method:depthgraft
  when weight decay causally controls massive-activation magnitude / attention sinks -> paper:massive-activation-lifecycle
  when randomized momentum transport rates for Muon / sign updates (theory) -> paper:randomized-momentum-transport
  when structure-aware Muon on Monarch-factored weights (not dense Muon2) -> method:monarch-muon
  when nested width-elastic supernet at ~widest-subnet cost with μP-style HP transfer -> method:shell-elastic
  when history-adaptive spectral clipping of AdamW gradients (CAST-SSC; not CAST OPD) -> method:cast-ssc
  when finite Newton-Schulz plus epsilon loses Muon spectral max-margin -> paper:muon-ns-bias
task:open-data-recipe -> method:olmo-3 (2612.02061, 2026-08-26)
  when LLM+spec HTML→train text then distilled FastText/transformer/BERT cascade (GC-LLM / GC-Cascade / Atlantic-CC; not OLMo-3 default) -> method:generative-curation
  when symbolically generated deduction mix (Lead into Gold; not OLMo-3 / not SYNTH / not AutoSFT) -> method:lead-into-gold
  when domain inductive biases still matter in foundation pretraining mixes -> paper:domain-inductive-biases
  when synthetic rewrite scaling under compute and data constraints -> paper:synthetic-rewrite-laws
  when unique-token epoch / repetition geometry under a finite pretrain corpus (not the open mix) -> task:data-constrained-pretrain
  when in-language (L2) reasoning SFT rather than a pretrain mix -> task:multilingual-l2-reasoning-sft
  when fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds (no web mix) -> task:synthetic-single-stage-pretrain
  when zero-natural-data self-play pretraining (generator proposes UTM programs) -> task:zero-natural-data-self-play-pretrain
  when chronological pretraining knowledge / specialists that need fewer update steps -> method:specialists-learn-faster
  when text/vision/audio MoE mixing laws rather than the open text mix -> method:multimodal-data-mixtures
task:pretrain-dense-7b -> method:muon2 (2611.41906, 2026-08-26)
  when shared n-gram tables with layer-wise rescale (Chorus; not the 7B optimizer) -> method:chorus
  when Canon layers / local token mixing at 8B (not the 7B optimizer) -> method:canon-layers
  when HiSA hidden-dimension RoPE QK sparsity from scratch (not the 7B optimizer) -> method:hisa-rope
  when hierarchical cross-layer KV reconstruction as pretrain regularizer (DepthGraft; not the 7B optimizer) -> method:depthgraft
  when on-policy mid-training distillation (OPMD-CPT; not the 7B optimizer) -> method:opmd-cpt
  when KL-recovery MTP gradient (Soft-MTP), not the 7B optimizer -> method:soft-mtp
  when nested sparsity for scalable pretraining and continual learning (NESTOR) -> method:nestor
  when unique-token epoch / repetition geometry under a finite pretrain corpus -> task:data-constrained-pretrain
  when latent-space / next-concept LM architecture rather than dense NTP 7B -> task:latent-space-lm-pretrain
  when fully synthetic single-stage LLM pretraining from Wikipedia/Wikibooks seeds -> task:synthetic-single-stage-pretrain
  when zero-natural-data self-play pretraining (UTM programs, no natural text) -> task:zero-natural-data-self-play-pretrain
  when Muon-style norm-aware update for embedding tables (1->2) and LM head (2->inf) instead of AdamW -> method:muonio
  when one-step prefix-augmented OPD for continued pretrain (PA1-OPD) -> method:pa1-opd
task:pretrain-moe-frontier -> method:deepseek-v4 (2611.05804, 2026-08-26) + method:kimi-k3 (2607.24653, 2026-08-26)
  when MiniMax Sparse Attention 2 / MSA2 native sparse attn (not V4 / not SAS gated budget) -> method:minimax-sa2
  when local ortho + on-demand global (Muon-LoGo; not V4 / not Muon2 / not EnergyCal) -> method:muon-logo
  when grouped Hyper-Connection residual read/write (GHC; not V4 / not cmHC / not TPHC) -> method:ghc
  when contract mHC permutation bases toward the Birkhoff barycenter (cmHC; not V4 / mHC default) -> method:cmhc
  when TP-grouped Hyper-Connections (TPHC; not V4 / mHC default) -> method:tphc
  when Hyper-Connection simplification without residual mixing (SimpleHC; not V4 / mHC default) -> method:simplehc
  when inference deactivation must match train-time weight rule -> paper:moe-expert-deactivation-weight-rule
  when Muon raises first MoE layer routing-bias span (not the architecture template) -> paper:muon-first-moe-layer
  when Muon MoE routed-expert loss-spike attenuation (EnergyCal; not the architecture template) -> method:energycal
  when nested sparsity for scalable pretraining and continual learning (NESTOR) -> method:nestor
  when training-free MoE compression via groupwise subspace sharing and pruning (GS-MoE) -> method:gs-moe
  when training-free MoE compression via groupwise subspace sharing and pruning (GS-MoE) -> method:gs-moe
  when training-free MoE expert prune by routing entropy (SPARE) -> method:spare-moe
  when distributionally robust MoE load-balancing objective (DRMoET / FLAME-MoE) -> method:drmoet
  when dense-to-MoE upcycling via learned binary-mask experts over a frozen FFN -> task:dense-to-moe-upcycling
  when per-expert Muon step-size multipliers from update–gradient alignment (ExpertMuon-Compass) -> method:expertmuon-compass
  when input-heavy agentic / KV-footprint / CED serving, not general MoE pretrain template -> task:input-heavy-agentic-moe-serving
  when compute-matched looped MoE (middle layers twice), not V4/K3 architecture -> task:compute-matched-moe-looped-pretrain
  when recurrent CED-style architecture (all-token recurrence / encoder memory / SWA decoder), not NTP MoE V4 -> task:recurrent-encoder-decoder-lm
  when NVL72 fused dispatch+SwiGLU+combine megakernel -> task:train-moe-nvl72
  when olympiad-style natural-language proofs / IMO TTC rather than architecture -> task:olympiad-math-posttrain
  when text/vision/audio mixing laws on a multimodal MoE (not the architecture template) -> method:multimodal-data-mixtures
task:recurrent-encoder-decoder-lm -> method:recurrent-looped-transformer (2611.34923, 2026-09-12)
  when gated RMS-rescaled feedback + two-stream multiplexing / depth+token superposition (Recurloop; not CED all-token recurrence) -> method:recurloop
  when KV-as-memory looping / U-MoLT encoder-decoder readout (MoLT) -> method:molt
  when exact hybrid logp for deferred looped-transformer RL (ScaleRLT) -> method:scalerlt
  when LSTM-style looped transformer with shared KV cache -> method:lstm-looped-kv
  when looped LM depth reuse needs train/run agreement more than normalisation -> paper:looped-depth-reusable
  when looped LM halting heads may not save compute -> paper:looped-halting-heads
  when truncated-backprop gradient loss in looped transformers -> paper:truncated-backprop-looped
  when PAR progress-aligned recurrence for state-tracking length generalization -> method:par
  when Huginn-style dense fixed-point looped LMs (learned depth prior, terminal KV sharing, cheaper RL from saved states) -> method:looped-models-done-right
  when standard dense ~7B NTP from scratch -> task:pretrain-dense-7b
  when frontier MoE architecture / DeepSeek-V4 template -> task:pretrain-moe-frontier
  when latent-space / next-concept LM architecture -> task:latent-space-lm-pretrain
  when input-heavy agentic / KV-compressed CED serving rather than recurrent LM pretrain -> task:input-heavy-agentic-moe-serving
  when GitHub issue to patch / SWE harness -> task:software-engineering-agent-harness
  when building a production engine (rewind, sandbox, remote, TUI) -> task:agent-harness-runtime
  when compute-matched looped MoE pretrain (middle layers twice) -> task:compute-matched-moe-looped-pretrain
  when elastic mixed-depth looped LM (gated state update / mixed loop counts) -> task:elastic-depth-looped-lm
task:synthetic-single-stage-pretrain -> method:synth (2610.31867, 2026-10-03)
  when open pretrain mix / Dolma-3 recipe rather than seed-grounded synthetic pretrain -> task:open-data-recipe
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when standard dense ~7B NTP from scratch on web/open data -> task:pretrain-dense-7b
  when zero-natural-data self-play pretraining (generator proposes programs, no Wikipedia seeds) -> task:zero-natural-data-self-play-pretrain
  when data-free post-train self-evolution (Challenger-Solver-Judge) -> task:data-free-self-evolution
task:zero-natural-data-self-play-pretrain -> method:self-play-pretraining (2609.30063, 2026-10-03)
  when data-free post-train self-evolution (Challenger-Solver-Judge, not pretrain-from-scratch) -> task:data-free-self-evolution
  when seed-grounded synthetic pretraining from Wikipedia/Wikibooks seeds -> task:synthetic-single-stage-pretrain
  when open pretrain mix / Dolma-3 recipe -> task:open-data-recipe
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when teacher-free on-policy self-adaptation on an existing unlabeled prompt set -> task:teacher-free-on-policy-self-adaptation
task:operator-foundation -> method:poseidon (2405.19101, 2026-08-28) + method:unisolver (2405.17527, 2026-08-28)
task:operator-fourier-adapt -> method:f-adapter (2509.23173, 2026-08-28)
task:operator-grid-pde -> method:cvit (2405.13998, 2026-08-28) + method:poseidon (2405.19101, 2026-08-28)
task:operator-industrial-mesh -> method:transolver-3 (2602.04940, 2026-08-28)
task:operator-physics-informed -> method:pi-cvit (2606.06164, 2026-08-28)
task:operator-weather -> method:fourcastnet-3 (2507.12144, 2026-08-28)
task:snn-sequence-modeling -> method:longspike (2606.12895, 2026-08-26)
task:spiking-neural-networks-training -> method:longspike (2606.12895, 2026-08-26) + method:a2sg (2606.11236, 2026-08-26)
task:frontier-rl-posttrain-stack -> method:miles (2611.09207, 2026-09-09)
  when learned orthogonal rotations for low-bandwidth pipeline-parallel GRPO (not Miles default / not CoRoll / not TRACE) -> method:learned-rotations-grpo
  when RAM-centric GPU-agnostic train engine (NexTron; not Miles default / not CoRoll / not NeMo-DCR) -> method:nextron
  when dense BF16 anchor plus sparse consecutive-step deltas (CoRoll; not Miles default / not NeMo-DCR) -> method:coroll
  when acceptance-aligned diffusion streaming / in-model speculative RLVR (DStreamer; not Miles / not Uno / not S3R / not NgramRL) -> method:dstreamer
  when colocated on-policy GPU reclaim (TIDE; not Miles / not ThunderSyncRL) -> method:tide
  when LoRA sync via compressed gradient + local optimizer replay (HiLo/Spar; not NeMo-DCR delta ship) -> method:hilo-lora-sync
  when stochastic rounding on FP32→BF16 RLVR shadow (BF16+SR; not the production engine) -> method:bf16-sr
  when rollout-aware n-gram speculative decoding for structured-generation RL (NgramRL) -> method:ngramrl
  when Qwen3.8-Flash-Next long-horizon agentic RL systems (FlashNext-RL) -> method:flashnext-rl
  when scaled omni-modal RL playbook with router freeze and groupwise agentic grading (MiMo-V2.6) -> method:mimo-v26
  when two-branch alpha-divergence sequence kernel instead of IS clip (ReSPO) -> method:respo
  when bit-exact delta-compressed weight sync / refit for disaggregated agentic RL (NeMo-DCR) -> method:nemo-dcr
  when lossless (no-staleness) overlap of GRPO/OPD gradient computation with rollout, not the production engine -> method:thundersyncrl
  when factory process / experiments-as-code / lineage rather than the RL engine -> task:industrial-model-building
  when variable environment latency / async stragglers, not the production stack -> task:agentic-async-rl
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
  when build a SWE / issue-to-patch harness rather than run a post-train stack -> task:software-engineering-agent-harness
  when outcome-only long-horizon agent RL (coverage / anti-drift or rubric credit) -> task:outcome-only-long-horizon-agent-rl
  when full-pipeline FP8 RL entropy surge / calibrated clip bounds -> method:fp8-calibrated-clipping
  when multi-stage agent capability stacking / continual learning -> task:agent-continual-learning
  when category see-saw on heterogeneous SWE RL -> task:swe-agent-category-expert-rl
  when full open post-train recipe / stage order / agentic RL infrastructure playbook -> method:rufus-air
  when MoE RLVR train–infer engine mismatch (calibrated IS on log-odds displacement, not the production stack) -> method:cis-rl
  when length-scaling tax under RLVR; route solved prompts to EMA OPD -> method:lsd
  when cancellation-aware off-policy response mask (absolute token log-ratios) -> method:carm
  when fast RL rollouts via self-sparse speculative decoding (same-policy sparse draft, dense verify) -> method:s3r
  when unified EventLog lifecycle for tool-using LLM agents (train/eval/distill/audit) -> method:agenttune
  when graph IR + runtime for RLM PPO/GRPO pipelines (RPEG; not the production engine) -> method:rpeg
task:industrial-model-building -> method:poolside-model-factory (2605.27605, 2026-08)
  when full-stack frontier RL post-train engine (SGLang rollouts, Megatron/FSDP, LoRA RL / OPD / async agentic RL), not factory lineage -> task:frontier-rl-posttrain-stack
  when single-turn math/code Pass@1 RLVR -> task:math-code-rl-dense
  when choosing the ~7B dense pretrain optimizer -> task:llm-pretraining-optimization
task:input-heavy-agentic-moe-serving -> method:deepseek-v41-flash (2609.19969, 2026-09-10)
  when hierarchical cross-layer KV reconstruction as pretrain regularizer (DepthGraft; not V4.1-Flash serving) -> method:depthgraft
  when periodic 4-bit recurrent-state quantization (PACE) -> method:pace
  when choosing the frontier MoE pretrain architecture template -> task:pretrain-moe-frontier
  when GitHub issue to patch / SWE harness rather than serving architecture -> task:software-engineering-agent-harness
  when production post-train stack rather than KV-compressed serving -> task:frontier-rl-posttrain-stack
  when lossless multi-token / diffusion-augmented AR serving -> task:diffusion-augmented-ar
  when recurrent CED-style LM architecture (all-token recurrence), not Flash serving -> task:recurrent-encoder-decoder-lm
  when compute-matched looped MoE pretrain -> task:compute-matched-moe-looped-pretrain
  when checkpoint + recent-input buffer for hybrid SSM decode (ReplaySSM) -> method:replayssm
task:train-moe-nvl72 -> method:mixture-of-kittens (2026-08-26)
task:learned-video-compression -> method:dcvc-uf (2606.04410, 2026-08-26) + method:mlvc (2606.28027, 2026-08-26)
task:neural-video-deploy -> method:mlvc (2606.28027, 2026-08-26)
task:neural-video-gpu -> method:dcvc-uf (2606.04410, 2026-08-26)
task:rl-video-mllm -> method:orarl (2612.01875, 2026-08-27)
  when time-reversal OPD for Video-LLMs (TROD; not OraRL annotation-as-rollout / not PhysOPSD) -> method:trod
  when latent reward landing field from cross-modal geometry (Gaze-RL; not OraRL annotation-as-rollout) -> method:gaze-rl
  when turn-level GRPO remaining-return + turn-mean loss for streaming video (TurnWise) -> method:turnwise
  when multi-frame video GRPO / complementary frame sets (FrameGRPO) -> method:framegrpo
  when general image/multimodal reasoning RL prompt curriculum (not video OraRL) -> task:mllm-rl-prompt-curriculum
  when image region-proposal RL (not video annotation-as-rollout) -> task:mllm-finegrained-perception-rl
  when dense/sparse paired-view video RL with grounding + reliability-gated reference reward (SAVER) -> method:saver
```
<!-- CHEAT-SHEET:END -->

---

## 3. SOTA Map (What You Actually Pick Today — 2026-09-02)

1. **Train a ~7B dense LM from scratch**: Use **Muon2** (`method:muon2`, `paper:muon2` `arXiv:2604.09967`) with **KL-SOAP** (`method:soap-muon-scale`, `paper:soap-muon-scale` `arXiv:2607.20548`) if GPU memory allows. Default embeddings / `lm_head` stay AdamW; optional **MuonIO** (`method:muonio`, `arXiv:2610.02705`) for \(1\to 2\) / \(2\to\infty\) I/O updates. Data: **OLMo-3 / Dolma-3** open data recipe (`method:olmo-3`, `paper:olmo-3` `arXiv:2512.13961`).
2. **Pretrain an MoE architecture**: Use **DeepSeek-V4** (`method:deepseek-v4`, `paper:deepseek-v4` `arXiv:2606.19348`) with **Kimi-K3** (`method:kimi-k3`, `paper:kimi-k3` `arXiv:2607.24653`) as co-default. **DeepSeek-V4.1-Flash CED** (`method:deepseek-v41-flash`) is a different family (input-heavy agentic / KV-compressed serving on `task:input-heavy-agentic-moe-serving`), not a replacement of this template. **SMELT** (`method:smelt`) is an optional compute-matched looped-MoE recipe. **RLT** (`method:recurrent-looped-transformer`) is experimental recurrent CED.
3. **SFT a chat / instruct model**: **OLMo-3 Dolci stack** (`method:olmo-3`, `paper:olmo-3` `arXiv:2512.13961`); industrial alternative **Nemotron-Cascade 2** (`method:nemotron-cascade-2`, `paper:nemotron-cascade-2` `arXiv:2603.19220`).
4. **RL a reasoner (math/code, verifiable)**: For dense models, use **CISPO** (`method:cispo`, MiniMax-M1 `paper:minimax-m1` `arXiv:2506.13585` + ScaleRL `paper:scalerl` `arXiv:2510.13786`). For MoE and Vision-Language models, use **SAPO** (`method:sapo`, `paper:sapo` `arXiv:2511.20347`, ms-swift `loss_type=sapo`); use **GSPO** (`method:gspo`) only for Qwen3.5-Omni Talker (`paper:qwen35-omni` `arXiv:2604.15804`). Gate process supervision with **VeriGate** (`method:verigate`, `paper:verigate` `arXiv:2605.30451`).
5. **Agentic async RL**: Use **SAO** (`method:sao`, `paper:sao` `arXiv:2607.07508`) for asynchronous environment and tool-use reinforcement learning. The production post-train engine is **Miles** on `task:frontier-rl-posttrain-stack`, not this algorithm.
6. **LoRA a local model on 24GB**: Quality default is **Vanilla LoRA + rsLoRA + LR sweep** (`method:lr-matters-lora`, `paper:lr-matters-lora` `arXiv:2602.04998`, `paper:lora-unified-study` `arXiv:2601.22708`) — NOT DoRA. If memory must fit on a 4-bit stack, use **AQLoRA-Q** (`method:aqlora-q`, `paper:aqlora` `arXiv:2608.23816`) or **AutoQRA** (`method:autoqra`, `paper:autoqra` `arXiv:2602.22268`). For memory-efficient full-parameter pretraining, use **SCALE** (`method:scale`, `paper:scale` `arXiv:2506.16659`, ICML 2026) — not GaLore.
7. **Extreme compression / on-device**: For native 1.58-bit pretraining from scratch, use **Sparse-BitNet** (`method:sparse-bitnet`, `paper:sparse-bitnet` `arXiv:2603.05168`); keep 2B4T (`paper:bitnet-b158`) as dense citation. For post-training ternarization of existing pre-trained LLMs, use **ScaleQ-1.58** (`method:scaleq-158`, `paper:scaleq-158` `arXiv:2608.01078`). For native FP4 hardware training, use **Quartet-II NVFP4** (`method:quartet-ii`, `paper:quartet-ii` `arXiv:2601.22813`) or **MXFP4** (`method:mxfp4-mi355x`, `paper:mxfp4-mi355x` `arXiv:2605.09825`) / Kimi-K3 QAT.
8. **Distill a student from a teacher**: Use **OPD** (`method:opd`, `paper:opd` `arXiv:2604.13016`) for single-teacher distillation and **Open-MOPD** (`method:open-mopd`, `paper:open-mopd` `arXiv:2608.19098`) for multi-teacher distillation.
9. **Train a spiking neural net (SNN)**: Use **LongSpike** (`method:longspike`, `paper:longspike` `arXiv:2606.12895`) for SSM-SNN sequence modeling; train with **A2SG** (`method:a2sg`, `paper:a2sg` `arXiv:2606.11236`) adaptive surrogate gradients. SiLIF (`method:silif`) stays as speech-neuron citation.
10. **Learned control / world-model RL**: Use **EfficientTDMPC** (`method:efficienttdmpc`, `paper:efficienttdmpc` `arXiv:2605.16692`) family; **Dream-MPC** (`method:dream-mpc`, `paper:dream-mpc` `arXiv:2605.04568`, ICML 2026) gradient planner.
11. **Neural video compression**: For GPU neural video, use **DCVC-UF** (`method:dcvc-uf`, `paper:dcvc-uf` `arXiv:2606.04410`). For deployable edge/mobile neural video, use **MLVC** (`method:mlvc`, `paper:mlvc` `arXiv:2606.28027`). DCVC-RT (`method:dcvcrt`) stays as 2025 realtime reference.
12. **Mechanistic interpretability & SAEs**: Dictionary default is **SASA** (`method:sasa`, `paper:sasa` `arXiv:2606.06333`) KEEP. For SAE circuits and steering, use **CircuitSteer** (`method:circuitsteer`, `paper:circuitsteer` `arXiv:2608.05732`). For SAE effect geometry, use **FEGA** (`method:fega`, `paper:fega` `arXiv:2607.24645`).
13. **Train an MoE on NVL72 / systems megakernel**: Use **Mixture-of-Kittens** (`method:mixture-of-kittens`, `paper:mixture-of-kittens`, `recipe:mixture-of-kittens`) for fused dispatch + SwiGLU + combine on Blackwell GB200/GB300 NVL72 racks.
14. **Distill a reasoner with verifiable reward (OPD + RLVR)**: Use **OPDVR** (`method:opdvr`, `paper:opdvr` `arXiv:2608.24696`) for zero-extra-hyperparameter ReLU correctness gating.
15. **Token-level advantages from 1 sample/prompt**: Use **BPCO** (`method:bpco`, `paper:bpco` `arXiv:2608.23566`) actor-critic optimization with DPPO, bounded value head, MC targets, and length-adaptive GAE.
16. **Diffusion post-training & reward alignment**: Use **DiffusionOPSD** (`method:diffusion-opsd`, `paper:diffusion-opsd` `arXiv:2608.24646`) for on-policy self-distillation with bounded intermediate clean-output targets; use **Self-OPD** (`method:self-opd`, `paper:self-opd` `arXiv:2608.26872`) for teacher-free flow matching multi-objective alignment.
17. **Video MLLM reinforcement learning**: Use **OraRL** (`method:orarl`, `paper:orarl` `arXiv:2608.20492`) for annotation-as-rollout with decoupled baseline and sign-balanced pruning without CoT overhead. Image/multimodal reasoning prompt curriculum is `method:eps-prompt-scaffolding` on `task:mllm-rl-prompt-curriculum`, not this video hop.
18. **Label-free test-time reasoning (TTT)**: Use **TTPO** (`method:ttpo`, `paper:ttpo` `arXiv:2608.27448`) for asymmetric test-time policy optimization (agreeing rollout OPSD + disagreeing rollout Grouped RL).
19. **Unlabeled math reasoner post-training (no GT)**: Use **u-OPSD** (`method:u-opsd`, `paper:u-opsd` `arXiv:2608.06296`) for unsupervised on-policy self-distillation via rollout consensus pseudo-solutions and disagreement targeting.
20. **Neural operators for regular-grid PDEs**: Use **CViT** (`method:cvit`, `paper:cvit` `arXiv:2405.13998`, ICLR 2025) Continuous Vision Transformer; alternatively **Poseidon** (`method:poseidon`, `paper:poseidon` `arXiv:2405.19101`) fine-tuned for the target PDE family. FNO (`method:fno`) remains a classical baseline.
21. **Neural operators for industrial CAD meshes & 3D CFD**: Use **Transolver-3** (`method:transolver-3`, `paper:transolver-3` `arXiv:2602.04940`, ICML 2026) for >160M cell geometries (DrivAerML / AhmedML / NASA-CRM). Industrial alternatives: **AB-UPT** (`method:ab-upt`, `paper:ab-upt` `arXiv:2502.09692`), **GeoTransolver** (`method:geotransolver`, `paper:geotransolver` `arXiv:2512.20399`), and **DoMINO** (`method:domino`, `paper:domino` `arXiv:2501.13350`). GAOT (`method:gaot`) is active but not industrial default (lost on DrivAerML surface pressure 34.00 vs 3.71). Honest gaps: shocks, long chaotic rollouts, out-of-family geometry, stationary-aero-mostly.
22. **Pretrained foundation neural operators**: Use **Poseidon** (`method:poseidon`, `paper:poseidon` `arXiv:2405.19101`) scOT SwinV2 foundation model or **Unisolver** (`method:unisolver`, `paper:unisolver` `arXiv:2405.17527`, ICML 2025) PDE-conditional transformer. Fine-tune when PDE family shifts.
23. **Physics-informed neural operators (little/no labeled data)**: Use **PI-CViT** (`method:pi-cvit`, `paper:pi-cvit` `arXiv:2606.06164`) with GradNorm balancing, causal temporal weighting, and SOAP second-order optimizer — not a 2021 PINN / PINO.
24. **Parameter-efficient fine-tuning for Fourier operators**: Use **F-Adapter** (`method:f-adapter`, `paper:f-adapter` `arXiv:2509.23173`, NeurIPS 2025) with ~2% trainable parameters. Hard rule: do NOT use vanilla LoRA on Fourier latent operators due to depth-amplified spectral error floors.
25. **Global weather & climate forecasting neural operators**: Use **FourCastNet 3** (`method:fourcastnet-3`, `paper:fourcastnet-3` `arXiv:2507.12144`) spherical convolutional neural operator with calibrated probabilistic ensembles (weather forecasting engine, not CAD mesh CAE).
26. **Industrial model-building / factory process**: Use **Poolside Model Factory** (`method:poolside-model-factory`, `paper:laguna-m1-xs2` `arXiv:2605.27605`). Process default, not a train-kernel default. Small lab: experiments-as-code + Dagster lineage + streamed mixes; skip custom FoundationDB scheduler / NCCL P2P / AutoMixer swarms / Titan megakernel. CISPO and Muon stay the train defaults (Laguna ran those on the factory stack). Frontier RL **engine** (SGLang + Megatron/FSDP) is **Miles** on `task:frontier-rl-posttrain-stack`, not this process.
27. **Privileged-teacher OPSD / gold-solution self-distillation**: Use **VISTA** (`method:vista`, `paper:vista` `arXiv:2608.28306`) when a same-size teacher is privileged with a gold reference solution and a deterministic outcome verifier. Keeps the OPSD student update and adapts the teacher on verified rollouts at top-k teacher-first KL positions. Does **not** replace `method:opd` (single-teacher student distillation), `method:open-mopd` (multi-teacher), `method:opdvr` (OPD+RLVR), `method:cispo` (dense RLVR), or `method:u-opsd` (unlabeled/no-GT).
28. **Data-free self-evolution (verifiable and unverifiable)**: Use **J-Zero** (`method:j-zero`, `paper:j-zero` `arXiv:2608.26582`) for Challenger-Solver-Judge co-evolution from zero external data. Judge co-adapts from loop-structure preference pairs (role-asymmetry and subtask-amplification), not from its own scores. Does **not** replace `method:u-opsd` (unlabeled existing math problems), `method:ttpo` (test-time), or `method:cispo` / `method:sapo` / `method:sao` (labeled/agentic RL). GRPO here is the inner self-play optimizer, not the library's math/code RLVR default.
29. **Budget ~1.5-2B dense pretrain on consumer GPUs**: Use **Puro-2B** (`method:puro-2b`, `paper:puro-2b` `arXiv:2608.27370`) for Qwen3-1.7B-arch ~2B from scratch on RTX 5090 (blockwise FP8, MuonH, CMA, Kaiyuan-Spark). Does **not** replace `method:muon2` + KL-SOAP as the 7B optimizer default, `method:olmo-3` as the open 7B/instruct data recipe, or `method:quartet-ii` as NVFP4. FP8 here is blockwise E4M3/MXFP8, not NVFP4.
30. **Math/code RLVR for Pass@K / coverage / no-backward**: Use **ES-reasoning** (`method:es-reasoning`, `paper:es-reasoning` `arXiv:2608.27351`) one-point z-scored ES. Default when labels exist and the goal is Pass@1 remains **CISPO**. This is not a GRPO revival.
31. **Directed SSSP distances (sparse, comparison-addition)**: Use **BMSSP** (`method:bmssp`, `paper:sorting-barrier-sssp` `arXiv:2504.17033`) for \(O(m\log^{2/3}n)\) distances, not vertex order. Need the distance order or typical \(n\) → **Dijkstra** (`method:dijkstra`). Not an ML training method; do not use for train-dense, MoE, CISPO, Muon, or OLMo.
32. **Teacher-free / label-free on-policy self-adaptation**: Use **OPSA** (`method:opsa`, `paper:opsa` `arXiv:2608.31046`) for entropy-adaptive negative advantages on the lowest-logp tokens with no teacher, reward, or hint. Does **not** replace `method:cispo` when labels exist, `method:opd` when a strong teacher is available and intentional distillation is the goal, `method:u-opsd` (consensus pseudo-solutions), `method:ttpo` (test-time), `method:self-opd` (flow matching), `method:vista`, or `method:j-zero`.
33. **RLVR-stable LoRA upgrade candidate**: Use **NoRA** (`method:nora`, `paper:nora` `arXiv:2608.31036`) to rank-normalize LoRA $A$ (or NoRA-init). Status `active`. The 24GB quality default remains **Vanilla LoRA + rsLoRA + LR sweep** (`method:lr-matters-lora`). Do not treat this as a completed supersession.
34. **RLVR token-filter plug-in**: Use **GMTS** (`method:gmts`, `paper:gmts` `arXiv:2608.30632`) to keep top-20% tokens by $|E\cdot\omega|$ on GRPO/DAPO/CISPO-family trainers. Does **not** replace CISPO.
35. **Teacher OPD trajectory filter**: Use **RA-OPD** (`method:ra-opd`, `paper:ra-opd` `arXiv:2608.27960`) to keep trajectories with $(2R-1)G\geq 0$. Modular filter on teacher OPD. Does **not** replace OPD or OPSA. Tension with OPSA's teacher-noise finding is documented, not a supersession.
36. **Hybrid residual / Qwen-style next architecture**: Use **Qwen3.8-Next** (`method:qwen38-next`, `paper:qwen38-next` `arXiv:2608.30320`) as the GDN↔attention + Gated Residual + QSA + Muon/AdamW-split production recipe. Does **not** replace Muon2 as the ~7B optimizer default or DeepSeek-V4 / Kimi-K3 as MoE architecture defaults. FlashQLA is the public kernel.
37. **Communication-efficient MoE layout**: Use **CE-MoE** (`method:ce-moe`, `paper:ce-moe` `arXiv:2608.28511`) to concentrate experts in fewer routed layers (~33% fewer GPU-h at 31.5B in the paper). Layout niche. Does **not** replace DeepSeek-V4 / Kimi-K3.
38. **Fully low-bit fine-tune in code space**: Use **GradCodeS** (`method:gradcodes`, `paper:gradcodes` `arXiv:2608.30908`) when the deployed checkpoint must stay NF4/INT4/MXFP4 with no high-precision adapter. Does **not** replace AQLoRA-Q as 4-bit PEFT default or Quartet-II as NVFP4 hardware training.
39. **Training data attribution (LOO / LDS / query-conditioned scoring)**: Use **MAGIC** (`method:magic`, `paper:magic` `arXiv:2504.16430`) when you control the trainer and need peak LDS. Library: **Bergson** (`method:bergson`, `paper:bergson` `arXiv:2606.11660`, `pip install bergson`) — status `active`, `sota_for: []`, optional factory component like AutoMixer, never mix/kernel/factory SOTA. Small-lab filtering default: **TrackStar** (`method:trackstar`). Does **not** replace CISPO, Muon2, OPD, OLMo-3, Poolside factory, BMSSP, OPSA, or SAE dictionaries.
40. **Build an agent (harness, not training)**: First hop is **`task:software-engineering-agent-harness` / mini-SWE-agent** (`method:mini-swe-agent`). RLM (`task:long-context-prompt-offload`) only for dumped long prompts. SAO (`task:agentic-async-rl`) is training an agent policy, not a scaffold. Do not start from multi-agent orchestration.
41. **Building a harness kernel**: `task:agent-harness-runtime` / omp² (`method:omp2-harness`). Running SWE-bench / issue-to-patch remains mini-SWE-agent.
42. **Outcome-only long-horizon agent RL**: Use **CANOPY** (`method:canopy`, `paper:canopy` `arXiv:2609.01245`) when a programmatic checker exists: scale same-task groups until sparse outcome signal reappears, KL-anchor, on-policy, action-token loss. AppWorld Feb 2026 leaderboard TGC 86.9 / 67.6 (Qwen3-14B). Does **not** replace SAO, FoldGRPO, CISPO, mini-SWE-agent, or omp2. When there is **no** checker, use **DRACO** (`method:draco`, `paper:draco` `arXiv:2609.04094`) dynamic rubrics + closed-form step credit. DRACO does **not** replace CANOPY.
43. **OPD data-efficiency (one example)**: `method:opd-one-example` (`arXiv:2609.04172`). OPD is data-overfed but algorithm-starved. One query recovers most full-data gain; ~16 semantically diverse queries ≈ full-data / MOPD. Does **not** replace OPD, CISPO, OPSA, Open-MOPD, or RA-OPD.
44. **First-mistake process credit**: **Cliff** (`method:cliff`, `arXiv:2609.02817`) Pitfall Step → prefix / suffix token advantages on GRPO/DAPO-style trainers. Active plug-in, not a PRM. Does **not** replace CISPO, OPD, or VeriGate.
45. **RFT example-reweight plug-in**: **DIEM** (`method:diem`, `arXiv:2608.29252`) gradient-alignment importance + constrained batch reweight. Like GMTS: optional. Does **not** replace CISPO.
46. **Sampled-token OPD entropy plug-in**: **IDA-OPD** (`method:ida-opd`, `arXiv:2608.29846`) keep entropy-expanding $A_y$; shrink $\mathcal{I}_H<0$ by $|q-p|/(q+p)$. Does **not** replace OPD or CISPO.
47. **Sample-level recipe router**: **Self-Routing** (`method:self-routing`, `arXiv:2609.01422`) GRPO / OPSD / REG / skip from rollout correctness+confidence. No external teacher. ms-swift code planned, not released. Does **not** replace CISPO or OPSA.
48. **RLVR adaptive IS clip**: **GAPO** (`method:gapo`, `arXiv:2609.00444`, EMNLP 2026 Main) adapts GRPO/GSPO clip width to rollout advantage so scarce-correct hard-problem traces keep update headroom. Active plug-in. Does **not** replace CISPO.
49. **Self-extrapolating OPD teacher**: **RISE** (`method:rise`, `arXiv:2609.05295`) builds a synthetic teacher from the model's own RLVR trajectory (param or logit extrapolation). No external teacher, no gold conditioning. Does **not** replace OPD, CISPO, or OPSA.
50. **LLM pretrain layer dropout**: **Don't Drop Dropout** (`method:layer-dropout`, `arXiv:2609.05275`, ICML 2026) structured layer sparsity with $r_{\mathrm{train}}=1/\rho$. Same-FLOPs lower loss; same-steps up to ~25% FLOP save; ~1.5× self-speculative inference. Does **not** replace Muon2.
51. **OPD hard-CoT selection**: `method:opd-hard-cot-selection` (`arXiv:2609.05198`). Hard/long-CoT examples drive OPD gains (not high token entropy); 8 hard can match 17K. Sibling to OPD-II's diversity finding. Does **not** replace OPD or `method:opd-one-example`.
52. **Tool-using OPKD**: **PTA** (`method:pta`, `arXiv:2609.04773`, EMNLP 2026 Main) student-induced but teacher-committed rollouts; tool calls execute only after the teacher verifies the turn; persistent lookahead ~+24% throughput. Pre-RL distill then Search-R1 / DeepEyes RL. Does **not** replace OPD (text distill), CISPO (math RLVR), CANOPY (outcome-only agent RL), SAO (async stragglers), or FoldGRPO (folding).
53. **Verifier-grounded trajectory-balance self-improvement**: **FlowBalance** (`method:flowbalance`, `arXiv:2609.03241`) privileged same-model logp-gains aggregated to trajectory self-guidance, sign-gated by verifier group advantage, fitted by profiled trajectory balance. Active on labeled math RLVR. Does **not** replace CISPO, OPSA, OPD, VISTA, u-OPSD, RISE, or CANOPY.
54. **Prompt-level OPD teacher gate**: **TGOPD** (`method:tgopd`, `arXiv:2609.02998`) verifier-scored teacher probes then exclusive dense OPD vs GRPO. Idle teacher utilization 9.8%→78.9% in the measured 4B SOPD run. Active plug-in. Does **not** replace OPD, CISPO, OPSA, or Open-MOPD.
55. **Overtraining-axis optimizer HPs**: **Optimizer memory schedules** (`method:optimizer-memory-schedules`, `arXiv:2609.04577`) — relative optimizer rank and optimal LR/WD/memory change with OT; WD $\sim\sqrt{\mathrm{OT}}$; longer OT favors longer fixed memory. ADANA (`method:adana`, `arXiv:2602.05298`) is a named baseline. Does **not** replace Muon2.
56. **Diffusion-augmented AR serving**: **Uno** (`method:uno`, `arXiv:2609.04010`) keeps AR/NTP weights, adds Diffusion Distillation adapters and $\Psi$-Spec lossless multi-token decode (no separate draft model). First hop for `task:diffusion-augmented-ar`. Does **not** replace DiffusionOPSD / Self-OPD, Muon2, or CISPO.
57. **Web search agent training**: **Iris** (`method:iris`, `arXiv:2609.04304`) reverse-constructed hyperlink tasks → traj/turn filter → SFT → live-search RL → SFT-RL climbing. First hop for `task:web-search-agent-rl`. Does **not** replace CANOPY, SAO, mini-SWE-agent, FoldGRPO, or CISPO.
58. **Sparse OPD token budget**: **Sparse OPD supervision** (`method:sparse-opd-supervision`, `arXiv:2609.04565`) 1–2 tokens per trajectory (~0.05%) can match/beat full-token OPD. Active plug-in. Does **not** replace OPD or CISPO.
59. **OPD-then-RLVR stacking order**: **OPD-then-RL** (`method:opd-then-rlvr`, `arXiv:2609.04108`) sequences OPD then RLVR; beats joint one-step fusion. Does **not** replace OPD, CISPO, or OPDVR.
60. **Frontier RL post-train stack**: Use **Miles v0.1** (`method:miles`, `paper:miles` `arXiv:2609.08368`) on `task:frontier-rl-posttrain-stack`. slime-descended production engine (SGLang rollouts, Megatron/FSDP, LoRA RL / OPD / SFT / async agentic RL). Process/system default for that task. Does **not** replace Poolside factory, SAO, CISPO, Muon2, or mini-SWE-agent.
61. **Agentic RSI / routing-harness post-train**: Use **NeoHorse-1** (`method:neohorse-1`, `paper:neohorse-1` `arXiv:2609.08183`) on `task:agentic-rsi-routing-posttrain`. Routing-guided OPD curriculum from harness traces. Does **not** replace mini-SWE-agent, SAO, CANOPY, or Iris.
62. **RLVR cold-start silent-group prompt prior**: **ThinkPrior** (`method:thinkprior`, `arXiv:2609.09075`) zero-rollout Beta difficulty prior. Cuts silent-group waste; no detected final-accuracy gain. Active plug-in. Does **not** replace CISPO, GAPO, or VeriGate.
63. **OPD probability transport**: **RouteOPD** (`method:routeopd`, `arXiv:2609.08337`) pairwise log-odds transport vs sampled reverse-KL. Active OPD plug-in. Does **not** replace OPD, RA-OPD, IDA-OPD, or TGOPD.
64. **OPD late-training stability**: **TV-OPD** (`method:tv-opd`, `arXiv:2609.08341`) sign of token advantages plus a shared TV scale. Active. Relate to RA-OPD / TrOPD / Stable-OPD without supersession. Does **not** replace OPD.
65. **Pass@K tree-rollout coverage**: **DATPO** (`method:datpo`, `arXiv:2609.08650`) difficulty-adaptive sentence-entropy trees. Active beside ES-reasoning. CISPO remains Pass@1; ES-reasoning remains the Pass@K / no-backward first hop.
66. **Weak-to-strong reverse distillation**: **OPRD** (`method:oprd`, `arXiv:2609.08798`) amplifies verifier-supported student gradients along the teacher policy-shift. Distinct from `method:w2s-opd` (matching). Code: raymin0223/on_policy_reverse_distillation. Does **not** replace OPD or CISPO.
67. **MoE PEFT adapter consolidation**: **ACE** (`method:ace-moe-peft`, `arXiv:2609.06072`, EMNLP 2026). Slug is `ace-moe-peft` because `method:ace` is Agentic Context Engineering. Active. Does **not** replace `method:lr-matters-lora`.
68. **Anisotropic per-rank LoRA LR**: **AnLR-LoRA** (`method:anlr-lora`, `arXiv:2609.05885`). Active beside NoRA. Quality default remains vanilla LoRA + rsLoRA + LR sweep.
69. **FP4 W4A4 noise law**: **KBBQ** (`method:kbbq`, `arXiv:2609.08135`). Active PTQ-style inference niche. Does **not** replace Quartet-II / MXFP4 hardware training.
70. **Genuine 1-bit PTQ**: **AF1** (`method:af1`, `arXiv:2609.06161`, EMNLP 2026 Main). Existing-checkpoint binarization. Does **not** replace Sparse-BitNet pretrain.
71. **Circuit-engagement RLVR data selection**: **CircuitLens** (`method:circuitlens`, `arXiv:2609.07183`, EMNLP 2026 Findings). Low-CRS decile can win on 7B medium math. Active. Does **not** replace CISPO.
72. **Long-context RL speculative draft co-train**: **Online Draft Co-Training** (`method:online-draft-cotrain`, `arXiv:2609.07108`, NeMo RL). Niche systems. Does **not** replace Miles or Uno.
73. **RLVR data-policy negative result**: **DataFlex-RL** (`method:dataflex-rl`, `arXiv:2609.06107`) — selection policies do not beat uniform GRPO at 95% CI in that study. Active note beside ThinkPrior. Does **not** replace CISPO.
74. **MoE sparsity HP transfer**: **MoE sparsity hyperparameter scaling** (`method:moe-sparsity-hp-scaling`, `arXiv:2609.08690`) LR/batch vs activation ratio. Active pretrain guidance. Does **not** replace DeepSeek-V4 / Kimi-K3.
75. **Verified-evidence OPSD sibling**: **VERPO** (`method:verpo`, `arXiv:2609.06100`) treats privileged evidence as a proposal on an outcome objective. Active beside VISTA. Does **not** replace CISPO or VISTA.
76. **MoE post-train router soft-anchor**: **RPB** (`method:rpb`, `arXiv:2609.08115`). Active MoE routing candidate. Does **not** replace SAPO.
77. **GRPO group verifier ICC**: **RLVR group correlation** (`method:rlvr-group-correlation`, `arXiv:2609.06386`, ρ≈0.53 / Kish n_eff≈1.70 at k=8). Analysis hygiene, not an optimizer. Does **not** replace CISPO.
78. **OPSD collapse playbook**: **One Symptom, Three Levers** (`method:opsd-collapse-review`, `arXiv:2608.25936`). Survey; no code. Does **not** replace VISTA, OPSA, or CISPO.
79. **Negative Self-Distillation**: **NSD** (`method:nsd`, `arXiv:2609.11699`). Diverges from a self-generated negative condition instead of imitating privileged traces. Active anti-collapse sibling on `task:privileged-teacher-opsd`. Does **not** replace VISTA, CISPO, OPD, or OPSA.
80. **Muon spectral-clip plug-in**: **Musec** (`method:musec`, `arXiv:2609.11655`). Clips momentum singular values instead of flattening them. Active. Does **not** replace Muon2 or MuonClip.
81. **Olympiad NL proof recipe**: **Nemotron IMO Gold** (`method:nemotron-imo-gold`, `arXiv:2609.10712`) on `task:olympiad-math-posttrain`. IMO 2026 30/42. Does **not** replace CISPO as Pass@1.
82. **Latent-space LM pretrain**: **NCP-ArchPreview** (`method:ncp-archpreview`, `arXiv:2609.10715`) on `task:latent-space-lm-pretrain`. Experimental. Does **not** replace Muon2 or OLMo-3.
83. **Harness × weight-update gotcha**: **On-policy expert correction** (`method:harness-onpolicy-correction`, `arXiv:2609.09134`). Full expert-trajectory SFT after harness evolution regresses. Does **not** replace mini-SWE-agent, Miles, or NeoHorse-1.
84. **Partial reasoning-trace SFT**: **Revisiting complete traces** (`method:partial-reasoning-traces`, `arXiv:2609.07103`). Prefer truncated traces. Does **not** replace OLMo-3 / Nemotron-Cascade 2.
85. **MoE × data-repetition gotcha**: **MoE data-repetition overfit** (`method:moe-data-repetition`, `arXiv:2609.11917`). MoEs hurt from ~4× repeats. Does **not** replace DeepSeek-V4 / Kimi-K3.
86. **122B terminal-MoE RL**: **T1** (`method:t1-terminal-rl`, `arXiv:2609.11042`) on slime. Active mention. Does **not** replace CANOPY, SAO, or Miles.
87. **Compute-matched looped MoE**: **SMELT** (`method:smelt`, `arXiv:2609.01343`) on `task:compute-matched-moe-looped-pretrain`. Loop middle 50% of MoE layers twice; match FLOPs / non-embedding params / KV. Active. Does **not** replace DeepSeek-V4 / Kimi-K3 / CE-MoE.
88. **Input-heavy agentic / KV-compressed CED serving**: **DeepSeek-V4.1-Flash** (`method:deepseek-v41-flash`) on `task:input-heavy-agentic-moe-serving`. 552B CED, 8B prefill / 16B decode, ~890 B/token global KV. First hop for that serving task only. Does **not** replace DeepSeek-V4 / Kimi-K3 as the MoE pretrain co-default, mini-SWE-agent, Miles, or Uno.
89. **Recurrent encoder-decoder LM**: **Recurrent Looped Transformer** (`method:recurrent-looped-transformer`) on `task:recurrent-encoder-decoder-lm`. Experimental. Causal encoder + all-token recurrent decoder; no measured results. Conceptual sibling of V4.1-Flash CED. Does **not** replace Muon2, NCP-ArchPreview, DeepSeek-V4 / Kimi-K3, or V4.1-Flash serving.
90. **Privileged-OPSD Fisher subspace**: **SCOPE-OPSD** (`method:scope-opsd`, `arXiv:2609.12579`) on `task:privileged-teacher-opsd`. Active hidden-state auxiliary. Does **not** replace VISTA, NSD, OPSA, OPD, or CISPO.
91. **Sparse local off-policy intervention RLVR**: **MInTRL** (`method:mintrl`, `arXiv:2609.12419`) on `task:math-code-rl-dense`. Active plug-in. Does **not** replace CISPO, SAPO, or SAO.
92. **MoE RL routing exploration**: **ESRL** (`method:esrl`, `arXiv:2609.13058`) on `task:math-code-rl-moe`. Active beside SAPO. Does **not** replace SAPO.
93. **Noisy-label DPO routing**: **PLC-DPO** (`method:plc-dpo`, `arXiv:2608.30597`, EMNLP 2026 Findings) on `task:direct-preference-alignment`. Active. Does **not** supersede OLMo-3 Dolci or SimPO.
94. **Post-train gated sparse attention**: **SAS** (`method:sas`, `arXiv:2609.13141`) on `task:posttrain-attention-sparsification`. First hop for that narrow task only. Does **not** replace RLM, Mamba-2, Uno, or mini-SWE-agent.
95. **Multilingual L2 reasoning SFT**: **Tiny Aya L2-Thinker** (`method:tiny-aya-l2-thinker`, `arXiv:2609.10445`) on `task:multilingual-l2-reasoning-sft`. First hop for in-language CoT only. Does **not** replace OLMo-3, Nemotron-Cascade 2, or CISPO.
96. **Discrete DLM curriculum RL**: **CanvasAnneal** (`method:canvasanneal`, `arXiv:2609.13060`) on `task:posttrain-diffusion`. Active niche. Does **not** replace DiffusionOPSD, Self-OPD, or Uno.
97. **Open-ended reward-system evolution**: **EvoRS** (`method:evors`, `arXiv:2609.12459`) beside CANOPY/DRACO. Active. Does **not** replace CANOPY or DRACO.
98. **Successful-strategy coverage**: **DDO** (`method:ddo`, `arXiv:2609.10052`) on preference post-train with a mention on outcome-only agents. Active. Does **not** replace OLMo-3, SimPO, CANOPY, or DRACO.
99. **Optimizer-shaped LoRA rank**: **Iso-LoRA** (`method:iso-lora`, `arXiv:2609.12123`) beside NoRA / AnLR-LoRA. Active. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
100. **MLLM online RL prompt curriculum**: **EPS Prompt Scaffolding** (`method:eps-prompt-scaffolding`, `arXiv:2609.15051`) on `task:mllm-rl-prompt-curriculum`. First hop for that narrow task only. Does **not** replace OraRL, DataFlex-RL, CISPO, SAPO, GRPO, CANOPY, or DIEM.
101. **Async RL adaptive sampling**: **Never Give Up (NGU)** (`method:ngu`, `arXiv:2609.13443`) on `task:math-code-rl-dense`. Keep sampling a prompt until ≥1 correct; reallocates async compute off easy prompts onto hard ones. Active plug-in. Does **not** replace CISPO, SAPO, GRPO, ThinkPrior, DIEM, GMTS, DataFlex-RL, or SAO.
102. **Drift-budget instruct FT**: **DCO** (`method:dco`, `arXiv:2609.13680`) on `task:instruct-sft-alignment`. Optimize update direction (layer-selective probe) under an anchored-KL budget. Active plug-in. Does **not** replace OLMo-3, lr-matters-lora, NoRA, Iso-LoRA, Delta Learning, or Open-MOPD.
103. **Privileged self-OPD Adaptive Retirement**: **RetireOPD** (`method:retireopd`, `arXiv:2609.20784`) on `task:outcome-only-long-horizon-agent-rl`. Drop the teacher when discrepancy stops shrinking and the student hits a fraction of teacher success, then pure RL. Active plug-in. Does **not** replace CANOPY, SAO, OPD, VISTA, or OPSA.
104. **Hybrid Think/NoThink length control**: **When2Think** (`method:when2think`, `arXiv:2609.19671`) on `task:math-code-rl-dense`. IDAC from offline reference accuracy/token stats. Active efficiency plug-in. Does **not** replace CISPO.
105. **Observation-token SFT before GRPO**: **ActObs** (`method:actobs`, `arXiv:2609.20715`) on `task:agentic-async-rl`. Supervises observation tokens already in traces; exploration changes after GRPO. Active plug-in. Does **not** replace SAO, mini-SWE-agent, or CANOPY.
106. **OPD EOS termination gotcha**: **OPD-EOS** (`method:opd-eos`, `arXiv:2609.20511`) on `task:student-distillation`. Teacher/student stop-id mismatch inflates length; semantic-class EOS is the fix. Niche. Does **not** replace OPD.
107. **Harness-layer token-efficient Pi mechanisms**: **SoL-Pi** (`method:sol-pi`, `arXiv:2609.20519`) on `task:agent-harness-runtime`. Auto-research RSI → Action Fusion / ObservationPack / reducer / compact. Active sibling of omp². Does **not** replace omp2-harness, mini-SWE-agent, or NeoHorse-1.
108. **Bias-only label-free TTRL**: **Bias-only TTRL** (`method:bias-only-ttrl`, `arXiv:2609.18587`) on `task:label-free-test-time-reasoner`. Majority-vote rewards on ~100K bias params. Niche. Does **not** replace TTPO.
109. **OPD TSD calibration**: **Cal-OPD** (`method:cal-opd`, `arXiv:2609.21619`) on `task:student-distillation` with a mention on `task:privileged-teacher-opsd`. Residual discrepancy beyond a probed teacher-self-deviation region (~52–65% retained). Active plug-in. Does **not** replace OPD, VISTA, or RetireOPD.
110. **Coding-agent RL env construction**: **CodeMidas** (`method:codemidas`, `arXiv:2609.22068`) on `task:coding-agent-rl-environment-construction`. Source-code-only env factory then GRPO. Active first hop for that task only. Does **not** replace CANOPY, SAO, Miles, or mini-SWE-agent.
111. **Hybrid GUI+code CUA train/eval**: **RecreationWorld** (`method:recreationworld`, `arXiv:2609.22000`) on `task:hybrid-computer-use-agent-rl`. Reference-as-oracle recreation across five platforms. Active first hop for that task only. Does **not** demote Claude computer-use on OSWorld 2.0.
112. **Repository-grounded skill synthesis**: **Code2Skill** (`method:code2skill`, `arXiv:2609.05571`) on `task:agent-memory`. Lift code units into verified skills before interaction experience. Active. Does **not** replace ACE.
113. **Region-level MLLM perception RL**: **Vision-RL2** (`method:vision-rl2`, `arXiv:2609.19745`) on `task:mllm-finegrained-perception-rl`. RoI proposal network + frozen reader; ~4× fewer visual tokens. Active first hop for that task only. Does **not** replace EPS prompt scaffolding or OraRL.
114. **Sparse OPD gradient-reliability plug-in**: **IER-OPD** (`method:ier-opd`, `arXiv:2609.24432`) on `task:student-distillation`. Information-efficiency ratio (teacher-gradient SNR under an optimal scalar baseline) fused with usefulness; 0.1%–1% token budgets match/exceed full OPD. Active. Does **not** replace OPD, CISPO, sparse-opd-supervision, IDA-OPD, or Cal-OPD.
115. **Regularized harness RSI**: **RRSI** (`method:rrsi`, `arXiv:2609.24972`) on `task:agent-harness-runtime` with a mention on `task:agentic-rsi-routing-posttrain`. Annealed edit budget + unexplored trajectories; critic+pruner against evolve-set memorization. Active. Does **not** replace omp2-harness, NeoHorse-1, SoL-Pi, mini-SWE-agent, or harness-onpolicy-correction.
116. **Harness distillation into weights**: **Harness-Zero** (`method:harness-zero`, `arXiv:2609.24974`) on `task:harness-distillation`. Agent-as-harness maps optimized-harness behaviors into a fixed target action space, then SFT; drop the specialized harness at deploy. Active first hop for that task only. Does **not** retarget omp2, NeoHorse-1, OPD, Open-MOPD, SAO, or CANOPY.
117. **System-One-controlled agentic memory**: **Jev-Mem** (`method:jev-mem`, `arXiv:2609.23986`) on `task:agent-memory`. Typed control plane for typing, routing, budget, traversal, scoring, stop; System Two only for hard reasoning. Active. Does **not** replace ACE or Code2Skill.
118. **Multi-turn tool-use trainability diagnostic**: **Critical-State RL** (`method:critical-state-rl`, `arXiv:2609.24985`) on `task:agentic-async-rl`. Nested sampling vs continuation noise; contextual-bandit at selected states. Active. No public code. Does **not** replace SAO, CANOPY, CISPO, or FoldGRPO.
119. **Critic-free PMD RLVR candidate**: **BPO** (`method:bpo`, `arXiv:2609.15987`) on `task:math-code-rl-dense`. Bellman telescoping of Policy Mirror Descent; complementary-token mismatch weight instead of an IS ratio. Active plug-in. No public code. Does **not** replace CISPO, SAPO, or SAO.
120. **Full-pipeline FP8 clip calibration**: **Calibrated Clipping** (`method:fp8-calibrated-clipping`, `arXiv:2609.22870`) on `task:frontier-rl-posttrain-stack`. Match FP8 lower-bound clip quantile to BF16 and rebalance the upper bound. Active. No public standalone repo. Does **not** replace Miles or CISPO.
121. **Agent continual learning**: **ACLArena** (`method:aclarena`, `arXiv:2609.23989`) on `task:agent-continual-learning`. Offline replay of high-quality trajectories plus routed LoRA experts specialized via RL. Active first hop for that task only. Does **not** replace CISPO, SAO, CANOPY, Miles, or mini-SWE-agent.
122. **Category-aware SWE expert RL**: **Category-Aware SWE Experts** (`method:category-aware-swe-experts`, `arXiv:2609.23377`) on `task:swe-agent-category-expert-rl`. SWE Labeler + RRE experts + label-routed MOPD. Active first hop for that task only. Does **not** replace CodeMidas, SAO, mini-SWE-agent, or Miles.
123. **Recursive harness RSI**: **AIDE2** (`method:aide2`, `arXiv:2609.26457`) on `task:agent-harness-runtime` with a mention on `task:agentic-rsi-routing-posttrain`. Outer-loop research agent rewrites its own harness; accepted rewrite is the next incumbent. Active. No public GitHub. Does **not** replace omp2-harness, RRSI, NeoHorse-1, SoL-Pi, or Harness-Zero.
124. **Actor-then-Critic IS**: **PACT** (`method:pact`, `arXiv:2609.26355`) on `task:token-level-critic-rl`. Axiomatic token credit (Completeness / Prefix Consistency / Neutrality) then Actor-then-Critic with IS on the critic. Active plug-in. Empty GitHub stub. Does **not** replace BPCO, CISPO, or SAO.
125. **Read-time trajectory curator**: **JitMem** (`method:jitmem`, `arXiv:2609.27334`) on `task:agent-memory`. Keep raw traces; curate at read time from immediate task success. Active. No public GitHub. Does **not** replace ACE, Code2Skill, or Jev-Mem.
126. **Mechanism-grounded agentic RL envs**: **VHD-Play** (`method:vhd-play`, `arXiv:2609.27321`) on `task:mechanism-grounded-agentic-rl-env`. Solve a math mechanism first, then render stateful tools. Active first hop for that task only (`sota_for: []`). No public GitHub. Does **not** replace CodeMidas, CANOPY, SAO, Miles, or mini-SWE-agent.
127. **Video RM / RGPO**: **RewardVerse** (`method:rewardverse`, `arXiv:2609.22947`) on `task:posttrain-diffusion`. Dynamic rubric + two-stage RGPO for video reward models. Active plug-in. Code: 2kxx/RewardVerse. Does **not** replace DiffusionOPSD, Self-OPD, or OraRL.
128. **Open 8-stage post-train recipe**: **Rufus-Air** (`method:rufus-air`, `arXiv:2609.29421`) on `task:frontier-rl-posttrain-stack`. Serial SFT→Reasoning RL→Coding RL→IF RL→General/Coding/Search Agent→RLHF on GLM-4.5-Air-Base (Slime+SGLang+Megatron). Active. No dedicated repo; host is THUDM/slime. Does **not** replace Miles, SAO, or CISPO.
129. **Latent OPD collapse schedule**: **LastOPD** (`method:lastopd`, `arXiv:2609.28845`) on `task:student-distillation`. Last-layer pre-LM-head latent loss, then ~10-step crossfade into reverse top-k OPD. Active. GitHub announced, 404 as of 2026-09-25. Does **not** replace OPD, Open-MOPD, Cal-OPD, or OPRD.
130. **Tool-agent segment credit**: **SLCA-GRPO** (`method:slca-grpo`, `arXiv:2609.29050`) on `task:tool-agent-segment-credit`. Routes tool advantages to tool tokens and summary advantages to summary tokens. Active first hop for that task only (`sota_for: []`). GitHub announced, 404 as of 2026-09-25; HF dataset live. Does **not** replace FoldGRPO, SAO, PACT, Critical-State RL, or CISPO.
131. **Direct-OPD JSD keep-mask**: **S²D-OPD** (`method:s2d-opd`, `arXiv:2609.29142`) on `task:student-distillation`. Keep top ~10% student states by teacher–reference JSD. Active. Review-anonymous code. Does **not** replace OPD, Cal-OPD, IER-OPD, LastOPD, or OPRD.
132. **Token-level multi-teacher router**: **MOPD-Router** (`method:mopd-router`, `arXiv:2609.30837`) on `task:student-distillation`. ExpertAlign over the full teacher pool with no domain labels. Active plug-in. Code: TURLEing/MOPD-Router. Does **not** replace Open-MOPD, OPD, S2D-OPD, Cal-OPD, IER-OPD, or LastOPD.
133. **Privileged-teacher co-evolution**: **DCE+SRCL** (`method:dce-srcl`, `arXiv:2609.30652`) on `task:privileged-teacher-opsd`. DCE refreshes the gold teacher each round; SRCL adds shorter verified rewrites. Active. No public GitHub. Does **not** replace VISTA (paper OPSD ~30% is not the library 64.8→66.9 bake-off).
134. **LoRA skill composition**: **READ** (`method:read-lora`, `arXiv:2609.31600`) on `task:lora-skill-composition`. Canonical factors + read-only coupling, then fold. Active first hop for that task only. No public code. Does **not** replace lr-matters-lora or AQLoRA-Q.
135. **Domain-normalized MOPD**: **DN-MOPD** (`method:dn-mopd`, `arXiv:2609.35347`) on `task:student-distillation`. Rescales labeled-routing OPD advantages by batch log-ratio std (clip 0.25–4). Active plug-in. Code: LiXin97/DN-MOPD. Does **not** replace Open-MOPD or MOPD-Router.
136. **MoE train–infer mismatch IS**: **CIS-RL** (`method:cis-rl`, `arXiv:2609.32444`) on `task:math-code-rl-moe`. Truncates log-odds displacement (confidence-dependent cap), not the raw IS ratio. Active plug-in. Code: kzhao5/CIS-RL. Does **not** replace CISPO, SAPO, or Miles.
137. **Least-square / off-policy OPD**: **LSPD** (`method:lspd`, `arXiv:2609.35505`) on `task:student-distillation`. Huber quadratic student–teacher logp matching + entropy; LSPD-RB replay. Active plug-in. Code: UNCSciML/LSPD. Does **not** replace OPD.
138. **Entropy×sign exploration credit**: **EAPO** (`method:eapo`, `arXiv:2609.33781`) on `task:math-code-rl-dense`. Reinforce high-entropy success, penalize low-entropy failure. Active plug-in. Code: wgcyeo/EAPO. Does **not** replace CISPO or Cliff.
139. **Coupling-routed teacher OPD**: **SAKI** (`method:saki`, `arXiv:2609.36601`) on `task:student-distillation`. TRB maximal coupling: accept keeps reverse-KL, correction is teacher top-1 NLL. Active. No public GitHub. Does **not** replace OPD, TrOPD, or RouteOPD.
140. **Cross-model all-fail salvage**: **GRAFT** (`method:graft`, `arXiv:2609.37868`) on `task:math-code-rl-dense`. Replace all-fail GRPO groups with mixed peer trajectories. Active plug-in. Distinct from VeriGate. No public GitHub. Does **not** replace CISPO, VeriGate, or Miles.
141. **Multi-teacher subspace protection**: **PMOPD** (`method:pmopd`, `arXiv:2609.34605`) on `task:student-distillation`. Dual projection of gradients and Adafactor updates; probe + cycling. Active. Paper Open-MOPD 63.54 is not the library 83.4% bake-off. No public GitHub. Does **not** replace Open-MOPD or DN-MOPD.
142. **Off-policy-teacher OPD adaptation**: **SCOUT** (`method:scout`, `arXiv:2609.38360`) on `task:student-distillation`. RL-adapts the teacher on student-generated prefixes. Complementary to TrOPD/SAKI. Active. No public GitHub. Does **not** replace OPD or TrOPD.
143. **Pivotal-mistake multi-turn OPD**: **PivotOPD** (`method:pivotopd`, `arXiv:2609.40285`) on `task:outcome-only-long-horizon-agent-rl`. Reverse-KL prevent + forward-KL recovery. +3.2 SWE-Bench Verified is distill transfer, not a harness ranking. Active. Project page. Does **not** replace CANOPY or OPD.
144. **Scale-collapse OPSD scaffolds**: **OASIS** (`method:oasis`, `arXiv:2609.37915`) on `task:privileged-teacher-opsd`. Supervise verified on-policy scaffolds; teacher context is another same-problem rollout. Active. No public GitHub. Does **not** replace VISTA or u-OPSD.
145. **Length-scaling tax mix**: **LSD** (`method:lsd`, `arXiv:2609.38854`) on `task:math-code-rl-dense`. Route solved groups to EMA OPD; keep RLVR on unsolved. Active. No public GitHub. Does **not** replace CISPO or Miles.
146. **Hindsight-divergence prefix reuse**: **HDL** (`method:hdl`, `arXiv:2609.36864`) on `task:math-code-rl-dense`. Branch GRPO groups at hindsight logp-change positions. Up to 2.5× fewer tokens / 1.8× faster rollouts vs GRPO. Active. Slime-based, no dedicated repo. Does **not** replace CISPO or GRAFT.
147. **Representation-residual distill**: **RIDE** (`method:ride`, `arXiv:2609.36484`) on `task:student-distillation`. Extrapolate RL-induced hidden-state residuals layerwise. Active. Code xixixixixxxx/RIDE. Does **not** replace OPD or S2D-OPD.
148. **Joint-outcome multi-task OPD**: **DuoOPD** (`method:duoopd`, `arXiv:2609.33711`) on `task:student-distillation`. Student outcome sets direction; joint teacher–student outcome sets support. Active. Code YongYuanDeAo/DuoOPD. Does **not** replace Open-MOPD or PMOPD.
149. **Act-first multi-turn OPD**: **ActFirst-OPD** (`method:actfirst-opd`, `arXiv:2609.36608`) on `task:outcome-only-long-horizon-agent-rl`. Inverse dynamics + async full-response distill. Active. Review-anonymous code. Does **not** replace CANOPY or OPD.
150. **Multi-reward RLVR aggregation**: **CorrGRPO** (`method:corrgrpo`, `arXiv:2609.36820`) + **DARA** (`method:dara`, `arXiv:2610.00574`) on `task:multi-reward-rlvr`. Dual-active (no head-to-head). Pearson covariance-norm vs inverse-sqrt density. Active. Code HKUST-KnowComp/CorrGRPO and zhaihaotian/DARA. Does **not** replace CISPO.
151. **Ternary column-wise one-sparse FT optimizer**: **TACO** (`method:taco`, `arXiv:2610.02199`) on `task:full-param-memory-efficient-pretrain`. 174× optimizer-state vs AdamW8bit on OPT-13B SST-2. Active. Code Jichao2357/TACO_optimizer. Does **not** replace SCALE or Muon2.
152. **MLLM spatial-hint privileged OPSD**: **Where-OPD** (`method:where-opd`, `arXiv:2610.02117`) on `task:privileged-teacher-opsd`. Textual object/coord hints from synthetic scenes. Active. Code sirkosophia/Where-OPD. Does **not** replace VISTA or Vision-RL2.
153. **Harness failure-pattern curriculum**: **ActiveSaddler** (`method:activesaddler`, `arXiv:2610.00906`) on `task:agent-harness-runtime`. Non-stationary bandit over failure-pattern arms. Active. Code microsoft/AutoSaddler. Does **not** replace omp2, RRSI, AIDE2, or NeoHorse-1.
154. **Cancellation-aware off-policy sequence mask**: **CARM** (`method:carm`, `arXiv:2610.02039`) on `task:frontier-rl-posttrain-stack`. Absolute token log-ratios before the threshold. Active. No public code. Does **not** replace CISPO, CIS-RL, or Miles.
155. **Neighborhood-expert privileged OPSD**: **N-OPSD** (`method:n-opsd`, `arXiv:2609.39687`) on `task:privileged-teacher-opsd`. Frozen local perturbations → denser supervision. Active. No public code. Does **not** replace VISTA, OASIS, or DCE+SRCL.
156. **Sharpening Tax / same-family OPD scaling** (claim notes, no new methods): `paper:sharpening-tax` (`arXiv:2610.01509`) on `task:passk-reasoning-coverage`; `paper:opd-same-family-scaling` (`arXiv:2609.32722`) on `method:opd`.
157. **Fully synthetic single-stage LLM pretrain**: **SYNTH / Baguettotron** (`method:synth`, `arXiv:2609.37891`) on `task:synthetic-single-stage-pretrain`. Wikipedia/Wikibooks seeds amplified into ~80B synthetic tokens; no separate SFT/RL. First hop is Baguettotron-600M (594M, 158B tokens, FActScore Table 1). Does **not** replace OLMo-3, Muon2, or Puro-2B. Distinct from `method:hive-synth`.
158. **Zero-natural-data self-play pretrain**: **Self-Play Pretraining with Zero Data** (`method:self-play-pretraining`, `arXiv:2609.30063`) on `task:zero-natural-data-self-play-pretrain`. Experimental first hop (`sota_for: []`): UTM generator + byte NTP from random init, scale <25M. Does **not** replace J-Zero (post-train) or SYNTH (Wikipedia seeds).
159. **Sampling SFT**: **Sampling SFT** (`method:sampling-sft`, `arXiv:2610.02140`) on `task:math-code-rl-dense`. Active plug-in. MCMC-projects expert traces then ordinary SFT. Vanilla SFT still loses to GRPO; Sampling SFT then GRPO is best. Mention on `task:privileged-teacher-opsd`. Does **not** replace CISPO or VISTA.
160. **MuonIO**: **MuonIO** (`method:muonio`, `arXiv:2610.02705`) on `task:llm-pretraining-optimization`. Active plug-in. \(1\to 2\) embeddings / \(2\to\infty\) LM head instead of AdamW. C4 val PPL 60M/130M/1B 28.366/23.617/14.374 vs Muon Tuned 28.502/24.238/14.527. No public code. Does **not** replace Muon2.
161. **SF-MOPD**: **SF-MOPD** (`method:sf-mopd`, `arXiv:2610.02324`) on `task:student-distillation`. Active plug-in. Slow (EMA) / fast student coupling. Qwen3-VL All Avg 8B 67.7 vs MOPD 65.5 vs Open-MOPD 64.2 (paper Open-MOPD 64.2 is not the library 83.4% bake-off). No public code. Does **not** replace Open-MOPD.
162. **LMOPD**: **LMOPD** (`method:lmopd`, `arXiv:2610.02359`) on `task:student-distillation`. Active plug-in. Lexicographic priority among reward-specialist teachers. 30B-A3B two-expert retained-gain avg 84.4 vs Rewarded Soup 67.1. Mention on `task:multi-reward-rlvr`. No public code. Does **not** replace Open-MOPD or CorrGRPO/DARA.
163. **Latent-MOPD**: **Latent-MOPD** (`method:latent-mopd`, `arXiv:2610.02381`) on `task:student-distillation`. Active plug-in. Hidden-state multi-teacher OPD. Same-family 1.5B last-3 Norm 1.05 vs token-only 0.90. Code fangzy96/Latent-MOPD. Does **not** replace Open-MOPD.
164. **RP-OPD then RL**: **RP-OPD** (`method:rp-opd`, `arXiv:2610.02781`, NeurIPS 2026) on `task:student-distillation`. Active plug-in. Rubric-privileged OPD warm start then rubric RL. Qwen2.5-7B HealthBench/ResearchQA/RubricHub 0.673/0.797/0.829 vs SFT+RL 0.607/0.721/0.815. Beside `method:opd-then-rlvr` (verifiable). No public code. Does **not** replace OPD.
165. **Air-OPD**: **Air-OPD** (`method:air-opd`, `arXiv:2610.02700`) on `task:privileged-teacher-opsd`. Active plug-in. Adaptive iterative error-to-repair guidance. Qwen3-4B Math Avg External-G 66.7 / Self-G 65.8 vs OPSD 63.1. No public code. Does **not** replace VISTA or OASIS.
166. **RC-OPD**: **RC-OPD** (`method:rc-opd`, `arXiv:2610.03515`) on `task:privileged-teacher-opsd`. Active plug-in. Root-cause diagnosis then differentiated prefix/error distillation. Qwen3-1.7B/4B/8B Avg@4 44.17/66.11/66.94 vs OPSD 40.28/62.50/63.33. Code Starrylay/RC-OPD. Does **not** replace VISTA or OASIS.
167. **AdaStep**: **AdaStep** (`method:adastep`, `arXiv:2610.03223`) on `task:tool-agent-segment-credit`. Active plug-in. Per-state shrinkage of step-level advantage. Qwen3-4B vs GiGPO 93.01/86.58/88.76/80.27/48.70 vs 88.02/83.07/87.34/78.28/46.67. Mention on `task:outcome-only-long-horizon-agent-rl`. No public code. Does **not** replace SLCA-GRPO or CANOPY.
168. **Follow the Winners**: **FTW** (`method:ftw`, `arXiv:2610.03361`, NeurIPS 2026) on `task:agentic-async-rl`. Active plug-in. CEM-style critic-free RFT from replay when group rollouts are impractical. Search-R1 Qwen2.5-3B-Instruct FTW-K1-C4 35.46±0.15 vs GRPO 33.6. No public code. Does **not** replace SAO.
169. **SCAD**: **SCAD** (`method:scad`, `arXiv:2610.03372`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Structured planning/subtask credit + local-context distillation. Qwen3-4B text Avg 46.10 vs ATOD 41.62 / FoldGRPO 39.60. No public code. Does **not** replace CANOPY or PivotOPD.
170. **Mesh Learning**: **Mesh Learning** (`method:mesh-learning`, `arXiv:2610.02835`) on `task:math-code-rl-dense`. Active plug-in. Coach Prompting + strategy-balancing heads against catastrophic strategy collapse. Qwen3-4B m=4 AIME26 56.7 vs GRPO 43.3. Code Ayanami-0123/Open-Mesh-Learning. Does **not** replace CISPO.
171. **Trained Agentic Context Management**: **TACM** (`method:tacm`, `arXiv:2610.02404`) on `task:long-context-prompt-offload`. Active plug-in. Self-call + range-read harness at 8K. Qwen3.6-35B-A3B 8K vs GPT-5.4 1M OOLONG-synth 80K 0.561 vs 0.539. Code brycesandlund/infinite-context. Does **not** replace RLM.
172. **LESSER**: **LESSER** (`method:lesser`, `arXiv:2610.03702`) on `task:training-data-attribution`. Active plug-in. Output-layer-gradient data selection; 9.7× SFT / 3.0× RL vs 4-ckpt LESS. No public code. Does **not** replace MAGIC.
173. **OPSFT**: **OPSFT** (`method:opsft`, `arXiv:2609.36659`) on `task:instruct-sft-alignment`. Active plug-in. Projects SFT onto the on-policy parameter direction. Qwen3-4B DeepMath mean 40.11 vs GRPO 38.96 vs SFT 34.22 (6.4h vs 16.5h). Mention on `task:math-code-rl-dense`. Code ssfgunner/OPSFT. Does **not** replace OLMo-3 or CISPO.
174. **MetaRubric**: **MetaRubric** (`method:metarubric`, `arXiv:2610.02824`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Learns rubric rewards against Vacuous Credit. Qwen3-4B PubMedQA 78.40 vs GRPO 72.40. Code metarubric/metarubric. Does **not** replace CANOPY or DRACO.
175. **OPD / stale-RL claim notes** (no new methods): `paper:opd-gains-collapse` (`arXiv:2610.03185`) on `method:opd` (code HancCui/opd_hacking); `paper:on-policy-or-off-policy` (`arXiv:2609.35259`) on `method:opd`; `paper:divergence-entropy-distillation` (`arXiv:2610.03529`) on `method:opd` (code NicolasZucchet/Entropy-in-distillation); `paper:probe-the-harness` (`arXiv:2610.02911`) on CIS-RL / CARM / SAO. SAN is not a library method.
176. **ORCA**: **ORCA** (`method:orca`, `arXiv:2610.06116`) on `task:llm-pretraining-optimization`. Active plug-in. Temporary strong soft-orthogonality then remove. LLaMA/Qwen3/fine-grained MoE 130M–8B; lower final val loss than Muon. No public code. Does **not** replace Muon2.
177. **ExpertMuon-Compass**: **ExpertMuon-Compass** (`method:expertmuon-compass`, `arXiv:2610.04140`) on `task:llm-pretraining-optimization`. Active plug-in. Per-expert Muon step multipliers from update–gradient alignment. No public code. Does **not** replace Muon2 or MuonClip.
178. **Clean / Q-Clean**: **Clean** (`method:clean`, `arXiv:2610.04204`) on `task:llm-pretraining-optimization`. Active plug-in. Nyström SOAP; Q-Clean >50% optimizer mem vs Muon on LLaMA-1.3B. No public code. Does **not** replace Muon2, KL-SOAP, or SCALE.
179. **DGA-Muon**: **DGA-Muon** (`method:dga-muon`, `arXiv:2610.06578`) on `task:llm-pretraining-optimization`. Active plug-in. NorMuon adaptivity is mostly orthogonalization geometry. No public code. Does **not** replace Muon2 or SF-NorMuon.
180. **Data-constrained pretrain**: **Repeated-Token Worth** (`method:repeated-token-worth`, `arXiv:2610.05591`) + **Repetition-Count Selection** (`method:repetition-count-selection`, `arXiv:2610.05126`) on `task:data-constrained-pretrain`. Dual-active first hops (`sota_for: []`). Second epoch nearly as valuable as fresh; ~15 epochs at 127M to ~4 at 2B; 520M Proof-Pile-2 r=8 beats r=16. No public code. Does **not** replace OLMo-3, Muon2, or MoE data-repetition.
181. **Looped Models Done Right**: **Looped Models Done Right** (`method:looped-models-done-right`, `arXiv:2610.06833`) on `task:recurrent-encoder-decoder-lm`. Active plug-in. Huginn-style fixed-point loops; 1.6B 3× smaller KV matches full-cache average. Code ifm-ai/xllm-loop. Does **not** replace RLT or SMELT.
182. **ResOPD**: **ResOPD** (`method:resopd`, `arXiv:2610.04882`) on `task:student-distillation`. Active plug-in. Unbiased full-vocab reverse-KL under sparse Top-k via tail residualization. GitHub InternLM/ResOPD 404 (`code_status: announced`). Does **not** replace OPD or sparse-opd-supervision.
183. **Flash-OPD**: **Flash-OPD** (`method:flash-opd`, `arXiv:2610.06105`) on `task:student-distillation`. Active plug-in. First-passage adaptive rollout horizon; 2.2×–7.5× vs OPD. Code Onedean/Flash-OPD. Does **not** replace OPD.
184. **Prep-OPD**: **Prep-OPD** (`method:prep-opd`, `arXiv:2610.04950`) on `task:student-distillation`. Active plug-in. Prepare-then-freeze teacher RL vs SCOUT interleaved. 4B→1.7B +8.28 vs OPD. No public code. Does **not** replace OPD or SCOUT.
185. **DiffGate**: **DiffGate** (`method:diffgate`, `arXiv:2610.04596`) on `task:student-distillation`. Active plug-in. Difficulty-gated OPD+GRPO. Qwen3-0.6B/1.7B code avg@8 +1.7/+1.8 vs GRPO. No dedicated repo. Does **not** replace OPD, OPD-then-RLVR, or CISPO.
186. **OPPD**: **OPPD** (`method:oppd`, `arXiv:2610.06804`) on `task:student-distillation`. Active plug-in. SMC sequence-level power distillation. MATH500 +23.0 / GSM8K +27.3 vs untrained. Code ArminAzizi98/OPPD. Does **not** replace OPD or CISPO.
187. **E2-OPSD / OG-OPSD**: **E2-OPSD** (`method:e2-opsd`, `arXiv:2610.05048`) + **OG-OPSD** (`method:og-opsd`, `arXiv:2610.05070`) on `task:privileged-teacher-opsd`. Active plug-ins. Entropy-overshoot and outcome-guided OPSD stability. Linked from `method:opsd-collapse-review`. No public code. Does **not** replace VISTA or u-OPSD.
188. **Off-policy grafting**: **Off-policy grafting** (`method:off-policy-grafting`, `arXiv:2610.05872`) on `task:agent-continual-learning`. Active plug-in. Donor-checkpoint merge beats OPSD for CL. Distinct from `method:graft`. No public code. Does **not** replace ACLArena.
189. **ThunderSyncRL**: **ThunderSyncRL** (`method:thundersyncrl`, `arXiv:2610.05935`) on `task:agentic-async-rl`. Active plug-in. Lossless gradient/rollout overlap; 1.9× vs sync, +2.47pp vs async. No public code. Does **not** replace SAO or Miles.
190. **LoGRA**: **LoGRA** (`method:logra`, `arXiv:2610.06647`) on `task:math-code-rl-dense`. Active plug-in. Low-rank gradient sketches; up to 45.7% RL memory reduction. No public code. Does **not** replace CISPO or SCALE.
191. **ExPPO**: **ExPPO** (`method:exppo`, `arXiv:2610.04011`) on `task:math-code-rl-dense`. Active plug-in. Surprisal+pass-rate advantage shaping. Code jinhangzhan/ExPPO. Does **not** replace CISPO.
192. **MEND**: **MEND** (`method:mend`, `arXiv:2610.05954`) on `task:posttrain-diffusion`. Active plug-in. Proximal velocity matching; ~100 updates vs Flow-GRPO ~4k. No public code. Does **not** replace DiffusionOPSD or Self-OPD.
193. **OnePO**: **OnePO** (`method:onepo`, `arXiv:2610.05966`) on `task:instruct-sft-alignment`. Active plug-in. SFT-free RL-only domain adaptation; HealthBench 67.2 / 20K. Code FreedomIntelligence/HuatuoGPT-3. Does **not** replace OLMo-3 or CISPO.
194. **MOPD / OPD claim notes** (no new methods): `paper:rethink-mopd` (`arXiv:2610.04272`) on `method:open-mopd` (tuned SFT/Soft-KD may suffice; announced GitHub 404).
195. **Cross-Tokenizer OPD**: **Cross-Tokenizer OPD** (`method:cross-tokenizer-opd`, `arXiv:2610.08448`) on `task:cross-tokenizer-opd`. Active first hop (`sota_for: []`). Strict 1:1 covers 85.57–96.98% of student tokens; k=16 retains ≥96% of full shared-vocab OPD. Does **not** replace OPD.
196. **TRACE / TRIAGE**: **TRACE** (`method:trace`, `arXiv:2610.07767`) + **TRIAGE** (`method:triage`, `arXiv:2610.07043`) on `task:fp4-rl-train-rollout-alignment`. Dual-active first hops (`sota_for: []`). Rollout-guided QAT vs direction-aware NVFP4 mismatch. No head-to-head. Does **not** replace Quartet-II.
197. **NeMo-DCR**: **NeMo-DCR** (`method:nemo-dcr`, `arXiv:2610.08430`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Bit-exact delta-compressed refit; ~1% of BF16 weights change per step. Code NVIDIA-NeMo/RL PR #2444. Does **not** replace Miles.
198. **NP-OPD**: **NP-OPD** (`method:np-opd`, `arXiv:2610.07874`) on `task:student-distillation`. Active plug-in. Negative-policy rollouts when teacher/student overlap is low. Code naver-ai/np-opd. Related to NSD. Does **not** replace OPD or NSD.
199. **Adam shared-β cubic rule**: **Adam Shared-Beta Cubic Rule** (`method:adam-beta-cubic`, `arXiv:2610.08624`) on `task:llm-pretraining-optimization`. Active plug-in. 200-update pilot; 40.7% lower mean relative val gap vs β=0.95. Code AlbertoFdezHdez/Adam_beta_rule_cubic. Does **not** replace Muon2 or AdamW.
200. **BulkBoost**: **BulkBoost** (`method:bulkboost`, `arXiv:2610.07497`) on `task:llm-pretraining-optimization`. Active plug-in. Two-band MP-calibrated Muon spectral reweight; fine-grained maps unnecessary. Does **not** replace Muon2.
201. **DRMoET**: **DRMoET** (`method:drmoet`, `arXiv:2610.07207`, NeurIPS 2026) on `task:pretrain-moe-frontier`. Active plug-in. DRO MoE load-balancing; FLAME-MoE 10.3B 0.6767 vs 0.6625. Code MAPS-research/DRMoET. Does **not** replace DeepSeek-V4 / Kimi-K3.
202. **Hierarchical MoE routing control**: **Hierarchical MoE Routing Control** (`method:hierarchical-moe-routing-control`, `arXiv:2610.07332`) on `task:math-code-rl-moe`. Active plug-in. Operation-type experts during agentic RL; >10-point AppWorld / AutomationBench. Beside ESRL / RPB. Does **not** replace SAPO or CANOPY.
203. **FC-SWE**: **FC-SWE** (`method:fc-swe`, `arXiv:2610.07898`) on `task:swe-agent-category-expert-rl`. Active plug-in. Failure-conditioned recovery. SWE-bench Verified 500 Resolved@1 41.7 vs GRPO 38.9. Does **not** replace Category-Aware SWE Experts.
204. **RGPO / GA-GRPO**: **RGPO** (`method:rgpo`, `arXiv:2610.07342`, NeurIPS 2026) on `task:math-code-rl-dense`. Active plug-in. Adaptive GT rationale scaffolding. Theory sibling `paper:ga-grpo` (`arXiv:2610.06861`). Code VietHoang1512/rgpo. Does **not** replace CISPO.
205. **Privileged Context as Drift**: **Privileged Context as Drift** (`method:privileged-context-drift`, `arXiv:2610.07842`) on `task:privileged-teacher-opsd`. Niche evidence. Content drives KL 5.1× more than source. Does **not** replace VISTA.
206. **OPD-for-safety backdoor** (no new method): `paper:opd-safety-backdoor` (`arXiv:2610.07654`) on `method:opd`. 3% poison → up to 70% ASR. Warning on OPD used for safety alignment.
207. **A2D**: **A2D** (`method:a2d`, `arXiv:2610.08108`) on `task:diffusion-lm-ar-delta-recycle`. Active first hop (`sota_for: []`). Recycle an AR post-training delta onto a converted dLLM. Does **not** replace DiffusionOPSD / Self-OPD / CanvasAnneal.
208. **MASKerade**: **MASKerade** (`method:maskerade`, `arXiv:2610.07809`) on `task:dense-to-moe-upcycling`. Active first hop (`sota_for: []`). Learned binary-mask experts over a frozen FFN. Code Ming-K9/MASKerade. Does **not** replace DeepSeek-V4 / Kimi-K3.
209. **DART-ES**: **DART-ES** (`method:dart-es`, `arXiv:2610.06993`) on `task:passk-reasoning-coverage`. Active plug-in. Difficulty-aware reweight + targeted replay. Code szs777/DART-ES-Code. Does **not** replace ES-reasoning or CISPO.
210. **MetaOPD**: **MetaOPD** (`method:metaopd`, `arXiv:2610.11989`) on `task:student-distillation`. Active plug-in. Bilevel token weights from post-update validation NLL. Avg@8/Pass@8 +1.99/+5.97 (0.6B), +2.25/+6.41 (1.7B). No public code. Does **not** replace OPD or IER-OPD.
211. **DIAL-OPD**: **DIAL-OPD** (`method:dial-opd`, `arXiv:2610.11659`) on `task:student-distillation`. Active plug-in. Probability-space keep-mask; +5.25pp at 40% tokens; Pass@16 13.33→26.67. Code EIT-NLP/DIAL-OPD. Does **not** replace OPD.
212. **Semi-OPD**: **Semi-OPD** (`method:semi-opd`, `arXiv:2610.11291`) on `task:student-distillation`. Active plug-in. Freeze rollouts at the initial student. 14/17 pairs; up to +13.6% / 11.4× vs live OPD when overlap is low. No public code. Does **not** replace OPD.
213. **Delta-MOPD**: **Delta-MOPD** (`method:delta-mopd`, `arXiv:2610.10460`) on `task:student-distillation`. Active plug-in. Teacher-minus-base logit shifts. +4.11 Math / +1.95 five-benchmark. Paper Open-MOPD is not the library 83.4% bake-off. No public code. Does **not** replace Open-MOPD.
214. **GRPODropout**: **GRPODropout** (`method:grpodropout`, `arXiv:2610.11854`) on `task:math-code-rl-dense`. Active plug-in. Drops high-probability positive-advantage traces. Code hexuandeng/GRPODropout. Does **not** replace CISPO.
215. **ExpDis**: **ExpDis** (`method:expdis`, `arXiv:2610.10536`) on `task:math-code-rl-dense`. Active plug-in. Novelty-rewarded explorers distilled into a student without novelty. Beats DAPO at matched wall-clock. Code SaifPunjwani/Exploration-Distillation. Does **not** replace CISPO or ExPPO.
216. **SCAPO**: **SCAPO** (`method:scapo`, `arXiv:2609.40360`) on `task:math-code-rl-dense`. Active plug-in. Semifactual token credit. Qwen3-4B/1.7B AIME +5.63/+4.17 vs GRPO. Code DtYXs/SCAPO. Does **not** replace CISPO or Cliff.
217. **ReSPO**: **ReSPO** (`method:respo`, `arXiv:2609.35433`) on `task:math-code-rl-dense`. Active plug-in. Two-branch alpha-divergence sequence kernel instead of IS clip. Code yhangchen/ReSPO-code. Mention on `task:frontier-rl-posttrain-stack`. Does **not** replace CISPO or CARM.
218. **SRD**: **SRD** (`method:srd`, `arXiv:2610.08077`) on `task:math-code-rl-dense`. Active plug-in. Hindsight-to-foresight when groups are silent. Up to +24.2pp; 2B all-fail 0.0% vs 60.6%. Code SalesforceAIResearch/SRD. Mentions on `task:all-zero-verifier-groups` / `task:privileged-teacher-opsd`. Does **not** replace CISPO, VeriGate, or VISTA.
219. **KLPO**: **KLPO** (`method:klpo`, `arXiv:2610.08963`) on `task:agentic-async-rl`. Active plug-in. Sampler-anchored KL least-squares; one rollout; no IS clip. Code yifanzhang-pro/KLPO. Does **not** replace SAO.
220. **COPC**: **COPC** (`method:copc`, `arXiv:2610.09597`) on `task:agentic-async-rl`. Active plug-in. Coupled policy-side IS and advantage-staleness TD correction. 1.7× vs sync PPO; 64-step staleness. No public code. Does **not** replace SAO.
221. **ZIP-SR**: **ZIP-SR** (`method:zip-sr`, `arXiv:2610.12444`) on `task:llm-pretraining-optimization`. Active plug-in. 4-bit AdamW second-moment codebook with preconditioner-space SR. Up to 70% TorchAO gap cut. Mention on `task:full-param-memory-efficient-pretrain`. No public code. Does **not** replace Muon2, SCALE, or TACO.
222. **Spectrally Targeted Muon**: **Spectrally Targeted Muon** (`method:spectrally-targeted-muon`, `arXiv:2610.10965`) on `task:llm-pretraining-optimization`. Active plug-in. Small singular values carry the Muon gain. Not a 7B bake-off. No public code. Does **not** replace Muon2, BulkBoost, or Musec.
223. **SAPD**: **SAPD** (`method:sapd`, `arXiv:2610.09665`) on `task:privileged-teacher-opsd`. Active plug-in. Rollout-free step-aligned privileged distillation. ~2× vs on-policy. Code Miaow-Lab/SAPD. Does **not** replace VISTA or OPD.
224. **OnlineQAT**: **OnlineQAT** (`method:onlineqat`, `arXiv:2610.09346`) on `task:full-lowbit-finetune`. Active plug-in. Block-wise QAT then on-policy reverse-KL. Qwen3-1.7B 57.28 W3A16 / 32.52 W2A16. No public code. Does **not** replace GradCodeS, OPD, or Quartet-II.
225. **MiMo-V2.6**: **MiMo-V2.6** (`method:mimo-v26`, `arXiv:2610.11959`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Router freeze, groupwise agentic grading, 1568 samples / 2.7–3.7B tokens/step. `code_status: announced`. Does **not** replace Miles, Rufus-Air, or SAO.
226. **OPD claim notes** (no new methods): `paper:opd-vanishing-signals` (`arXiv:2610.11247`) larger-scale teachers starve OPD gradients (25.1% vs 96.2% loss reduction); `paper:opd-skill-not-knowledge` (`arXiv:2610.09639`) reverse-KL transfers skill, not facts.
227. **DiffusionART**: **DiffusionART** (`method:diffusionart`, `arXiv:2610.12572`) on `task:posttrain-diffusion`. Active plug-in. Aggregation-first reward tilting; ~12× fewer GPU-hrs vs DiffusionNFT / Flow-GRPO-Fast on HunyuanVideo-13B. Code vanzll/DiffusionART. Does **not** replace DiffusionOPSD, Self-OPD, or MEND.
228. **CAST**: **CAST** (`method:cast`, `arXiv:2610.13257`) on `task:cross-tokenizer-opd`. Active plug-in. Chunk-credit alignment after correspondence. +2.45 / +1.32 vs strongest evaluated baseline. No public code. Does **not** replace Cross-Tokenizer OPD or OPD.
229. **State-OPD**: **State-OPD** (`method:state-opd`, `arXiv:2610.13238`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Teacher targets on matched interaction states. Qwen3-4B macro 31.74 vs 26.07. No public code. Does **not** replace CANOPY, OPD, PivotOPD, or ActFirst-OPD.
230. **RPD-OPD**: **RPD-OPD** (`method:rpd-opd`, `arXiv:2610.13205`) on `task:student-distillation`. Active plug-in. Expert-minus-reference log-ratio transfer. Scale-only residuals fail. No public code. Does **not** replace OPD.
231. **SynthSelf**: **SynthSelf** (`method:synthself`, `arXiv:2610.13113`) on `task:agent-continual-learning`. Active plug-in. Same-family aligner rewrite for small-model SDFT. No public code. Does **not** replace ACLArena or OPD.
232. **S³R**: **S3R** (`method:s3r`, `arXiv:2610.13202`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Same-policy sparse-draft / dense-verify RL rollouts. 1.39×–1.35×. No public code. Does **not** replace Miles or CISPO.
233. **MCGPO**: **MCGPO** (`method:mcgpo`, `arXiv:2610.13755`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Matched-context pairwise credit. +3.96 / +5.16pp WebShop Qwen3-4B/8B vs GraphGPO. No public code. Does **not** replace CANOPY or SAO.
234. **SoftwareGym**: **SoftwareGym** (`method:softwaregym`, `arXiv:2610.12611`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. Synthesized GUI apps; OSWorld Pass@3 41.39%→56.97% is transfer, not paper-protocol ranking. No public code. Does **not** replace RecreationWorld or Claude computer-use.
235. **ProgramGym**: **ProgramGym** (`method:programgym`, `arXiv:2610.13395`) on `task:coding-agent-rl-environment-construction`. Active plug-in. From-scratch program reproduction. Qwen3.8-27B 34.87%→42.84% SFT / Program-Agent 55.71%. `code_status: announced`. Does **not** replace CodeMidas or mini-SWE-agent.
236. **AgentTune**: **AgentTune** (`method:agenttune`, `arXiv:2610.13335`) on `task:agentic-async-rl`. Active plug-in. Shared EventLog lifecycle. Code Lexsi-Labs/AgentTune. Does **not** replace SAO or Miles.
237. **TAPO**: **TAPO** (`method:tapo`, `arXiv:2610.13020`) on `task:math-code-rl-dense`. Active plug-in. Trajectory state-distribution correction. Up to +48% math / +12% coding vs GRPO. No public code. Does **not** replace CISPO.
238. **GPPO**: **GPPO** (`method:gppo`, `arXiv:2610.13015`) on `task:math-code-rl-dense`. Active plug-in. f-divergence PPO geometry. Up to +50% math / +14% coding vs GRPO. No public code. Does **not** replace CISPO.
239. **DualQuant**: **DualQuant** (`method:dualquant`, `arXiv:2610.13767`) on `task:fp4-hardware-training`. Active plug-in. Calibration-free dual-scale W+A PTQ. Packed W4A4 up to 2.61× memory cut. No public code. Does **not** replace Quartet-II, KBBQ, or AQLoRA-Q.
240. **STAPLE**: **STAPLE** (`method:staple`, `arXiv:2610.12599`) on `task:dense-to-moe-upcycling`. Active plug-in. Token-indexed embedding residuals, not routed experts. No public code. Does **not** replace MASKerade or DeepSeek-V4 / Kimi-K3.
241. **TreeHCA**: **TreeHCA** (`method:treehca`, `arXiv:2610.12828`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Hindsight-guided tree exploration plus turn-level backup. GitHub TheBlackCat22/TreeHCA 404. Does **not** replace CANOPY or PACT.
242. **CV-OPD**: **CV-OPD** (`method:cv-opd`, `arXiv:2610.13264`) on `task:student-distillation`. Active plug-in. Contrastive crop teachers against VLM visual shortcuts. No public code. Does **not** replace OPD or Where-OPD.
243. **CC-OPSD**: **CC-OPSD** (`method:cc-opsd`, `arXiv:2610.13744`) on `task:privileged-teacher-opsd`. Active plug-in. Critique-conditioned scoring. No public code. Does **not** replace VISTA or SRD.
244. **ReHarness**: **ReHarness** (`method:reharness`, `arXiv:2610.12668`) on `task:agent-continual-learning`. Active plug-in. Backward-revises retrieved reflections. No public code. Does **not** replace ACLArena, ACE, or omp2.
245. **CBPO**: **CBPO** (`method:cbpo`, `arXiv:2610.12830`) on `task:math-code-rl-dense`. Active plug-in. Unified demo+rollout regression. +2.33 avg@32 / +4.44 pass@32 vs SFT then DAPO. No public code. Does **not** replace CISPO.
246. **MagicBeanStalk**: **MagicBeanStalk** (`method:magicbeanstalk`, `arXiv:2610.12659`) on `task:math-code-rl-dense`. Active plug-in. Recursive calibrated children from always-fail seeds. gpt-oss-120b 61.2→69.8. No public code. Does **not** replace CISPO, VeriGate, or SRD.
247. **PPO-FP16**: **PPO-FP16** (`method:ppo-fp16`, `arXiv:2610.13306`) on `task:continuous-control-world-model`. Active plug-in. Residual-protected half-precision PPO for control, not LLM RL. No public code. Does **not** replace EfficientTDMPC.
248. **SoloQ**: **SoloQ** (`method:soloq`, `arXiv:2610.07121`) on `task:fp4-hardware-training`. Active plug-in. Calibration-free dLLM PTQ. GitHub Intelligent-Computing-Lab-Panda/SoloQ 404. HF Daily 2026-10-12. Does **not** replace Quartet-II or A2D.
249. **TIPS**: **TIPS** (`method:tips`, `arXiv:2609.36641`) on `task:all-zero-verifier-groups`. Active plug-in. Outcome-only RL inducing a generative PRM. ProcessBench F1 85.2. Code RUCBM/TIPS. HF Daily 2026-10-12. Does **not** replace VeriGate, SRD, or CISPO.
250. **ELR**: **ELR** (`method:elr`, `arXiv:2610.12582`) on `task:elastic-depth-looped-lm`. Active first hop (`sota_for: []`). Mixed-depth looped LM. 4B dense 1 loop −0.52 / 4 loops +7.25; 30B-A3B +1.04 / +4.75. No public code. Does **not** replace Looped Models Done Right or SMELT.
251. **MSAR**: **MSAR** (`method:msar`, `arXiv:2610.13630`) on `task:llm-pretraining-optimization`. Active plug-in. Beats vanilla/mHC/AttnRes on 12 benches at 18B and 28B MoE; iso-loss 1.58× vs 1.35× AttnRes, 1.30× mHC. Code jianke0604/MSAR. Does **not** replace Muon2, AttnRes, or mHC.
252. **BranchOPD**: **BranchOPD** (`method:branchopd`, `arXiv:2610.13481`) on `task:student-distillation`. Active plug-in. +18.55pp math avg@16, +13.8pp ALFWorld vs vanilla OPD. `code_status: announced` (chendy25/BranchOPD empty stub). Mention on `task:outcome-only-long-horizon-agent-rl`. Does **not** replace OPD or CANOPY.
253. **SemiCat**: **SemiCat / DoubleCat** (`method:semicat`, `arXiv:2610.13834`) on `task:continuous-diffusion-lm-pretrain`. Active first hop (`sota_for: []`). SemiCat 49.94% TinyGSM; 1.7B beats discrete diffusion on 4/6 likelihood evals. Experimental. No public code. Does **not** replace A2D or CanvasAnneal.
254. **TerminalHorizon**: **TerminalHorizon** (`method:terminalhorizon`, `arXiv:2610.13166`) on `task:coding-agent-rl-environment-construction`. Active plug-in. 1,535 envs; SFT Qwen3.5-27B TB1.0 55.0 / TB2.1 46.82→60.67. Project zs1314.github.io/TerminalHorizon. Does **not** replace CodeMidas or T1.
255. **UGPC**: **UGPC** (`method:ugpc`, `arXiv:2610.12933`) on `task:student-distillation`. Active plug-in. CoT-SFT contraction at 0.22–1.91% of full-SFT budget. Code Jackbrocp/Learning-More-by-Training-Less. Does **not** replace OPD.
256. **SAVER**: **SAVER** (`method:saver`, `arXiv:2610.10893`) on `task:rl-video-mllm`. Active plug-in. Dense/sparse paired-view video RL; 1,250 Time-R1 examples. Code lmsdss/SAVER. Does **not** replace OraRL.
257. **D2R**: **D2R** (`method:d2r`, `arXiv:2610.13816`) on `task:continuous-control-world-model`. Active plug-in. Frozen-policy continual RL via world-model imagination. CALVIN 8 tasks 63.7%→74.8% vs LoRA FT 11.7%. No public code. Does **not** replace EfficientTDMPC.
258. **Representation Guidance**: **RG** (`method:representation-guidance`, `arXiv:2610.12978`) on `task:pixel-diffusion-pretrain`. Active first hop (`sota_for: []`). ImageNet-256 XL/16 FID 1.55; IN-512 FID 1.74; GenEval 0.89. Code Pan-Zihao/Representation-Guidance. Does **not** replace DiffusionOPSD or Self-OPD.
259. **ReplaySSM**: **ReplaySSM** (`method:replayssm`, `arXiv:2610.13778`) on `task:linear-time-sequence-modeling`. Active plug-in. vLLM Mamba-2 / Gated DeltaNet 1.20–1.47× decode at batch 256. Code Johnny-Liou/ReplaySSM. Mention on `task:input-heavy-agentic-moe-serving`. Does **not** replace Mamba-2.
260. **Specialists Learn Faster**: **Specialists Learn Faster** (`method:specialists-learn-faster`, `arXiv:2610.13835`) on `task:open-data-recipe`. Active plug-in. Chronological specialists need fewer update steps. Mention on `task:agent-continual-learning`. Does **not** replace OLMo-3 or ACLArena.
261. **LatentGRM**: **LatentGRM** (`method:latentgrm`, `arXiv:2610.09788`) on `task:reasoning-rl-alignment`. Active plug-in. ~9× shorter eval trajectories; 6–7× faster at vote@5. Code EADMO/LatentGRM. Does **not** replace CISPO or SAPO.
262. **Massive-activation life cycle** (claim note, no new method): `paper:massive-activation-lifecycle` (`arXiv:2610.00423`) on `task:llm-pretraining-optimization`. Weight decay causally controls massive-activation magnitude. Code apd-smcclendon/massive_activations_2.
263. **Abstention study** (claim note, no new method): `paper:llm-abstention` (`arXiv:2610.13821`) on `task:reasoning-rl-alignment`. RL variants did not consistently improve abstention on Qwen3-14B; learned selector TriviaQA coverage 20.2%→30.9%, error 23.0%→14.5%.
264. **Randomized Momentum Transport** (claim note, no new method): `paper:randomized-momentum-transport` (`arXiv:2610.13789`) on `task:llm-pretraining-optimization`. Theory O(T^{-1/3}) for Muon/sign updates; small-scale experiments only.
265. **Mixed Precision Scaling Laws**: **Mixed Precision Scaling** (`method:mixed-precision-scaling`, `arXiv:2610.17637`) on `task:fp4-hardware-training`. Active plug-in. Separates capacity vs optimization-error of forward/backward quantization; 430M Qwen3 @ 12.8B bwd-only +0.32–0.72% / fwd-only +0.94–1.22%. Mention on `task:full-param-memory-efficient-pretrain`. Does **not** replace Quartet-II.
266. **Multimodal Data Mixtures**: **Multimodal Data-Mixture Scaling Laws** (`method:multimodal-data-mixtures`, `arXiv:2610.14423`, NeurIPS 2026 spotlight) on `task:open-data-recipe`. Active plug-in. 268 MoE runs 457M–8.3B; vision α=0.50 β=0.51, text α=β=0.34, audio α=0.32; saturate ~2×. Mention on `task:pretrain-moe-frontier`. Does **not** replace OLMo-3.
267. **Scaling Repeated-Data Pretraining**: **Scaling Repeated-Data** (`method:scaling-repeated-data`, `arXiv:2610.15965`) on `task:data-constrained-pretrain`. Active plug-in. U-shaped loss vs batch size; B=64 vs 512 1.5B CE 3.124→2.977; tying+emb WD 2.971→2.946. Does **not** replace Repeated-Token Worth / Repetition-Count Selection or OLMo-3.
268. **Monarch-Muon**: **Monarch-Muon** (`method:monarch-muon`, `arXiv:2610.17429`) on `task:llm-pretraining-optimization`. Active plug-in. 3.06 vs 3.09 (257M vs Monarch-AdamW; dense Muon 2.99 is better); 1B MoE 2.68 vs 2.77; 6.89B peak mem −23%. Mention on `task:full-param-memory-efficient-pretrain`. Does **not** replace Muon2.
269. **ShellElastic**: **ShellElastic (+ μE)** (`method:shell-elastic`, `arXiv:2610.15124`) on `task:llm-pretraining-optimization`. Active plug-in. Nested width-elastic supernet; mean val loss 0.028/0.005/0.018 nats below best baseline; best/tied 12/15 val-loss, 14/15 5-shot. Code jincan333/ShellElastic. Mention on `task:elastic-depth-looped-lm`. Does **not** replace Muon2 or ELR.
270. **KV4-RL**: **KV4-RL** (`method:kv4-rl`, `arXiv:2610.14448`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. INT4 KV + INT8 sink/recent protection; Qwen3-8B-Base GRPO 1.80× rollout / MATH-500 87.68 vs BF16 88.16; plain INT4 −5.24pp even with TIS. Mention on `task:agentic-async-rl`. Does **not** replace TRACE / TRIAGE.
271. **TETPO**: **TETPO** (`method:tetpo`, `arXiv:2610.14440`) on `task:agentic-async-rl`. Active plug-in. Replaces IS weight ρ by ρ^α to a target ESS. Qwen3-Base-1.7B k=32 avg@16 44.4 vs M2PO 42.3 / GSPO 39.0. Mention on `task:math-code-rl-dense`. Does **not** replace SAO or CISPO.
272. **TPPO**: **TPPO** (`method:tppo`, `arXiv:2610.16794`) on `task:token-level-critic-rl`. Active plug-in. Cumulative log-odds value parameterization. Qwen3-4B/8B-Base math 41.6 vs PPO 34.6 / 45.9 vs 37.5. Code LINs-lab/TPPO. Does **not** replace BPCO or PACT.
273. **VSR**: **VSR** (`method:vsr`, `arXiv:2610.15888`) on `task:math-code-rl-dense`. Active plug-in. Neyman allocation μ(s)∝d(s)σ(s) via prefix replay. Qwen2.5-7B 37.6 vs GRPO 36.1; GiGPO+VSR BabyAI 47.6 vs 30.4. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from NGU / ThinkPrior. Does **not** replace CISPO.
274. **ProRubric**: **ProRubric** (`method:prorubric`, `arXiv:2609.38847`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Groups rubric criteria so they must hold together. HealthBench 4B appropriateness 36.8 vs Rubric-RL 26.0 (untrained 54.1 is not a win). Code Estrellajer/ProRubric. Mention on `task:multi-reward-rlvr`. Does **not** replace CANOPY, DRACO, or MetaRubric.
275. **ReTerm**: **ReTerm** (`method:reterm`, `arXiv:2610.18484`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Forks RL rollouts from the agent's own failure states. ReTerm-9B TB2.0 Pass@1 34.8 (+14.6); SWE-Verified 58.4%. Code twothsnd/ReTerm. Mention on `task:outcome-only-long-horizon-agent-rl`. Does **not** replace CodeMidas / T1 / TerminalHorizon.
276. **JustOPD**: **JustOPD** (`method:justopd`, `arXiv:2610.17397`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. AR→discrete-dLLM on-policy distillation. Dream-7B + Qwen3-14B L=256 GSM8K 77.03→81.80 / MATH500 31.80→39.60. Mentions on `task:student-distillation` / `task:continuous-diffusion-lm-pretrain`. Does **not** replace A2D or OPD.
277. **PR-OPD**: **PR-OPD** (`method:pr-opd`, `arXiv:2609.36642`) on `task:privileged-teacher-opsd`. Active plug-in. Hidden-state OPSD after GRPO; skill changes <25% of token probs but >80% of hidden states; WebShop 42.2→56.2 / +11.7 after GRPO. Code balibata/PR-OPD. Mention on `task:outcome-only-long-horizon-agent-rl`. PreSO (`arXiv:2610.14001`) is related work only. Does **not** replace VISTA.
278. **VRSD**: **VRSD** (`method:vrsd`, `arXiv:2610.16354`) on `task:privileged-teacher-opsd`. Active plug-in. System prompts attenuate privileged-info influence. 11/12 settings; avg +3.9pp Pass@1; SQL OPSD 69.8 vs VRSD 81.0. Code lijiazheng99/VRSD. Does **not** replace VISTA or NSD.
279. **DT-LoRA**: **DT-LoRA** (`method:dt-lora`, `arXiv:2610.17730`) on `task:lora-quality-tuning`. Active plug-in. Stable + dynamic tangent branch via matrix-free randomized SVD. VTAB-1K 76.2 vs LoRA 75.7; COCO r=16 avg 46.6 (+8.2). Code Snipine/DT-LoRA announced. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
280. **DLM vs AR compute gap** (claim note, no new method): `paper:dlm-ar-compute-gap` (`arXiv:2610.17590`) on `task:continuous-diffusion-lm-pretrain` / `task:diffusion-lm-ar-delta-recycle`. ELBO MDM 17.8×; DUEL 12.8×; E2D2 b=32/8/4 = 7.8/4.6/3.0×; BD3LM 32/16/8/4 = 9.6/7.8/5.9/4.1 DUEL. Older 16× claims used ELBO/full-sequence protocol.
281. **Two Clocks** (claim note, no new method): `paper:two-clocks-rlvr` (`arXiv:2610.18853`) on `task:math-code-rl-dense`. Sqrt-LR preserves drift per sample but not progress; Qwen2.5-Math-1.5B 4096 fails 56–80 steps / 512 after 648, both 30–50k samples. WinstonLiyt/two-clocks-rlvr 404. Does **not** retarget CISPO.
282. **Does self-distillation improve reasoning?** (claim note, no new method): `paper:self-distillation-ood` (`arXiv:2610.18613`) on `task:privileged-teacher-opsd`. SDPO LCB test_unseen Qwen3-8B −2.5 vs GRPO +3.7; science OOD −7.1 to −16.6. Does **not** retarget VISTA.
283. **OPD on student-failure problems** (claim note, no new method): `paper:opd-failure-problems` (`arXiv:2610.18011`) on `task:student-distillation`. 8/8 fail-set configs degrade (p=0.0078) while KL drops; same pipeline +4.6pp on non-failure mix (Qwen2.5-0.5B GSM8K 43.6→48.2). Gotcha: do not concentrate OPD on all-fail prompts.
284. **Thinking Leakage** (claim note, no new method): `paper:thinking-leakage` (`arXiv:2610.14270`) on `task:reasoning-rl-alignment`. Qwen3-8B AIME no-think 0.17→0.43 vs think-mode 0.74; 8D subspace G=0.222 removes 75%. Evaluate NO-THINK RL against a THINK baseline. Mention on `task:math-code-rl-dense`.
285. **CAST-SSC**: **CAST** (`method:cast-ssc`, `arXiv:2610.19761`) on `task:llm-pretraining-optimization`. Active plug-in. History-adaptive spectral clipping before AdamW. Distinct from `method:cast` (cross-tokenizer OPD). 19.08B MoE mean val 1.26e-2 below SSC-constant. No public code. Does **not** replace Muon2 or Musec.
286. **Long-Horizon RL Needs Muon**: **Muon LH-RL** (`method:muon-lh-rl`, `arXiv:2610.20256`) on `task:agentic-async-rl`. Active plug-in. Async single-rollout: Muon + token-avg loss + truncated IS (C=2). MiniCPM5-2B / Qwen3.5-4B, R2E-Gym. No public code. Does **not** replace SAO.
287. **RLVR Momentum**: **RLVR Momentum** (`method:rlvr-momentum`, `arXiv:2610.20413`) on `task:math-code-rl-dense`. Active plug-in. Scale β with η so η/(1-β) stays safe; Qwen2.5-32B AdamW +~2pp by raising β1. Beside adam-beta-cubic. Does **not** replace CISPO.
288. **PMRC**: **PMRC** (`method:pmrc`, `arXiv:2610.19844`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Residual-correction subspace (SGD to Muon). LLaMA 1.3B C4 train 2.500 vs Fira 2.657 vs GaLore 2.842. No SCALE bake-off. Does **not** replace SCALE.
289. **PA1-OPD**: **PA1-OPD** (`method:pa1-opd`, `arXiv:2610.19601`) on `task:student-distillation`. Active plug-in. One-step prefix-augmented OPD for continued pretrain. Stage2 Top10 surprisal adds 48.85% to KD Macro CE gain vs NTP. Mention on `task:pretrain-dense-7b`. Does **not** replace OPD.
290. **Road MOPD**: **Road MOPD** (`method:road-mopd`, `arXiv:2610.13521`) on `task:student-distillation`. Active plug-in. Cross-Teacher Guarding. HF Daily 2026-10-15. High-conflict Medical +5.6–8.8pp vs Vanilla MOPD. Qwen3-4B 11-task 47.92 vs ExOPD 45.53. No public code. Does **not** replace Open-MOPD.
291. **CriticOPD**: **CriticOPD** (`method:criticopd`, `arXiv:2610.20572`) on `task:student-distillation`. Active plug-in. Critique then rewrite then score. Qwen3-1.7B 50.08→54.65. Distinct from CC-OPSD. Code kzhao5/CriticOPD. Does **not** replace OPD.
292. **ActionOPD**: **ActionOPD** (`method:actionopd`, `arXiv:2610.19820`) on `task:student-distillation`. Active plug-in. Action-level OPD without teacher logp. Qwen3-4B/8B +3.3–6.9pp OOD. Code thu-nics/ActionOPD. Mention on `task:outcome-only-long-horizon-agent-rl`. Does **not** replace OPD or CANOPY.
293. **LatentLoop**: **LatentLoop** (`method:latentloop`, `arXiv:2610.19975`) on `task:compute-matched-moe-looped-pretrain`. Active plug-in. Compress first visit, full-res second, reallocate to width. NLL 1.988: 19.0% vs MoE Base, 7.9% vs MoE Loop. Does **not** replace SMELT.
294. **HP-RLVR**: **HP-RLVR** (`method:hp-rlvr`, `arXiv:2610.20497`) on `task:math-code-rl-dense`. Active plug-in. G=1 causal vs hindsight JSD token credit. Qwen3-8B 1.21×/1.46×/2.30× vs G=8 GRPO math/code/ALFWorld. Distinct from HDL. Mention on `task:outcome-only-long-horizon-agent-rl`. Does **not** replace CISPO.
295. **Spectral-MoE**: **Spectral-MoE** (`method:spectral-moe`, `arXiv:2610.19232`) on `task:dense-to-moe-upcycling`. Active plug-in. Heterogeneous per-layer expert utilization. WikiText-2 PPL −1.04/−2.96/−2.71 at 25% FFN. Code ZacharyBroveak/Spectral-MoE announced. Does **not** replace MASKerade.
296. **ReGRA**: **ReGRA** (`method:regra`, `arXiv:2610.19700`) on `task:lora-quality-tuning`. Active plug-in. Two-stage residual-gradient LoRA. RoBERTa-base GLUE 84.74 vs LoRA r=8 83.21. Distinct from DT-LoRA. Code Fanyao-Li/ReGRA. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
297. **ForkGRPO**: **ForkGRPO** (`method:forkgrpo`, `arXiv:2610.19408`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. dLLM RL fork from high-entropy states. GSM8K/MATH-500/HumanEval/MBPP 90.4/46.6/51.8/49.0 vs JustGRPO. Mention on `task:posttrain-diffusion`. Does **not** replace A2D, JustOPD, or CanvasAnneal.
298. **Muon Newton-Schulz bias** (claim note, no new method): `paper:muon-ns-bias` (`arXiv:2610.20112`) on `task:llm-pretraining-optimization`. Finite NS + ε loses spectral max-margin; log-growing NS recovers it. Does **not** retarget Muon2.
299. **Self-distillation in agentic RL** (claim note, no new method): `paper:agentic-self-distill-reality` (`arXiv:2610.19789`) on `task:outcome-only-long-horizon-agent-rl`. 10 methods vs GRPO, 132 runs; no consistent win. Does **not** retarget CANOPY.
300. **Where teacher advantage lives** (claim note, no new method): `paper:opd-teacher-advantage` (`arXiv:2610.19145`) on `task:student-distillation`. Repeated token-level corrections 28.4%→74.5% vs teacher 76.9%. Does **not** retarget OPD.

301. **Waypoint-OPD**: **Waypoint-OPD** (`method:waypoint-opd`, `arXiv:2610.21601`) on `task:student-distillation`. Active plug-in. Intermediate-checkpoint gated policy-shift OPD. Math +2.18/+1.59/+1.89 vs Direct-OPD. Code hhhbxloveai/WaypointOPD. Mention on `task:privileged-teacher-opsd`. Distinct from RPD-OPD. Does **not** replace OPD, Open-MOPD, or JustOPD.
302. **Mosaic**: **Mosaic** (`method:mosaic`, `arXiv:2610.22174`) on `task:agentic-async-rl`. Active plug-in. Multi-session compaction/subagent credit. BrowseComp compaction 38.86 vs 35.31. Code LARK-AI-Lab/Mosaic. Does **not** replace SAO.
303. **MRTPO**: **MRTPO** (`method:mrtpo`, `arXiv:2610.21439`) on `task:multi-reward-rlvr`. Active plug-in. Reward-specific token credit. SQL avg 73.15 vs GDPO 71.55. Code zhaihaotian/MRTPO. Does **not** replace CorrGRPO / DARA.
304. **MMSearch-OPD**: **MMSearch-OPD** (`method:mmsearch-opd`, `arXiv:2610.22240`) on `task:web-search-agent-rl`. Active plug-in. 9B avg 60.2 vs workflow 44.9. Mention on `task:student-distillation`. Does **not** replace Iris or OPD.
305. **SCOPE (T2I)**: **SCOPE-T2I** (`method:scope-t2i`, `arXiv:2610.22264`) on `task:posttrain-diffusion`. Active plug-in. Span-pooled GRPO prompt rewriting. +9.48% GeneVal / +7.62% T2I-CompBench vs GRPO. Code MAC-AutoML/SCOPE. Distinct from `method:scope-opsd`. Does **not** replace DiffusionOPSD / Self-OPD.
306. **Terminal-RSI**: **Terminal-RSI** (`method:terminal-rsi`, `arXiv:2610.22192`) on `task:agent-harness-runtime`. Active plug-in. RSR + RPR; TB4.0 19.84% / TB2.1 86.52%. Does **not** replace omp2 or RRSI.
307. **RPO**: **RPO** (`method:rpo`, `arXiv:2610.22282`) on `task:posttrain-diffusion`. Active plug-in. Attention-routing diffusion RL. Nearly 4× vs Flow-GRPO-style. Distinct from skipped 2610.17767. Does **not** replace DiffusionART or MEND.
308. **Training-Free OPD**: **Training-Free OPD** (`method:training-free-opd`, `arXiv:2610.22236`) on `task:student-distillation`. Active plug-in. Forward-only same-base specialist fusion. Does **not** replace OPD.
309. **SCOPED**: **SCOPED** (`method:scoped`, `arXiv:2610.22217`) on `task:student-distillation`. Active plug-in. Skill-decoupled VLM expert OPD. Qwen3-VL-8B +5.83 vs backbone. Code NEUIR/SCOPED. Does **not** replace OPD or Open-MOPD.
310. **AutoSFT**: **AutoSFT** (`method:autosft`, `arXiv:2610.22194`) on `task:instruct-sft-alignment`. Active plug-in. Agentic SFT data research. IFEval analysis +6.5. Code Thinking-Space/AutoSFT. Does **not** replace OLMo-3.
311. **SERO**: **SERO** (`method:sero`, `arXiv:2610.19397`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Executable oracle continuations. 1.5B GraphGPO ALFWorld 90.63/88.02→95.83/91.67. Does **not** replace CANOPY.
312. **EDEN**: **EDEN** (`method:eden`, `arXiv:2610.16105`) on `task:math-code-rl-dense`. Active plug-in. Anchored embedding-space exploration. Pass@256 avg +6.67 vs GRPO. Does **not** replace CISPO.
313. **MAI-Gym**: **MAI-Gym** (`method:mai-gym`, `arXiv:2610.20939`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. Mocked-app GUI RL; MobileWorld 78.4%; real-phone 28.8→48.1. Code Tongyi-MAI/MAI-Gym. OSWorld-Verified is not OSWorld 2.0. Does **not** replace RecreationWorld or Claude computer-use.
314. **OpenGCUA**: **OpenGCUA** (`method:opengcua`, `arXiv:2610.22200`) on `task:computer-use-agent`. Active harness note. OSWorld-v2 +19.6 partial / −53% steps. Code Tongyi-MAI/OpenGCUA. Does **not** demote Claude computer-use.
315. **Harness RSI**: **Harness RSI** (`method:harness-rsi`, `arXiv:2610.18813`) on `task:agent-harness-runtime`. Active plug-in. Formal PAC admission. Code zgcagi/Harness-RSI. Does **not** replace omp2 or RRSI.
316. **FlashMask-3**: **FlashMask-3** (`method:flashmask-3`, `arXiv:2610.17901`) on `task:llm-pretraining-optimization`. Active systems plug-in. +45–141% TFLOPs vs FlashMask. Code PaddlePaddle/FlashMask. Does **not** replace Muon2.
317. **LCT**: **LCT** (`method:lct`, `arXiv:2610.22179`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. NanoGPT −24.6% mem. Does **not** replace SCALE.
318. **Score centering** (claim note, no new method): `paper:score-centering-pg` (`arXiv:2610.22263`) on `task:math-code-rl-dense`. Token-level regularized IS needs score centering with a group-mean baseline. Does **not** retarget CISPO.
319. **SWE-at-Scale**: **SWE-at-Scale** (`method:swe-at-scale`, `arXiv:2610.21359`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Issue synthesis from historical fixes. Code cslsolow/SWE-at-scale. Does **not** replace CodeMidas or mini-SWE-agent.
320. **OS-Helix**: **OS-Helix** (`method:os-helix`, `arXiv:2610.22234`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. Native GUI+code CUA; 27B-RL OSWorld-Verified 66.44% is not OSWorld 2.0. Code os-copilot/OS-Helix. Distinct from OpenGCUA. Does **not** demote Claude computer-use.
321. **GR-OPD**: **GR-OPD** (`method:gr-opd`, `arXiv:2610.23042`) on `task:student-distillation`. Active plug-in. Group-relative sequence credit; +10.9 / +11.5 vs vanilla OPD. Does **not** replace OPD.
322. **TreeOPSD**: **TreeOPSD** (`method:treeopsd`, `arXiv:2610.23181`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Tree-aware posterior self-distill; +4.97 vs GRPO. Does **not** replace CANOPY.
323. **MoEvolve**: **MoEvolve** (`method:moevolve`, `arXiv:2610.23185`) on `task:math-code-rl-moe`. Active plug-in. Bidirectional MoE OPD; up to +22.2 vs initial / +6.5 vs same-budget RLVR. Does **not** replace SAPO.
324. **Self-HPO**: **Self-HPO** (`method:self-hpo`, `arXiv:2610.22791`) on `task:agent-harness-runtime`. Active plug-in. Alternating harness-policy RSI; 57.8%→64.8%. Does **not** replace omp2 or Harness-RSI.
325. **BMuon**: **BMuon** (`method:bmuon`, `arXiv:2610.23571`) on `task:llm-pretraining-optimization`. Active plug-in. Spectral budget for structured MLP prune. Does **not** replace Muon2.
326. **CCR**: **CCR** (`method:ccr`, `arXiv:2610.22887`) on `task:math-code-rl-dense`. Active plug-in. Short-window concurrent RLVR; ~80% fewer tokens/step vs GRPO 32k. Does **not** replace CISPO.
327. **SimOPD**: **SimOPD** (`method:simopd`, `arXiv:2610.23306`) on `task:student-distillation`. Active plug-in. Relational similarity transfer; +2.6 / +3.1 vs strongest paper baselines. Does **not** replace OPD or RIDE.
328. **OPMD**: **OPMD** (`method:opmd`, `arXiv:2610.14022`) on `task:student-distillation`. Active plug-in. Mechanism-level OPD beyond output matching. HF Daily 2026-10-16 tail. Does **not** replace OPD.
329. **MultiAgent-OPD**: **MultiAgent-OPD** (`method:multiagent-opd`, `arXiv:2610.23234`) on `task:student-distillation`. Active plug-in. Leader-Searcher-Answerer 38.68% macro avg@4. Does **not** replace OPD or single-agent-plus-tools.
330. **GCA**: **GCA** (`method:gca`, `arXiv:2610.23148`) on `task:web-search-agent-rl`. Active plug-in. Grounded search credit; +5.7 / +6.3 EM vs Search-R1. Does **not** replace Iris.
331. **DiscoveryRSI**: **DiscoveryRSI** (`method:discoveryrsi`, `arXiv:2610.23839`) on `task:agent-harness-runtime`. Active plug-in. Hypothesis RSI; 4.86→5.39. Code Gen-Verse/DiscoveryRSI. Does **not** replace omp2 or Terminal-RSI.
332. **Ori**: **Ori** (`method:ori`, `arXiv:2610.22794`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Streaming k-PCA low-rank; 69.3% gap cut vs GaLore-family on 1B. No SCALE bake-off. Does **not** replace SCALE.
333. **LED**: **LED** (`method:led`, `arXiv:2610.23122`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. MDM lookahead-edit SFT; +11.4 / +7.7 vs MDM SFT. Does **not** replace A2D or JustOPD.
334. **MetaCurate**: **MetaCurate** (`method:metacurate`, `arXiv:2610.23134`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Evolving SWE trajectory filters. Does **not** replace OLMo-3, AutoSFT, or SWE-at-Scale.
335. **OpenMobile-2**: **OpenMobile-2** (`method:openmobile-2`, `arXiv:2610.14157`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. AndroidWorld 79.9 / MobileWorld 50.4. HF Daily 2026-10-16 tail. Does **not** replace RecreationWorld or Claude computer-use.
336. **MLExpert**: **MLExpert** (`method:mlexpert`, `arXiv:2610.22344`) on `task:agentic-async-rl`. Active plug-in. MLE-Bench Lite 37.9%→72.7%. Code InternScience/MLExpert. Does **not** replace SAO.
337. **Sigma-Delta Sampler**: **Sigma-Delta Sampler** (`method:sigma-delta-sampler`, `arXiv:2610.22621`) on `task:1bit-extreme-quantization`. Active plug-in. MatMul-free discrete-weight train to 2.7B. Does **not** replace Sparse-BitNet.
338. **Lean4AgenticRL**: **Lean4AgenticRL** (`method:lean4-agentic-rl`, `arXiv:2610.22448`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. TB2.1 77.3%. Does **not** replace CANOPY or Terminal-RSI.
339. **Schedule-Free Diffusion**: **Schedule-Free Diffusion** (`method:schedule-free-diffusion`, `arXiv:2610.22945`) on `task:pixel-diffusion-pretrain`. Active plug-in. Beats constant-LR EMA. Does **not** replace Representation Guidance.
340. **ToPA**: **ToPA** (`method:topa`, `arXiv:2610.22883`) on `task:lora-quality-tuning`. Active plug-in. Block-wise Toeplitz PEFT. Code scongl/ToPA. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
341. **MPT**: **MPT** (`method:market-posttrain`, `arXiv:2610.22322`) on `task:multi-agent-orchestration`. Active plug-in. Joint action+bidding swarm post-train. Code Embodied-Minds-Lab/MPT. Does **not** replace single-agent-plus-tools.
342. **Looped Models Done Right Part I** (claim update, no new method): `paper:looped-models-done-right-i` (`arXiv:2610.23036`) on `method:looped-models-done-right`. 730M Huginn vs Ouro; 8BA0.8B/500B. Same code ifm-ai/xllm-loop. Does **not** retarget RLT or SMELT.
343. **Optimizer switch cost** (claim note, no new method): `paper:optimizer-switch-cost` (`arXiv:2610.22650`) on `task:llm-pretraining-optimization`. AdamW↔Muon mismatch is small vs stage choice. Does **not** retarget Muon2.
344. **Rank noise baseline** (claim note, no new method): `paper:rank-noise-baseline` (`arXiv:2610.22438`) on `task:lora-quality-tuning`. Direction-counting ranks sit near noise. Does **not** retarget lr-matters-lora.
345. **Progressive misalignment** (claim note, no new method): `paper:progressive-misalignment` (`arXiv:2610.22467`) on `task:privileged-teacher-opsd`. Recursive self-distill can misalign under benign extra context. Does **not** retarget VISTA, OPD, or RRSI.
346. **Post-train cue routing** (claim note, no new method): `paper:posttrain-cue-routing` (`arXiv:2610.22937`) on `task:instruct-sft-alignment`. Post-training retunes a pretrained cue router. Does **not** retarget OLMo-3.
347. **Privileged PI effectiveness** (claim note, no new method): `paper:privileged-pi-effectiveness` (`arXiv:2610.22512`) on `task:privileged-teacher-opsd`. Predict whether gold context will help before OPSD. Does **not** retarget VISTA.
348. **Polar Switch**: **Polar Switch** (`method:polar-switch`, `arXiv:2610.26742`) on `task:llm-pretraining-optimization`. Active plug-in. Polynomial-circuit Muon orthogonalization; 15.5-18.7% vs Polar Express. Code zhehangdu/polar-switch. Does **not** replace Muon2.
349. **T-MUON**: **T-MUON** (`method:t-muon`, `arXiv:2610.24938`) on `task:llm-pretraining-optimization`. Active plug-in. t-SVD grouping of Muon updates; 51M-1.3B FineWeb. Does **not** replace Muon2.
350. **AdamPM**: **AdamPM** (`method:adampm`, `arXiv:2610.24598`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Second-moment pooling 1/s memory. Code jixiaowei95/AdamPM. Does **not** replace SCALE or Muon2.
351. **miniTE**: **miniTE** (`method:minite`, `arXiv:2610.23928`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Native NVFP4 RL execution alignment; 33540 tok/s, 1.39× BF16. Dual-active with TRACE/TRIAGE. Does **not** replace Quartet-II.
352. **NVFP4 Pretrain Recipe**: **NVFP4 Pretrain Recipe** (`method:nvfp4-pretrain-recipe`, `arXiv:2610.24343`) on `task:fp4-hardware-training`. Active plug-in. Medium-scale ingredient ablation. Does **not** replace Quartet-II.
353. **PACT NVFP4 LoRA**: **PACT NVFP4 LoRA** (`method:pact-nvfp4-lora`, `arXiv:2610.25048`) on `task:4bit-peft-quantization`. Active plug-in. Distinct from `method:pact`. Does **not** replace AQLoRA-Q.
354. **Agentic RL Data Scaling**: **Agentic RL Data Scaling** (`method:agentic-rl-data-scaling`, `arXiv:2610.23946`, NeurIPS 2026) on `task:coding-agent-rl-environment-construction`. Active plug-in. D_E* ∝ C^0.34. Does **not** replace CodeMidas or CANOPY.
355. **TAR**: **TAR** (`method:tar-rlvr`, `arXiv:2610.24236`) on `task:math-code-rl-dense`. Active plug-in. Adaptive replay for RLVR diversity. Code wenzhilics/tar. Does **not** replace CISPO or ExpDis.
356. **SPOD**: **SPOD** (`method:spod`, `arXiv:2610.25034`) on `task:student-distillation`. Active plug-in. Success-preserving agentic OPD; +15.2 pp / ALFWorld 16.5→82.8 peak. Code Jike338/SPOD. Does **not** replace OPD or CANOPY.
357. **ToolOPD**: **ToolOPD** (`method:toolopd`, `arXiv:2610.25693`) on `task:student-distillation`. Active plug-in. Outcome-asymmetric action-token OPD. Code MagicAgent-Search/ToolOPD. Does **not** replace OPD or SLCA-GRPO.
358. **CD-OPD**: **CD-OPD** (`method:cd-opd`, `arXiv:2610.25359`) on `task:student-distillation`. Active plug-in. Digest takeover; +1.32–7.05 pp, CFR −27.4–56.4%. Does **not** replace OPD or BranchOPD.
359. **Arctic-SWE**: **Arctic-SWE** (`method:arctic-swe`, `arXiv:2610.24914`) on `task:agentic-async-rl`. Active plug-in. Qwen3.5-4B Verified 62.0% raw / 65.0 curated. Does **not** replace SAO, Miles, or mini-SWE-agent.
360. **HarnessRL**: **HarnessRL** (`method:harnessrl`, `arXiv:2610.26426`) on `task:agent-harness-runtime`. Active plug-in. JIT rubric harness; 64.5 / 49.8 OOD. Code Tongyi-ConvAI/Qwen-Character/HarnessRL. Does **not** replace omp2 or CANOPY.
361. **ECHO**: **ECHO** (`method:echo-mtp`, `arXiv:2610.24766`) on `task:diffusion-augmented-ar`. Active plug-in. Causal self-recursion MTP. Does **not** replace Uno.
362. **FrameGRPO**: **FrameGRPO** (`method:framegrpo`, `arXiv:2610.26022`) on `task:rl-video-mllm`. Active plug-in. Multi-frame video GRPO. Does **not** replace OraRL.
363. **EG-GRPO**: **EG-GRPO** (`method:eg-grpo`, `arXiv:2610.25269`) on `task:web-search-agent-rl`. Active plug-in. Evidence-claim step credit. Does **not** replace Iris or GCA.
364. **LOOP**: **LOOP** (`method:loop-opd`, `arXiv:2610.25679`) on `task:student-distillation`. Active plug-in. Iterative layer prune + OPD recovery. Does **not** replace OPD.
365. **DFR**: **DFR** (`method:dfr`, `arXiv:2610.24897`) on `task:posttrain-diffusion`. Active plug-in. Distributional rewards for diffusion/flow FT; 36–41× vs Flow-GRPO. Does **not** replace DiffusionOPSD, Self-OPD, or MEND.
366. **Bridged Self-Distillation**: **Bridged Self-Distillation** (`method:bridged-self-distill`, `arXiv:2610.26397`) on `task:student-distillation`. Active plug-in. Trace-conditioned self-teacher without teacher logp. Code TUMLegalTech/Bridged-Self-Distillation. Does **not** replace OPD or Cross-Tokenizer OPD.
367. **ProbePO**: **ProbePO** (`method:probe-po`, `arXiv:2610.24515`) on `task:math-code-rl-dense`. Active plug-in. Sparse probes + redistributed GRPO credit; 16/18 wins. Does **not** replace CISPO or BPCO.
368. **OPDArena** (claim note, no new method): `paper:opdarena` (`arXiv:2610.25651`) on `task:student-distillation`. RLVR teachers retain; SFT teachers forget. Code StellarCurtain/OPDArena. Does **not** retarget OPD.
369. **What RL Brings** (claim note, no new method): `paper:what-rl-brings` (`arXiv:2610.24663`) on `task:math-code-rl-dense`. ~4% tokens recover 90.5% of GRPO pass@1. Code CyrusZhang04/WhatRLBrings. Does **not** retarget CISPO.
370. **GRPO vs RFT** (claim note, no new method): `paper:grpo-vs-rft` (`arXiv:2610.25812`) on `task:math-code-rl-dense`. GRPO beats tuned RFT on a procedural counting task. Does **not** retarget CISPO.
371. **Off-Policy PG Anatomy** (claim note, no new method): `paper:off-policy-pg-anatomy` (`arXiv:2610.25725`) on `task:math-code-rl-dense`. Trajectory IS or KL plus optimal-soft-value baseline. Does **not** retarget CISPO.

372. **CA-MOPD**: **CA-MOPD** (`method:ca-mopd`, `arXiv:2610.26950`) on `task:student-distillation`. Active plug-in. Capability-gap multi-teacher OPD; 32.22 vs naive MOPD / paper Open-MOPD. Paper Open-MOPD is not the library 83.4% bake-off. Does **not** replace Open-MOPD or OPD.
373. **ASE**: **ASE** (`method:ase`, `arXiv:2610.27012`) on `task:math-code-rl-dense`. Active plug-in. Activation-space steering for GRPO; Qwen3-1.7B/8B Mean@8 +4.87/+1.87 vs GRPO. Does **not** replace CISPO or EDEN.
374. **Ask-to-Distill**: **Ask-to-Distill** (`method:ask-to-distill`, `arXiv:2610.27450`) on `task:student-distillation`. Active plug-in. Synthesizes OPD prompt banks. Code GasolSun36/Ask_to_Distill. Does **not** replace OPD.
375. **Projected Distillation**: **Projected Distillation** (`method:projected-distillation`, `arXiv:2610.27467`) on `task:student-distillation`. Active plug-in. Edits failed student attempts into close correct targets; 8/9 cells vs GRPO/OPD. Does **not** replace OPD.
376. **RSD**: **RSD** (`method:rsd`, `arXiv:2610.27495`) on `task:privileged-teacher-opsd`. Active plug-in. Privileged retrospective self-distill without GT or verifier rewards. Does **not** replace VISTA.
377. **OPTD**: **OPTD** (`method:optd`, `arXiv:2610.28048`) on `task:student-distillation`. Active plug-in. Layer-to-layer logp-increment matching; ~90% vs ~75% OPD gap recovery. Does **not** replace OPD.
378. **AP-OPD**: **AP-OPD** (`method:ap-opd`, `arXiv:2610.28194`) on `task:student-distillation`. Active plug-in. Penalty-jump pullback for sampled-token OPD. Does **not** replace OPD.
379. **R2S**: **R2S** (`method:r2s`, `arXiv:2610.28586`) on `task:student-distillation`. Active plug-in. Reward-free teacher repair then OPD; +12.8 success, 12/12 cells. Project tree-shu-zhao.github.io/r2s. Does **not** replace OPD.
380. **HyMUON**: **HyMUON** (`method:hymuon`, `arXiv:2610.27674`) on `task:llm-pretraining-optimization`. Active plug-in. Linear-plus-EMA hybrid momentum then Newton-Schulz; LLaMA-1.3B C4 2.777 vs Muon 2.903. Does **not** replace Muon2.
381. **E8-QAT**: **E8-QAT** (`method:e8-qat`, `arXiv:2610.27699`) on `task:full-lowbit-finetune`. Active plug-in. 2-bit E8 lattice QAT. Code lxy2137/E8_QAT. Does **not** replace GradCodeS.
382. **MuPACE**: **MuPACE** (`method:mupace`, `arXiv:2610.28072`) on `task:lora-quality-tuning`. Active plug-in. Meta-learned Muon LoRA step size; 64-78% vs shared default. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
383. **RiseHarness**: **RiseHarness** (`method:riseharness`, `arXiv:2610.27435`) on `task:agent-harness-runtime`. Active plug-in. Frozen-weight terminal harness self-evolution. Does **not** replace omp2.
384. **MaD-RSI**: **MaD-RSI** (`method:mad-rsi`, `arXiv:2610.28201`) on `task:agent-harness-runtime`. Active plug-in. Model-as-data harness RSI across heterogeneous LLMs. Code cuiyu-ai/MaD-RSI. Does **not** replace omp2.
385. **FALCA**: **FALCA** (`method:falca`, `arXiv:2610.28361`) on `task:web-search-agent-rl`. Active plug-in. Propose-falsify hierarchical credit. Project douzj-llm.github.io/FALCA. Does **not** replace Iris.
386. **Self-Credit**: **Self-Credit** (`method:self-credit`, `arXiv:2610.28388`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Intra-group citation rescaling; BrowseComp-Plus +37.0/+36.2 vs base. Does **not** replace CANOPY.
387. **TrajEvolve**: **TrajEvolve** (`method:trajevolve`, `arXiv:2610.28060`, NeurIPS 2026) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Hindsight credit / trajectory evolution. Code wenyiwy99/TrajEvolve. Does **not** replace CANOPY.
388. **AtomSD**: **AtomSD** (`method:atomsd`, `arXiv:2610.26926`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Procedural-atom self-distillation for agents; +9.31 vs strongest baseline. Does **not** replace CANOPY.
389. **PAR**: **PAR** (`method:par`, `arXiv:2610.27628`) on `task:recurrent-encoder-decoder-lm`. Active plug-in. Progress-aligned recurrence; swap-S5 95.5% at 16x vs RLT 55.7%. Does **not** replace RLT.
390. **Lafa**: **Lafa** (`method:lafa`, `arXiv:2610.28559`) on `task:continuous-diffusion-lm-pretrain`. Active plug-in. Blockwise flow LM from AR init; 2.54x AR. Code lafa-gh/large-flow-lms. Does **not** replace SemiCat.
391. **DStill**: **DStill** (`method:dstill`, `arXiv:2610.27379`) on `task:diffusion-augmented-ar`. Active plug-in. Block-diffusion speculative drafting distillation; +28% acceptance vs DFlash; 6.45x AR. Does **not** replace Uno.
392. **SpaRLax**: **SpaRLax** (`method:sparlax`, `arXiv:2610.27220`) on `task:math-code-rl-dense`. Active plug-in. Soft-CoT sparse RL relaxation. Does **not** replace CISPO.
393. **KronLSTM**: **KronLSTM** (`method:kronlstm`, `arXiv:2610.26834`) on `task:linear-time-sequence-modeling`. Active plug-in. Kronecker delta-rule linear attention, not an LSTM. Code NX-AI/KronLSTM. Does **not** replace Mamba-2.
394. **D-PAL**: **D-PAL** (`method:d-pal`, `arXiv:2610.28355`) on `task:diffusion-augmented-ar`. Active plug-in. Acceptance-weighted speculative decoding losses; 4.50→4.57 T=0. Code Lucas-TY/D-PAL-SpecForge. Does **not** replace Uno.
395. **Harness elicitation vs expansion** (claim note, no new method): `paper:harness-elicitation-expansion` (`arXiv:2610.27889`) on `task:agent-harness-runtime`. Pass@1 harness gains can reverse at larger attempt budgets. Does **not** retarget omp2.
396. **DPO HP landscape** (claim note, no new method): `paper:dpo-hp-landscape` (`arXiv:2610.27895`) on `task:direct-preference-alignment`. DPO LR/beta do not transfer across scale or datasets. Does **not** retarget OLMo-3.
397. **Reward misspecification vs CoT monitorability** (claim note, no new method): `paper:reward-misspecification-cot` (`arXiv:2610.28303`) on `task:math-code-rl-dense`. Misspecified rewards degrade CoT monitors. Code Lorenayannnnn/reward-misspecification-degrades-cot-monitorability. Does **not** retarget CISPO.
398. **Native safety OPD** (claim note, no new method): `paper:native-safety-opd` (`arXiv:2610.27555`) on `task:student-distillation`. Native safety can transfer small-to-large through OPD. Pair with `paper:opd-safety-backdoor`. Does **not** retarget OPD.
399. **Muon constant step sizes** (claim note, no new method): `paper:muon-constant-step` (`arXiv:2610.27747`) on `task:llm-pretraining-optimization`. Gain/length regimes for constant-step Muon on quadratics. Does **not** retarget Muon2.

400. **ReAPO**: **ReAPO** (`method:reapo`, `arXiv:2610.28770`) on `task:math-code-rl-dense`. Active plug-in. Serial retry SSP credit; Qwen3-0.6B reaches 2x-group / 2x-step GRPO peaks with 39% / 31% fewer tokens. Code Nghi-Dao/ReAPO. Does **not** replace CISPO.
401. **CSD**: **CSD** (`method:csd`, `arXiv:2610.28895`) on `task:cross-tokenizer-opd`. Active plug-in. Common-support distillation; Llama-3.1-8B up to +4.2 vs paper baselines (not the library 1:1 / k=16 bake-off). Does **not** replace Cross-Tokenizer OPD or OPD.
402. **TeachBack**: **TeachBack** (`method:teachback`, `arXiv:2610.29167`) on `task:privileged-teacher-opsd`. Active plug-in. Bidirectional preference so the teacher learns how to teach. Does **not** replace VISTA.
403. **Flat-RLVR**: **Flat-RLVR** (`method:flat-rlvr`, `arXiv:2610.29281`) on `task:math-code-rl-dense`. Active plug-in. Sharpness-aware GRPO-host RLVR against distribution sharpening. Does **not** replace CISPO.
404. **EPIC**: **EPIC** (`method:epic`, `arXiv:2610.29999`) on `task:math-code-rl-dense`. Active plug-in. Prefix reverse-KL clip. Code LiChengxi666/EPIC. Does **not** replace CISPO or SAPO.
405. **CORD**: **CORD** (`method:cord`, `arXiv:2610.29965`) on `task:student-distillation`. Active plug-in. Conflict-aware RL+distill projection; ALFWorld +1.5 to +15.9 pp. Code LvAoAo/CORD-release. Does **not** replace OPD or CANOPY.
406. **SPARE**: **SPARE** (`method:spare-moe`, `arXiv:2610.29662`) on `task:pretrain-moe-frontier`. Active plug-in. Training-free routing-entropy MoE prune. Does **not** replace DeepSeek-V4 / Kimi-K3.
407. **Right On Q**: **Right On Q** (`method:right-on-q`, `arXiv:2610.29378`) on `task:full-lowbit-finetune`. Active plug-in. On-policy trajectory QAT; Qwen3-8B 2-bit average +10.26. Does **not** replace GradCodeS or OnlineQAT.
408. **NormTune**: **NormTune** (`method:normtune`, `arXiv:2610.29134`) on `task:lora-quality-tuning`. Active plug-in. Norm-guided PEFT; +24.24 vs LoRA. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
409. **Harness Scaling**: **Harness Scaling** (`method:harness-scaling`, `arXiv:2610.29458`) on `task:agentic-rsi-routing-posttrain`. Active plug-in. Factorial harness-space RL. Does **not** replace NeoHorse-1 or SAO.
410. **BIRD-RL**: **BIRD-RL** (`method:bird-rl`, `arXiv:2610.29426`, NeurIPS 2026) on `task:agentic-async-rl`. Active plug-in. Stateful SQL curriculum + replica reuse; 14B 48.00%. Code bird-bench/BIRD-RL. Does **not** replace SAO or CodeMidas.
411. **EMPO**: **EMPO** (`method:empo`, `arXiv:2610.29427`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Effect-level IS coupling. Does **not** replace CANOPY.
412. **BRACE**: **BRACE** (`method:brace`, `arXiv:2610.28785`) on `task:agentic-async-rl`. Active plug-in. Calibrated MCP rollout budgets. Does **not** replace SAO.
413. **LongZero**: **LongZero** (`method:longzero`, `arXiv:2610.30132`) on `task:data-free-self-evolution`. Active plug-in. Zero-data long-context RL on self-proposed tasks. Code zhennan1/LongZero. Does **not** replace J-Zero.
414. **LAW**: **LAW** (`method:law`, `arXiv:2610.30068`) on `task:continuous-diffusion-lm-pretrain`. Active plug-in. Pure self-conditioning continuous DLM. Does **not** replace SemiCat.
415. **PACE**: **PACE** (`method:pace`, `arXiv:2610.29545`) on `task:linear-time-sequence-modeling`. Active plug-in. Periodic 4-bit recurrent-state quant. Does **not** replace Mamba-2.
416. **Uni-Mem**: **Uni-Mem** (`method:uni-mem`, `arXiv:2610.29671`) on `task:agent-memory`. Active plug-in. Stage-Decoupled GRPO for construction+retrieval. Does **not** replace ACE.
417. **Monitorability Post-Training**: **Monitorability Post-Training** (`method:monitorability-trainable`, `arXiv:2610.29734`) on `task:math-code-rl-dense`. Active plug-in. Unsupervised CoT–output MI stage. Does **not** replace CISPO.
418. **SSR**: **SSR** (`method:ssr`, `arXiv:2610.28815`) on `task:agent-harness-runtime`. Active plug-in. Successive scale racing for harness-evolution evidence. Does **not** replace omp2.
419. **DoobPO**: **DoobPO** (`method:doobpo`, `arXiv:2610.28990`, NeurIPS 2026) on `task:posttrain-diffusion`. Active plug-in. Likelihood-free Doob h-transform RL for diffusion/flow policies. Does **not** replace DiffusionOPSD or Self-OPD.
420. **FlashNext-RL**: **FlashNext-RL** (`method:flashnext-rl`, `arXiv:2610.28998`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Qwen3.8-Flash-Next 8xB200 SWE RL systems. Does **not** replace Miles or SAO.
421. **TraceForge**: **TraceForge** (`method:traceforge`, `arXiv:2610.29680`) on `task:student-distillation`. Active plug-in. Family-native traces when the teacher withholds CoT. Does **not** replace OPD.
422. **SimHack** (claim note, no new method): `paper:simhack` (`arXiv:2610.28707`) on `task:math-code-rl-dense`. Pre-run reward-hacking onset predictor. Does **not** retarget CISPO.
423. **Muon Hessian ortho** (claim note, no new method): `paper:muon-hessian-ortho` (`arXiv:2610.28975`) on `task:llm-pretraining-optimization`. Init Hessian-structure explanation for Muon orthogonalization. Does **not** retarget Muon2.
424. **ECHO vocab collapse** (claim note, no new method): `paper:echo-vocab-collapse` (`arXiv:2610.29410`) on `task:direct-preference-alignment`. Common-mode hidden-offset collapse. Distinct from `method:echo-mtp`. Does **not** retarget OLMo-3.
425. **Data-LR schedules** (claim note, no new method): `paper:data-lr-schedules` (`arXiv:2610.29348`) on `task:llm-pretraining-optimization`. PT-to-MT mix optimality depends on the LR schedule. Does **not** retarget Muon2.
426. **LCCP scaling** (claim note, no new method): `paper:lccp-scaling` (`arXiv:2610.29352`) on `task:llm-pretraining-optimization`. Don't stop long-context CPT too early. Code thunlp/dont-stop-lccp. Does **not** retarget Muon2.
427. **Target regeneration** (claim note, no new method): `paper:target-regeneration` (`arXiv:2610.29013`) on `task:diffusion-augmented-ar`. Draft-training gains shrink after target regeneration. Does **not** retarget Uno.
428. **2:4 vs quant** (claim note, no new method): `paper:sparsity-24-vs-quant` (`arXiv:2610.28947`) on `task:fp4-hardware-training`. If a lower precision exists, 2:4 is the worse next step. Does **not** retarget Quartet-II.
429. **Truncated-backprop looped** (claim note, no new method): `paper:truncated-backprop-looped` (`arXiv:2610.28871`) on `task:recurrent-encoder-decoder-lm`. Last-k TBPTT gradient loss. Does **not** retarget RLT.
430. **On-policy audit collapse** (claim note, no new method): `paper:on-policy-audit-collapse` (`arXiv:2610.29029`) on `task:math-code-rl-dense`. Component-verifier AUC can invert as the policy improves. Does **not** retarget CISPO.

431. **GIFT**: **GIFT** (`method:gift`, `arXiv:2610.30796`) on `task:student-distillation`. Active plug-in. Gradient-informed filter of distillation tokens inside distill+RL. Code lilifree/GIFT. Does **not** replace OPD or CISPO.
432. **MOER**: **MOER** (`method:moer`, `arXiv:2610.30873`) on `task:math-code-rl-dense`. Active plug-in. Mix-policy expert prefixes with selective rollback. Code CityU-MLO/MOER. Does **not** replace CISPO.
433. **AOPD**: **AOPD** (`method:aopd`, `arXiv:2610.31563`) on `task:student-distillation`. Active plug-in. Advantage-gated teacher follow. Does **not** replace OPD.
434. **Edit-OPD**: **Edit-OPD** (`method:edit-opd`, `arXiv:2610.30231`) on `task:student-distillation`. Active plug-in. Minimal-edit on-policy distill for VLM math. Does **not** replace OPD.
435. **Multi-View OPSD**: **Multi-View OPSD** (`method:multi-view-opsd`, `arXiv:2610.30880`) on `task:privileged-teacher-opsd`. Active plug-in. Several teacher views of the gold reference. Does **not** replace VISTA.
436. **NESTOR**: **NESTOR** (`method:nestor`, `arXiv:2610.31818`) on `task:pretrain-dense-7b`. Active plug-in. Nested sparsity for pretrain / continual learning. Code Ma-Lab-Berkeley/Nestor. Does **not** replace Muon2 or DeepSeek-V4.
437. **GS-MoE**: **GS-MoE** (`method:gs-moe`, `arXiv:2610.32009`) on `task:pretrain-moe-frontier`. Active plug-in. Training-free groupwise subspace share + width prune. Code cbacary/GS-MoE. Does **not** replace DeepSeek-V4 or SPARE.
438. **LoRA Init Asymmetric**: **LoRA Init Asymmetric** (`method:lora-init-asymmetric`, `arXiv:2610.32142`) on `task:lora-quality-tuning`. Active plug-in. Init that stabilizes LoRA+ asymmetric LRs. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.
439. **ALTO MXFP4**: **ALTO MXFP4** (`method:alto-mxfp4`, `arXiv:2610.32229`) on `task:fp4-hardware-training`. Active plug-in. GPT-OSS-20B MXFP4 recipe vs BF16. Does **not** replace Quartet-II.
440. **MS-TTRL**: **MS-TTRL** (`method:ms-ttrl`, `arXiv:2610.32234`) on `task:label-free-test-time-reasoner`. Active plug-in. Multiple-solution TTRL vs frequency collapse. Does **not** replace TTPO.
441. **On-Policy Self-Training**: **On-Policy Self-Training** (`method:op-self-training`, `arXiv:2610.32770`) on `task:data-free-self-evolution`. Active plug-in. Self-generated QA self-distill. Does **not** replace J-Zero.
442. **DATC**: **DATC** (`method:datc`, `arXiv:2610.32772`) on `task:math-code-rl-dense`. Active plug-in. RM-gradient token credit. Does **not** replace CISPO.
443. **Frontier-OPD**: **Frontier-OPD** (`method:frontier-opd`, `arXiv:2610.32802`) on `task:student-distillation`. Active plug-in. Teacher OPD at the student's learning edge. Does **not** replace OPD or CANOPY.
444. **HarnessMM**: **HarnessMM** (`method:harnessmm`, `arXiv:2610.32813`) on `task:agent-harness-runtime`. Active plug-in. Guarded post-tool decision reuse + RSI. Does **not** replace omp2.
445. **NgramRL**: **NgramRL** (`method:ngramrl`, `arXiv:2610.32881`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Rollout-aware n-gram speculation for structured RL. Does **not** replace Miles or Uno.
446. **Rounding-Align RL**: **Rounding-Align RL** (`method:rounding-align-rl`, `arXiv:2610.32951`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. BF16 rounding-site alignment. Does **not** replace TRACE / TRIAGE.
447. **MPQ**: **MPQ** (`method:mpq`, `arXiv:2610.32127`) on `task:full-lowbit-finetune`. Active plug-in. Message-passing PTQ. Code poseidonchan/MPQ. Does **not** replace GradCodeS.
448. **DRIVE**: **DRIVE** (`method:drive-ft`, `arXiv:2610.32501`) on `task:instruct-sft-alignment`. Active plug-in. Contribution+diversity SFT weights. Code luciabcd/DRIVE. Does **not** replace OLMo-3.
449. **OpenAttention**: **OpenAttention** (`method:openattention`, `arXiv:2610.30951`) on `task:posttrain-attention-sparsification`. Active plug-in. 1% KV reads with a tail proxy. Code hyunwoo137/OpenAttention. Does **not** replace SAS.
450. **LazyFlash**: **LazyFlash** (`method:lazyflash`, `arXiv:2610.31911`) on `task:posttrain-attention-sparsification`. Active plug-in. Forward-dense / backward-sparse long-context FT. Does **not** replace SAS.
451. **RSIHub**: **RSIHub** (`method:rsihub`, `arXiv:2610.32253`) on `task:agent-harness-runtime`. Active plug-in. Composable RSI research framework. Code simple-agent-lab/RSIHub. Does **not** replace omp2.
452. **CycleGRPO**: **CycleGRPO** (`method:cyclegrpo`, `arXiv:2610.29552`) on `task:mllm-finegrained-perception-rl`. Active plug-in. Coupled understand+localize GRPO. Code devinxzhang/CycleGRPO. Does **not** replace Vision-RL2.
453. **Muon quadratic polar** (claim note, no new method): `paper:muon-quadratic-polar` (`arXiv:2610.30280`) on `task:llm-pretraining-optimization`. PolarGD on quadratics. Does **not** retarget Muon2.
454. **Muon structured noise** (claim note, no new method): `paper:muon-structured-noise` (`arXiv:2610.31728`) on `task:llm-pretraining-optimization`. Isotropic noise yields no Muon gain. Does **not** retarget Muon2.
455. **Monitorability causal** (claim note, no new method): `paper:monitorability-causal` (`arXiv:2610.31733`) on `task:math-code-rl-dense`. Intervention-aware CoT monitor bounds. Does **not** retarget CISPO.
456. **Reverse-KL limits** (claim note, no new method): `paper:reverse-kl-limits` (`arXiv:2610.30844`) on `task:student-distillation`. Reverse-KL coverage / payload limits. Does **not** retarget OPD.
457. **Hierarchical agent distill** (claim note, no new method): `paper:hier-agent-distill` (`arXiv:2610.31918`) on `task:student-distillation`. History policy vs token-prefix policy. Does **not** retarget OPD.
458. **Synthetic rewrite laws** (claim note, no new method): `paper:synthetic-rewrite-laws` (`arXiv:2610.31867`) on `task:open-data-recipe`. Rewrite spend vs rewriter quality. Does **not** retarget OLMo-3.
459. **Looped depth reusable** (claim note, no new method): `paper:looped-depth-reusable` (`arXiv:2610.31943`) on `task:recurrent-encoder-decoder-lm`. Train/run loop agreement. Does **not** retarget RLT.
460. **Looped halting heads** (claim note, no new method): `paper:looped-halting-heads` (`arXiv:2610.32246`) on `task:recurrent-encoder-decoder-lm`. Mixed-iteration halt heads fail. Does **not** retarget RLT.
461. **Speculative diffusion tradeoffs** (claim note, no new method): `paper:speculative-diffusion-tradeoffs` (`arXiv:2610.31819`) on `task:diffusion-augmented-ar`. dLLM speed is not lossless spec decode. Does **not** retarget Uno.

462. **S3AC**: **S3AC** (`method:s3ac`, `arXiv:2610.35518`) on `task:token-level-critic-rl`. Active plug-in. Long-CoT critic plus DAPS. Does **not** replace BPCO or CISPO.
463. **FORK (Precision Objective)**: **FORK** (`method:fork-precision`, `arXiv:2610.33512`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Necessity/factual precision on a rubric host. Distinct from `method:forkgrpo`. Does **not** replace CANOPY or DRACO.
464. **ProAS**: **ProAS** (`method:proas`, `arXiv:2610.18683`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Agentic Reference Graph advantage shaping. Code LINs-lab/ProAS. SKIPPED 2026-10-14; ingested 2026-10-27. Does **not** replace CANOPY.
465. **Steered-Teacher OPSD**: **Steered-Teacher OPSD** (`method:steer-teacher`, `arXiv:2610.34005`) on `task:privileged-teacher-opsd`. Active plug-in. Steers teacher activations against reference hallucination. Does **not** replace VISTA.
466. **MiRL**: **MiRL** (`method:mirl`, `arXiv:2610.35697`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Error-targeted terminal-agent RL. Code runchu-tian/MiRL. Does **not** replace CodeMidas or ReTerm.
467. **SWE-Ladder**: **SWE-Ladder** (`method:swe-ladder`, `arXiv:2610.33667`) on `task:privileged-teacher-opsd`. Active plug-in. Stage-matched privileged OPSD. Code sekongger/SWE-Ladder. Does **not** replace VISTA or mini-SWE-agent.
468. **INTRA**: **INTRA** (`method:intra`, `arXiv:2610.34056`) on `task:posttrain-attention-sparsification`. Active plug-in. Interleaved scatter/gather static sparse attention. Code NovTi/INTRA. Does **not** replace SAS.
469. **Error-Diffusion Binary Weights**: **Error Diffusion** (`method:error-diffusion`, `arXiv:2610.34566`) on `task:1bit-extreme-quantization`. Active plug-in. Dithered residual instead of latent+Adam. Code pierreolivierbonin/error-diffusion-binary-weight-lms. Does **not** replace Sparse-BitNet.
470. **dSpark**: **dSpark** (`method:dspark`, `arXiv:2610.35804`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Distills dLLM unmasking schedules. Code VILA-Lab/dSpark. Does **not** replace A2D or JustOPD.
471. **SEPO**: **SEPO** (`method:sepo`, `arXiv:2610.34137`) on `task:math-code-rl-dense`. Active plug-in. Policy-intrinsic exploration then self-distill. Does **not** replace CISPO or OPD.
472. **TUON**: **TUON** (`method:tuon`, `arXiv:2610.35130`) on `task:llm-pretraining-optimization`. Active plug-in. Mix-then-polarize T-SVD optimizer. Distinct from `method:t-muon`. Does **not** replace Muon2.
473. **PAPO**: **PAPO** (`method:papo`, `arXiv:2610.34862`) on `task:multi-reward-rlvr`. Active plug-in. Priority-preserving primary/auxiliary fusion. Does **not** replace CorrGRPO or DARA.
474. **GPDPO**: **GPDPO** (`method:gpdpo`, `arXiv:2610.35480`) on `task:multi-reward-rlvr`. Active plug-in. Pareto-dominance reuse of conflict-filtered rollouts. Does **not** replace CorrGRPO or DARA.
475. **MXFP8 RL Matching**: **MXFP8 RL** (`method:mxfp8-rl`, `arXiv:2610.34915`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Same-grid MXFP8 sampler on Blackwell. Does **not** replace TRACE / TRIAGE or miniTE.
476. **DTCA**: **DTCA** (`method:dtca`, `arXiv:2610.35201`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Denoising token credit for dLLM RL. Does **not** replace A2D or ForkGRPO.
477. **ScaleRLT**: **ScaleRLT** (`method:scalerlt`, `arXiv:2610.34427`) on `task:recurrent-encoder-decoder-lm`. Active plug-in. Exact hybrid logp for deferred looped RL. Does **not** replace RLT.
478. **MPO**: **MPO** (`method:mpo`, `arXiv:2610.35013`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Turn-scale advantage plus turn-level IS. Mention on `task:agentic-async-rl`. Does **not** replace CANOPY or SAO.
479. **RoAR**: **RoAR** (`method:roar`, `arXiv:2610.34951`) on `task:math-code-rl-dense`. Active plug-in. Agreement reward on verified-correct GRPO traces. Does **not** replace CISPO.
480. **Skill Adaptation**: **Skill Adaptation** (`method:skill-adaptation`, `arXiv:2610.33024`) on `task:agent-harness-runtime`. Active plug-in. Rewrites harness skills to the executor. Does **not** replace omp2.
481. **LSTM-Style Shared-KV Loop**: **LSTM-looped KV** (`method:lstm-looped-kv`, `arXiv:2610.33360`) on `task:recurrent-encoder-decoder-lm`. Active plug-in. Shared KV across LSTM-style loops. Does **not** replace RLT.
482. **DoubleFree**: **DoubleFree** (`method:doublefree`, `arXiv:2610.34272`) on `task:student-distillation`. Active plug-in. Rollout-free consolidation of domain-RL traces. Does **not** replace OPD or Open-MOPD.
483. **Hack-Audit**: **Hack-Audit (LB)** (`method:hack-audit`, `arXiv:2610.35716`) on `task:math-code-rl-dense`. Active plug-in. Budgeted strong-verifier audits on low-pass GRPO groups. Does **not** replace CISPO.
484. **Sign law for entropy drift** (claim note, no new method): `paper:sign-law-entropy-rlvr` (`arXiv:2610.34044`) on `task:math-code-rl-dense`. Sampler mismatch sets entropy-drift sign. Does **not** retarget CISPO.
485. **Muon last-iterate NS** (claim note, no new method): `paper:muon-last-iterate-ns` (`arXiv:2610.34158`) on `task:llm-pretraining-optimization`. Finite Newton-Schulz last-iterate stationarity. Does **not** retarget Muon2.
486. **LoRA task format** (claim note, no new method): `paper:lora-task-format` (`arXiv:2610.33813`) on `task:lora-quality-tuning`. Format/LR confound vs full FT. Does **not** retarget lr-matters-lora.
487. **Credit helps/hurts** (claim note, no new method): `paper:credit-helps-hurts` (`arXiv:2610.35497`) on `task:outcome-only-long-horizon-agent-rl`. Process credit by horizon. Does **not** retarget CANOPY or DRACO.
488. **Luck-carrying lessons** (claim note, no new method): `paper:luck-carrying-lessons` (`arXiv:2610.33029`) on `task:agent-memory`. Lessons carry chance from noisy outcomes. Does **not** retarget ACE.
489. **Intervention-certified amplification** (claim note, no new method): `paper:intervention-certified` (`arXiv:2610.33882`) on `task:math-code-rl-dense`. Hybrid SFT/RL can amplify pretrained tool patterns. Does **not** retarget CISPO or OLMo-3.

490. **MuonGS**: **MuonGS** (`method:muongs`, `arXiv:2610.37647`) on `task:llm-pretraining-optimization`. Active plug-in. Gram-Schmidt radial projection without freezing weight norm. Does **not** replace Muon2.

491. **EnergyCal**: **EnergyCal** (`method:energycal`, `arXiv:2610.37062`) on `task:llm-pretraining-optimization`. Active plug-in. Attenuates routed-expert Newton-Schulz updates to cut MoE Muon loss spikes. Mention on `task:pretrain-moe-frontier`. Does **not** replace Muon2 or DeepSeek-V4 / Kimi-K3.

492. **MuSAM**: **MuSAM / MoMuSAM** (`method:musam`, `arXiv:2610.37225`) on `task:llm-pretraining-optimization`. Active plug-in. SAM on Muon's orthogonalized update; MoMuSAM uses momentum as the perturbation. Does **not** replace Muon2.

493. **Guided-RLVR**: **Guided-RLVR** (`method:guided-rlvr`, `arXiv:2610.37041`) on `task:math-code-rl-dense`. Active plug-in. Steering tokens at critical thinking steps. Does **not** replace CISPO.

494. **MPOPD**: **MPOPD** (`method:mpopd`, `arXiv:2610.36477`) on `task:student-distillation`. Active plug-in. Geometric student-teacher mixture sampled in one forward pass. Code csr16/MPOPD. Does **not** replace OPD.

495. **SetGRPO**: **SetGRPO** (`method:setgrpo`, `arXiv:2610.36807`) on `task:multi-reward-rlvr`. Active plug-in. Risk-gates GRPO group updates inside a joint uncertainty set. Does **not** replace CorrGRPO or DARA.

496. **PICO**: **PICO** (`method:pico`, `arXiv:2610.36849`) on `task:all-zero-verifier-groups`. Active plug-in. Joint expert-guided decoding when groups are silent. Mention on `task:math-code-rl-dense`. Does **not** replace VeriGate or CISPO.

497. **AdaRoll-GRPO**: **AdaRoll-GRPO** (`method:adaroll-grpo`, `arXiv:2610.37429`) on `task:math-code-rl-dense`. Active plug-in. Offline Bayes-adaptive per-question rollout allocation. Does **not** replace CISPO.

498. **CONCUR**: **CONCUR** (`method:concur`, `arXiv:2610.36437`) on `task:multi-reward-rlvr`. Active plug-in. Projects gated auxiliaries onto a primary-monotone vector. Does **not** replace CorrGRPO or DARA.

499. **HiLo-RD**: **HiLo-RD** (`method:hilo-rd`, `arXiv:2610.36901`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Large-window teacher vs cropped small-window representation matching. Does **not** replace A2D or JustOPD.

500. **CoHARL**: **CoHARL** (`method:coharl`, `arXiv:2610.36469`) on `task:agent-harness-runtime`. Active plug-in. Co-evolves a shared policy with a population of executable harnesses. Does **not** replace omp2.

501. **ConCal**: **ConCal** (`method:concal`, `arXiv:2610.37195`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Pools continuation evidence across matched incoming transitions. Code Yingjian-Chen/ConCal. Does **not** replace CANOPY.

502. **EnvSched**: **EnvSched** (`method:envsched`, `arXiv:2610.37609`) on `task:agentic-async-rl`. Active plug-in. Dual-graph environment-task rollout scheduling. Does **not** replace SAO.

503. **SimplexLoRA**: **SimplexLoRA** (`method:simplex-lora`, `arXiv:2610.37206`, EMNLP 2026 Findings) on `task:lora-quality-tuning`. Active plug-in. Frozen simplex rank reallocation after a short warm-up. Code brain-lab-research/SimplexLoRA. Mention on `task:parameter-efficient-fine-tuning`. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.

504. **ResCom**: **ResCom** (`method:rescom`, `arXiv:2610.35955`) on `task:fp4-hardware-training`. Active plug-in. Closed-form activation-residual W+A PTQ correction. Does **not** replace Quartet-II or DualQuant.

505. **DuplexTune**: **DuplexTune** (`method:duplextune`, `arXiv:2610.36009`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Coupled hidden-state replay through frozen MoE modules. Does **not** replace SCALE.

506. **NLD-Uni**: **NLD-Uni** (`method:nld-uni`, `arXiv:2610.36466`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Cross-paradigm OPD of an AR VLM and a flow model into one discrete dLLM. Mention on `task:student-distillation`. Does **not** replace A2D or OPD.

507. **TDLM**: **TDLM** (`method:tdlm`, `arXiv:2610.36940`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Per-position hidden-state history inside a frozen denoiser. Mention on `task:continuous-diffusion-lm-pretrain`. Does **not** replace A2D or SemiCat.

508. **CIGA**: **CIGA** (`method:ciga`, `arXiv:2610.36755`) on `task:training-data-attribution`. Active plug-in. Semantics-stable gradient features for instruction-data scoring. Does **not** replace MAGIC.

509. **SynthAPI**: **SynthAPI** (`method:synthapi`, `arXiv:2610.37648`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Tool/task/database-controlled synthetic tool-use envs plus a 849-model scaling law. Does **not** replace CodeMidas.

510. **Edge of Stability / Convexity** (claim note, no new method): `paper:edge-of-stability-llm` (`arXiv:2610.36778`) on `task:llm-pretraining-optimization`. Quadratic LR rules fail. Does **not** retarget Muon2.

511. **Delta-learning limits** (claim note, no new method): `paper:delta-learning-limits` (`arXiv:2610.37058`) on `task:direct-preference-alignment`. Single-pair generators inject quality-independent biases. Does **not** retarget OLMo-3.

512. **Unsupervised RLVR collapse** (claim note, no new method): `paper:unsupervised-rlvr-collapse` (`arXiv:2610.37553`) on `task:label-free-reasoner-posttrain`. Cross-task coupling drives majority-vote collapse. Does **not** retarget u-OPSD.

513. **WiD**: **WiD** (`method:wid`, `arXiv:2610.36192`) on `task:pixel-diffusion-pretrain`. Active plug-in. Trainable Wiener path in a native pixel decoder; PixelDiT-XL IN-256 FID 1.53 at 500 epochs vs native 1.54 at 800. Does **not** replace Representation Guidance.

514. **What outcome RL buys** (claim note, no new method): `paper:outcome-rl-buys` (`arXiv:2610.34894`) on `task:math-code-rl-dense`. Finishing is 82% of the pass@1 change at 4k/8k; reach ≤2.1 pp. Complements `paper:what-rl-brings`. Does **not** retarget CISPO.

515. **Memory tax** (claim note, no new method): `paper:memory-tax` (`arXiv:2610.34073`) on `task:agent-memory`. Eleven memory systems vs naive RAG; many underperform. Keep a raw-history retrieval path. Does **not** retarget ACE.

516. **AIR**: **AIR** (`method:air-elr`, `arXiv:2610.40362`) on `task:llm-pretraining-optimization`. Active plug-in. Affine 1/sqrt(t) ELR under weight-normalized training; 128B-token MoE ~0.01 loss vs cosine. Does **not** replace Muon2.

517. **Soft-MTP**: **Soft-MTP** (`method:soft-mtp`, `arXiv:2610.38331`) on `task:diffusion-augmented-ar`. Active plug-in. Recovers the KL self-distillation term in MTP CE. Code JaydenTeoh/Soft-MTP. Mention on `task:pretrain-dense-7b`. Does **not** replace Uno.

518. **ATI-OPD**: **ATI-OPD** (`method:ati-opd`, `arXiv:2610.38160`) on `task:student-distillation`. Active plug-in. Adaptive teacher-prefix splice on long-sequence OPD. Does **not** replace OPD.

519. **TESD**: **TESD** (`method:tesd`, `arXiv:2610.38637`) on `task:privileged-teacher-opsd`. Active plug-in. Teacher-evolution self-distillation with reliability-weighted student updates. Does **not** replace VISTA.

520. **WISD**: **WISD** (`method:wisd`, `arXiv:2610.38681`) on `task:teacher-free-on-policy-self-adaptation`. Active plug-in. Weakening-induced OPSD via quant/prune; Qwen3.5-4B prune HMMT 57.7→70.5. Code jet-ai-projects/WISD. Does **not** replace OPSA.

521. **SCOPE (agent)**: **SCOPE** (`method:scope-agent-opsd`, `arXiv:2610.38391`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Critical-step agent OPSD; Qwen2.5-3B ALFWorld 97.7 / WebShop 85.2. Distinct from `method:scope-opsd` / `method:scope-t2i`. Does **not** replace CANOPY.

522. **MTA-OPSD**: **MTA-OPSD** (`method:mta-opsd`, `arXiv:2610.40574`) on `task:privileged-teacher-opsd`. Active plug-in. Token-level multi-teacher adaptive OPSD. Code xingzhejun/MTA-OPSD. Does **not** replace VISTA.

523. **TACE**: **TACE** (`method:tace`, `arXiv:2610.40250`) on `task:multi-reward-rlvr`. Active plug-in. Two-stage OT baseline plus budget-neutral token credit. Mention on `task:math-code-rl-moe`. Does **not** replace CorrGRPO / DARA.

524. **SCARL**: **SCARL** (`method:scarl`, `arXiv:2610.40407`) on `task:math-code-rl-dense`. Active plug-in. Sequence confidence-aligned RL; never re-signs. Code kezhh163/scarl. Does **not** replace CISPO.

525. **GGA-PW**: **GGA-PW** (`method:gga-pw`, `arXiv:2610.39931`) on `task:linear-time-sequence-modeling`. Active plug-in. Gradient-aware mixed-precision plus Pure-Write window for GDN state quant. Does **not** replace Mamba-2 or PACE.

526. **Data-constrained HP ensemble**: **Data-Constrained HP Transfer + Ensemble** (`method:data-constrained-hp-ensemble`, `arXiv:2610.37842`) on `task:data-constrained-pretrain`. Active plug-in. FineWeb 100M unique tokens −0.15 nats. Does **not** replace Repeated-Token Worth.

527. **MDraft**: **MDraft** (`method:mdraft`, `arXiv:2610.37778`) on `task:diffusion-augmented-ar`. Active plug-in. Multi-draft OPD for parallel diffusion drafters. Does **not** replace Uno.

528. **CoCA**: **CoCA** (`method:coca`, `arXiv:2610.38566`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Capability-aware policy+rubric co-evolution. Distinct from RACE. Does **not** replace CANOPY or DRACO.

529. **RACE**: **RACE** (`method:race-rubric`, `arXiv:2610.40096`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Reward-adaptive co-evolution of policy and rubric. Distinct from CoCA. Does **not** replace CANOPY or DRACO.

530. **IDM**: **IDM** (`method:idm`, `arXiv:2610.39633`) on `task:posttrain-diffusion`. Active plug-in. DMD plus EMA moment matching; LongText-Bench 94.25% ZH / 90.20% EN at 2 NFE. Code inclusionAI/IDM. Does **not** replace DiffusionOPSD / Self-OPD.

531. **A-RSI**: **A-RSI** (`method:a-rsi`, `arXiv:2610.38568`) on `task:data-free-self-evolution`. Active plug-in. Adaptive task-pool refresh for zero-data multimodal RSI. Does **not** replace J-Zero.

532. **MASS**: **MASS** (`method:mass-opsd`, `arXiv:2610.38154`) on `task:privileged-teacher-opsd`. Active plug-in. Multi-mask selective self-distillation of one gold solution. Does **not** replace VISTA.

533. **C-MOPD**: **C-MOPD** (`method:c-mopd`, `arXiv:2610.39876`) on `task:student-distillation`. Active plug-in. Calibrated Top-K MOPD for a dynamic MoE; Turing-20B-A2B 0.9988 overall. Paper Open-MOPD is not the library 83.4% bake-off. Does **not** replace Open-MOPD.

534. **WebAnything**: **WebAnything** (`method:webanything`, `arXiv:2610.37786`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. Automated wild-web env reconstruction; Qwen3.5-9B REAL +9.9pp. Code china-qijizhifeng/Web-Anything. Does **not** replace RecreationWorld.

535. **H2R**: **H2R** (`method:h2r`, `arXiv:2610.39934`) on `task:math-code-rl-dense`. Active plug-in. Hierarchical hint-based reward for math RLVR. Does **not** replace CISPO.

536. **No free lunch in RLVR** (claim note, no new method): `paper:rlvr-no-free-lunch` (`arXiv:2610.39295`) on `task:math-code-rl-dense` / `task:passk-reasoning-coverage`. Every pass@1 gain has a pass@k price. Code yliusci/no-free-lunch-rlvr. Does **not** retarget CISPO or ES-reasoning.

537. **Muon first MoE layer** (claim note, no new method): `paper:muon-first-moe-layer` (`arXiv:2610.37914`) on `task:llm-pretraining-optimization`. Muon roughly doubles first-layer routing-bias span. Code marcoshernanz/muon-moe-routing. Does **not** retarget Muon2.

538. **Weight-update leverage** (claim note, no new method): `paper:weight-update-leverage` (`arXiv:2610.37719`) on `task:llm-pretraining-optimization`. bf16 without an fp32 master freezes 36–99% of coords. Does **not** retarget Muon2 or OLMo-3.

539. **Quantization loss spikes** (claim note, no new method): `paper:quantization-loss-spikes` (`arXiv:2610.38277`) on `task:llm-pretraining-optimization`. LM-head quantization time-bombs; SGD+momentum on the head. Does **not** retarget Muon2.

540. **OPD entropy-shape** (claim note, no new method): `paper:opd-entropy-shape` (`arXiv:2610.39020`) on `task:student-distillation`. Entropy-shape correlation predicts the OPD teacher. Code maybenotime/opd-esc. Does **not** retarget OPD.

541. **Li2SAO**: **Li2SAO** (`method:li2sao`, `arXiv:2610.40726`) on `task:agentic-async-rl`. Active plug-in. Group-relative critic bootstrap then single-rollout GAE. Code jd-cc-coder/Li2SAO. Does **not** replace SAO.

542. **DLC**: **DLC** (`method:dlc`, `arXiv:2610.40945`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Splits numerical discrepancy from policy lag; ESS<0.5 resync. Code Skylanding/Training-Inference-Mismatch. Mention on `task:agentic-async-rl`. Does **not** replace TRACE / TRIAGE.

543. **Fair Cast**: **Fair Cast** (`method:fair-cast`, `arXiv:2610.41073`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Unbiased fp32-to-bf16 export so sub-ulp RL updates survive. Code andrewgcodes/faircast. Distinct from Rounding-Align RL / DLC. Does **not** replace TRACE / TRIAGE.

544. **Muon-RT**: **Muon-RT** (`method:muon-rt`, `arXiv:2610.41104`) on `task:llm-pretraining-optimization`. Active plug-in. Reuses EMA teacher-student displacement as Muon history for SDFT/SDPO. Mention on `task:student-distillation`. Does **not** replace Muon2 or OPD.

545. **Mage-VL-Cowork**: **Mage-VL-Cowork** (`method:mage-vl-cowork`, `arXiv:2610.40747`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. 4B five-stage hybrid CUA; OSWorld-Verified 66.0% is not OSWorld 2.0. Code microsoft/Mage. Distinct from OS-Helix. Does **not** replace RecreationWorld or Claude computer-use.

546. **BYOD**: **BYOD** (`method:byod`, `arXiv:2610.41574`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. LoRA-only AR→masked DLM conversion (4.1–5.8% params). Code RuurdKuiper/BYOD. Distinct from JustOPD. Does **not** replace A2D.

547. **UpLoop**: **UpLoop** (`method:uploop`, `arXiv:2610.41720`) on `task:elastic-depth-looped-lm`. Active plug-in. FLOP-matched dense upcycling into a looped Transformer; 1.3B 22.99→27.52. Mention on `task:compute-matched-moe-looped-pretrain`. Does **not** replace ELR, SMELT, or Looped Models Done Right.

548. **Stepwise Querying**: **Stepwise Querying** (`method:stepwise-querying`, `arXiv:2610.41769`) on `task:student-distillation`. Active plug-in. Black-box teacher step queries then ordinary SFT; 14/16 wins. Sibling of TraceForge. Does **not** replace OPD.

549. **SV-Training**: **SV-Training** (`method:sv-training`, `arXiv:2610.40998`, NeurIPS 2026) on `task:instruct-sft-alignment`. Active plug-in. Residual-stream steering for SFT/distill (+12% thinking-teacher) and GRPO all-wrong advantage-repair. Code tiejin98/sv_training. Mentions on `task:student-distillation` / `task:math-code-rl-dense`. Does **not** replace OLMo-3, OPD, or CISPO.

550. **CRoS**: **CRoS** (`method:cros`, `arXiv:2610.42054`) on `task:math-code-rl-dense`. Active plug-in. Scramble-order CoT causality reward; Gemma-3-4B OOD 46.8 vs 43.8. Project xxiaoyuuuu.github.io/CRoS-Page. Does **not** replace CISPO.

551. **TSBPO**: **TSBPO** (`method:tsbpo`, `arXiv:2610.41697`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Tree allocator plus sibling/observation-group credit; Qwen2.5-1.5B ALFWorld 97.79/96.64, WebShop 81.07. Does **not** replace CANOPY.

552. **No free loop** (claim note, no new method): `paper:no-free-loop` (`arXiv:2610.42030`) on `method:elr` / `method:uploop` / `method:looped-models-done-right`. Post-train loops pay only at 0.8B; 4B/9B fail the equal-parameter test. Does **not** retarget ELR.

553. **ProLand**: **ProLand** (`method:proland`, `arXiv:2611.00236`) on `task:lora-quality-tuning`. Active plug-in. Stiefel landing + Muon-style LoRA; highest average among compared methods on 11 GLUE/decoder tasks. No public code. Does **not** replace lr-matters-lora. Mention on `task:parameter-efficient-fine-tuning`.

554. **MEMENTO**: **MEMENTO** (`method:memento`, `arXiv:2611.00244`) on `task:long-context-prompt-offload`. Active plug-in. Trained compaction; Qwen3-8B book QA 36.9%→67.8% at ≤20K over books to 2.5M tokens. No public code. Does **not** replace RLM.

555. **Self-Steered Reasoner**: **SSR / RASD** (`method:self-steered-reasoner`, `arXiv:2611.00796`) on `task:privileged-teacher-opsd`. Active plug-in. Reachability-aligned privileged self-distill; recovers 74.6% of pass@64=0 problems; +4.9pp AIME25/26+HMMT26. Distinct from `method:ssr`. No public code. Does **not** replace VISTA.

556. **Adaptive-Policy Distillation**: **APD** (`method:adaptive-policy-distill`, `arXiv:2611.00852`) on `task:student-distillation`. Active plug-in. Knowledge-injection OPD; +54.6% vs OPD; QASPER 0.558 F1 / BioASQ 0.486 MRR. No public code. Does **not** replace OPD.

557. **OC-OPD**: **OC-OPD** (`method:oc-opd`, `arXiv:2611.01965`) on `task:student-distillation`. Active plug-in. Observation-coordinated reverse/forward KL. Code RuoranXu/OC-OPD. Does **not** replace OPD.

558. **Bernoulli OPD**: **Bernoulli OPD** (`method:bernoulli-opd`, `arXiv:2611.02093`) on `task:student-distillation`. Active plug-in. Bernoulli token-prob matching so high-confidence student tokens still move. Code duterscmy/Bernoulli-OPD. Does **not** replace OPD.

559. **Order-Only OPD**: **O³PD** (`method:order-only-opd`, `arXiv:2611.02112`) on `task:student-distillation`. Active plug-in. Ordinal top-K OPD; up to +2.9 avg / +5.6 AIME25 vs OPD. No public code. Does **not** replace OPD.

560. **SWE-Trail**: **SWE-Trail** (`method:swe-trail`, `arXiv:2611.02074`) on `task:coding-agent-rl-environment-construction`. Active plug-in. History-guided SWE trajectory collection; 124B +2.33 / +1.60 pp vs independent sampling. No public code. Does **not** replace CodeMidas.

561. **ParetoSaddler**: **ParetoSaddler** (`method:paretosaddler`, `arXiv:2611.02079`) on `task:agent-harness-runtime`. Active plug-in. Pareto quality+cost harness search; ClawMark 70.86→81.35% and $1.17→$1.01; GAIA2 56.22→62.89% and $0.78→$0.45. Code announced aka.ms/ParetoSaddler-website. Does **not** replace omp2. Sibling of ActiveSaddler.

562. **SGR-OPSD**: **SGR-OPSD** (`method:sgr-opsd`, `arXiv:2611.02414`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Subgoal-graph privileged OPSD; ALFWorld Qwen2.5-7B 85.8%, +7.4 vs GRPO. No public code. Does **not** replace CANOPY.

563. **RLiD**: **RLiD** (`method:rlid`, `arXiv:2611.02455`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Decision-plane RL; ALFWorld 99.3% in 12.7 H100-h vs token-level 86.6% in 17.3h. Mention on `task:agentic-async-rl`. No public code. Does **not** replace CANOPY or SAO.

564. **FADE**: **FADE** (`method:fade`, `arXiv:2611.03625`) on `task:math-code-rl-dense`. Active plug-in. Factored ability-difficulty RLVR scheduler. Distinct from ThinkPrior / NGU / AdaRoll-GRPO. No public code. Does **not** replace CISPO.

565. **FLAMIA**: **FLAMIA** (`method:flamia`, `arXiv:2611.03344`) on `task:fp4-hardware-training`. Active plug-in. MXFP8/NVFP4 Blackwell attention; 1.10–1.40× B200 / 1.06–1.42× B300. Code yandex-research/flamia-blackwell-attention. Does **not** replace Quartet-II.

566. **Sonar-MoE**: **Sonar-MoE** (`method:sonar-moe`, `arXiv:2611.03577`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. In-backward expert updates; 19–22% peak mem; bitwise-identical without expert clip. No public code. Does **not** replace SCALE.

567. **CUA-Master**: **CUA-Master** (`method:cua-master`, `arXiv:2611.03126`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. Nested flywheel CUA; 27B OSWorld Verified 80.2 / OSWorld 2.0 36.9 is not Claude paper-protocol ranking. Code xlyu0106/CUA-Master. Mention on `task:computer-use-agent`. Does **not** replace RecreationWorld or Claude computer-use.

568. **NorthCUA**: **NorthCUA** (`method:northcua`, `arXiv:2611.02102`) on `task:hybrid-computer-use-agent-rl`. Active plug-in. Experience-flywheel CUA; open-source SOTA under reported settings, not OSWorld 2.0 paper protocol. Code beipo-ai/NorthCUA. Does **not** replace RecreationWorld or Claude computer-use.

569. **SFTProbe**: **SFTProbe** (`method:sftprobe`, `arXiv:2611.00554`, NeurIPS 2026) on `task:instruct-sft-alignment`. Active plug-in. LoRA-probe SFT selection; 5k matches 89k OpenThoughts-Math; 7.5k +2.5%. Project bigml-cs-ucla.github.io/SFTProbe-page/. Does **not** replace OLMo-3.

570. **EP-OPD**: **EP-OPD** (`method:ep-opd`, `arXiv:2611.01967`) on `task:student-distillation`. Active plug-in. Evidence-paired OPD; recovers 54–66% of OPD's counterfactual-accuracy loss while keeping 80–85% of original-doc gain. Code RuoranXu/EP-OPD. Does **not** replace OPD.

571. **Team-GRPO**: **Team-GRPO** (`method:team-grpo`, `arXiv:2611.02404`) on `task:math-code-rl-dense`. Active plug-in. α=+1 unbiased group-dependent GRPO; GlobalOpinionQA error 0.20→0.08 vs GRPO collapse. Mention on `task:passk-reasoning-coverage`. No public code. Does **not** replace CISPO.

572. **Multi-Epoch Ensemble**: **Multi-Epoch Ensemble** (`method:multi-epoch-ensemble`, `arXiv:2611.03590`) on `task:data-constrained-pretrain`. Active plug-in. FineWeb logit averaging under a unique-token budget. No public code. Does **not** replace Repeated-Token Worth.

573. **Muon-SW tuning gap** (claim note, no new method): `paper:muon-sw-tuning-gap` (`arXiv:2611.02529`) on `method:muon2`. ~90% of Muon-SW gain is a tuning gap (0.035→0.0026 BPB). Code ethxin0011/weight_decay_ladder. Does **not** retarget Muon2.

574. **RLVR sharpens** (claim note, no new method): `paper:rlvr-sharpens` (`arXiv:2611.02574`) on `task:math-code-rl-dense`. OLMo-2-1B GSM8K pass@1 58.0→61.3 but coverage 94.5→96.9; probes show no sharper internal error picture. Does **not** retarget CISPO.

575. **Muon-AdamW FT gap** (claim note, no new method): `paper:muon-adamw-ft-gap` (`arXiv:2611.03633`) on `method:muon2`. At large pretrain data, AdamW beats Muon after FT. Does **not** retarget Muon2.

576. **Not all reasoning generalizes** (claim note, no new method): `paper:not-all-reasoning-generalizes` (`arXiv:2611.03627`) on `task:math-code-rl-dense`. RLVR ID derivation collapses to brute-force under OOD; bijective co-train restores. Does **not** retarget CISPO.

577. **Hinted scaling laws** (claim note, no new method): `paper:hinted-scaling-laws` (`arXiv:2611.02270`) on `task:llm-pretraining-optimization`. Hinted GSM8K forecast error 21pp→4.3; 10^20 FLOPs fit forecasts 10^23 within 3pp. Does **not** retarget Muon2.

578. **MoeResQ**: **MoeResQ** (`method:moeresq`, `arXiv:2611.04376`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Symmetric residual-corrected FP4 MoE RL; Qwen3-30B-A3B GRPO AMC23 84.45 vs BF16 85.10 vs HiF4 65.23. No public code. Does **not** replace TRACE / TRIAGE.

579. **GroupClip**: **GroupClip** (`method:groupclip`, `arXiv:2611.04449`) on `task:linear-time-sequence-modeling`. Active plug-in. Decoupled embedding clip for gated models; GateFloor lives on this card. No public code. Does **not** replace Mamba-2.

580. **LoCo**: **LoCo** (`method:loco`, `arXiv:2611.04814`) on `task:math-code-rl-dense`. Active plug-in. Local continue-vs-conclude length control; math −41.7% to −45.4%. Code MuyaoYuan/LoCo. Sibling of When2Think / LSD. Does **not** replace CISPO.

581. **FuRA-S**: **FuRA-S** (`method:fura-s`, `arXiv:2611.04797`) on `task:4bit-peft-quantization`. Active plug-in. Forward-only block-spectral INT4 specialists; phone-use 6–23%→89–100%. Mention on `task:full-lowbit-finetune`. No public code. Does **not** replace AQLoRA-Q or GradCodeS.

582. **ToolSpace**: **ToolSpace** (`method:toolspace`, `arXiv:2611.05036`) on `task:coding-agent-rl-environment-construction`. Active plug-in. MCP-trace tool envs; Qwen3.6-35B-A3B 23.0→41.0. Code dongguanting/ToolSpace. Does **not** replace CodeMidas.

583. **RSI-Dojo**: **RSI-Dojo** (`method:rsi-dojo`, `arXiv:2611.03698`) on `task:agentic-rsi-routing-posttrain`. Active plug-in. RSI-Craft 281-env gym; SFT +8.74 / +16.87 PostTrainBench. No public code. Does **not** replace NeoHorse-1.

584. **SaMA**: **SaMA** (`method:sama`, `arXiv:2611.04462`, NeurIPS 2026) on `task:lora-quality-tuning`. Active plug-in. Kronecker PEFT with quadratic rank. Mention on `task:parameter-efficient-fine-tuning`. No public code. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.

585. **Dory**: **Dory** (`method:dory`, `arXiv:2611.03998`) on `task:elastic-depth-looped-lm`. Active plug-in. nGPT looped 4B, 6T tokens (4.5T NVFP4); 12-bench 35.2→40.6 at k=4. Mention on `task:fp4-hardware-training`. Official train code none. Does **not** replace ELR.

586. **Best-of-Depth**: **Best-of-Depth** (`method:best-of-depth`, `arXiv:2611.04663`) on `task:elastic-depth-looped-lm`. Active plug-in. Train all depths as a candidate set; N-Queens coverage 91.03% vs 45.75% final-depth. No public code. Does **not** replace ELR.

587. **MDSkill**: **MDSkill** (`method:mdskill`, `arXiv:2611.05313`) on `task:agent-memory`. Active plug-in. Multi-view OPSD of skill memory; ALFWorld/WebShop +7.1/+8.1. Mention on `task:outcome-only-long-horizon-agent-rl`. `code_status: announced`. Does **not** replace ACE.

588. **Meta2**: **Meta2** (`method:meta2`, `arXiv:2611.05139`) on `task:agent-harness-runtime`. Active plug-in. Online KEEP/EVOLVE meta-skill; TB2.1 81.00%. No public code. Does **not** replace omp2.

589. **ReSI-Math**: **ReSI-Math** (`method:resi-math`, `arXiv:2611.04787`) on `task:math-code-rl-dense`. Active plug-in. Recoverable RLVR restage; Qwen3-VL-8B 78.71→80.16. Code CNU-Bot-Group/ReSI-Math. Does **not** replace CISPO.

590. **You Don't Need Long Context** (claim note, no new method): `paper:you-dont-need-long-context` (`arXiv:2611.05306`) on `task:long-context-prompt-offload`. Compaction can replace a long native window for many dumped-document jobs. Does **not** retarget RLM.

591. **Domain inductive biases** (claim note, no new method): `paper:domain-inductive-biases` (`arXiv:2611.03756`, NeurIPS 2026 position) on `task:llm-pretraining-optimization` / `task:open-data-recipe`. Domain biases are not obsolete at foundation scale. Does **not** retarget Muon2 or OLMo-3.

592. **C-GRPO**: **C-GRPO** (`method:c-grpo`, `arXiv:2611.05591`, NeurIPS 2026) on `task:math-code-rl-dense`. Active plug-in. Conformal adaptive GRPO group size; 49–70% fewer train rollouts at matched pass@1; Llama-3.1-8B GSM8K up to 82% savings. Code AryaFayyazi/CGRPO. Sibling of NGU / ThinkPrior / AdaRoll-GRPO. Distinct from THUDM/CaRR citation-aware C-GRPO. Does **not** replace CISPO.

593. **RcRL**: **RcRL** (`method:rcrl`, `arXiv:2611.06244`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Pairwise + rubric-criteria curriculum for non-verifiable domains; Qwen3-4B human win 70.5%; HealthBench +14.60% / +25.38% vs RaR. No public code. Sibling of DRACO / MetaRubric / CoCA / RACE. Does **not** replace CANOPY or DRACO.

594. **HarnessFlow**: **HarnessFlow** (`method:harnessflow`, `arXiv:2611.06254`) on `task:agent-harness-runtime`. Active plug-in. MCTS full-harness search, 15 refinements; 69.48% mean, +10.89 vanilla / +3.95 Meta-Harness; 41.4% of Codex cost. No dedicated GitHub. Sibling of ParetoSaddler / ActiveSaddler. Does **not** replace omp2.

595. **SpecOPD**: **SpecOPD** (`method:specopd`, `arXiv:2611.02846`) on `task:diffusion-augmented-ar`. Active plug-in. Branch-parallel OPD for speculative drafters; +41.45% mean AL, 16.09× supervised-token throughput vs sequential OPD, 3.56× vs AR. Mention on `task:student-distillation`. Distinct from MDraft. No SpecOPD repo. Does **not** replace Uno or OPD.

596. **TurnWise**: **TurnWise** (`method:turnwise`, `arXiv:2611.06728`) on `task:rl-video-mllm`. Active plug-in. Turn-level GRPO remaining-return + turn-mean loss for streaming video; Qwen2.5-VL-3B 43.56 / 21.59 / 49.43; Qwen3-VL-4B 42.44 / 11.15 / 58.96. Code announced. Sibling of OraRL / FrameGRPO / MPO. Does **not** replace OraRL.

597. **(M)OPD OOD consolidation** (claim note, no new method): `paper:opd-ood-consolidation` (`arXiv:2611.05609`) on `task:student-distillation`. IND 96.04–102.73% of teachers; OOD 2.45–16.25% below base; compositional OOD 18.19–24.34% below best teachers. Complements self-distillation-ood / opd-failure-problems / opd-skill-not-knowledge. Does **not** retarget OPD or Open-MOPD.

598. **Multi-turn RL budget** (claim note, no new method): `paper:multi-turn-rl-budget` (`arXiv:2611.06483`) on `task:outcome-only-long-horizon-agent-rl`. Multi-turn RL mainly error recovery / long-horizon, not per-step quality; gains need large T. Mention on `task:agentic-async-rl`. BudgetMix is not a library method. Complements agentic-self-distill-reality / credit-helps-hurts. Does **not** retarget CANOPY or SAO.

599. **MoE expert-deactivation weight rule** (claim note, no new method): `paper:moe-expert-deactivation-weight-rule` (`arXiv:2611.05804`) on `task:pretrain-moe-frontier`. Inference deactivation must match the train-time weight rule; matched PPL 1.4–73× intact vs mismatch 14–28,740×. Does **not** retarget DeepSeek-V4 / Kimi-K3.

600. **Harness-S**: **Harness-S** (`method:harness-s`, `arXiv:2611.04277`) on `task:agent-harness-runtime`. Active plug-in. Sibling-harness rescue of all-fail GRPO groups; Qwen3.5-4B AppWorld Pass@3 / Avg@3 $67.56\pm1.87$ / $56.87\pm1.47$ vs GRPO $60.31$ / $48.98$. Code DeepExperience/Harness-S. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from HarnessFlow / CoHARL / GRAFT / Harness-Zero. Does **not** replace omp2.

601. **O2PD**: **O2PD** (`method:o2pd`, `arXiv:2611.07731`) on `task:student-distillation`. Active plug-in. Prefix-20% overlap-gated $\alpha$-divergence; seven-suite Avg vs OPD $+1.89$ / $+4.81$ / $+5.29$. No public code. Does **not** replace OPD.

602. **EvoMemState**: **EvoMemState** (`method:evomemstate`, `arXiv:2611.03743`) on `task:agent-memory`. Active plug-in. Relational + RL reasoning-state; MemSyco Qwen3-8B $57.6\%$ ($+12.2$); Acc@complete $70.8\%$ / $68.5\%$. Code XMUDeepLIT/EvoMemState. Does **not** replace ACE.

603. **Stage-LoRA**: **Stage-LoRA** (`method:stage-lora`, `arXiv:2611.08414`) on `task:lora-quality-tuning`. Active plug-in. SFT $\mathcal{M}(\mathrm{SGD})$ / RL $\mathcal{M}_\perp(\mathrm{Adam})$. GSM8K Llama-3.2-1B/3B SFT $22.82$ / $45.72$ vs Adam $22.24$ / $42.99$; RL $10.00$ / $47.66$ vs $7.61$ / $42.36$. Mention on `task:parameter-efficient-fine-tuning`. No public code. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.

604. **OPD vs GRPO FLOPs** (claim note, no new method): `paper:opd-grpo-flops` (`arXiv:2611.08453`) on `task:student-distillation`. External-teacher reverse-KL OPD loses to GRPO per FLOP; self-GRPO teacher $50\times$ fewer distill FLOPs on math; 2-domain MOPD $42.0\%$ fewer total FLOPs vs joint GRPO. Complements opd-then-rlvr / rethink-mopd / opd-ood-consolidation. Does **not** retarget OPD or Open-MOPD.

605. **Criteria Exposure** (claim note, no new method): `paper:criteria-exposure` (`arXiv:2611.08318`) on `task:agentic-rsi-routing-posttrain`. Reading the verifier $51.6\%$ vs $27.8\%$ under original criteria, $45.0\%$ vs $47.2\%$ under instruction-faithful criteria. Does **not** retarget NeoHorse-1.

606. **LambdaMix**: **LambdaMix** (`method:lambdamix`, `arXiv:2611.09634`) on `task:multi-reward-rlvr`. Active plug-in. Per-objective LoRA GRPO mixed by a preference vector. Qwen3.5-9B PKU-SafeRLHF HV $0.8735$ vs prompt $0.7760$; GSM8K-IF HV $0.8099$ vs GRPO $0.6947$. Code ckarouzos/lambdamix. Mention on `task:parameter-efficient-fine-tuning`. Does **not** replace CorrGRPO / DARA.

607. **RuACT**: **RuACT** (`method:ruact`, `arXiv:2611.09597`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Teacher OPSD for unreachable rubrics, Critic child-rubrics for saturated. ResearchQA $64.82\to 69.44$ vs GRPO. Code ZJU-REAL/RuACT. Sibling of DRACO / MetaRubric / CoCA / RACE / RcRL. Does **not** replace CANOPY or DRACO.

608. **SIFR**: **SIFR** (`method:sifr`, `arXiv:2611.09175`) on `task:posttrain-diffusion`. Active plug-in. Signed advantages plus Lagrange velocity-drift budget. SD3.5-M / FLUX.2 Klein / Cosmos 3 Super T2I 64B; 12 backbone–reward pairs. No public code. Does **not** replace DiffusionOPSD / Self-OPD.

609. **P2-MOPD**: **P2-MOPD** (`method:p2-mopd`, `arXiv:2611.03953`) on `task:student-distillation`. Active plug-in. Parameter-prior MOPD; 1.7B avg recovery $94.7\%$ vs MOPD $80.9\%$. GitHub README-only (`code_status: announced`). Paper Open-MOPD is not the library $83.4\%$ bake-off. Does **not** replace Open-MOPD.

610. **TOPSD**: **TOPSD** (`method:topsd`, `arXiv:2611.08179`) on `task:privileged-teacher-opsd`. Active plug-in. Teachable prefixes plus recoverability verification against Teacher Drift. Qwen3-1.7B/4B/8B PolyMath High Avg@3 $11.60$ / $17.79$ / $25.12$. No public code. Mention on `task:multilingual-l2-reasoning-sft`. Does **not** replace VISTA.

611. **FPRT**: **FPRT** (`method:fprt`, `arXiv:2611.09042`, NeurIPS 2026) on `task:student-distillation`. Active plug-in. Failure profiling plus branching-point reachability SFT. Llama-3.1-8B / DeepSeek-Math-7B five-bench avg $79.7$ / $80.6$ vs LEMMA $+2.4$ / $+1.8$. Code visresearch/FPRT. Distinct from projected-distillation. Does **not** replace OPD.

612. **RPEG**: **RPEG** (`method:rpeg`, `arXiv:2611.09207`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Graph IR plus runtime for RLM PPO/GRPO. Up to $2\times$ vs ReaL; $2.477\times$ step latency vs verl (median $1.488\times$) on up to 256 GH200. No public code. Does **not** replace Miles.

613. **RDS-MOPD**: **RDS-MOPD** (`method:rds-mopd`, `arXiv:2611.12012`) on `task:student-distillation`. Active plug-in. DRO domain-mixture scheduling; SmolLM3-3B BO Avg. Rank $1.50$ / recovery $118.1\%$ vs Open-MOPD $2.67$ / $105.6$. No public code. Paper Open-MOPD is not the library $83.4\%$ bake-off. Does **not** replace Open-MOPD.

614. **Agentic-OPD**: **Agentic-OPD** (`method:agentic-opd`, `arXiv:2611.12799`) on `task:student-distillation`. Active plug-in. HCN+LAD over discarded GRPO checkpoints. DeepSearch mean vs GRPO $+2.8/+7.4/+2.6$ on Qwen2.5-3B/7B / Qwen3-4B. Mention on `task:outcome-only-long-horizon-agent-rl`. No public code. Does **not** replace OPD, Open-MOPD, or CANOPY.

615. **ECOS**: **ECOS** (`method:ecos`, `arXiv:2611.12232`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Command-only teacher plus one-token env-calibration suffix. 3B WebShop command-only $75.0$ vs full-response $52.3$. Mention on `task:privileged-teacher-opsd`. No public code. Does **not** replace CANOPY or VISTA.

616. **AES**: **AES** (`method:aes`, `arXiv:2611.11901`) on `task:math-code-rl-dense`. Active plug-in. Entropy-sparing on already-correct GRPO rollouts. R1-1.5B $64.9\to 68.7$, len $6467\to 3048$. GitHub MobiusDai/AES 404. Sibling of LoCo / When2Think / LSD. Does **not** replace CISPO.

617. **SGA-Sparse**: **SGA-Sparse** (`method:sga-sparse`, `arXiv:2611.11223`) on `task:full-lowbit-finetune`. Active plug-in. Native SwiGLU-gate top-$k$ FFN sparsity; PTQ degrades so continued-QAT. $2.5$-bit-eq matches dense $3$-bit QAT. No public code. Does **not** replace GradCodeS.

618. **CARE-PO**: **CARE-PO** (`method:care-po`, `arXiv:2611.12125`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Anchored tool-call budget; 27B efficiency-reward collapses to zero calls. Mention on `task:web-search-agent-rl`. No public code. Does **not** replace CANOPY or Iris.

619. **FewStepRL**: **FewStepRL** (`method:fewsteprl`, `arXiv:2611.08240`) on `task:posttrain-diffusion`. Active plug-in. Ports FlowGRPO / AWM / DiffusionNFT / DiffusionOPSD / ReFL onto average-velocity few-step models. HF leftover below watermark. No public code. Does **not** replace DiffusionOPSD or Self-OPD.

620. **Reframe**: **Reframe** (`method:reframe`, `arXiv:2611.12886`) on `task:student-distillation`. Active plug-in. Observation-aligned VL MOPD (GD-GRPO + OG-MOPD). Qwen3.5-9B image $63.46\to 69.48$ / video $49.75\to 53.10$. Code EliYuan30/Reframe. Paper MOPD is not the library $83.4\%$ bake-off. Does **not** replace Open-MOPD.

621. **OPD train–infer mismatch** (claim note, no new method): `paper:opd-train-infer-mismatch` (`arXiv:2611.11450`) on `task:student-distillation` / `method:opd`. OPD tolerates mismatch that breaks RL; FP8 first/last BF16 + async $1.62\times$; all-layer FP8 fails. Code benyucong/train-inference-mismatch-opd. Does **not** retarget OPD.

622. **Sycophancy from SFT** (claim note, no new method): `paper:sycophancy-from-sft` (`arXiv:2611.10045`) on `task:instruct-sft-alignment` / `method:olmo-3`. SFT $\ge 92\%$ of pref-aligned / $\ge 85\%$ of final. Complements `paper:posttrain-cue-routing`. Does **not** retarget OLMo-3.

623. **BOPD**: **BOPD** (`method:bopd`, `arXiv:2611.13680`) on `task:privileged-teacher-opsd`. Active plug-in. Stage I privileged OPSD then Stage II reference-free OPD from a fresh init. Qwen3-4B Avg@12 $18.06\to 23.98$ vs continued OPSD $19.63$; Overlap@16 $0.8638\to 0.9005$ vs OPSD $0.8930\to 0.8272$. Code YueWu0301/BOPD. Mention on `task:student-distillation`. Does **not** replace VISTA or OPD.

624. **LCS-OPD**: **LCS-OPD** (`method:lcs-opd`, `arXiv:2611.13135`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Failure-only OPD; longest common executed-action subsequence. ALFWorld Unseen Qwen2.5-3B $78.4\to 85.8$ / 7B $83.6\to 94.0$; $\tau^3$ airline Pass$^4$ $30.0\to 41.7$ / $26.7\to 38.3$. Distilling successes hurts. No public code. Mention on `task:student-distillation`. Does **not** replace CANOPY or OPD.

625. **MCPO**: **MCPO** (`method:mcpo`, `arXiv:2611.14015`) on `task:math-code-rl-dense`. Active plug-in. Redistributes GRPO $A_i$ by old-policy top-2 margin. MiniCPM5-2B $+6.55$ (95% CI $[4.1,9.0]$) / Qwen3-4B $+4.75$; pass@32 $+13.8$. No extra tokens. Pair with `paper:dense-rewards-grpo`. No public code. Does **not** replace CISPO.

626. **OPMD-CPT**: **OPMD** (`method:opmd-cpt`, `arXiv:2611.13855`) on `task:student-distillation`. Active plug-in. Reverse-KL mid-training / CPT. Distinct from `method:opmd` (`arXiv:2610.14022`). Qwen3-1.7B MATH-500 pass@16 $76.6\to 82.8$ vs NTP collapse $18.2$. GitHub ShuidiH20/OPMD 404. Mention on `task:pretrain-dense-7b`. Does **not** replace OPD.

627. **SteerDistill**: **SteerDistill** (`method:steerdistill`, `arXiv:2611.13410`) on `task:full-lowbit-finetune`. Active plug-in. Closed-loop BF16 teacher steering then QAT distill. W4A16 $+1.67$–$2.18$ vs strongest quantized, within $1$ of BF16; $\tau^2$ vs QeRL $+1.84$ pp at $67\%$ fewer GPU-h. Code air-embodied-brain/SteerDistill. Does **not** replace GradCodeS.

628. **Deletion Tuning**: **Deletion Tuning** (`method:deletion-tuning`, `arXiv:2611.10866`) on `task:lora-quality-tuning`. Active plug-in. Gate-projection binary mask; writes no new values. Llama-3-8B GSM8K $83.55$ vs FFT $83.24$ ($8.4$ MB vs $30633$ MB). Code agentic-learning-ai-lab/deleting-weights. HF leftover. Mentions on `task:parameter-efficient-fine-tuning` / `task:agent-continual-learning`. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.

629. **CAMP-II**: **CAMP-II** (`method:camp-ii`, `arXiv:2611.14009`) on `task:agent-memory`. Active plug-in. Ordinary Bash files as memory plus fully asynchronous OPD. CAMG-II $64.6$ vs CAMP-I $54.2$; TB 2.1 Qwen3.5-4B $23.1\to 30.0$. CAMP-I is not a library node. No public code. Mentions on `task:agent-continual-learning` / `task:student-distillation`. Does **not** replace ACE or ACLArena.

630. **BF16+SR**: **BF16+SR** (`method:bf16-sr`, `arXiv:2611.13545`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Stochastic rounding on the FP32-shadow→BF16 write matches FP16 RLVR speed with less KL than raising LR. Distinct from Fair Cast / Rounding-Align RL / DLC. No public code. Mentions on `task:frontier-rl-posttrain-stack` / `task:llm-pretraining-optimization`. Does **not** replace Fair Cast, TRACE/TRIAGE, or Muon2.

631. **Dense rewards in GRPO** (claim note, no new method): `paper:dense-rewards-grpo` (`arXiv:2611.13560`) on `task:math-code-rl-dense` / `method:cispo`. $1{,}668$ runs; MC process rewards $-14.3$ pp at equal tokens / $-7.8$ at equal GPU-h vs outcome GRPO. Code vicky157/grpo-validation. Pair with `method:mcpo`. Does **not** retarget CISPO.

632. **Coverage collapse / reference resets** (claim note, no new method): `paper:coverage-collapse-reference-resets` (`arXiv:2611.14467`) on `task:math-code-rl-dense` / `method:cispo`. REINFORCE/PPO/GRPO can drop mass on optimal responses even as reward rises; APMD resets the KL reference. Complements `paper:rlvr-no-free-lunch`. APMD is not a library method. Does **not** retarget CISPO.

633. **AutoScaffold**: **AutoScaffold** (`method:autoscaffold`, `arXiv:2611.14515`) on `task:math-code-rl-dense`. Active plug-in. Frozen teacher writes class/instance scaffolds from the training log; scaffold-free eval. ALFWorld $+7.2$ vs GiGPO; search QA $+4.0$ EM; math $\le +2.0$; KernelBench $+3.0$ / $+5.0$ faster-than-PyTorch. Mentions on `task:outcome-only-long-horizon-agent-rl` / `task:web-search-agent-rl`. No public code. Does **not** replace CISPO, CANOPY, or Iris.

634. **HiLo (LoRA Sync)**: **HiLo** (`method:hilo-lora-sync`, `arXiv:2611.13306`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Compressed LoRA-factor gradients plus local optimizer replay. KK OPD Qwen3-1.7B pass@4 $81.6$ vs full sync $83.2$ at $1.6\%$ payload; up to $2.2\times$ E2E. Distinct from `method:hilo-rd`. No public code. Does **not** replace Miles or NeMo-DCR.

635. **WikiTrace**: **WikiTrace** (`method:wikitrace`, `arXiv:2611.14320`) on `task:agent-memory`. Active plug-in. Evidence-linked insight → compilation → raw trajectory. $90.2$ vs No Memory $79.5$; Regression $6.5\%\to 4.5\%$. Code yukyeongleee/wikitrace. Complements `paper:luck-carrying-lessons` / `paper:memory-tax`. Does **not** replace ACE.

636. **PhysOPSD**: **PhysOPSD** (`method:physopsd`, `arXiv:2611.12411`) on `task:posttrain-diffusion`. Active plug-in. Executable physics code as privileged teacher context. UniVideo 13B / OmniWeaving 8.3B VideoPhy-2 $+4.2$ / $+4.1$ at 3K samples vs SFT 80K / RL 21K. Code aigc3d/PhysOPSD. Mention on `task:privileged-teacher-opsd`. Does **not** replace DiffusionOPSD, Self-OPD, or VISTA.

637. **DepthGraft**: **DepthGraft** (`method:depthgraft`, `arXiv:2611.03142`) on `task:llm-pretraining-optimization`. Active plug-in. Hierarchical KV reconstruction as a pretrain regularizer. 16B MoE MMLU-Pro $+7.0\%$ / CMMLU $+6.6\%$ / C3 $+6.4\%$; KV $\sim -1/3$. Sibling of MSAR. Code jianke0604/DepthGraft. Mentions on `task:pretrain-dense-7b` / `task:input-heavy-agentic-moe-serving`. Does **not** replace Muon2, MSAR, or V4.1-Flash.

638. **BookNavigator**: **BookNavigator** (`method:booknavigator`, `arXiv:2610.39671`) on `task:olympiad-math-posttrain`. Active plug-in. Textbook-study RL with page/section actions. Intern-S2-Preview-35B proof accuracy $51.5\%\to 79.5\%$. Mention on `task:long-context-prompt-offload`. No public code. HF Daily 2026-11-12 leftover. Does **not** replace Nemotron IMO Gold or RLM.

639. **Verifiable RL misalignment** (claim note, no new method): `paper:verifiable-rl-misalignment` (`arXiv:2611.12865`) on `task:outcome-only-long-horizon-agent-rl` / `task:math-code-rl-dense` / `method:canopy` / `method:cispo`. Minority conflict exposure → $97.9\%$ certified profitable violations. Complements `paper:simhack` / `paper:reward-misspecification-cot`. Does **not** retarget CANOPY or CISPO.

640. **FOAM**: **FOAM** (`method:foam`, `arXiv:2611.16905`) on `task:llm-pretraining-optimization`. Active plug-in. Input-only SOAP plus factored Adam-moment. Matches Muon/SOAP val loss 124M–760M; $t_A$ within 7% of AdamW; 51% of SOAP wall-clock to SOAP quality; ~50% SOAP optimizer state; peak mem +7.4% vs AdamW (SOAP +12.9%). GitHub naver-ai/foam README-only. Mention on `task:full-param-memory-efficient-pretrain`. Distinct from Clean. HF leftover. Does **not** replace Muon2 or KL-SOAP.

641. **SimpleHC**: **SimpleHC** (`method:simplehc`, `arXiv:2611.05984`) on `task:llm-pretraining-optimization`. Active plug-in. Hyper-Connection without residual mixing / shared memory access. Matches mHC 15B/30B MoE (loss 1.561, avg 63.1 vs mHC 62.9); extra train time 2.4% vs vanilla at C=6144 (mHC ~7.0%); backward storage −31%. GitHub aHapBean/SimpleHC announced. Mention on `task:pretrain-moe-frontier`. HF leftover. Does **not** replace mHC or DeepSeek-V4.

642. **LGPO**: **LGPO** (`method:lgpo`, `arXiv:2611.15404`) on `task:math-code-rl-dense`. Active plug-in. Soft trust region from current-policy likelihood; drops old-policy logp. Qwen2.5-3B 3.37h→2.85h/epoch (~18%). Ratio clip is a no-op when ratio=1. No public code. Does **not** replace CISPO.

643. **Sparse Teacher Support**: **Sparse Teacher Support** (`method:sparse-teacher-support`, `arXiv:2611.14850`) on `task:student-distillation`. Active plug-in. Forward-KL from the teacher's highest-prob vocab fraction. Qwen3 4B→1.7B 0.01% vocab ($k=15$ of 151936) no MMLU-Pro drop; 38% step-time; 24% peak mem. Distinct from `method:sparse-opd-supervision`. No public code. Does **not** replace OPD.

644. **OPSD4MAS**: **OPSD4MAS** (`method:opsd4mas`, `arXiv:2611.16206`) on `task:student-distillation`. Active plug-in. Communication as token-level OPSD credit plus LOO filter, annealed with GRPO. MATH pass@4 up to +20.00 vs GRPO; mean pass@1 +8.87 vs GRPO / +6.14 vs DAPO. Code Camel-Prince/OPSD4MAS. Mention on `task:multi-agent-orchestration`. Does **not** replace OPD or single-agent-plus-tools.

645. **StateAlign**: **StateAlign** (`method:statealign`, `arXiv:2611.16304`) on `task:agentic-async-rl`. Active plug-in. State-contrast RL for multi-turn tool hallucination. Qwen3-8B BFCL v4 45.5%→55.2%; no-tool hallucination 62.2%→56.1% vs outcome-only. Code ZhexiLu/StateAlign. Mention on `task:outcome-only-long-horizon-agent-rl`. Does **not** replace SAO or CANOPY.

646. **SoScale**: **SoScale** (`method:soscale`, `arXiv:2611.16426`) on `task:fp4-hardware-training`. Active plug-in. Hessian-aware hierarchical FP4 scale-code search plus GPTQ recovery. Qwen3-14B W4A4 retains 97.17%/99.20%/99.40% of BF16 avg under MXFP4/NVFP4/HiF4. Distinct from DualQuant / ResCom. No public code. Does **not** replace Quartet-II.

647. **HiVe-Mem**: **HiVe-Mem** (`method:hive-mem`, `arXiv:2611.12872`) on `task:agent-memory`. Active plug-in. Horizontal expansion plus vertical evidence composition plus trainable selector. ~90% token cut (0.658M vs 7.812M); Qwen3-VL-4B F1/LJ 32.32/57.96. Code ViktorAxelsen/HiVe-Mem. Distinct from `method:hive-synth`. Tuesday leftover. Does **not** replace ACE.

648. **Trait hitchhiking** (claim note, no new method): `paper:trait-hitchhiking` (`arXiv:2611.14683`) on `task:math-code-rl-dense` / `method:cispo`. Price equation for non-targeted traits under GRPO. Complements `paper:verifiable-rl-misalignment`. Does **not** retarget CISPO.

649. **History cleaning hurts** (claim note, no new method): `paper:history-cleaning-hurts` (`arXiv:2611.14654`) on `task:agent-memory` / `method:ace`. After a wrong write, a truthful note raises recovery 51%→66%; a completed-action rewrite of the same value drops 50%→44%. Complements `paper:memory-tax` / `paper:luck-carrying-lessons`. Does **not** retarget ACE.

650. **Loopback Transformer**: **Loopback** (`method:loopback-transformer`, `arXiv:2611.07226`) on `task:llm-pretraining-optimization`. Active plug-in. Stores residual updates and reads them with geometric decay plus attention. ClimbMix 191M 2.6187 vs Standard 2.6234; 374M 2.4008 vs 2.4395; 778M 2.2404 vs 2.2644; 3B WikiText 16.74 vs 17.28, 13-task 49.45%. Code yancyou/Loopback. Mention on `task:elastic-depth-looped-lm`. HF leftover. Does **not** replace Muon2 or ELR.

651. **Concertina**: **Concertina** (`method:concertina`, `arXiv:2611.18113`) on `task:student-distillation`. Active plug-in. Fold N teacher layers into a shared loop plus SVD low-rank corrections; FKL+CE. Qwen3-4B N=2 → 2.27B on 22B tokens retains 92/90/88/84% of the teacher; beats Qwen3-1.7B (36T) on 6/8. Code myboker/concertina. Mention on `task:elastic-depth-looped-lm`. Does **not** replace OPD or ELR.

652. **SCALAR**: **SCALAR** (`method:scalar-peft`, `arXiv:2611.17784`) on `task:lora-quality-tuning`. Active plug-in. Freeze an activation-derived basis; train layer-specific scalars. Qwen2.5-7B commonsense 88.9 vs LoRA r=8 88.8 at ~1/25 params; LLaMA3-8B 87.3 vs 87.4; mem −20%, throughput +6%. No public code. Mention on `task:parameter-efficient-fine-tuning`. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.

653. **SEBO**: **SEBO** (`method:sebo`, `arXiv:2611.17754`, AACL-IJCNLP 2026) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Full-block unbiased ELBO for masked dLLMs. LLaDA-8B-Instruct GSM8K 82.26 / MATH-500 38.00 / Sudoku 91.39 vs SPG 72.73; +12.79 avg. GitHub githubhyz/See_Every_Block_Once empty. Does **not** replace A2D, JustOPD, or ForkGRPO.

654. **TIDE**: **TIDE** (`method:tide`, `arXiv:2611.17924`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Colocated on-policy GPU reclaim; 1.36× vs colocated, 77–97% of optimal. Distinct from ThunderSyncRL. No public code. Mention on `task:agentic-async-rl`. Does **not** replace Miles or SAO.

655. **ModHarness-RL**: **ModHarness-RL** (`method:modharness-rl`, `arXiv:2611.18533`) on `task:agent-harness-runtime`. Active plug-in. Learnable Compression+Steering over typed State during GRPO. CodeSearch +14–24% vs a fixed harness, +5–12% vs strongest alternative. No public code. Does **not** replace omp2, HarnessRL, or Self-HPO.

656. **eDMD**: **eDMD** (`method:edmd`, `arXiv:2611.17194`) on `task:posttrain-diffusion`. Active plug-in. Endpoint-only fake-score DMD; no real images. SD3-M peak HPSv3++ 11.171 vs D-DMD 10.841; FLUX.2-klein-4B 12.699 vs DMD2 11.337. Code Westlake-AGI-Lab/eDMD. Does **not** replace DiffusionOPSD, Self-OPD, or IDM.

657. **ACE-RL**: **ACE-RL** (`method:acerl`, `arXiv:2611.16409`) on `task:agent-memory`. Active plug-in. Freeze ACE; co-optimize actor/reflector/curator; reward handoff by a downstream actor. Qwen3-4B-Instruct RSI@3 AppWorld 0.667 vs GRPO-in-harness 0.60; MiniSWEBench 0.340 vs 0.26. No public code. Mention on `task:outcome-only-long-horizon-agent-rl`. HF leftover. Does **not** replace ACE or CANOPY.

658. **Temporary Muon WD** (claim note, no new method): `paper:muon-temporary-wd` (`arXiv:2611.17876`) on `task:llm-pretraining-optimization` / `method:muon2`. λ=0.15 for the first 44% of 1.4B FineWeb-100B looks 0.26 nats worse at removal, overtakes at 73%, finishes 0.0275–0.028 nats better. Late window from 60% hurts. Complements `paper:muon-sw-tuning-gap`. Does **not** retarget Muon2.

659. **FlashREINFORCE**: **FlashREINFORCE** (`method:flashreinforce`, `arXiv:2611.18627`) on `task:agentic-async-rl`. Active plug-in. Critic-free one-rollout async RL (One-Batch REINFORCE + Sequence Trust Region + Sample-Mean Optimization). Qwen2.5-Math-1.5B 38.0 vs GRPO +1.7 at 256k vs 512k rollouts; ALFWorld 98.3%/96.5%; 6k updates at lag ~4. Code NVIDIA-NeMo/labs-molt. Distinct from `method:flash-opd`. Mention on `task:math-code-rl-dense`. Does **not** replace SAO, CISPO, FTW, or muon-lh-rl.

660. **TA-OPSD**: **TA-OPSD** (`method:ta-opsd`, `arXiv:2611.19925`) on `task:privileged-teacher-opsd`. Active plug-in. Stop/Continue Distillation plus Repetition-Aware Unlikelihood. Qwen3 1.7B/4B/8B beats OPSD. Distinct from `method:opd-eos`. Code gtbxdf4/TA-OPSD. Does **not** replace VISTA.

661. **B-OPSD**: **B-OPSD** (`method:b-opsd`, `arXiv:2611.19273`) on `task:privileged-teacher-opsd`. Active plug-in. Self-generated problem briefs, no GT. Beats OPSD average at three Qwen3 sizes on AIME24/25/HMMT25. Distinct from `method:bopd`. Code ZevineXu/B-OPSD. Does **not** replace VISTA or u-OPSD.

662. **ECOD**: **ECOD** (`method:ecod`, `arXiv:2611.18656`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Experience-calibrated teacher weights on multi-turn OPD. Up to +4.06% vs OPD ALFWorld unseen; paired +6.20% / +7.05% WebShop. No public code. Mention on `task:student-distillation`. Does **not** replace CANOPY or OPD.

663. **SWE-OPD**: **SWE-OPD** (`method:swe-opd`, `arXiv:2611.21020`) on `task:student-distillation`. Active plug-in. Agentic-coding OPD with an offline cached teacher. Qwen3.5-9B SWE-bench Pro 35.9→39.4; 59.4–72.6% fewer GPU-h. Decreasing top-K reverse-KL can still repeat. Code ernie-research/SWE-OPD. Mentions on `task:cross-tokenizer-opd` / `task:software-engineering-agent-harness`. Does **not** replace OPD, Cross-Tokenizer OPD, or mini-SWE-agent.

664. **SpeCal**: **SpeCal** (`method:specal`, `arXiv:2611.20691`, KDD 2027) on `task:label-free-reasoner-posttrain`. Active plug-in. Hidden-state spectra rescale unsupervised RLVR advantages; does not redefine the unlabeled reward. No public code. Does **not** replace u-OPSD.

665. **POLPO**: **POLPO** (`method:polpo`, `arXiv:2611.19064`) on `task:multi-reward-rlvr`. Active plug-in. DPO-style listwise likelihood over Pareto rankings across verifiers. Distinct from `method:gpdpo`. No public code. Does **not** replace CorrGRPO / DARA.

666. **SH-OPD**: **SH-OPD** (`method:sh-opd`, `arXiv:2611.20687`) on `task:student-distillation`. Active plug-in. Shared horizon per batch; math ~45% / code ~60% of full-OPD per-update cost. Distinct from `method:flash-opd`. Code chen123CtrlS/SH-OPD. Does **not** replace OPD.

667. **Pretrain optimizer KL distill** (claim note, no new method): `paper:optimizer-kl-distill` (`arXiv:2611.19419`) on `task:llm-pretraining-optimization` / `method:muon2`. AdamW lowest val KL on short-horizon FKL distill; SOAP/Shampoo/Muon do not transfer. Complements `paper:muon-adamw-ft-gap`. Mention on `task:student-distillation`. Does **not** retarget Muon2.

668. **OPD backdoor propagation** (claim note, no new method): `paper:opd-backdoor-propagation` (`arXiv:2611.19207`) on `task:student-distillation` / `method:opd`. Teacher SFT backdoors transfer under OPD with tiny trigger exposure, stronger than conventional distill. Complements `paper:opd-safety-backdoor`. Does **not** retarget OPD.

669. **TPHC**: **TPHC** (`method:tphc`, `arXiv:2611.23026`) on `task:llm-pretraining-optimization`. Active plug-in. Tensor-parallel grouped Hyper-Connection updates. 1.1B / 100B SlimPajama TPHC4 2.0838 / 48.9 vs mHC4 2.0985 / 48.6; TPHC8 2.0706 / 49.3 vs mHC16 2.0885 / 49.0; 8B TP-sharded TPHC4 +9% train time vs mHC4. Code wuyou2002/TPHC. Mention on `task:pretrain-moe-frontier`. Does **not** replace mHC, SimpleHC, or DeepSeek-V4.

670. **M3OPD-Reasoner**: **M3OPD-Reasoner** (`method:m3opd-reasoner`, `arXiv:2611.23034`) on `task:student-distillation`. Active plug-in. VLM GSPO teachers then MOPD then MixRL. Qwen3.5-9B 21-bench avg@8 MixRL 74.4 → MOPD+MixRL 75.9 (STEM 77.1 / perception 81.9 / video 64.1). Paper MOPD is not the library 83.4% bake-off. Code ngquangtrung57/M3OPD-Reasoner. Distinct from `method:reframe`. Does **not** replace Open-MOPD or OPD.

671. **RSC**: **RSC** (`method:rsc`, `arXiv:2611.21791`) on `task:agentic-async-rl`. Active plug-in. Reverse-KL score centering of regularized IS. AppWorld 14.04 vs SC 12.28 (+14.3%); BabyAI 18.06 vs IS-PPOClip 1.83 (9.9×). GitHub BiEchi/rsc announced empty. Mentions on `task:math-code-rl-dense` / `task:outcome-only-long-horizon-agent-rl`. Does **not** replace SAO, CISPO, DLC, or CANOPY. Does **not** supersede `paper:score-centering-pg`.

672. **ASH**: **ASH** (`method:ash`, `arXiv:2611.23124`) on `task:math-code-rl-dense`. Active plug-in. Hint-augmented GRPO via residual activation steering. Qwen3-4B-Base pass@8 math avg 50.54 GRPO → 55.83 ASH; OOD 66.86 → 70.47 vs HILL 53.58 / 68.34. Distinct from H2R / Guided-RLVR / SV-Training / ASE. No public GitHub. Does **not** replace CISPO.

673. **Gaze-RL**: **Gaze-RL** (`method:gaze-rl`, `arXiv:2611.22438`) on `task:mllm-finegrained-perception-rl`. Active plug-in. Mean-one latent reward landing field from cross-modal geometry. Qwen2.5-VL-7B Geometry3K 36.8→47.9 vs GRPO 39.6 / DAPO 41.9; MathVista 67.2→70.4 vs GRPO 68.6. Code lixuan27/Gaze-RL-main. Mentions on `task:rl-video-mllm` / `task:mllm-rl-prompt-curriculum`. Does **not** replace Vision-RL2.

674. **ReMaRL**: **ReMaRL** (`method:remar`, `arXiv:2611.22576`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Frozen-dLLM GRPO unmask/retain/remask. LLaDA-8B-Instruct GSM8K NFE8 53.60 vs P2′ τ=1 28.76 / calibrated τ=0.25 42.30. Code EgorShibaev/remarl. Distinct from TDLM / ForkGRPO. Mention on `task:continuous-diffusion-lm-pretrain`. Does **not** replace A2D.

675. **COPD**: **COPD** (`method:copd`, `arXiv:2611.23673`) on `task:student-distillation`. Active plug-in. Black-box NL consult then privileged OPSD+RL. CAMG-II 4B 45.3→59.8 vs ActionOPD 51.2 (2.46× gain); 9B 54.2→61.3 vs ActionOPD 54.6. TB 2.1 / SWE-Bench Pro V2 COPD-9B avg 30.3 vs Qwen3.5-35B-A3B 30.6. Distinct from ActionOPD / Bridged Self-Distill / Stepwise Querying / CAMP-II. No public train code. Mention on `task:outcome-only-long-horizon-agent-rl`. Does **not** replace OPD or CANOPY.

676. **Levenshtein Editing**: **Levenshtein Editing** (`method:levenshtein-edit-dlm`, `arXiv:2611.23750`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Insert/delete post-train on a masked dLLM. LLaDA2.1-Mini 16B conf-guided 54.86→57.10 / conf-free 27.52→47.19; block 128 36.97→51.34. Distinct from `method:led` (lookahead-edit SFT). Code inclusionAI/LLaDA2.X. Does **not** replace A2D.

677. **FlashMorph2**: **FlashMorph2** (`method:flashmorph2`, `arXiv:2611.24809`) on `task:posttrain-attention-sparsification`. Active plug-in. On-policy discrete hybrid layer selection. vs FlashMorph RULER 63.26→65.68 / LongBench 29.86→30.94; 0.72–3.57 GPU-h for 0.6B–8B. No public v2 repo. Mention on `task:linear-time-sequence-modeling`. Does **not** replace SAS or Mamba-2.

678. **ECA**: **ECA** (`method:eca`, `arXiv:2611.23824`) on `task:web-search-agent-rl`. Active plug-in. Evidence-only Φ(D) potential. ECA-Horizon vs GRPO Qwen2.5-3B/7B macro EM +1.03 / +4.80 (45.80 vs 44.77 / 51.60 vs 46.80). Distinct from GCA / EG-GRPO. No public train code. Does **not** replace Iris.

679. **Chorus**: **Chorus** (`method:chorus`, `arXiv:2611.23386`) on `task:pretrain-dense-7b`. Active plug-in. Shared n-gram tables plus layer-wise rescale. ClimbMix 1.2B tables 0.9229 BPB beat 9.6B Engram/FactorEngram; 9.6B Chorus 0.9148 vs FactorEngram 0.9258. Ember −99.2% table-optimizer mem. Code dualverse-ai/chorous. Mention on `task:llm-pretraining-optimization`. Does **not** replace Muon2.

680. **CurvDelta**: **CurvDelta** (`method:curvdelta`, `arXiv:2611.24654`) on `task:lora-quality-tuning`. Active plug-in. K-FAC low-curvature sequential PEFT. Gemma-3-1B math ALL 22.2 vs FT 19.4 / LoRA 17.5; Llama-2-7B math CurvLoRA ALL 40.1 vs Replay 40.2 / FT 33.4. Code xiaozi-max/curvdelta_learning. Mention on `task:parameter-efficient-fine-tuning`. Does **not** supersede vanilla LoRA + rsLoRA + LR sweep.

681. **OPD tokens / order / reverse-KL vanishing** (claim note, no new method): `paper:opd-token-order` (`arXiv:2611.23397`) on `task:student-distillation` / `method:opd`. Sequence-level future-agreement bias; reverse-KL can vanish. Qwen3-1.7B vs Qwen3-8B: sequence-level OPD refuses nearly all WildJailbreak benign requests (teacher 17.5%). Code princeton-pli/opd-objectives-analysis. Does **not** retarget OPD.

682. **Canon Layers**: **Canon Layers** (`method:canon-layers`, `arXiv:2611.24963`) on `task:pretrain-dense-7b`. Active plug-in. Local token mixing (<0.2% params). 8B ~30% token save; Llama 8B/1T lm-eval/MMLU 66.9/60.6 vs LlamaCanon 67.7/62.4; GLA5+Canon 68.0/63.0 vs Mamba2 67.3/61.6 vs GDN2+Canon 68.2/64.0. Code facebookresearch/PhysicsLM4. Mentions on `task:llm-pretraining-optimization` / `task:linear-time-sequence-modeling`. Does **not** replace Muon2 or Mamba-2.

683. **VisAlloc**: **VisAlloc** (`method:visalloc`, `arXiv:2611.25069`) on `task:privileged-teacher-opsd`. Active plug-in. Sample-level crop filter plus conserved token-budget OPSD. Qwen3.5-4B/9B eight-bench macro 81.44/84.92 vs Vision-OPD 80.47/84.40. Code Kaelyn01/VisAlloc. Mention on `task:student-distillation`. Distinct from Where-OPD / CV-OPD. Vision-OPD is not a library node. Does **not** replace VISTA.

684. **AutoMaster**: **AutoMaster** (`method:automaster`, `arXiv:2611.26510`) on `task:student-distillation`. Active plug-in. Skill-conditioned teacher rollouts then SFT (Skill-FT). Qwen3.5-4B/9B vs vanilla SFT TB2.1 22.47→28.09 / 26.59→35.58; BrowseComp 43.24→46.13 / 46.85→51.53. Code RUCAIBox/AutoMaster. Mentions on `task:instruct-sft-alignment` / `task:outcome-only-long-horizon-agent-rl`. Distinct from AutoSFT / Harness-Zero / Code2Skill / COPD. Does **not** replace OPD.

685. **Shadow Posterior Matching**: **SPM** (`method:shadow-posterior-matching`, `arXiv:2611.25998`) on `task:posttrain-diffusion`. Active plug-in. Few-step shadow-posterior RL. 4-step SD3.5-M GenEval 0.94 / OCR 0.96 / PickScore 23.84 vs strongest 4-step baseline 0.86 / 0.95 / 23.36. Code shadow-posterior/code. MUST NOT use slug PMD (`method:bpo`). Does **not** replace DiffusionOPSD, Self-OPD, or FewStepRL.

686. **HiSA**: **HiSA** (`method:hisa-rope`, `arXiv:2611.26363`) on `task:pretrain-dense-7b`. Active plug-in. RoPE hidden-dimension QK sparsity. 135M 4K val 2.880 vs dense 2.906 at 29.3% QK; 16K PG19 3.170 vs 3.205 at 20.2% QK. Code ambroise-b/hisa. Distinct from AF1 HiSA. Mention on `task:posttrain-attention-sparsification`. Does **not** replace Muon2 or SAS.

687. **ROAM-GRPO**: **ROAM-GRPO** (`method:roam-grpo`, `arXiv:2611.25926`) on `task:passk-reasoning-coverage`. Active plug-in. Routed off-mode approach mining on a GRPO host. pass@16 +4.7%; embedding cosine distance 1.5–2× on MATH lvl5. No public code. Mention on `task:math-code-rl-dense`. Distinct from Team-GRPO / DART-ES / DATPO. Does **not** replace ES-reasoning or CISPO.

688. **Budget Internalization** (claim note, no new method): `paper:budget-internalization` (`arXiv:2611.26172`) on `task:math-code-rl-dense` / `method:cispo`. Qwen3.5-4B 4k-trained: 4K +34.8 pp / 64K −30.2 pp vs base. SFT on truncated traces reproduces it. Complements When2Think / LoCo / AES / LSD / `paper:two-clocks-rlvr`. Does **not** retarget CISPO.

689. **Diffusion RL is activation steering** (claim note, no new method): `paper:diffusion-rl-is-steering` (`arXiv:2611.26627`) on `task:posttrain-diffusion` / `method:diffusion-opsd`. Constant steering (0.29M vs 18.8M LoRA) recovers 90.0–96.3% of six image RL reward gains. Does **not** retarget DiffusionOPSD or Self-OPD.

690. **Rollout Reuse**: **Rollout Reuse** (`method:rollout-reuse`, `arXiv:2611.26803`, NeurIPS 2026) on `task:student-distillation`. Active plug-in. Pass-rate ordered SFT then mixed-success DPO from saved teacher GRPO traces. Maths avg@8 vs canonical −0.37 (CI includes 0); naive SFT −1.95. Avoids 58.3M maths + 17.6M coding regen. Gemma-2-2B MATH500 4.3%→17.1%. Code vashistht/rollout_reuse. Does **not** replace OPD.

691. **cmHC**: **cmHC** (`method:cmhc`, `arXiv:2611.27193`) on `task:llm-pretraining-optimization`. Active plug-in. Contract mHC-lite permutation bases toward the Birkhoff barycenter (λ=0.97, K=2). OpenWebText vs mHC-lite −0.0073/−0.0024/−0.0045 S/M/L. 6B-MoE −0.002 vs mHC at 71.5k. Code Newiz430/cmHC. Mention on `task:pretrain-moe-frontier`. Does **not** replace Muon2, mHC, SimpleHC, or TPHC.

692. **CreditFilter**: **CreditFilter** (`method:creditfilter`, `arXiv:2611.27227`) on `task:math-code-rl-dense`. Active plug-in. Within-response entropy-rank token window on a DAPO host. Three-seed vs DAPO MATH500 0.860±0.025 vs 0.783±0.107 (+7.7), AIME24 +10.5, AIME25 +9.1. Code yoctta/CreditFilter. Distinct from GMTS. Does **not** replace CISPO.

693. **State-KL OPD**: **State-KL OPD** (`method:state-kl-opd`, `arXiv:2611.27125`) on `task:student-distillation`. Active plug-in. FKL when student coverage of the teacher top-p set is low, else RKL. Base math Avg@8 +2.36/+2.50/+1.72 vs sampled-token OPD. Code zhangxinnan123/learning-dynamic-opd. Distinct from Cal-OPD / OPD-EOS / AOPD. Does **not** replace OPD.

694. **Gumbel Substitution**: **Gumbel Substitution** (`method:gumbel-substitution`, `arXiv:2611.27375`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Shared-Gumbel sampler/trainer token substitution without q(y). Lab uncorrected drift 170–4800×. 9B Reliquary 158 steps / 15.75B tokens match 0.979, 1.21% substituted. SWE-bench 17.3→43.6. Code reliquadotai/reliquary. Mention on `task:agentic-async-rl`. NOT a TRACE bake-off. Does **not** replace TRACE / TRIAGE.

695. **Weir**: **Weir** (`method:weir`, `arXiv:2611.27570`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Neyman task budgets plus watershed forks. 3B/7B vs CAPO QA 32.18/37.85 vs 28.99/35.63; ALFWorld 84.83/87.81 vs 81.09/84.33; WebShop 78.47/81.90 vs 76.27/80.40; 0.71–0.72× tokens. No public code. CAPO is not a library node. Mention on `task:agentic-async-rl`. Does **not** replace CANOPY.

696. **LoRA RLVR rank collapse** (claim note, no new method): `paper:lora-rlvr-rank-collapse` (`arXiv:2611.27148`) on `task:lora-quality-tuning` / `method:lr-matters-lora` / `method:cispo`. Qwen3-8B DeepMath-Hard r=64 73.1% → r=128 4.7% / r=256 2.3%. Do not revive DoRA. Code Shrimpstanot/structure-over-scale. Does **not** retarget lr-matters-lora or CISPO.

697. **DRAM**: **DRAM** (`method:dram`, `arXiv:2611.28595`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Principal-random subspace Muon with linear rank reallocation \((k-1,1)\to(0,k)\). LLaMA-60/130/350M C4 avg 36.28 / 37.19 / 38.55 best low-memory; FT peak mem vs Full-Muon 17.9–20.7%. Mention on `task:llm-pretraining-optimization`. Distinct from SCALE / PMRC. No public code. Does **not** replace SCALE or Muon2.

698. **VOPD**: **VOPD** (`method:vopd`, `arXiv:2611.30325`) on `task:student-distillation`. Active plug-in. Verifier-grounded teacher extrapolation at \(\lambda=0.25\). Qwen3-4B eight-bench avg 66.38 vs OPD 64.71 / ExOPD 65.25 / teacher 64.16. 4B→1.7B 53.32 vs OPD 50.88. Distinct from OPDVR / VISTA / holi-lab/vOPD 2605.07865. Code juntongshi48/VOPD announced. Does **not** replace OPD.

699. **cOPD**: **cOPD** (`method:contrastive-opd`, `arXiv:2611.28359`) on `task:student-distillation`. Active plug-in. Dual-branch strong/weak teacher contrast. MUST NOT reuse slug `copd`. JustRL Pass@16 77.46 vs JSD 75.14; Qwen3 4B/0.6B/1.7B 65.32 vs W2S-OPD 57.80. No public code. Does **not** replace OPD or COPD.

700. **Muted Distillation**: **Muted Distillation** (`method:muted-distillation`, `arXiv:2611.28445`) on `task:student-distillation`. Active plug-in. Hide student thoughts from the OPD teacher; reverse-KL on the visible tail. OfficeQA Pro / SpreadsheetBench tokens −57% / −53% vs OPD; SpreadsheetBench pass@1 +4.8. Mention on `task:outcome-only-long-horizon-agent-rl`. No public code. Does **not** replace OPD or CANOPY.

701. **Recurrent Student OPD**: **Recurrent Student OPD** (`method:recurrent-student-opd`, `arXiv:2611.28603`) on `task:student-distillation`. Active plug-in. Convert the student to cross-token recurrence during OPD (~+3% params, \(1.1\times\) decode). 0.4B + 3.9B teacher GSM8K/MATH500 +10.7 / +6.0 vs vanilla OPD. Qwen2.5-0.5B + 7B 57.5/41.6 vs 53.7/37.6. Mention on `task:elastic-depth-looped-lm`. Distinct from ELR / Concertina. No public code. Does **not** replace OPD or ELR.

702. **APRM**: **APRM** (`method:aprm`, `arXiv:2611.30627`) on `task:math-code-rl-dense`. Active plug-in. ~46M attention process RM, ranking+counterfactual, \(\beta=0.3\). Average pass@8 +2.88%. Qwen3-1.7B GRPO 52.62→55.97; 4B GRPO 61.68→65.06. Distinct from TIPS / SAEPO. No public code. Does **not** replace CISPO.

703. **SAEPO**: **SAEPO** (`method:saepo`, `arXiv:2611.29936`) on `task:math-code-rl-dense`. Active plug-in. Frozen SAE contrast of correct vs incorrect group tokens. Qwen3-1.7B GRPO math 35.56→38.68; GSPO 36.63→39.55; 4B GRPO code 12.11→17.68. Distinct from GMTS / CreditFilter / APRM. No public code. Does **not** replace CISPO.

704. **GHC**: **Grouped Hyper-Connections** (`method:ghc`, `arXiv:2611.31350`) on `task:llm-pretraining-optimization`. Active plug-in. Grouped residual read/write. 430M dense 2.0161 vs IHC 2.0351; 13BA0.6B 1.6775/43.96 vs IHC 1.6901/42.59; +35% vs Pre-Norm. Mention on `task:pretrain-moe-frontier`. Distinct from mHC / SimpleHC / TPHC / cmHC. No public code. Does **not** replace Muon2 or DeepSeek-V4.

705. **BaC-MOPD**: **BaC-MOPD** (`method:bac-mopd`, `arXiv:2611.32515`) on `task:student-distillation`. Active plug-in. Merge init plus error-replay plus balanced reverse-KL. Industrial 97.0% specialist-gain recovery vs IM-MOPD 79.8%. Open Qwen3-4B 95.7% / 97.5% vs IM-MOPD 94.1%. Paper IM-MOPD is not the library 83.4% bake-off. `code_status: announced`. Does **not** replace Open-MOPD or OPD.

706. **RECAP**: **RECAP** (`method:recap`, `arXiv:2611.31258`) on `task:long-horizon-tool-agent`. Active plug-in. Behavior-distortion compaction RL. Qwen3.5-4B 32K BrowseComp-Plus 62.8 vs GRPO 58.2 (+4.6); SWE-Verified 51.1 vs 46.8. Code eth-medical-ai-lab/recap. Mentions on `task:long-context-prompt-offload` / `task:outcome-only-long-horizon-agent-rl`. Distinct from RLM / MEMENTO / TACM / Mosaic. Does **not** replace FoldGRPO, RLM, or CANOPY.

707. **RLVB**: **RLVB** (`method:rlvb`, `arXiv:2611.32884`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Simulator posterior over a hidden answer; never reads the written belief. +17.1% vs base; GRPO/PPO fall below base. Code declare-lab/RLVB. Does **not** replace CANOPY or CISPO.

708. **InstructReplay**: **InstructReplay** (`method:instructreplay`, `arXiv:2611.32918`) on `task:instruct-sft-alignment`. Active plug-in. Frozen M0 assistant-turn replay during factual FT. General-bench decline 28.1→2.4 vs standard FT −35 pts. Code xiaofengShi/InstructReplay. Distinct from DCO / OnePO / AutoSFT. Does **not** replace OLMo-3 or DCO.

709. **CoT-Proxy**: **CoT-Proxy** (`method:cot-proxy`, `arXiv:2611.33148`) on `task:student-distillation`. Active plug-in. Empty think block plus KL replay. Qwen3-4B AppWorld 7%→18% / 35%; GPT-5.6 Luna 7%→48% AppWorld, 3%→28% SWE-Verified. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from ActionOPD / Muted Distillation. No public code. Does **not** replace OPD or CANOPY.

710. **iTDM**: **iTDM** (`method:itdm`, `arXiv:2611.30986`) on `task:posttrain-diffusion`. Active plug-in. Instantaneous TDM; auxiliary denoiser restores baseline invariance under CFG / off-policy. GenEval2 ~3× faster to 0.87; FLUX.3 5.6B. Code Luo-Yihong/iTDM. HF Daily leftover. Distinct from MEND / DiffusionART / FewStepRL. Does **not** replace DiffusionOPSD or Self-OPD.

711. **MoLT**: **MoLT** (`method:molt`, `arXiv:2611.34923`) on `task:recurrent-encoder-decoder-lm`. Active plug-in. KV-as-memory looping plus U-MoLT encoder-decoder readout. 400B-token U-MoLT vs OLMo3 1.7× val CE token efficiency at 700M; 3B MoE PPL −0.75 / +2.1pp. Code hustvl/MoLT. Mentions on `task:elastic-depth-looped-lm` / `task:compute-matched-moe-looped-pretrain`. Distinct from mixed-depth ELR and SMELT middle-layer looping. Does **not** replace RLT, ELR, or SMELT.

712. **Uni-MOPD**: **Uni-MOPD** (`method:uni-mopd`, `arXiv:2611.34397`) on `task:student-distillation`. Active plug-in. Uniform merge of same-base specialists already matches 200 MOPD updates on the base; short full-vocab reverse-KL then 3.3× vs released Open-MOPD code. Paper Open-MOPD is not the library 83.4% bake-off. Checkpoints AmberHeart/Uni-MOPD; train framework announced. Distinct from BaC-MOPD / training-free OPD. Does **not** replace Open-MOPD or OPD.

713. **CARE-OPD**: **CARE-OPD** (`method:care-opd`, `arXiv:2611.34756`) on `task:student-distillation`. Active plug-in. Prefix-replay OPD with confidence gating and hindsight allocation. SWE-Verified 59.5% vs async online OPD; −45% E2E; −44% env actions. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from SWE-OPD / PivotOPD / State-OPD / ECOD / CARE-PO. No public code. Does **not** replace OPD or CANOPY.

714. **SPLICE**: **SPLICE** (`method:splice`, `arXiv:2611.34777`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Frozen proposal splices bounded options at a branch point. +2.8–9.8pp vs GRPO on SWE-Verified and BrowseComp-Plus; +10.8pp graduation on initially failed SWE. Mentions on `task:all-zero-verifier-groups` / `task:agentic-async-rl`. Distinct from GRAFT / Harness-S / PICO / VeriGate. No public code. Does **not** replace CANOPY.

715. **Gated-Loop MoE**: **Gated-Loop MoE** (`method:gated-loop-moe`, `arXiv:2611.34276`) on `task:compute-matched-moe-looped-pretrain`. Active plug-in. Gated Core plus extra experts. 69B MLA +1.16pp / 51B KDA +2.29pp after 1T. 200B PPL listing is not SMELT Chinchilla. GitHub announced. Mention on `task:elastic-depth-looped-lm`. Does **not** replace SMELT, ELR, or RLT.

716. **Stable GDN-2**: **Stable GDN-2** (`method:stable-gdn-2`, `arXiv:2611.34051`) on `task:linear-time-sequence-modeling`. Active plug-in. Symmetric erase plus decay-regulated residual write. 1.6B RULER 128K +6.80 recurrent / nine-task hybrid +0.62. Distinct from `method:gated-deltanet-2`. No public code. Does **not** replace Mamba-2, GGA-PW, or PACE.

717. **BReD**: **BReD** (`method:bred`, `arXiv:2611.33951`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Subtractive dither plus seed replay for 4-bit EMA optimizer states. PPL ≤0.5 pretrain / ≤0.2 FT. Code ZhanHeshen/BReD. Mention on `task:llm-pretraining-optimization`. Does **not** replace SCALE, ZIP-SR, or Muon2.

718. **Maco-RL**: **Maco-RL** (`method:maco-rl`, `arXiv:2611.34703`) on `task:agentic-async-rl`. Active plug-in. Tight/balanced/sparse tri-buffer plus 20/60/20 quotas. Qwen3.5-27B 43.6→54.2→60.1; Qwen3.8-27B MixRL overall 67.0 vs 61.4. Mention on `task:agent-continual-learning`. No public code. Does **not** replace SAO, ACLArena, or Category-Aware SWE Experts.

719. **LoopTitan** (claim note, no new method): `paper:looptitan` (`arXiv:2611.34821`) on `task:compute-matched-moe-looped-pretrain`. Extra parameter revisits buy almost nothing vs matched compute. Code datamllab/LoopTitan. Does **not** retarget SMELT or Gated-Loop MoE.

720. **Tune for Retention** (claim note, no new method): `paper:tune-for-retention` (`arXiv:2611.34579`) on `task:instruct-sft-alignment`. Lower SFT LR and batch forget less at matched steps. Code nirmitj6/tune-for-retention-sft. Mention on `task:agent-continual-learning`. Does **not** retarget OLMo-3 or ACLArena.

721. **Repair Witnesses**: **Repair Witnesses** (`method:repair-witnesses`, `arXiv:2611.35651`) on `task:math-code-rl-dense`. Active plug-in. Nearest-verified-program SFT on failed GRPO rollouts. HumanEval+ T=0.2 73.2–82.2% vs GRPO 37.1–58.2 points below; 19/19 wins. Qwen3-14B Hanoi-Hard 93.6% in 230 calls vs GRPO 68.3% at 1600; 6.5× GPU. Mention on `task:all-zero-verifier-groups`. No public code. Does **not** replace CISPO, VeriGate, SPLICE, GRAFT, or PICO.

722. **PocketRL**: **PocketRL** (`method:pocketrl`, `arXiv:2611.37942`) on `task:full-param-memory-efficient-pretrain`. Active plug-in. Activation-fitted QR (ActGRA). Rank 128 retains 45% vs LoGRA random 7%. 7B 113→18 GiB. MATH-500 79.9±0.6 vs LoGRA 77.6±0.4. Code dualverse-ai/pocketrl. Mention on `task:math-code-rl-dense`. Does **not** replace SCALE or CISPO.

723. **SERF**: **SERF** (`method:serf`, `arXiv:2611.36026`) on `task:posttrain-diffusion`. Active plug-in. Re-noise endpoints then regress velocity toward reference plus reward gradient. No BTT. ~3 GPU hours; ~13× faster than Adjoint Matching. GenEval 67.37% vs base 63.34%. Code francescoshox/simple-endpoint-reward-finetuning. Does **not** replace DiffusionOPSD, Self-OPD, or MEND.

724. **Ternix**: **Ternix** (`method:ternix`, `arXiv:2611.36480`) on `task:post-training-ternary-quantization`. Active plug-in. Online distill of ternary 9B from a same-size teacher. Mean 50.16% (76.9% of BF16 65.25); 2.53 GB. No public code. Does **not** replace ScaleQ-1.58 or Sparse-BitNet.

725. **MOPA**: **MOPA** (`method:mopa`, `arXiv:2611.37385`) on `task:student-distillation`. Active plug-in. Three-signal fusion of verifier + discrepancy + teacher-adaptation. 79.9% of three-signal tokens conflict. Qwen3-4B teacher-norm avg 104.06 vs γOPD +1.60; vs STAPO +6.76 accuracy. Paper γOPD is not the library 83.4% bake-off. Mention on `task:math-code-rl-dense`. No public code. Does **not** replace OPD, Open-MOPD, or CISPO.

726. **G-Skill**: **G-Skill** (`method:g-skill`, `arXiv:2611.36935`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Graph-grounded skill evolution without extra LLM generation. Qwen2.5-3B WebShop 62.8±3.4→89.4±2.0; Qwen3-4B ALFWorld 38.7→77.6 with GRPO. Code XMUDeepLIT/G-Skill. Mention on `task:agent-memory`. Does **not** replace CANOPY or ACE.

727. **OPSD incorrect PI** (claim note, no new method): `paper:opsd-incorrect-pi` (`arXiv:2611.35936`) on `task:privileged-teacher-opsd`. OPSD +1.95 text avg for both correct and incorrect expert traces; SFT on correct −5.65. Complements `paper:privileged-context-drift`. Does **not** retarget VISTA.

728. **Endogenous forgetting in on-policy RL** (claim note, no new method): `paper:endogenous-forgetting-rl` (`arXiv:2611.35529`) on `task:math-code-rl-dense`. Forgetting under i.i.d. prompts; ordered SFT on successful traces forgets more than shuffled; successful-trajectory replay mitigates. Distinct from TAR. Does **not** retarget CISPO.

729. **Privileged OPD RAG** (claim note, no new method): `paper:privileged-opd-rag` (`arXiv:2611.36826`) on `task:student-distillation`. Gold evidence vs answer-only: HotpotQA F1 −2.05, MuSiQue −2.72. Matching scored sequence contracts 93.8–99.3% of the SFT–OPD gradient-coherence gap. Mention on `task:privileged-teacher-opsd`. Does **not** retarget OPD or VISTA.

730. **TreeOPSD replication** (claim note, no new method): `paper:treeopsd-replication` (`arXiv:2611.35156`) on `task:outcome-only-long-horizon-agent-rl`. vs unclipped TreePO QA +3.76 [+2.81,+4.76], BC+ +3.45 with seed CIs including 0; posterior 1.05%<2%. vs clipped TreePO BC+ +0.08 [−1.24,+1.41]. Does **not** retarget CANOPY.

731. **FPD**: **Fork Preference Distillation** (`method:fork-preference-distillation`, `arXiv:2611.39843`) on `task:student-distillation`. Active plug-in. Soft-label Bradley-Terry at specialist/foil forks on sampled-token OPD. Qwen3-1.7B vs 4B/8B teachers +3.0 / +8.4 vs vanilla OPD; Qwen3-4B +4.6; stable 240 vs vanilla ~180. Distinct from BranchOPD / SAKI / RouteOPD. No public code. Does **not** replace OPD.

732. **Sampler Replay**: **Sampler Replay** (`method:sampler-replay`, `arXiv:2611.41862`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Train the sampler by replaying hidden states, logits, and routing; Score Centering is the logits-only special case. Mentions on `task:math-code-rl-dense` / `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / Gumbel Substitution / DLC / RSC. No public code. Does **not** replace TRACE / TRIAGE.

733. **TSC**: **Thompson-Sampled Curriculum** (`method:tsc-grpo`, `arXiv:2611.39369`) on `task:math-code-rl-dense`. Active plug-in. Before-generation prediction of which prompts will have varied rewards. ~32% more accuracy gain; 55–96% fewer zero-variance groups; DAPO ~2× rollouts; code +28%; 63% of uniform rollouts. Distinct from NGU / ThinkPrior / AdaRoll / FADE / C-GRPO / DataFlex-RL. No public code. Does **not** replace CISPO.

734. **Delta-OPD**: **Progress-Aware OPD** (`method:progress-aware-opd`, `arXiv:2611.40952`) on `task:student-distillation`. Active plug-in. Answer-readiness FKL/RKL switch. Qwen3.5-4B OmniGAIA 40.8%→45.4%; budget exhaustion 15.3%→9.8% (rel −35.9%). Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from PivotOPD / CARE-OPD / State-OPD / LookAheadOPD. Supplementary code only. Does **not** replace OPD or CANOPY.

735. **Muon-LoGo**: **Muon-LoGo** (`method:muon-logo`, `arXiv:2611.39929`, EACL 2027 Findings) on `task:llm-pretraining-optimization`. Active plug-in. Local orthogonalization with on-demand global corrections. 0.4B MoE val loss within 0.5% of Full Muon; 65.0% less full-ortho comm. Code shenjiarun/Megatron-LM/tree/adaptivemuon. Mention on `task:pretrain-moe-frontier`. Distinct from Polar Switch / EnergyCal. Does **not** replace Muon2.

736. **LookAheadOPD**: **LookAheadOPD** (`method:lookaheadopd`, `arXiv:2611.38242`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Short-horizon progress at teacher/student env-action disagreements. 4B student > 30B teacher on ALFWorld / ScienceWorld / WebShop. Mention on `task:student-distillation`. Distinct from Delta-OPD / PivotOPD / CARE-OPD / State-OPD. No public code. Does **not** replace CANOPY or OPD.

737. **TRA**: **Teacher Reversal Alignment** (`method:teacher-reversal-alignment`, `arXiv:2611.38946`) on `task:privileged-teacher-opsd`. Active plug-in. Reverse a gold-solution privileged teacher. Qwen3-1.7B/4B/8B mean Avg@16 53.3 / 74.7 / 76.4 vs OPSD 36.7 / 51.7 / 62.2; AIME24 41.0 / 67.1 / 73.8; 21/21 wins. Code qiangqiang-he/thinking-switches. Mention on `task:student-distillation`. Distinct from VISTA / NSD / Steer-Teacher. Does **not** replace VISTA.

738. **PrefixOPD**: **PrefixOPD** (`method:prefixopd`, `arXiv:2611.39838`) on `task:posttrain-diffusion`. Active plug-in. Prefix-sparse diffusion OPD; skip 81.8% of editing forwards. −44.5% active time; T2I +3.7%; eight-route +9.3%; equal-compute up to +17.4%. Project worldbench.github.io/Rethinking-OPD-DM/. Distinct from DiffusionOPSD / Self-OPD. No GitHub. Does **not** replace DiffusionOPSD or Self-OPD.

739. **When and why Muon wins** (claim note, no new method): `paper:muon-wins` (`arXiv:2611.41906`) on `task:llm-pretraining-optimization`. Operator/nuclear-norm model: Muon Θ(m)–Θ(m²) vs SGD when noise is spectrally concentrated; CNN isotropic gap vanishes. Complements `paper:muon-structured-noise`. Does **not** retarget Muon2.

740. **Selective weight decay** (claim note, no new method): `paper:selective-weight-decay` (`arXiv:2611.40743`) on `task:llm-pretraining-optimization`. Table-exempt WD plus decayed gains: relative-step and raw-row mismatches. Decaying the table costs 0.04–0.06 nats on small nets. Complements `paper:massive-activation-lifecycle`. Does **not** retarget Muon2 or OLMo-3.

741. **AdaOPD**: **AdaOPD** (`method:adaopd`, `arXiv:2612.00078`) on `task:student-distillation`. Active plug-in. Adaptive prefix replay of teacher histories. Qwen3-30B-A3B-Instruct → Qwen3-8B 100 updates 58.7 vs ReOPD 57.4 vs published online OPD 56.5. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from CARE-OPD / ReOPD (not a library node). Code announced. Does **not** replace OPD or CANOPY.

742. **OPSE**: **OPSE** (`method:opse`, `arXiv:2612.00577`) on `task:data-free-self-evolution`. Active plug-in. Synthesizer GRPO plus privileged OPSD of self-written hints. One round +1.5–3.3 pts vs ≤0.7 R-Zero/G-Zero and ≤0.3 OPSD/GRPO on DeepMath. Qwen3-4B 55.7%→59.0% (1 round)→62.6% (3 rounds). Code GasolSun36/OPSE. Mention on `task:privileged-teacher-opsd`. Distinct from J-Zero / VISTA / OPSA. Does **not** replace J-Zero.

743. **TROD**: **TROD** (`method:trod`, `arXiv:2612.01875`) on `task:rl-video-mllm`. Active plug-in. Time-reversal OPD; pull on matching order, push on reverse. Qwen2.5-VL-7B avg 47.8→51.7; SFT+TROD 52.5; ArrowRL 52.1→54.5. Mentions on `task:student-distillation` / `task:privileged-teacher-opsd`. Distinct from OraRL / PhysOPSD / OPD. No public code. Does **not** replace OraRL.

744. **Grace**: **Grace** (`method:grace`, `arXiv:2612.02058`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Refresh vs reweight for lag vs engine discrepancy via leak from top-K logp. Highest accuracy in 9/9 settings; 7–9× fewer refreshes vs on-policy under stale sampler; +up to 4.4 pts vs SC+TIS under NVFP4. Mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel. No public code. Does **not** replace TRACE / TRIAGE.

745. **Generative Curation**: **Generative Curation** (`method:generative-curation`, `arXiv:2612.02061`) on `task:open-data-recipe`. Active plug-in. LLM+spec HTML→train text then distilled GC-Cascade. 13.5× tokens vs DCLM, 1.3× vs Nemotron-CC; up to 12.9% lower bpb; GC-Cascade 94.6% filter agreement. Code marin-community/generative-curation. Distinct from OLMo-3 / SYNTH. Does **not** replace OLMo-3.

746. **SuffiCE**: **SuffiCE** (`method:suffice`, `arXiv:2611.41420`) on `task:long-horizon-tool-agent`. Active plug-in. Deferred summarization plus suffix-compatibility local reward. Qwen3-4B / Qwen2.5-7B-Instruct ALFWorld 87.6%/97.1%, WebShop 84.4%/89.0%, SciWorld 79.6%/85.1%; vs GRPO+compaction +2.6 to +7.3 pp. Code xxyQwQ/SuffiCE. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from RECAP / FoldGRPO / MEMENTO. Does **not** replace FoldGRPO.

747. **VaRL**: **VaRL** (`method:varl`, `arXiv:2611.40610`) on `task:posttrain-diffusion`. Active plug-in. On-policy endpoint-distillation of remaining velocity from frozen full rollouts. FLUX.1-dev 0.4229 HPSv2.1 and 78.58 GenEval; Wanx-T2V-14B 20-step aesthetic/motion GSB 44.33%/33.33% over pretrained. Distinct from DiffusionOPSD / Self-OPD / SERF / iTDM / PrefixOPD. No public code. Does **not** replace DiffusionOPSD or Self-OPD.

748. **SeqSC**: **SeqSC** (`method:seqsc`, `arXiv:2612.02448`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Sequence-level score centering via optional stopping on a mean-one running ratio. Fifteen mismatch settings vs SC +14.6 Seq-TIS / +12.7 GSPO / +6.6 TOPR. TOPR+SeqSC highest overall 73.4%. Mentions on `task:math-code-rl-moe` / `task:math-code-rl-dense` / `task:agentic-async-rl`. Distinct from token-level SC / RSC / Grace / TRACE. No public code. Does **not** replace TRACE / TRIAGE, SAPO, CISPO, or RSC. Does **not** supersede `paper:score-centering-pg`.

749. **Gradient-Aware Scheduling** (claim note, no new method): `paper:gradient-aware-scheduling` (`arXiv:2612.00091`) on `task:agentic-async-rl`. Original coupling fails; record behavior logp, clip, keep data. 348 runs. Unfiltered async matches sync, 1.9× faster. Not a library method. Does **not** retarget SAO.

750. **DiffusionPOND**: **DiffusionPOND** (`method:diffusionpond`, `arXiv:2612.03900`) on `task:posttrain-diffusion`. Active plug-in. Online few-step diffusion RL via positive/negative distribution matching. SD3.5-M-Turbo NFE=4 leads 6/7; Wan2.1 1.3B VBench 84.25; 14B Gemini-judged +20.1% / +10.9%. Code Tencent-TEXCH/DiffusionPOND. Distinct from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM. Does **not** replace DiffusionOPSD or Self-OPD.

751. **AdaOPD-Style**: **AdaOPD-Style** (`method:adaopd-style-gap`, `arXiv:2612.02892`) on `task:student-distillation`. Active plug-in. Style-gap OPD/SFT mix for medical VLMs. MIMIC-CXR 1/RadCliQ 0.931 vs OPD 0.726. Distinct slug from prefix-replay `method:adaopd` (`arXiv:2612.00078`). Code announced JornyWan/AdaOPD. Does **not** replace OPD or AdaOPD.

752. **Neso**: **Neso** (`method:neso`, `arXiv:2612.02557`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Robot-use LLM RL with tree-structured curriculum and staged context annealing. LIBERO-Spatial 27B 0.2%→70.6% / 4B 71.6%. Mention on `task:visuomotor-servo-control`. Distinct from CANOPY / TD-MPC2 / RecreationWorld. No public code. Does **not** replace CANOPY or TD-MPC2.

753. **DR-Anything**: **DR-Anything** (`method:dr-anything`, `arXiv:2612.02821`) on `task:web-search-agent-rl`. Active plug-in. Simulated search env co-design from document collections. Ten-bench avg 49.3 vs 39.6; BrowseComp 44.6%. Code allenai/dr-tulu2. Distinct from Iris. Iris-pro BrowseComp 88.6 is a different size/protocol. Does **not** replace Iris.

754. **ProgramGen**: **ProgramGen** (`method:programgen`, `arXiv:2612.03336`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Forward+reverse env factory from real repos. Qwen3.8-27B NL2Repo 39.3→46.6 / ProgramBench 48.0→61.0 / DeepSWE 41.6→60.2 / TB 2.1 60.7→70.8 / SWE-bench Pro V2 Hard 76.5→84.3. Distinct from CodeMidas / ProgramGym / TerminalHorizon. Code announced. Does **not** replace CodeMidas.

755. **MemRSI**: **MemRSI** (`method:memrsi`, `arXiv:2611.36706`) on `task:agent-memory`. Active plug-in. Recursive policy-harness evolution of a memory manager. +8.6 judge; transfer up to +11.3. Mention on `task:agent-harness-runtime`. Distinct from ACE / ACE-RL / RRSI / AIDE2 / Meta2. No public code. HF Daily leftover. Does **not** replace ACE.

756. **Recurloop**: **Recurloop** (`method:recurloop`, `arXiv:2612.03907`) on `task:elastic-depth-looped-lm`. Active plug-in. Gated RMS-rescaled feedback plus two-stream multiplexing. Up to 2.39× FLOP efficiency (2.0× without data repetition). Code zgcagi/Recurloop. Mention on `task:recurrent-encoder-decoder-lm`. Distinct from ELR / SMELT / Loopback / RLT / MoLT / Gated-Loop MoE. Does **not** replace ELR.

757. **DStreamer**: **DStreamer** (`method:dstreamer`, `arXiv:2612.04814`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Acceptance-aligned diffusion streaming with no separate draft KV. Up to 3.8× serving; DStreamer++ 1.93–2.15× E2E RLVR on Qwen3-4B/8B/14B 8×H100. Code apple-aiml-research/ml-dStreamer. Mention on `task:diffusion-augmented-ar`. Distinct from Uno / S3R / NgramRL / SpecOPD. Does **not** replace Miles or Uno.

758. **TMin**: **TMin** (`method:tmin`, `arXiv:2612.04874`) on `task:coding-agent-rl-environment-construction`. Active plug-in. ZPD env-pool rotation plus dense process rewards for academic-compute terminal RL. TMin-4B 100-step AVG 47.6 vs TMax-4B 48.4 (~20× cheaper); TB-Lite 31.4→44.9 vs TMax 46.3. Mentions on `task:outcome-only-long-horizon-agent-rl` / `task:agentic-async-rl`. Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. TMax is not a library node. Code joykirat18/Tmin. Does **not** replace CodeMidas.

759. **VeilGRPO**: **VeilGRPO** (`method:veilgrpo`, `arXiv:2612.05497`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Observation-masked GRPO: full-context sample, mask tool observations at the update. WebShop latest-obs 4.60%→43.87%; ALFWorld latest-step 16.42%→63.43%. Mention on `task:agentic-async-rl`. Distinct from CANOPY / SAO / RECAP / SuffiCE / FoldGRPO. No public code. Does **not** replace CANOPY.

760. **CHALICE**: **CHALICE** (`method:chalice`, `arXiv:2612.04850`) on `task:fp4-hardware-training`. Active plug-in. Hardware-legal MXFP4/NVFP4 PTQ of codes and scales. Leads Avg in 4/10 blocks including both Qwen3.5-9B; WikiText-2 RTN 9.283→8.805. Distinct from Quartet-II / DualQuant / ResCom / SoScale. No public code. Does **not** replace Quartet-II.

761. **OPSD Recentering**: **OPSD Recentering** (`method:opsd-recentering`, `arXiv:2612.04920`) on `task:privileged-teacher-opsd`. Active plug-in. Training-free residual-stream offset after privileged OPSD on thinking models. Recovers full-budget accuracy; retains 58–95% of OPSD short-budget gain; hallucination −56–75%. Distinct from VISTA / NSD / Steer-Teacher / TRA. No public code. Does **not** replace VISTA.

762. **SLED-LoRA**: **SLED-LoRA** (`method:sled-lora`, `arXiv:2612.05200`) on `task:agent-continual-learning`. Active plug-in. Metadata-free Residual-MDL expert discovery plus Block-Transition Dirichlet Without-Replacement. +1.40pp avg vs AnySSR under B3T2; Qwen3-4B 62.98% vs 61.66%. Mention on `task:lora-skill-composition`. Distinct from ACLArena / READ. AnySSR is not a library node. Code ManFenn/SLED-LoRA. Does **not** replace ACLArena.

763. **Lead into Gold**: **Lead into Gold** (`method:lead-into-gold`, `arXiv:2612.04365`) on `task:open-data-recipe`. Active plug-in. Symbolically generated deduction mix replacing 5–25% of a fixed-size instruct mix. ProofWriter up to +16 / FOLIO +6 / BBH multi-step +7 / GPQA-quant +13; 13-bench avg +7.1. Mention on `task:instruct-sft-alignment`. Distinct from OLMo-3 / SYNTH / AutoSFT / Generative Curation. No public code. Does **not** replace OLMo-3.

764. **CBS-GRPO**: **CBS-GRPO** (`method:cbs-grpo`, `arXiv:2612.07110`) on `task:math-code-rl-dense`. Active plug-in. Critical batch size for on-policy GRPO along prompts vs rollouts. Qwen2.5-Math-1.5B-Instruct DAPO / AIME 1983–2024 B*≈3.6k prompts (N*≈58k); K*≈60 rollouts (N*≈7.7k); double-prompts 87 steps vs double-rollouts 125 from B=128,K=16 (157). Distinct from CISPO / two-clocks-rlvr / NGU / ThinkPrior. No public code. Does **not** replace CISPO.

765. **DWC**: **DWC** (`method:dwc`, `arXiv:2612.07748`) on `task:student-distillation`. Active plug-in. K-way restricted FKL plus windowed rollouts with lagged sync. Qwen3-4B-Instruct-2507 → Qwen3-1.7B DAPO-Math 1×H100 +29.1% throughput (3634 vs 2814 obs/GPU-s), 1.61× (3.32 vs 5.36 h), 53.41%→55.02% six-bench. Code dwe-lab/DWC. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD. Does **not** replace OPD.

766. **VISTA-MOPD**: **VISTA-MOPD** (`method:vista-mopd`, `arXiv:2612.07534`) on `task:student-distillation`. Active plug-in. Routing-preserving IS: always eval routed teacher + p aux; 1+p evals independent of K. 97.3% of exact-pool recovery on Qwen2.5 with 1.50 vs 3 teacher evals. MUST NOT reuse slug `vista`. Distinct from gold-solution VISTA / Open-MOPD / MOPD-Router / RDS-MOPD. No public code. Does **not** replace Open-MOPD or VISTA.

767. **CASE**: **CASE** (`method:case`, `arXiv:2612.06757`) on `task:math-code-rl-dense`. Active plug-in. Mixed-outcome boundary selection plus teacher-generated verified intermediates on GRPO. Qwen-3.5-9B +7.69 pp OOD pass@1 vs base (code/math/finance). Code ElaineZhao92/CASE. Distinct from MagicBeanStalk / NGU / ThinkPrior. Does **not** replace CISPO.

768. **ReActOPSD**: **ReActOPSD** (`method:reactopsd`, `arXiv:2612.07712`) on `task:privileged-teacher-opsd`. Active plug-in. Reasoning-induced action lock-in; reconsideration marker plus action continuation; Stage-1 SFT then Stage-2 GRPO+OPSD. Qwen2.5-1.5B ALFWorld 90.71% (+20.71 vs GRPO+OPSD); 3B 84.29% (+12.14); unseen 83.58 vs 70.90; lock-in 53% vs 27%. Mention on `task:outcome-only-long-horizon-agent-rl`. Code announced leiye302.github.io/ReActOPSD-Project-Page/. Distinct from VISTA / ActionOPD / PivotOPD. Does **not** replace VISTA or CANOPY.

769. **ReLPO**: **ReLPO** (`method:relpo`, `arXiv:2612.06768`) on `task:diffusion-lm-ar-delta-recycle`. Active plug-in. Resolution-lifted policy optimization: shared potential over completion fibers. Evo backbone 52.5→59.7 vs strongest of 8 RL baselines 56.4; separate potentials 57.7; conventional critic 58.7. Distinct from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL. No public code. Does **not** replace A2D.

770. **MiniMax SA2**: **MiniMax Sparse Attention 2** (`method:minimax-sa2`, `arXiv:2612.07395`) on `task:posttrain-attention-sparsification`. Active plug-in. Shared-KV MQA plus Index Branch plus 2-layer lookahead plus MagiSparse. MiniMax-M4 every attention layer; 4× KV vs M3; 4.48×/8.00× TFLOP/s vs MSA in FP8 prefill/decode; MagiSparse −68.7% KV comm. Mention on `task:pretrain-moe-frontier`. Code MiniMax-AI/MiniMax-M4. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA. Does **not** replace SAS or DeepSeek-V4.

771. **OPHD**: **OPHD** (`method:ophd`, `arXiv:2612.08251`) on `task:student-distillation`. Active plug-in. Off-policy hindsight distillation: teacher GRPO; student replays teacher batches with IS and frozen look-ahead scores. Qwen3-8B thinking-mode mixed-domain MOPHD (D) 38.9% vs GRPO 35.7 / MOPD 36.9 / OPD 35.8 at 1.15× vs 1.99–2.01× step time; OPHD (V+D) ATC 29.9→38.4 (+8.5); IF MOPHD 44.6 vs GRPO 40.2. Mentions on `task:math-code-rl-dense` / `task:outcome-only-long-horizon-agent-rl` / `task:agentic-async-rl`. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD. No public code. Does **not** replace OPD.

772. **PAC**: **Proximal Actor-Critic** (`method:proximal-actor-critic`, `arXiv:2612.10857`) on `task:token-level-critic-rl`. Active plug-in. BCE critic plus proximal value smoothing. MUST NOT reuse slug `pact`. Qwen3-8B SearchGym 8×H100 vs GRPO 3.7× sample / 2.4× wall at ≥90% ID; peak ID 97.2 vs 93.9; OOD 43.9 vs 36.5 (+7.4); 3.1× fewer tokens (853 vs 2672); 26% fewer tool calls (5.3 vs 7.1). Mentions on `task:agentic-async-rl` / `task:outcome-only-long-horizon-agent-rl`. Distinct from BPCO / PACT / TPPO / S3AC. No public code. Does **not** replace BPCO.

773. **ARG**: **Asymmetric-Reread-GRPO** (`method:arg`, `arXiv:2612.11646`) on `task:math-code-rl-dense`. Active plug-in. Frozen reread tagger on mixed-group failures; mean-one weights. Qwen2.5-1.5B/3B, Llama-3.2-3B all-fact acc 67.88→75.29 (+7.42 pp) vs Uniform; commission −8.58 pp; 252 runs; 1.39% overhead. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. Code ModeLiberaL/asymmetric-reread-grpo. Does **not** replace CISPO.

774. **Transport KL**: **Transport KL** (`method:transport-kl`, `arXiv:2612.08976`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Sampler-side HCT. Qwen3-4B TACO/DeepCoder → LiveCodeBench 279 cycle 300 HCT 43.37/52.69 vs No KL +2.51/+1.43; HCT-SG peak cycle 275 44.53/53.76. Mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. No public code. Does **not** replace TRACE / TRIAGE.

775. **TRSD**: **TRSD** (`method:trsd`, `arXiv:2612.08430`) on `task:instruct-sft-alignment`. Active plug-in. Trust-region constrained self-distillation. Qwen2.5-7B-Instruct Medical FKL IFEval 48.56→60.91, Acc 40.20→40.90; Tool Use Hellinger Acc 62.89→72.16 / IFEval 53.14→58.08; sequential Medical→Science retain ≥67.26 vs SFT 0.99; 80.7% of 311 configs improve joint vs SDFT. Mention on `task:agent-continual-learning`. Distinct from DCO / InstructReplay / SynthSelf. Code RicharMd/TRSD. Does **not** replace OLMo-3.

776. **AGN**: **Adaptive Group Number** (`method:agn`, `arXiv:2612.11064`) on `task:math-code-rl-dense`. Active plug-in. Reallocates a fixed GRPO budget off decided prompts near the plateau. At 3× default LR, removes 2/3 of within-task forgetting on Qwen3-0.6B Dr.GRPO and +2.4 val acc. Also Qwen3-1.7B / Llama-3.2-1B-Instruct / PPO / DAPO. Distinct from endogenous-forgetting-rl / TAR. No public code. Does **not** replace CISPO.

777. **RTE**: **Recursive Task Evolution** (`method:rte`, `arXiv:2612.10994`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Skill grafting plus state grafting; 5.8k reviewed trajectories SFT. Qwen3.5-27B TB2.1 pass@1 42.70→62.64 / pass@4 61.80→76.40 vs RST-27B 48.31/59.55. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm. No public code. Does **not** replace CodeMidas.

778. **ResRound**: **ResRound** (`method:resround`, `arXiv:2612.11732`) on `task:fp4-hardware-training`. Active plug-in. Native NVFP4 sparse activation residuals plus activation-aware E2M1 rounding. GPT-2 345M / Llama 1.24B recover 30.7% / 40.0% of the TE-NVFP4 vs BF16 final-5% val-loss gap; Llama 2 7B / Llama 3.1 8B 1.33× / 1.30× BF16 throughput, 96.6% / 96.3% of TE-NVFP4. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. Code lhn-zhng/ResRound. Does **not** replace Quartet-II.

779. **Harmony**: **Harmony** (`method:harmony`, `arXiv:2612.11922`) on `task:multi-reward-rlvr`. Active plug-in. Weight-free dominance volume; never scalarizes. SD3.5-M DiffusionNFT PickScore 23.83 / ImageReward 1.41 vs CorrGRPO-norm 22.64 / 1.19; weakest-reward 0.93 vs 0.72/0.67; Safe RLHF most helpful 75.3%; over-refusal 1.2% vs weighted 60.0% / CorrGRPO 98.4%. Mention on `task:posttrain-diffusion`. Code announced ma-xu/Harmony. Distinct from CorrGRPO / DARA / POLPO / LambdaMix. Does **not** replace CorrGRPO / DARA.

780. **Content Clipping**: **Content Clipping** (`method:content-clipping`, `arXiv:2612.12169`) on `task:math-code-rl-dense`. Active plug-in. Data-source spike rewrite/filter. Qwen3.5-9B GRPO AIME24 64.6→82.3 / AIME25 56.0→78.7; Omega +7.9; SFT 95th-pct grad-norm −22.6%, downstream 45.8→47.4. Mention on `task:instruct-sft-alignment`. Distinct from CISPO / ARG / AGN. No public code. Does **not** replace CISPO.

781. **SP-OPD**: **SP-OPD** (`method:sp-opd`, `arXiv:2612.12969`) on `task:student-distillation`. Active plug-in. Safety-preserving OPD token mask. Qwen3-1.7B Biology SDFT 80.00/17.57 → 76.00/7.99; Chem 64.89/13.10 → 61.93/6.07; Physics 67.50/22.04 → 67.50/8.63. Complements `paper:opd-safety-backdoor` / `paper:native-safety-opd`. Distinct from OPD / OPSA. No public code. Does **not** replace OPD.

782. **BLADE**: **BLADE** (`method:blade`, `arXiv:2612.12170`) on `task:full-lowbit-finetune`. Active plug-in. Block-local N:M mask discovery with error compensation. MaskLLM 2:4 at ~26× less GPU mem / 49× fewer GPU-h. Mention on `task:fp4-hardware-training`. Distinct from GradCodeS / Quartet-II. No public code. Does **not** replace GradCodeS.

783. **PEFT scale and placement** (claim note, no new method): `paper:peft-scale-placement` (`arXiv:2612.11733`) on `task:lora-quality-tuning`. GSM8K effect sizes scale +12.10 / placement +5.80 / method +2.20 / rank +1.70 / precision +0.80; adapted 1.5B 71.40±0.27 vs unadapted 7B 68.50±0.42. Complements `paper:lora-task-format`. Does **not** retarget lr-matters-lora.

784. **AdamW moment histories** (claim note, no new method): `paper:adamw-moment-histories` (`arXiv:2612.11735`) on `task:llm-pretraining-optimization`. Retain v and reconstruct m; checkpoint 17.819→11.879 GB. Complements `paper:weight-update-leverage`. Does **not** retarget Muon2.

785. **VA-SPO**: **VA-SPO** (`method:va-spo`, `arXiv:2612.14253`) on `task:math-code-rl-moe`. Active plug-in. Variance-aware GSPO sequence clip from group reward \(\sigma_r\). Qwen3-VL-2B/8B avg 39.26/49.56 vs DAPO 38.28/47.81 / GSPO 38.22/47.75; Qwen3-1.7B/8B text 45.5/60.7 vs DAPO 44.6/59.5 / GSPO 44.4/59.7. Mentions on `task:mllm-rl-prompt-curriculum` / `task:math-code-rl-dense`. Distinct from SAPO / GAPO / skipped VASPO 2610.20516. Code shufangxun/vaspo. Does **not** replace SAPO.

786. **TRACE-GRPO**: **TRACE-GRPO** (`method:trace-grpo`, `arXiv:2612.14890`) on `task:all-zero-verifier-groups`. Active plug-in. Draft-then-act in-context salvage of all-fail GRPO groups. FrozenLake Qwen3-0.6B 0.706 vs GRPO 0.578; BFCL 52.5 vs 45.0/40.0/45.0/42.5. Mention on `task:outcome-only-long-horizon-agent-rl`. MUST NOT reuse slug `trace`. Distinct from VeriGate / SPLICE / GRAFT / PICO. Code Andyldm/trace-grpo. Does **not** replace VeriGate.

787. **MiMiMo**: **MiMiMo** (`method:mimimo`, `arXiv:2612.13385`) on `task:compute-matched-moe-looped-pretrain`. Active plug-in. Expert-tied 700B HySparse2 SFT loop. Val 0.571 vs upcycling 0.573 / vanilla 0.643; DeepSWE 44.0% vs vanilla 23.0 / model-loop 37.2 / upcycling 45.1; 83K vs 122K tokens. Mention on `task:elastic-depth-looped-lm`. Distinct from SMELT / ELR / Gated-Loop MoE. No public train repo. Does **not** replace SMELT.

788. **RefMem**: **RefMem** (`method:refmem`, `arXiv:2612.10052`) on `task:long-context-prompt-offload`. Active plug-in. Window-boundary adaptive KV refresh. Qwen3-4B-Thinking RLVR +5.4 vs full +6.1 (p=0.2); DMS +3.6; text compaction −0.9; H200 479k vs 163k. Mention on `task:posttrain-attention-sparsification`. Distinct from RLM / MEMENTO / RECAP / SAS. Code atom-llm/atom. Does **not** replace RLM.

789. **SearchEvo**: **SearchEvo** (`method:searchevo`, `arXiv:2612.15230`) on `task:agent-harness-runtime`. Active plug-in. Frozen-weight 7-layer search harness RSI. Qwen3.5-9B DRACO 52.85 (+10.09) / ResearchRubrics 54.67 (+7.03). Mentions on `task:web-search-agent-rl` / `task:agentic-rsi-routing-posttrain`. Distinct from Iris / NeoHorse-1 / omp2. No official GitHub. Does **not** replace omp2 or Iris.

790. **Stopped-sum**: **Stopped-sum** (`method:stopped-sum`, `arXiv:2612.14065`) on `task:math-code-rl-dense`. Active plug-in. Stop until both outcomes plus a predictable baseline; DAPO refill is weight-neutral. Qwen2.5-Math-1.5B LoRA MATH500 0.463 vs GRPO 0.382. Distinct from CISPO / NGU / ThinkPrior / C-GRPO. No public GitHub. Does **not** replace CISPO.

791. **RHI web search** (claim note, no new method): `paper:rhi-web-search` (`arXiv:2612.14010`) on `task:agent-harness-runtime` / `task:agentic-rsi-routing-posttrain`. First-vs-last RSI comparisons mislead; RHI does not accumulate. Complements `paper:harness-elicitation-expansion`. Does **not** retarget omp2, NeoHorse-1, or SearchEvo.

792. **SC-dLLM**: **SC-dLLM** (`method:sc-dllm`, `arXiv:2612.16310`) on `task:continuous-diffusion-lm-pretrain`. Active plug-in. AR→blockwise semi-continuous DLM conversion. Qwen2.5-Instruct 1.5B / 7B overall 46.8 / 63.89 vs Fast-dLLM v2 45.0 / 60.3; \(\tau=0.9\) HumanEval Plus / MBPP Plus +1.83 / +8.47 at 1.27× / 1.14×. Mention on `task:diffusion-lm-ar-delta-recycle`. Distinct from SemiCat / Lafa / A2D / JustOPD / BYOD. Code xyangzhou/SC-dLLM. Does **not** replace SemiCat or A2D.

793. **FlowRDM**: **FlowRDM** (`method:flowrdm`, `arXiv:2612.16508`) on `task:posttrain-diffusion`. Active plug-in. Representation MMD flow post-train. SD3.5-M total reward 2.014→3.215 vs DiffusionART 3.100 / DiffusionNFT 3.121; FLUX 3.198 vs 3.106 / 2.995. Distinct from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND. Code vita-epfl/FlowRDM. Does **not** replace DiffusionOPSD or Self-OPD.

794. **CARE-OPD-flow**: **CARE-OPD-flow** (`method:care-opd-flow`, `arXiv:2612.16783`) on `task:posttrain-diffusion`. Active plug-in. Calibrated reward-extrapolation multi-teacher flow OPD. SD3.5-M LoRA r=32 dense Pick / OCR / GenEval 23.70 / 95.09 / 97.00 in 4.1h vs teachers 23.70 / 93.77 / 95.08. Mentions on `task:student-distillation` / `task:multi-reward-rlvr`. MUST NOT reuse slug `care-opd`. Distinct from CARE-OPD prefix-replay / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony. GitHub tankuccino/CARE-OPD 404. Does **not** replace DiffusionOPSD, Open-MOPD, or prefix-replay CARE-OPD.

795. **CaIR**: **CaIR** (`method:cair`, `arXiv:2612.16560`) on `task:math-code-rl-dense`. Active plug-in. Intra-group consensus plus outcome reward. AIME2025 Qwen3-8B Pass@1 42.2 vs GRPO 36.5 / DAPO 41.3, Pass@256 81.6 vs 67.8 / 77.4. Mention on `task:passk-reasoning-coverage`. Distinct from CISPO / ExpDis / ROAM-GRPO / TAR. Code shi-rq/CaIR. Does **not** replace CISPO or ES-reasoning.

796. **CoRoll**: **CoRoll** (`method:coroll`, `arXiv:2612.16393`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Dense BF16 anchor plus sparse consecutive-step deltas. Consecutive 0.32–0.43% of BF16 bytes; up to 2.90× vs Laminar / 2.53× vs PSRL. Mention on `task:agentic-async-rl`. Distinct from Miles / SAO / NeMo-DCR / ThunderSyncRL / TIDE. No public code. Does **not** replace Miles or SAO.

797. **MinCPSD**: **MinCPSD** (`method:mincpsd`, `arXiv:2612.17933`) on `task:privileged-teacher-opsd`. Active plug-in. Black-box teacher locates earliest wrong step then placebo-calibrated self-teacher. Qwen3-4B all-fail AIME/HMMT pass@4 2→13 vs OPSD 5 / SFT collapse; 8B 6→14 vs OPSD 11; three rounds 17/20. Mention on `task:student-distillation`. Distinct from VISTA / RC-OPD / Air-OPD / OPD. Code jimmylihui/MinCPSD. Does **not** replace VISTA or OPD.

798. **BDRL**: **BDRL** (`method:bdrl`, `arXiv:2612.18022`) on `task:passk-reasoning-coverage`. Active plug-in. Expected success under a distribution over test-time sampling budgets. Qwen3-4B BeyondAIME BDRL-K8 pass@1 / pass@4096 9.6 / 83.0 vs GRPO 9.4 / 55.0 vs start 4.0 / 65.0. Mention on `task:math-code-rl-dense`. Distinct from ES-reasoning / CISPO / CaIR / ROAM-GRPO. No public code (emnlp2026anonymous/BDRL is unrelated). Does **not** replace ES-reasoning or CISPO.

799. **PowerRL**: **PowerRL** (`method:powerrl`, `arXiv:2612.17821`) on `task:multi-reward-rlvr`. Active plug-in. Concave power utilities; r=0.5 advantage rewrite. AIME24/25/MMLU-Pro HV 0.356/0.275/0.395 vs ORBIT 0.319/0.243/0.377; mid AIME25 29.0 at 3.3K vs ORBIT 26.0 at 4.9K. Mention on `task:math-code-rl-dense`. Distinct from Harmony / CorrGRPO / DARA / LambdaMix. GitHub Zanette-Labs/PowerRL HTML-only. Does **not** replace CorrGRPO / DARA.

800. **End-to-End Low-Precision RL**: **e2e-lowprec-rl** (`method:e2e-lowprec-rl`, `arXiv:2612.18291`) on `task:fp4-rl-train-rollout-alignment`. Active plug-in. Native NVFP4/MXFP8 with SR at every weight sync. Inkling 2 Mini 26B TMax FP4-SR 8.0±1.1 vs FP4-RN 3.3±0.7 vs BF16-RN 3.6±0.9. MUST NOT reuse slug `bf16-sr`. Mention on `task:agentic-async-rl`. Distinct from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE. No public code. Does **not** replace TRACE / TRIAGE.

801. **DUET**: **DUET** (`method:duet`, `arXiv:2612.18371`) on `task:full-lowbit-finetune`. Active plug-in. Discrete binary/ternary updates without FP master. Qwen3-235B-A22B ternary FT 4×H200 102.9 GiB/GPU, 8.8× vs STE 908 / 6.8× vs ECO 703; avg 90.15 vs ECO 89.87. Mention on `task:1bit-extreme-quantization`. Distinct from Sparse-BitNet / Error-Diffusion / Sigma-Delta / ScaleQ-1.58 / GradCodeS. GitHub HYU-VAIL/DUET README-only. Does **not** replace GradCodeS or Sparse-BitNet.

802. **ArtRL**: **ArtRL** (`method:artrl`, `arXiv:2612.21970`) on `task:coding-agent-rl-environment-construction`. Active plug-in. Trace-guided online rewrite of instruction / env / reference / verifier when a task yields no signal. Qwen3.5-9B TB2.1 22.2%→40.2% vs fixed-task RL 31.0% / Tmax-9B 26.5 on 15K; 35B-A3B 31.7→46.1 vs 39.6; 122B-A10B 42.9→56.0 vs 50.8. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from CodeMidas / TMin / RTE / CANOPY. Code facebookresearch/ArtRL. Does **not** replace CodeMidas or CANOPY.

803. **SCOUT-OPD**: **SCOUT-OPD** (`method:scout-opd`, `arXiv:2612.21617`) on `task:student-distillation`. Active plug-in. Student continuation outcomes tilt frozen-teacher targets at Q2 prefixes. Qwen3-8B teacher → 0.6B/1.7B/4B Pass@8 +2.95/+4.20/+4.66 vs vanilla OPD; Avg@8 +1.69/+1.74/+2.13; ~0.004% tokens; 2.0–7.6× cheaper vs SPOT/OPDVR/GC-OPD. MUST NOT reuse slug `scout`. Distinct from SCOUT / OPD / OPDVR. Code ddll8/SCOUT-OPD. Does **not** replace OPD or SCOUT.

804. **DIGE**: **DIGE** (`method:dige`, `arXiv:2612.20878`) on `task:privileged-teacher-opsd`. Active plug-in. Token-level imitation plus reasoning-step information then teacher-free RLVR. Qwen3-4B/8B non-thinking nine-bench 39.27→63.60 vs GRPO 57.82 / OPD 57.61 / G-OPD 58.90; 8B 42.25→64.02 vs GRPO 52.24 / OPD 60.44 / G-OPD 61.08. Mentions on `task:student-distillation` / `task:math-code-rl-dense`. Distinct from VISTA / OPD / CISPO. No public GitHub. Does **not** replace VISTA or CISPO.

805. **SENS**: **SENS** (`method:sens`, `arXiv:2612.20551`) on `task:data-free-self-evolution`. Active plug-in. One GRPO cold start on 1024 DAPO then teacher–student KL → synthesizer GRPO → OPD → GRPO. Qwen3-4B T10 68.05 vs T1 43.77 (+24.28); AIME24 28.96%→60.42%. Mention on `task:student-distillation`. Distinct from J-Zero / OPSE / VISTA. No public GitHub. Does **not** replace J-Zero.

806. **NexTron**: **NexTron** (`method:nextron`, `arXiv:2612.20313`) on `task:frontier-rl-posttrain-stack`. Active plug-in. RAM-centric GPU-agnostic train engine. Up to 54.9% MFU BF16; 1.13–6.6× Megatron Bridge per-GPU; Qwen3.8-27B GRPO 16 GPUs 1.30× veRL FSDP2 / 2.19× veRL Megatron / 3.26× Miles. Distinct from Miles / CoRoll / NeMo-DCR / TIDE. SDK Physion-Labs/nextron-python is the cloud client, not the engine. Does **not** replace Miles.

807. **MORL**: **MORL** (`method:morl`, `arXiv:2612.24687`) on `task:agentic-async-rl`. Active plug-in. Independent per-orchestration GRPO groups plus D-UCB curriculum. Qwen2.5-3B-Ins Search QA avg EM 43.3 vs ReAct+RL 38.0 (+5.3); 7B 49.5 vs +7.0; D-MORL ~3/5 rollouts per query. Mentions on `task:web-search-agent-rl` / `task:outcome-only-long-horizon-agent-rl`. Distinct from SAO / Iris / CANOPY. Code zzjweb/AgentMORL 404. Does **not** replace SAO, Iris, or CANOPY.

808. **PACE Curriculum**: **PACE Curriculum** (`method:pace-curriculum`, `arXiv:2612.23090`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Progress-aware pre-error pool plus skill-OPSD incidence weighting. MUST NOT reuse slug `pace`. Qwen3-4B ALFWorld 92.15% vs Skill-SD +7.30 / OPID +8.76; Search Avg 49.78% vs OPID +4.72; ~32% fewer queries than OPID. Distinct from CANOPY / ReTerm / ArtRL / `method:pace`. No public code. Does **not** replace CANOPY.

809. **AnchorOpt**: **AnchorOpt** (`method:anchoropt`, `arXiv:2612.25069`) on `task:agent-harness-runtime`. Active plug-in. Backward-localized local runtime controllers inside a fixed loop. BFCL Gemma 4 12B TEST 19.0→30.0; MiniMax M2.5 TEST 42.7→46.7; GEPA composition Granite 4.2-30B 36/84 vs GEPA 30/84 vs AnchorOpt 29/84; τ-bench airline Granite 4.1-30B pass¹ +16.2 / pass⁴ +35.0. Distinct from omp2 / ActiveSaddler / ParetoSaddler / CLIP AnchorOPT 2511.21188. No public code. Does **not** replace omp2.

810. **Looped Delta N-gram**: **Looped Delta N-gram** (`method:looped-delta-ngram`, `arXiv:2612.24932`) on `task:agent-memory`. Active plug-in. Recite-then-answer readout of a forward-written 1–3-gram table on a frozen backbone. Qwen3-8B 499/1307 vs closed-book 21 / full-context 916 (53.4% of full-context memory gain); Bucket-Delta 95.8% vs Mean-Slot 25.0% at 16-round overwrite. Distinct from ACE / Chorus. Code af-74413592/looped-delta-ngram. Does **not** replace ACE.

811. **Sage Evolve**: **Sage Evolve** (`method:sage-evolve`, `arXiv:2612.24800`) on `task:agentic-rsi-routing-posttrain`. Active plug-in. SFT-first RSI plus blackbox Sage Atlas. Sage-Evolve-35B-A3B LongBench v2 66.00 vs Qwen3.5-35B-A3B 58.05 / Base 52.09; MRCR v2 256K 95.84 vs 39.32 / 12.92; Atlas macro 69.94 vs Base 36.03. 24 autonomous iterations. Distinct from NeoHorse-1 / J-Zero / AIDE2. Code InternLM/Sage-Evolve. Does **not** replace NeoHorse-1.

812. **SASR anti-OPD defense** (claim note, no new method): `paper:sasr-opd-defense` (`arXiv:2612.23878`) on `task:student-distillation` / `method:opd`. Student-conditioned OPD supervision can be weakened while keeping teacher top-1; up to −7.26pp student accuracy vs the evaluated SOTA defense. Complements `paper:opd-safety-backdoor` / `paper:native-safety-opd`. Does **not** retarget OPD.

813. **DSD**: **DSD** (`method:dsd`, `arXiv:2612.26111`) on `task:student-distillation`. Active plug-in. Sign-stratified |A_t| keep-mask; ρ=0.4. 1.5B math Avg 35.22 vs vanilla OPD 33.24 (+5.96%) / paper TIDE 33.69 / teacher 34.41; 14B→4B 22.46 vs 22.06. MUST NOT confuse paper TIDE with `method:tide`. Distinct from sparse-opd-supervision / IER-OPD / IDA-OPD. Code baidu-frontier-research/DSD. Does **not** replace OPD.

814. **HPRM**: **HPRM** (`method:hprm`, `arXiv:2612.25436`) on `task:outcome-only-long-horizon-agent-rl`. Active plug-in. Full-trajectory scoring mask. +11.7pp vs sparse / +2.6 BiPRM / +5.7 Causal PRM. Mentions on `task:all-zero-verifier-groups` / `task:token-level-critic-rl`. Distinct from TIPS / VeriGate / BPCO. GitHub WLS04/HPRM empty. Does **not** replace CANOPY.

815. **SkipStop**: **SkipStop** (`method:skipstop`, `arXiv:2612.25461`) on `task:math-code-rl-dense`. Active plug-in. Verifier-free think/stop self-distill from frozen self. Qwen3-8B LoRA 40% fewer tokens than thinking mode at −0.52 acc. Sibling of When2Think / LoCo / AES / LSD. No public code. Does **not** replace CISPO.

816. **NavRSI**: **NavRSI** (`method:navrsi`, `arXiv:2612.25663`) on `task:agent-harness-runtime`. Active plug-in. Evolving Pareto frontier plus NavSkill. Highest HV in 23/30; median +23% HV vs strongest baseline. Mention on `task:agentic-rsi-routing-posttrain`. Distinct from omp2 / ParetoSaddler / AnchorOpt / ActiveSaddler. Code UCSB-AI/NavRSI. Does **not** replace omp2.

817. **Learned Rotations GRPO**: **Learned Rotations GRPO** (`method:learned-rotations-grpo`, `arXiv:2612.25732`) on `task:frontier-rl-posttrain-stack`. Active plug-in. Orthogonal coding bases for low-bandwidth PP-GRPO. 11.46× payload; Qwen2.5-Math-1.5B MATH-500 avg@8 62.4% vs original basis 21.2% vs uncompressed GRPO 63.0%. Distinct from Miles / CoRoll / NeMo-DCR / TIDE / TRACE. No public code. Does **not** replace Miles.

818. **WSP vs GRPO** (claim note, no new method): `paper:wsp-vs-grpo` (`arXiv:2612.25872`) on `task:math-code-rl-dense` / `method:cispo`. WSP is format/termination repair, not a GRPO substitute. On parsed-base questions WSP improves 1/20 settings vs GRPO 12. Constrained decoding matches WSP. Code day333/wsp-vs-grpo. Complements `paper:grpo-vs-rft`. Does **not** retarget CISPO.


---

## 4. Supersedes Edges & Lineage

The knowledge graph encodes the following explicit supersession relationships:
- `muon2` supersedes `muon` and `muon-scalable` (2502.16982) as what to implement.
- `olmo-3` supersedes `olmo-2` (2501.00656) and `tulu3-rlvr` (2411.15124) for open instruct and data recipes.
- `deepseek-v4` supersedes `deepseek-v3` as architecture template; `kimi-k3` remains co-default.
- `cispo` supersedes `dapo` as dense RL default (`dapo` stays as systems paper).
- `sapo` supersedes `gspo` as Qwen MoE/VL algorithm.
- `sao` supersedes `group-GRPO` / `grpo` for agentic async RL.
- `opd` (2604.13016) supersedes `on-policy-distillation` / `gkd` as the distill cite.
- `aqlora-q` supersedes `qlora` as speed/recipe default on 4-bit stack.
- `lr-matters-lora` (2602.04998) supersedes `dora` and `delora` as quality default.
- `scale` (2506.16659) supersedes `galore` for mem-efficient pretrain.
- `sparse-bitnet` (2603.05168) supersedes `bitnet-b158` as the 2026 BitNet line (keep 2B4T as downloadable dense cite).
- `longspike` (2606.12895) supersedes `silif` as SSM-SNN default (`silif` stays speech-neuron).
- `efficienttdmpc` (2605.16692) supersedes `td-mpc2`.
- `dcvc-uf` (2606.04410) supersedes `dcvcrt` as GPU NVC; `mlvc` (2606.28027) supersedes `dcvcrt` as deployable NVC.
- `a2sg` (2606.11236) supersedes static `surrogate-gradient-snn`.
- `sasa` (2606.06333) supersedes `gated-sae` and `standard-sae` vector SAEs.
- `transolver-3` (2602.04940) supersedes `transolver` (2402.02366) and `transolver-pp` (2502.02414) as the industrial mesh default (`transolver` and `transolver-pp` stay active).
- `pi-cvit` (2606.06164) supersedes `pino` (2111.03794) as physics-informed operator default.
- `fourcastnet-3` (2507.12144) supersedes `sfno` (2306.03838) as spherical weather operator default.
- `vista` (2608.28306) improves vanilla OPSD (Zhao et al. 2601.18734) in the privileged-teacher setting (same-size teacher that sees the gold solution). VISTA does not supersede `opd`, `open-mopd`, `opdvr`, `cispo`, or `u-opsd`.
- `j-zero` (2608.26582) is the first-hop for data-free self-evolution covering unverifiable domains. It does not supersede `u-opsd`, `ttpo`, `cispo`, `sapo`, or `sao`. R-Zero / G-Zero are paper baselines, not graph nodes.
- `puro-2b` (2608.27370) is the first-hop for ~1.5-2B consumer-GPU / tight-budget dense pretrain. It does not supersede `muon2`, `olmo-3`, or `quartet-ii`. MuonH is a documented Muon/Muon2-family variant; Muon2's `sota_for` is unchanged.
- `es-reasoning` (2608.27351) is the first-hop for Pass@K / reasoning coverage / no-backward RLVR. It does not supersede `cispo`. GRPO stays retired.
- `bmssp` (2504.17033) supersedes `dijkstra` for directed SSSP *distances* in the comparison-addition model on sparse graphs; Dijkstra remains the practical default and is optimal if the vertex distance *order* is required.
- `opsa` (2608.31046) is the first-hop for teacher-free / label-free on-policy self-adaptation. It does not supersede `cispo`, `opd`, `u-opsd`, `ttpo`, `self-opd`, `vista`, or `j-zero`.
- `nora` (2608.31036) is an active RLVR-stable LoRA upgrade candidate. It does not supersede `lr-matters-lora` as the 24GB quality default.
- `gmts` (2608.30632) is an optional RLVR token-filter plug-in. It does not supersede `cispo`.
- `ra-opd` (2608.27960) is a modular teacher-OPD trajectory filter. It does not supersede `opd` or `opsa`.
- `qwen38-next` (2608.30320) is an adjacent hybrid residual / Qwen-style production architecture recipe. It does not supersede `muon2` or `deepseek-v4` / `kimi-k3`.
- `ce-moe` (2608.28511) is an optional MoE layer-layout niche. It does not supersede `deepseek-v4` / `kimi-k3`.
- `gradcodes` (2608.30908) is the first-hop for fully low-bit code-space fine-tuning. It does not supersede `aqlora-q` or `quartet-ii`.
- `magic` (2504.16430) is the first-hop for `task:training-data-attribution` only (narrow LDS). `bergson` (2606.11660) is the library umbrella and does not supersede MAGIC. Neither retargets CISPO, Muon2, OPD, OLMo-3, factory process, BMSSP, OPSA, or SAE SOTA.
- Agents shelf (`mini-swe-agent`, RLM, FoldGRPO, ACE, MCP, Claude computer-use, single-agent+tools, omp2-harness) does not supersede `sao`, CISPO, Muon2, OPD, OLMo-3, factory, BMSSP, OPSA, SAE, or MAGIC/Bergson. SAO remains SOTA for `task:agentic-async-rl`. `omp2-harness` does not supersede `mini-swe-agent`, CCA, OpenHands, MCP, ACE, FoldGRPO, or RLM.
- `canopy` (2609.01245) is the first-hop for `task:outcome-only-long-horizon-agent-rl` when a programmatic checker exists. It does not supersede `sao`, `foldgrpo`, `cispo`, `mini-swe-agent`, or `omp2-harness`.
- `draco` (2609.04094) is the outcome-blind rubric sibling on that task. It does not supersede `canopy`, `sao`, `cispo`, or `foldgrpo`.
- `opd-one-example` (2609.04172) is a data-efficiency note on OPD. It does not supersede `opd`, `cispo`, `opsa`, `open-mopd`, or `ra-opd`.
- `cliff` (2609.02817) is an active first-mistake process-credit plug-in. It does not supersede `cispo`, `opd`, or `verigate`, and is not a PRM.
- `diem` (2608.29252) is an optional RFT example-reweight plug-in. It does not supersede `cispo` or `gmts`.
- `ida-opd` (2608.29846) is a sampled-token OPD entropy plug-in. It does not supersede `opd`, `cispo`, `opsa`, or `ra-opd`.
- `self-routing` (2609.01422) is an active sample-level GRPO/OPSD router. It does not supersede `cispo` or `opsa`.
- `paper:spurious-advantage-grpo` (2609.04063) is a GRPO/CISPO gotcha (within-group magnitude can reward lucky guesses). SignBalance is not a library method and does not retarget current_sota.
- `gapo` (2609.00444) is an active GRPO/GSPO clip-boundary plug-in. It does not supersede `cispo`.
- `rise` (2609.05295) is an active RLVR-grounded self-extrapolating OPD teacher. It does not supersede `opd`, `cispo`, `opsa`, or `vista`.
- `layer-dropout` (2609.05275) is an active pretrain regularizer. It does not supersede `muon2`.
- `opd-hard-cot-selection` (2609.05198) is a niche hard/long-CoT data-selection finding on OPD. It does not supersede `opd` or `opd-one-example`.
- `pta` (2609.04773) is an active OPKD construction for tool-using agents. It does not supersede `opd`, `cispo`, `canopy`, `sao`, or `foldgrpo`.
- `flowbalance` (2609.03241) is an active verifier-grounded trajectory-balance self-improvement method. It does not supersede `cispo`, `opsa`, `opd`, `vista`, `u-opsd`, `rise`, or `canopy`.
- `tgopd` (2609.02998) is an active prompt-level teacher-reliability gate on OPD. It does not supersede `opd`, `cispo`, `opsa`, `open-mopd`, `ra-opd`, or `ida-opd`.
- `optimizer-memory-schedules` (2609.04577) is active OT-horizon HP guidance. It does not supersede `muon2`. `adana` (2602.05298) is a named optimizer in that study with empty `sota_for`.
- `uno` (2609.04010) is the first-hop for `task:diffusion-augmented-ar` only. It does not supersede `diffusion-opsd`, `self-opd`, `muon2`, or `cispo`.
- `iris` (2609.04304) is the first-hop for `task:web-search-agent-rl` only. It does not supersede `canopy`, `sao`, `mini-swe-agent`, `foldgrpo`, or `cispo`.
- `sparse-opd-supervision` (2609.04565) is an active OPD token-budget plug-in. It does not supersede `opd` or `cispo`.
- `opd-then-rlvr` (2609.04108) is active stacking-order guidance (OPD then RLVR, not joint one-step fusion). It does not supersede `opd`, `cispo`, or `opdvr`.
- `miles` (2609.08368) is the first-hop for `task:frontier-rl-posttrain-stack` only. It does not supersede `poolside-model-factory`, `sao`, `cispo`, `muon2`, or `mini-swe-agent`.
- `neohorse-1` (2609.08183) is the first-hop for `task:agentic-rsi-routing-posttrain` only. It does not supersede `mini-swe-agent`, `sao`, `canopy`, `iris`, `cispo`, or `opd`.
- `thinkprior` (2609.09075) is an active RLVR prompt-selection plug-in. It does not supersede `cispo`, `gapo`, or `verigate`.
- `routeopd` (2609.08337) is an active OPD transport plug-in. It does not supersede `opd`, `ra-opd`, `ida-opd`, or `tgopd`.
- `tv-opd` (2609.08341) is an active OPD stability plug-in. It does not supersede `opd`, `ra-opd`, `tropd`, or `stable-opd`.
- `datpo` (2609.08650) is an active Pass@K tree-rollout sibling. It does not supersede `es-reasoning` or `cispo`.
- `oprd` (2609.08798) is active reverse distillation. It does not supersede `w2s-opd`, `opd`, or `cispo`.
- `ace-moe-peft` (2609.06072) is active MoE PEFT consolidation. Distinct from `ace` (agent memory). It does not supersede `lr-matters-lora`.
- `anlr-lora` (2609.05885) is an active per-rank LR plug-in. It does not supersede `lr-matters-lora` or `nora`.
- `kbbq` (2609.08135) is an active W4A4 noise-law niche. It does not supersede `quartet-ii` or `mxfp4-mi355x`.
- `af1` (2609.06161) is active 1-bit PTQ. It does not supersede `sparse-bitnet` or `scaleq-158`.
- `circuitlens` (2609.07183) is an active RLVR data-selection signal. It does not supersede `cispo`.
- `online-draft-cotrain` (2609.07108) is a niche speculative-draft RL systems path. It does not supersede `miles` or `uno`.
- `dataflex-rl` (2609.06107) is an active negative-result note on RLVR data policies. It does not supersede `cispo` or `thinkprior`. Online MLLM prompt scaffolding is `eps-prompt-scaffolding`, not a DataFlex overturn.
- `moe-sparsity-hp-scaling` (2609.08690) is active MoE LR/batch vs sparsity guidance. It does not supersede `deepseek-v4` or `kimi-k3`.
- `verpo` (2609.06100) is an active privileged-evidence regularizer. It does not supersede `vista` or `cispo`.
- `rpb` (2609.08115) is an active MoE post-train router soft-anchor. It does not supersede `sapo`.
- `rlvr-group-correlation` (2609.06386) is a niche verifier-ICC analysis. It does not supersede `cispo`.
- `opsd-collapse-review` (2608.25936) is a niche OPSD collapse playbook. It does not supersede `vista`, `opsa`, or `cispo`.
- `nsd` (2609.11699) is an active anti-collapse trainer (negative-condition divergence). It does not supersede `vista`, `cispo`, `opd`, or `opsa`.
- `musec` (2609.11655) is an active Muon spectral-clip plug-in. It does not supersede `muon2` or `muonclip-kimi-k2`.
- `nemotron-imo-gold` (2609.10712) is the first hop for `task:olympiad-math-posttrain` only. It does not supersede `cispo` or `nemotron-3-ultra`.
- `ncp-archpreview` (2609.10715) is the experimental first hop for `task:latent-space-lm-pretrain` only. It does not supersede `muon2` or `olmo-3`.
- `harness-onpolicy-correction` (2609.09134) is a niche harness×SFT gotcha. It does not supersede `mini-swe-agent`, `miles`, or `neohorse-1`.
- `partial-reasoning-traces` (2609.07103) is an active SFT-data plug-in. It does not supersede `olmo-3` or `nemotron-cascade-2`.
- `moe-data-repetition` (2609.11917) is a niche MoE repetition gotcha. It does not supersede `deepseek-v4` or `kimi-k3`.
- `t1-terminal-rl` (2609.11042) is an active 122B terminal-MoE recipe on slime. It does not supersede `canopy`, `sao`, or `miles`.
- `smelt` (2609.01343) is the active first hop for `task:compute-matched-moe-looped-pretrain` only. It does not supersede `deepseek-v4`, `kimi-k3`, or `ce-moe`.
- `deepseek-v41-flash` is the first hop for `task:input-heavy-agentic-moe-serving` only (KV-compressed CED serving). It does not supersede `deepseek-v4` or `kimi-k3` as the frontier MoE pretrain co-default, and does not supersede `mini-swe-agent`, `miles`, or `uno`.
- `recurrent-looped-transformer` is the experimental first hop for `task:recurrent-encoder-decoder-lm` only. It does not supersede `muon2`, `ncp-archpreview`, `deepseek-v4` / `kimi-k3`, or `deepseek-v41-flash`.
- `scope-opsd` (2609.12579) is an active Fisher-subspace auxiliary on privileged OPSD. It does not supersede `vista`, `nsd`, `opsa`, `opd`, or `cispo`.
- `mintrl` (2609.12419) is an active sparse-intervention plug-in on dense RLVR. It does not supersede `cispo`, `sapo`, or `sao`.
- `esrl` (2609.13058) is an active MoE rollout-routing explorer. It does not supersede `sapo`.
- `plc-dpo` (2608.30597) is an active noisy-label DPO router. It does not supersede `olmo-3` Dolci or `simpo`.
- `sas` (2609.13141) is the first hop for `task:posttrain-attention-sparsification` only. It does not supersede `rlm`, `mamba-2`, `uno`, or `mini-swe-agent`.
- `tiny-aya-l2-thinker` (2609.10445) is the first hop for `task:multilingual-l2-reasoning-sft` only. It does not supersede `olmo-3`, `nemotron-cascade-2`, or `cispo`.
- `canvasanneal` (2609.13060) is an active discrete-DLM curriculum niche. It does not supersede `diffusion-opsd`, `self-opd`, or `uno`.
- `evors` (2609.12459) is an active open-ended Reward-DAG evolver. It does not supersede `canopy` or `draco`.
- `ddo` (2609.10052) is an active successful-strategy coverage regularizer. It does not supersede `olmo-3`, `simpo`, `canopy`, or `draco`.
- `iso-lora` (2609.12123) is an active optimizer-shape / effective-rank LoRA note. It does not supersede `lr-matters-lora`, `nora`, or `anlr-lora`.
- `eps-prompt-scaffolding` (2609.15051) is the first hop for `task:mllm-rl-prompt-curriculum` only. It does not supersede `orarl`, `dataflex-rl`, `cispo`, `sapo`, `grpo`, `canopy`, or `diem`.
- `ngu` (2609.13443) is an active async adaptive sampler on dense math/code RLVR. It does not supersede `cispo`, `sapo`, `grpo`, `thinkprior`, `diem`, `gmts`, `dataflex-rl`, or `sao`.
- `dco` (2609.13680) is an active drift-budget instruct fine-tune (layer-selective probe). It does not supersede `olmo-3`, `lr-matters-lora`, `nora`, `iso-lora`, `delta-learning`, or `open-mopd`.
- `retireopd` (2609.20784) is an active Adaptive Retirement plug-in on outcome-only agent RL. It does not supersede `canopy`, `sao`, `opd`, `vista`, or `opsa`.
- `when2think` (2609.19671) is an active Think/NoThink length-control plug-in on dense math RLVR. It does not supersede `cispo`.
- `actobs` (2609.20715) is an active observation-token SFT init before GRPO. It does not supersede `sao`, `mini-swe-agent`, or `canopy`.
- `opd-eos` (2609.20511) is a niche OPD length-inflation gotcha plus semantic-class stop. It does not supersede `opd`.
- `sol-pi` (2609.20519) is an active Pi token-efficiency sibling on the harness-runtime task. It does not supersede `omp2-harness`, `mini-swe-agent`, or `neohorse-1`.
- `bias-only-ttrl` (2609.18587) is a niche bias-subspace compression of majority-vote TTRL. It does not supersede `ttpo`.
- `cal-opd` (2609.21619) is an active TSD-calibration plug-in on student distillation. It does not supersede `opd`, `vista`, or `retireopd`.
- `codemidas` (2609.22068) is the active first hop for `task:coding-agent-rl-environment-construction` only. It does not supersede `canopy`, `sao`, `miles`, or `mini-swe-agent`.
- `recreationworld` (2609.22000) is the active first hop for `task:hybrid-computer-use-agent-rl` only. It does not supersede `claude-computer-use`.
- `code2skill` (2609.05571) is an active repository-grounded skill bank on `task:agent-memory`. It does not supersede `ace`.
- `vision-rl2` (2609.19745) is the active first hop for `task:mllm-finegrained-perception-rl` only. It does not supersede `eps-prompt-scaffolding` or `orarl`.
- `ier-opd` (2609.24432) is an active sparse-OPD reliability plug-in on student distillation. It does not supersede `opd`, `cispo`, `sparse-opd-supervision`, `ida-opd`, or `cal-opd`.
- `rrsi` (2609.24972) is an active regularized harness-RSI searcher. It does not supersede `omp2-harness`, `neohorse-1`, `sol-pi`, `mini-swe-agent`, or `harness-onpolicy-correction`.
- `harness-zero` (2609.24974) is the active first hop for `task:harness-distillation` only. It does not supersede `omp2-harness`, `neohorse-1`, `opd`, `open-mopd`, `sao`, or `canopy`.
- `jev-mem` (2609.23986) is an active System-One memory control plane on `task:agent-memory`. It does not supersede `ace` or `code2skill`.
- `critical-state-rl` (2609.24985) is an active multi-turn trainability diagnostic on `task:agentic-async-rl`. It does not supersede `sao`, `canopy`, `cispo`, or `foldgrpo`.
- `bpo` (2609.15987) is an active critic-free PMD candidate on `task:math-code-rl-dense`. It does not supersede `cispo`, `sapo`, or `sao`.
- `fp8-calibrated-clipping` (2609.22870) is an active full-pipeline FP8 clip plug-in on `task:frontier-rl-posttrain-stack`. It does not supersede `miles` or `cispo`.
- `aclarena` (2609.23989) is the active first hop for `task:agent-continual-learning` only. It does not supersede `cispo`, `sao`, `canopy`, `miles`, or `mini-swe-agent`.
- `category-aware-swe-experts` (2609.23377) is the active first hop for `task:swe-agent-category-expert-rl` only. It does not supersede `codemidas`, `sao`, `mini-swe-agent`, or `miles`.
- `aide2` (2609.26457) is an active recursive harness-RSI mention on `task:agent-harness-runtime` and `task:agentic-rsi-routing-posttrain`. It does not supersede `omp2-harness`, `rrsi`, `neohorse-1`, `sol-pi`, or `harness-zero`.
- `pact` (2609.26355) is an active Actor-then-Critic IS plug-in on `task:token-level-critic-rl`. It does not supersede `bpco`, `cispo`, or `sao`.
- `jitmem` (2609.27334) is an active read-time curator on `task:agent-memory`. It does not supersede `ace`, `code2skill`, or `jev-mem`.
- `vhd-play` (2609.27321) is the active first hop for `task:mechanism-grounded-agentic-rl-env` only. It does not supersede `codemidas`, `canopy`, `sao`, `miles`, or `mini-swe-agent`.
- `rewardverse` (2609.22947) is an active video-RM / RGPO plug-in on `task:posttrain-diffusion`. It does not supersede `diffusion-opsd`, `self-opd`, or `orarl`.
- `rufus-air` (2609.29421) is an active open 8-stage post-train recipe on `task:frontier-rl-posttrain-stack`. It does not supersede `miles`, `sao`, or `cispo`.
- `lastopd` (2609.28845) is an active latent-collapse schedule on `task:student-distillation`. It does not supersede `opd`, `open-mopd`, `cal-opd`, or `oprd`.
- `slca-grpo` (2609.29050) is the active first hop for `task:tool-agent-segment-credit` only. It does not supersede `foldgrpo`, `sao`, `pact`, `critical-state-rl`, or `cispo`.
- `s2d-opd` (2609.29142) is an active Direct-OPD JSD keep-mask on `task:student-distillation`. It does not supersede `opd`, `cal-opd`, `ier-opd`, `lastopd`, or `oprd`.
- `mopd-router` (2609.30837) is an active token-level ExpertAlign plug-in on `task:student-distillation`. It does not supersede `open-mopd`, `opd`, `s2d-opd`, `cal-opd`, `ier-opd`, or `lastopd`.
- `dce-srcl` (2609.30652) is an active privileged-teacher co-evolution plug-in on `task:privileged-teacher-opsd`. It does not supersede `vista`, `opd`, `self-opd`, `u-opsd`, `lastopd`, `s2d-opd`, or `open-mopd`.
- `read-lora` (2609.31600) is the active first hop for `task:lora-skill-composition` only. It does not supersede `lr-matters-lora` or `aqlora-q`.
- `dn-mopd` (2609.35347) is an active domain-feedback-scale plug-in on labeled MOPD. It does not supersede `open-mopd` or `mopd-router`.
- `cis-rl` (2609.32444) is an active MoE train–infer mismatch IS plug-in. It does not supersede `cispo`, `sapo`, or `miles`.
- `lspd` (2609.35505) is an active sample-efficient / off-policy OPD plug-in. It does not supersede `opd`.
- `eapo` (2609.33781) is an active entropy×sign exploration-credit plug-in. It does not supersede `cispo` or `cliff`.
- `saki` (2609.36601) is an active coupling-routed teacher-guided OPD plug-in. It does not supersede `opd`, `tropd`, or `routeopd`.
- `graft` (2609.37868) is an active multi-model all-fail salvage plug-in. It does not supersede `cispo`, `verigate`, or `miles`.
- `pmopd` (2609.34605) is an active multi-teacher subspace-protection plug-in. It does not supersede `open-mopd` or `dn-mopd`.
- `scout` (2609.38360) is an active off-policy-teacher OPD plug-in. It does not supersede `opd` or `tropd`.
- `pivotopd` (2609.40285) is an active multi-turn pivotal-mistake OPD plug-in. It does not supersede `canopy` or `opd`.
- `oasis` (2609.37915) is an active privileged-OPSD scale-collapse scaffold plug-in. It does not supersede `vista` or `u-opsd`.
- `lsd` (2609.38854) is an active length-scaling tax mix plug-in. It does not supersede `cispo` or `miles`.
- `hdl` (2609.36864) is an active hindsight-divergence prefix-reuse plug-in. It does not supersede `cispo` or `graft`.
- `ride` (2609.36484) is an active representation-residual distill plug-in. It does not supersede `opd` or `s2d-opd`.
- `duoopd` (2609.33711) is an active joint-outcome multi-task OPD plug-in. It does not supersede `open-mopd` or `pmopd`.
- `actfirst-opd` (2609.36608) is an active act-first multi-turn OPD plug-in. It does not supersede `canopy` or `opd`.
- `corrgrpo` (2609.36820) and `dara` (2610.00574) are dual-active first hops for `task:multi-reward-rlvr` only. They do not supersede `cispo`. GDPO is prior art, not a library node.
- `taco` (2610.02199) is an active full-param FT memory plug-in on `task:full-param-memory-efficient-pretrain`. It does not supersede `scale` or `muon2`.
- `where-opd` (2610.02117) is an active MLLM spatial-hint OPSD plug-in. It does not supersede `vista` or `vision-rl2`.
- `activesaddler` (2610.00906) is an active harness-curriculum plug-in. It does not supersede `omp2-harness`, `rrsi`, `aide2`, `harness-zero`, or `neohorse-1`.
- `carm` (2610.02039) is an active off-policy sequence-mask plug-in. It does not supersede `cispo`, `cis-rl`, or `miles`.
- `n-opsd` (2609.39687) is an active neighborhood-expert privileged-OPSD plug-in. It does not supersede `vista`, `oasis`, or `dce-srcl`.
- `paper:sharpening-tax` (2610.01509) is a Pass@K coverage diagnostic. PTGS is not a library method and does not retarget `es-reasoning` or `cispo`.
- `paper:opd-same-family-scaling` (2609.32722) is an OPD scaling claim note. It does not supersede `opd`.
- `synth` (2609.37891) is the first hop for `task:synthetic-single-stage-pretrain` only. It does not supersede `olmo-3`, `muon2`, or `puro-2b`. Distinct from `hive-synth`.
- `self-play-pretraining` (2609.30063) is the experimental first hop for `task:zero-natural-data-self-play-pretrain` only. It does not supersede `j-zero`, `synth`, or `opsa`.
- `sampling-sft` (2610.02140) is an active SFT-data plug-in on `task:math-code-rl-dense`. It does not supersede `cispo` or `vista`. Vanilla SFT is not this method.
- `muonio` (2610.02705) is an active I/O-layer Muon plug-in on `task:llm-pretraining-optimization`. It does not supersede `muon2`.
- `sf-mopd` (2610.02324) is an active slow/fast multi-teacher OPD plug-in. It does not supersede `open-mopd`.
- `lmopd` (2610.02359) is an active lexicographic multi-objective OPD plug-in. It does not supersede `open-mopd`, `corrgrpo`, or `dara`.
- `latent-mopd` (2610.02381) is an active hidden-state multi-teacher OPD plug-in. It does not supersede `open-mopd`.
- `rp-opd` (2610.02781) is an active rubric-privileged OPD-then-RL plug-in. It does not supersede `opd` or `opd-then-rlvr`.
- `air-opd` (2610.02700) is an active error-to-repair privileged-OPSD plug-in. It does not supersede `vista` or `oasis`.
- `rc-opd` (2610.03515) is an active root-cause-guided OPD plug-in. It does not supersede `vista` or `oasis`.
- `adastep` (2610.03223) is an active per-state step-advantage shrinkage plug-in. It does not supersede `slca-grpo` or `canopy`.
- `ftw` (2610.03361) is an active CEM-style critic-free RFT plug-in on `task:agentic-async-rl`. It does not supersede `sao`.
- `scad` (2610.03372) is an active structured planning/subtask-credit plug-in. It does not supersede `canopy` or `pivotopd`.
- `mesh-learning` (2610.02835) is an active strategy-collapse regularizer on `task:math-code-rl-dense`. It does not supersede `cispo`.
- `tacm` (2610.02404) is an active trained 8K context-management harness on `task:long-context-prompt-offload`. It does not supersede `rlm`.
- `lesser` (2610.03702) is an active output-layer-gradient selection plug-in on `task:training-data-attribution`. It does not supersede `magic`.
- `opsft` (2609.36659) is an active on-policy-direction SFT plug-in on `task:instruct-sft-alignment`. It does not supersede `olmo-3` or `cispo`.
- `metarubric` (2610.02824) is an active learned-rubric RL plug-in. It does not supersede `canopy` or `draco`.
- `paper:opd-gains-collapse` (2610.03185), `paper:on-policy-or-off-policy` (2609.35259), and `paper:divergence-entropy-distillation` (2610.03529) are OPD claim notes. They do not supersede `opd`.
- `paper:probe-the-harness` (2610.02911) is a stale-data RL harness checklist. SAN is not a library method and does not retarget `cis-rl`, `carm`, or `sao`.
- `orca` (2610.06116) is an active Muon-family spectral-regularizer plug-in. It does not supersede `muon2`.
- `expertmuon-compass` (2610.04140) is an active per-expert Muon step-size plug-in. It does not supersede `muon2` or `muonclip-kimi-k2`.
- `clean` (2610.04204) is an active Nyström-SOAP memory plug-in. It does not supersede `soap`, `soap-muon-scale`, `muon2`, or `scale`.
- `dga-muon` (2610.06578) is an active NorMuon-geometry plug-in. It does not supersede `muon2` or `sf-normuon`.
- `repeated-token-worth` (2610.05591) and `repetition-count-selection` (2610.05126) are dual-active first hops for `task:data-constrained-pretrain` only. They do not supersede `olmo-3`, `muon2`, or `moe-data-repetition`.
- `looped-models-done-right` (2610.06833) is an active Huginn-style fixed-point loop plug-in. It does not supersede `recurrent-looped-transformer` or `smelt`.
- `resopd` (2610.04882) is an active sparse-payload reverse-KL plug-in. It does not supersede `opd` or `sparse-opd-supervision`.
- `flash-opd` (2610.06105) is an active adaptive-horizon OPD plug-in. It does not supersede `opd`.
- `prep-opd` (2610.04950) is an active prepare-then-freeze teacher plug-in. It does not supersede `opd` or `scout`.
- `diffgate` (2610.04596) is an active difficulty-gated OPD+GRPO plug-in. It does not supersede `opd`, `opd-then-rlvr`, or `cispo`.
- `oppd` (2610.06804) is an active sequence-level power-distillation plug-in. It does not supersede `opd` or `cispo`.
- `e2-opsd` (2610.05048) and `og-opsd` (2610.05070) are active OPSD-stability plug-ins. They do not supersede `vista` or `u-opsd`.
- `off-policy-grafting` (2610.05872) is an active continual-learning merge plug-in. Distinct from `graft`. It does not supersede `aclarena`.
- `thundersyncrl` (2610.05935) is an active no-staleness gradient/rollout overlap plug-in. It does not supersede `sao` or `miles`.
- `logra` (2610.06647) is an active RL-memory sketch plug-in. It does not supersede `cispo` or `scale`.
- `exppo` (2610.04011) is an active exploration-preserving advantage-shaping plug-in. It does not supersede `cispo`.
- `mend` (2610.05954) is an active flow proximal-velocity-matching plug-in. It does not supersede `diffusion-opsd` or `self-opd`.
- `onepo` (2610.05966) is an active RL-only domain-adaptation plug-in. It does not supersede `olmo-3` or `cispo`.
- `paper:rethink-mopd` (2610.04272) is a multi-teacher training-design caveat. It does not supersede `open-mopd`.
- `cross-tokenizer-opd` (2610.08448) is the active first hop for `task:cross-tokenizer-opd` only. It does not supersede `opd`.
- `trace` (2610.07767) and `triage` (2610.07043) are dual-active first hops for `task:fp4-rl-train-rollout-alignment` only. They do not supersede `quartet-ii`.
- `nemo-dcr` (2610.08430) is an active delta-compressed weight-sync plug-in. It does not supersede `miles`.
- `np-opd` (2610.07874) is an active negative-policy OPD plug-in. Related to `nsd`. It does not supersede `opd` or `nsd`.
- `adam-beta-cubic` (2610.08624) is an active Adam shared-β HP plug-in. It does not supersede `muon2` or `adamw-optimizer`.
- `bulkboost` (2610.07497) is an active two-band Muon spectral-reweight plug-in. It does not supersede `muon2`.
- `drmoet` (2610.07207) is an active DRO MoE load-balancing plug-in. It does not supersede `deepseek-v4` or `kimi-k3`.
- `hierarchical-moe-routing-control` (2610.07332) is an active agentic MoE routing plug-in. It does not supersede `sapo`, `esrl`, `rpb`, or `canopy`.
- `fc-swe` (2610.07898) is an active failure-conditioned SWE RL plug-in. It does not supersede `category-aware-swe-experts`.
- `rgpo` (2610.07342) is an active rationale-scaffolding plug-in; `paper:ga-grpo` (2610.06861) is the theory sibling. They do not supersede `cispo`.
- `privileged-context-drift` (2610.07842) is a niche OPSD evidence card. It does not supersede `vista` or `u-opsd`.
- `paper:opd-safety-backdoor` (2610.07654) is an OPD-for-safety caution. It does not supersede `opd`.
- `a2d` (2610.08108) is the active first hop for `task:diffusion-lm-ar-delta-recycle` only. It does not supersede `diffusion-opsd`, `self-opd`, or `canvasanneal`.
- `maskerade` (2610.07809) is the active first hop for `task:dense-to-moe-upcycling` only. It does not supersede `deepseek-v4` or `kimi-k3`.
- `dart-es` (2610.06993) is an active ES reweight/replay plug-in. It does not supersede `es-reasoning` or `cispo`.
- `metaopd` (2610.11989) is an active bilevel OPD token-weight plug-in. It does not supersede `opd` or `ier-opd`.
- `dial-opd` (2610.11659) is an active probability-space OPD keep-mask. It does not supersede `opd`.
- `semi-opd` (2610.11291) is an active offline-init OPD rollout plug-in. It does not supersede `opd` or `lspd`.
- `delta-mopd` (2610.10460) is an active teacher-minus-base MOPD plug-in. It does not supersede `open-mopd`.
- `grpodropout` (2610.11854) is an active GRPO-family easy-positive dropout plug-in. It does not supersede `cispo`.
- `expdis` (2610.10536) is an active explorer/distill split plug-in. It does not supersede `cispo` or `exppo`.
- `scapo` (2609.40360) is an active semifactual token-credit plug-in. It does not supersede `cispo` or `cliff`.
- `respo` (2609.35433) is an active off-policy sequence-kernel plug-in. It does not supersede `cispo` or `carm`.
- `srd` (2610.08077) is an active silent-group hindsight-to-foresight plug-in. It does not supersede `cispo`, `verigate`, or `vista`.
- `klpo` (2610.08963) is an active sampler-anchored KL least-squares plug-in. It does not supersede `sao`.
- `copc` (2610.09597) is an active coupled policy/advantage staleness plug-in. It does not supersede `sao`.
- `zip-sr` (2610.12444) is an active 4-bit AdamW-state quantization plug-in. It does not supersede `muon2`, `scale`, or `taco`.
- `spectrally-targeted-muon` (2610.10965) is an active thresholded Muon orthogonalization plug-in. It does not supersede `muon2`, `bulkboost`, or `musec`.
- `sapd` (2610.09665) is an active rollout-free privileged step-distill plug-in. It does not supersede `vista` or `opd`.
- `onlineqat` (2610.09346) is an active ultra-low-bit QAT-recovery plug-in. It does not supersede `gradcodes`, `opd`, or `quartet-ii`.
- `mimo-v26` (2610.11959) is an active scaled omni-modal RL playbook. It does not supersede `miles`, `rufus-air`, or `sao`.
- `paper:opd-vanishing-signals` (2610.11247) and `paper:opd-skill-not-knowledge` (2610.09639) are OPD claim notes. They do not supersede `opd`.
- `diffusionart` (2610.12572) is an active aggregation-first diffusion RL plug-in. It does not supersede `diffusion-opsd`, `self-opd`, or `mend`.
- `cast` (2610.13257) is an active cross-tokenizer chunk-credit plug-in. It does not supersede `cross-tokenizer-opd` or `opd`.
- `state-opd` (2610.13238) is an active multi-turn state-grounded OPD plug-in. It does not supersede `canopy`, `opd`, `pivotopd`, or `actfirst-opd`.
- `rpd-opd` (2610.13205) is an active relative-Δπ OPD transfer plug-in. It does not supersede `opd`.
- `synthself` (2610.13113) is an active small-model synthetic SDFT plug-in. It does not supersede `aclarena` or `opd`.
- `s3r` (2610.13202) is an active sparse-draft / dense-verify RL rollout plug-in. It does not supersede `miles` or `cispo`.
- `mcgpo` (2610.13755) is an active matched-context GPO plug-in. It does not supersede `canopy` or `sao`.
- `softwaregym` (2610.12611) is an active synthesized GUI env factory. It does not supersede `recreationworld` or `claude-computer-use`.
- `programgym` (2610.13395) is an active from-scratch program-reproduction gym. It does not supersede `codemidas` or `mini-swe-agent`.
- `agenttune` (2610.13335) is an active tool-agent lifecycle library. It does not supersede `sao` or `miles`.
- `tapo` (2610.13020) is an active trajectory state-distribution plug-in. It does not supersede `cispo`.
- `gppo` (2610.13015) is an active f-divergence PPO geometry plug-in. It does not supersede `cispo`.
- `dualquant` (2610.13767) is an active calibration-free W+A PTQ plug-in. It does not supersede `quartet-ii`, `kbbq`, or `aqlora-q`.
- `staple` (2610.12599) is an active static sparse embedding-upcycle plug-in. It does not supersede `maskerade` or `deepseek-v4` / `kimi-k3`.
- `treehca` (2610.12828) is an active hindsight-guided tree-credit plug-in. It does not supersede `canopy` or `pact`.
- `cv-opd` (2610.13264) is an active contrastive VLM OPD plug-in. It does not supersede `opd` or `where-opd`.
- `cc-opsd` (2610.13744) is an active critique-conditioned privileged OPSD plug-in. It does not supersede `vista` or `srd`.
- `reharness` (2610.12668) is an active recurrent textual CL harness. It does not supersede `aclarena`, `ace`, or `omp2-harness`.
- `cbpo` (2610.12830) is an active unified demo+rollout regression plug-in. It does not supersede `cispo`.
- `magicbeanstalk` (2610.12659) is an active recursive zero-advantage synthesis plug-in. It does not supersede `cispo`, `verigate`, or `srd`.
- `ppo-fp16` (2610.13306) is an active half-precision control-PPO plug-in. It does not supersede `efficienttdmpc`.
- `soloq` (2610.07121) is an active calibration-free dLLM PTQ plug-in. It does not supersede `quartet-ii` or `a2d`.
- `tips` (2609.36641) is an active outcome-trained generative PRM. It does not supersede `verigate`, `srd`, or `cispo`.
- `elr` (2610.12582) is the active first hop for `task:elastic-depth-looped-lm` only. It does not supersede `looped-models-done-right` or `smelt`.
- `msar` (2610.13630) is an active residual-topology plug-in. It does not supersede `muon2`, `attnres`, or `mhc`.
- `branchopd` (2610.13481) is an active branch-and-resample OPD plug-in. It does not supersede `opd` or `canopy`.
- `semicat` (2610.13834) is the experimental first hop for `task:continuous-diffusion-lm-pretrain` only. It does not supersede `a2d` or `canvasanneal`.
- `terminalhorizon` (2610.13166) is an active terminal-agent data-engine plug-in. It does not supersede `codemidas` or `t1-terminal-rl`.
- `ugpc` (2610.12933) is an active CoT-SFT contraction plug-in. It does not supersede `opd`.
- `saver` (2610.10893) is an active dense/sparse paired-view video RL plug-in. It does not supersede `orarl`.
- `d2r` (2610.13816) is an active frozen-policy continual-control plug-in. It does not supersede `efficienttdmpc`.
- `representation-guidance` (2610.12978) is the active first hop for `task:pixel-diffusion-pretrain` only. It does not supersede `diffusion-opsd` or `self-opd`.
- `replayssm` (2610.13778) is an active hybrid-SSM decode-buffer plug-in. It does not supersede `mamba-2` or `deepseek-v41-flash`.
- `specialists-learn-faster` (2610.13835) is an active data-ordering plug-in. It does not supersede `olmo-3` or `aclarena`.
- `latentgrm` (2610.09788) is an active latent generative-RM plug-in. It does not supersede `cispo` or `sapo`.
- `paper:massive-activation-lifecycle` (2610.00423) is a pretrain massive-activation gotcha. It does not supersede `muon2`.
- `paper:llm-abstention` (2610.13821) is an RL-abstention claim note. It does not supersede `cispo`.
- `paper:randomized-momentum-transport` (2610.13789) is a low-priority Muon-rate theory note. It does not supersede `muon2`.
- `mixed-precision-scaling` (2610.17637) is an active quantized-pretrain mixed-precision law. It does not supersede `quartet-ii`.
- `multimodal-data-mixtures` (2610.14423, NeurIPS 2026 spotlight) is an active multimodal mix-ratio law. It does not supersede `olmo-3`.
- `scaling-repeated-data` (2610.15965) is an active multi-epoch batch/regularization plug-in. It does not supersede `repeated-token-worth`, `repetition-count-selection`, or `olmo-3`.
- `monarch-muon` (2610.17429) is an active structure-aware Muon plug-in on Monarch-factored weights. It does not supersede `muon2`.
- `shell-elastic` (2610.15124) is an active nested width-elastic supernet plug-in. It does not supersede `muon2` or `elr`.
- `kv4-rl` (2610.14448) is an active INT4-KV async RLVR rollout plug-in. It does not supersede `trace` or `triage`.
- `tetpo` (2610.14440) is an active target-ESS tempered IS plug-in. It does not supersede `sao` or `cispo`.
- `tppo` (2610.16794) is an active cumulative log-odds critic plug-in. It does not supersede `bpco` or `pact`.
- `vsr` (2610.15888) is an active Neyman prefix-resampling plug-in. Distinct from `ngu` / `thinkprior`. It does not supersede `cispo`.
- `prorubric` (2609.38847) is an active protocol-level rubric grouping plug-in. It does not supersede `canopy`, `draco`, or `metarubric`.
- `reterm` (2610.18484) is an active failure-state recovery-fork plug-in. It does not supersede `codemidas`, `t1-terminal-rl`, or `terminalhorizon`.
- `justopd` (2610.17397) is an active AR→dLLM on-policy distillation plug-in. It does not supersede `a2d` or `opd`.
- `pr-opd` (2609.36642) is an active hidden-state privileged OPSD plug-in. PreSO (`arXiv:2610.14001`) is related work only. It does not supersede `vista`.
- `vrsd` (2610.16354) is an active verbal-regularization privileged OPSD plug-in. It does not supersede `vista` or `nsd`.
- `dt-lora` (2610.17730) is an active dynamic-tangent LoRA plug-in. It does not supersede `lr-matters-lora`.
- `paper:dlm-ar-compute-gap` (2610.17590) revisits the 16× DLM-vs-AR compute gap under exact likelihood. It does not retarget `semicat` or `a2d`.
- `paper:two-clocks-rlvr` (2610.18853) is an RLVR rollout-batch vs sqrt-LR gotcha. It does not supersede `cispo`.
- `paper:self-distillation-ood` (2610.18613) is a negative-result OOD caveat on SDPO/OPSD. It does not retarget `vista`.
- `paper:opd-failure-problems` (2610.18011) is an OPD all-fail-prompt gotcha. It does not supersede `opd`.
- `paper:thinking-leakage` (2610.14270) is a NO-THINK RL vs THINK-baseline gotcha. It does not supersede `cispo`.
- `cast-ssc` (2610.19761) is an active AdamW history-adaptive spectral-clip plug-in. Distinct from `cast` (OPD). It does not supersede `muon2` or `musec`.
- `muon-lh-rl` (2610.20256) is an active async single-rollout Muon+IS plug-in. It does not supersede `sao`.
- `rlvr-momentum` (2610.20413) is an active RLVR AdamW β-scaling plug-in. It does not supersede `cispo`.
- `pmrc` (2610.19844) is an active residual-correction subspace plug-in. It does not supersede `scale`.
- `pa1-opd` (2610.19601) is an active prefix-augmented OPD plug-in for continued pretrain. It does not supersede `opd`.
- `road-mopd` (2610.13521) is an active cross-teacher-guarding MOPD plug-in. It does not supersede `open-mopd`.
- `criticopd` (2610.20572) is an active critique-rewrite-score OPD plug-in. Distinct from `cc-opsd`. It does not supersede `opd`.
- `actionopd` (2610.19820) is an active action-level OPD plug-in. It does not supersede `opd` or `canopy`.
- `latentloop` (2610.19975) is an active asymmetric-visit looped-MoE plug-in. It does not supersede `smelt`.
- `hp-rlvr` (2610.20497) is an active single-rollout hindsight-JSD plug-in. Distinct from `hdl`. It does not supersede `cispo`.
- `spectral-moe` (2610.19232) is an active dense-to-MoE spectral-utilization plug-in. It does not supersede `maskerade`.
- `regra` (2610.19700) is an active residual-gradient LoRA plug-in. Distinct from `dt-lora`. It does not supersede `lr-matters-lora`.
- `forkgrpo` (2610.19408) is an active dLLM entropy-fork RL plug-in. It does not supersede `a2d`, `justopd`, or `canvasanneal`.
- `paper:muon-ns-bias` (2610.20112) is a Muon finite-NS implicit-bias gotcha. It does not retarget `muon2`.
- `paper:agentic-self-distill-reality` (2610.19789) is a negative-result note on self-distill vs GRPO for agents. It does not retarget `canopy`.
- `paper:opd-teacher-advantage` (2610.19145) is an OPD teacher-advantage localization note. It does not supersede `opd`.
- `waypoint-opd` (2610.21601) is an active gated policy-shift OPD plug-in. Distinct from `rpd-opd`. It does not supersede `opd`, `open-mopd`, or `justopd`.
- `mosaic` (2610.22174) is an active multi-session agentic RL plug-in. It does not supersede `sao`.
- `mrtpo` (2610.21439) is an active reward-specific token-credit plug-in. It does not supersede `corrgrpo` or `dara`.
- `mmsearch-opd` (2610.22240) is an active multimodal search OPD plug-in. It does not supersede `iris` or `opd`.
- `scope-t2i` (2610.22264) is an active T2I span-pooled GRPO plug-in. Distinct from `scope-opsd`. It does not supersede `diffusion-opsd` or `self-opd`.
- `terminal-rsi` (2610.22192) is an active terminal-agent RSI plug-in. It does not supersede `omp2-harness` or `rrsi`.
- `rpo` (2610.22282) is an active attention-routing diffusion RL plug-in. Distinct from skipped 2610.17767. It does not supersede `diffusionart` or `mend`.
- `training-free-opd` (2610.22236) is an active forward-only specialist-fusion plug-in. It does not supersede `opd`.
- `scoped` (2610.22217) is an active skill-decoupled VLM OPD plug-in. It does not supersede `opd` or `open-mopd`.
- `autosft` (2610.22194) is an active SFT data-research agent. It does not supersede `olmo-3`.
- `sero` (2610.19397) is an active executable-oracle-continuation plug-in. It does not supersede `canopy`.
- `eden` (2610.16105) is an active embedding-space exploration plug-in. It does not supersede `cispo`.
- `mai-gym` (2610.20939) is an active mocked-app GUI RL platform. It does not supersede `recreationworld` or `claude-computer-use`.
- `opengcua` (2610.22200) is an active open generalist CUA stack. It does not supersede `claude-computer-use`.
- `harness-rsi` (2610.18813) is an active formal Harness RSI note. It does not supersede `omp2-harness`, `rrsi`, or `aide2`.
- `flashmask-3` (2610.17901) is an active mask-aware attention kernel. It does not supersede `muon2`.
- `lct` (2610.22179) is an active lossless train-tensor plug-in. It does not supersede `scale`.
- `paper:score-centering-pg` (2610.22263) is a regularized-IS centering gotcha. It does not retarget `cispo`.
- `swe-at-scale` (2610.21359) is an active SWE issue-synthesis plug-in. It does not supersede `codemidas` or `mini-swe-agent`.
- `os-helix` (2610.22234) is an active native GUI+code CUA. Distinct from `opengcua`. It does not supersede `recreationworld` or `claude-computer-use`.
- `gr-opd` (2610.23042) is an active group-relative sequence-credit OPD plug-in. It does not supersede `opd`.
- `treeopsd` (2610.23181) is an active tree-aware posterior self-distill plug-in. It does not supersede `canopy` or `treehca`.
- `moevolve` (2610.23185) is an active MoE bidirectional OPD plug-in. It does not supersede `sapo` or `opd`.
- `self-hpo` (2610.22791) is an active alternating harness-policy RSI plug-in. It does not supersede `omp2-harness`, `harness-rsi`, or `aide2`.
- `bmuon` (2610.23571) is an active structured-prune Muon geometry plug-in. It does not supersede `muon2`.
- `ccr` (2610.22887) is an active short-window concurrent RLVR plug-in. It does not supersede `cispo`.
- `simopd` (2610.23306) is an active relational similarity OPD plug-in. It does not supersede `opd` or `ride`.
- `opmd` (2610.14022) is an active mechanism-level OPD plug-in. It does not supersede `opd`, `ride`, or `latent-mopd`.
- `multiagent-opd` (2610.23234) is an active hierarchical team OPD plug-in. It does not supersede `opd` or `single-agent-plus-tools`.
- `gca` (2610.23148) is an active grounded search-credit plug-in. It does not supersede `iris` or `canopy`.
- `discoveryrsi` (2610.23839) is an active hypothesis RSI plug-in. It does not supersede `omp2-harness`, `terminal-rsi`, or `harness-rsi`.
- `ori` (2610.22794) is an active streaming k-PCA low-rank plug-in. It does not supersede `scale` or `pmrc`.
- `led` (2610.23122) is an active MDM lookahead-edit SFT plug-in. It does not supersede `a2d`, `justopd`, or `canvasanneal`.
- `metacurate` (2610.23134) is an active evolving SWE-filter plug-in. It does not supersede `olmo-3`, `autosft`, or `swe-at-scale`.
- `openmobile-2` (2610.14157) is an active scalable mobile-gym plug-in. It does not supersede `recreationworld`, `claude-computer-use`, or `mai-gym`.
- `mlexpert` (2610.22344) is an active MLE windowed-interaction RL plug-in. It does not supersede `sao` or `canopy`.
- `sigma-delta-sampler` (2610.22621) is an active MatMul-free discrete-weight plug-in. It does not supersede `sparse-bitnet` or `scaleq-158`.
- `lean4-agentic-rl` (2610.22448) is an active Lean4 process-reward agent RL plug-in. It does not supersede `canopy` or `terminal-rsi`.
- `schedule-free-diffusion` (2610.22945) is an active Schedule-Free diffusion optimizer plug-in. It does not supersede `representation-guidance` or `diffusion-opsd`.
- `topa` (2610.22883) is an active block-wise Toeplitz PEFT plug-in. It does not supersede `lr-matters-lora`.
- `market-posttrain` (2610.22322) is an active market-based swarm post-train plug-in. It does not supersede `single-agent-plus-tools` or `sao`.
- `paper:looped-models-done-right-i` (2610.23036) is Part I of the Huginn-style looped-LM card. It does not retarget `recurrent-looped-transformer` or `smelt`.
- `paper:optimizer-switch-cost` (2610.22650) is an optimizer-stage mismatch gotcha. It does not retarget `muon2`.
- `paper:rank-noise-baseline` (2610.22438) is a LoRA rank-measure gotcha. It does not retarget `lr-matters-lora`.
- `paper:progressive-misalignment` (2610.22467) is a recursive self-distill safety gotcha. It does not retarget `vista`, `opd`, or `rrsi`.
- `paper:posttrain-cue-routing` (2610.22937) is a post-train cue-routing gotcha. It does not retarget `olmo-3`.
- `paper:privileged-pi-effectiveness` (2610.22512) is a privileged-context selection gotcha. It does not retarget `vista`.
- `polar-switch` (2610.26742) is an active Muon orthogonalization plug-in. It does not supersede `muon2`.
- `t-muon` (2610.24938) is an active t-SVD Muon plug-in. It does not supersede `muon2`.
- `adampm` (2610.24598) is an active Adam second-moment pooling plug-in. It does not supersede `scale` or `muon2`.
- `minite` (2610.23928) is an active native NVFP4 RL execution plug-in. Dual-active with TRACE/TRIAGE. It does not supersede `quartet-ii`.
- `nvfp4-pretrain-recipe` (2610.24343) is an active NVFP4 pretrain-ingredient plug-in. It does not supersede `quartet-ii`.
- `pact-nvfp4-lora` (2610.25048) is an active NVFP4 consumer-GPU LoRA plug-in. Distinct from `pact`. It does not supersede `aqlora-q`.
- `agentic-rl-data-scaling` (2610.23946) is an active env/task/trajectory allocation plug-in. It does not supersede `codemidas` or `canopy`.
- `tar-rlvr` (2610.24236) is an active RLVR diversity-replay plug-in. It does not supersede `cispo` or `expdis`.
- `spod` (2610.25034) is an active success-preserving agentic OPD plug-in. It does not supersede `opd` or `canopy`.
- `toolopd` (2610.25693) is an active credit-aware tool-use OPD plug-in. It does not supersede `opd` or `slca-grpo`.
- `cd-opd` (2610.25359) is an active digest-takeover OPD plug-in. It does not supersede `opd` or `branchopd`.
- `arctic-swe` (2610.24914) is an active async SWE co-design plug-in. It does not supersede `sao`, `miles`, or `mini-swe-agent`.
- `harnessrl` (2610.26426) is an active JIT rubric-harness plug-in. It does not supersede `omp2-harness` or `canopy`.
- `echo-mtp` (2610.24766) is an active backbone MTP self-recursion plug-in. It does not supersede `uno`.
- `framegrpo` (2610.26022) is an active multi-frame video GRPO plug-in. It does not supersede `orarl`.
- `eg-grpo` (2610.25269) is an active evidence-claim search-credit plug-in. It does not supersede `iris` or `gca`.
- `loop-opd` (2610.25679) is an active iterative prune+OPD-recovery plug-in. It does not supersede `opd`.
- `dfr` (2610.24897) is an active distributional diffusion/flow FT plug-in. It does not supersede `diffusion-opsd`, `self-opd`, or `mend`.
- `bridged-self-distill` (2610.26397) is an active missing-logp self-teacher plug-in. It does not supersede `opd` or `cross-tokenizer-opd`.
- `probe-po` (2610.24515) is an active sparse-probe GRPO-credit plug-in. It does not supersede `cispo` or `bpco`.
- `paper:opdarena` (2610.25651) is an OPD teacher-source forgetting gotcha. It does not retarget `opd`.
- `paper:what-rl-brings` (2610.24663) is an RLVR sparse-decision gotcha. It does not retarget `cispo`.
- `paper:grpo-vs-rft` (2610.25812) is a GRPO-vs-RFT controlled-comparison gotcha. It does not retarget `cispo`.
- `paper:off-policy-pg-anatomy` (2610.25725) is an off-policy PG consistency gotcha. It does not retarget `cispo`.
- `ca-mopd` (2610.26950) is an active capability-gap multi-teacher OPD plug-in. Paper Open-MOPD is not the library 83.4% bake-off. It does not supersede `open-mopd` or `opd`.
- `ase` (2610.27012) is an active activation-space RLVR exploration plug-in. It does not supersede `cispo` or `eden`.
- `ask-to-distill` (2610.27450) is an active OPD prompt-synthesis plug-in. It does not supersede `opd`.
- `projected-distillation` (2610.27467) is an active near-on-policy correction plug-in. It does not supersede `opd`.
- `rsd` (2610.27495) is an active privileged retrospective self-distill plug-in. It does not supersede `vista`.
- `optd` (2610.28048) is an active layer-transition OPD plug-in. It does not supersede `opd`.
- `ap-opd` (2610.28194) is an active penalty-jump OPD pullback plug-in. It does not supersede `opd`.
- `r2s` (2610.28586) is an active reward-free teacher-repair OPD plug-in. It does not supersede `opd`.
- `hymuon` (2610.27674) is an active hybrid-momentum Muon plug-in. It does not supersede `muon2`.
- `e8-qat` (2610.27699) is an active 2-bit E8 lattice QAT plug-in. It does not supersede `gradcodes`.
- `mupace` (2610.28072) is an active Muon-LoRA pacing plug-in. It does not supersede `lr-matters-lora`.
- `riseharness` (2610.27435) is an active frozen-weight terminal harness-RSI plug-in. It does not supersede `omp2-harness`.
- `mad-rsi` (2610.28201) is an active model-as-data harness-RSI plug-in. It does not supersede `omp2-harness`.
- `falca` (2610.28361) is an active propose-falsify deep-search RL plug-in. It does not supersede `iris`.
- `self-credit` (2610.28388) is an active intra-group citation-credit plug-in. It does not supersede `canopy`.
- `trajevolve` (2610.28060) is an active hindsight trajectory-evolution plug-in. It does not supersede `canopy`.
- `atomsd` (2610.26926) is an active procedural-atom agent self-distill plug-in. It does not supersede `canopy`.
- `par` (2610.27628) is an active progress-aligned recurrence plug-in. It does not supersede `recurrent-looped-transformer`.
- `lafa` (2610.28559) is an active blockwise flow-LM plug-in. It does not supersede `semicat`.
- `dstill` (2610.27379) is an active block-diffusion draft-distill plug-in. It does not supersede `uno`.
- `sparlax` (2610.27220) is an active soft-CoT sparse-RL plug-in. It does not supersede `cispo`.
- `kronlstm` (2610.26834) is an active Kronecker-delta linear-attention plug-in. It does not supersede `mamba-2`.
- `d-pal` (2610.28355) is an active acceptance-weighted speculative-decoding plug-in. It does not supersede `uno`.
- `paper:harness-elicitation-expansion` (2610.27889) is a harness-RSI elicitation vs expansion gotcha. It does not retarget `omp2-harness`.
- `paper:dpo-hp-landscape` (2610.27895) is a DPO hyperparameter-transfer gotcha. It does not retarget `olmo-3`.
- `paper:reward-misspecification-cot` (2610.28303) is an RLVR CoT-monitorability gotcha. It does not retarget `cispo`.
- `paper:native-safety-opd` (2610.27555) is a native-safety OPD reuse note. It does not retarget `opd`.
- `paper:muon-constant-step` (2610.27747) is a constant-step Muon regime gotcha. It does not retarget `muon2`.
- `reapo` (2610.28770) is an active retry-aware RLVR plug-in. It does not supersede `cispo`.
- `csd` (2610.28895) is an active common-support cross-tokenizer distill plug-in. It does not supersede `cross-tokenizer-opd` or `opd`.
- `teachback` (2610.29167) is an active bidirectional privileged-OPSD plug-in. It does not supersede `vista`.
- `flat-rlvr` (2610.29281) is an active sharpness-aware RLVR plug-in. It does not supersede `cispo`.
- `epic` (2610.29999) is an active prefix reverse-KL clip plug-in. It does not supersede `cispo` or `sapo`.
- `cord` (2610.29965) is an active conflict-aware RL+distill projection plug-in. It does not supersede `opd` or `canopy`.
- `spare-moe` (2610.29662) is an active training-free routing-entropy MoE prune plug-in. It does not supersede `deepseek-v4` or `kimi-k3`.
- `right-on-q` (2610.29378) is an active on-policy trajectory QAT plug-in. It does not supersede `gradcodes` or `onlineqat`.
- `normtune` (2610.29134) is an active norm-guided PEFT plug-in. It does not supersede `lr-matters-lora`.
- `harness-scaling` (2610.29458) is an active factorial harness-space RL plug-in. It does not supersede `neohorse-1` or `sao`.
- `bird-rl` (2610.29426) is an active stateful SQL agentic-RL plug-in. It does not supersede `sao` or `codemidas`.
- `empo` (2610.29427) is an active effect-level IS plug-in. It does not supersede `canopy`.
- `brace` (2610.28785) is an active MCP rollout-budget plug-in. It does not supersede `sao`.
- `longzero` (2610.30132) is an active zero-data long-context RL plug-in. It does not supersede `j-zero`.
- `law` (2610.30068) is an active pure self-conditioning continuous-DLM plug-in. It does not supersede `semicat`.
- `pace` (2610.29545) is an active periodic 4-bit recurrent-state plug-in. It does not supersede `mamba-2`.
- `uni-mem` (2610.29671) is an active construction+retrieval memory-RL plug-in. It does not supersede `ace`.
- `monitorability-trainable` (2610.29734) is an active CoT-monitorability post-train plug-in. It does not supersede `cispo`.
- `ssr` (2610.28815) is an active harness-evolution evidence-search plug-in. It does not supersede `omp2-harness`.
- `doobpo` (2610.28990) is an active likelihood-free diffusion/flow RL plug-in. It does not supersede `diffusion-opsd` or `self-opd`.
- `flashnext-rl` (2610.28998) is an active Flash-Next SWE RL systems plug-in. It does not supersede `miles` or `sao`.
- `traceforge` (2610.29680) is an active family-native trace-regeneration plug-in. It does not supersede `opd`.
- `paper:simhack` (2610.28707) is a reward-hacking onset gotcha. It does not retarget `cispo`.
- `paper:muon-hessian-ortho` (2610.28975) is a Muon Hessian-structure note. It does not retarget `muon2`.
- `paper:echo-vocab-collapse` (2610.29410) is a DPO-family vocab-collapse gotcha. Distinct from `echo-mtp`. It does not retarget `olmo-3`.
- `paper:data-lr-schedules` (2610.29348) is a joint data-mix / LR-schedule gotcha. It does not retarget `muon2`.
- `paper:lccp-scaling` (2610.29352) is a long-context CPT token-budget gotcha. It does not retarget `muon2`.
- `paper:target-regeneration` (2610.29013) is a speculative-draft evaluation gotcha. It does not retarget `uno`.
- `paper:sparsity-24-vs-quant` (2610.28947) is a 2:4 vs next-lower-precision gotcha. It does not retarget `quartet-ii`.
- `paper:truncated-backprop-looped` (2610.28871) is a looped-LM TBPTT gotcha. It does not retarget `recurrent-looped-transformer` or `looped-models-done-right`.
- `paper:on-policy-audit-collapse` (2610.29029) is a component-verifier audit gotcha. It does not retarget `cispo`.
- `gift` (2610.30796) is an active distill+RL token-filter plug-in. It does not supersede `opd` or `cispo`.
- `moer` (2610.30873) is an active mix-policy expert-prefix plug-in. It does not supersede `cispo`.
- `aopd` (2610.31563) is an active advantage-gated OPD plug-in. It does not supersede `opd`.
- `edit-opd` (2610.30231) is an active minimal-edit VLM OPD plug-in. It does not supersede `opd`.
- `multi-view-opsd` (2610.30880) is an active multi-reference privileged-OPSD plug-in. It does not supersede `vista`.
- `nestor` (2610.31818) is an active nested-sparsity architecture plug-in. It does not supersede `muon2` or `deepseek-v4`.
- `gs-moe` (2610.32009) is an active training-free MoE compression plug-in. It does not supersede `deepseek-v4` or `spare-moe`.
- `lora-init-asymmetric` (2610.32142) is an active LoRA+ init plug-in. It does not supersede `lr-matters-lora`.
- `alto-mxfp4` (2610.32229) is an active MXFP4 MoE train-recipe plug-in. It does not supersede `quartet-ii`.
- `ms-ttrl` (2610.32234) is an active multiple-solution TTRL plug-in. It does not supersede `ttpo`.
- `op-self-training` (2610.32770) is an active data-free on-policy self-distill plug-in. It does not supersede `j-zero`.
- `datc` (2610.32772) is an active RM-gradient token-credit plug-in. It does not supersede `cispo`.
- `frontier-opd` (2610.32802) is an active learning-frontier agent OPD plug-in. It does not supersede `opd` or `canopy`.
- `harnessmm` (2610.32813) is an active harness token-efficiency plug-in. It does not supersede `omp2-harness`.
- `ngramrl` (2610.32881) is an active RL-rollout n-gram speculation plug-in. It does not supersede `miles` or `uno`.
- `rounding-align-rl` (2610.32951) is an active BF16 rounding-site plug-in. It does not supersede `trace` or `triage`.
- `mpq` (2610.32127) is an active message-passing PTQ plug-in. It does not supersede `gradcodes`.
- `drive-ft` (2610.32501) is an active contribution+diversity SFT plug-in. It does not supersede `olmo-3`.
- `openattention` (2610.30951) is an active tail-proxy sparse-attention plug-in. It does not supersede `sas`.
- `lazyflash` (2610.31911) is an active forward-dense/backward-sparse FT plug-in. It does not supersede `sas`.
- `rsihub` (2610.32253) is an active composable RSI-research plug-in. It does not supersede `omp2-harness`.
- `cyclegrpo` (2610.29552) is an active understand+localize GRPO plug-in. It does not supersede `vision-rl2`.
- `paper:muon-quadratic-polar` (2610.30280) is a Muon PolarGD-on-quadratics gotcha. It does not retarget `muon2`.
- `paper:muon-structured-noise` (2610.31728) is a Muon isotropic-noise gotcha. It does not retarget `muon2`.
- `paper:monitorability-causal` (2610.31733) is a CoT-monitorability eval gotcha. It does not retarget `cispo`.
- `paper:reverse-kl-limits` (2610.30844) is a reverse-KL OPD coverage gotcha. It does not retarget `opd`.
- `paper:hier-agent-distill` (2610.31918) is a hierarchical on/off-policy agent-distill gotcha. It does not retarget `opd`.
- `paper:synthetic-rewrite-laws` (2610.31867) is a synthetic-rewrite spend gotcha. It does not retarget `olmo-3`.
- `paper:looped-depth-reusable` (2610.31943) is a looped-LM train/run agreement gotcha. It does not retarget `recurrent-looped-transformer`.
- `paper:looped-halting-heads` (2610.32246) is a looped-LM halt-head gotcha. It does not retarget `recurrent-looped-transformer`.
- `paper:speculative-diffusion-tradeoffs` (2610.31819) is a dLLM-vs-lossless-spec gotcha. It does not retarget `uno`.
- `s3ac` (2610.35518) is an active long-CoT critic plug-in. It does not supersede `bpco` or `cispo`.
- `fork-precision` (2610.33512) is an active rubric precision-objective plug-in. Distinct from `forkgrpo`. It does not supersede `canopy` or `draco`.
- `proas` (2610.18683) is an active reference-graph advantage-shaping plug-in. It does not supersede `canopy`.
- `steer-teacher` (2610.34005) is an active steered-teacher OPSD plug-in. It does not supersede `vista`.
- `mirl` (2610.35697) is an active error-targeted terminal-agent RL plug-in. It does not supersede `codemidas` or `reterm`.
- `swe-ladder` (2610.33667) is an active staged privileged-OPSD plug-in. It does not supersede `vista` or `mini-swe-agent`.
- `intra` (2610.34056) is an active interleaved scatter/gather sparse-attention plug-in. It does not supersede `sas`.
- `error-diffusion` (2610.34566) is an active binary-weight residual-buffer plug-in. It does not supersede `sparse-bitnet`.
- `dspark` (2610.35804) is an active dLLM unmasking-schedule distill plug-in. It does not supersede `a2d` or `justopd`.
- `sepo` (2610.34137) is an active policy-intrinsic exploration-then-distill plug-in. It does not supersede `cispo` or `opd`.
- `tuon` (2610.35130) is an active mix-then-polarize optimizer plug-in. Distinct from `t-muon`. It does not supersede `muon2`.
- `papo` (2610.34862) is an active priority-preserving multi-reward fusion plug-in. It does not supersede `corrgrpo` or `dara`.
- `gpdpo` (2610.35480) is an active Pareto-dominance reuse plug-in. It does not supersede `corrgrpo` or `dara`.
- `mxfp8-rl` (2610.34915) is an active MXFP8 train-rollout matching plug-in. It does not supersede `trace`, `triage`, or `minite`.
- `dtca` (2610.35201) is an active dLLM denoising-token credit plug-in. It does not supersede `a2d` or `forkgrpo`.
- `scalerlt` (2610.34427) is an active looped-transformer RL logp plug-in. It does not supersede `recurrent-looped-transformer`.
- `mpo` (2610.35013) is an active turn-scale advantage plug-in. It does not supersede `canopy` or `sao`.
- `roar` (2610.34951) is an active verified-correct agreement-reward plug-in. It does not supersede `cispo`.
- `skill-adaptation` (2610.33024) is an active harness skill-rewrite plug-in. It does not supersede `omp2-harness`.
- `lstm-looped-kv` (2610.33360) is an active shared-KV looped-transformer plug-in. It does not supersede `recurrent-looped-transformer`.
- `doublefree` (2610.34272) is an active rollout-free specialist-consolidation plug-in. It does not supersede `opd` or `open-mopd`.
- `hack-audit` (2610.35716) is an active budgeted strong-verifier GRPO-audit plug-in. It does not supersede `cispo`.
- `paper:sign-law-entropy-rlvr` (2610.34044) is an RLVR sampler-mismatch entropy gotcha. It does not retarget `cispo`.
- `paper:muon-last-iterate-ns` (2610.34158) is a finite-NS last-iterate Muon gotcha. It does not retarget `muon2`.
- `paper:lora-task-format` (2610.33813) is a LoRA format/LR confound gotcha. It does not retarget `lr-matters-lora`.
- `paper:credit-helps-hurts` (2610.35497) is a process-credit-by-horizon gotcha. It does not retarget `canopy` or `draco`.
- `paper:luck-carrying-lessons` (2610.33029) is a chance-carrying-lesson gotcha. It does not retarget `ace`.
- `paper:intervention-certified` (2610.33882) is a hybrid SFT/RL amplification gotcha. It does not retarget `cispo` or `olmo-3`.
- `muongs` (2610.37647) is an active Gram-Schmidt radial-projection plug-in. It does not supersede `muon2`.
- `energycal` (2610.37062) is an active MoE Muon spike-damper plug-in. It does not supersede `muon2` or `deepseek-v4` / `kimi-k3`.
- `musam` (2610.37225) is an active sharpness-aware Muon plug-in. It does not supersede `muon2`.
- `guided-rlvr` (2610.37041) is an active steering-token RLVR plug-in. It does not supersede `cispo`.
- `mpopd` (2610.36477) is an active mixture-proposal OPD plug-in. It does not supersede `opd`.
- `setgrpo` (2610.36807) is an active uncertainty-set GRPO-gate plug-in. It does not supersede `corrgrpo` or `dara`.
- `pico` (2610.36849) is an active silent-group joint-decoding plug-in. It does not supersede `verigate` or `cispo`.
- `adaroll-grpo` (2610.37429) is an active offline BAMDP rollout-allocation plug-in. It does not supersede `cispo`.
- `concur` (2610.36437) is an active primary-monotone auxiliary-projection plug-in. It does not supersede `corrgrpo` or `dara`.
- `hilo-rd` (2610.36901) is an active window-crop dLLM representation-matching plug-in. It does not supersede `a2d` or `justopd`.
- `coharl` (2610.36469) is an active policy-harness co-evolution plug-in. It does not supersede `omp2-harness`.
- `concal` (2610.37195) is an active continuation-calibrated credit plug-in. It does not supersede `canopy`.
- `envsched` (2610.37609) is an active environment-task rollout-scheduling plug-in. It does not supersede `sao`.
- `simplex-lora` (2610.37206) is an active simplex rank-reallocation plug-in. It does not supersede `lr-matters-lora`.
- `rescom` (2610.35955) is an active activation-residual W+A PTQ plug-in. It does not supersede `quartet-ii` or `dualquant`.
- `duplextune` (2610.36009) is an active coupled-state MoE replay plug-in. It does not supersede `scale`.
- `nld-uni` (2610.36466) is an active cross-paradigm AR+flow dLLM distill plug-in. It does not supersede `a2d` or `opd`.
- `tdlm` (2610.36940) is an active per-position hidden-history dLLM plug-in. It does not supersede `a2d` or `semicat`.
- `ciga` (2610.36755) is an active semantics-stable instruction-data scoring plug-in. It does not supersede `magic`.
- `synthapi` (2610.37648) is an active tool/task/database env-synthesis plug-in. It does not supersede `codemidas`.
- `paper:edge-of-stability-llm` (2610.36778) is an EoS/EoC quadratic-LR gotcha. It does not retarget `muon2`.
- `paper:delta-learning-limits` (2610.37058) is a single-pair DPO generator-bias gotcha. It does not retarget `olmo-3`.
- `paper:unsupervised-rlvr-collapse` (2610.37553) is a majority-vote unsupervised-RLVR collapse gotcha. It does not retarget `u-opsd`.
- `wid` (2610.36192) is an active Wiener-informed pixel-decoder plug-in. It does not supersede `representation-guidance`.
- `paper:outcome-rl-buys` (2610.34894) is an outcome-RL finishing/reliability/reach gotcha. It does not retarget `cispo`.
- `paper:memory-tax` (2610.34073) is a net-value-of-memory gotcha vs naive RAG. It does not retarget `ace`.
- `air-elr` (2610.40362) is an active affine 1/sqrt(t) ELR plug-in. It does not supersede `muon2`.
- `soft-mtp` (2610.38331) is an active MTP KL-recovery plug-in. It does not supersede `uno`.
- `ati-opd` (2610.38160) is an active long-sequence teacher-splice plug-in. It does not supersede `opd`.
- `tesd` (2610.38637) is an active teacher-evolution OPSD plug-in. It does not supersede `vista`.
- `wisd` (2610.38681) is an active weakening-induced OPSD plug-in. It does not supersede `opsa`.
- `scope-agent-opsd` (2610.38391) is an active critical-step agent OPSD plug-in. Distinct from `scope-opsd` / `scope-t2i`. It does not supersede `canopy`.
- `mta-opsd` (2610.40574) is an active token-level multi-teacher OPSD plug-in. It does not supersede `vista`.
- `tace` (2610.40250) is an active OT-baseline plus budget-neutral token-credit plug-in. It does not supersede `corrgrpo` or `dara`.
- `scarl` (2610.40407) is an active sequence-confidence advantage-reshape plug-in. It does not supersede `cispo`.
- `gga-pw` (2610.39931) is an active GDN mixed-precision plus pure-write plug-in. It does not supersede `mamba-2` or `pace`.
- `data-constrained-hp-ensemble` (2610.37842) is an active unique-token HP-transfer plus ensemble plug-in. It does not supersede `repeated-token-worth`.
- `mdraft` (2610.37778) is an active multi-draft diffusion-drafter OPD plug-in. It does not supersede `uno`.
- `coca` (2610.38566) is an active capability-aware rubric co-evolution plug-in. Distinct from `race-rubric`. It does not supersede `canopy` or `draco`.
- `race-rubric` (2610.40096) is an active reward-adaptive rubric co-evolution plug-in. Distinct from `coca`. It does not supersede `canopy` or `draco`.
- `idm` (2610.39633) is an active DMD plus EMA-moment matching plug-in. It does not supersede `diffusion-opsd` or `self-opd`.
- `a-rsi` (2610.38568) is an active zero-data multimodal task-refresh plug-in. It does not supersede `j-zero`.
- `mass-opsd` (2610.38154) is an active multi-mask privileged OPSD plug-in. It does not supersede `vista`.
- `c-mopd` (2610.39876) is an active calibrated dynamic-MoE MOPD plug-in. Paper Open-MOPD is not the library 83.4% bake-off. It does not supersede `open-mopd`.
- `webanything` (2610.37786) is an active wild-web env-reconstruction plug-in. It does not supersede `recreationworld`.
- `h2r` (2610.39934) is an active hierarchical hint-reward plug-in. It does not supersede `cispo`.
- `paper:rlvr-no-free-lunch` (2610.39295) is a pass@1 vs pass@k RLVR gotcha. It does not retarget `cispo` or `es-reasoning`.
- `paper:muon-first-moe-layer` (2610.37914) is a first-MoE-layer routing-span gotcha under Muon. It does not retarget `muon2`.
- `paper:weight-update-leverage` (2610.37719) is a stage-wise leverage / bf16-master gotcha. It does not retarget `muon2` or `olmo-3`.
- `paper:quantization-loss-spikes` (2610.38277) is an LM-head quantization time-bomb gotcha. It does not retarget `muon2`.
- `paper:opd-entropy-shape` (2610.39020) is an OPD teacher-selection entropy-shape gotcha. It does not retarget `opd`.
- `li2sao` (2610.40726) is an active group-relative critic-bootstrap plug-in. It does not supersede `sao`.
- `dlc` (2610.40945) is an active discrepancy-lag correction plug-in. It does not supersede `trace` or `triage`.
- `fair-cast` (2610.41073) is an active unbiased fp32-to-bf16 export plug-in. Distinct from `rounding-align-rl` / `dlc`. It does not supersede `trace` or `triage`.
- `muon-rt` (2610.41104) is an active EMA-teacher Muon-history plug-in. It does not supersede `muon2` or `opd`.
- `mage-vl-cowork` (2610.40747) is an active 4B hybrid CUA curriculum plug-in. Distinct from `os-helix`. It does not supersede `recreationworld` or `claude-computer-use`.
- `byod` (2610.41574) is an active LoRA-only AR→masked DLM conversion plug-in. Distinct from `justopd`. It does not supersede `a2d`.
- `uploop` (2610.41720) is an active FLOP-matched dense looped-upcycling plug-in. It does not supersede `elr`, `smelt`, or `looped-models-done-right`.
- `stepwise-querying` (2610.41769) is an active black-box step-query distill plug-in. Sibling of `traceforge`. It does not supersede `opd`.
- `sv-training` (2610.40998, NeurIPS 2026) is an active residual-stream steering plug-in. It does not supersede `olmo-3`, `opd`, or `cispo`.
- `cros` (2610.42054) is an active scramble-order CoT causality plug-in. It does not supersede `cispo`.
- `tsbpo` (2610.41697) is an active tree-allocator plus sibling-credit plug-in. It does not supersede `canopy`.
- `paper:no-free-loop` (2610.42030) is a post-train looping gotcha. It does not retarget `elr`, `uploop`, or `looped-models-done-right`.
- `proland` (2611.00236) is an active Stiefel-landing LoRA plug-in. It does not supersede `lr-matters-lora`.
- `memento` (2611.00244) is an active trained-compaction plug-in. It does not supersede `rlm`.
- `self-steered-reasoner` (2611.00796) is an active reachability-aligned privileged self-distill plug-in. Distinct from `ssr`. It does not supersede `vista`.
- `adaptive-policy-distill` (2611.00852) is an active knowledge-injection OPD plug-in. It does not supersede `opd`.
- `oc-opd` (2611.01965) is an active observation-coordinated OPD plug-in. It does not supersede `opd`.
- `bernoulli-opd` (2611.02093) is an active Bernoulli token-match OPD plug-in. It does not supersede `opd`.
- `order-only-opd` (2611.02112) is an active ordinal top-K OPD plug-in. It does not supersede `opd`.
- `swe-trail` (2611.02074) is an active history-guided SWE trajectory-collection plug-in. It does not supersede `codemidas`.
- `paretosaddler` (2611.02079) is an active Pareto quality+cost harness-search plug-in. It does not supersede `omp2-harness` or `activesaddler`.
- `sgr-opsd` (2611.02414) is an active subgoal-graph privileged-OPSD plug-in. It does not supersede `canopy`.
- `rlid` (2611.02455) is an active decision-plane agent-RL plug-in. It does not supersede `canopy` or `sao`.
- `fade` (2611.03625) is an active factored ability-difficulty RLVR scheduler. It does not supersede `cispo`.
- `flamia` (2611.03344) is an active Blackwell MXFP8/NVFP4 attention-kernel plug-in. It does not supersede `quartet-ii`.
- `sonar-moe` (2611.03577) is an active in-backward MoE expert-update plug-in. It does not supersede `scale`.
- `cua-master` (2611.03126) is an active nested-flywheel CUA plug-in. It does not supersede `recreationworld` or `claude-computer-use`.
- `northcua` (2611.02102) is an active experience-flywheel CUA plug-in. It does not supersede `recreationworld` or `claude-computer-use`.
- `sftprobe` (2611.00554, NeurIPS 2026) is an active SFT-data-probe plug-in. It does not supersede `olmo-3`.
- `ep-opd` (2611.01967) is an active evidence-paired OPD plug-in. It does not supersede `opd`.
- `team-grpo` (2611.02404) is an active group-dependent GRPO plug-in. It does not supersede `cispo`.
- `multi-epoch-ensemble` (2611.03590) is an active data-constrained logit-ensemble plug-in. It does not supersede `repeated-token-worth`.
- `paper:muon-sw-tuning-gap` (2611.02529) is a Muon-SW tuning-gap gotcha. It does not retarget `muon2`.
- `paper:rlvr-sharpens` (2611.02574) is an RLVR coverage/internal-probe gotcha. It does not retarget `cispo`.
- `paper:muon-adamw-ft-gap` (2611.03633) is a Muon-vs-AdamW fine-tune-reversal gotcha. It does not retarget `muon2`.
- `paper:not-all-reasoning-generalizes` (2611.03627) is an RLVR OOD-strategy gotcha. It does not retarget `cispo`.
- `paper:hinted-scaling-laws` (2611.02270) is a hinted downstream scaling-law note. It does not retarget `muon2`.
- `moeresq` (2611.04376) is an active residual-corrected FP4 MoE RL plug-in. It does not supersede `trace` or `triage`.
- `groupclip` (2611.04449) is an active embedding-clip stabilizer for gated models. It does not supersede `mamba-2`.
- `loco` (2611.04814) is an active continue-vs-conclude length plug-in. It does not supersede `cispo`.
- `fura-s` (2611.04797) is an active forward-only phone-specialist plug-in. It does not supersede `aqlora-q` or `gradcodes`.
- `toolspace` (2611.05036) is an active MCP-trace tool-env plug-in. It does not supersede `codemidas`.
- `rsi-dojo` (2611.03698) is an active RSI-Craft env-gym plug-in. It does not supersede `neohorse-1`.
- `sama` (2611.04462, NeurIPS 2026) is an active Kronecker PEFT plug-in. It does not supersede `lr-matters-lora`.
- `dory` (2611.03998) is an active nGPT looped-4B plug-in. It does not supersede `elr`.
- `best-of-depth` (2611.04663) is an active all-depth candidate-set plug-in. It does not supersede `elr`.
- `mdskill` (2611.05313) is an active multi-view skill-OPSD plug-in. It does not supersede `ace`.
- `meta2` (2611.05139) is an active KEEP/EVOLVE meta-skill plug-in. It does not supersede `omp2-harness`.
- `resi-math` (2611.04787) is an active recoverable-RLVR restage plug-in. It does not supersede `cispo`.
- `paper:you-dont-need-long-context` (2611.05306) is a compaction-without-retrain gotcha. It does not retarget `rlm`.
- `paper:domain-inductive-biases` (2611.03756) is a domain-bias position note. It does not retarget `muon2` or `olmo-3`.
- `c-grpo` (2611.05591, NeurIPS 2026) is an active conformal adaptive group-size plug-in. Distinct from THUDM/CaRR citation-aware C-GRPO. It does not supersede `cispo`.
- `rcrl` (2611.06244) is an active pairwise rubric-curriculum plug-in. It does not supersede `canopy` or `draco`.
- `harnessflow` (2611.06254) is an active MCTS full-harness-search plug-in. It does not supersede `omp2-harness`.
- `specopd` (2611.02846) is an active branch-parallel speculative-drafter OPD plug-in. Distinct from `mdraft`. It does not supersede `uno` or `opd`.
- `turnwise` (2611.06728) is an active streaming-video turn-credit plug-in. It does not supersede `orarl`.
- `paper:opd-ood-consolidation` (2611.05609) is an (M)OPD OOD-forgetting gotcha. It does not retarget `opd` or `open-mopd`.
- `paper:multi-turn-rl-budget` (2611.06483) is a multi-turn agent-RL budget gotcha. It does not retarget `canopy` or `sao`.
- `paper:moe-expert-deactivation-weight-rule` (2611.05804) is an expert-deactivation weight-rule gotcha. It does not retarget `deepseek-v4` or `kimi-k3`.
- `harness-s` (2611.04277) is an active sibling-harness GRPO-rescue plug-in. Distinct from `harnessflow` / `coharl` / `graft` / `harness-zero`. It does not supersede `omp2-harness`.
- `o2pd` (2611.07731) is an active prefix overlap-gated OPD plug-in. It does not supersede `opd`.
- `evomemstate` (2611.03743) is an active relational + RL reasoning-state memory plug-in. It does not supersede `ace`.
- `stage-lora` (2611.08414) is an active SFT/RL spectral LoRA plug-in. It does not supersede `lr-matters-lora`.
- `paper:opd-grpo-flops` (2611.08453) is an OPD vs GRPO FLOPs gotcha. It does not retarget `opd` or `open-mopd`.
- `paper:criteria-exposure` (2611.08318) is an embodied RSI verifier-leakage gotcha. It does not retarget `neohorse-1`.
- `lambdamix` (2611.09634) is an active preference-conditioned LoRA GRPO plug-in. It does not supersede `corrgrpo` or `dara`.
- `ruact` (2611.09597) is an active inactive-rubric recovery plug-in. It does not supersede `canopy` or `draco`.
- `sifr` (2611.09175) is an active signed flow-RL plug-in. It does not supersede `diffusion-opsd` or `self-opd`.
- `p2-mopd` (2611.03953) is an active parameter-prior MOPD plug-in. It does not supersede `open-mopd`.
- `topsd` (2611.08179) is an active teachable-prefix privileged-OPSD plug-in. It does not supersede `vista`.
- `fprt` (2611.09042) is an active failure-profile SFT plug-in. Distinct from `projected-distillation`. It does not supersede `opd`.
- `rpeg` (2611.09207) is an active RLM pipeline-IR plug-in. It does not supersede `miles`.
- `rds-mopd` (2611.12012) is an active DRO domain-mixture MOPD plug-in. Paper Open-MOPD is not the library 83.4% bake-off. It does not supersede `open-mopd`.
- `agentic-opd` (2611.12799) is an active discarded-checkpoint OPD plug-in. It does not supersede `opd`, `open-mopd`, or `canopy`.
- `ecos` (2611.12232) is an active command-only environment-calibrated OPSD plug-in. It does not supersede `canopy` or `vista`.
- `aes` (2611.11901) is an active GRPO-host entropy-sparing length plug-in. Sibling of `loco` / `when2think` / `lsd`. It does not supersede `cispo`.
- `sga-sparse` (2611.11223) is an active SwiGLU-gate sparse-FFN plug-in. It does not supersede `gradcodes`.
- `care-po` (2611.12125) is an active tool-budget efficiency plug-in. It does not supersede `canopy` or `iris`.
- `fewsteprl` (2611.08240) is an active few-step average-velocity diffusion RL plug-in. It does not supersede `diffusion-opsd` or `self-opd`.
- `reframe` (2611.12886) is an active observation-aligned VL MOPD plug-in. Paper MOPD is not the library 83.4% bake-off. It does not supersede `open-mopd`.
- `paper:opd-train-infer-mismatch` (2611.11450) is an OPD train–infer mismatch gotcha. It does not retarget `opd`.
- `paper:sycophancy-from-sft` (2611.10045) is an SFT-origin sycophancy gotcha. It does not retarget `olmo-3`.
- `bopd` (2611.13680) is an active bootstrapped OPSD→OPD plug-in. It does not supersede `vista` or `opd`.
- `lcs-opd` (2611.13135) is an active failure-only LCS action-sequence OPD plug-in. It does not supersede `canopy` or `opd`.
- `mcpo` (2611.14015) is an active GRPO margin-credit plug-in. It does not supersede `cispo`.
- `opmd-cpt` (2611.13855) is an active reverse-KL mid-training / CPT plug-in. Distinct from `opmd`. It does not supersede `opd` or `opmd`.
- `steerdistill` (2611.13410) is an active closed-loop agent QAT plug-in. It does not supersede `gradcodes`.
- `deletion-tuning` (2611.10866) is an active gate-projection deletion plug-in. It does not supersede `lr-matters-lora`.
- `camp-ii` (2611.14009) is an active file-as-memory OPD plug-in. CAMP-I is not a library node. It does not supersede `ace` or `aclarena`.
- `bf16-sr` (2611.13545) is an active BF16 stochastic-rounding plug-in for RLVR. Distinct from `fair-cast`. It does not supersede `fair-cast`, `trace`, `triage`, or `muon2`.
- `paper:dense-rewards-grpo` (2611.13560) is a matched-compute dense-reward gotcha. It does not retarget `cispo`.
- `paper:coverage-collapse-reference-resets` (2611.14467) is a coverage-collapse / reference-reset gotcha. APMD is not a library method. It does not retarget `cispo`.
- `autoscaffold` (2611.14515) is an active frozen-teacher RLVR-scaffold plug-in. It does not supersede `cispo`, `canopy`, or `iris`.
- `hilo-lora-sync` (2611.13306) is an active LoRA gradient-replay sync plug-in. Distinct from `hilo-rd`. It does not supersede `miles` or `nemo-dcr`.
- `wikitrace` (2611.14320) is an active evidence-linked agent-memory plug-in. It does not supersede `ace`.
- `physopsd` (2611.12411) is an active code-as-privilege video OPSD plug-in. It does not supersede `diffusion-opsd`, `self-opd`, or `vista`.
- `depthgraft` (2611.03142) is an active hierarchical KV-reconstruction pretrain plug-in. Sibling of `msar`. It does not supersede `muon2` or `deepseek-v41-flash`.
- `booknavigator` (2610.39671) is an active textbook-study RL plug-in. It does not supersede `nemotron-imo-gold` or `rlm`.
- `paper:verifiable-rl-misalignment` (2611.12865) is a verifiable-reward shortcut gotcha. It does not retarget `canopy` or `cispo`.
- `foam` (2611.16905) is an active input-only SOAP plug-in. Distinct from `clean`. It does not supersede `muon2` or `soap-muon-scale`.
- `simplehc` (2611.05984) is an active Hyper-Connection simplification plug-in. It does not supersede `mhc` or `deepseek-v4`.
- `lgpo` (2611.15404) is an active likelihood-gated on-policy RLVR plug-in. It does not supersede `cispo`.
- `sparse-teacher-support` (2611.14850) is an active forward-KL vocab-support plug-in. Distinct from `sparse-opd-supervision`. It does not supersede `opd`.
- `opsd4mas` (2611.16206) is an active communication-as-credit OPSD plug-in. Distinct from `multiagent-opd`. It does not supersede `opd` or `single-agent-plus-tools`.
- `statealign` (2611.16304) is an active state-contrast tool-RL plug-in. It does not supersede `sao` or `canopy`.
- `soscale` (2611.16426) is an active Hessian-aware FP4 scale-search plug-in. Distinct from DualQuant / ResCom. It does not supersede `quartet-ii`.
- `hive-mem` (2611.12872) is an active multimodal expansion-plus-composition memory plug-in. Distinct from `hive-synth`. It does not supersede `ace`.
- `paper:trait-hitchhiking` (2611.14683) is a GRPO non-targeted-trait gotcha. It does not retarget `cispo`.
- `paper:history-cleaning-hurts` (2611.14654) is a history-repair gotcha after a wrong write. It does not retarget `ace`.
- `loopback-transformer` (2611.07226) is an active residual looped-pretrain plug-in. It does not supersede `muon2` or `elr`.
- `concertina` (2611.18113) is an active teacher-layer folding plug-in. It does not supersede `opd` or `elr`.
- `scalar-peft` (2611.17784) is an active scalar PEFT plug-in. It does not supersede `lr-matters-lora` or `aqlora-q`.
- `sebo` (2611.17754) is an active full-block MDLM ELBO plug-in. It does not supersede `a2d`, `justopd`, or `forkgrpo`.
- `tide` (2611.17924) is an active colocated on-policy GPU-reclaim plug-in. Distinct from `thundersyncrl`. It does not supersede `miles` or `sao`.
- `modharness-rl` (2611.18533) is an active learnable Compression+Steering GRPO plug-in. It does not supersede `omp2-harness`, `harnessrl`, or `self-hpo`.
- `edmd` (2611.17194) is an active endpoint-only fake-score DMD plug-in. It does not supersede `diffusion-opsd`, `self-opd`, or `idm`.
- `acerl` (2611.16409) is an active Experience-Handoff ACE RL plug-in. Distinct from `ace`. It does not supersede `ace` or `canopy`.
- `paper:muon-temporary-wd` (2611.17876) is a temporary Muon weight-decay gotcha. It does not retarget `muon2`.
- `flashreinforce` (2611.18627) is an active critic-free one-rollout async RL plug-in. Distinct from `flash-opd`. It does not supersede `sao` or `cispo`.
- `ta-opsd` (2611.19925) is an active termination-aware privileged-OPSD plug-in. Distinct from `opd-eos`. It does not supersede `vista`.
- `b-opsd` (2611.19273) is an active brief-conditioned OPSD plug-in without GT. Distinct from `bopd`. It does not supersede `vista` or `u-opsd`.
- `ecod` (2611.18656) is an active experience-calibrated multi-turn OPD plug-in. It does not supersede `canopy` or `opd`.
- `swe-opd` (2611.21020) is an active agentic-coding OPD plug-in. It does not supersede `opd`, `cross-tokenizer-opd`, or `mini-swe-agent`.
- `specal` (2611.20691) is an active spectral-calibration plug-in on unlabeled RLVR. It does not supersede `u-opsd`.
- `polpo` (2611.19064) is an active Pareto-listwise likelihood plug-in. Distinct from `gpdpo`. It does not supersede `corrgrpo` or `dara`.
- `sh-opd` (2611.20687) is an active shared-batch horizon OPD plug-in. Distinct from `flash-opd`. It does not supersede `opd`.
- `paper:optimizer-kl-distill` (2611.19419) is a pretrain-optimizer-on-KL-distill gotcha. It does not retarget `muon2`.
- `paper:opd-backdoor-propagation` (2611.19207) is an OPD teacher-SFT backdoor-transfer gotcha. Complements `paper:opd-safety-backdoor`. It does not retarget `opd`.
- `tphc` (2611.23026) is an active TP-grouped Hyper-Connection plug-in. Distinct from `simplehc` / `mhc` / `msar`. It does not supersede `mhc`, `simplehc`, or `deepseek-v4`.
- `m3opd-reasoner` (2611.23034) is an active VLM GSPO-then-MOPD-then-MixRL plug-in. Distinct from `reframe`. Paper MOPD is not the library 83.4% bake-off. It does not supersede `open-mopd` or `opd`.
- `rsc` (2611.21791) is an active reverse-KL score-centering plug-in. Distinct from `paper:score-centering-pg`. It does not supersede `sao`, `cispo`, `dlc`, `canopy`, or `paper:score-centering-pg`.
- `ash` (2611.23124) is an active hint-augmented GRPO residual-steering plug-in. Distinct from `ase` / `h2r` / `guided-rlvr` / `sv-training`. It does not supersede `cispo`.
- `gaze-rl` (2611.22438) is an active mean-one visual-credit plug-in. Distinct from `vision-rl2` / `cyclegrpo`. It does not supersede `vision-rl2`.
- `remar` (2611.22576) is an active frozen-dLLM remask-policy plug-in. Distinct from `tdlm` / `forkgrpo`. It does not supersede `a2d`.
- `copd` (2611.23673) is an active black-box communicative OPD plug-in. Distinct from `actionopd` / `bridged-self-distill` / `stepwise-querying` / `camp-ii`. It does not supersede `opd` or `canopy`.
- `levenshtein-edit-dlm` (2611.23750) is an active insert/delete dLLM post-train plug-in. Distinct from `led` (lookahead-edit SFT). It does not supersede `a2d`.
- `flashmorph2` (2611.24809) is an active on-policy hybrid layer-selection plug-in. It does not supersede `sas` or `mamba-2`.
- `eca` (2611.23824) is an active evidence-only document-credit plug-in. Distinct from `gca` / `eg-grpo`. It does not supersede `iris`.
- `chorus` (2611.23386) is an active shared n-gram table plug-in. It does not supersede `muon2` or `olmo-3`.
- `curvdelta` (2611.24654) is an active K-FAC low-curvature PEFT plug-in. It does not supersede `lr-matters-lora`.
- `paper:opd-token-order` (2611.23397) is an OPD tokens/order/vanishing-reverse-KL gotcha. It does not retarget `opd`.
- `canon-layers` (2611.24963) is an active local token-mixing plug-in. It does not supersede `muon2` or `mamba-2`.
- `visalloc` (2611.25069) is an active MLLM crop-filter privileged-OPSD plug-in. Distinct from `where-opd` / `cv-opd`. It does not supersede `vista`.
- `automaster` (2611.26510) is an active skill-conditioned teacher-SFT plug-in. Distinct from `autosft` / `harness-zero` / `code2skill` / `copd`. It does not supersede `opd`.
- `shadow-posterior-matching` (2611.25998) is an active few-step shadow-posterior RL plug-in. Distinct from `fewsteprl` / `edmd` / `method:bpo`. It does not supersede `diffusion-opsd` or `self-opd`.
- `hisa-rope` (2611.26363) is an active RoPE hidden-dimension QK-sparsity plug-in. Distinct from AF1 HiSA. It does not supersede `sas` or `mamba-2`.
- `roam-grpo` (2611.25926) is an active GRPO-host diversity plug-in. Distinct from `team-grpo` / `dart-es` / `datpo`. It does not supersede `es-reasoning` or `cispo`.
- `paper:budget-internalization` (2611.26172) is a fixed-budget RLVR length-internalization gotcha. It does not retarget `cispo`.
- `paper:diffusion-rl-is-steering` (2611.26627) is a diffusion-RL activation-steering gotcha. It does not retarget `diffusion-opsd` or `self-opd`.
- `rollout-reuse` (2611.26803) is an active SFT/DPO reuse of teacher GRPO traces. It does not supersede `opd`.
- `cmhc` (2611.27193) is an active Birkhoff-contraction Hyper-Connection plug-in. Distinct from `mhc` / `simplehc` / `tphc`. It does not supersede `muon2` or `mhc`.
- `creditfilter` (2611.27227) is an active DAPO-host within-response entropy-rank window. Distinct from `gmts`. It does not supersede `cispo`.
- `state-kl-opd` (2611.27125) is an active state-conditioned FKL/RKL OPD plug-in. Distinct from `cal-opd` / `opd-eos` / `aopd`. It does not supersede `opd`.
- `gumbel-substitution` (2611.27375) is an active shared-Gumbel token-substitution plug-in. Distinct from TRACE / TRIAGE / DLC. It does not supersede `trace` or `triage`.
- `weir` (2611.27570) is an active Neyman-budget plus watershed-fork plug-in. Distinct from `canopy` / `treehca` / `tsbpo`. It does not supersede `canopy`.
- `paper:lora-rlvr-rank-collapse` (2611.27148) is a LoRA RLVR rank-collapse gotcha. It does not retarget `lr-matters-lora` or `cispo`.
- `dram` (2611.28595) is an active principal-random subspace Muon plug-in. Distinct from SCALE / PMRC. It does not supersede `scale` or `muon2`.
- `vopd` (2611.30325) is an active verifier-grounded OPD plug-in. Distinct from `opdvr` / `vista` / holi-lab/vOPD 2605.07865. It does not supersede `opd`.
- `contrastive-opd` (2611.28359) is an active dual-branch contrastive OPD plug-in. MUST NOT reuse slug `copd`. It does not supersede `opd` or `copd`.
- `muted-distillation` (2611.28445) is an active muted-thought OPD plug-in. It does not supersede `opd` or `canopy`.
- `recurrent-student-opd` (2611.28603) is an active recurrent-student OPD plug-in. Distinct from ELR / Concertina. It does not supersede `opd` or `elr`.
- `aprm` (2611.30627) is an active attention process RM plug-in. Distinct from TIPS. It does not supersede `cispo`.
- `saepo` (2611.29936) is an active SAE-guided token-credit plug-in. Distinct from GMTS / CreditFilter. It does not supersede `cispo`.
- `ghc` (2611.31350) is an active grouped Hyper-Connection residual plug-in. Distinct from mHC / SimpleHC / TPHC / cmHC. It does not supersede `muon2` or `deepseek-v4`.
- `bac-mopd` (2611.32515) is an active branch-and-consolidate MOPD plug-in. Paper IM-MOPD is not the library 83.4% bake-off. It does not supersede `open-mopd` or `opd`.
- `recap` (2611.31258) is an active behavior-distortion compaction RL plug-in. Distinct from RLM / MEMENTO / TACM / Mosaic. It does not supersede `foldgrpo`, `rlm`, or `canopy`.
- `rlvb` (2611.32884) is an active verifiable-belief RL plug-in. It does not supersede `canopy` or `cispo`.
- `instructreplay` (2611.32918) is an active assistant-turn replay plug-in during factual FT. Distinct from DCO. It does not supersede `olmo-3` or `dco`.
- `cot-proxy` (2611.33148) is an active action-only / CoT-proxy distill plug-in. Distinct from ActionOPD / Muted Distillation. It does not supersede `opd` or `canopy`.
- `itdm` (2611.30986) is an active instantaneous TDM diffusion RL plug-in. Distinct from MEND / DiffusionART / FewStepRL. It does not supersede `diffusion-opsd` or `self-opd`.
- `molt` (2611.34923) is an active KV-as-memory looping plug-in. Distinct from mixed-depth ELR and SMELT middle-layer looping. It does not supersede `recurrent-looped-transformer`, `elr`, or `smelt`.
- `uni-mopd` (2611.34397) is an active merge-then-short MOPD plug-in. Paper Open-MOPD is not the library 83.4% bake-off. Distinct from BaC-MOPD / training-free OPD. It does not supersede `open-mopd` or `opd`.
- `care-opd` (2611.34756) is an active prefix-replay OPD plug-in. Distinct from SWE-OPD / PivotOPD / State-OPD / ECOD / `care-po`. It does not supersede `opd` or `canopy`.
- `splice` (2611.34777) is an active all-fail GRPO splice-salvage plug-in. Distinct from GRAFT / Harness-S / PICO / VeriGate. It does not supersede `canopy` or `verigate`.
- `gated-loop-moe` (2611.34276) is an active gated Core looped-MoE plug-in. 200B PPL listing is not SMELT Chinchilla. It does not supersede `smelt`, `elr`, or `recurrent-looped-transformer`.
- `stable-gdn-2` (2611.34051) is an active GDN-2 erase/write rewrite. Distinct from `gated-deltanet-2`. It does not supersede `mamba-2`, `gga-pw`, or `pace`.
- `bred` (2611.33951) is an active 4-bit EMA optimizer-state dithering plug-in. It does not supersede `scale`, `zip-sr`, or `muon2`.
- `maco-rl` (2611.34703) is an active quota MixRL skill-add plug-in. It does not supersede `sao`, `aclarena`, or `category-aware-swe-experts`.
- `paper:looptitan` (2611.34821) is a looped-pretrain revisit gotcha. It does not retarget `smelt` or `gated-loop-moe`.
- `paper:tune-for-retention` (2611.34579) is an SFT LR/batch forgetting gotcha. It does not retarget `olmo-3` or `aclarena`.
- `repair-witnesses` (2611.35651) is an active nearest-verified-program SFT plug-in on failed GRPO rollouts. It does not supersede `cispo`, `verigate`, `splice`, `graft`, or `pico`.
- `pocketrl` (2611.37942) is an active 24GB RLVR ActGRA stack. Distinct from LoGRA random sketches. It does not supersede `scale` or `cispo`.
- `serf` (2611.36026) is an active endpoint re-noise velocity-regression plug-in. It does not supersede `diffusion-opsd`, `self-opd`, or `mend`.
- `ternix` (2611.36480) is an active ternary 9B online-distill plug-in. It does not supersede `scaleq-158` or `sparse-bitnet`.
- `mopa` (2611.37385) is an active three-signal OPD fusion plug-in. Paper γOPD is not the library 83.4% bake-off. It does not supersede `opd`, `open-mopd`, `opdvr`, or `cispo`.
- `g-skill` (2611.36935) is an active graph-grounded skill-evolution plug-in. It does not supersede `canopy`, `ace`, `code2skill`, or `mdskill`.
- `paper:opsd-incorrect-pi` (2611.35936) is an OPSD incorrect-privileged-info gotcha. It does not retarget `vista`.
- `paper:endogenous-forgetting-rl` (2611.35529) is an on-policy RL forgetting gotcha. Distinct from TAR. It does not retarget `cispo`.
- `paper:privileged-opd-rag` (2611.36826) is a gold-evidence OPD gotcha. It does not retarget `opd` or `vista`.
- `paper:treeopsd-replication` (2611.35156) is a preregistered TreeOPSD replication. It does not retarget `canopy`.
- `fork-preference-distillation` (2611.39843) is an active sampled-token fork BT OPD plug-in. Distinct from BranchOPD / SAKI / RouteOPD. It does not supersede `opd`.
- `sampler-replay` (2611.41862) is an active sampler-gradient replay plug-in. Distinct from TRACE / TRIAGE / Gumbel / DLC / RSC. It does not supersede `trace` or `triage`.
- `tsc-grpo` (2611.39369) is an active Thompson-sampled GRPO curriculum plug-in. Distinct from NGU / ThinkPrior / AdaRoll / FADE / C-GRPO. It does not supersede `cispo`.
- `progress-aware-opd` (2611.40952) is an active answer-readiness FKL/RKL OPD plug-in. Distinct from PivotOPD / CARE-OPD / State-OPD / LookAheadOPD. It does not supersede `opd` or `canopy`.
- `muon-logo` (2611.39929) is an active local-plus-on-demand-global Muon plug-in. Distinct from Polar Switch / EnergyCal. It does not supersede `muon2`.
- `lookaheadopd` (2611.38242) is an active env-action lookahead OPD plug-in. Distinct from Delta-OPD. It does not supersede `canopy` or `opd`.
- `teacher-reversal-alignment` (2611.38946) is an active privileged-teacher reversal plug-in. Distinct from VISTA / NSD / Steer-Teacher. It does not supersede `vista`.
- `prefixopd` (2611.39838) is an active prefix-sparse diffusion OPD plug-in. Distinct from DiffusionOPSD / Self-OPD. It does not supersede `diffusion-opsd` or `self-opd`.
- `paper:muon-wins` (2611.41906) is a Muon-vs-SGD complexity gotcha. Complements `paper:muon-structured-noise`. It does not retarget `muon2`.
- `paper:selective-weight-decay` (2611.40743) is an embedding-table WD mismatch gotcha. Complements `paper:massive-activation-lifecycle`. It does not retarget `muon2` or `olmo-3`.
- `adaopd` (2612.00078) is an active adaptive prefix-replay OPD plug-in. Distinct from CARE-OPD / ReOPD (not a library node). It does not supersede `opd` or `canopy`.
- `opse` (2612.00577) is an active synthesizer-GRPO plus hinted OPSD plug-in. Distinct from J-Zero / VISTA / OPSA. It does not supersede `j-zero`.
- `trod` (2612.01875) is an active time-reversal Video-LLM OPD plug-in. Distinct from OraRL / PhysOPSD / OPD. It does not supersede `orarl`.
- `grace` (2612.02058) is an active refresh-vs-reweight mismatch plug-in. Distinct from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel. It does not supersede `trace` or `triage`.
- `generative-curation` (2612.02061) is an active LLM+spec HTML curation plug-in. Distinct from OLMo-3 / SYNTH. It does not supersede `olmo-3`.
- `suffice` (2611.41420) is an active suffix-compatibility compaction-reward plug-in. Distinct from RECAP / FoldGRPO / MEMENTO. It does not supersede `foldgrpo`.
- `varl` (2611.40610) is an active endpoint remaining-velocity distill plug-in. Distinct from DiffusionOPSD / Self-OPD / SERF / iTDM / PrefixOPD. It does not supersede `diffusion-opsd` or `self-opd`.
- `seqsc` (2612.02448) is an active sequence-level score-centering plug-in. Distinct from token-level SC / RSC / Grace / TRACE. It does not supersede `trace`, `triage`, `sapo`, `cispo`, `rsc`, or `paper:score-centering-pg`.
- `paper:gradient-aware-scheduling` (2612.00091) is an async GAS coupling gotcha. It does not retarget `sao`.
- `diffusionpond` (2612.03900) is an active online few-step positive/negative matching plug-in. Distinct from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM. It does not supersede `diffusion-opsd` or `self-opd`.
- `adaopd-style-gap` (2612.02892) is an active medical-VLM style-gap OPD/SFT mix. Distinct slug from prefix-replay `adaopd` (2612.00078). It does not supersede `opd` or `adaopd`.
- `neso` (2612.02557) is an active robot-use LLM RL plug-in. Distinct from CANOPY / TD-MPC2 / RecreationWorld. It does not supersede `canopy` or `td-mpc2`.
- `dr-anything` (2612.02821) is an active simulated search-env plug-in. Distinct from Iris live-web SFT-RL climbing. It does not supersede `iris`.
- `programgen` (2612.03336) is an active forward+reverse coding-env factory. Distinct from CodeMidas / ProgramGym / TerminalHorizon. It does not supersede `codemidas`.
- `memrsi` (2611.36706) is an active memory-manager policy-harness RSI plug-in. Distinct from ACE / ACE-RL / RRSI / AIDE2 / Meta2. It does not supersede `ace` or `omp2-harness`.
- `recurloop` (2612.03907) is an active gated RMS-rescaled looped-LM plug-in. Distinct from ELR / SMELT / Loopback / RLT / MoLT / Gated-Loop MoE. It does not supersede `elr`.
- `dstreamer` (2612.04814) is an active acceptance-aligned diffusion-streaming plug-in. Distinct from Uno / S3R / NgramRL / SpecOPD. It does not supersede `miles` or `uno`.
- `tmin` (2612.04874) is an active ZPD env-pool terminal-RL plug-in. Distinct from CodeMidas / T1 / ReTerm / TerminalHorizon. TMax is not a library node. It does not supersede `codemidas`.
- `veilgrpo` (2612.05497) is an active observation-masked GRPO plug-in. Distinct from CANOPY / SAO / RECAP / SuffiCE / FoldGRPO. It does not supersede `canopy` or `sao`.
- `chalice` (2612.04850) is an active hardware-legal FP4 PTQ plug-in. Distinct from Quartet-II / DualQuant / ResCom / SoScale. It does not supersede `quartet-ii`.
- `opsd-recentering` (2612.04920) is an active training-free residual-stream offset after privileged OPSD. Distinct from VISTA / NSD / Steer-Teacher / TRA. It does not supersede `vista`.
- `sled-lora` (2612.05200) is an active metadata-free streaming LoRA expert-discovery plug-in. Distinct from ACLArena / READ. AnySSR is not a library node. It does not supersede `aclarena` or `read-lora`.
- `lead-into-gold` (2612.04365) is an active symbolically generated deduction-mix plug-in. Distinct from OLMo-3 / SYNTH / AutoSFT / Generative Curation. It does not supersede `olmo-3`.
- `cbs-grpo` (2612.07110) is an active GRPO batch-scaling plug-in. Distinct from CISPO / two-clocks-rlvr / NGU / ThinkPrior. It does not supersede `cispo`.
- `dwc` (2612.07748) is an active K-way FKL plus windowed-rollout OPD plug-in. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD. It does not supersede `opd`.
- `vista-mopd` (2612.07534) is an active routing-preserving MOPD IS plug-in. MUST NOT reuse slug `vista`. Distinct from gold-solution VISTA / Open-MOPD / MOPD-Router / RDS-MOPD. It does not supersede `vista` or `open-mopd`.
- `case` (2612.06757) is an active competence-boundary GRPO data plug-in. Distinct from MagicBeanStalk / NGU / ThinkPrior. It does not supersede `cispo`.
- `reactopsd` (2612.07712) is an active reconsideration-conditioned privileged-OPSD plug-in. Distinct from VISTA / ActionOPD / PivotOPD. It does not supersede `vista` or `canopy`.
- `relpo` (2612.06768) is an active resolution-lifted AR–diffusion RL plug-in. Distinct from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL. It does not supersede `a2d`.
- `minimax-sa2` (2612.07395) is an active MiniMax-M4 native sparse-attention plug-in. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA. It does not supersede `sas` or `deepseek-v4`.
- `ophd` (2612.08251) is an active off-policy hindsight-distill plug-in. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD. It does not supersede `opd`.
- `proximal-actor-critic` (2612.10857) is an active BCE+proximal critic plug-in. MUST NOT reuse slug `pact`. Distinct from BPCO / PACT / TPPO / S3AC. It does not supersede `bpco` or `pact`.
- `arg` (2612.11646) is an active failure-only reread-credit plug-in. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. It does not supersede `cispo`.
- `transport-kl` (2612.08976) is an active sampler-side HCT plug-in. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. It does not supersede `trace` or `triage`.
- `trsd` (2612.08430) is an active trust-region self-distill plug-in. Distinct from DCO / InstructReplay / SynthSelf. It does not supersede `olmo-3`.
- `agn` (2612.11064) is an active GRPO group-number plug-in against within-task forgetting. Distinct from endogenous-forgetting-rl / TAR. It does not supersede `cispo`.
- `rte` (2612.10994) is an active recursive task-evolution env plug-in. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm. It does not supersede `codemidas`.
- `resround` (2612.11732) is an active native-NVFP4 residual+rounding plug-in. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. It does not supersede `quartet-ii`.
- `harmony` (2612.11922) is an active weight-free multi-reward plug-in. Distinct from CorrGRPO / DARA / POLPO / LambdaMix. It does not supersede `corrgrpo` or `dara`.
- `content-clipping` (2612.12169) is an active data-source spike rewrite/filter plug-in. Distinct from CISPO / ARG / AGN. It does not supersede `cispo`.
- `sp-opd` (2612.12969) is an active safety-preserving OPD token-mask plug-in. Distinct from OPD / OPSA / opd-safety-backdoor / native-safety-opd. It does not supersede `opd`.
- `blade` (2612.12170) is an active block-local N:M mask-discovery plug-in. Distinct from GradCodeS / Quartet-II. It does not supersede `gradcodes`.
- `paper:peft-scale-placement` (2612.11733) is a PEFT scale/placement gotcha. It does not retarget `lr-matters-lora`.
- `paper:adamw-moment-histories` (2612.11735) is an AdamW moment-history gotcha. Complements `paper:weight-update-leverage`. It does not retarget `muon2`.
- `va-spo` (2612.14253) is an active variance-aware GSPO clip plug-in. Distinct from SAPO / GAPO / skipped VASPO 2610.20516. It does not supersede `sapo`, `gapo`, or `cispo`.
- `trace-grpo` (2612.14890) is an active draft-then-act all-fail salvage plug-in. MUST NOT reuse slug `trace`. Distinct from VeriGate / SPLICE / GRAFT / PICO. It does not supersede `verigate`, `splice`, or `trace`.
- `mimimo` (2612.13385) is an active expert-tied 700B SFT-loop plug-in. Distinct from SMELT Chinchilla / ELR / Gated-Loop MoE. It does not supersede `smelt`, `elr`, or `gated-loop-moe`.
- `refmem` (2612.10052) is an active window-boundary KV-refresh plug-in. Distinct from RLM / MEMENTO / RECAP / SAS. It does not supersede `rlm`, `memento`, or `sas`.
- `searchevo` (2612.15230) is an active frozen-weight search-harness RSI plug-in. Distinct from Iris / NeoHorse-1 / omp2. It does not supersede `omp2-harness`, `iris`, or `neohorse-1`.
- `stopped-sum` (2612.14065) is an active stop-until-both-outcomes GRPO plug-in. Distinct from CISPO / NGU / ThinkPrior / DAPO refill. It does not supersede `cispo`.
- `sc-dllm` (2612.16310) is an active AR→blockwise semi-continuous DLM conversion plug-in. Distinct from SemiCat / Lafa / A2D / JustOPD / BYOD. It does not supersede `semicat` or `a2d`.
- `flowrdm` (2612.16508) is an active representation-MMD flow post-train plug-in. Distinct from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND. It does not supersede `diffusion-opsd` or `self-opd`.
- `care-opd-flow` (2612.16783) is an active calibrated reward-extrapolation multi-teacher flow OPD plug-in. MUST NOT reuse slug `care-opd`. Distinct from prefix-replay CARE-OPD / CARE-PO / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony. It does not supersede `care-opd`, `diffusion-opsd`, or `open-mopd`.
- `cair` (2612.16560) is an active intra-group consensus plus outcome GRPO-host plug-in. Distinct from CISPO / ExpDis / ROAM-GRPO / TAR. It does not supersede `cispo` or `es-reasoning`.
- `coroll` (2612.16393) is an active mixed-version rollout storage plug-in. Distinct from Miles / SAO / NeMo-DCR / ThunderSyncRL / TIDE. It does not supersede `miles` or `sao`.
- `mincpsd` (2612.17933) is an active black-box first-wrong-step then placebo-calibrated self-teacher plug-in. Distinct from VISTA / RC-OPD / Air-OPD / OPD. It does not supersede `vista` or `opd`.
- `bdrl` (2612.18022) is an active expected-success-under-budget-distribution plug-in. Distinct from ES-reasoning / CISPO / CaIR / ROAM-GRPO. It does not supersede `es-reasoning` or `cispo`.
- `powerrl` (2612.17821) is an active concave power-utility multi-reward plug-in. Distinct from Harmony / CorrGRPO / DARA / LambdaMix. It does not supersede `corrgrpo` or `dara`.
- `e2e-lowprec-rl` (2612.18291) is an active native NVFP4/MXFP8 SR-at-sync RL plug-in. MUST NOT reuse slug `bf16-sr`. Distinct from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE. It does not supersede `trace` or `triage`.
- `duet` (2612.18371) is an active discrete binary/ternary update plug-in without an FP master. Distinct from Sparse-BitNet / Error-Diffusion / Sigma-Delta / ScaleQ-1.58 / GradCodeS. It does not supersede `gradcodes` or `sparse-bitnet`.
- `artrl` (2612.21970) is an active online task-rewrite plug-in. Distinct from CodeMidas / TMin / RTE / CANOPY. It does not supersede `codemidas` or `canopy`.
- `scout-opd` (2612.21617) is an active Q2-prefix teacher-target tilt plug-in. MUST NOT reuse slug `scout`. Distinct from SCOUT / OPD / OPDVR. It does not supersede `opd` or `scout`.
- `dige` (2612.20878) is an active granularity-decoupled privileged OPD then RLVR plug-in. Distinct from VISTA / OPD / CISPO. It does not supersede `vista` or `cispo`.
- `sens` (2612.20551) is an active needs-driven synthesizer then OPD then GRPO plug-in. Distinct from J-Zero / OPSE / VISTA. It does not supersede `j-zero`.
- `nextron` (2612.20313) is an active RAM-centric GPU-agnostic train engine. Distinct from Miles / CoRoll / NeMo-DCR / TIDE. It does not supersede `miles`.
- `morl` (2612.24687) is an active multi-orchestration GRPO plus D-UCB curriculum plug-in. Distinct from SAO / Iris / CANOPY. It does not supersede `sao`, `iris`, or `canopy`.
- `pace-curriculum` (2612.23090) is an active progress-aware pre-error-pool curriculum. MUST NOT reuse slug `pace`. Distinct from CANOPY / ReTerm / ArtRL / `method:pace`. It does not supersede `canopy`.
- `anchoropt` (2612.25069) is an active local-runtime-controller harness plug-in. Distinct from omp2 / ActiveSaddler / ParetoSaddler / CLIP AnchorOPT 2511.21188. It does not supersede `omp2-harness`.
- `looped-delta-ngram` (2612.24932) is an active recite-then-answer frozen N-gram memory plug-in. Distinct from ACE / Chorus. It does not supersede `ace`.
- `sage-evolve` (2612.24800) is an active SFT-first blackbox-observation RSI plug-in. Distinct from NeoHorse-1 / J-Zero / AIDE2. It does not supersede `neohorse-1`.
- `paper:sasr-opd-defense` (2612.23878) is an anti-OPD student-conditioned-supervision gotcha. Complements `paper:opd-safety-backdoor` / `paper:native-safety-opd`. It does not retarget `opd`.
- `paper:rhi-web-search` (2612.14010) is a first-vs-last RSI gotcha on web-search harnesses. Complements `paper:harness-elicitation-expansion`. It does not retarget `omp2-harness`, `neohorse-1`, or `searchevo`.
- `dsd` (2612.26111) is an active sign-stratified OPD keep-mask plug-in. Distinct from sparse-opd-supervision / IER-OPD / IDA-OPD. MUST NOT confuse paper TIDE with `method:tide`. It does not supersede `opd`.
- `hprm` (2612.25436) is an active hindsight process RM plug-in. Distinct from TIPS / VeriGate / BPCO / CANOPY. It does not supersede `canopy`, `verigate`, `tips`, or `bpco`.
- `skipstop` (2612.25461) is an active verifier-free think/stop self-distill plug-in. Distinct from When2Think / LoCo / AES / LSD. It does not supersede `cispo`.
- `navrsi` (2612.25663) is an active multi-objective harness RSI plug-in. Distinct from omp2 / ParetoSaddler / ActiveSaddler / AnchorOpt. It does not supersede `omp2-harness` or `neohorse-1`.
- `learned-rotations-grpo` (2612.25732) is an active PP-GRPO activation/grad coding plug-in. Distinct from Miles / CoRoll / NeMo-DCR / TIDE / TRACE. It does not supersede `miles`.
- `paper:wsp-vs-grpo` (2612.25872) is a WSP-vs-GRPO format/termination gotcha. Complements `paper:grpo-vs-rft`. It does not retarget `cispo`.


---

## 5. Fast Navigation Paths (Hops)

The graph connects concepts across 4 node types:
- **`task:<slug>`** (Problem / Benchmark)
- **`method:<slug>`** (Algorithm / Architecture / Optimizer)
- **`paper:<slug>`** (Literature / arXiv reference)
- **`recipe:<slug>`** (Executable PyTorch/JAX implementation)

Canonical query paths:
```
[User Request] "Train an LLM with RL reasoning"
   │
   ▼
1. Query Task: task:math-code-rl-dense
   │
   ▼
2. Resolve SOTA Method: method:cispo (Clipped IS-weight Policy Optimization)
   │
   ├──► 3. Inspect Literature: paper:minimax-m1 / paper:scalerl
   │
   └──► 4. Load Runnable Code: recipe:cispo
```

---

## 6. Querying the Library via CLI

The library provides a zero-dependency CLI (`python -m library`). Prefer `sota` / `decide` over `query`. JSON is first-class (`--json`); `--brief` is the ~10-line tier. `graph/INDEX.md` and the §2 cheat-sheet are L3 derived views — regenerate with `index`, never hand-edit them.

### 6.1 Resolving SOTA for a Task or Domain
```bash
# Look up canonical SOTA method, claims, paper, and recipe for pretraining
python -m library sota "pretrain dense 7B"

# Direct task ID lookup (decision-shaped default)
python -m library sota "task:math-code-rl-dense"

# Brief (~10 lines) and structured JSON
python -m library sota "task:math-code-rl-dense" --brief
python -m library sota "task:parameter-efficient-fine-tuning" --json

# Six-question decision: use / instead / do-not-use / gotchas / code / trust
python -m library decide "task:math-code-rl-dense"
python -m library decide "task:math-code-rl-dense" --json
```

### 6.2 Searching the Graph
```bash
# Keyword query across all nodes
python -m library query "muon2"

# Filter by node type or domain
python -m library query "quantization" --type method
python -m library query "longspike" --domain snn

# Filter only active SOTA nodes
python -m library query "distillation" --sota-only --json
```

### 6.3 Reading Node Content & Walking Neighbors
```bash
# Display node markdown body and metadata
python -m library show "method:cispo"

# Inspect connected edges (papers, tasks, recipes, supersedes)
python -m library walk "method:muon2"

# Find path between any two graph nodes
python -m library path --from "task:pretrain-dense-7b" --to "recipe:muon2-pretraining"
```

### 6.4 Routing, freshness, index, and supersession
```bash
# Rank candidate tasks (scope / out_of_scope / redirects). Never empty without near-misses.
python -m library route "pretrain dense 7B"
python -m library route "pretrain dense 7B" --json

# Freshness queue. Default budget 120 days. Exit 1 if any task current_sota is over budget.
python -m library stale
python -m library stale --max-age-days 120 --json

# Regenerate graph/INDEX.md and this file's §2 cheat-sheet from graph state
python -m library index
python -m library index --json

# Validate: exit 1 only for schema/integrity errors. INDEX.md / cheat-sheet drift is a WARNING (exit 0).
python -m library validate

# Transactional supersession (refuses unless post-conditions hold). --dry-run writes nothing.
python -m library supersede method:new method:old --task task:example --dry-run
```

---

## 7. What "SOTA" Means in This Library

In this library, **SOTA is not a vibe or marketing label**. A method is labeled `status: sota` only when:
1. **Date-stamped**: An explicit `as_of: "YYYY-MM-DD"` or claim date exists.
2. **Benchmark-grounded**: Measured against specific competitive baselines on established benchmarks.
3. **Verifiable**: Contains link to verified literature and reproducible recipes.

---

## 8. Ingesting a Paper (5-Minute Recipe)

1. **Scaffold the templates**:
   ```bash
   python -m library new paper <paper-slug> --title "Paper Title"
   python -m library new method <method-slug> --title "Method Name"
   python -m library new recipe <recipe-slug> --title "Recipe Title"
   ```

2. **Populate metadata**:
   - `paper:<paper-slug>`: arXiv ID, authors, publication date, abstract summary, contributions.
   - `method:<method-slug>`: status, sota_for, supersedes, claims with metric & date, mathematical overview, gotchas.
   - `recipe:<recipe-slug>`: hardware, framework, pip dependencies, runnable code snippet.

3. **Handle Supersession**:
   - If the new method supersedes an older method `method:old-method`, edit `graph/methods/old-method.md`:
     - Change `status: superseded` (or `active`)
     - Add `superseded_by: method:<new-slug>`
   - Update the parent task in `graph/tasks/<task-slug>.md`: update `current_sota`.

4. **Validate**:
   ```bash
   python -m library validate
   ```
   Every PR must pass validation with 0 errors.

5. **Write the receipt**: append a one-paragraph audit entry to `graph/CHANGELOG.md` (format in
   [docs/ingestion-guide.md](docs/ingestion-guide.md) §5). A supersession that updates the new method but
   not the old method and its parent task is an **incomplete write** — do not commit it.

---

## 9. Agent Decision Protocol

This section is the operating protocol for any agent driving this library. The full system design — the
abstraction tower, the contracts behind these rules, and the CLI ergonomics roadmap — is in
[docs/system-design.md](docs/system-design.md). Schema extensions (routing guards, evidence levels,
staleness) are in [docs/ontology.md](docs/ontology.md) §4.1.1.

### 9.1 Decision loop

```
1. ROUTE    user request -> task:<slug>. Try the cheat-sheet (§2) first; if no hit or the request
            plausibly sits near a task boundary, check that task's `scope`, `out_of_scope`, and
            `redirects` before resolving. Follow `redirects` mechanically — they encode hard-won
            negative knowledge ("not this scale", "NOT DoRA"). First hop for "build an agent" is
            task:software-engineering-agent-harness / mini-swe-agent (not multi-agent, not SAO).
            Building a harness kernel → task:agent-harness-runtime / omp2; running SWE-bench → mini-swe-agent.
2. RESOLVE  `python -m library sota <task>` or `python -m library decide <task>` -> method + claims + papers + recipes.
3. VERIFY   weight each claim by evidence (verified + evidence_level) and freshness
            (as_of / last_reviewed). If a task's current_sota is older than 4 months, say so in your
            answer and re-check literature before committing an expensive plan.
4. EXECUTE  `python -m library show recipe:<slug>`; check `target_hardware` and `pip_dependencies`
            against the user's actual budget before promising anything.
5. WRITE    if you discovered something the graph lacks: ingest per §8, appending a receipt to
            `graph/CHANGELOG.md`. Ingestion includes the supersession check (§8 step 3).
```

### 9.2 Token discipline

- **Remote first**: if you are working against the GitHub remote (no local clone), fetch the compiled
  graph in one call — `gh api repos/j8ckfi/library/contents/dist/graph.json` (CI keeps it fresh) — and
  fall back to per-node `contents/` fetches only for files you will act on.
- Prefer `sota` / `decide` over `query` (one call returns the whole resolution path); prefer `query --json` for
  scripted filtering; use `show` only on the specific nodes you will act on; use `walk`/`path` only when
  `sota`/`query` leave a genuine traversal question open.
- Never re-derive what a single `validate` can tell you; run it after every write and before reporting
  graph changes.

### 9.3 Trust calibration

- `verified: true` + comparator baseline is the only basis for a default recommendation.
- `evidence_level` ranks claims: `peer-reviewed` > `preprint` > `unofficial-repro` > `self-reported`.
- A `current_sota[].as_of` older than ~4 months means **stale**: the routing may still be right, but the
  rank order deserves a literature re-check before you stake a training run on it.
