# Graph Change Log

Audit log for all mutations to the knowledge graph: new nodes, supersessions, status changes, and
staleness reviews. One entry per mutation, newest first. Reverts append a reversion receipt — never
rewrite history. Format: [docs/ingestion-guide.md](../docs/ingestion-guide.md) §5.

---

### 2026-12-17 — weekday SOTA sweep (DSD, HPRM, SkipStop, NavRSI, Learned Rotations GRPO, WSP vs GRPO)
- Five active plug-ins plus one claim note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-17 Librarian weekday sweep after merged PR 88 (watermark 2612.25069 ingest / listing considered 2612.25148, 9c57c4b + regen 1ecdbe7, 2743 nodes / 11577 edges). Covers Wednesday 16 Dec 2026 evening through Thursday 17 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.25148 plus HF Daily 2026-12-16 leftovers / 2026-12-17. Highest ingested paper this sweep is DSD 2612.26111. Listing considered moves to 2612.27220. Distinct `dsd` from sparse-opd-supervision / IER-OPD / IDA-OPD / AOPD / CreditFilter / GMTS (MUST NOT confuse paper TIDE with method:tide). Distinct `hprm` from TIPS / BPCO / PACT / VeriGate / CANOPY. Distinct `skipstop` from When2Think / LoCo / AES / LSD. Distinct `navrsi` from omp2 / ParetoSaddler / ActiveSaddler / AnchorOpt / RRSI / Meta2. Distinct `learned-rotations-grpo` from Miles / CoRoll / NeMo-DCR / TIDE / TRACE. Distinct `wsp-vs-grpo` from CISPO / paper:grpo-vs-rft.
- SKIP (considered, not ingested): Dual-Null LoRA 2612.25563; StreamDuo 2612.26075; STIR; SP-LoRA; AuraWorld; MolmoWeb2; OVERTONE; Trading Loops for Layers; Markov-Consistent PO; looped-LM claim 2612.25599; modality-aware OPD 2612.26839. Honor AnchorOpt 2612.25069 as previous ingest high.

### 2026-12-17 — ingest method:dsd (active on task:student-distillation; does not supersede method:opd / method:sparse-opd-supervision / method:ier-opd)
- Added paper:dsd, method:dsd, recipe:dsd (`code_status: released`, baidu-frontier-research/DSD).
- Status active (`sota_for: []`). Sign-stratified |A_t| keep-mask on reverse-KL OPD. ρ=0.4. 1.5B math Avg 35.22 vs vanilla OPD 33.24 (+5.96%) / paper TIDE 33.69 / teacher 34.41; 14B→4B 22.46 vs 22.06; Qwen3-14B code 55.47 vs 53.89; Coder-30B-A3B 55.79 vs 54.73. MUST NOT confuse paper TIDE with method:tide. Distinct from sparse-opd-supervision / IER-OPD / IDA-OPD.

### 2026-12-17 — ingest method:hprm (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:tips / method:verigate / method:bpco)
- Added paper:hprm, method:hprm, recipe:hprm (`code_status: announced`, WLS04/HPRM empty as of 2026-12-17). Mentions on task:all-zero-verifier-groups / task:token-level-critic-rl.
- Status active (`sota_for: []`). Scoring token at each step reads the full trajectory via a modified attention mask in one forward pass. +11.7pp vs sparse, +2.6 vs BiPRM, +5.7 vs Causal PRM, +8.3 vs HPO; ALFWorld/ScienceWorld/Endless-Terminal F1 vs causal +7.0/+4.1/+5.1. Distinct from TIPS / BPCO / PACT / VeriGate / CANOPY.

### 2026-12-17 — ingest method:skipstop (active on task:math-code-rl-dense; does not supersede method:cispo / method:when2think)
- Added paper:skipstop, method:skipstop, recipe:skipstop (`code_status: none`, `repo_url: none found`; github.com/SkipStop is not this paper).
- Status active (`sota_for: []`). Verifier-free think/stop self-distillation from frozen self as teacher. Qwen3-8B LoRA 40% fewer tokens than thinking mode at −0.52 acc; easy skip 40% / −55% tokens; hard skip 12% / −36%; multi-turn 23–35% thinking-token save, ≤2.9pt loss. Sibling of When2Think / LoCo / AES / LSD.

### 2026-12-17 — ingest method:navrsi (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:paretosaddler / method:anchoropt)
- Added paper:navrsi, method:navrsi, recipe:navrsi (`code_status: released`, UCSB-AI/NavRSI). Mention on task:agentic-rsi-routing-posttrain.
- Status active (`sota_for: []`). Multi-objective harness RSI using evolving Pareto frontier plus NavSkill. Highest HV in 23/30; median +23% HV vs strongest baseline; AgentDyn/DTAP/TB2/SWE L2 1.54/1.60/1.35/1.37 vs Meta-Harness 1.47/1.53/1.20/1.33. Distinct from omp2 / ParetoSaddler / ActiveSaddler / AnchorOpt / RRSI / Meta2. daiguangzhao/NavRSI is not the train repo.

### 2026-12-17 — ingest method:learned-rotations-grpo (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:coroll / method:nemo-dcr)
- Added paper:learned-rotations-grpo, method:learned-rotations-grpo, recipe:learned-rotations-grpo (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Orthogonal coding bases for activation/grad compression in pipeline-parallel GRPO. 11.46× payload; Qwen2.5-Math-1.5B MATH-500 avg@8 62.4% vs original basis 21.2% vs uncompressed GRPO 63.0%; packed 2.81× at emulated 20 Mbit/s. Distinct from Miles / CoRoll / NeMo-DCR / TIDE / TRACE.

### 2026-12-17 — ingest paper:wsp-vs-grpo (claim note on task:math-code-rl-dense / method:cispo; does not retarget method:cispo)
- Added paper:wsp-vs-grpo (no method/recipe). Weight-space programming is format/termination repair, not a GRPO substitute. On parsed-base questions WSP improves 1/20 settings vs GRPO 12. Constrained decoding matches WSP without weight edits. Code day333/wsp-vs-grpo. Complements paper:grpo-vs-rft. Not a training method.

### 2026-12-16 — weekday SOTA sweep (MORL, PACE curriculum, AnchorOpt, Looped Delta N-gram, Sage Evolve, SASR)
- Five active plug-ins plus one claim note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-16 Librarian weekday sweep after merged PR 87 (watermark 2612.21970 ingest / listing considered 2612.22962, 990ed76 + regen a81fe5b, 2727 nodes / 11502 edges). Covers Tuesday 15 Dec 2026 evening through Wednesday 16 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.22962 plus HF Daily 2026-12-15 leftovers / 2026-12-16. Highest ingested paper this sweep is AnchorOpt 2612.25069. Listing considered moves to 2612.25148. Distinct `morl` from SAO / Iris / CANOPY. Distinct `pace-curriculum` from method:pace / CANOPY / ReTerm / ArtRL (MUST NOT reuse slug pace). Distinct `anchoropt` from omp2 / ActiveSaddler / ParetoSaddler / CLIP AnchorOPT 2511.21188. Distinct `looped-delta-ngram` from ACE / Chorus. Distinct `sage-evolve` from NeoHorse-1 / J-Zero / AIDE2. Distinct `sasr-opd-defense` from SP-OPD / opd-safety-backdoor / native-safety-opd.
- SKIP (considered, not ingested): CoCo-Alpha 2612.23219; GRPO length-penalty 2612.23441; DLSP 2612.23076; SoloSpec 2612.23239; SAFER 2612.23791; SpeCo 2612.23918; LoopServe leftover; AtomHarness 2612.22959 leftover; SuperSafe 2612.22962 leftover; CoGrow leftover; Poisson-Kernel 2612.12933 leftover; Delta-Softmax 2612.20844 leftover. Honor ArtRL 2612.21970 as previous ingest high.

### 2026-12-16 — ingest method:morl (active on task:agentic-async-rl; does not supersede method:sao / method:iris / method:canopy)
- Added paper:morl, method:morl, recipe:morl (`code_status: announced`, zzjweb/AgentMORL 404 as of 2026-12-16). Mentions on task:web-search-agent-rl / task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Independent per-orchestration GRPO groups plus D-UCB curriculum over a fixed pool. Qwen2.5-3B-Ins Search QA avg EM 43.3 vs ReAct+RL 38.0 (+5.3); 7B 49.5 vs +7.0. D-MORL about 3/5 rollouts per query. Distinct from SAO / Iris / CANOPY.

### 2026-12-16 — ingest method:pace-curriculum (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:pace / method:reterm)
- Added paper:pace-curriculum, method:pace-curriculum, recipe:pace-curriculum (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Progress-aware category/context curriculum over a persistent pre-error pool plus skill-OPSD incidence weighting. MUST NOT reuse slug `pace`. Qwen3-4B ALFWorld 92.15% vs Skill-SD +7.30 / OPID +8.76; Search Avg 49.78% vs OPID +4.72; ~32% fewer nominal queries than OPID. Distinct from CANOPY / ReTerm / ArtRL / method:pace.

### 2026-12-16 — ingest method:anchoropt (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:activesaddler / method:paretosaddler)
- Added paper:anchoropt, method:anchoropt, recipe:anchoropt (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Backward-localized local runtime controllers inside a fixed agent loop. BFCL Agent Memory Gemma 4 12B TEST 19.0→30.0; MiniMax M2.5 TEST 42.7→46.7; GEPA composition Granite 4.2-30B 36/84 vs GEPA 30/84 vs AnchorOpt 29/84; τ-bench airline Granite 4.1-30B pass¹ +16.2 / pass⁴ +35.0. Distinct from omp2 / ActiveSaddler / ParetoSaddler / CLIP AnchorOPT 2511.21188.

### 2026-12-16 — ingest method:looped-delta-ngram (active on task:agent-memory; does not supersede method:ace / method:chorus)
- Added paper:looped-delta-ngram, method:looped-delta-ngram, recipe:looped-delta-ngram (`code_status: announced`, af-74413592/looped-delta-ngram).
- Status active (`sota_for: []`). Recite-then-answer readout of a forward-written 1–3-gram table on a frozen backbone. Qwen3-8B 499/1307 memory vs 21 closed-book vs 916 full-context (53.4% of full-context memory gain); recitation +17.5pp vs direct readout; Bucket-Delta 95.8% vs Mean-Slot 25.0% at 16-round overwrite. Distinct from ACE / Chorus.

### 2026-12-16 — ingest method:sage-evolve (active on task:agentic-rsi-routing-posttrain; does not supersede method:neohorse-1 / method:j-zero / method:aide2)
- Added paper:sage-evolve, method:sage-evolve, recipe:sage-evolve (`code_status: announced`, InternLM/Sage-Evolve).
- Status active (`sota_for: []`). SFT-first RSI plus blackbox Sage Atlas. Sage-Evolve-35B-A3B LongBench v2 66.00 vs Qwen3.5-35B-A3B 58.05 / Base 52.09; MRCR v2 256K 95.84 vs 39.32 / 12.92; Atlas three-domain macro 69.94 vs Base 36.03. 24 autonomous iterations. Distinct from NeoHorse-1 / J-Zero / AIDE2.

### 2026-12-16 — ingest paper:sasr-opd-defense (claim note on task:student-distillation / method:opd; does not retarget method:opd)
- Added paper:sasr-opd-defense (no method/recipe). SASR decouples teacher top-1 from student-conditioned OPD supervision; up to −7.26pp student accuracy vs the evaluated SOTA defense. Complements paper:opd-safety-backdoor / paper:native-safety-opd. Not a training method.

### 2026-12-15 — weekday SOTA sweep (ArtRL, SCOUT-OPD, DIGE, SENS, NexTron)
- Five active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-15 Librarian weekday sweep after merged PR 86 (watermark 2612.18371 ingest / listing considered 2612.19037, d9a7318, 2712 nodes / 11417 edges). Covers Monday 14 Dec 2026 evening through Tuesday 15 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.19037 plus HF Daily 2026-12-14 leftovers / 2026-12-15. Highest ingested paper this sweep is ArtRL 2612.21970. Listing considered moves to 2612.22962. Distinct `artrl` from CodeMidas / TMin / RTE / CANOPY. Distinct `scout-opd` from SCOUT / OPD / OPDVR (MUST NOT reuse slug scout). Distinct `dige` from VISTA / OPD / CISPO. Distinct `sens` from J-Zero / OPSE / VISTA. Distinct `nextron` from Miles / CoRoll / NeMo-DCR / TIDE.
- SKIP (considered, not ingested): LoopServe 2612.20507; AtomHarness 2612.22959; SuperSafe 2612.22962; CoGrow 2612.18192 leftover; APEX 2612.19853; PROF 2612.22800; Coda KV 2612.22688; DeltaLoop 2612.22671; Private Adapters 2612.22920; Operator LM 2612.22806; Coherent Parallel Drafting; DSparse; Clocked HRM; Nex N3-266B-Base; Kerf; REDUCE; ReCoIL; Humor Tax; RLVR reward-hacking verifier-truth gap; 12-14 leftovers already listed (CoWISE, RSI-Compass, WaveRL, ResiSight, AnyTool-Agent, Config2Weights, Async Attention, Planeswalkers, SROT, Gordian, DartMoQP, LD-SFT). Honor DUET 2612.18371 as previous ingest high. OPHD 2612.08251 and CARE-OPD-flow 2612.16783 already ingested.

### 2026-12-15 — ingest method:artrl (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:canopy / method:tmin)
- Added paper:artrl, method:artrl, recipe:artrl (`code_status: released`, facebookresearch/ArtRL). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Trace-guided online rewrite of instruction / env / reference / verifier when a task yields no signal. Qwen3.5-9B TB2.1 22.2%→40.2% vs fixed-task RL 31.0% / Tmax-9B 26.5 on 15K; 35B-A3B 31.7→46.1 vs 39.6; 122B-A10B 42.9→56.0 vs 50.8. Distinct from CodeMidas / TMin / RTE / CANOPY.

### 2026-12-15 — ingest method:scout-opd (active on task:student-distillation; does not supersede method:opd / method:scout / method:opdvr)
- Added paper:scout-opd, method:scout-opd, recipe:scout-opd (`code_status: released`, ddll8/SCOUT-OPD).
- Status active (`sota_for: []`). Student continuation outcomes tilt frozen-teacher targets at Q2 prefixes. Qwen3-8B teacher → 0.6B/1.7B/4B Pass@8 +2.95/+4.20/+4.66 vs vanilla OPD; Avg@8 +1.69/+1.74/+2.13; ~0.004% tokens; 2.0–7.6× cheaper vs SPOT/OPDVR/GC-OPD. MUST NOT reuse slug `scout`. Distinct from SCOUT / OPD / OPDVR.

### 2026-12-15 — ingest method:dige (active on task:privileged-teacher-opsd; does not supersede method:vista / method:opd / method:cispo)
- Added paper:dige, method:dige, recipe:dige (`code_status: none`, `repo_url: none found`). Mentions on task:student-distillation / task:math-code-rl-dense.
- Status active (`sota_for: []`). Token-level imitation plus reasoning-step information (teacher belief in GT) with discounted future-info returns, then teacher-free RLVR. Qwen3-4B/8B non-thinking nine-bench 39.27→63.60 vs GRPO 57.82 / OPD 57.61 / G-OPD 58.90; 8B 42.25→64.02 vs GRPO 52.24 / OPD 60.44 / G-OPD 61.08. Distinct from VISTA / OPD / CISPO.

### 2026-12-15 — ingest method:sens (active on task:data-free-self-evolution; does not supersede method:j-zero / method:opse / method:vista)
- Added paper:sens, method:sens, recipe:sens (`code_status: none`, `repo_url: none found`). Mention on task:student-distillation.
- Status active (`sota_for: []`). One GRPO cold start on 1024 DAPO then teacher–student KL → synthesizer GRPO → OPD → GRPO. Qwen3-4B T10 68.05 vs T1 43.77 (+24.28); AIME24 28.96%→60.42%. Distinct from J-Zero / OPSE / VISTA.

### 2026-12-15 — ingest method:nextron (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:coroll / method:nemo-dcr)
- Added paper:nextron, method:nextron, recipe:nextron (`code_status: announced`, Physion-Labs/nextron-python is the cloud SDK, not the engine).
- Status active (`sota_for: []`). RAM-centric GPU-agnostic train engine. Up to 54.9% MFU BF16; 1.13–6.6× Megatron Bridge per-GPU; Qwen3.8-27B GRPO 16 GPUs 1.30× veRL FSDP2 / 2.19× veRL Megatron / 3.26× Miles. Distinct from Miles / CoRoll / NeMo-DCR / TIDE.

### 2026-12-14 — weekday SOTA sweep (MinCPSD, BDRL, PowerRL, e2e-lowprec-rl, DUET)
- Five active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-14 Librarian weekday sweep after merged PR 85 (watermark 2612.16783 ingest / listing considered 2612.17347, 2278ae8, 2697 nodes / 11334 edges). Covers Friday 11 Dec 2026 evening through Monday 14 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.17347 plus HF Daily 2026-12-11 leftovers / 2026-12-12 / 2026-12-13 / 2026-12-14. Highest ingested paper this sweep is DUET 2612.18371. Listing considered moves to 2612.19037. Distinct `mincpsd` from VISTA / RC-OPD / Air-OPD / OPD. Distinct `bdrl` from ES-reasoning / CISPO / CaIR / ROAM-GRPO. Distinct `powerrl` from Harmony / CorrGRPO / DARA / LambdaMix. Distinct `e2e-lowprec-rl` from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE (MUST NOT reuse slug bf16-sr). Distinct `duet` from Sparse-BitNet / Error-Diffusion / Sigma-Delta / ScaleQ-1.58 / GradCodeS.
- SKIP (considered, not ingested): Planeswalkers/GGCA 2612.17813; SROT 2612.18543; Gordian/NoLo 2612.18111; DartMoQP 2612.18252; LD-SFT 2612.18000; AnyTool-Agent/EGPO 2612.12533 leftover; ResiSight 2612.16368 leftover; Unison; RedRSI-RL; ColorGUI; CoWISE; WaveRL; Adaptive-TIR; DADR; FluxLoRA; Config2Weights; CheckmateRTL; VEL; ECS; claim notes manifold-recrystallization 2612.17909, pretrain-landscape 2612.18699, multi-stream residuals 2612.18878, specgd-row-norm 2612.17944; RSI-Compass; SafeLoop; PrismCache; MoER; SWOGS; ProPO; lora-uniform-rank 2612.18087. Honor 12-11 SKIPs (CS-LoRA, Tree-MSA, Ungrafted Shampoo, PipeTempo, HarnessWeaver, B-MEM, Let's Fail Step by Step, CF-MoE, KT-FT, CTKD, LoopBit, ErrorBook-RSI, Glial-MoE, GUIDE, HeCo, CSND, OPQSpec, SRD suppress-release, Language Denoising, FM-Pochi-32B, ASSAY, Iterative Value-Guided Tilting, thinking-collapse). Honor CARE-OPD-flow 2612.16783 as previous ingest high.

### 2026-12-14 — ingest method:mincpsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:opd / method:rc-opd)
- Added paper:mincpsd, method:mincpsd, recipe:mincpsd (`code_status: released`, jimmylihui/MinCPSD). Mention on task:student-distillation.
- Status active (`sota_for: []`). Black-box teacher locates earliest wrong step then placebo-calibrated self-teacher. Qwen3-4B all-fail AIME/HMMT pass@4 2→13 vs OPSD 5 / SFT collapse; 8B 6→14 vs OPSD 11; three rounds 17/20. Distinct from VISTA / RC-OPD / Air-OPD / OPD.

### 2026-12-14 — ingest method:bdrl (active on task:passk-reasoning-coverage; does not supersede method:es-reasoning / method:cispo)
- Added paper:bdrl, method:bdrl, recipe:bdrl (`code_status: none`, `repo_url: none found`; emnlp2026anonymous/BDRL is unrelated). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Expected success under a distribution over test-time sampling budgets. Qwen3-4B BeyondAIME GRPO pass@1 4.0→9.4 but pass@4096 65.0→55.0; BDRL-K8 9.6 / 83.0. Distinct from ES-reasoning / CISPO / CaIR / ROAM-GRPO.

### 2026-12-14 — ingest method:powerrl (active on task:multi-reward-rlvr; does not supersede method:corrgrpo / method:dara / method:harmony)
- Added paper:powerrl, method:powerrl, recipe:powerrl (`code_status: announced`, Zanette-Labs/PowerRL HTML-only). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Concave power utilities; r=0.5 advantage rewrite. AIME24/25/MMLU-Pro HV 0.356/0.275/0.395 vs ORBIT 0.319/0.243/0.377; mid AIME25 29.0 at 3.3K vs ORBIT 26.0 at 4.9K. Distinct from Harmony / CorrGRPO / DARA / LambdaMix.

### 2026-12-14 — ingest method:e2e-lowprec-rl (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage / method:bf16-sr)
- Added paper:e2e-lowprec-rl, method:e2e-lowprec-rl, recipe:e2e-lowprec-rl (`code_status: none`, `repo_url: none found`). Mention on task:agentic-async-rl. Routing guard on method:bf16-sr / method:fair-cast / method:trace.
- Status active (`sota_for: []`). Native NVFP4/MXFP8 with SR at every weight sync. Inkling 2 Mini 26B TMax FP4-SR 8.0±1.1 vs FP4-RN 3.3±0.7 vs BF16-RN 3.6±0.9. MUST NOT reuse slug `bf16-sr`. Distinct from TRACE / TRIAGE / BF16+SR / Fair Cast / miniTE.

### 2026-12-14 — ingest method:duet (active on task:full-lowbit-finetune; does not supersede method:gradcodes / method:sparse-bitnet)
- Added paper:duet, method:duet, recipe:duet (`code_status: announced`, HYU-VAIL/DUET README-only). Mention on task:1bit-extreme-quantization.
- Status active (`sota_for: []`). Discrete binary/ternary updates without FP master. Qwen3-235B-A22B ternary FT 4×H200 102.9 GiB/GPU, 8.8× vs STE 908 / 6.8× vs ECO 703; avg 90.15 vs ECO 89.87. Distinct from Sparse-BitNet / Error-Diffusion / Sigma-Delta / ScaleQ-1.58 / GradCodeS.

### 2026-12-11 — weekday SOTA sweep (SC-dLLM, FlowRDM, CARE-OPD-flow, CaIR, CoRoll)
- Five active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-11 Librarian weekday sweep after merged PR 84 (watermark 2612.15230 ingest / listing considered 2612.15489, baab407, 2682 nodes / 11241 edges). Covers Thursday 10 Dec 2026 evening through Friday 11 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.15489 plus HF Daily 2026-12-10 leftovers / 2026-12-11. Highest ingested paper this sweep is CARE-OPD-flow 2612.16783. Listing considered moves to 2612.17347. Distinct `sc-dllm` from SemiCat / Lafa / A2D / JustOPD / BYOD. Distinct `flowrdm` from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND. Distinct `care-opd-flow` from prefix-replay method:care-opd / CARE-PO / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony (MUST NOT reuse slug care-opd). Distinct `cair` from CISPO / ExpDis / ROAM-GRPO / TAR. Distinct `coroll` from Miles / SAO / NeMo-DCR / ThunderSyncRL / TIDE.
- SKIP (considered, not ingested): CS-LoRA 2612.16596; Tree-MSA 2612.16864; Ungrafted Shampoo 2612.16785; PipeTempo 2612.17260; HarnessWeaver 2612.16328; B-MEM 2612.16400; Let's Fail Step by Step 2612.15491; CF-MoE 2612.16587; KT-FT 2612.13730; CTKD 2612.16905; LoopBit; ErrorBook-RSI; Glial-MoE; GUIDE; HeCo; CSND; OPQSpec; SRD suppress-release; Language Denoising; FM-Pochi-32B; ASSAY; Iterative Value-Guided Tilting; thinking-collapse 2612.17319. Honor 12-10 SKIPs (MiniMax Code, Async Attention, DiZO, MixLoop, Direct Mixture Optimization, AnchorNorm, MintZero, EvoHint, SPKD, OPSDM, ProofKV, WaDi/LEAN). Honor SearchEvo 2612.15230 as previous ingest high.

### 2026-12-11 — ingest method:sc-dllm (active on task:continuous-diffusion-lm-pretrain; does not supersede method:semicat / method:a2d / method:lafa)
- Added paper:sc-dllm, method:sc-dllm, recipe:sc-dllm (`code_status: released`, xyangzhou/SC-dLLM). Mention on task:diffusion-lm-ar-delta-recycle.
- Status active (`sota_for: []`). AR→blockwise semi-continuous DLM conversion. Qwen2.5-Instruct 1.5B / 7B overall 46.8 / 63.89 vs Fast-dLLM v2 45.0 / 60.3; \(\tau=0.9\) HumanEval Plus / MBPP Plus +1.83 / +8.47 at 1.27× / 1.14×. Distinct from SemiCat / Lafa / A2D / JustOPD / BYOD.

### 2026-12-11 — ingest method:flowrdm (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:diffusionart)
- Added paper:flowrdm, method:flowrdm, recipe:flowrdm (`code_status: released`, vita-epfl/FlowRDM).
- Status active (`sota_for: []`). Representation MMD flow post-train. SD3.5-M total reward 2.014→3.215 vs DiffusionART 3.100 / DiffusionNFT 3.121; FLUX 3.198 vs 3.106 / 2.995; Wan2.2 0.52 vs 0.22. Distinct from DiffusionOPSD / Self-OPD / DiffusionART / MEND / DiffusionPOND.

### 2026-12-11 — ingest method:care-opd-flow (active on task:posttrain-diffusion; does not supersede method:care-opd / method:diffusion-opsd / method:open-mopd)
- Added paper:care-opd-flow, method:care-opd-flow, recipe:care-opd-flow (`code_status: announced`, tankuccino/CARE-OPD 404). Mentions on task:student-distillation / task:multi-reward-rlvr. Routing guard on method:care-opd.
- Status active (`sota_for: []`). \(\tilde{\mu}_{m,j}=\mu_{\mathrm{ref}}+\lambda_m(\mu_m-\mu_{\mathrm{ref}})\). SD3.5-M LoRA r=32 dense Pick / OCR / GenEval 23.70 / 95.09 / 97.00 in 4.1h vs teachers 23.70 / 93.77 / 95.08. MUST NOT reuse slug `care-opd`. Distinct from CARE-OPD prefix-replay / LMOPD / Open-MOPD / DiffusionOPSD / PrefixOPD / Harmony.

### 2026-12-11 — ingest method:cair (active on task:math-code-rl-dense; does not supersede method:cispo / method:expdis / method:es-reasoning)
- Added paper:cair, method:cair, recipe:cair (`code_status: released`, shi-rq/CaIR). Mention on task:passk-reasoning-coverage.
- Status active (`sota_for: []`). Intra-group consensus plus outcome: \(r_{\mathrm{in}}=(N-|C_p|)/(N-1)\); \(r=r_{\mathrm{ex}}(1+\beta r_{\mathrm{in}})\). AIME2025 Qwen3-8B Pass@1 42.2 vs GRPO 36.5 / DAPO 41.3, Pass@256 81.6 vs 67.8 / 77.4. Distinct from CISPO / ExpDis / ROAM-GRPO / TAR.

### 2026-12-11 — ingest method:coroll (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:sao / method:nemo-dcr)
- Added paper:coroll, method:coroll, recipe:coroll (`code_status: none`, `repo_url: none found`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Dense BF16 anchor plus sparse consecutive-step deltas. Consecutive 0.32–0.43% of BF16 bytes; up to 2.90× vs Laminar / 2.53× vs PSRL; 73.3% 4-version mem cut. Distinct from Miles / SAO / NeMo-DCR / ThunderSyncRL / TIDE.

### 2026-12-10 — weekday SOTA sweep (VA-SPO, TRACE-GRPO, MiMiMo, RefMem, SearchEvo, stopped-sum; rhi-web-search)
- Six active plug-ins plus one claim note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-10 Librarian weekday sweep after merged PR 83 (watermark 2612.12969 ingest / listing considered 2612.13684, e135de9, 2663 nodes / 11107 edges). Covers Wednesday 09 Dec 2026 evening through Thursday 10 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.13684 plus HF Daily 2026-12-09 leftovers / 2026-12-10. Highest ingested paper this sweep is SearchEvo 2612.15230. Listing considered moves to 2612.15489. Distinct `va-spo` from SAPO / GAPO / skipped VASPO 2610.20516. Distinct `trace-grpo` from method:trace / VeriGate / SPLICE / GRAFT / PICO (MUST NOT reuse slug trace). Distinct `mimimo` from SMELT / ELR / Gated-Loop MoE. Distinct `refmem` from RLM / MEMENTO / RECAP / SAS. Distinct `searchevo` from Iris / NeoHorse-1 / omp2. Distinct `stopped-sum` from CISPO / NGU / ThinkPrior / C-GRPO / DAPO refill.
- SKIP (considered, not ingested): MiniMax Code 2612.13801; Async Attention 2612.13771; DiZO 2612.15221; MixLoop 2612.15467; Direct Mixture Optimization 2612.14712; AnchorNorm 2612.14305; MintZero 2612.15016; EvoHint 2612.15347; SPKD 2612.14931; OPSDM 2612.14993; ProofKV 2612.14415; WaDi/LEAN. HF Daily 2026-12-09 leftover MiMiMo 2612.13385 ingested (missed on 12-09 SKIP). Honor 12-09 SKIPs (Loop Closes, Task Vector Reuse, StreamAPD, F2R, RFS, ECOS slug clash). Prior SKIP stays skipped. Honor SP-OPD 2612.12969 as previous ingest high.

### 2026-12-10 — ingest method:va-spo (active on task:math-code-rl-moe; does not supersede method:sapo / method:gapo / method:cispo)
- Added paper:va-spo, method:va-spo, recipe:va-spo (`code_status: released`, shufangxun/vaspo). Mentions on task:mllm-rl-prompt-curriculum / task:math-code-rl-dense.
- Status active (`sota_for: []`). Variance-aware GSPO sequence clip from group reward \(\sigma_r\). Qwen3-VL-2B/8B avg 39.26/49.56 vs DAPO 38.28/47.81 / GSPO 38.22/47.75; Qwen3-1.7B/8B text 45.5/60.7 vs DAPO 44.6/59.5 / GSPO 44.4/59.7. Distinct from SAPO / GAPO / skipped VASPO 2610.20516.

### 2026-12-10 — ingest method:trace-grpo (active on task:all-zero-verifier-groups; does not supersede method:verigate / method:splice / method:trace)
- Added paper:trace-grpo, method:trace-grpo, recipe:trace-grpo (`code_status: released`, Andyldm/trace-grpo). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Draft-then-act in-context salvage of all-fail GRPO groups. FrozenLake Qwen3-0.6B 0.706 vs GRPO 0.578; BFCL 52.5 vs 45.0/40.0/45.0/42.5. MUST NOT reuse slug `trace`. Distinct from VeriGate / SPLICE / GRAFT / PICO / Repair Witnesses / Harness-S.

### 2026-12-10 — ingest method:mimimo (active on task:compute-matched-moe-looped-pretrain; does not supersede method:smelt / method:elr / method:gated-loop-moe)
- Added paper:mimimo, method:mimimo, recipe:mimimo (`code_status: none`, `repo_url: none found`). Mention on task:elastic-depth-looped-lm.
- Status active (`sota_for: []`). Expert-tied 700B HySparse2 SFT loop. Val 0.571 vs upcycling 0.573 / vanilla 0.643; DeepSWE 44.0% vs vanilla 23.0 / model-loop 37.2 / upcycling 45.1; 83K vs 122K tokens. Distinct from SMELT Chinchilla / ELR / Gated-Loop MoE.

### 2026-12-10 — ingest method:refmem (active on task:long-context-prompt-offload; does not supersede method:rlm / method:memento / method:sas)
- Added paper:refmem, method:refmem, recipe:refmem (`code_status: released`, atom-llm/atom). Mention on task:posttrain-attention-sparsification. HF Daily 2026-12-10 leftover before 2612.13684 cutoff.
- Status active (`sota_for: []`). Window-boundary adaptive KV refresh. Qwen3-4B-Thinking RLVR +5.4 vs full +6.1 (p=0.2); DMS +3.6; text compaction −0.9; H200 479k vs 163k. Distinct from RLM / MEMENTO / RECAP / SAS.

### 2026-12-10 — ingest method:searchevo (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:iris / method:neohorse-1)
- Added paper:searchevo, method:searchevo, recipe:searchevo (`code_status: none`, `repo_url: none found`; kc0ed/SearchEVO is unrelated). Mentions on task:web-search-agent-rl / task:agentic-rsi-routing-posttrain.
- Status active (`sota_for: []`). Frozen-weight 7-layer search harness RSI. Qwen3.5-9B DRACO 52.85 (+10.09) / ResearchRubrics 54.67 (+7.03). Distinct from Iris / NeoHorse-1 / omp2.

### 2026-12-10 — ingest method:stopped-sum (active on task:math-code-rl-dense; does not supersede method:cispo / method:ngu / method:thinkprior)
- Added paper:stopped-sum, method:stopped-sum, recipe:stopped-sum (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Stop until both outcomes plus a predictable baseline; DAPO refill is weight-neutral. Qwen2.5-Math-1.5B LoRA MATH500 0.463 vs GRPO 0.382. Distinct from CISPO / NGU / ThinkPrior / C-GRPO / DAPO refill.

### 2026-12-10 — ingest paper:rhi-web-search (claim note on task:agent-harness-runtime / task:agentic-rsi-routing-posttrain; does not retarget method:omp2-harness / method:neohorse-1 / method:searchevo)
- Added paper:rhi-web-search. Linked from method:searchevo / method:omp2-harness / method:neohorse-1. Complements paper:harness-elicitation-expansion. paper:searchevo does not cite this note (cycle break).
- First-vs-last RSI comparisons mislead; RHI does not accumulate on web-search creator–executor loops. Does not retarget omp2, NeoHorse-1, or SearchEvo.

### 2026-12-09 — weekday SOTA sweep (ResRound, Harmony, Content Clipping, SP-OPD, BLADE; peft-scale-placement, adamw-moment-histories)
- Five active plug-ins plus two claim notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-09 Librarian weekday sweep after merged PR 82 (watermark 2612.11646 ingest / listing considered 2612.11651, 7de8128, 2646 nodes / 11010 edges). Covers Tuesday 08 Dec 2026 evening through Wednesday 09 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.11651 plus HF Daily 2026-12-08 leftovers / 2026-12-09. Highest ingested paper this sweep is SP-OPD 2612.12969. Listing considered moves to 2612.13684. Distinct `resround` from Quartet-II / DualQuant / ResCom / SoScale / CHALICE. Distinct `harmony` from CorrGRPO / DARA / POLPO / LambdaMix. Distinct `content-clipping` from CISPO / ARG / AGN. Distinct `sp-opd` from OPD / OPSA / opd-safety-backdoor / native-safety-opd. Distinct `blade` from GradCodeS / Quartet-II / sparsity-24-vs-quant.
- SKIP (considered, not ingested): Loop Closes 2612.11854; Task Vector Reuse 2612.11879; StreamAPD 2612.11333; F2R 2612.08857; RFS 2612.00568; ECOS 2612.09310 (already skipped, slug clash with method:ecos). HF Daily 2026-12-08/09 video/robot leftovers skipped. Prior SKIP (LoopMax, TinyLoop, JELLO, HOPD, Uni-MOPD leftover, CMoE, Effective-Weight AdamW, LSLoRA, RoboMOPD, CoSR, TileWeaver, One Order One Vote, Lean 4B GRPO vs EI, Q-Filtered Decoding, Not All Teachers Are Reachable, muon-stale-momentum, AOPSI, MiniMax-M4 leftover) stays skipped. Honor ARG 2612.11646 as previous ingest high.

### 2026-12-09 — ingest method:resround (active on task:fp4-hardware-training; does not supersede method:quartet-ii / method:chalice / method:rescom)
- Added paper:resround, method:resround, recipe:resround (`code_status: released`, lhn-zhng/ResRound).
- Status active (`sota_for: []`). Native NVFP4 sparse activation residuals (SAR) plus activation-aware E2M1 rounding (AWR) on Transformer Engine. GPT-2 345M / Llama 1.24B recover 30.7% / 40.0% of the TE-NVFP4 vs BF16 final-5% val-loss gap; Llama 2 7B / Llama 3.1 8B 1.33× / 1.30× BF16 throughput, 96.6% / 96.3% of TE-NVFP4. Distinct from Quartet-II / DualQuant / ResCom / SoScale / CHALICE.

### 2026-12-09 — ingest method:harmony (active on task:multi-reward-rlvr; does not supersede method:corrgrpo / method:dara / method:polpo)
- Added paper:harmony, method:harmony, recipe:harmony (`code_status: announced`, ma-xu/Harmony). Mention on task:posttrain-diffusion.
- Status active (`sota_for: []`). Weight-free dominance volume; never scalarizes. SD3.5-M DiffusionNFT PickScore 23.83 / ImageReward 1.41 vs CorrGRPO-norm 22.64 / 1.19; weakest-reward 0.93 vs 0.72/0.67; Safe RLHF most helpful 75.3%; over-refusal 1.2% vs weighted 60.0% / CorrGRPO 98.4%. Distinct from CorrGRPO / DARA / POLPO / LambdaMix.

### 2026-12-09 — ingest method:content-clipping (active on task:math-code-rl-dense; does not supersede method:cispo / method:arg / method:olmo-3)
- Added paper:content-clipping, method:content-clipping, recipe:content-clipping (`code_status: none`, `repo_url: none found`). Mention on task:instruct-sft-alignment.
- Status active (`sota_for: []`). Data-source spike rewrite/filter. Qwen3.5-9B GRPO AIME24 64.6→82.3 / AIME25 56.0→78.7; Omega +7.9; SFT 95th-pct grad-norm −22.6%, downstream 45.8→47.4. Distinct from CISPO / ARG / AGN / OLMo-3.

### 2026-12-09 — ingest method:sp-opd (active on task:student-distillation; does not supersede method:opd / method:opsa / paper:opd-safety-backdoor)
- Added paper:sp-opd, method:sp-opd, recipe:sp-opd (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Safety-preserving OPD token mask. Qwen3-1.7B Biology SDFT 80.00/17.57 → 76.00/7.99; Chem 64.89/13.10 → 61.93/6.07; Physics 67.50/22.04 → 67.50/8.63; ToolAlpaca OPD(RL) 54.64/43.45 → 53.61/36.42. Complements paper:opd-safety-backdoor / paper:native-safety-opd. Distinct from OPD / OPSA / EOPSA (not a library node).

### 2026-12-09 — ingest method:blade (active on task:full-lowbit-finetune; does not supersede method:gradcodes / method:quartet-ii / paper:sparsity-24-vs-quant)
- Added paper:blade, method:blade, recipe:blade (`code_status: none`, `repo_url: none found`). Mention on task:fp4-hardware-training.
- Status active (`sota_for: []`). Block-local N:M mask discovery with error compensation. Matches MaskLLM 2:4 at ~26× less GPU mem / 49× fewer GPU-h (25.9 vs 1280 A100-h LLaMA-2-7B); 4:8 +2.0–3.5 pp; Qwen3-0.6B/4B / GPT-OSS-20B 4:8 MLP 78/85/92% dense thinking vs 59/81/88% one-shot. Distinct from GradCodeS / Quartet-II. Pair with paper:sparsity-24-vs-quant.

### 2026-12-09 — ingest paper:peft-scale-placement (claim note on task:lora-quality-tuning / task:parameter-efficient-fine-tuning; does not retarget method:lr-matters-lora)
- Added paper:peft-scale-placement (`code_status: announced`, arXiv ancillary analysis scripts). Linked from method:lr-matters-lora.
- GSM8K effect sizes: scale +12.10 / placement +5.80 / method +2.20 / rank +1.70 / precision +0.80; adapted 1.5B 71.40±0.27 vs unadapted 7B 68.50±0.42. Complements paper:lora-task-format. Does not retarget lr-matters-lora.

### 2026-12-09 — ingest paper:adamw-moment-histories (claim note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:adamw-moment-histories (`code_status: none`). Linked from method:muon2 / method:adamw-optimizer.
- Retain v and reconstruct m; checkpoint 17.819→11.879 GB. Complements paper:weight-update-leverage. Does not retarget Muon2.

### 2026-12-08 — weekday SOTA sweep (OPHD, PAC, ARG, Transport KL, TRSD, AGN, RTE)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-08 Librarian weekday sweep after merged PR 81 (watermark 2612.07748 ingest / listing considered 2612.07984, 7c2f5c3, 2625 nodes / 10887 edges). Covers Monday 07 Dec 2026 evening through Tuesday 08 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.07984 plus HF Daily 2026-12-07 leftovers / 2026-12-08. Highest ingested paper this sweep is ARG 2612.11646. Listing considered moves to 2612.11651. Distinct `ophd` from OPD / Rollout Reuse / SRD / CARE-OPD. Distinct `proximal-actor-critic` from BPCO / PACT / TPPO / S3AC (MUST NOT reuse slug pact). Distinct `arg` from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO. Distinct `transport-kl` from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay. Distinct `trsd` from DCO / InstructReplay / SynthSelf. Distinct `agn` from endogenous-forgetting-rl / TAR. Distinct `rte` from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm.
- SKIP (considered, not ingested): LoopMax 2612.11533 (serving); TinyLoop 2612.10823; JELLO 2612.09015; HOPD 2612.10977; ECOS 2612.09310 (slug clash with method:ecos); Uni-MOPD leftover already ingested as method:uni-mopd; CMoE (old 2502); Effective-Weight AdamW (10M); LSLoRA (CV); RoboMOPD; CoSR; TileWeaver; One Order One Vote; Lean 4B GRPO vs EI; Q-Filtered Decoding; Not All Teachers Are Reachable; muon-stale-momentum 2612.10927; AOPSI 2612.07980 already skipped; MiniMax-M4 2612.07395 already MSA2. HF Daily 2026-12-08 video/robot leftovers (Vidu, GigaEvo, ParaOmni, Bielik, StepJEPA, LongMemOS) skipped. Prior SKIP (HARNESS-SHIFT, ExpertScaler, O-JAT, Cross-Source OPD, Break the Loop / FT-GRPO, GOPHERS, Qu-LoRA, CoEvo-RSI, Seeing is Not Necessary, EBM, CARPO, CED-Loop, GGLR, CompactSkills, GaNsZO, SkillRSI, Rider, Loop2Vec, AOPSI, function-coordinate) stays skipped. Honor DWC 2612.07748 as previous ingest high.

### 2026-12-08 — ingest method:ophd (active on task:student-distillation; does not supersede method:opd / method:rollout-reuse / method:srd)
- Added paper:ophd, method:ophd, recipe:ophd (`code_status: none`, `repo_url: none found`). Mentions on task:math-code-rl-dense / task:outcome-only-long-horizon-agent-rl / task:agentic-async-rl.
- Status active (`sota_for: []`). Off-policy hindsight distillation: teacher GRPO; student replays teacher batches with IS and frozen look-ahead scores. Qwen3-8B thinking-mode mixed-domain MOPHD (D) 38.9% vs GRPO 35.7 / MOPD 36.9 / OPD 35.8 at 1.15× vs 1.99–2.01× step time. OPHD (V+D) ATC 29.9→38.4 (+8.5). IF MOPHD 44.6 vs GRPO 40.2. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD.

### 2026-12-08 — ingest method:proximal-actor-critic (active on task:token-level-critic-rl; does not supersede method:bpco / method:pact / method:tppo)
- Added paper:proximal-actor-critic, method:proximal-actor-critic, recipe:proximal-actor-critic (`code_status: none`, `repo_url: none found`). Mentions on task:agentic-async-rl / task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). PAC: BCE critic plus proximal value smoothing. MUST NOT reuse slug pact. Qwen3-8B SearchGym 8×H100 vs GRPO 3.7× sample / 2.4× wall at ≥90% ID; peak ID 97.2 vs 93.9; OOD 43.9 vs 36.5 (+7.4); 3.1× fewer tokens (853 vs 2672); 26% fewer tool calls (5.3 vs 7.1). Distinct from BPCO / PACT / TPPO / S3AC.

### 2026-12-08 — ingest method:arg (active on task:math-code-rl-dense; does not supersede method:cispo / method:cliff / method:gmts)
- Added paper:arg, method:arg, recipe:arg (`code_status: released`, ModeLiberaL/asymmetric-reread-grpo).
- Status active (`sota_for: []`). Asymmetric-Reread-GRPO: frozen reread tagger on mixed-group failures; mean-one weights. Qwen2.5-1.5B/3B, Llama-3.2-3B all-fact acc 67.88→75.29 (+7.42 pp) vs Uniform; commission −8.58 pp; 252 runs; 1.39% overhead. Distinct from Cliff / GMTS / CreditFilter / MCPO / SLCA-GRPO.

### 2026-12-08 — ingest method:transport-kl (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage / method:grace)
- Added paper:transport-kl, method:transport-kl, recipe:transport-kl (`code_status: none`, `repo_url: none found`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Sampler-side Transport KL / HCT. Qwen3-4B TACO/DeepCoder → LiveCodeBench 279 cycle 300 HCT 43.37/52.69 vs No KL +2.51/+1.43; HCT-SG peak cycle 275 44.53/53.76. Distinct from TRACE / TRIAGE / DLC / RSC / Grace / Gumbel / Sampler Replay.

### 2026-12-08 — ingest method:trsd (active on task:instruct-sft-alignment; does not supersede method:olmo-3 / method:dco / method:instructreplay)
- Added paper:trsd, method:trsd, recipe:trsd (`code_status: released`, RicharMd/TRSD). Mention on task:agent-continual-learning.
- Status active (`sota_for: []`). Trust-region constrained self-distillation. Qwen2.5-7B-Instruct Medical FKL IFEval 48.56→60.91, Acc 40.20→40.90; Tool Use Hellinger Acc 62.89→72.16 / IFEval 53.14→58.08; sequential Medical→Science retain ≥67.26 vs SFT 0.99; 80.7% of 311 configs improve joint vs SDFT. Distinct from DCO / InstructReplay / SynthSelf.

### 2026-12-08 — ingest method:agn (active on task:math-code-rl-dense; does not supersede method:cispo / paper:endogenous-forgetting-rl / method:tar-rlvr)
- Added paper:agn, method:agn, recipe:agn (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Adaptive Group Number reallocates a fixed GRPO budget off decided prompts near the plateau. At 3× default LR, removes 2/3 of within-task forgetting on Qwen3-0.6B Dr.GRPO and +2.4 val acc. Also Qwen3-1.7B / Llama-3.2-1B-Instruct / PPO / DAPO. Distinct from endogenous-forgetting-rl / TAR.

### 2026-12-08 — ingest method:rte (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:programgen / method:tmin)
- Added paper:rte, method:rte, recipe:rte (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Recursive Task Evolution: skill grafting plus state grafting; 5.8k reviewed trajectories SFT. Qwen3.5-27B TB2.1 pass@1 42.70→62.64 / pass@4 61.80→76.40 vs RST-27B 48.31/59.55. Distinct from CodeMidas / ProgramGen / TerminalHorizon / TMin / ReTerm.

### 2026-12-07 — weekday SOTA sweep (CBS-GRPO, DWC, VISTA-MOPD, CASE, ReActOPSD, ReLPO, MiniMax SA2)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-07 Librarian weekday sweep after merged PR 80 (watermark 2612.05497 ingest / listing considered 2612.06319, 2f19690, 2604 nodes / 10768 edges). Covers Friday 04 Dec 2026 evening through Monday 07 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.06319 plus HF Daily 2026-12-04 leftovers / 2026-12-05–06 empty weekend / 2026-12-07. Highest ingested paper this sweep is DWC 2612.07748. Listing considered moves to 2612.07984. Distinct `cbs-grpo` from CISPO / two-clocks-rlvr / NGU / ThinkPrior. Distinct `dwc` from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD. Distinct slug `vista-mopd` from gold-solution `vista` / Open-MOPD / MOPD-Router / RDS-MOPD (MUST NOT reuse slug vista). Distinct `case` from MagicBeanStalk / NGU / ThinkPrior. Distinct `reactopsd` from VISTA / ActionOPD / PivotOPD. Distinct `relpo` from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL. Distinct `minimax-sa2` from SAS / OpenAttention / INTRA / LazyFlash / HiSA.
- SKIP (considered, not ingested): HARNESS-SHIFT 2612.06385; ExpertScaler 2612.06435; O-JAT 2612.06478; Cross-Source OPD 2612.06556; Break the Loop / FT-GRPO 2612.06666; GOPHERS 2612.06608; Qu-LoRA 2612.06733; CoEvo-RSI 2612.06756; Seeing is Not Necessary 2612.06700; EBM 2612.06712; CARPO 2612.06841; CED-Loop 2612.07005; GGLR 2612.07026; CompactSkills 2612.07134; GaNsZO 2612.07143; MiniMax-M4 2612.07395 ingested as MSA2; SkillRSI 2612.07398; Rider 2612.07680; Loop2Vec 2612.07682; AOPSI 2612.07980; function-coordinate 2612.07984. Prior SKIP (EWC-IA3, LOCAL, SKILLTIDE, Loop Deeper, Hybrid-Recast, Spancast, Placement Matters, BISCUIT, MORS, Grounded Policy Learning, CSPO, SENTINEL) stays skipped. HF Daily 2026-12-04 leftover MiniMax SA2 2612.07395 ingested. Honor VeilGRPO 2612.05497 as previous ingest high.

### 2026-12-07 — ingest method:cbs-grpo (active on task:math-code-rl-dense; does not supersede method:cispo / paper:two-clocks-rlvr / method:ngu)
- Added paper:cbs-grpo, method:cbs-grpo, recipe:cbs-grpo (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Critical batch size for on-policy GRPO along prompts vs rollouts. Qwen2.5-Math-1.5B-Instruct DAPO / AIME 1983–2024: B*≈3.6k prompts (N*≈58k seq); K*≈60 rollouts (N*≈7.7k); from B=128,K=16 (157 steps), double-prompts 87 steps vs double-rollouts 125. Distinct from CISPO / two-clocks-rlvr / NGU / ThinkPrior.

### 2026-12-07 — ingest method:dwc (active on task:student-distillation; does not supersede method:opd / method:flash-opd / method:sh-opd)
- Added paper:dwc, method:dwc, recipe:dwc (`code_status: released`, dwe-lab/DWC).
- Status active (`sota_for: []`). K-way restricted FKL plus windowed rollouts with lagged sync. Qwen3-4B-Instruct-2507 → Qwen3-1.7B DAPO-Math 1×H100: +29.1% throughput (3634 vs 2814 obs/GPU-s), 1.61× (3.32 vs 5.36 h), 53.41%→55.02% six-bench. Distinct from Flash-OPD / SH-OPD / Sparse Teacher Support / ResOPD.

### 2026-12-07 — ingest method:vista-mopd (active on task:student-distillation; does not supersede method:vista / method:open-mopd / method:mopd-router)
- Added paper:vista-mopd, method:vista-mopd, recipe:vista-mopd (`code_status: none`, `repo_url: none found`). Redirect-only mention on task:privileged-teacher-opsd (slug clash).
- Status active (`sota_for: []`). Routing-preserving IS: always eval routed teacher + p aux; 1+p evals independent of K. 97.3% of exact-pool recovery on Qwen2.5 with 1.50 vs 3 teacher evals. MUST NOT reuse slug vista. Distinct from gold-solution VISTA / Open-MOPD / MOPD-Router / RDS-MOPD.

### 2026-12-07 — ingest method:case (active on task:math-code-rl-dense; does not supersede method:cispo / method:magicbeanstalk / method:ngu)
- Added paper:case, method:case, recipe:case (`code_status: released`, ElaineZhao92/CASE).
- Status active (`sota_for: []`). Mixed-outcome boundary selection plus teacher-generated verified intermediates on GRPO. Qwen-3.5-9B +7.69 pp OOD pass@1 vs base (code/math/finance). Distinct from MagicBeanStalk / NGU / ThinkPrior.

### 2026-12-07 — ingest method:reactopsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:actionopd / method:canopy)
- Added paper:reactopsd, method:reactopsd, recipe:reactopsd (`code_status: announced`, leiye302.github.io/ReActOPSD-Project-Page/). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Reasoning-induced action lock-in; reconsideration marker plus action continuation; Stage-1 SFT then Stage-2 GRPO+OPSD. Qwen2.5-1.5B ALFWorld 90.71% (+20.71 vs GRPO+OPSD); 3B 84.29% (+12.14); unseen 83.58 vs 70.90; lock-in 53% vs 27%. Distinct from VISTA / ActionOPD / PivotOPD.

### 2026-12-07 — ingest method:relpo (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:forkgrpo / method:justopd)
- Added paper:relpo, method:relpo, recipe:relpo (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Resolution-lifted policy optimization: shared potential over completion fibers. Evo backbone 52.5→59.7 vs strongest of 8 RL baselines 56.4; separate potentials 57.7; conventional critic 58.7. Distinct from ForkGRPO / CanvasAnneal / A2D / JustOPD / ReMaRL.

### 2026-12-07 — ingest method:minimax-sa2 (active on task:posttrain-attention-sparsification; does not supersede method:sas / method:openattention / method:deepseek-v4)
- Added paper:minimax-sa2, method:minimax-sa2, recipe:minimax-sa2 (`code_status: released`, MiniMax-AI/MiniMax-M4). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). Shared-KV MQA plus Index Branch max-over-logits plus 2-layer lookahead plus MagiSparse. MiniMax-M4 every attention layer; 4× KV vs M3; 4.48×/8.00× TFLOP/s vs MSA in FP8 prefill/decode; MagiSparse −68.7% KV comm. Distinct from SAS / OpenAttention / INTRA / LazyFlash / HiSA.

### 2026-12-04 — weekday SOTA sweep (DStreamer, TMin, VeilGRPO, CHALICE, OPSD-Recentering, SLED-LoRA, Lead into Gold)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO / ACLArena / READ).
- Window: 2026-12-04 Librarian weekday sweep after merged PR 79 (watermark 2612.03907 ingest / listing considered 2612.04361, c8f5912, 2583 nodes / 10645 edges). Covers Thursday 03 Dec 2026 evening through Friday 04 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.04361 plus HF Daily 2026-12-03 leftovers / 2026-12-04. Highest ingested paper this sweep is VeilGRPO 2612.05497. Listing considered moves to 2612.06319. Distinct `dstreamer` from Uno / S3R / NgramRL / SpecOPD. Distinct `tmin` from CodeMidas / T1 / ReTerm / TerminalHorizon (TMax is not a library node). Distinct `veilgrpo` from CANOPY / SAO / RECAP / SuffiCE / FoldGRPO. Distinct `chalice` from Quartet-II / DualQuant / ResCom / SoScale. Distinct `opsd-recentering` from VISTA / NSD / Steer-Teacher / TRA. Distinct `sled-lora` from ACLArena / READ (AnySSR is not a library node). Distinct `lead-into-gold` from OLMo-3 / SYNTH / AutoSFT / Generative Curation.
- SKIP (considered, not ingested): LOCAL 2612.04462; SKILLTIDE 2612.04441; Loop Deeper 2612.04683; Hybrid-Recast 2612.04818; EWC-IA3 2612.04849; Spancast 2612.05048; Placement Matters 2612.05180; BISCUIT 2612.05418; MORS 2612.04379; Grounded Policy Learning 2612.04357; CSPO 2608.01014v3; SENTINEL 2606.12908v2. Prior SKIP (EgoCo 2612.04361, KEEP, WASP, LoopD, DLA, Born Attention, Self-Context, PaRDi, Target-Entropy DPO, Jacobian Steering, KPG, RCD, ReAgent, MobileLLM-R2) stays skipped. HF Daily 2026-12-03 leftovers DiffusionPOND / Neso / MemRSI / Recurloop / DR-Anything already ingested. Honor DStreamer 2612.04814 as HF Daily leftover this sweep.

### 2026-12-04 — ingest method:dstreamer (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:uno / method:s3r)
- Added paper:dstreamer, method:dstreamer, recipe:dstreamer (`code_status: released`, apple-aiml-research/ml-dStreamer). Mention on task:diffusion-augmented-ar.
- Status active (`sota_for: []`). Acceptance-aligned diffusion streaming with no separate draft KV. Up to 3.8× serving; DStreamer++ 1.93–2.15× E2E RLVR on Qwen3-4B/8B/14B 8×H100. Distinct from Uno / S3R / NgramRL / SpecOPD.

### 2026-12-04 — ingest method:tmin (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:t1-terminal-rl / method:reterm)
- Added paper:tmin, method:tmin, recipe:tmin (`code_status: released`, joykirat18/Tmin). Mentions on task:outcome-only-long-horizon-agent-rl / task:agentic-async-rl.
- Status active (`sota_for: []`). ZPD env-pool rotation plus dense process rewards for academic-compute terminal RL. TMin-4B 100-step AVG 47.6 vs TMax-4B 48.4 (~20× cheaper); TB-Lite 31.4→44.9 vs TMax 46.3. TMax is not a library node.

### 2026-12-04 — ingest method:veilgrpo (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:sao / method:recap)
- Added paper:veilgrpo, method:veilgrpo, recipe:veilgrpo (`code_status: none`, `repo_url: none found`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Observation-masked GRPO: full-context sample, mask tool observations at the update. WebShop latest-obs 4.60%→43.87%; ALFWorld latest-step 16.42%→63.43%. Distinct from CANOPY / RECAP / SuffiCE / FoldGRPO.

### 2026-12-04 — ingest method:chalice (active on task:fp4-hardware-training; does not supersede method:quartet-ii / method:dualquant / method:rescom / method:soscale)
- Added paper:chalice, method:chalice, recipe:chalice (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Hardware-legal MXFP4/NVFP4 PTQ of codes and scales. Leads Avg in 4/10 blocks including both Qwen3.5-9B; WikiText-2 RTN 9.283→8.805. Distinct from Quartet-II / DualQuant / ResCom / SoScale.

### 2026-12-04 — ingest method:opsd-recentering (active on task:privileged-teacher-opsd; does not supersede method:vista / method:nsd / method:steer-teacher)
- Added paper:opsd-recentering, method:opsd-recentering, recipe:opsd-recentering (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Training-free residual-stream offset after privileged OPSD on thinking models. Recovers full-budget accuracy; retains 58–95% of OPSD short-budget gain; hallucination −56–75%. Distinct from VISTA / NSD / Steer-Teacher / TRA.

### 2026-12-04 — ingest method:sled-lora (active on task:agent-continual-learning; does not supersede method:aclarena / method:read-lora)
- Added paper:sled-lora, method:sled-lora, recipe:sled-lora (`code_status: released`, ManFenn/SLED-LoRA). Mention on task:lora-skill-composition.
- Status active (`sota_for: []`). Metadata-free Residual-MDL expert discovery plus Block-Transition Dirichlet Without-Replacement. +1.40pp avg vs AnySSR under B3T2; Qwen3-4B 62.98% vs 61.66%. Distinct from ACLArena / READ. AnySSR is not a library node.

### 2026-12-04 — ingest method:lead-into-gold (active on task:open-data-recipe; does not supersede method:olmo-3 / method:synth / method:autosft)
- Added paper:lead-into-gold, method:lead-into-gold, recipe:lead-into-gold (`code_status: none`, `repo_url: none found`). Mention on task:instruct-sft-alignment.
- Status active (`sota_for: []`). Symbolically generated deduction mix replacing 5–25% of a fixed-size instruct mix. ProofWriter up to +16 / FOLIO +6 / BBH multi-step +7 / GPQA-quant +13; 13-bench avg +7.1. Distinct from OLMo-3 / SYNTH / AutoSFT / Generative Curation.

### 2026-12-03 — weekday SOTA sweep (DiffusionPOND, AdaOPD-Style, Neso, DR-Anything, ProgramGen, MemRSI, Recurloop)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO).
- Window: 2026-12-03 Librarian weekday sweep after merged PR 78 (watermark 2612.02448 ingest / listing considered 2612.02456, 0dacf1a, 2562 nodes / 10536 edges). Covers Wednesday 02 Dec 2026 evening through Thursday 03 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2612.02456 plus HF Daily 2026-12-02 leftovers / 2026-12-03. Highest ingested paper this sweep is Recurloop 2612.03907. Listing considered moves to 2612.04361. Distinct slug `adaopd-style-gap` from prefix-replay `adaopd` (2612.00078). Distinct `diffusionpond` from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM. Distinct `neso` from CANOPY / TD-MPC2 / RecreationWorld. Distinct `dr-anything` from Iris. Distinct `programgen` from CodeMidas / ProgramGym / TerminalHorizon. Distinct `memrsi` from ACE / ACE-RL / RRSI / AIDE2 / Meta2. Distinct `recurloop` from ELR / SMELT / Loopback / RLT / MoLT / Gated-Loop MoE.
- SKIP (considered, not ingested): MobileLLM-R2 2611.39870; KEEP 2611.36547; WASP 2611.30134; LoopD 2612.03418; DLA 2612.02990; Born Attention 2612.02459; Self-Context 2612.01681; PaRDi 2612.03638; Target-Entropy DPO 2612.03195; Jacobian Steering 2612.02867; KPG 2612.03626; RCD 2612.03091; ReAgent 2612.02795; EgoCo 2612.04361. HF Daily 2026-12-02 leftovers OPSE / VaRL / SuffiCE already ingested; EnvOpt / EvalOpt / Freehand / Diff4Diff / Endogenous Forgetting / OpenEmbed / MLLM-as-an-Annotator skipped. Honor MemRSI 2611.36706 as HF leftover this sweep.

### 2026-12-03 — ingest method:diffusionpond (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:fewsteprl)
- Added paper:diffusionpond, method:diffusionpond, recipe:diffusionpond (`code_status: released`, Tencent-TEXCH/DiffusionPOND).
- Status active (`sota_for: []`). Online few-step diffusion RL via positive/negative distribution matching. SD3.5-M-Turbo NFE=4 leads 6/7; Wan2.1 1.3B VBench 84.25; 14B Gemini-judged +20.1% / +10.9%. Distinct from FewStepRL / DiffusionOPSD / Self-OPD / SERF / VaRL / PrefixOPD / SPM.

### 2026-12-03 — ingest method:adaopd-style-gap (active on task:student-distillation; does not supersede method:opd / method:adaopd)
- Added paper:adaopd-style-gap, method:adaopd-style-gap, recipe:adaopd-style-gap (`code_status: announced`, JornyWan/AdaOPD).
- Status active (`sota_for: []`). Style-gap adaptive OPD/SFT mix for medical VLMs. MIMIC-CXR 1/RadCliQ 0.931 vs OPD 0.726. Distinct slug from prefix-replay AdaOPD 2612.00078.

### 2026-12-03 — ingest method:neso (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:td-mpc2 / method:recreationworld)
- Added paper:neso, method:neso, recipe:neso (`code_status: none`, `repo_url: none found`). Mention on task:visuomotor-servo-control.
- Status active (`sota_for: []`). Robot-use LLM RL with tree-structured curriculum and staged context annealing. LIBERO-Spatial 27B 0.2%→70.6% / 4B 71.6%. Distinct from CANOPY / TD-MPC2 / RecreationWorld.

### 2026-12-03 — ingest method:dr-anything (active on task:web-search-agent-rl; does not supersede method:iris)
- Added paper:dr-anything, method:dr-anything, recipe:dr-anything (`code_status: released`, allenai/dr-tulu2).
- Status active (`sota_for: []`). Simulated search env co-design from document collections. Ten-bench avg 49.3 vs 39.6; BrowseComp 44.6%. Distinct from Iris live-web SFT-RL climbing. Iris-pro BrowseComp 88.6 is a different size/protocol.

### 2026-12-03 — ingest method:programgen (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:programgym)
- Added paper:programgen, method:programgen, recipe:programgen (`code_status: announced`, `repo_url: none found`).
- Status active (`sota_for: []`). Forward+reverse env factory from real repos. Qwen3.8-27B NL2Repo 39.3→46.6 / ProgramBench 48.0→61.0 / DeepSWE 41.6→60.2 / TB 2.1 60.7→70.8 / SWE-bench Pro V2 Hard 76.5→84.3. Distinct from CodeMidas / ProgramGym / TerminalHorizon.

### 2026-12-03 — ingest method:memrsi (active on task:agent-memory; does not supersede method:ace / method:omp2-harness)
- Added paper:memrsi, method:memrsi, recipe:memrsi (`code_status: none`, `repo_url: none found`). Mention on task:agent-harness-runtime.
- Status active (`sota_for: []`). Recursive policy-harness evolution of a memory manager. +8.6 judge; transfer up to +11.3. Distinct from ACE / ACE-RL / RRSI / AIDE2 / Meta2. HF Daily leftover 2611.36706.

### 2026-12-03 — ingest method:recurloop (active on task:elastic-depth-looped-lm; does not supersede method:elr / method:recurrent-looped-transformer)
- Added paper:recurloop, method:recurloop, recipe:recurloop (`code_status: released`, zgcagi/Recurloop). Mention on task:recurrent-encoder-decoder-lm.
- Status active (`sota_for: []`). Gated RMS-rescaled feedback plus two-stream multiplexing / depth+token superposition. Up to 2.39× FLOP efficiency (2.0× without data repetition). Distinct from ELR / SMELT / Loopback / RLT / MoLT / Gated-Loop MoE.

### 2026-12-02 — weekday SOTA sweep (AdaOPD, OPSE, TROD, Grace, Generative Curation, SuffiCE, VaRL, SeqSC; note Gradient-Aware Scheduling)
- Eight active plug-ins plus one paper-only note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58 / FoldGRPO).
- Window: 2026-12-02 Librarian weekday sweep after merged PR 77 (watermark 2611.41906 ingest / listing considered 2611.41910, 6ff3ece, 2537 nodes / 10348 edges). Covers Tuesday 01 Dec 2026 evening through Wednesday 02 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.41910 plus 2612.* plus HF Daily 2026-12-01 leftovers / 2026-12-02. Wednesday dump starts 2612.00002. Highest ingested paper this sweep is SeqSC 2612.02448. Listing considered moves to 2612.02456. Distinct slug `adaopd` from CARE-OPD / ReOPD (ReOPD is not a library node). Distinct `opse` from J-Zero / VISTA / OPSA. Distinct `trod` from OraRL / PhysOPSD / OPD / CV-OPD. Distinct `grace` from TRACE / TRIAGE / DLC / RSC / Sampler Replay / Gumbel / Fair Cast. Distinct `generative-curation` from OLMo-3 / SYNTH. Distinct `suffice` from RECAP / FoldGRPO / MEMENTO / TACM / Mosaic. Distinct `varl` from DiffusionOPSD / Self-OPD / SERF / iTDM / PrefixOPD. Distinct `seqsc` from token-level SC / RSC / Grace / TRACE.
- SKIP (considered, not ingested): PickPack 2612.01902; SDVD 2612.00071; PureLoRA+ 2612.00077; KuaFu-Credit; δ-APO UDA; EnvOpt; BaseRSI; HLSClaw; Safe MARL; LoRA log-prob recovery; FedReCall; verifier audit 2612.00605; harness leaderboard 2612.00693; student-aware factual KD 2612.00676; SpecRouter; HybridSpec-CUA; DIAL diffusion 2612.01075; SealKV; Late Activation; GDN compress 2612.02307; Lumine 2; Self-Evolve Safely; Diff4Diff; MLLM-as-an-Annotator; Freehand 2612.02442; 2612.00364 Separating Base-Model and RL Contributions; InSite-Bench 2612.02456; WASD 2612.02446; SpatialPaw 2612.02447; EvalOpt 2612.02431; Budget forcing 2612.02436; OpenEmbed 2612.02432; PAC RLVR theory 2612.02327. HF Daily 2026-12-01 leftovers SuffiCE 2611.41420 / VaRL 2611.40610 ingested. Honor Endogenous Forgetting already a note.

### 2026-12-02 — ingest method:adaopd (active on task:student-distillation; does not supersede method:opd / method:care-opd / method:canopy)
- Added paper:adaopd, method:adaopd, recipe:adaopd (`code_status: announced`, `repo_url: none found`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Adaptive prefix replay of teacher histories. Qwen3-30B-A3B-Instruct → Qwen3-8B 100 updates 58.7 vs ReOPD 57.4 vs published online OPD 56.5. Distinct from CARE-OPD / ReOPD (not a library node).

### 2026-12-02 — ingest method:opse (active on task:data-free-self-evolution; does not supersede method:j-zero / method:vista / method:opsa)
- Added paper:opse, method:opse, recipe:opse (`code_status: released`, GasolSun36/OPSE). Mention on task:privileged-teacher-opsd.
- Status active (`sota_for: []`). Synthesizer GRPO plus privileged OPSD of self-written hints. One round +1.5–3.3 pts vs ≤0.7 R-Zero/G-Zero and ≤0.3 OPSD/GRPO on DeepMath. Qwen3-4B 55.7%→59.0% (1 round)→62.6% (3 rounds).

### 2026-12-02 — ingest method:trod (active on task:rl-video-mllm; does not supersede method:orarl / method:opd / method:physopsd)
- Added paper:trod, method:trod, recipe:trod (`code_status: none`, `repo_url: none found`). Mentions on task:student-distillation / task:privileged-teacher-opsd.
- Status active (`sota_for: []`). Time-reversal OPD for Video-LLMs. Qwen2.5-VL-7B avg 47.8→51.7; SFT+TROD 52.5; ArrowRL 52.1→54.5.

### 2026-12-02 — ingest method:grace (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage / method:dlc / method:rsc / method:sampler-replay)
- Added paper:grace, method:grace, recipe:grace (`code_status: none`, `repo_url: none found`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Refresh vs reweight for lag vs engine discrepancy via leak from top-K logp. Highest accuracy in 9/9 settings; 7–9× fewer refreshes vs on-policy under stale sampler; +up to 4.4 pts vs SC+TIS under NVFP4.

### 2026-12-02 — ingest method:generative-curation (active on task:open-data-recipe; does not supersede method:olmo-3 / method:synth)
- Added paper:generative-curation, method:generative-curation, recipe:generative-curation (`code_status: released`, marin-community/generative-curation).
- Status active (`sota_for: []`). LLM+spec HTML→train text then distilled GC-Cascade. 13.5× tokens vs DCLM, 1.3× vs Nemotron-CC; up to 12.9% lower bpb; GC-Cascade 94.6% filter agreement.

### 2026-12-02 — ingest method:suffice (active on task:long-horizon-tool-agent; does not supersede method:foldgrpo / method:recap / method:canopy)
- Added paper:suffice, method:suffice, recipe:suffice (`code_status: released`, xxyQwQ/SuffiCE). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Deferred summarization plus suffix-compatibility local reward. Qwen3-4B / Qwen2.5-7B-Instruct ALFWorld 87.6%/97.1%, WebShop 84.4%/89.0%, SciWorld 79.6%/85.1%; vs GRPO+compaction +2.6 to +7.3 pp.

### 2026-12-02 — ingest method:varl (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:serf)
- Added paper:varl, method:varl, recipe:varl (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). On-policy endpoint-distillation of remaining velocity from frozen full rollouts. FLUX.1-dev 0.4229 HPSv2.1 and 78.58 GenEval; Wanx-T2V-14B 20-step aesthetic/motion GSB 44.33%/33.33% over pretrained.

### 2026-12-02 — ingest method:seqsc (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage / method:sapo / method:cispo / method:rsc / method:grace)
- Added paper:seqsc, method:seqsc, recipe:seqsc (`code_status: none`, `repo_url: none found`). Mentions on task:math-code-rl-moe / task:math-code-rl-dense / task:agentic-async-rl.
- Status active (`sota_for: []`). Sequence-level score centering via optional stopping on a mean-one running ratio. Fifteen mismatch settings vs SC +14.6 Seq-TIS / +12.7 GSPO / +6.6 TOPR. TOPR+SeqSC highest overall 73.4%. Does not supersede paper:score-centering-pg.

### 2026-12-02 — ingest paper:gradient-aware-scheduling (gotcha on method:sao; does not retarget that first hop)
- Added paper:gradient-aware-scheduling. Redirect on task:agentic-async-rl. Linked from method:sao.
- Original Gradient-Aware Scheduling coupling fails; record behavior logp, clip, keep data. 348 runs. Unfiltered async matches sync, 1.9× faster. Not a library method.

### 2026-12-01 — weekday SOTA sweep (FPD, Sampler Replay, TSC, Delta-OPD, Muon-LoGo, LookAheadOPD, TRA, PrefixOPD; notes Muon-wins, Selective-WD)
- Eight active plug-ins plus two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58).
- Window: 2026-12-01 Librarian weekday sweep after merged PR 76 (watermark 2611.37942 ingest / listing considered 2611.37942, ebd00e3, 2511 nodes / 10200 edges). Covers Monday 30 Nov 2026 evening through Tuesday 01 Dec 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.37942 plus any 2612.* (none) plus HF Daily 2026-11-30 leftovers / 2026-12-01. Tuesday dump IDs 2611.37952–2611.41910. Highest ingested paper this sweep is Muon Wins 2611.41906. Listing considered moves to 2611.41910. Distinct slug `fork-preference-distillation` from BranchOPD / SAKI / RouteOPD. Distinct `sampler-replay` from TRACE / TRIAGE / Gumbel Substitution / DLC / RSC. Distinct `tsc-grpo` from NGU / ThinkPrior / AdaRoll / FADE / C-GRPO / DataFlex-RL. Distinct `progress-aware-opd` from PivotOPD / CARE-OPD / State-OPD / LookAheadOPD. Distinct `muon-logo` from Polar Switch / EnergyCal. Distinct `lookaheadopd` from Delta-OPD. Distinct `teacher-reversal-alignment` from VISTA / NSD / Steer-Teacher. Distinct `prefixopd` from DiffusionOPSD / Self-OPD.
- SKIP (considered, not ingested): Advantage Matching 2611.38931 (no headline numbers); RAR^2 2611.39795; FRONTIERSD 2611.40408; LiT 2611.41224; EnvOpt 2611.41901; Sleep-Time Training; SwaFlow; RiRoPE WIP; SelfQuant; ZenMargin; TALA; Manifold Pretraining; WaveDistill; MoLo; TransHarness; SpecZip; Youtu-VL 2.0; GuaVAE; Arbora; honor LoopTitan 2611.34821 already a note; honor PR 76 SKIP list (SkillACE, SpecZip, CED-MoE / RScale serving). HF Daily 2026-11-30 leftovers already ingested as PocketRL / Ternix / G-Skill / privileged-OPD-RAG. No 2612.* IDs.

### 2026-12-01 — ingest method:fork-preference-distillation (active on task:student-distillation; does not supersede method:opd / method:branchopd / method:saki / method:routeopd)
- Added paper:fork-preference-distillation, method:fork-preference-distillation, recipe:fork-preference-distillation (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Soft-label Bradley-Terry at specialist/foil forks on sampled-token OPD. Qwen3-1.7B vs 4B/8B teachers +3.0 / +8.4 vs vanilla OPD; Qwen3-4B +4.6; stable 240 vs vanilla ~180.

### 2026-12-01 — ingest method:sampler-replay (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage / method:gumbel-substitution / method:dlc / method:rsc)
- Added paper:sampler-replay, method:sampler-replay, recipe:sampler-replay (`code_status: none`, `repo_url: none found`). Mentions on task:math-code-rl-dense / task:agentic-async-rl.
- Status active (`sota_for: []`). Train the sampler by replaying hidden states, logits, and routing; Score Centering is the logits-only special case.

### 2026-12-01 — ingest method:tsc-grpo (active on task:math-code-rl-dense; does not supersede method:cispo / method:ngu / method:thinkprior / method:adaroll-grpo / method:fade / method:c-grpo)
- Added paper:tsc-grpo, method:tsc-grpo, recipe:tsc-grpo (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Thompson-sampled GRPO prompt curriculum. ~32% more accuracy gain; 55–96% fewer zero-variance groups; DAPO ~2× rollouts; code +28%; 63% of uniform rollouts.

### 2026-12-01 — ingest method:progress-aware-opd (active on task:student-distillation; does not supersede method:opd / method:pivotopd / method:care-opd / method:state-opd / method:lookaheadopd)
- Added paper:progress-aware-opd, method:progress-aware-opd, recipe:progress-aware-opd (`code_status: none`, supplementary only). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Answer-readiness FKL/RKL switch. Qwen3.5-4B OmniGAIA 40.8%→45.4%; budget exhaustion 15.3%→9.8% (rel −35.9%).

### 2026-12-01 — ingest method:muon-logo (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:polar-switch / method:energycal)
- Added paper:muon-logo, method:muon-logo, recipe:muon-logo (`code_status: released`, shenjiarun/Megatron-LM/tree/adaptivemuon). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). Local orthogonalization with on-demand global corrections. 0.4B MoE val loss within 0.5% of Full Muon; 65.0% less full-ortho comm.

### 2026-12-01 — ingest method:lookaheadopd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:opd / method:canopy / method:progress-aware-opd / method:pivotopd)
- Added paper:lookaheadopd, method:lookaheadopd, recipe:lookaheadopd (`code_status: none`, `repo_url: none found`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Short-horizon progress at teacher/student env-action disagreements. 4B student > 30B teacher on ALFWorld / ScienceWorld / WebShop.

### 2026-12-01 — ingest method:teacher-reversal-alignment (active on task:privileged-teacher-opsd; does not supersede method:vista / method:nsd / method:steer-teacher / method:opd)
- Added paper:teacher-reversal-alignment, method:teacher-reversal-alignment, recipe:teacher-reversal-alignment (`code_status: released`, qiangqiang-he/thinking-switches). Mention on task:student-distillation.
- Status active (`sota_for: []`). Reverse a gold-solution privileged teacher. Qwen3-1.7B/4B/8B mean Avg@16 53.3 / 74.7 / 76.4 vs OPSD 36.7 / 51.7 / 62.2; 21/21 wins.

### 2026-12-01 — ingest method:prefixopd (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:prefixopd, method:prefixopd, recipe:prefixopd (`code_status: none`, project worldbench.github.io/Rethinking-OPD-DM/).
- Status active (`sota_for: []`). Prefix-sparse diffusion OPD; skip 81.8% of editing forwards. −44.5% active time; T2I +3.7%; eight-route +9.3%; equal-compute up to +17.4%.

### 2026-12-01 — ingest paper:muon-wins (gotcha on method:muon2; does not retarget that first hop)
- Added paper:muon-wins. Redirect on task:llm-pretraining-optimization. Linked from method:muon2.
- Operator/nuclear-norm model: Muon Θ(m)–Θ(m²) vs SGD when noise is spectrally concentrated; CNN isotropic gap vanishes. Complements paper:muon-structured-noise.

### 2026-12-01 — ingest paper:selective-weight-decay (gotcha on method:muon2; does not retarget Muon2 or OLMo-3)
- Added paper:selective-weight-decay. Redirect on task:llm-pretraining-optimization. Linked from method:muon2.
- Table-exempt WD plus decayed gains: relative-step and raw-row mismatches. Decaying the table costs 0.04–0.06 nats on small nets. Complements paper:massive-activation-lifecycle.

### 2026-11-30 — weekday SOTA sweep (Repair Witnesses, PocketRL, SERF, Ternix, MOPA, G-Skill; notes OPSD-incorrect-PI, endogenous-forgetting-RL, privileged-OPD-RAG, TreeOPSD-replication)
- Six active plug-ins plus four paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT / ScaleQ-1.58).
- Window: 2026-11-30 Librarian weekday sweep after merged PR 75 (watermark 2611.34923 ingest / listing considered 2611.34938, af812ee, 2489 nodes / 10076 edges). Covers Friday 27 Nov 2026 evening through Monday 30 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.34938 plus any 2612.* (none) plus HF Daily 2026-11-27 leftovers / 2026-11-28 (empty) / 2026-11-29 / 2026-11-30. Monday dump starts 2611.34954. Highest ingested paper this sweep is PocketRL 2611.37942. Listing considered moves to 2611.37942. Distinct slug `repair-witnesses` from VeriGate / SPLICE / GRAFT / PICO / projected-distillation / SRD. Distinct `pocketrl` from SCALE / LoGRA. Distinct `serf` from DiffusionOPSD / Self-OPD / MEND / iTDM / eDMD. Distinct `ternix` from ScaleQ-1.58 / Sparse-BitNet. Distinct `mopa` from OPD / OPDVR / VOPD / DiffGate / CORD (paper γOPD is not the library 83.4% bake-off). Distinct `g-skill` from ACE / Code2Skill / MDSkill / CANOPY.
- SKIP (considered, not ingested): SkillACE 2611.37670 (ACE cousin, not a new train kernel); SpecZip 2611.35534 (serving/spec decode); Looped Transformers survey 2611.35712; CED-MoE / RScale serving; BaseRSI already SKIPPED; honor 2611.34935 Can image generation help visual reasoning; 2611.34938 Tokenisation is not in APX; honor Search-Native 2611.26809 SKIP from PR 70/71; honor PR 74 SKIP list (KiRA, SWGDN, CONTLORA, Learning from Recurrence, DLM KD, TTS, Any-Rate PTQ, T2I analysis, Single-Database Rewards, TransHarness, vSFT, Semantic Density, NOPO). HF Daily 2026-11-28 empty. No 2612.* IDs.

### 2026-11-30 — ingest method:repair-witnesses (active on task:math-code-rl-dense; does not supersede method:cispo / method:verigate / method:splice / method:graft / method:pico)
- Added paper:repair-witnesses, method:repair-witnesses, recipe:repair-witnesses (`code_status: none`, `repo_url: none found`). Mention on task:all-zero-verifier-groups.
- Status active (`sota_for: []`). Nearest-verified-program SFT on failed GRPO rollouts. HumanEval+ T=0.2 73.2–82.2% vs GRPO 37.1–58.2 points below; 19/19 wins. Qwen3-14B Hanoi-Hard 93.6% in 230 calls vs GRPO 68.3% at 1600; 6.5× GPU.

### 2026-11-30 — ingest method:pocketrl (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale / method:cispo / method:logra)
- Added paper:pocketrl, method:pocketrl, recipe:pocketrl (`code_status: released`, dualverse-ai/pocketrl). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Activation-fitted QR (ActGRA). Rank 128 retains 45% vs LoGRA random 7%. 7B 113→18 GiB. MATH-500 79.9±0.6 vs LoGRA 77.6±0.4.

### 2026-11-30 — ingest method:serf (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:mend)
- Added paper:serf, method:serf, recipe:serf (`code_status: released`, francescoshox/simple-endpoint-reward-finetuning).
- Status active (`sota_for: []`). Re-noise endpoints then regress velocity toward reference plus reward gradient. No BTT. ~3 GPU hours; ~13× faster than Adjoint Matching. GenEval 67.37% vs base 63.34%.

### 2026-11-30 — ingest method:ternix (active on task:post-training-ternary-quantization; does not supersede method:scaleq-158 / method:sparse-bitnet)
- Added paper:ternix, method:ternix, recipe:ternix (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Online distill of ternary 9B from a same-size teacher. Mean 50.16% (76.9% of BF16 65.25); 2.53 GB. Ternix.cpp not public.

### 2026-11-30 — ingest method:mopa (active on task:student-distillation; does not supersede method:opd / method:open-mopd / method:opdvr / method:cispo)
- Added paper:mopa, method:mopa, recipe:mopa (`code_status: none`, `repo_url: none found`). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Three-signal fusion of verifier + discrepancy + teacher-adaptation. 79.9% of three-signal tokens conflict. Qwen3-4B teacher-norm avg 104.06 vs γOPD +1.60; vs STAPO +6.76 accuracy. Paper γOPD is not the library 83.4% bake-off.

### 2026-11-30 — ingest method:g-skill (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:ace / method:code2skill / method:mdskill)
- Added paper:g-skill, method:g-skill, recipe:g-skill (`code_status: released`, XMUDeepLIT/G-Skill). Mention on task:agent-memory.
- Status active (`sota_for: []`). Graph-grounded skill evolution without extra LLM generation. Qwen2.5-3B WebShop 62.8±3.4→89.4±2.0; Qwen3-4B ALFWorld 38.7→77.6 with GRPO.

### 2026-11-30 — ingest paper:opsd-incorrect-pi (gotcha on method:vista; does not retarget that first hop)
- Added paper:opsd-incorrect-pi. Redirect on task:privileged-teacher-opsd.
- OPSD +1.95 text avg for both correct and incorrect expert traces; SFT on correct −5.65. Complements paper:privileged-context-drift.

### 2026-11-30 — ingest paper:endogenous-forgetting-rl (gotcha on method:cispo; does not retarget that first hop)
- Added paper:endogenous-forgetting-rl. Redirect on task:math-code-rl-dense.
- Forgetting under i.i.d. prompts; ordered SFT on successful traces forgets more than shuffled; successful-trajectory replay mitigates. Distinct from TAR.

### 2026-11-30 — ingest paper:privileged-opd-rag (gotcha on method:opd / method:vista; does not retarget those first hops)
- Added paper:privileged-opd-rag. Redirects on task:student-distillation / task:privileged-teacher-opsd.
- Gold evidence vs answer-only: HotpotQA F1 −2.05, MuSiQue −2.72. Matching scored sequence contracts 93.8–99.3% of the SFT–OPD gradient-coherence gap.

### 2026-11-30 — ingest paper:treeopsd-replication (gotcha on method:treeopsd / method:canopy; does not retarget CANOPY)
- Added paper:treeopsd-replication. Redirect on task:outcome-only-long-horizon-agent-rl. Linked from method:treeopsd.
- vs unclipped TreePO QA +3.76 [+2.81,+4.76], BC+ +3.45 with seed CIs including 0; posterior 1.05%<2%. vs clipped TreePO BC+ +0.08 [−1.24,+1.41].

### 2026-11-27 — weekday SOTA sweep (Stable GDN-2, BReD, Maco-RL; notes LoopTitan, Tune for Retention)
- Three active plug-ins plus two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT).
- Window: 2026-11-27 Librarian weekday sweep after merged PR 74 (watermark 2611.34923 ingest / listing considered 2611.34934, 82efa09, 2478 nodes / 9991 edges). Covers Thursday 26 Nov 2026 leftovers through Friday 27 Nov 2026 (US holiday after Thanksgiving). Friday arXiv dump is absent; cs.LG/cs.CL/cs.AI new listings still Thu 26 Nov. Highest ingested paper this sweep is LoopTitan 2611.34821 (below MoLT 2611.34923). Listing considered moves to 2611.34938. Distinct slug `stable-gdn-2` from `method:gated-deltanet-2` (2605.22791 stub). Distinct `bred` from SCALE / ZIP-SR. Distinct `maco-rl` from SAO / ACLArena / Category-Aware SWE Experts.
- SKIP (considered, not ingested): 2611.34935 Can image generation help visual reasoning; 2611.34938 Tokenisation is not in APX; honor Search-Native 2611.26809 SKIP from PR 70/71; HF Daily 2026-11-27 leftovers OS-Omni / ShowNow / DRBench Pro / Context Engineers (benches/inference/robot); honor PR 74 SKIP list (KiRA, SWGDN, CONTLORA, Learning from Recurrence, DLM KD, TTS, Any-Rate PTQ, T2I analysis, Single-Database Rewards, TransHarness, vSFT, Semantic Density, NOPO).

### 2026-11-27 — ingest method:stable-gdn-2 (active on task:linear-time-sequence-modeling; does not supersede method:mamba-2 / method:gga-pw / method:pace / method:gated-deltanet-2)
- Added paper:stable-gdn-2, method:stable-gdn-2, recipe:stable-gdn-2 (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Symmetric erase plus decay-regulated residual write for GDN-2. 1.6B RULER 128K +6.80 recurrent / nine-task hybrid +0.62. Distinct from `method:gated-deltanet-2`.

### 2026-11-27 — ingest method:bred (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale / method:zip-sr / method:muon2)
- Added paper:bred, method:bred, recipe:bred (`code_status: released`, ZhanHeshen/BReD). Mention on task:llm-pretraining-optimization.
- Status active (`sota_for: []`). Subtractive dither plus seed replay for 4-bit EMA optimizer states. PPL ≤0.5 pretrain / ≤0.2 FT.

### 2026-11-27 — ingest method:maco-rl (active on task:agentic-async-rl; does not supersede method:sao / method:aclarena / method:category-aware-swe-experts)
- Added paper:maco-rl, method:maco-rl, recipe:maco-rl (`code_status: none`, `repo_url: none found`). Mention on task:agent-continual-learning.
- Status active (`sota_for: []`). Tight/balanced/sparse tri-buffer plus 20/60/20 quotas. Qwen3.5-27B 43.6→54.2→60.1; Qwen3.8-27B MixRL overall 67.0 vs 61.4.

### 2026-11-27 — ingest paper:looptitan (gotcha on method:smelt / method:gated-loop-moe; does not retarget those first hops)
- Added paper:looptitan (`code_status: released`, datamllab/LoopTitan). Redirect on task:compute-matched-moe-looped-pretrain.
- Extra parameter revisits buy almost nothing vs matched compute.

### 2026-11-27 — ingest paper:tune-for-retention (gotcha on method:olmo-3 / method:aclarena; does not retarget those first hops)
- Added paper:tune-for-retention (`code_status: released`, nirmitj6/tune-for-retention-sft). Redirects on task:instruct-sft-alignment / task:agent-continual-learning.
- Lower SFT LR and batch forget less at matched steps.

### 2026-11-26 — weekday SOTA sweep (MoLT, Uni-MOPD, CARE-OPD, SPLICE, Gated-Loop MoE)
- Five active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR / SMELT).
- Window: 2026-11-26 Librarian weekday sweep after merged PR 73 (watermark 2611.33148 ingest / listing considered 2611.33153, 5b5a4b8, 2463 nodes / 9906 edges). Covers Wednesday 25 Nov 2026 evening through Thursday 26 Nov 2026 (US Thanksgiving) arXiv cs.LG/cs.CL/cs.AI after 2611.33153 plus HF Daily 2026-11-25 leftovers / 2026-11-26. Thanksgiving listing did announce. New high id 2611.34923 (ingest) / 2611.34934 (listing considered). Distinct slug `care-opd` from `method:care-po`. Distinct `uni-mopd` from Open-MOPD (paper Open-MOPD is not the library 83.4% bake-off) / BaC-MOPD / training-free OPD. Distinct `molt` from RLT / ELR / SMELT. Distinct `splice` from GRAFT / Harness-S / PICO / VeriGate. Distinct `gated-loop-moe` from SMELT (200B PPL listing is not SMELT Chinchilla).
- SKIP (considered, not ingested): KiRA 2611.33183 / 2611.33232; SWGDN 2611.33237 / 2611.33243; CONTLORA 2611.33335 / 2611.33399; Learning from Recurrence 2611.33400 / 2611.33307; DLM KD 2611.33640; TTS / Any-Rate PTQ / T2I analysis / Single-Database Rewards / TransHarness / vSFT / Semantic Density; NOPO 2611.17287 (pre-watermark leftover, not ingesting); honor PR 73 SKIP list.

### 2026-11-26 — ingest method:molt (active on task:recurrent-encoder-decoder-lm; does not supersede method:recurrent-looped-transformer / method:elr / method:smelt)
- Added paper:molt, method:molt, recipe:molt (`code_status: released`, hustvl/MoLT). Mentions on task:elastic-depth-looped-lm / task:compute-matched-moe-looped-pretrain.
- Status active (`sota_for: []`). KV-as-memory looping plus U-MoLT encoder-decoder readout. 400B-token U-MoLT vs OLMo3: 1.7× val CE token efficiency at 700M; 3B MoE 10-domain PPL −0.75 / 10-task +2.1pp. Qwen3.5-0.8B-Base 100B CPT 1.4×. Distinct from mixed-depth ELR and SMELT middle-layer looping.

### 2026-11-26 — ingest method:uni-mopd (active on task:student-distillation; does not supersede method:open-mopd / method:opd / method:bac-mopd)
- Added paper:uni-mopd, method:uni-mopd, recipe:uni-mopd (`code_status: announced`, AmberHeart/Uni-MOPD checkpoints).
- Status active (`sota_for: []`). Uniform merge of same-base specialists already matches 200 MOPD updates on the base; short full-vocab reverse-KL then 3.3× vs released Open-MOPD code. Paper Open-MOPD is not the library 83.4% bake-off. Distinct from BaC-MOPD / training-free OPD.

### 2026-11-26 — ingest method:care-opd (active on task:student-distillation; does not supersede method:opd / method:canopy / method:care-po)
- Added paper:care-opd, method:care-opd, recipe:care-opd (`code_status: none`, `repo_url: none found`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Prefix-replay OPD with confidence gating and hindsight allocation. SWE-Verified 59.5% vs async online OPD; −45% E2E; −44% env actions. Distinct from SWE-OPD / PivotOPD / State-OPD / ECOD / CARE-PO.

### 2026-11-26 — ingest method:splice (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:graft / method:verigate)
- Added paper:splice, method:splice, recipe:splice (`code_status: none`, `repo_url: none found`). Mentions on task:all-zero-verifier-groups / task:agentic-async-rl.
- Status active (`sota_for: []`). Frozen proposal splices bounded options at a branch point; learner-conditioned continuations. +2.8–9.8pp vs GRPO on SWE-Verified and BrowseComp-Plus; +10.8pp graduation on initially failed SWE. Distinct from GRAFT / Harness-S / PICO / VeriGate.

### 2026-11-26 — ingest method:gated-loop-moe (active on task:compute-matched-moe-looped-pretrain; does not supersede method:smelt / method:elr / method:recurrent-looped-transformer)
- Added paper:gated-loop-moe, method:gated-loop-moe, recipe:gated-loop-moe (`code_status: announced`). Mention on task:elastic-depth-looped-lm.
- Status active (`sota_for: []`). Gated Core plus extra experts. 69B MLA +1.16pp / 51B KDA +2.29pp after 1T vs budget-matched non-recurrent. 200B PPL listing is not SMELT Chinchilla. GitHub announced URL 404.

### 2026-11-25 — weekday SOTA sweep (GHC, BaC-MOPD, RECAP, RLVB, InstructReplay, CoT-Proxy, iTDM)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-25 Librarian weekday sweep after merged PR 72 (watermark 2611.30627 ingest / listing considered 2611.31154, afdf892). Covers Tuesday 24 Nov 2026 evening through Wednesday 25 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.31154 plus HF Daily 2026-11-24 leftovers / 2026-11-25. New high id 2611.33148 (ingest) / 2611.33153 (listing considered). Distinct slug `ghc` from `method:mhc` / `method:simplehc` / `method:tphc` / `method:cmhc`. Distinct `bac-mopd` from Open-MOPD (paper IM-MOPD is not the library 83.4% bake-off). Distinct `recap` from FoldGRPO / RLM / MEMENTO / TACM / Mosaic. Distinct `rlvb` from CANOPY / CISPO. Distinct `instructreplay` from DCO / OLMo-3. Distinct `cot-proxy` from ActionOPD / Muted Distillation. Distinct `itdm` from DiffusionOPSD / Self-OPD / MEND / FewStepRL.
- SKIP (considered, not ingested): NABLA 2611.32781 (math.OC theory optimizer, no LLM bake-off); SwiftLoop 2611.31481 (inference-time loop freeze); scOPD 2611.31257 (single-cell annotation OPD); SkillCore 2611.32246 (SFT skill internalization); HuluOPD 2611.32021 (medical specialist VLM OPD); GreenDynaMix 2611.31737 (thermal mixed-precision inference); FN-Prune 2611.31747 (training-free MoE prune); VC-OPD 2611.32292 (MLLM visual-cue privileged OPSD); MSPO 2611.32687 (module-specific VL GRPO, +2.01pp vs GRPO, not CISPO); SGD large LR 2611.32762 (linear/two-layer theory); Draft Calibration 2611.33111 (speculative serving); weight-reader 2611.29120 (pre-watermark leftover); honor PR 72 SKIP list.

### 2026-11-25 — ingest method:ghc (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:mhc / method:simplehc / method:tphc / method:cmhc)
- Added paper:ghc, method:ghc, recipe:ghc (`code_status: none`, `repo_url: none found`). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). Grouped residual read/write. 430M dense val loss 2.0161 vs IHC 2.0351 / Pre-Norm 2.0713; +35% train efficiency vs Pre-Norm. 13BA0.6B MoE 1.6775 / 43.96 vs IHC 1.6901 / 42.59. Distinct from mHC / SimpleHC / TPHC / cmHC.

### 2026-11-25 — ingest method:bac-mopd (active on task:student-distillation; does not supersede method:open-mopd / method:opd)
- Added paper:bac-mopd, method:bac-mopd, recipe:bac-mopd (`code_status: announced`).
- Status active (`sota_for: []`). Merge init plus error-replay plus balanced reverse-KL. Industrial 97.0% specialist-gain recovery vs IM-MOPD 79.8%. Open Qwen3-4B 95.7% / 97.5% vs IM-MOPD 94.1%. Paper IM-MOPD is not the library 83.4% bake-off.

### 2026-11-25 — ingest method:recap (active on task:long-horizon-tool-agent; does not supersede method:foldgrpo / method:rlm / method:canopy)
- Added paper:recap, method:recap, recipe:recap (`code_status: released`, eth-medical-ai-lab/recap). Mentions on task:long-context-prompt-offload / task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Behavior-distortion compaction RL. Qwen3.5-4B 32K BrowseComp-Plus 62.8 vs GRPO 58.2 (+4.6); SWE-Verified 51.1 vs 46.8 (+4.3). Distinct from RLM / MEMENTO / TACM / Mosaic.

### 2026-11-25 — ingest method:rlvb (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:cispo)
- Added paper:rlvb, method:rlvb, recipe:rlvb (`code_status: released`, declare-lab/RLVB).
- Status active (`sota_for: []`). Simulator posterior over a hidden answer; never reads the written belief. +17.1% vs base; GRPO/PPO fall below base.

### 2026-11-25 — ingest method:instructreplay (active on task:instruct-sft-alignment; does not supersede method:olmo-3 / method:dco)
- Added paper:instructreplay, method:instructreplay, recipe:instructreplay (`code_status: released`, xiaofengShi/InstructReplay).
- Status active (`sota_for: []`). Frozen M0 assistant-turn replay during factual FT. General-bench decline 28.1→2.4 vs standard FT −35 pts (SmolLM3-3B IFEval 71%→9%). Distinct from DCO / OnePO / AutoSFT.

### 2026-11-25 — ingest method:cot-proxy (active on task:student-distillation; does not supersede method:opd / method:canopy / method:actionopd / method:muted-distillation)
- Added paper:cot-proxy, method:cot-proxy, recipe:cot-proxy (`code_status: none`, `repo_url: none found`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Empty think block plus KL replay. Qwen3-4B AppWorld 7%→18% action-only / 35% with CoT-proxy; GPT-5.6 Luna closed teacher 7%→48% AppWorld, 3%→28% SWE-Verified.

### 2026-11-25 — ingest method:itdm (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:itdm, method:itdm, recipe:itdm (`code_status: released`, Luo-Yihong/iTDM). HF Daily leftover (2611.30986).
- Status active (`sota_for: []`). Instantaneous TDM; auxiliary denoiser restores baseline invariance under CFG / off-policy. GenEval2 ~3× faster to 0.87; FLUX.3 5.6B. Distinct from MEND / DiffusionART / FewStepRL.

### 2026-11-24 — weekday SOTA sweep (DRAM, VOPD, cOPD, Muted Distillation, Recurrent Student OPD, APRM, SAEPO)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-24 Librarian weekday sweep after merged PR 71 (watermark 2611.27570 ingest / listing considered 2611.27983, 364e7e6, 2421 nodes / 9764 edges). Covers Monday 23 Nov 2026 evening through Tuesday 24 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.27983 plus skipped-over IDs 2611.27571–2611.27983 already triaged in PR 71, plus HF Daily 2026-11-23 leftovers / 2026-11-24. New high id 2611.30627 (ingest) / 2611.31154 (listing considered). Distinct slug `vopd` from `method:opdvr` and from holi-lab/vOPD 2605.07865. Distinct `contrastive-opd` from `method:copd`. Distinct `dram` from SCALE / PMRC. Distinct `aprm` from TIPS. Distinct `saepo` from GMTS / CreditFilter.
- SKIP (considered, not ingested): SAFE-DRIFT 2611.28560; LoopRes 2611.31094 (post-train looping; `paper:no-free-loop`); DelayOPSD 2611.30534; ES vs PG 2611.29795; Language Model Harnesses 2611.28298; BitShare PTQ; Feedback Shortcut serving; LiveLoRA serving; WingBench 2611.28418; FOPL 2611.30338; ExSD 2611.28638; HME-PFD; Don't Train It Write It / Recursive Self-Editing (WeightCode skipped PR 70); Distill the Correction T2I 2611.31048; Tool-to-Self 2611.28564; What Makes Good Data 2611.30207; CausalNTP; Hidden Sensitivity; JKO-GRPO VLA; HyperHarness; Quantizing dLLMs; TAP; GeoMerge-OPD; OVOGO; PackLoop serving; Loop-Count Schedules; Motion Mamba 2.0; Embo-Harness; Let the Fixer Decide 2611.12164 (pre-watermark); Glimpse of Training VLMs; Distilling Visual Agents 2611.28618; Pipeline-Parallel Depth-Recurrent 2611.30581; Feedback-Free Self-Evolution; Prune to Expand; Learning Video Foresight OPSD; honor PR 71/70 SKIP lists (Composable Soft-Prompt Distillation; Self-WSP/WeightCode; LLMs Memorize Hallucinations; Search-Native; Clover-35B).

### 2026-11-24 — ingest method:dram (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale / method:muon2 / method:pmrc)
- Added paper:dram, method:dram, recipe:dram (`code_status: none`, `repo_url: none found`). Mention on task:llm-pretraining-optimization.
- Status active (`sota_for: []`). Principal-random subspace Muon with linear rank reallocation \((k-1,1)\to(0,k)\). LLaMA-60/130/350M C4 avg 36.28 / 37.19 / 38.55 best low-memory. FT peak mem vs Full-Muon 17.9–20.7% (Qwen3-8B 52.80→42.47). No SCALE bake-off.

### 2026-11-24 — ingest method:vopd (active on task:student-distillation; does not supersede method:opd / method:opdvr / method:vista)
- Added paper:vopd, method:vopd, recipe:vopd (`code_status: announced`, juntongshi48/VOPD).
- Status active (`sota_for: []`). Verifier-grounded teacher extrapolation at \(\lambda=0.25\). Qwen3-4B eight-bench avg 66.38 vs OPD 64.71 / ExOPD 65.25 / teacher 64.16. 4B→1.7B 53.32 vs OPD 50.88. Distinct from OPDVR and holi-lab/vOPD 2605.07865.

### 2026-11-24 — ingest method:contrastive-opd (active on task:student-distillation; does not supersede method:opd / method:copd / method:open-mopd)
- Added paper:contrastive-opd, method:contrastive-opd, recipe:contrastive-opd (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Dual-branch strong/weak teacher contrast. MUST NOT reuse slug `copd`. JustRL Pass@16 77.46 vs JSD 75.14; Qwen3 4B/0.6B/1.7B 65.32 vs W2S-OPD 57.80.

### 2026-11-24 — ingest method:muted-distillation (active on task:student-distillation; does not supersede method:opd / method:canopy)
- Added paper:muted-distillation, method:muted-distillation, recipe:muted-distillation (`code_status: none`, `repo_url: none found`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Hide student thoughts from the OPD teacher; reverse-KL on the visible tail. OfficeQA Pro / SpreadsheetBench tokens −57% / −53% vs OPD; SpreadsheetBench pass@1 +4.8.

### 2026-11-24 — ingest method:recurrent-student-opd (active on task:student-distillation; does not supersede method:opd / method:elr / method:concertina)
- Added paper:recurrent-student-opd, method:recurrent-student-opd, recipe:recurrent-student-opd (`code_status: none`, `repo_url: none found`). Mention on task:elastic-depth-looped-lm.
- Status active (`sota_for: []`). Convert the student to cross-token recurrence during OPD (~+3% params, \(1.1\times\) decode). 0.4B + 3.9B teacher GSM8K/MATH500 +10.7 / +6.0 vs vanilla OPD. Qwen2.5-0.5B + 7B 57.5/41.6 vs 53.7/37.6.

### 2026-11-24 — ingest method:aprm (active on task:math-code-rl-dense; does not supersede method:cispo / method:tips)
- Added paper:aprm, method:aprm, recipe:aprm (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). ~46M attention process RM, ranking+counterfactual, \(\beta=0.3\). Average pass@8 +2.88%. Qwen3-1.7B GRPO 52.62→55.97; 4B GRPO 61.68→65.06. Distinct from TIPS / SAEPO.

### 2026-11-24 — ingest method:saepo (active on task:math-code-rl-dense; does not supersede method:cispo / method:gmts / method:creditfilter)
- Added paper:saepo, method:saepo, recipe:saepo (`code_status: none`, `repo_url: none found`).
- Status active (`sota_for: []`). Frozen SAE contrast of correct vs incorrect group tokens. Qwen3-1.7B GRPO math 35.56→38.68; GSPO 36.63→39.55; 4B GRPO code 12.11→17.68. Silent groups get no SAE signal.

### 2026-11-23 — weekday SOTA sweep (Rollout Reuse, cmHC, CreditFilter, State-KL OPD, Gumbel Substitution, Weir; note lora-rlvr-rank-collapse)
- Six active plug-ins and one paper-only note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-23 Librarian weekday sweep after merged PR 70 (watermark 2611.26627 ingest / listing considered 2611.26627, afe1881, 2402 nodes / 9680 edges). Covers Friday 20 Nov 2026 evening through Monday 23 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.26627 plus HF Daily 2026-11-20 leftovers / 2026-11-21 / 2026-11-22 / 2026-11-23. New high id 2611.27570 (ingest) / 2611.27983 (listing considered). Distinct slug `cmhc` from `method:mhc` / `method:simplehc` / `method:tphc`. Distinct `creditfilter` from `method:gmts`. Distinct `state-kl-opd` from `method:cal-opd` / `method:opd-eos` / `method:aopd`. Distinct `gumbel-substitution` from TRACE / TRIAGE / DLC. Distinct `rollout-reuse` from live reverse-KL OPD. Distinct `weir` from CANOPY / TreeHCA / TSBPO.
- SKIP (considered, not ingested): AIMuon 2611.27077 (small scale, no GitHub); Search-Native 2611.26809 (empty artifacts); honor prior CompoundingKernel / Streaming OPD / Ambient SFT / Late Entry / Piccolo / QDA / FlashMorph2 leftover / NariQ / TideCache / PRKV / GrepMem / Blind Spots Travel / CoLiR / ATFlash / WavePrune / Clover-35B 2611.24636; DistP; Mixture of Latent Recursions LoRA; Lossless Re-tokenization; RL Unlearns Corrupted SFT; PLoQ; Composable Soft-Prompt Distill; PRISM; DepThink; QAT relaxation; hallucinations post-train; CFG diffusion RL; Turnout; short-horizon process supervision; DPMA; Model Carving; LEAN; MedicalRSI; HF Daily 2026-11-23 extras unless training (2611.27963, 2611.15449, 2611.27973, 2611.25773, 2611.21485, 2611.27915, 2611.26613, 2611.24077, 2611.22343, 2611.25252, 2611.27229, 2611.27398, 2611.22479, 2611.24025, 2611.27211, 2611.19247, 2611.22495).

### 2026-11-23 — ingest method:rollout-reuse (active on task:student-distillation; does not supersede method:opd / method:vista / method:cispo)
- Added paper:rollout-reuse, method:rollout-reuse, recipe:rollout-reuse (`code_status: released`, vashistht/rollout_reuse). NeurIPS 2026.
- Status active (`sota_for: []`). Reuse saved teacher GRPO traces: pass-rate ordered SFT then mixed-success DPO with teacher-top1. Maths avg@8 vs canonical −0.37 (CI includes 0); naive SFT −1.95. Avoids 58.3M maths + 17.6M coding regen. Gemma-2-2B MATH500 4.3%→17.1%. Distinct from live reverse-KL OPD.

### 2026-11-23 — ingest method:cmhc (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:mhc / method:simplehc / method:tphc)
- Added paper:cmhc, method:cmhc, recipe:cmhc (`code_status: released`, Newiz430/cmHC). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). Contract mHC-lite permutation bases toward the Birkhoff barycenter (λ=0.97, K=2). OpenWebText vs mHC-lite −0.0073/−0.0024/−0.0045 S/M/L. 6B-MoE −0.002 vs mHC at 71.5k. 300B-MoE −0.0157 vs mHC at 2k (early caveat). Ascend latency −44.8%.

### 2026-11-23 — ingest method:creditfilter (active on task:math-code-rl-dense; does not supersede method:cispo / method:gmts)
- Added paper:creditfilter, method:creditfilter, recipe:creditfilter (`code_status: released`, yoctta/CreditFilter).
- Status active (`sota_for: []`). Within-response entropy-rank token window on a DAPO host. Three-seed vs DAPO MATH500 0.860±0.025 vs 0.783±0.107 (+7.7), AIME24 +10.5, AIME25 +9.1. Seed 201 0.876/0.338/0.277 vs DAPO 0.830/0.244/0.177 vs GRPO 0.833/0.263/0.184. 2.1× DAPO tokens at equal steps. Distinct from GMTS |E·ω|.

### 2026-11-23 — ingest method:state-kl-opd (active on task:student-distillation; does not supersede method:opd / method:cal-opd / method:aopd)
- Added paper:state-kl-opd, method:state-kl-opd, recipe:state-kl-opd (`code_status: released`, zhangxinnan123/learning-dynamic-opd).
- Status active (`sota_for: []`). State-conditioned FKL/RKL from student coverage of the teacher top-p set. Base math Avg@8 +2.36/+2.50/+1.72, Best@8 +2.60/+4.26/+6.24. SFT init +2.08/+1.38/+1.59 Avg@8. Code Avg@8 +2.92/+3.19/+3.44; LiveCodeBench +6.00/+10.93/+8.14. Distinct from Cal-OPD / OPD-EOS / AOPD.

### 2026-11-23 — ingest method:gumbel-substitution (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage / method:dlc / method:sao)
- Added paper:gumbel-substitution, method:gumbel-substitution, recipe:gumbel-substitution (`code_status: released`, reliquadotai/reliquary). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Shared-Gumbel sampler/trainer token substitution without q(y). Lab uncorrected drift 170–4800×. 2B mismatch uncorrected collapses. Production 9B 158 steps / 15.75B tokens match 0.979, 1.21% substituted. SWE-bench 17.3→43.6; TMax 28.4→74.8; LCB +21.3; AIME 2025 73.3→91.2. NOT a TRACE bake-off.

### 2026-11-23 — ingest method:weir (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:treehca / method:tsbpo)
- Added paper:weir, method:weir, recipe:weir (`code_status: none`, `repo_url: none found`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Neyman task budgets plus watershed forks on a discounted prefix tree. 3B/7B vs CAPO QA 32.18/37.85 vs 28.99/35.63; ALFWorld 84.83/87.81 vs 81.09/84.33; WebShop 78.47/81.90 vs 76.27/80.40; 0.71–0.72× tokens. CAPO is not a library node. Author names read as pseudonyms.

### 2026-11-23 — ingest paper:lora-rlvr-rank-collapse (claim note on method:lr-matters-lora / method:cispo; does not retarget lr-matters-lora or CISPO)
- Added paper:lora-rlvr-rank-collapse. Linked from method:lr-matters-lora / method:cispo papers and do_not_use_for; redirects on task:lora-quality-tuning / task:parameter-efficient-fine-tuning / task:math-code-rl-dense.
- Qwen3-8B DeepMath-Hard r=64 73.1% → r=128 4.7% / r=256 2.3%. Do not revive DoRA. Code Shrimpstanot/structure-over-scale.

### 2026-11-20 — weekday SOTA sweep (Canon Layers, VisAlloc, AutoMaster, Shadow Posterior Matching, HiSA, ROAM-GRPO; notes budget-internalization, diffusion-rl-is-steering)
- Six active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-20 Librarian weekday sweep after merged PR 69 (watermark 2611.24809 ingest / listing considered 2611.24936, 059b089, 2382 nodes / 9620 edges). Covers Friday 20 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.24936 plus HF Daily 2026-11-19 leftovers (already ingested/skipped last run) / 2026-11-20. New high id 2611.26627 (ingest) / 2611.26627 (listing considered). Distinct slug `hisa-rope` from AF1 HiSA. Distinct `shadow-posterior-matching` from `method:bpo` (PMD). Distinct `visalloc` from `method:where-opd` / `method:cv-opd`. Distinct `automaster` from `method:autosft` / `method:harness-zero` / `method:code2skill` / `method:copd`. Distinct `canon-layers` from `method:chorus`. Distinct `roam-grpo` from `method:team-grpo` / `method:dart-es` / `method:datpo`.
- SKIP (considered, not ingested): CompoundingKernel 2611.19230 (pre-watermark kernel-search agent); honor prior Streaming OPD / Ambient SFT / Late Entry 2611.24576 / Piccolo 2611.24651 / QDA 2611.23388; On-Policy Morphing leftover 2611.24809 (= FlashMorph2); NariQ 2611.26157 (PTQ); TideCache 2611.26619 (serving); PRKV 2611.24969 (training-free KV eviction); GrepMem eval; Blind Spots Travel 2611.25191; CoLiR 2611.25989 (CRL replay); HF Daily 2026-11-20 non-train (Mind2Act, WeVisForensics, WeMM-Video, Conscious Mind, Coda-DaVinci, 3D GS, EgoCaptioner, HiUni, TuringSpace, ZeroVLN, Depth Pro 2, AltRA-Test, WAM-Policy, WM^MLLM, MoBA serving, Action Effect Matching, Weight-Space Programming, Twice-Told Critiques, VSpark, Online Mistake Detection, CPU Inside LLM, Accord, Inhabitant, Embeddings vs Grep, DailySafe, SpecWM, Direct3D-V3, Phantom Success, One Prior Two Dynamics, S1CogBench, VideoLLM Shortcut, PlayCraft, NarrowSpec, AURA, Probing/Steering, TwinD/TwinLab-Bench). Concurrent ATFlash / WavePrune mentioned in HiSA, not ingested.

### 2026-11-20 — ingest method:canon-layers (active on task:pretrain-dense-7b; does not supersede method:muon2 / method:mamba-2 / method:chorus)
- Added paper:canon-layers, method:canon-layers, recipe:canon-layers (`code_status: released`, facebookresearch/PhysicsLM4). Mentions on task:llm-pretraining-optimization / task:linear-time-sequence-modeling.
- Status active (`sota_for: []`). Local token mixing (<0.2% params). 8B ~30% token save; Llama 8B/1T lm-eval/MMLU 66.9/60.6 vs LlamaCanon 67.7/62.4; GLA5+Canon 68.0/63.0 vs Mamba2 67.3/61.6 vs GDN2+Canon 68.2/64.0. LlamaCanon matches Llama-3.1-8B at 1/15 tokens.

### 2026-11-20 — ingest method:visalloc (active on task:privileged-teacher-opsd; does not supersede method:vista / method:where-opd / method:cv-opd)
- Added paper:visalloc, method:visalloc, recipe:visalloc (`code_status: released`, Kaelyn01/VisAlloc). Mention on task:student-distillation.
- Status active (`sota_for: []`). Sample-level crop filter plus token-level conserved-budget OPSD. Qwen3.5-4B/9B eight-bench macro 81.44/84.92 vs Vision-OPD 80.47/84.40. Vision-OPD is not a library node.

### 2026-11-20 — ingest method:automaster (active on task:student-distillation; does not supersede method:opd / method:autosft / method:harness-zero / method:code2skill / method:copd)
- Added paper:automaster, method:automaster, recipe:automaster (`code_status: released`, RUCAIBox/AutoMaster). Mentions on task:instruct-sft-alignment / task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Skill-conditioned teacher rollouts then SFT (Skill-FT). Qwen3.5-4B/9B vs vanilla SFT: TB2.1 22.47→28.09 / 26.59→35.58; BrowseComp 43.24→46.13 / 46.85→51.53; Doc2Repo 32.30→33.72 / 36.05→40.79. 4B BrowseComp/Doc2Repo CIs include 0.

### 2026-11-20 — ingest method:shadow-posterior-matching (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:fewsteprl / method:edmd)
- Added paper:shadow-posterior-matching, method:shadow-posterior-matching, recipe:shadow-posterior-matching (`code_status: released`, shadow-posterior/code). MUST NOT use slug PMD (`method:bpo`).
- Status active (`sota_for: []`). Few-step shadow-posterior RL. 4-step SD3.5-M GenEval 0.94 / OCR 0.96 / PickScore 23.84 vs strongest 4-step baseline 0.86 / 0.95 / 23.36.

### 2026-11-20 — ingest method:hisa-rope (active on task:pretrain-dense-7b; does not supersede method:sas / method:mamba-2 / method:af1)
- Added paper:hisa-rope, method:hisa-rope, recipe:hisa-rope (`code_status: released`, ambroise-b/hisa). Mention on task:posttrain-attention-sparsification. MUST NOT use slug hisa (AF1).
- Status active (`sota_for: []`). RoPE hidden-dimension QK sparsity. 135M 4K val 2.880 vs dense 2.906 at 29.3% QK; 16K PG19 3.170 vs dense 3.205 at 20.2% QK; Flash-HiSA 2.892 vs FA3 2.904, 238k vs 236k tok/s, ρ=34.8%.

### 2026-11-20 — ingest method:roam-grpo (active on task:passk-reasoning-coverage; does not supersede method:es-reasoning / method:cispo / method:team-grpo)
- Added paper:roam-grpo, method:roam-grpo, recipe:roam-grpo (`code_status: none`, `repo_url: none found`). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Routed off-mode approach mining on a GRPO host. pass@16 +4.7%; embedding cosine distance 1.5–2× on MATH lvl5 1000-problem subset.

### 2026-11-20 — ingest paper:budget-internalization (claim note on method:cispo; does not retarget CISPO)
- Added paper:budget-internalization. Linked from method:cispo papers and do_not_use_for; redirect on task:math-code-rl-dense.
- Qwen3.5-4B 4k-trained: 4K +34.8 pp / 64K −30.2 pp vs base. SFT on truncated traces reproduces it. Complements When2Think / LoCo / AES / LSD / `paper:two-clocks-rlvr`. Checkpoints huggingface.co/collections/JetBrains-Research/budget-internalization.

### 2026-11-20 — ingest paper:diffusion-rl-is-steering (claim note on method:diffusion-opsd; does not retarget DiffusionOPSD / Self-OPD)
- Added paper:diffusion-rl-is-steering. Linked from method:diffusion-opsd papers and do_not_use_for; redirect on task:posttrain-diffusion.
- Constant per-block steering vectors (0.29M vs 18.8M LoRA) recover 90.0–96.3% of six image RL reward gains.

### 2026-11-19 — weekday SOTA sweep (COPD, Levenshtein Editing, FlashMorph2, ECA, Chorus, CurvDelta; note opd-token-order)
- Six active plug-ins and one paper-only note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-19 Librarian weekday sweep after merged PR 68 (watermark 2611.23124 ingest / listing considered 2611.23229, dce35a3, 2363 nodes / 9566 edges). Covers Thursday 19 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.23229 plus HF Daily 2026-11-18 leftovers (already ingested/skipped last run) / 2026-11-19. New high id 2611.24809 (ingest) / 2611.24936 (listing considered). Distinct slug `levenshtein-edit-dlm` from `method:led`. Distinct `copd` from cisnlp/COPSD. Distinct `flashmorph2` from `method:sas`. Distinct `eca` from `method:gca` / `method:eg-grpo`. Distinct `chorus` from Engram (not a library node). Distinct `curvdelta` from `method:lr-matters-lora`.
- SKIP (considered, not ingested): Streaming OPD 2611.22298; Ambient SFT 2611.23229; InfuseLoop; BQ-LoRA; AGA/RiDEx; PACT GUI; Self-rewriting 2611.21885; Xing4; CrossEnv; HADVQ/DAQ; Structure-Residual; DeltaHarness/JevRSI/RSI-Prime; TempQuant/RISA; RepoFactory / Agentic OPD ReAct / Sage / K2-Horizon / LoopFill; GUARD 2611.23476 (frozen-weight harness RSI); Late Entry 2611.24576 (inference/serving); Piccolo 2611.24651 (decision-model RSI); Clover-35B 2611.24636 (model card); Objective-Specialized mHC 2611.24567 (small retrieval study); QDA 2611.23388 (PTQ recipe search, will-release); MINT 2611.24413 (MuJoCo/control); Introspective Oversight; AnyS1/Thinking Fast Anywhere (inference System-1); GRAFT agent design 2611.23509 (slug collision with method:graft); CPT Québec French; BaseRSI (training-free weight edits); COTEX (continual tools); Inherited Adapter Experts 2611.24145; Depth Before Breadth 2611.24697; Do Frontier Ingredients (small factorial); Jailbreak Detection 2611.24936.

### 2026-11-19 — ingest method:copd (active on task:student-distillation; does not supersede method:opd / method:actionopd / method:canopy)
- Added paper:copd, method:copd, recipe:copd (`code_status: none`, project liruiluo.github.io/communicative-opsd/). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Black-box NL consult then privileged OPSD+RL. CAMG-II 4B 45.3→59.8 vs ActionOPD 51.2 (2.46× gain); 9B 54.2→61.3 vs ActionOPD 54.6. TB 2.1 / SWE-Bench Pro V2 COPD-9B avg 30.3 vs Qwen3.5-35B-A3B 30.6. Distinct from ActionOPD / Bridged Self-Distill / Stepwise Querying / CAMP-II.

### 2026-11-19 — ingest method:levenshtein-edit-dlm (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:led / method:remar)
- Added paper:levenshtein-edit-dlm, method:levenshtein-edit-dlm, recipe:levenshtein-edit-dlm (`code_status: released`, inclusionAI/LLaDA2.X). MUST NOT use slug led.
- Status active (`sota_for: []`). Insert/delete post-train. LLaDA2.1-Mini 16B conf-guided 54.86→57.10 / conf-free 27.52→47.19; block 128 36.97→51.34. Distinct from method:led (lookahead-edit SFT).

### 2026-11-19 — ingest method:flashmorph2 (active on task:posttrain-attention-sparsification; does not supersede method:sas / method:mamba-2)
- Added paper:flashmorph2, method:flashmorph2, recipe:flashmorph2 (`code_status: none`; v1 is LanDisen/FlashMorph). Mention on task:linear-time-sequence-modeling.
- Status active (`sota_for: []`). On-policy discrete hybrid layer selection. vs FlashMorph RULER 63.26→65.68 / LongBench 29.86→30.94; 0.72–3.57 GPU-h for 0.6B–8B.

### 2026-11-19 — ingest method:eca (active on task:web-search-agent-rl; does not supersede method:iris / method:gca / method:eg-grpo)
- Added paper:eca, method:eca, recipe:eca (`code_status: none`; Snowball0823/ECA is unrelated).
- Status active (`sota_for: []`). Evidence-only Φ(D) potential. ECA-Horizon vs GRPO Qwen2.5-3B/7B macro EM +1.03 / +4.80 (45.80 vs 44.77 / 51.60 vs 46.80).

### 2026-11-19 — ingest method:chorus (active on task:pretrain-dense-7b; does not supersede method:muon2 / method:olmo-3)
- Added paper:chorus, method:chorus, recipe:chorus (`code_status: released`, dualverse-ai/chorous). Mention on task:llm-pretraining-optimization.
- Status active (`sota_for: []`). Shared n-gram tables plus layer-wise rescale. ClimbMix 1.2B tables 0.9229 BPB beat 9.6B Engram/FactorEngram; 9.6B Chorus 0.9148 vs FactorEngram 0.9258. Ember −99.2% table-optimizer mem.

### 2026-11-19 — ingest method:curvdelta (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:curvdelta, method:curvdelta, recipe:curvdelta (`code_status: released`, xiaozi-max/curvdelta_learning). Mention on task:parameter-efficient-fine-tuning.
- Status active (`sota_for: []`). K-FAC low-curvature sequential PEFT. Gemma-3-1B math ALL 22.2 vs FT 19.4 / LoRA 17.5; Llama-2-7B math CurvLoRA ALL 40.1 vs Replay 40.2 / FT 33.4.

### 2026-11-19 — ingest paper:opd-token-order (claim note on method:opd; does not retarget OPD)
- Added paper:opd-token-order. Linked from method:opd papers and do_not_use_for; redirect on task:student-distillation.
- Sequence-level future-agreement bias; reverse-KL can vanish. Qwen3-1.7B vs Qwen3-8B: sequence-level OPD refuses nearly all WildJailbreak benign requests (teacher 17.5%). Code princeton-pli/opd-objectives-analysis.

### 2026-11-18 — weekday SOTA sweep (TPHC, M3OPD-Reasoner, RSC, ASH, Gaze-RL, ReMaRL)
- Six active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-18 Librarian weekday sweep after merged PR 67 (watermark 2611.21020 ingest / listing considered 2611.21608, 820312b, 2345 nodes / 9512 edges). Covers Wednesday 18 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.21608 (listing 2611.21622–2611.23229) plus HF Daily 2026-11-17 leftovers (already ingested/skipped last run) / 2026-11-18. New high id 2611.23124 (ingest) / 2611.23229 (listing considered). Distinct slug `tphc` from `method:simplehc` / `method:mhc` / `method:msar`. Distinct `m3opd-reasoner` from `method:open-mopd` / `method:reframe`. Distinct `rsc` from `paper:score-centering-pg` (does not add to that paper's methods list). Distinct `ash` from `method:ase` / `method:h2r` / `method:guided-rlvr` / `method:sv-training`. Distinct `gaze-rl` from `method:vision-rl2` / `method:cyclegrpo`. Distinct `remar` from `method:tdlm` / `method:forkgrpo`.
- SKIP (considered, not ingested): Streaming OPD 2611.22298 (sync 73.39 vs 74.30; SH-OPD / Flash-OPD already cover horizon); Ambient SFT WIP 2611.23229; InfuseLoop 2611.22426; BQ-LoRA 2611.22334; AGA 2611.23038 / RiDEx 2611.22052; PACT GUI 2611.22591 (slug collision with `method:pact`); Self-rewriting 2611.21885; Xing4 2611.22115; CrossEnv 2611.22777 (no code; incremental vs CodeMidas / SynthAPI / ToolSpace); HADVQ / DAQ; Structure-Residual BBC/CC; DeltaHarness / JevRSI / RSI-Prime / gameplay self-improve; TempQuant / RISA / Kernel Reality Check; “Do LLM agents still need to be told”; RepoFactory / Agentic OPD ReAct / Sage / K2-Horizon / LoopFill (honor yesterday SKIP).

### 2026-11-18 — ingest method:tphc (active on task:llm-pretraining-optimization; does not supersede method:mhc / method:simplehc / method:deepseek-v4)
- Added paper:tphc, method:tphc, recipe:tphc (`code_status: released`, wuyou2002/TPHC). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). TP-grouped Hyper-Connection updates. 1.1B / 100B SlimPajama TPHC4 2.0838 / 48.9 vs mHC4 2.0985 / 48.6; TPHC8 2.0706 / 49.3 vs mHC16 2.0885 / 49.0.

### 2026-11-18 — ingest method:m3opd-reasoner (active on task:student-distillation; does not supersede method:open-mopd / method:reframe / method:opd)
- Added paper:m3opd-reasoner, method:m3opd-reasoner, recipe:m3opd-reasoner (`code_status: released`, ngquangtrung57/M3OPD-Reasoner).
- Status active (`sota_for: []`). VLM GSPO teachers then MOPD then MixRL. Qwen3.5-9B 21-bench avg@8 MixRL 74.4 → MOPD+MixRL 75.9. Paper MOPD is not the library 83.4% bake-off.

### 2026-11-18 — ingest method:rsc (active on task:agentic-async-rl; does not supersede method:sao / method:cispo / method:dlc / method:canopy / paper:score-centering-pg)
- Added paper:rsc, method:rsc, recipe:rsc (`code_status: announced`, BiEchi/rsc empty). Mentions on task:math-code-rl-dense / task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Reverse-KL score centering. AppWorld 14.04 vs SC 12.28 (+14.3%); BabyAI 18.06 vs IS-PPOClip 1.83 (9.9×). Does not add method:rsc to paper:score-centering-pg methods.

### 2026-11-18 — ingest method:ash (active on task:math-code-rl-dense; does not supersede method:cispo / method:h2r / method:guided-rlvr / method:sv-training / method:ase)
- Added paper:ash, method:ash, recipe:ash (`code_status: none`).
- Status active (`sota_for: []`). Hint-augmented GRPO via residual activation steering. Qwen3-4B-Base pass@8 math avg 50.54 GRPO → 55.83 ASH; OOD 66.86 → 70.47 vs HILL 53.58 / 68.34.

### 2026-11-18 — ingest method:gaze-rl (active on task:mllm-finegrained-perception-rl; does not supersede method:vision-rl2 / method:cyclegrpo / method:eps-prompt-scaffolding / method:orarl)
- Added paper:gaze-rl, method:gaze-rl, recipe:gaze-rl (`code_status: released`, lixuan27/Gaze-RL-main). Mentions on task:rl-video-mllm / task:mllm-rl-prompt-curriculum.
- Status active (`sota_for: []`). Mean-one latent reward landing field. Qwen2.5-VL-7B Geometry3K 36.8→47.9 vs GRPO 39.6 / DAPO 41.9; MathVista 67.2→70.4 vs GRPO 68.6.

### 2026-11-18 — ingest method:remar (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:tdlm / method:forkgrpo / method:semicat)
- Added paper:remar, method:remar, recipe:remar (`code_status: released`, EgorShibaev/remarl). Mention on task:continuous-diffusion-lm-pretrain.
- Status active (`sota_for: []`). Frozen-dLLM GRPO unmask/retain/remask. LLaDA-8B-Instruct GSM8K NFE8 53.60 vs P2′ τ=1 28.76 / calibrated τ=0.25 42.30.

### 2026-11-17 — weekday SOTA sweep (FlashREINFORCE, TA-OPSD, B-OPSD, ECOD, SWE-OPD, SpeCal, POLPO, SH-OPD; notes optimizer-kl-distill, opd-backdoor-propagation)
- Eight active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-17 Librarian weekday sweep after merged PR 66 (watermark 2611.18533 ingest / listing considered 2611.18563, 6da3ba5, ~2319 nodes / 9410 edges). Covers Tuesday 17 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.18563 (listing 2611.18564–2611.21608) plus double-check 2611.18534–2611.18563 (empty) and HF Daily 2026-11-16 leftovers (already ingested/skipped last run) / 2026-11-17. New high id 2611.21020 (ingest) / 2611.21608 (listing considered). Distinct slug `flashreinforce` from `method:flash-opd`. Distinct `ta-opsd` from `method:opd-eos`. Distinct `b-opsd` from `method:bopd`. Distinct `polpo` from `method:gpdpo`. Distinct `sh-opd` from `method:flash-opd`.
- SKIP (considered, not ingested): Trident 2611.18585 (test-time harness); LoopFill / LoopSkim (inference); Sage / K2-Horizon reports; GRAFT LoRA 2611.18638 (weak vs random LoRA; distinct from `method:graft`); Check Token 2611.18564; ParGLU (30–152M); CertiSum / MIXFP4; Latent Lattice 2611.21608; LEAF-OPD unlearning; PREFACE; RepoFactory; STONE 2611.18916; DistOPD 2611.18648; Agentic OPD ReAct analysis.

### 2026-11-17 — ingest method:flashreinforce (active on task:agentic-async-rl; does not supersede method:sao / method:cispo / method:ftw / method:muon-lh-rl)
- Added paper:flashreinforce, method:flashreinforce, recipe:flashreinforce (`code_status: released`, NVIDIA-NeMo/labs-molt). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Critic-free one-rollout async RL. Qwen2.5-Math-1.5B 38.0 vs GRPO +1.7 at 256k vs 512k rollouts; ALFWorld 98.3%/96.5%; 6k updates at lag ~4. Distinct from method:flash-opd.

### 2026-11-17 — ingest method:ta-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:opd-eos)
- Added paper:ta-opsd, method:ta-opsd, recipe:ta-opsd (`code_status: released`, gtbxdf4/TA-OPSD).
- Status active (`sota_for: []`). Stop/Continue Distillation plus Repetition-Aware Unlikelihood. Qwen3 1.7B/4B/8B beats OPSD. Distinct from method:opd-eos.

### 2026-11-17 — ingest method:b-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:u-opsd / method:bopd)
- Added paper:b-opsd, method:b-opsd, recipe:b-opsd (`code_status: released`, ZevineXu/B-OPSD).
- Status active (`sota_for: []`). Self-generated problem briefs, no GT. Beats OPSD average at three Qwen3 sizes. Distinct from method:bopd.

### 2026-11-17 — ingest method:ecod (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:opd)
- Added paper:ecod, method:ecod, recipe:ecod (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Experience-calibrated teacher weights on multi-turn OPD. Up to +4.06% vs OPD ALFWorld unseen.

### 2026-11-17 — ingest method:swe-opd (active on task:student-distillation; does not supersede method:opd / method:cross-tokenizer-opd / method:mini-swe-agent)
- Added paper:swe-opd, method:swe-opd, recipe:swe-opd (`code_status: released`, ernie-research/SWE-OPD). Mentions on task:cross-tokenizer-opd / task:software-engineering-agent-harness.
- Status active (`sota_for: []`). Agentic-coding OPD with an offline cached teacher. Qwen3.5-9B SWE-bench Pro 35.9→39.4; 59.4–72.6% fewer GPU-h. High ingest id 2611.21020.

### 2026-11-17 — ingest method:specal (active on task:label-free-reasoner-posttrain; does not supersede method:u-opsd)
- Added paper:specal, method:specal, recipe:specal (`code_status: none`). KDD 2027.
- Status active (`sota_for: []`). Hidden-state spectra rescale unsupervised RLVR advantages; does not redefine the unlabeled reward.

### 2026-11-17 — ingest method:polpo (active on task:multi-reward-rlvr; does not supersede method:corrgrpo / method:dara / method:gpdpo)
- Added paper:polpo, method:polpo, recipe:polpo (`code_status: none`). Distinct from method:gpdpo.
- Status active (`sota_for: []`). DPO-style listwise likelihood over Pareto rankings across verifiers.

### 2026-11-17 — ingest method:sh-opd (active on task:student-distillation; does not supersede method:opd / method:flash-opd)
- Added paper:sh-opd, method:sh-opd, recipe:sh-opd (`code_status: released`, chen123CtrlS/SH-OPD). Distinct from method:flash-opd.
- Status active (`sota_for: []`). Shared horizon per batch; math ~45% / code ~60% of full-OPD per-update cost.

### 2026-11-17 — ingest paper:optimizer-kl-distill (claim note on method:muon2; does not retarget Muon2)
- Added paper:optimizer-kl-distill. Linked from method:muon2 papers and do_not_use_for; redirect on task:llm-pretraining-optimization. Mention on task:student-distillation.
- AdamW lowest val KL on short-horizon FKL distill; SOAP/Shampoo/Muon do not transfer. Complements paper:muon-adamw-ft-gap.

### 2026-11-17 — ingest paper:opd-backdoor-propagation (claim note on method:opd; does not retarget OPD)
- Added paper:opd-backdoor-propagation. Linked from method:opd papers and do_not_use_for; redirect on task:student-distillation.
- Teacher SFT backdoors transfer under OPD with tiny trigger exposure, stronger than conventional distill. Complements paper:opd-safety-backdoor.

### 2026-11-16 — weekday SOTA sweep (Loopback, Concertina, SCALAR, SEBO, TIDE, ModHarness-RL, eDMD, ACE-RL; note muon-temporary-wd)
- Eight active plug-ins and one paper-only note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-16 Librarian weekday sweep after merged PR 65 (watermark 2611.16905 ingest / listing considered 2611.17332, 872c10d, ~2294 nodes / 9340 edges). Covers Friday 13 Nov evening through Monday 16 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.17332 (listing 2611.17338–2611.18563) plus double-check 2611.16905–2611.17332 and HF Daily 2026-11-14 / 2026-11-15 (empty weekend) / 2026-11-16 leftovers (Loopback 2611.07226, eDMD 2611.17194) plus 2026-11-13 leftover ACE-RL 2611.16409. New high id 2611.18533 (ingest) / 2611.18563 (listing considered). Distinct slug `scalar-peft` from other PEFT nodes. Distinct `sebo` from SPG. Distinct `acerl` from `method:ace`. Distinct `edmd` from `method:idm` / `method:fewsteprl`. Distinct `tide` from `method:thundersyncrl`. Distinct `modharness-rl` from `method:harnessrl` / `method:omp2-harness`.
- SKIP (considered, not ingested): LoRAWeaver 2611.17340; RL^RT 2611.18035; Model Annealing / BiTE; MXFP6; VEPO; Antidistillation; SURFACE; Right Token / CLABS; Evidence-Governed Evolution 2611.16378; Mobile AI Factory 2611.13509; G-CAST 2611.17814; MoE router ensembling 2611.17472; ARCHER 2611.18494; Reflect-Reasoning 2611.17398; AutoRL 2611.17790; MIRIX-2.0; HF 11-16 robotics/video/eval leftovers.

### 2026-11-16 — ingest method:loopback-transformer (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:elr)
- Added paper:loopback-transformer, method:loopback-transformer, recipe:loopback-transformer (`code_status: released`, yancyou/Loopback). Mention on task:elastic-depth-looped-lm.
- Status active (`sota_for: []`). Residual-update memory with geometric decay plus attention. ClimbMix 191M 2.6187 vs Standard 2.6234; 374M 2.4008 vs 2.4395; 778M 2.2404 vs 2.2644; 3B WikiText 16.74 vs 17.28. HF leftover 2611.07226.

### 2026-11-16 — ingest method:concertina (active on task:student-distillation; does not supersede method:opd / method:elr)
- Added paper:concertina, method:concertina, recipe:concertina (`code_status: released`, myboker/concertina). Mention on task:elastic-depth-looped-lm.
- Status active (`sota_for: []`). Fold N teacher layers into a shared loop plus SVD low-rank corrections; FKL+CE. Qwen3-4B N=2 → 2.27B on 22B tokens retains 84% of the teacher.

### 2026-11-16 — ingest method:scalar-peft (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora / method:aqlora-q)
- Added paper:scalar-peft, method:scalar-peft, recipe:scalar-peft (`code_status: none`). Mention on task:parameter-efficient-fine-tuning.
- Status active (`sota_for: []`). Frozen activation-derived basis; train layer scalars. Qwen2.5-7B 88.9 vs LoRA r=8 88.8 at ~1/25 params.

### 2026-11-16 — ingest method:sebo (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:justopd / method:forkgrpo)
- Added paper:sebo, method:sebo, recipe:sebo (`code_status: announced`, githubhyz/See_Every_Block_Once empty). AACL-IJCNLP 2026.
- Status active (`sota_for: []`). Full-block unbiased ELBO for masked dLLMs. LLaDA-8B-Instruct GSM8K 82.26 / MATH-500 38.00 / Sudoku 91.39 vs SPG 72.73.

### 2026-11-16 — ingest method:tide (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:sao / method:thundersyncrl)
- Added paper:tide, method:tide, recipe:tide (`code_status: none`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Colocated on-policy GPU reclaim. Up to 1.36× vs colocated; 77–97% of optimal. Distinct from method:thundersyncrl.

### 2026-11-16 — ingest method:modharness-rl (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:harnessrl / method:self-hpo)
- Added paper:modharness-rl, method:modharness-rl, recipe:modharness-rl (`code_status: none`). Project zlhe0.github.io/ModHarness-RL.
- Status active (`sota_for: []`). Learnable Compression+Steering over typed State during GRPO. CodeSearch +14–24% vs a fixed harness.

### 2026-11-16 — ingest method:edmd (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:idm / method:fewsteprl)
- Added paper:edmd, method:edmd, recipe:edmd (`code_status: released`, Westlake-AGI-Lab/eDMD).
- Status active (`sota_for: []`). Endpoint-only fake-score DMD; no real images. SD3-M HPSv3++ 11.171 vs D-DMD 10.841; FLUX.2-klein-4B 12.699 vs DMD2 11.337.

### 2026-11-16 — ingest method:acerl (active on task:agent-memory; does not supersede method:ace / method:canopy)
- Added paper:acerl, method:acerl, recipe:acerl (`code_status: none`). Mention on task:outcome-only-long-horizon-agent-rl. Distinct from method:ace. HF leftover 2611.16409.
- Status active (`sota_for: []`). Freeze ACE; co-optimize actor/reflector/curator; reward handoff by a downstream actor. Qwen3-4B-Instruct RSI@3 AppWorld 0.667 vs GRPO-in-harness 0.60.

### 2026-11-16 — ingest paper:muon-temporary-wd (claim note on method:muon2; does not retarget Muon2)
- Added paper:muon-temporary-wd. Linked from method:muon2 papers and do_not_use_for; redirect on task:llm-pretraining-optimization.
- Temporary WD λ=0.15 first 44% of 1.4B FineWeb-100B looks 0.26 nats worse at removal, overtakes at 73%, finishes 0.0275–0.028 nats better. Complements paper:muon-sw-tuning-gap.

### 2026-11-13 — weekday SOTA sweep (FOAM, SimpleHC, LGPO, Sparse Teacher Support, OPSD4MAS, StateAlign, SoScale, HiVe-Mem; notes trait-hitchhiking, history-cleaning-hurts)
- Eight active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-13 Librarian weekday sweep after merged PR 64 (watermark 2611.14515, 7226665, ~2268 nodes / 9248 edges). Covers Friday 13 Nov 2026 arXiv cs.LG/cs.CL/cs.AI after 2611.14515 (listing considered 2611.14520–2611.17332) plus HF Daily 2026-11-12 / 2026-11-13 leftovers (FOAM 2611.16905, SimpleHC 2611.05984, HiVe-Mem 2611.12872). New high id 2611.16905 (ingest) / 2611.17332 (listing considered). Distinct slug `hive-mem` from `method:hive-synth`. Distinct `sparse-teacher-support` from `method:sparse-opd-supervision`. Distinct `opsd4mas` from `method:multiagent-opd`.
- SKIP (considered, not ingested): JudgeMix 2611.16174; LoCoJAX 2611.16301; Rectified Looped Transformer 2611.16265; WIS-MeZO 2611.16317; Actor/Judge/Teacher 2611.17167; Verify by Doing 2611.15276; Pretraining Data Statistics 2611.16882; DISCERN 2611.15729; MemCredit 2611.15600; MAPE 2611.17068; PECA 2611.17128; PhysLoop 2611.16748; EasyFoam 2611.14525; AutoAssumption 2611.14844; KernelMosaic 2611.14604; EvoX 2611.15006; G-STAR 2611.13004; BookNavigator already ingested; HF 11-12 leftovers already skipped (GTAGym, SparseRead); philosophy/materials/Lie-super/EBV 2611.14520–14524.

### 2026-11-13 — ingest method:foam (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:soap-muon-scale)
- Added paper:foam, method:foam, recipe:foam (`code_status: announced`, naver-ai/foam README-only). Mention on task:full-param-memory-efficient-pretrain.
- Status active (`sota_for: []`). Input-only SOAP plus factored Adam-moment. Matches Muon/SOAP val loss 124M–760M; t_A within 7% of AdamW; ~50% SOAP optimizer state. Distinct from method:clean. HF leftover (not on Friday cs.LG/CL/AI listing). High ingest id 2611.16905.

### 2026-11-13 — ingest method:simplehc (active on task:llm-pretraining-optimization; does not supersede method:mhc / method:deepseek-v4)
- Added paper:simplehc, method:simplehc, recipe:simplehc (`code_status: announced`, aHapBean/SimpleHC README+PDF). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). Matches mHC 15B/30B MoE with 2.4% extra train time vs vanilla. HF leftover below watermark.

### 2026-11-13 — ingest method:lgpo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:lgpo, method:lgpo, recipe:lgpo (`code_status: none`).
- Status active (`sota_for: []`). Soft trust region from current-policy likelihood; drops old-policy logp. Qwen2.5-3B 3.37h→2.85h/epoch (~18%). Ratio clip is a no-op when ratio=1.

### 2026-11-13 — ingest method:sparse-teacher-support (active on task:student-distillation; does not supersede method:opd)
- Added paper:sparse-teacher-support, method:sparse-teacher-support, recipe:sparse-teacher-support (`code_status: none`). Distinct from method:sparse-opd-supervision.
- Status active (`sota_for: []`). Forward-KL from teacher's highest-prob vocab fraction. Qwen3 4B→1.7B 0.01% vocab (k=15 of 151936) no MMLU-Pro drop.

### 2026-11-13 — ingest method:opsd4mas (active on task:student-distillation; does not supersede method:opd / method:single-agent-plus-tools)
- Added paper:opsd4mas, method:opsd4mas, recipe:opsd4mas (`code_status: released`, Camel-Prince/OPSD4MAS). Mention on task:multi-agent-orchestration.
- Status active (`sota_for: []`). Communication as token-level OPSD credit. MATH pass@4 up to +20.00 vs GRPO. Distinct from method:multiagent-opd.

### 2026-11-13 — ingest method:statealign (active on task:agentic-async-rl; does not supersede method:sao / method:canopy)
- Added paper:statealign, method:statealign, recipe:statealign (`code_status: released`, ZhexiLu/StateAlign). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). State-contrast RL. Qwen3-8B BFCL v4 45.5%→55.2%; hallucination 62.2%→56.1% vs outcome-only.

### 2026-11-13 — ingest method:soscale (active on task:fp4-hardware-training; does not supersede method:quartet-ii)
- Added paper:soscale, method:soscale, recipe:soscale (`code_status: none`). Distinct from DualQuant / ResCom.
- Status active (`sota_for: []`). Hessian-aware hierarchical FP4 scale-code search plus GPTQ recovery. Qwen3-14B W4A4 retains 97.17%/99.20%/99.40% of BF16 avg under MXFP4/NVFP4/HiF4.

### 2026-11-13 — ingest method:hive-mem (active on task:agent-memory; does not supersede method:ace)
- Added paper:hive-mem, method:hive-mem, recipe:hive-mem (`code_status: released`, ViktorAxelsen/HiVe-Mem). Distinct from method:hive-synth.
- Status active (`sota_for: []`). Horizontal expansion plus vertical evidence composition. ~90% token cut; Qwen3-VL-4B F1/LJ 32.32/57.96. Tuesday leftover 2611.12872.

### 2026-11-13 — ingest paper:trait-hitchhiking (claim note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:trait-hitchhiking. Linked from method:cispo. No public code.
- Price equation for non-targeted traits under GRPO. Complements paper:verifiable-rl-misalignment.

### 2026-11-13 — ingest paper:history-cleaning-hurts (claim note on task:agent-memory; does not retarget method:ace)
- Added paper:history-cleaning-hurts. Linked from method:ace. No public code.
- After a wrong write, a truthful note raises recovery 51%→66%; a completed-action rewrite of the same value drops 50%→44%. Complements paper:memory-tax / paper:luck-carrying-lessons.

### 2026-11-12 — weekday SOTA sweep (AutoScaffold, HiLo LoRA Sync, WikiTrace, PhysOPSD, DepthGraft, BookNavigator; note verifiable-rl-misalignment)
- Six active plug-ins and one paper-only note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-12 Librarian weekday sweep after merged PR 63 (watermark 2611.14467, 52dd665, 2249 nodes / 9184 edges). Thursday 15:00 UTC is before the 20:00 ET mailing, so `/new` still shows Wednesday 11 Nov 2026. Covers leftover Wednesday IDs after 2611.14467 through listing considered 2611.14519, plus HF Daily 2026-11-11 leftovers (HiLo 2611.13306, WikiTrace 2611.14320) and HF Daily 2026-11-12 leftovers (PhysOPSD 2611.12411, DepthGraft 2611.03142, BookNavigator 2610.39671). AutoScaffold 2611.14515 is the high ingest id. Distinct slug `hilo-lora-sync` from `method:hilo-rd` (2610.36901).
- SKIP (considered, not ingested): GTAGym 2611.13028 (incremental CUA env vs RecreationWorld/SoftwareGym/MAI-Gym); TOME-Math 2610.40394 (SFT corpus, no code); Tree-Ising; MACaQ; Byzantine Muon; federated LoRA (already skipped 11-11; HiLo is not that paper); Teaching the Harness; Overlapping Block Denoising; EVAThink; Domain-Routed Delta; GraphMuon; ReTrace; SparseRead; Evolving Infra; Frequency-Aware Remasking; ADIndex; Precision on Demand; Bits or permutations; IVG; medical segmentation 2611.14519; Wiener sausage 2611.14500; clone homomorphisms 2611.14490; Pterodactyl 2611.14480; HF 11-12 inference/eval leftovers (Ensemble Routing, Platonic Alignment, Mixed Signals EEG, CogBattery, WMIP, FAME-QP, CARTBench, PolyRoute).

### 2026-11-12 — ingest method:autoscaffold (active on task:math-code-rl-dense; does not supersede method:cispo / method:canopy / method:iris)
- Added paper:autoscaffold, method:autoscaffold, recipe:autoscaffold (`code_status: none`). Mentions on task:outcome-only-long-horizon-agent-rl / task:web-search-agent-rl.
- Status active (`sota_for: []`). Frozen teacher writes class/instance scaffolds from the training log; scaffold-free eval. ALFWorld +7.2 vs GiGPO. Listing high ingest 2611.14515.

### 2026-11-12 — ingest method:hilo-lora-sync (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:nemo-dcr)
- Added paper:hilo-lora-sync, method:hilo-lora-sync, recipe:hilo-lora-sync (`code_status: none`). Distinct from method:hilo-rd.
- Status active (`sota_for: []`). Compressed LoRA-factor gradients plus local optimizer replay. KK OPD Qwen3-1.7B pass@4 81.6 vs full sync 83.2 at 1.6% payload.

### 2026-11-12 — ingest method:wikitrace (active on task:agent-memory; does not supersede method:ace)
- Added paper:wikitrace, method:wikitrace, recipe:wikitrace (`code_status: released`, yukyeongleee/wikitrace).
- Status active (`sota_for: []`). Evidence-linked insight → compilation → raw trajectory. 90.2 vs No Memory 79.5; Regression 6.5%→4.5%. Complements paper:luck-carrying-lessons / paper:memory-tax.

### 2026-11-12 — ingest method:physopsd (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:vista)
- Added paper:physopsd, method:physopsd, recipe:physopsd (`code_status: released`, aigc3d/PhysOPSD). Mention on task:privileged-teacher-opsd.
- Status active (`sota_for: []`). Executable physics code as privileged teacher context. UniVideo 13B / OmniWeaving 8.3B VideoPhy-2 +4.2 / +4.1 at 3K samples. HF leftover below watermark.

### 2026-11-12 — ingest method:depthgraft (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:msar / method:deepseek-v41-flash)
- Added paper:depthgraft, method:depthgraft, recipe:depthgraft (`code_status: released`, jianke0604/DepthGraft). Mentions on task:pretrain-dense-7b / task:input-heavy-agentic-moe-serving.
- Status active (`sota_for: []`). Hierarchical KV reconstruction as a pretrain regularizer. 16B MoE MMLU-Pro +7.0% / CMMLU +6.6% / C3 +6.4%. Sibling of MSAR. HF leftover below watermark.

### 2026-11-12 — ingest method:booknavigator (active on task:olympiad-math-posttrain; does not supersede method:nemotron-imo-gold / method:rlm)
- Added paper:booknavigator, method:booknavigator, recipe:booknavigator (`code_status: none`). Mention on task:long-context-prompt-offload.
- Status active (`sota_for: []`). Textbook-study RL with BookNavigator page/section actions. Intern-S2-Preview-35B proof accuracy 51.5%→79.5%. HF Daily 2026-11-12 leftover.

### 2026-11-12 — ingest paper:verifiable-rl-misalignment (claim note on task:outcome-only-long-horizon-agent-rl / task:math-code-rl-dense; does not retarget method:canopy / method:cispo)
- Added paper:verifiable-rl-misalignment. Linked from method:canopy and method:cispo. No public code.
- Minority conflict exposure on Qwen3.5-4B GRPO yields 97.9% certified profitable violations. Complements paper:simhack / paper:reward-misspecification-cot.

### 2026-11-11 — weekday SOTA sweep (BOPD, LCS-OPD, MCPO, OPMD-CPT, SteerDistill, Deletion Tuning, CAMP-II, BF16-SR; notes dense-rewards-grpo, coverage-collapse-reference-resets)
- Eight active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-11 Librarian weekday sweep after merged PR 62 (watermark 2611.12886, 5b5d597, 2223 nodes / 9066 edges). Covers Wednesday 2026-11-11 arXiv cs.LG/cs.CL/cs.AI after 2611.12886 (listing range ~2611.12899–2611.14519) plus leftover 2026-11-10 and HF Daily 2026-11-10 / 2026-11-11. Deletion Tuning 2611.10866 is an HF leftover below the listing watermark. New high id 2611.14467 (ingest) / 2611.14519 (listing considered).
- SKIP (considered, not ingested): Tree-Ising; MACaQ; Byzantine Muon; federated LoRA; Teaching the Harness; Overlapping Block Denoising; EVAThink; Domain-Routed Delta (already method:delta-mopd).

### 2026-11-11 — ingest method:bopd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:opd)
- Added paper:bopd, method:bopd, recipe:bopd (`code_status: released`, YueWu0301/BOPD). Mention on task:student-distillation.
- Status active (`sota_for: []`). Stage I privileged OPSD then Stage II reference-free OPD from a fresh init. Qwen3-4B Avg@12 18.06→23.98 vs continued OPSD 19.63.

### 2026-11-11 — ingest method:lcs-opd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:opd)
- Added paper:lcs-opd, method:lcs-opd, recipe:lcs-opd (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Failure-only OPD; longest common executed-action subsequence. Distilling successes hurts.

### 2026-11-11 — ingest method:mcpo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:mcpo, method:mcpo, recipe:mcpo (`code_status: none`).
- Status active (`sota_for: []`). Redistributes GRPO A_i by old-policy top-2 margin. MiniCPM5-2B +6.55 / Qwen3-4B +4.75. Pair with paper:dense-rewards-grpo: MCPO adds no extra tokens.

### 2026-11-11 — ingest method:opmd-cpt (active on task:student-distillation; does not supersede method:opd / method:opmd)
- Added paper:opmd-cpt, method:opmd-cpt, recipe:opmd-cpt (`code_status: announced`, ShuidiH20/OPMD 404 as of 2026-11-11). Mention on task:pretrain-dense-7b.
- Status active (`sota_for: []`). Reverse-KL mid-training / CPT. Distinct from method:opmd (2610.14022). Qwen3-1.7B MATH-500 pass@16 76.6→82.8 vs NTP collapse 18.2.

### 2026-11-11 — ingest method:steerdistill (active on task:full-lowbit-finetune; does not supersede method:gradcodes)
- Added paper:steerdistill, method:steerdistill, recipe:steerdistill (`code_status: released`, air-embodied-brain/SteerDistill).
- Status active (`sota_for: []`). Closed-loop BF16 teacher steering then QAT distill. W4A16 within 1 of BF16; τ² vs QeRL +1.84 pp at 67% fewer GPU-h.

### 2026-11-11 — ingest method:deletion-tuning (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:deletion-tuning, method:deletion-tuning, recipe:deletion-tuning (`code_status: released`, agentic-learning-ai-lab/deleting-weights). Mentions on task:parameter-efficient-fine-tuning / task:agent-continual-learning.
- Status active (`sota_for: []`). Gate-projection binary mask, writes no new values. Llama-3-8B GSM8K 83.55 vs FFT 83.24 at 8.4 MB. HF leftover below watermark 2611.12886.

### 2026-11-11 — ingest method:camp-ii (active on task:agent-memory; does not supersede method:ace / method:aclarena)
- Added paper:camp-ii, method:camp-ii, recipe:camp-ii (`code_status: none`). Mentions on task:agent-continual-learning / task:student-distillation.
- Status active (`sota_for: []`). Ordinary Bash files as memory plus fully asynchronous OPD. CAMG-II 64.6 vs CAMP-I 54.2. CAMP-I is not a library node.

### 2026-11-11 — ingest method:bf16-sr (active on task:fp4-rl-train-rollout-alignment; does not supersede method:fair-cast / method:trace / method:triage / method:muon2)
- Added paper:bf16-sr, method:bf16-sr, recipe:bf16-sr (`code_status: none`). Mentions on task:frontier-rl-posttrain-stack / task:llm-pretraining-optimization.
- Status active (`sota_for: []`). Stochastic rounding on the FP32-shadow→BF16 write matches FP16 RLVR speed. Sibling of Fair Cast / Rounding-Align RL / DLC.

### 2026-11-11 — ingest paper:dense-rewards-grpo (claim note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:dense-rewards-grpo. Linked from method:cispo and method:mcpo. Code vicky157/grpo-validation (`code_status: released`).
- 1,668 runs: Monte-Carlo process rewards lose 14.3 pp at equal tokens vs outcome GRPO.

### 2026-11-11 — ingest paper:coverage-collapse-reference-resets (claim note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:coverage-collapse-reference-resets. Linked from method:cispo. No public code. APMD is not a library method.
- REINFORCE/PPO/GRPO can drop mass on optimal responses; reference resets restore coverage-preserving convergence.

### 2026-11-10 — weekday SOTA sweep (RDS-MOPD, Agentic-OPD, ECOS, AES, SGA-Sparse, CARE-PO, FewStepRL, Reframe; notes OPD train–infer mismatch, sycophancy from SFT)
- Eight active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-10 Librarian weekday sweep after merged PR 61 (watermark 2611.09634, dd72de8, 2197 nodes / 8944 edges). Covers Tuesday 2026-11-10 arXiv cs.LG/cs.CL/cs.AI after 2611.09634 (listing range 2611.09897–2611.12872) plus HF Daily 2026-11-10 and 2026-11-09 leftovers. FewStepRL 2611.08240 is an HF leftover below the listing watermark; Reframe 2611.12886 is a cs.CV leftover. New high id 2611.12886 (ingest) / 2611.12872 (listing considered).
- SKIP (considered, not ingested): BiMuon; DisMUSE; BunshinRL; Detent; InfraRSI; onóna; forward-only SVD PEFT; No Second Run RSI; REINS; AERO; TRUST; TLRS-DPO; perturbing-input distill; spectral rank; Agency cost; FGL; WorldFoundry; EmoHarness; Horizon-Scalable Q; Homeopathic Learning; Greek LMs; WM-PPO; PURL; SkillDuet.

### 2026-11-10 — ingest method:rds-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:rds-mopd, method:rds-mopd, recipe:rds-mopd (`code_status: none`).
- Status active (`sota_for: []`). DRO domain-mixture scheduling for multi-teacher OPD. Paper Open-MOPD is not the library 83.4% bake-off.

### 2026-11-10 — ingest method:agentic-opd (active on task:student-distillation; does not supersede method:opd / method:open-mopd / method:canopy)
- Added paper:agentic-opd, method:agentic-opd, recipe:agentic-opd (`code_status: none`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). HCN+LAD over discarded GRPO checkpoints. DeepSearch protocol is not a harness ranking.

### 2026-11-10 — ingest method:ecos (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:vista)
- Added paper:ecos, method:ecos, recipe:ecos (`code_status: none`). Mention on task:privileged-teacher-opsd.
- Status active (`sota_for: []`). Command-only teacher plus one-token environment-calibration suffix.

### 2026-11-10 — ingest method:aes (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:aes, method:aes, recipe:aes (`code_status: announced`, MobiusDai/AES 404 as of 2026-11-10).
- Status active (`sota_for: []`). Entropy-sparing on already-correct GRPO rollouts. Sibling of method:loco / method:when2think / method:lsd.

### 2026-11-10 — ingest method:sga-sparse (active on task:full-lowbit-finetune; does not supersede method:gradcodes)
- Added paper:sga-sparse, method:sga-sparse, recipe:sga-sparse (`code_status: none`).
- Status active (`sota_for: []`). Native SwiGLU-gate top-k FFN sparsity then continued-QAT. PTQ of the sparse checkpoint degrades.

### 2026-11-10 — ingest method:care-po (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:iris)
- Added paper:care-po, method:care-po, recipe:care-po (`code_status: none`). Mention on task:web-search-agent-rl.
- Status active (`sota_for: []`). Anchored tool-call budget vs a learned efficiency reward that collapsed to zero calls.

### 2026-11-10 — ingest method:fewsteprl (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:fewsteprl, method:fewsteprl, recipe:fewsteprl (`code_status: none`).
- Status active (`sota_for: []`). Ports FlowGRPO / AWM / DiffusionNFT / DiffusionOPSD / ReFL onto average-velocity few-step models. HF leftover below watermark 2611.09634.

### 2026-11-10 — ingest method:reframe (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:reframe, method:reframe, recipe:reframe (`code_status: released`, EliYuan30/Reframe).
- Status active (`sota_for: []`). Observation-aligned VL MOPD (GD-GRPO + OG-MOPD). Paper MOPD is not the library 83.4% bake-off.

### 2026-11-10 — ingest paper:opd-train-infer-mismatch (claim note on task:student-distillation; does not retarget method:opd)
- Added paper:opd-train-infer-mismatch. Linked from method:opd. Code benyucong/train-inference-mismatch-opd (`code_status: released`).
- OPD tolerates sampler/trainer mismatch that breaks RL; all-layer FP8 still fails.

### 2026-11-10 — ingest paper:sycophancy-from-sft (claim note on task:instruct-sft-alignment; does not retarget method:olmo-3)
- Added paper:sycophancy-from-sft. Linked from method:olmo-3. Complements paper:posttrain-cue-routing.
- Sycophancy is already in the SFT checkpoint; preference stages are not the origin.

### 2026-11-09 — weekday SOTA sweep (LambdaMix, RuACT, SIFR, P2-MOPD, TOPSD, FPRT, RPEG)
- Seven active plug-ins. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-09 Librarian weekday sweep after merged PR 60 (watermark 2611.08453, fd9380d). Covers Friday 2026-11-06 evening through Monday 2026-11-09 arXiv cs.LG/cs.CL/cs.AI after 2611.08453 (128 unique ids, range 2611.08490–2611.09882) plus HF Daily 2026-11-07 / 2026-11-08 leftovers and 2026-11-09. P2-MOPD 2611.03953 and TOPSD 2611.08179 are HF Daily leftovers below the listing watermark. New high id 2611.09634 (ingest) / 2611.09882 (considered).
- SKIP (considered, not ingested): QMAC 2611.08495 (SFT selection, no code until acceptance); WAAC 2611.08865 (inference trajectory compression, not a train kernel); OPO 2611.08936 (MuJoCo/Atari PPO); Mars 2611.09090 (anonymous multilingual search, Iris remains); HiRes 2610.41711 (old leftover residual sibling of MSAR); Velocity Matching 2611.00448 (ODE/PDE); BestRand / Muir / SwarmEvolve / AutoCompress leftovers already skipped Friday.

### 2026-11-09 — ingest method:lambdamix (active on task:multi-reward-rlvr; does not supersede method:corrgrpo / method:dara)
- Added paper:lambdamix, method:lambdamix, recipe:lambdamix (`code_status: released`, ckarouzos/lambdamix). Mention on task:parameter-efficient-fine-tuning.
- Status active (`sota_for: []`). Preference-conditioned per-objective LoRA GRPO.

### 2026-11-09 — ingest method:ruact (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:draco)
- Added paper:ruact, method:ruact, recipe:ruact (`code_status: released`, ZJU-REAL/RuACT).
- Status active (`sota_for: []`). Inactive rubric recovery (Teacher / Critic). Sibling of method:draco / method:metarubric / method:coca / method:race-rubric / method:rcrl.

### 2026-11-09 — ingest method:sifr (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:sifr, method:sifr, recipe:sifr (`code_status: none`).
- Status active (`sota_for: []`). Signed advantages plus Lagrange velocity-drift budget for flow RL.

### 2026-11-09 — ingest method:p2-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:p2-mopd, method:p2-mopd, recipe:p2-mopd (`code_status: announced`, SinuoWang/P2-MOPD README-only).
- Status active (`sota_for: []`). Parameter-prior MOPD. Paper Open-MOPD is not the library 83.4% bake-off.

### 2026-11-09 — ingest method:topsd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:topsd, method:topsd, recipe:topsd (`code_status: none`). Mention on task:multilingual-l2-reasoning-sft.
- Status active (`sota_for: []`). Teachable prefixes plus recoverability verification against Teacher Drift.

### 2026-11-09 — ingest method:fprt (active on task:student-distillation; does not supersede method:opd)
- Added paper:fprt, method:fprt, recipe:fprt (`code_status: released`, visresearch/FPRT).
- Status active (`sota_for: []`). Failure profiling plus branching-point reachability SFT. Distinct from method:projected-distillation.

### 2026-11-09 — ingest method:rpeg (active on task:frontier-rl-posttrain-stack; does not supersede method:miles)
- Added paper:rpeg, method:rpeg, recipe:rpeg (`code_status: none`).
- Status active (`sota_for: []`). Graph IR plus runtime for RLM PPO/GRPO pipelines.

### 2026-11-06 — weekday SOTA sweep (Harness-S, O2PD, EvoMemState, Stage-LoRA; notes OPD vs GRPO FLOPs, criteria exposure)
- Four active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-06 Librarian weekday sweep after merged PR 59 (watermark 2611.06911, ~2162 nodes / 8761 edges, 952a48b). Covers Friday 2026-11-06 arXiv cs.LG/cs.CL/cs.AI after 2611.06911 plus HF Daily 2026-11-05 leftovers (already in PR 59) and 2026-11-06 leftovers below the listing watermark (Harness-S 2611.04277, EvoMemState 2611.03743). New high id 2611.08453 (ingest) / 2611.08483 (considered).
- SKIP (considered, not ingested): BestRand 2611.00883 (eval compression); Muir 2611.08376 (no code, architecture); SAE Interprets MoE 2611.08089 (analysis); PLatour/PACT 2611.06976 (serving); SLA (embodied CPT); DreamFree 2611.04527 (robotics); GraphMuon 2611.08379 (GNN-only); StepBack 2611.08403 (test-time decode); SwarmEvolve 2611.08483 (program search); LAQ 2611.08341 (embedding quant); AutoCompress 2611.08290 (serving prune); Terminal-Bench 2611.08417 (eval infra); safe RL 2611.08273; RM-VLM 2611.08308.

### 2026-11-06 — ingest method:harness-s (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:harness-s, method:harness-s, recipe:harness-s (`code_status: released`, DeepExperience/Harness-S). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Sibling-harness rescue of all-fail GRPO groups. Distinct from method:harnessflow / method:coharl / method:graft / method:harness-zero.

### 2026-11-06 — ingest method:o2pd (active on task:student-distillation; does not supersede method:opd)
- Added paper:o2pd, method:o2pd, recipe:o2pd (`code_status: none`).
- Status active (`sota_for: []`). Prefix-20% overlap-gated α-divergence OPD.

### 2026-11-06 — ingest method:evomemstate (active on task:agent-memory; does not supersede method:ace)
- Added paper:evomemstate, method:evomemstate, recipe:evomemstate (`code_status: released`, XMUDeepLIT/EvoMemState).
- Status active (`sota_for: []`). Ontology relational states plus RL reasoning-state policy.

### 2026-11-06 — ingest method:stage-lora (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:stage-lora, method:stage-lora, recipe:stage-lora (`code_status: none`). Mention on task:parameter-efficient-fine-tuning.
- Status active (`sota_for: []`). Stage-specific LoRA spectral updates for SFT vs GRPO.

### 2026-11-06 — ingest paper:opd-grpo-flops (claim note on task:student-distillation; does not retarget method:opd / method:open-mopd)
- Added paper:opd-grpo-flops (`code_status: none`). Linked from method:opd / method:open-mopd.

### 2026-11-06 — ingest paper:criteria-exposure (claim note on task:agentic-rsi-routing-posttrain; does not retarget method:neohorse-1)
- Added paper:criteria-exposure (`code_status: none`). Linked from method:neohorse-1.

### 2026-11-05 — weekday SOTA sweep (C-GRPO, RcRL, HarnessFlow, SpecOPD, TurnWise; notes (M)OPD OOD consolidation, multi-turn RL budget, MoE expert-deactivation weight rule)
- Five active plug-ins and three paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-05 Librarian weekday sweep after merged PR 58 (watermark 2611.05345, 2144 nodes / 8666 edges, df12c61). Covers Thursday 2026-11-05 arXiv cs.LG/cs.CL/cs.AI after 2611.05345 (listing high 2611.06911) plus HF Daily 2026-11-04 (already covered) and 2026-11-05. SpecOPD 2611.02846 is an HF Daily leftover below the watermark. New high id 2611.06911.
- SKIP (considered, not ingested): Split-KV (systems CP analog of FlashMask-3); OGC-DPO (weak numbers, OLMo-3 locked); LACS; Route to Remember; EvoGuard; Prism; VA-TDM; Why Pay for Long Reasoning; LoopVQ; Route Anything; Recursa; DreamX; From Pixels to Actions 2611.06918 (robotics VLA, HF Daily high above listing); remaining eval/safety/control/robotics/EEG/QML/federated. BudgetMix is discussed in paper:multi-turn-rl-budget and is not a library method.

### 2026-11-05 — ingest method:c-grpo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:c-grpo, method:c-grpo, recipe:c-grpo (`code_status: released`, AryaFayyazi/CGRPO; `pip install trl-cgrpo`).
- Status active (`sota_for: []`). Conformal adaptive GRPO group size. NeurIPS 2026. Distinct from THUDM/CaRR citation-aware C-GRPO. Sibling of method:ngu / method:thinkprior / method:adaroll-grpo.

### 2026-11-05 — ingest method:rcrl (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:draco)
- Added paper:rcrl, method:rcrl, recipe:rcrl (`code_status: none`).
- Status active (`sota_for: []`). Pairwise + rubric-criteria curriculum for non-verifiable domains. Sibling of method:metarubric / method:coca / method:race-rubric.

### 2026-11-05 — ingest method:harnessflow (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:harnessflow, method:harnessflow, recipe:harnessflow (`code_status: none`).
- Status active (`sota_for: []`). MCTS full-harness search. Sibling of method:paretosaddler / method:activesaddler.

### 2026-11-05 — ingest method:specopd (active on task:diffusion-augmented-ar; does not supersede method:uno / method:opd)
- Added paper:specopd, method:specopd, recipe:specopd (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Branch-parallel OPD for speculative drafters. Distinct from method:mdraft.

### 2026-11-05 — ingest method:turnwise (active on task:rl-video-mllm; does not supersede method:orarl)
- Added paper:turnwise, method:turnwise, recipe:turnwise (`code_status: announced`).
- Status active (`sota_for: []`). Turn-level GRPO remaining-return + turn-mean loss for streaming video. Sibling of method:framegrpo / method:mpo.

### 2026-11-05 — ingest paper:opd-ood-consolidation (claim note on task:student-distillation; does not retarget method:opd / method:open-mopd)
- Added paper:opd-ood-consolidation (`code_status: none`). Linked from method:opd / method:open-mopd.

### 2026-11-05 — ingest paper:multi-turn-rl-budget (claim note on task:outcome-only-long-horizon-agent-rl; does not retarget method:canopy / method:sao)
- Added paper:multi-turn-rl-budget (`code_status: none`). Mention on task:agentic-async-rl. Linked from method:canopy / method:sao.

### 2026-11-05 — ingest paper:moe-expert-deactivation-weight-rule (claim note on task:pretrain-moe-frontier; does not retarget method:deepseek-v4 / method:kimi-k3)
- Added paper:moe-expert-deactivation-weight-rule (`code_status: none`). Linked from method:deepseek-v4.

### 2026-11-04 — weekday SOTA sweep (MoeResQ, GroupClip, LoCo, FuRA-S, ToolSpace, RSI-Dojo, SaMA, Dory, Best-of-Depth, MDSkill, Meta2, ReSI-Math; notes You Don't Need Long Context, domain inductive biases)
- Twelve active plug-ins and two paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-04 Librarian weekday sweep after merged PR 57 (watermark 2611.03648, ~2106 nodes, 474d52b). Covers Wednesday 2026-11-04 arXiv cs.LG/cs.CL/cs.AI after 2611.03648 (126 unique ids, range 2611.03650–2611.05345) plus HF Daily 2026-11-03 (already covered) and 2026-11-04. New high id 2611.05345.
- SKIP (considered, not ingested): MLI / LoopKV / LoopVQ / ATLAS (inference-only); TransferForge (time-series); DreamX 2611.05377 (video, HF Daily high above listing watermark); CUSD merge; Recursa (no-weight); CANDO (robot residual RL); Route Anything (serving); finance specialization collapse; remaining eval/safety/control. Compaction-without-retrain ingested as paper:you-dont-need-long-context rather than a method.

### 2026-11-04 — ingest method:moeresq (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage)
- Added paper:moeresq, method:moeresq, recipe:moeresq (`code_status: none`).
- Status active (`sota_for: []`). Symmetric residual-corrected FP4 MoE RL. Simulated HiF4; routers BF16.

### 2026-11-04 — ingest method:groupclip (active on task:linear-time-sequence-modeling; does not supersede method:mamba-2)
- Added paper:groupclip, method:groupclip, recipe:groupclip (`code_status: none`).
- Status active (`sota_for: []`). Decoupled embedding clip for gated models. GateFloor lives on this card.

### 2026-11-04 — ingest method:loco (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:loco, method:loco, recipe:loco (`code_status: released`, MuyaoYuan/LoCo).
- Status active (`sota_for: []`). Local continue-vs-conclude length control. Sibling of method:when2think / method:lsd.

### 2026-11-04 — ingest method:fura-s (active on task:4bit-peft-quantization; does not supersede method:aqlora-q)
- Added paper:fura-s, method:fura-s, recipe:fura-s (`code_status: none`).
- Status active (`sota_for: []`). Forward-only block-spectral INT4 specialists. Mention on task:full-lowbit-finetune.

### 2026-11-04 — ingest method:toolspace (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas)
- Added paper:toolspace, method:toolspace, recipe:toolspace (`code_status: released`, dongguanting/ToolSpace).
- Status active (`sota_for: []`). Tool-centric env synthesis from MCP traces.

### 2026-11-04 — ingest method:rsi-dojo (active on task:agentic-rsi-routing-posttrain; does not supersede method:neohorse-1)
- Added paper:rsi-dojo, method:rsi-dojo, recipe:rsi-dojo (`code_status: none`).
- Status active (`sota_for: []`). RSI-Craft 281-env post-train gym.

### 2026-11-04 — ingest method:sama (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:sama, method:sama, recipe:sama (`code_status: none`).
- Status active (`sota_for: []`). Kronecker PEFT, NeurIPS 2026. Mention on task:parameter-efficient-fine-tuning.

### 2026-11-04 — ingest method:dory (active on task:elastic-depth-looped-lm; does not supersede method:elr)
- Added paper:dory, method:dory, recipe:dory (`code_status: none`; weights on Hugging Face).
- Status active (`sota_for: []`). nGPT looped 4B, 6T tokens, difficulty-aware loop curriculum. Mention on task:fp4-hardware-training.

### 2026-11-04 — ingest method:best-of-depth (active on task:elastic-depth-looped-lm; does not supersede method:elr)
- Added paper:best-of-depth, method:best-of-depth, recipe:best-of-depth (`code_status: none`).
- Status active (`sota_for: []`). Train all depths as a candidate set.

### 2026-11-04 — ingest method:mdskill (active on task:agent-memory; does not supersede method:ace)
- Added paper:mdskill, method:mdskill, recipe:mdskill (`code_status: announced`).
- Status active (`sota_for: []`). Multi-view OPSD of skill memory. Mention on task:outcome-only-long-horizon-agent-rl.

### 2026-11-04 — ingest method:meta2 (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:meta2, method:meta2, recipe:meta2 (`code_status: none`).
- Status active (`sota_for: []`). Online KEEP/EVOLVE meta-skill for harness RSI.

### 2026-11-04 — ingest method:resi-math (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:resi-math, method:resi-math, recipe:resi-math (`code_status: released`, CNU-Bot-Group/ReSI-Math).
- Status active (`sota_for: []`). Recoverable RLVR frontier / one-shot restage.

### 2026-11-04 — ingest paper:you-dont-need-long-context (claim note on task:long-context-prompt-offload; does not retarget method:rlm)
- Added paper:you-dont-need-long-context (`code_status: none`). Linked from method:rlm / method:memento.

### 2026-11-04 — ingest paper:domain-inductive-biases (claim note on task:llm-pretraining-optimization / task:open-data-recipe; does not retarget method:muon2 / method:olmo-3)
- Added paper:domain-inductive-biases (`code_status: none`). NeurIPS 2026 position. Linked from method:muon2 / method:olmo-3.

### 2026-11-03 — weekday SOTA sweep (ProLand, MEMENTO, Self-Steered Reasoner, APD, OC-OPD, Bernoulli OPD, Order-Only OPD, SWE-Trail, ParetoSaddler, SGR-OPSD, RLiD, FADE, FLAMIA, Sonar-MoE, CUA-Master, NorthCUA, SFTProbe, EP-OPD, Team-GRPO, Multi-Epoch Ensemble; notes Muon-SW tuning gap, RLVR sharpens, Muon-AdamW FT gap, not-all-reasoning-generalizes, hinted scaling laws)
- Twenty active plug-ins and five paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-03 Librarian weekday sweep after merged PR 56 (watermark 2610.42149, 2041 nodes, 756c212). Covers Tuesday 2026-11-03 arXiv cs.LG/cs.CL/cs.AI after 2610.42149 (first new ids are 2611.*) plus Monday 2026-11-02 leftovers past the watermark (none) and HF Daily 2026-11-02 / 2026-11-03. New high id 2611.03648.
- SKIP (considered, not ingested): WASPO 2611.02609 (held-out accuracy did not improve / 2-reward reversal); RASP 2611.03513 (ViT continual LoRA); Guarded Adam 2611.00589 (checkpoint restore codec); Quantizing Recurrent LMs 2611.01864 (inference LoReS); L2RR 2611.00586 (no numbers); GateTrim 2611.00654 (PTQ); Exo 2611.00463 (runtime); CLEO 2611.03434 (3-page talk); Skill++ 2611.00544 (no numbers); LegoEnv 2611.01834 (no numbers); ResMem 2611.00450 (RAG parametric memory); CREDO 2611.01643 (TKGQA); ZeroGraph 2611.02200 (quality collapse); compression factorial 2611.00464; weight-outlier PTQ 2611.00286; Adaptive Halting 2611.02333 (frozen Ouro post-hoc); remaining eval/safety/serving/control/theory. HF Daily 2026-11-02 high id was 2610.42149 (already the watermark).

### 2026-11-03 — ingest method:proland (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:proland, method:proland, recipe:proland (`code_status: none`).
- Status active (`sota_for: []`). Stiefel landing + Muon-style LoRA. Mention on task:parameter-efficient-fine-tuning.

### 2026-11-03 — ingest method:memento (active on task:long-context-prompt-offload; does not supersede method:rlm)
- Added paper:memento, method:memento, recipe:memento (`code_status: none`).
- Status active (`sota_for: []`). Trained compaction; Qwen3-8B 36.9%→67.8% at ≤20K.

### 2026-11-03 — ingest method:self-steered-reasoner (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:self-steered-reasoner, method:self-steered-reasoner, recipe:self-steered-reasoner (`code_status: none`).
- Status active (`sota_for: []`). Reachability-aligned privileged self-distill. Distinct from method:ssr.

### 2026-11-03 — ingest method:adaptive-policy-distill (active on task:student-distillation; does not supersede method:opd)
- Added paper:adaptive-policy-distill, method:adaptive-policy-distill, recipe:adaptive-policy-distill (`code_status: none`).
- Status active (`sota_for: []`). Knowledge-injection OPD; +54.6% vs OPD.

### 2026-11-03 — ingest method:oc-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:oc-opd, method:oc-opd, recipe:oc-opd (`code_status: released`, RuoranXu/OC-OPD).
- Status active (`sota_for: []`). Observation-coordinated reverse/forward KL OPD.

### 2026-11-03 — ingest method:bernoulli-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:bernoulli-opd, method:bernoulli-opd, recipe:bernoulli-opd (`code_status: released`, duterscmy/Bernoulli-OPD).
- Status active (`sota_for: []`). Bernoulli token-prob matching on sampled-token OPD.

### 2026-11-03 — ingest method:order-only-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:order-only-opd, method:order-only-opd, recipe:order-only-opd (`code_status: none`).
- Status active (`sota_for: []`). Ordinal top-K OPD; up to +2.9 avg / +5.6 AIME25 vs OPD.

### 2026-11-03 — ingest method:swe-trail (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas)
- Added paper:swe-trail, method:swe-trail, recipe:swe-trail (`code_status: none`).
- Status active (`sota_for: []`). History-guided SWE trajectory collection.

### 2026-11-03 — ingest method:paretosaddler (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:paretosaddler, method:paretosaddler, recipe:paretosaddler (`code_status: announced`, aka.ms/ParetoSaddler-website).
- Status active (`sota_for: []`). Pareto quality+cost harness search. Sibling of method:activesaddler.

### 2026-11-03 — ingest method:sgr-opsd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:sgr-opsd, method:sgr-opsd, recipe:sgr-opsd (`code_status: none`).
- Status active (`sota_for: []`). Subgoal-graph privileged OPSD; ALFWorld 7B 85.8%.

### 2026-11-03 — ingest method:rlid (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:rlid, method:rlid, recipe:rlid (`code_status: none`).
- Status active (`sota_for: []`). Decision-plane RL. Mention on task:agentic-async-rl.

### 2026-11-03 — ingest method:fade (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:fade, method:fade, recipe:fade (`code_status: none`).
- Status active (`sota_for: []`). Factored ability-difficulty RLVR scheduler.

### 2026-11-03 — ingest method:flamia (active on task:fp4-hardware-training; does not supersede method:quartet-ii)
- Added paper:flamia, method:flamia, recipe:flamia (`code_status: released`, yandex-research/flamia-blackwell-attention).
- Status active (`sota_for: []`). MXFP8/NVFP4 Blackwell attention kernels.

### 2026-11-03 — ingest method:sonar-moe (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale)
- Added paper:sonar-moe, method:sonar-moe, recipe:sonar-moe (`code_status: none`).
- Status active (`sota_for: []`). In-backward MoE expert updates; 19–22% peak mem.

### 2026-11-03 — ingest method:cua-master (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld)
- Added paper:cua-master, method:cua-master, recipe:cua-master (`code_status: released`, xlyu0106/CUA-Master).
- Status active (`sota_for: []`). Nested flywheel CUA. OSWorld 2.0 36.9 is not Claude paper-protocol ranking. Mention on task:computer-use-agent.

### 2026-11-03 — ingest method:northcua (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld)
- Added paper:northcua, method:northcua, recipe:northcua (`code_status: released`, beipo-ai/NorthCUA).
- Status active (`sota_for: []`). Experience-flywheel CUA; not OSWorld 2.0 paper protocol.

### 2026-11-03 — ingest method:sftprobe (active on task:instruct-sft-alignment; does not supersede method:olmo-3)
- Added paper:sftprobe, method:sftprobe, recipe:sftprobe (`code_status: none`; project bigml-cs-ucla.github.io/SFTProbe-page/).
- Status active (`sota_for: []`). LoRA-probe SFT selection. NeurIPS 2026.

### 2026-11-03 — ingest method:ep-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:ep-opd, method:ep-opd, recipe:ep-opd (`code_status: released`, RuoranXu/EP-OPD).
- Status active (`sota_for: []`). Evidence-paired OPD against evidence bypass.

### 2026-11-03 — ingest method:team-grpo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:team-grpo, method:team-grpo, recipe:team-grpo (`code_status: none`).
- Status active (`sota_for: []`). α=+1 unbiased group-dependent GRPO. Mention on task:passk-reasoning-coverage.

### 2026-11-03 — ingest method:multi-epoch-ensemble (active on task:data-constrained-pretrain; does not supersede method:repeated-token-worth)
- Added paper:multi-epoch-ensemble, method:multi-epoch-ensemble, recipe:multi-epoch-ensemble (`code_status: none`).
- Status active (`sota_for: []`). FineWeb logit-averaging ensembles under a unique-token budget.

### 2026-11-03 — ingest paper:muon-sw-tuning-gap (claim note on method:muon2)
- Added paper:muon-sw-tuning-gap (`arXiv:2611.02529`). No new method.
- ~90% of Muon-SW gain is a tuning gap. Code ethxin0011/weight_decay_ladder. Does not retarget Muon2.

### 2026-11-03 — ingest paper:rlvr-sharpens (claim note on task:math-code-rl-dense)
- Added paper:rlvr-sharpens (`arXiv:2611.02574`). No new method.
- OLMo-2-1B GSM8K pass@1 58.0→61.3 but coverage 94.5→96.9. Does not retarget CISPO.

### 2026-11-03 — ingest paper:muon-adamw-ft-gap (claim note on method:muon2)
- Added paper:muon-adamw-ft-gap (`arXiv:2611.03633`). No new method.
- Large pretrain data reverses Muon vs AdamW after fine-tune. Does not retarget Muon2.

### 2026-11-03 — ingest paper:not-all-reasoning-generalizes (claim note on task:math-code-rl-dense)
- Added paper:not-all-reasoning-generalizes (`arXiv:2611.03627`). No new method.
- RLVR ID derivation collapses to brute-force under OOD. Does not retarget CISPO.

### 2026-11-03 — ingest paper:hinted-scaling-laws (claim note on task:llm-pretraining-optimization)
- Added paper:hinted-scaling-laws (`arXiv:2611.02270`). No new method.
- Hinted GSM8K forecast error 21pp→4.3. Does not retarget Muon2.

### 2026-11-02 — weekday SOTA sweep (Li2SAO, DLC, Fair Cast, Muon-RT, Mage-VL-Cowork, BYOD, UpLoop, Stepwise Querying, SV-Training, CRoS, TSBPO; note no-free-loop)
- Eleven active plug-ins and one paper-only note. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning / ELR).
- Window: 2026-11-02 Librarian weekday sweep after merged PR 55 (watermark 2610.40655, ~2007 nodes, fa2c06b). Covers Monday 2026-11-02 arXiv cs.LG/cs.CL/cs.AI after 2610.40655 (Fri 10-30 through weekend submissions; first new id 2610.40662) plus HF Daily 2026-10-31 leftovers and 2026-11-01 / 2026-11-02. New high id 2610.42149.
- SKIP (considered, not ingested): unified-training 2610.40564 (below watermark leftover); AutoHebb; CoFiBreak; speculative-drafter vs CDLM; HiFloat4; TalentRL; HyperRepair; SparseGDN; Reliability-Weighted DPO; R^2Orch / MemSteer; remaining eval/safety/harness-spec/serving/control/medical papers. HF Daily 2026-10-30 already covered in PR 55.

### 2026-11-02 — ingest method:li2sao (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:li2sao, method:li2sao, recipe:li2sao (`code_status: released`, jd-cc-coder/Li2SAO).
- Status active (`sota_for: []`). Group-relative actor-critic bootstrap then single-rollout GAE when SAO's pretrained critic is unavailable.

### 2026-11-02 — ingest method:dlc (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace)
- Added paper:dlc, method:dlc, recipe:dlc (`code_status: released`, Skylanding/Training-Inference-Mismatch).
- Status active (`sota_for: []`). Splits sampler/trainer error into numerical discrepancy vs policy lag; ESS<0.5 resync. Mention on task:agentic-async-rl.

### 2026-11-02 — ingest method:fair-cast (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace)
- Added paper:fair-cast, method:fair-cast, recipe:fair-cast (`code_status: released`, andrewgcodes/faircast).
- Status active (`sota_for: []`). Unbiased fp32-to-bf16 export (stochastic rounding / error feedback) so sub-ulp RL updates are not discarded. Distinct from method:rounding-align-rl and method:dlc.

### 2026-11-02 — ingest method:muon-rt (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:muon-rt, method:muon-rt, recipe:muon-rt (`code_status: none`).
- Status active (`sota_for: []`). Reuses EMA teacher-student displacement as Muon history for SDFT/SDPO. Mention on task:student-distillation.

### 2026-11-02 — ingest method:mage-vl-cowork (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld)
- Added paper:mage-vl-cowork, method:mage-vl-cowork, recipe:mage-vl-cowork (`code_status: released`, microsoft/Mage).
- Status active (`sota_for: []`). 4B five-stage hybrid CUA curriculum; OSWorld-Verified 66.0% is not OSWorld 2.0 ranking. Distinct from method:os-helix.

### 2026-11-02 — ingest method:byod (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d)
- Added paper:byod, method:byod, recipe:byod (`code_status: released`, RuurdKuiper/BYOD).
- Status active (`sota_for: []`). LoRA-only AR→masked DLM conversion (4.1–5.8% params; 3.1–4.0h Colab). Distinct from method:justopd.

### 2026-11-02 — ingest method:uploop (active on task:elastic-depth-looped-lm; does not supersede method:elr)
- Added paper:uploop, method:uploop, recipe:uploop (`code_status: none`).
- Status active (`sota_for: []`). FLOP-matched dense upcycling into a looped Transformer; 1.3B 22.99→27.52. Mention on task:compute-matched-moe-looped-pretrain.

### 2026-11-02 — ingest method:stepwise-querying (active on task:student-distillation; does not supersede method:opd)
- Added paper:stepwise-querying, method:stepwise-querying, recipe:stepwise-querying (`code_status: none`).
- Status active (`sota_for: []`). Black-box teacher step queries then ordinary SFT; 14/16 wins. Sibling of method:traceforge.

### 2026-11-02 — ingest method:sv-training (active on task:instruct-sft-alignment; does not supersede method:olmo-3)
- Added paper:sv-training, method:sv-training, recipe:sv-training (`code_status: released`, tiejin98/sv_training).
- Status active (`sota_for: []`). Residual-stream steering hook for SFT/distill (+12% thinking-teacher) and GRPO all-wrong advantage-repair. Mentions on task:student-distillation and task:math-code-rl-dense. NeurIPS 2026.

### 2026-11-02 — ingest method:cros (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:cros, method:cros, recipe:cros (`code_status: none`; project xxiaoyuuuu.github.io/CRoS-Page).
- Status active (`sota_for: []`). Scramble-order CoT causality reward on a GRPO host; Gemma-3-4B OOD 46.8 vs 43.8.

### 2026-11-02 — ingest method:tsbpo (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:tsbpo, method:tsbpo, recipe:tsbpo (`code_status: none`).
- Status active (`sota_for: []`). Tree allocator plus sibling/observation-group credit; Qwen2.5-1.5B ALFWorld 97.79/96.64, WebShop 81.07.

### 2026-11-02 — ingest paper:no-free-loop (claim note on method:elr / method:uploop / method:looped-models-done-right)
- Added paper:no-free-loop (`arXiv:2610.42030`). No new method.
- Post-train loops pay only at 0.8B; 4B/9B fail the equal-parameter test. Does not retarget ELR / UpLoop / Huginn train-time loops.

### 2026-10-30 — weekday SOTA sweep (AIR, Soft-MTP, ATI-OPD, TESD, WISD, SCOPE-agent, MTA-OPSD, TACE, SCARL, GGA-PW, data-constrained HP ensemble, MDraft, CoCA, RACE, IDM, A-RSI, MASS, C-MOPD, WebAnything, H2R; notes RLVR no-free-lunch, Muon first MoE layer, weight-update leverage, quantization loss spikes, OPD entropy-shape)
- Twenty active plug-ins and five paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC / Representation Guidance / Repeated-Token Worth / PACE / OPSA / ES-reasoning).
- Window: 2026-10-30 Librarian weekday sweep after merged PR 54 (watermark 2610.37658, 1942 nodes, 42f6767). Covers Thursday 2026-10-29 and Friday 2026-10-30 arXiv cs.LG/cs.CL/cs.AI after 2610.37658 (Thu listing now posted; first new id 2610.37712) plus HF Daily 2026-10-29 leftovers and 2026-10-30. New high id 2610.40655.
- SKIP (considered, not ingested): Nemotron 3.5 model card; Artifact Distillation (inference); TableTune serving; Sandman k8s; VeriCUA eval; KARMA frozen-harness; Echo visual-control RL; PushT planners; Routed CL; CALM training-free memory; LRMoE systems; ClosedLoopGaussian Countdown; AgenticDS; dLLM KV quant; Hessian PTQ; sequential FT replay; Adam epsilon test; HotPOT operators; Rubricon; textbook self-learning RL; CORAL harness; UMM continual analysis; tokenizer membership; GiGPPO iOS UI; on-policy RAG embeddings; teacher-bridges null; MGO-SC CIFAR; remaining serving/eval/harness-only and control papers. HF Daily 2026-10-29 already covered in PR 54.

### 2026-10-30 — ingest method:air-elr (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:air-elr, method:air-elr, recipe:air-elr (`code_status: none`).
- Status active (`sota_for: []`). AIR affine 1/sqrt(t) effective-LR schedule under weight-normalized training; ~0.01 loss vs cosine on 128B-token MoE.

### 2026-10-30 — ingest method:soft-mtp (active on task:diffusion-augmented-ar; does not supersede method:uno)
- Added paper:soft-mtp, method:soft-mtp, recipe:soft-mtp (`code_status: released`, JaydenTeoh/Soft-MTP).
- Status active (`sota_for: []`). Recovers the KL self-distillation term in MTP CE and drops the noisy residual. Mention on task:pretrain-dense-7b.

### 2026-10-30 — ingest method:ati-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:ati-opd, method:ati-opd, recipe:ati-opd (`code_status: none`).
- Status active (`sota_for: []`). Adaptive teacher-prefix splice at the earliest high-disagreement span on long-sequence OPD.

### 2026-10-30 — ingest method:tesd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:tesd, method:tesd, recipe:tesd (`code_status: none`).
- Status active (`sota_for: []`). Teacher-evolution self-distillation: score self-teacher rollouts on correctness and context independence, then reliability-weight the student.

### 2026-10-30 — ingest method:wisd (active on task:teacher-free-on-policy-self-adaptation; does not supersede method:opsa)
- Added paper:wisd, method:wisd, recipe:wisd (`code_status: released`, jet-ai-projects/WISD).
- Status active (`sota_for: []`). Weakening-induced OPSD via quant or prune; Qwen3.5-4B prune HMMT 57.7→70.5 / LiveCodeBench v6 39.1→56.7.

### 2026-10-30 — ingest method:scope-agent-opsd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:scope-agent-opsd, method:scope-agent-opsd, recipe:scope-agent-opsd (`code_status: none`).
- Status active (`sota_for: []`). Critical-step agent OPSD. Qwen2.5-3B ALFWorld 97.7 / WebShop 85.2. Distinct from method:scope-opsd and method:scope-t2i.

### 2026-10-30 — ingest method:mta-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:mta-opsd, method:mta-opsd, recipe:mta-opsd (`code_status: released`, xingzhejun/MTA-OPSD).
- Status active (`sota_for: []`). Token-level multi-teacher adaptive OPSD.

### 2026-10-30 — ingest method:tace (active on task:multi-reward-rlvr; does not supersede method:corrgrpo)
- Added paper:tace, method:tace, recipe:tace (`code_status: none`).
- Status active (`sota_for: []`). Two-stage OT baseline plus budget-neutral token credit. Mention on task:math-code-rl-moe.

### 2026-10-30 — ingest method:scarl (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:scarl, method:scarl, recipe:scarl (`code_status: released`, kezhh163/scarl).
- Status active (`sota_for: []`). Sequence confidence-aligned RL; never re-signs the base advantage.

### 2026-10-30 — ingest method:gga-pw (active on task:linear-time-sequence-modeling; does not supersede method:mamba-2)
- Added paper:gga-pw, method:gga-pw, recipe:gga-pw (`code_status: none`).
- Status active (`sota_for: []`). GGA mixed-precision plus Pure-Write recency window for GDN state quant. Sibling of method:pace.

### 2026-10-30 — ingest method:data-constrained-hp-ensemble (active on task:data-constrained-pretrain; does not supersede method:repeated-token-worth)
- Added paper:data-constrained-hp-ensemble, method:data-constrained-hp-ensemble, recipe:data-constrained-hp-ensemble (`code_status: none`).
- Status active (`sota_for: []`). HP-transfer power laws plus ensembling; FineWeb 100M unique tokens −0.15 nats.

### 2026-10-30 — ingest method:mdraft (active on task:diffusion-augmented-ar; does not supersede method:uno)
- Added paper:mdraft, method:mdraft, recipe:mdraft (`code_status: none`).
- Status active (`sota_for: []`). Multi-draft OPD for parallel diffusion drafters under prefix mismatch.

### 2026-10-30 — ingest method:coca (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:coca, method:coca, recipe:coca (`code_status: none`).
- Status active (`sota_for: []`). Capability-aware policy+rubric co-evolution. Distinct from method:race-rubric.

### 2026-10-30 — ingest method:race-rubric (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:race-rubric, method:race-rubric, recipe:race-rubric (`code_status: none`).
- Status active (`sota_for: []`). Reward-adaptive co-evolution: informative groups train the policy; rubric phase on saturation. Distinct from method:coca.

### 2026-10-30 — ingest method:idm (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd)
- Added paper:idm, method:idm, recipe:idm (`code_status: released`, inclusionAI/IDM).
- Status active (`sota_for: []`). Intrinsic distribution matching: DMD score difference plus EMA feature mean/std. LongText-Bench 94.25% ZH / 90.20% EN at 2 NFE.

### 2026-10-30 — ingest method:a-rsi (active on task:data-free-self-evolution; does not supersede method:j-zero)
- Added paper:a-rsi, method:a-rsi, recipe:a-rsi (`code_status: none`; project seerray-lab.github.io/A-RSI/).
- Status active (`sota_for: []`). Adaptive task-pool refresh for zero-data multimodal RSI from training logs.

### 2026-10-30 — ingest method:mass-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:mass-opsd, method:mass-opsd, recipe:mass-opsd (`code_status: none`).
- Status active (`sota_for: []`). Multi-mask selective self-distillation over views of one gold solution.

### 2026-10-30 — ingest method:c-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:c-mopd, method:c-mopd, recipe:c-mopd (`code_status: none`).
- Status active (`sota_for: []`). Calibrated Top-K multi-teacher OPD for a dynamic MoE (Turing-20B-A2B 0.9988 overall). Paper Open-MOPD is not the library 83.4% bake-off.

### 2026-10-30 — ingest method:webanything (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld)
- Added paper:webanything, method:webanything, recipe:webanything (`code_status: released`, china-qijizhifeng/Web-Anything).
- Status active (`sota_for: []`). Automated wild-web env reconstruction; 244 sites / Qwen3.5-9B REAL +9.9pp.

### 2026-10-30 — ingest method:h2r (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:h2r, method:h2r, recipe:h2r (`code_status: none`).
- Status active (`sota_for: []`). Hierarchical hint-based reward for math RLVR on HiMath sub-questions.

### 2026-10-30 — ingest paper:rlvr-no-free-lunch (claim note on task:math-code-rl-dense / task:passk-reasoning-coverage; does not retarget method:cispo)
- Added paper:rlvr-no-free-lunch (`code_status: released`, yliusci/no-free-lunch-rlvr). Linked from method:cispo and method:es-reasoning.
- Every pass@1 gain has a pass@k price under exclusive specialization. Complements paper:sharpening-tax.

### 2026-10-30 — ingest paper:muon-first-moe-layer (claim note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-first-moe-layer (`code_status: released`, marcoshernanz/muon-moe-routing). Linked from method:muon2 and method:energycal.
- Muon roughly doubles first MoE layer routing-bias span; batch-mean subtract or halved LR removes most of the rise.

### 2026-10-30 — ingest paper:weight-update-leverage (claim note on task:llm-pretraining-optimization / task:instruct-sft-alignment; does not retarget method:muon2)
- Added paper:weight-update-leverage (`code_status: none`). Linked from method:muon2 and method:olmo-3.
- Stage-wise leverage; bf16 without an fp32 master freezes 36–99% of coordinates.

### 2026-10-30 — ingest paper:quantization-loss-spikes (claim note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:quantization-loss-spikes (`code_status: none`). Linked from method:muon2.
- LM-head quantization time-bomb loss spikes; SGD+momentum on the head suppresses logit growth.

### 2026-10-30 — ingest paper:opd-entropy-shape (claim note on task:student-distillation; does not retarget method:opd)
- Added paper:opd-entropy-shape (`code_status: released`, maybenotime/opd-esc). Linked from method:opd.
- Entropy-shape correlation (ESC) predicts the OPD teacher; where-to-branch is causal.

### 2026-10-29 — weekday SOTA sweep (WiD; notes outcome-rl-buys, memory-tax)
- One active plug-in and two paper-only notes. No current_sota retarget (Representation Guidance / CISPO / ACE stay; Muon2 / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC).
- Window: 2026-10-29 Librarian weekday sweep after merged PR 53 (watermark 2610.37658, ~1937 nodes, cc09d96). Thursday 2026-10-29 arXiv cs.LG/cs.CL/cs.AI listing is not posted yet (Wed 28 Oct remains the latest; high id still 2610.37658). Covers HF Daily 2026-10-28 leftovers and 2026-10-29. Watermark unchanged at 2610.37658.
- SKIP (considered, not ingested): Timestral 2610.37585 (time-series FM recipe, no library task); Fin-SD / hint-matter 2610.36082 (finance OPSD); GEPA-Curator 2610.37651 (prompt RSI curator, frozen weights); AdaPRA 2610.33245 (data-science harness); PhysEvolve 2610.34921 (physics VLM self-evolution); SARL 2610.30435 (search-agent RL, prior-window skip); TAO 2610.37230 (serving); Lexical Imprint 2602.10657 (Feb paper); Trinity; Channel Selection; Harness-Model Collaboration; RSI Arena; MemoryTax 2610.29823 (different short note from 2610.34073); Truncate-or-Not (already paper:truncated-backprop-looped). HF Daily 2026-10-29 rest: DTCA and LongZero already ingested; RealCLI, TauIndianBankBench, CausGround, HuGe, OmniSpectra, audio/video, remaining serving/eval.

### 2026-10-29 — ingest method:wid (active on task:pixel-diffusion-pretrain; does not supersede method:representation-guidance)
- Added paper:wid, method:wid, recipe:wid (`code_status: none`).
- Status active (`sota_for: []`). WiD injects a trainable patch-PCA Wiener path into a native pixel decoder. PixelDiT-XL ImageNet-256 FID 1.53 at 500 epochs vs native 1.54 at 800. Not a head-to-head vs Representation Guidance.

### 2026-10-29 — ingest paper:outcome-rl-buys (claim note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:outcome-rl-buys (`code_status: released`, shanyang-me/outcome-rl-buys). Linked from method:cispo.
- Finishing is 82% of the pass@1 change at 4k/8k; reach ≤2.1 pp. Complements paper:what-rl-brings.

### 2026-10-29 — ingest paper:memory-tax (claim note on task:agent-memory; does not retarget method:ace)
- Added paper:memory-tax (`code_status: none`). Linked from method:ace.
- Eleven memory systems vs naive RAG; many underperform two-round RAG. Keep a raw-history retrieval path. Complements paper:luck-carrying-lessons. Distinct from 2610.29823.

### 2026-10-28 — weekday SOTA sweep (MuonGS, EnergyCal, MuSAM, Guided-RLVR, MPOPD, SetGRPO, PICO, AdaRoll-GRPO, CONCUR, HiLo-RD, CoHARL, ConCal, EnvSched, SimplexLoRA, ResCom, DuplexTune, NLD-Uni, TDLM, CIGA, SynthAPI; notes Edge of Stability, delta-learning limits, unsupervised RLVR collapse)
- Twenty active plug-ins and three paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / VeriGate / u-OPSD / MAGIC).
- Window: 2026-10-28 Librarian weekday sweep after merged PR 52 (watermark 2610.35868, ~1874 nodes, 22632da). Covers Wednesday 2026-10-28 arXiv cs.LG/cs.CL/cs.AI after 2610.35868 plus HF Daily 2026-10-27 leftovers and 2026-10-28. New high id 2610.37658.
- SKIP (considered, not ingested): KORA 2610.35869 (execution control, not a train kernel); DISCO 2610.35957 (distributed spec decode serving); PORTAL 2610.37658 (test-time intervention controller); Heads of Security 2610.37657 (prompt-injection gates); Lattice Gauge attention 2610.37656; rocket landing curriculum 2610.35954; medical KD 2610.35961; Live-OPSD; RPSD; Trinity; Channel Selection; DecisionRAG leftovers; Trajectory2Gym leftovers; remaining serving/kernels, PINN, medical, and control papers outside train-kernel scope.

### 2026-10-28 — ingest method:muongs (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:muongs, method:muongs, recipe:muongs (`code_status: none`).
- Status active (`sota_for: []`). MuonGS Gram-Schmidt-projects the radial Muon update without freezing weight norm so effective LR grows like sqrt(T).

### 2026-10-28 — ingest method:energycal (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:energycal, method:energycal, recipe:energycal (`code_status: none`).
- Status active (`sota_for: []`). EnergyCal attenuates routed-expert Newton-Schulz updates by their finite-step energy to cut MoE Muon loss spikes. Mention on task:pretrain-moe-frontier.

### 2026-10-28 — ingest method:musam (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:musam, method:musam, recipe:musam (`code_status: none`).
- Status active (`sota_for: []`). MuSAM is SAM on Muon's orthogonalized update; MoMuSAM uses momentum as the perturbation so the extra clean-gradient step drops.

### 2026-10-28 — ingest method:guided-rlvr (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:guided-rlvr, method:guided-rlvr, recipe:guided-rlvr (`code_status: none`).
- Status active (`sota_for: []`). A lightweight controller injects steering tokens at critical thinking steps so RLVR rollouts do not collapse onto a narrow trace set.

### 2026-10-28 — ingest method:mpopd (active on task:student-distillation; does not supersede method:opd)
- Added paper:mpopd, method:mpopd, recipe:mpopd (`code_status: released`).
- Status active (`sota_for: []`). MPOPD samples a geometric student-teacher mixture from a local trust-region so the teacher is not asked to supervise unreachable student traces.

### 2026-10-28 — ingest method:setgrpo (active on task:multi-reward-rlvr; does not supersede method:corrgrpo)
- Added paper:setgrpo, method:setgrpo, recipe:setgrpo (`code_status: none`).
- Status active (`sota_for: []`). SetGRPO risk-gates GRPO group updates inside a joint uncertainty set so grader noise cannot reverse the group's direction.

### 2026-10-28 — ingest method:pico (active on task:all-zero-verifier-groups; does not supersede method:verigate)
- Added paper:pico, method:pico, recipe:pico (`code_status: none`).
- Status active (`sota_for: []`). PICO jointly decodes expert-guided policy-compatible traces under a divergence budget when verifier groups are silent. Mention on task:math-code-rl-dense.

### 2026-10-28 — ingest method:adaroll-grpo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:adaroll-grpo, method:adaroll-grpo, recipe:adaroll-grpo (`code_status: none`).
- Status active (`sota_for: []`). AdaRoll-GRPO learns offline Bayes-adaptive per-question rollout allocation so hard prompts get enough positives without extra online optimization.

### 2026-10-28 — ingest method:concur (active on task:multi-reward-rlvr; does not supersede method:corrgrpo)
- Added paper:concur, method:concur, recipe:concur (`code_status: none`).
- Status active (`sota_for: []`). CONCUR projects gated auxiliaries onto the nearest vector monotone in the primary reward so an auxiliary cannot flip the group's primary order.

### 2026-10-28 — ingest method:hilo-rd (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d)
- Added paper:hilo-rd, method:hilo-rd, recipe:hilo-rd (`code_status: none`).
- Status active (`sota_for: []`). HiLo-RD matches large-window teacher states to cropped small-window views so dLLMs do not freeze answer fragments at the window boundary.

### 2026-10-28 — ingest method:coharl (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:coharl, method:coharl, recipe:coharl (`code_status: none`).
- Status active (`sota_for: []`). CoHARL co-evolves a shared policy with a population of executable harnesses rewritten from execution traces during training.

### 2026-10-28 — ingest method:concal (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:concal, method:concal, recipe:concal (`code_status: released`).
- Status active (`sota_for: []`). ConCal pools continuation evidence across matched incoming transitions so credit is not hostage to one sampled suffix.

### 2026-10-28 — ingest method:envsched (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:envsched, method:envsched, recipe:envsched (`code_status: none`).
- Status active (`sota_for: []`). EnvSched schedules a finite rollout budget over environment-task pairs for informative reward differences and underobserved interaction patterns.

### 2026-10-28 — ingest method:simplex-lora (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:simplex-lora, method:simplex-lora, recipe:simplex-lora (`code_status: released`).
- Status active (`sota_for: []`). SimplexLoRA learns frozen per-adapter simplex weights in a short warm-up and reallocates rank under a fixed parameter budget. EMNLP 2026 Findings. Mention on task:parameter-efficient-fine-tuning.

### 2026-10-28 — ingest method:rescom (active on task:fp4-hardware-training; does not supersede method:quartet-ii)
- Added paper:rescom, method:rescom, recipe:rescom (`code_status: none`).
- Status active (`sota_for: []`). ResCom stores a closed-form low-rank correction from the activation rounding residual so W+A PTQ can tell same-bin activations apart.

### 2026-10-28 — ingest method:duplextune (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale)
- Added paper:duplextune, method:duplextune, recipe:duplextune (`code_status: none`).
- Status active (`sota_for: []`). DuplexTune replays coupled hidden states through frozen MoE modules via trainable width bridges on two residual streams.

### 2026-10-28 — ingest method:nld-uni (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d)
- Added paper:nld-uni, method:nld-uni, recipe:nld-uni (`code_status: none`).
- Status active (`sota_for: []`). NLD-Uni distills an AR VLM and a continuous flow model into one discrete diffusion LLM with cross-paradigm OPD. Mention on task:student-distillation.

### 2026-10-28 — ingest method:tdlm (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d)
- Added paper:tdlm, method:tdlm, recipe:tdlm (`code_status: none`).
- Status active (`sota_for: []`). TDLM lets unresolved positions attend to their own hidden-state history inside a frozen denoiser. Mention on task:continuous-diffusion-lm-pretrain.

### 2026-10-28 — ingest method:ciga (active on task:training-data-attribution; does not supersede method:magic)
- Added paper:ciga, method:ciga, recipe:ciga (`code_status: none`).
- Status active (`sota_for: []`). CIGA keeps layers whose gradients stay stable under semantics-preserving rewrites, then fuses those features so instruction-data scores track content.

### 2026-10-28 — ingest method:synthapi (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas)
- Added paper:synthapi, method:synthapi, recipe:synthapi (`code_status: none`).
- Status active (`sota_for: []`). SynthAPI synthesizes tool-use environments with explicit tool/task/database controls; a 849-model scaling law says tool and database diversity start to dominate task count.

### 2026-10-28 — ingest paper:edge-of-stability-llm (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:edge-of-stability-llm (`code_status: none`). Quadratic LR rules fail under persistent negative curvature (EoC) plus EoS.

### 2026-10-28 — ingest paper:delta-learning-limits (note on task:direct-preference-alignment; does not retarget method:olmo-3)
- Added paper:delta-learning-limits (`code_status: none`). Single-pair delta-learning injects generator-dependent biases that predict the preference label independent of response quality.

### 2026-10-28 — ingest paper:unsupervised-rlvr-collapse (note on task:label-free-reasoner-posttrain; does not retarget method:u-opsd)
- Added paper:unsupervised-rlvr-collapse (`code_status: none`). Majority-vote unsupervised RLVR collapses from a shared cross-task coupling mode as the training set grows.

### 2026-10-27 — weekday SOTA sweep (S3AC, FORK precision, ProAS, Steered-Teacher OPSD, MiRL, SWE-Ladder, INTRA, Error-Diffusion, dSpark, SEPO, TUON, PAPO, GPDPO, MXFP8 RL, DTCA, ScaleRLT, MPO, RoAR, Skill Adaptation, LSTM-looped KV, DoubleFree, Hack-Audit; notes sign-law entropy, Muon last-iterate NS, LoRA task format, credit helps/hurts, luck-carrying lessons, intervention-certified)
- Twenty-two active plug-ins and six paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / DRACO / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2 / Sparse-BitNet / A2D / CorrGRPO / DARA / TRACE / TRIAGE / RLT / T-MUON / ForkGRPO).
- Window: 2026-10-27 Librarian weekday sweep after merged PR 51 (watermark 2610.32982, ~1802 nodes). Covers Tuesday 2026-10-27 arXiv cs.LG/cs.CL/cs.AI after 2610.32982 plus HF Daily 2026-10-26 leftovers and 2026-10-27. New high id 2610.35868.
- SKIP (considered, not ingested): DecisionRAG 2610.35868 (retrieval, not a train kernel); TraceQuery; Packed-SS; AGQ; RAQ-MLA; HobbyLM; SPARTA; FedSEAM; Skill-infinity; modern DLM how-to; control RL scaling laws; GRASP; OPAL; CalibraRL; EvoRouter; InterQ-RL; Trajectory2Gym; Harness-Model Collaboration; W2S collusion; HARP-LoRA; T2D; 2610.33025. FORK precision (2610.33512) is not ForkGRPO. TUON (2610.35130) is not T-MUON. ProAS 2610.18683 was SKIPPED 2026-10-14 and is ingested here.

### 2026-10-27 — ingest method:s3ac (active on task:token-level-critic-rl; does not supersede method:bpco)
- Added paper:s3ac, method:s3ac, recipe:s3ac (`code_status: none`).
- Status active (`sota_for: []`). S3AC trains a long-CoT critic plus DAPS so group baselines are not spent on already-easy prompts.

### 2026-10-27 — ingest method:fork-precision (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:fork-precision, method:fork-precision, recipe:fork-precision (`code_status: none`).
- Status active (`sota_for: []`). FORK scores necessity and factual correctness so rubric RL does not win coverage by dumping extra unused content. Distinct from method:forkgrpo.

### 2026-10-27 — ingest method:proas (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:proas, method:proas, recipe:proas (`code_status: released`).
- Status active (`sota_for: []`). ProAS builds an Agentic Reference Graph and reshapes group advantages so winner traces do not reinforce structurally unreasonable actions.

### 2026-10-27 — ingest method:steer-teacher (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:steer-teacher, method:steer-teacher, recipe:steer-teacher (`code_status: none`).
- Status active (`sota_for: []`). Steered-teacher OPSD edits teacher activations against reference hallucination and reconsideration suppression instead of leaving the gold teacher unregularized.

### 2026-10-27 — ingest method:mirl (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas)
- Added paper:mirl, method:mirl, recipe:mirl (`code_status: released`).
- Status active (`sota_for: []`). MiRL trains terminal agents against named misbehaviors and re-checks those errors, rather than only synthesizing new issue-to-patch envs.

### 2026-10-27 — ingest method:swe-ladder (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:swe-ladder, method:swe-ladder, recipe:swe-ladder (`code_status: released`).
- Status active (`sota_for: []`). SWE-Ladder stages privileged OPSD as localize / reproduce / patch so the student is not given the full gold patch at once.

### 2026-10-27 — ingest method:intra (active on task:posttrain-attention-sparsification; does not supersede method:sas)
- Added paper:intra, method:intra, recipe:intra (`code_status: released`).
- Status active (`sota_for: []`). INTRA interleaves scatter and gather sparse layers so long-range tokens remain reachable without dense all-pairs coverage.

### 2026-10-27 — ingest method:error-diffusion (active on task:1bit-extreme-quantization; does not supersede method:sparse-bitnet)
- Added paper:error-diffusion, method:error-diffusion, recipe:error-diffusion (`code_status: released`).
- Status active (`sota_for: []`). Error diffusion stores a few bits of dithered residual instead of latent weights plus Adam state for on-device binary-weight adapts.

### 2026-10-27 — ingest method:dspark (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d)
- Added paper:dspark, method:dspark, recipe:dspark (`code_status: released`).
- Status active (`sota_for: []`). dSpark distills dLLM unmasking / commit schedules rather than recycling an AR weight delta.

### 2026-10-27 — ingest method:sepo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:sepo, method:sepo, recipe:sepo (`code_status: none`).
- Status active (`sota_for: []`). SEPO elicits an in-distribution correct trace when the policy cannot sample one, then distills that self-teacher back.

### 2026-10-27 — ingest method:tuon (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:tuon, method:tuon, recipe:tuon (`code_status: none`).
- Status active (`sota_for: []`). TUON mixes layers then polarizes T-SVD slices. Distinct from method:t-muon.

### 2026-10-27 — ingest method:papo (active on task:multi-reward-rlvr; does not supersede method:corrgrpo)
- Added paper:papo, method:papo, recipe:papo (`code_status: announced`).
- Status active (`sota_for: []`). PAPO fuses primary and auxiliary advantages so a large auxiliary term cannot flip the primary preference.

### 2026-10-27 — ingest method:gpdpo (active on task:multi-reward-rlvr; does not supersede method:corrgrpo)
- Added paper:gpdpo, method:gpdpo, recipe:gpdpo (`code_status: none`).
- Status active (`sota_for: []`). GPDPO recovers Pareto-dominance pairs from conflict-filtered multi-reward rollouts instead of discarding them.

### 2026-10-27 — ingest method:mxfp8-rl (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace)
- Added paper:mxfp8-rl, method:mxfp8-rl, recipe:mxfp8-rl (`code_status: none`).
- Status active (`sota_for: []`). MXFP8 RL matching puts the sampler on the learner's MXFP8 grid on Blackwell so train-rollout KL shrinks versus a BF16 sampler.

### 2026-10-27 — ingest method:dtca (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d)
- Added paper:dtca, method:dtca, recipe:dtca (`code_status: none`).
- Status active (`sota_for: []`). DTCA reweights denoising-token credit in dLLM RL instead of recycling an AR delta or forking high-entropy states.

### 2026-10-27 — ingest method:scalerlt (active on task:recurrent-encoder-decoder-lm; does not supersede method:recurrent-looped-transformer)
- Added paper:scalerlt, method:scalerlt, recipe:scalerlt (`code_status: none`).
- Status active (`sota_for: []`). ScaleRLT uses exact hybrid logp for deferred looped-transformer RL so the learner matches the rollout density.

### 2026-10-27 — ingest method:mpo (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:mpo, method:mpo, recipe:mpo (`code_status: none`).
- Status active (`sota_for: []`). MPO estimates advantages at the assistant-turn scale, applies turn-level IS, then splits token credit.

### 2026-10-27 — ingest method:roar (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:roar, method:roar, recipe:roar (`code_status: none`).
- Status active (`sota_for: []`). RoAR adds a rollout-agreement reward among verified-correct GRPO traces so Pass@1 is not the only credit.

### 2026-10-27 — ingest method:skill-adaptation (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:skill-adaptation, method:skill-adaptation, recipe:skill-adaptation (`code_status: announced`).
- Status active (`sota_for: []`). Skill adaptation rewrites harness skills to the executor so a skill that helps a strong model does not tank a weaker one.

### 2026-10-27 — ingest method:lstm-looped-kv (active on task:recurrent-encoder-decoder-lm; does not supersede method:recurrent-looped-transformer)
- Added paper:lstm-looped-kv, method:lstm-looped-kv, recipe:lstm-looped-kv (`code_status: none`).
- Status active (`sota_for: []`). LSTM-style looped transformer shares one KV cache across loop visits instead of growing a per-loop cache.

### 2026-10-27 — ingest method:doublefree (active on task:student-distillation; does not supersede method:opd)
- Added paper:doublefree, method:doublefree, recipe:doublefree (`code_status: none`).
- Status active (`sota_for: []`). DoubleFree consolidates domain-RL specialists from stored traces and precomputed teacher logp without live student rollouts.

### 2026-10-27 — ingest method:hack-audit (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:hack-audit, method:hack-audit, recipe:hack-audit (`code_status: none`).
- Status active (`sota_for: []`). Hack-Audit spends a strong-verifier budget on the lowest-pass GRPO groups and reflects caught hacks about the failure reward.

### 2026-10-27 — ingest paper:sign-law-entropy-rlvr (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:sign-law-entropy-rlvr (`code_status: none`). Sampler mismatch sets the sign of RLVR entropy drift; not a CISPO replacement.

### 2026-10-27 — ingest paper:muon-last-iterate-ns (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-last-iterate-ns (`code_status: none`). Last-iterate finite Newton-Schulz Muon stationarity; sibling of paper:muon-ns-bias.

### 2026-10-27 — ingest paper:lora-task-format (note on task:lora-quality-tuning; does not retarget method:lr-matters-lora)
- Added paper:lora-task-format (`code_status: none`). Task format / LR confound in LoRA vs full FT; quality default remains rsLoRA + LR sweep.

### 2026-10-27 — ingest paper:credit-helps-hurts (note on task:outcome-only-long-horizon-agent-rl; does not retarget method:canopy)
- Added paper:credit-helps-hurts (`code_status: none`). Fine-grained process credit can help long-horizon edits and hurt shorter ones.

### 2026-10-27 — ingest paper:luck-carrying-lessons (note on task:agent-memory; does not retarget method:ace)
- Added paper:luck-carrying-lessons (`code_status: none`). LLM-written lessons can carry chance from noisy outcomes into the next decision.

### 2026-10-27 — ingest paper:intervention-certified (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:intervention-certified (`code_status: none`). Hybrid SFT/RL can amplify pretrained tool-pattern behavior; sigma-weighted gate, not a CISPO replacement.

### 2026-10-26 — weekday SOTA sweep (GIFT, MOER, AOPD, Edit-OPD, Multi-View OPSD, NESTOR, GS-MoE, LoRA Init Asymmetric, ALTO MXFP4, MS-TTRL, On-Policy Self-Training, DATC, Frontier-OPD, HarnessMM, NgramRL, Rounding-Align RL, MPQ, DRIVE, OpenAttention, LazyFlash, RSIHub, CycleGRPO; notes Muon quadratic polar, Muon structured noise, monitorability causal, reverse-KL limits, hierarchical agent distill, synthetic rewrite laws, looped depth reusable, looped halting heads, speculative diffusion tradeoffs)
- Twenty-two active plug-ins and nine paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE / TTPO / SAS / Vision-RL2).
- Window: 2026-10-26 Librarian weekday sweep after merged PR 50 (watermark 2610.30132, ~1727 nodes, 5f9b7ea plus later README). Covers Friday 2026-10-23 (missed) and Monday 2026-10-26 arXiv cs.LG/cs.CL/cs.AI (2610.30133-2610.32982) plus HF Daily 2026-10-23 through 2026-10-26. New high id 2610.32982.
- SKIP (considered, not ingested): Twin-World 2610.31544 (authorship/venue risk); Dual-Adaptive Z-Score PPO 2610.32194 (control PPO); Martingale GRPO VLA 2610.32431; Accordion 2610.32492 (inference looping); RSI-Opt 2610.32026; AgenticEvolve 2610.31326; OpenDS 2610.30181 (eval); IQuest-Code-V1 2610.30949 (model card); Kolibri 2610.31945; remaining serving/kernels, PINN, dLLM-inference, and data-selection papers outside train-kernel scope.

### 2026-10-26 — ingest method:gift (active on task:student-distillation; does not supersede method:opd)
- Added paper:gift, method:gift, recipe:gift (`code_status: released`).
- Status active (`sota_for: []`). GIFT keeps distillation tokens whose gradient agrees with the RL objective so imitation-focused distill does not fight outcome-driven RL.

### 2026-10-26 — ingest method:moer (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:moer, method:moer, recipe:moer (`code_status: released`).
- Status active (`sota_for: []`). MOER mixes off-policy expert prefixes into on-policy RL and rolls back guidance that is not correctness-preserving so exploration is not suppressed.

### 2026-10-26 — ingest method:aopd (active on task:student-distillation; does not supersede method:opd)
- Added paper:aopd, method:aopd, recipe:aopd (`code_status: none`).
- Status active (`sota_for: []`). AOPD distinguishes teacher preference from student improvement and matches the teacher only on states where the advantage says following helps.

### 2026-10-26 — ingest method:edit-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:edit-opd, method:edit-opd, recipe:edit-opd (`code_status: none`).
- Status active (`sota_for: []`). Edit-OPD repairs VLM perceptual failures by minimal on-policy edits instead of imitating a full teacher trace, because diagram misreads poison later reasoning.

### 2026-10-26 — ingest method:multi-view-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:multi-view-opsd, method:multi-view-opsd, recipe:multi-view-opsd (`code_status: none`).
- Status active (`sota_for: []`). Multi-view OPSD treats a gold reference as one realization and trains against several teacher views so the student is less tied to one write-up.

### 2026-10-26 — ingest method:nestor (active on task:pretrain-dense-7b; does not supersede method:muon2)
- Added paper:nestor, method:nestor, recipe:nestor (`code_status: released`).
- Status active (`sota_for: []`). NESTOR explores nested sparsity as conditional computation outside the MoE FFN, for pretraining and continual learning.

### 2026-10-26 — ingest method:gs-moe (active on task:pretrain-moe-frontier; does not supersede method:deepseek-v4)
- Added paper:gs-moe, method:gs-moe, recipe:gs-moe (`code_status: released`).
- Status active (`sota_for: []`). GS-MoE compresses MoE experts without training by sharing groupwise low-rank subspaces and pruning expert width.

### 2026-10-26 — ingest method:lora-init-asymmetric (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:lora-init-asymmetric, method:lora-init-asymmetric, recipe:lora-init-asymmetric (`code_status: none`).
- Status active (`sota_for: []`). Once LRs are tuned, vanilla LoRA stays competitive. This card re-initializes LoRA so LoRA+ asymmetric LRs are less grid-brittle.

### 2026-10-26 — ingest method:alto-mxfp4 (active on task:fp4-hardware-training; does not supersede method:quartet-ii)
- Added paper:alto-mxfp4, method:alto-mxfp4, recipe:alto-mxfp4 (`code_status: none`).
- Status active (`sota_for: []`). ALTO is an open MXFP4 training recipe for GPT-OSS-20B that targets the BF16 quality gap on MLPerf Small MoE.

### 2026-10-26 — ingest method:ms-ttrl (active on task:label-free-test-time-reasoner; does not supersede method:ttpo)
- Added paper:ms-ttrl, method:ms-ttrl, recipe:ms-ttrl (`code_status: none`).
- Status active (`sota_for: []`). MS-TTRL is test-time RL for tasks with several valid solutions, where using generation frequency as reward collapses the solution set.

### 2026-10-26 — ingest method:op-self-training (active on task:data-free-self-evolution; does not supersede method:j-zero)
- Added paper:op-self-training, method:op-self-training, recipe:op-self-training (`code_status: none`).
- Status active (`sota_for: []`). On-policy self-training turns self-generated question-answer pairs and privileged self-reasoning into a data-free self-distillation loop.

### 2026-10-26 — ingest method:datc (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:datc, method:datc, recipe:datc (`code_status: none`).
- Status active (`sota_for: []`). DATC treats token credit as work: the component of the reward-model gradient along the sampled token, instead of broadcasting one response-level advantage.

### 2026-10-26 — ingest method:frontier-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:frontier-opd, method:frontier-opd, recipe:frontier-opd (`code_status: none`).
- Status active (`sota_for: []`). Frontier-OPD finds decision states that are still hard but recoverable and spends teacher OPD there instead of matching the whole trajectory.

### 2026-10-26 — ingest method:harnessmm (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:harnessmm, method:harnessmm, recipe:harnessmm (`code_status: none`).
- Status active (`sota_for: []`). HarnessMM stops re-invoking reasoning after every tool observation when an earlier call already fixed the next action, and RSI-refines a companion harness.

### 2026-10-26 — ingest method:ngramrl (active on task:frontier-rl-posttrain-stack; does not supersede method:miles)
- Added paper:ngramrl, method:ngramrl, recipe:ngramrl (`code_status: none`).
- Status active (`sota_for: []`). NgramRL speeds structured-generation RL rollouts with a rollout-aware n-gram drafter so you do not keep a learned draft model that drifts as the policy moves.

### 2026-10-26 — ingest method:rounding-align-rl (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace)
- Added paper:rounding-align-rl, method:rounding-align-rl, recipe:rounding-align-rl (`code_status: none`).
- Status active (`sota_for: []`). Even identical BF16 weights can make intended on-policy RL off-policy when inference and train round in different places. This card aligns rounding location only.

### 2026-10-26 — ingest method:mpq (active on task:full-lowbit-finetune; does not supersede method:gradcodes)
- Added paper:mpq, method:mpq, recipe:mpq (`code_status: released`).
- Status active (`sota_for: []`). MPQ casts PTQ as message passing so a weight block is not committed to one codeword before its neighbors are seen.

### 2026-10-26 — ingest method:drive-ft (active on task:instruct-sft-alignment; does not supersede method:olmo-3)
- Added paper:drive-ft, method:drive-ft, recipe:drive-ft (`code_status: released`).
- Status active (`sota_for: []`). DRIVE weights SFT examples by contribution and diversity and adds a prior regularizer so single-stage FT forgets less when the pretrain corpus is inaccessible.

### 2026-10-26 — ingest method:openattention (active on task:posttrain-attention-sparsification; does not supersede method:sas)
- Added paper:openattention, method:openattention, recipe:openattention (`code_status: released`).
- Status active (`sota_for: []`). OpenAttention folds the unread KV tail into one proxy token so 1% reads stay usable when sampling the tail misses heavy hitters.

### 2026-10-26 — ingest method:lazyflash (active on task:posttrain-attention-sparsification; does not supersede method:sas)
- Added paper:lazyflash, method:lazyflash, recipe:lazyflash (`code_status: none`).
- Status active (`sota_for: []`). LazyFlash keeps a dense attention forward pass and sparsifies the backward so long-context fine-tuning gets a wall-clock win, not just an inference trick.

### 2026-10-26 — ingest method:rsihub (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:rsihub, method:rsihub, recipe:rsihub (`code_status: released`).
- Status active (`sota_for: []`). RSIHub is shared infrastructure for agent-evolution methods: recipes compose operators and declare what they may mutate.

### 2026-10-26 — ingest method:cyclegrpo (active on task:mllm-finegrained-perception-rl; does not supersede method:vision-rl2)
- Added paper:cyclegrpo, method:cyclegrpo, recipe:cyclegrpo (`code_status: released`).
- Status active (`sota_for: []`). CycleGRPO is unified RL that couples region understanding and localization instead of training those directions with separate objectives.

### 2026-10-26 — ingest paper:muon-quadratic-polar (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-quadratic-polar (`code_status: none`). Quadratic/polar analysis of Muon; not a train kernel.

### 2026-10-26 — ingest paper:muon-structured-noise (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-structured-noise (`code_status: none`). Structured-noise condition for Muon preconditioning; not a train kernel.

### 2026-10-26 — ingest paper:monitorability-causal (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:monitorability-causal (`code_status: none`). Causal bounds for CoT monitorability; not a CISPO replacement.

### 2026-10-26 — ingest paper:reverse-kl-limits (note on task:student-distillation; does not retarget method:opd)
- Added paper:reverse-kl-limits (`code_status: none`). Statistical limits of reverse-KL OPD; not a new matching default.

### 2026-10-26 — ingest paper:hier-agent-distill (note on task:student-distillation; does not retarget method:opd)
- Added paper:hier-agent-distill (`code_status: none`). Hierarchical on/off-policy for agent distill; not a matching default.

### 2026-10-26 — ingest paper:synthetic-rewrite-laws (note on task:open-data-recipe; does not retarget method:olmo-3)
- Added paper:synthetic-rewrite-laws (`code_status: none`). Rewrite scaling under compute/data constraints; not a mix default.

### 2026-10-26 — ingest paper:looped-depth-reusable (note on task:recurrent-encoder-decoder-lm; does not retarget method:looped-models-done-right)
- Added paper:looped-depth-reusable (`code_status: none`). Depth-reuse gotcha for looped LMs; not a new architecture default.

### 2026-10-26 — ingest paper:looped-halting-heads (note on task:recurrent-encoder-decoder-lm; does not retarget method:looped-models-done-right)
- Added paper:looped-halting-heads (`code_status: none`). Halting-head compute-save gotcha; not a looped-LM default.

### 2026-10-26 — ingest paper:speculative-diffusion-tradeoffs (note on task:diffusion-augmented-ar; does not retarget method:uno)
- Added paper:speculative-diffusion-tradeoffs (`code_status: none`). Speculative vs diffusion speed/quality tradeoff; not a serving default.

### 2026-10-22 — weekday SOTA sweep (ReAPO, CSD, TeachBack, Flat-RLVR, EPIC, CORD, SPARE, Right On Q, NormTune, Harness Scaling, BIRD-RL, EMPO, BRACE, LongZero, LAW, PACE, Uni-Mem, Monitorability Post-Training, SSR, DoobPO, FlashNext-RL, TraceForge; notes SimHack, Muon Hessian ortho, ECHO vocab collapse, data-LR schedules, LCCP scaling, target regeneration, 2:4 vs quant, truncated-backprop looped, on-policy audit collapse)
- Twenty-two active plug-ins and nine paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat / Cross-Tokenizer OPD / J-Zero / NeoHorse-1 / ACE).
- Window: 2026-10-22 Librarian weekday sweep after merged PR 49 (watermark 2610.28632, ~1652 nodes, 17cdd9a). arXiv cs.LG/cs.CL/cs.AI new listing Thu 2026-10-22 (2610.28636-2610.30132) plus HF Daily 2026-10-21 leftovers and 2026-10-22. New high id 2610.30132.
- SKIP (considered, not ingested): KVLearn 2610.28637 (disaggregated KV retention serving, not a train kernel); Nested LADDER 2610.28773 (unstructured post-train prune, not GradCodeS/Quartet); RL-IF 2610.28883 (online-RL influence tracker, not MAGIC); Gaussian-prior RL FT geometry 2610.28864; GaP-MoE 2610.29355 (orthogonal expert-gradient MoE, not DeepSeek-V4); Stochastic DPO graph prune 2610.29538 (DPO speed, OLMo-3 stays); Explicit Feedback Contract harness 2610.28797 (contract, not omp2); ASTEROID 2610.30105 (privileged on-policy distill for POMDP robotics, not LLM OPD); remaining HF Daily 2026-10-21 items already SKIP in PR 49.

### 2026-10-22 — ingest method:reapo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:reapo, method:reapo, recipe:reapo (`code_status: released`).
- Status active (`sota_for: []`). Serializes failed GRPO attempts as SSP credit; Qwen3-0.6B reaches 2x-group / 2x-step GRPO peaks with 39% / 31% fewer tokens. Code Nghi-Dao/ReAPO.

### 2026-10-22 — ingest method:csd (active on task:cross-tokenizer-opd; does not supersede method:cross-tokenizer-opd / method:opd)
- Added paper:csd, method:csd, recipe:csd (`code_status: announced`).
- Status active (`sota_for: []`). Common-support chunk continuations; Llama-3.1-8B up to +4.2 vs paper baselines (not the library 1:1 / k=16 bake-off). Host NVIDIA-NeMo/RL.

### 2026-10-22 — ingest method:teachback (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:teachback, method:teachback, recipe:teachback (`code_status: none`).
- Status active (`sota_for: []`). Bidirectional preference so the teacher learns how to teach; no public code.

### 2026-10-22 — ingest method:flat-rlvr (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:flat-rlvr, method:flat-rlvr, recipe:flat-rlvr (`code_status: none`).
- Status active (`sota_for: []`). Sharpness-aware GRPO-host RLVR against distribution sharpening.

### 2026-10-22 — ingest method:epic (active on task:math-code-rl-dense; does not supersede method:cispo / method:sapo)
- Added paper:epic, method:epic, recipe:epic (`code_status: released`).
- Status active (`sota_for: []`). Prefix reverse-KL coordinate clip r-1-log r. Code LiChengxi666/EPIC.

### 2026-10-22 — ingest method:cord (active on task:student-distillation; does not supersede method:opd / method:canopy)
- Added paper:cord, method:cord, recipe:cord (`code_status: released`).
- Status active (`sota_for: []`). Conflict-aware RL+distill projection; ALFWorld +1.5 to +15.9 pp. Code LvAoAo/CORD-release.

### 2026-10-22 — ingest method:spare-moe (active on task:pretrain-moe-frontier; does not supersede method:deepseek-v4)
- Added paper:spare-moe, method:spare-moe, recipe:spare-moe (`code_status: none`).
- Status active (`sota_for: []`). Training-free routing-entropy expert prune; Qwen3-30B-A3B 57.2% to 63.8%.

### 2026-10-22 — ingest method:right-on-q (active on task:full-lowbit-finetune; does not supersede method:gradcodes / method:onlineqat)
- Added paper:right-on-q, method:right-on-q, recipe:right-on-q (`code_status: none`).
- Status active (`sota_for: []`). On-policy trajectory QAT; Qwen3-8B 2-bit average +10.26 vs fixed-response QAT.

### 2026-10-22 — ingest method:normtune (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:normtune, method:normtune, recipe:normtune (`code_status: none`).
- Status active (`sota_for: []`). Norm-guided PEFT scale; +24.24 / +11.33 / +16.21 vs LoRA / Bone / MoRA.

### 2026-10-22 — ingest method:harness-scaling (active on task:agentic-rsi-routing-posttrain; does not supersede method:neohorse-1 / method:sao)
- Added paper:harness-scaling, method:harness-scaling, recipe:harness-scaling (`code_status: none`).
- Status active (`sota_for: []`). Factorial harness-space RL; transfers to unseen black-box harnesses.

### 2026-10-22 — ingest method:bird-rl (active on task:agentic-async-rl; does not supersede method:sao / method:codemidas)
- Added paper:bird-rl, method:bird-rl, recipe:bird-rl (`code_status: released`).
- Status active (`sota_for: []`). Stateful SQL curriculum + replica reuse; 14B 48.00% vs Claude-Opus-4.6 Agent 48.20%. NeurIPS 2026. Code bird-bench/BIRD-RL.

### 2026-10-22 — ingest method:empo (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:empo, method:empo, recipe:empo (`code_status: none`).
- Status active (`sota_for: []`). Effect-level IS coupling across textual realizations of the same executable action.

### 2026-10-22 — ingest method:brace (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:brace, method:brace, recipe:brace (`code_status: none`).
- Status active (`sota_for: []`). Calibrated MCP rollout budgets from a correlated success bank.

### 2026-10-22 — ingest method:longzero (active on task:data-free-self-evolution; does not supersede method:j-zero)
- Added paper:longzero, method:longzero, recipe:longzero (`code_status: released`).
- Status active (`sota_for: []`). Zero-data long-context RL on self-proposed verifiable tasks. Code zhennan1/LongZero.

### 2026-10-22 — ingest method:law (active on task:continuous-diffusion-lm-pretrain; does not supersede method:semicat)
- Added paper:law, method:law, recipe:law (`code_status: none`).
- Status active (`sota_for: []`). Pure self-conditioning continuous DLM; Sudoku / Maze vs Loopholing Discrete Diffusion.

### 2026-10-22 — ingest method:pace (active on task:linear-time-sequence-modeling; does not supersede method:mamba-2)
- Added paper:pace, method:pace, recipe:pace (`code_status: none`).
- Status active (`sota_for: []`). Periodic 4-bit recurrent-state quant; mixed 4/8-bit heads ~2/3 the memory of 8-bit DAMP.

### 2026-10-22 — ingest method:uni-mem (active on task:agent-memory; does not supersede method:ace)
- Added paper:uni-mem, method:uni-mem, recipe:uni-mem (`code_status: none`).
- Status active (`sota_for: []`). Stage-Decoupled GRPO jointly trains memory construction and retrieval.

### 2026-10-22 — ingest method:monitorability-trainable (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:monitorability-trainable, method:monitorability-trainable, recipe:monitorability-trainable (`code_status: none`).
- Status active (`sota_for: []`). Unsupervised CoT–output mutual-information stage after monitorability-degrading post-train.

### 2026-10-22 — ingest method:ssr (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:ssr, method:ssr, recipe:ssr (`code_status: none`).
- Status active (`sota_for: []`). Successive scale racing for harness-evolution evidence selection.

### 2026-10-22 — ingest method:doobpo (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd)
- Added paper:doobpo, method:doobpo, recipe:doobpo (`code_status: none`).
- Status active (`sota_for: []`). Likelihood-free Doob h-transform RL for diffusion/flow policies. NeurIPS 2026.

### 2026-10-22 — ingest method:flashnext-rl (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:sao)
- Added paper:flashnext-rl, method:flashnext-rl, recipe:flashnext-rl (`code_status: none`).
- Status active (`sota_for: []`). Qwen3.8-Flash-Next 8xB200 SWE RL systems; 395 to 4438 tok/s/GPU.

### 2026-10-22 — ingest method:traceforge (active on task:student-distillation; does not supersede method:opd)
- Added paper:traceforge, method:traceforge, recipe:traceforge (`code_status: none`).
- Status active (`sota_for: []`). Family-native traces when the teacher withholds CoT; coding authenticity 0.68 vs real 0.66.

### 2026-10-22 — ingest paper:simhack (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:simhack. Pre-run reward-hacking onset predictor; median relative error 11.3%.

### 2026-10-22 — ingest paper:muon-hessian-ortho (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-hessian-ortho. Init Hessian-structure explanation for Muon orthogonalization.

### 2026-10-22 — ingest paper:echo-vocab-collapse (note on task:direct-preference-alignment; does not retarget method:olmo-3)
- Added paper:echo-vocab-collapse. DPO-family common-mode hidden-offset vocab collapse. Distinct from method:echo-mtp.

### 2026-10-22 — ingest paper:data-lr-schedules (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:data-lr-schedules. PT-to-MT mix optimality depends on the LR schedule.

### 2026-10-22 — ingest paper:lccp-scaling (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:lccp-scaling. Additive LCCP scaling law; code thunlp/dont-stop-lccp.

### 2026-10-22 — ingest paper:target-regeneration (note on task:diffusion-augmented-ar; does not retarget method:uno)
- Added paper:target-regeneration. Draft-training objectives shrink after target regeneration. Code js-lee-AI/TargetRegeneration.

### 2026-10-22 — ingest paper:sparsity-24-vs-quant (note on task:fp4-hardware-training; does not retarget method:quartet-ii)
- Added paper:sparsity-24-vs-quant. Equal-bit 2:4 vs next-lower-precision; 2:4 is the worse next step. Code PuppyQ08/24_quant_compare.

### 2026-10-22 — ingest paper:truncated-backprop-looped (note on task:recurrent-encoder-decoder-lm; does not retarget method:recurrent-looped-transformer / method:looped-models-done-right)
- Added paper:truncated-backprop-looped. Last-k TBPTT gradient loss on looped LMs. Code Aur-Shalev-Merin/lost-gradient-looped-transformers.

### 2026-10-22 — ingest paper:on-policy-audit-collapse (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:on-policy-audit-collapse. Component-verifier AUC can invert as the policy masters one conjunct.

### 2026-10-21 — weekday SOTA sweep (CA-MOPD, ASE, Ask-to-Distill, Projected Distillation, RSD, OPTD, AP-OPD, R2S, HyMUON, E8-QAT, MuPACE, RiseHarness, MaD-RSI, FALCA, Self-Credit, TrajEvolve, AtomSD, PAR, Lafa, DStill, SpaRLax, KronLSTM, D-PAL; notes harness elicitation/expansion, DPO HP landscape, reward misspecification CoT, native safety OPD, Muon constant step)
- Twenty-three active plug-ins and five paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO / GradCodeS / VISTA / OLMo-3 / Mamba-2 / lr-matters-lora / SemiCat).
- Window: 2026-10-21 Librarian weekday sweep after merged PR 48 (watermark 2610.26863, ~1578 nodes, 3b3445b). arXiv cs.LG/cs.CL/cs.AI new listing Wed 2026-10-21 (2610.26864-2610.28632) plus HF Daily 2026-10-20 and 2026-10-21. New high id 2610.28632.
- RE-INGEST: KronLSTM 2610.26834 was skipped 2026-10-20 as if it were an LSTM; it is xLSTM-family linear attention (code NX-AI/KronLSTM).
- SKIP (considered, not ingested): Navalia 2610.26887 (env+post-train stack, not a new kernel); expert-rubrics 2610.26932 (non-verifiable rubric reward, DRACO/MetaRubric cover); ICLHerd 2610.27142 (ICL data selection); OptEP 2610.27123 (MoE prune reconstruction); physics-inspired optimizers 2610.27321 (beyond EoS, not 7B); SpecMRL 2610.26824 (HF; speculative MRL serving); LoRASpace 2610.27444 (multi-LoRA substrate; READ remains composition hop); KPHarness 2610.27417; DeCert 2610.27528 (generative RM certificates); Meta Expert 2610.27598 (cross-layer MoE sharing); SAPD collision 2610.27847 (new SAPD slug would collide with method:sapd); synthetic-data theory 2610.28036; RL-to-framework survey 2610.28027; gradient clipping heavy tails 2610.28107; TPO 2610.28229 (robust DPO; OLMo-3 stays); ChartEvo 2610.28282; dynamic expert skipping 2610.28369; Object-Oriented Harness 2610.28380; budget-aware multi-turn rewards 2610.28409; data-centric sub-4-bit PTQ 2610.28537; OptScientist 2610.28562. HF Daily after watermark not ingested: task-composition fragility 2610.27190; tool evolution data-lake 2610.27327; EMBER 2610.27334; more-memory worse-agents 2610.27406; MMEnterprise-Bench 2610.27911; Matrix-Game 2610.27999; Slot-JEPA 2610.28074; HRoPE 2610.28284; S-Agent 2.0 2610.28354; multimodal reranking 2610.28435; EvaOmni 2610.28444; DecisionPivot 2610.28522; OverSeer 2610.28554; Sage-A1.5 2610.28578; 4D point trajectories 2610.28594; evolving agent interfaces 2610.28601; SolarRenderer 2610.28630; Joints-Camera-Action 2610.28632.

### 2026-10-21 — ingest method:ca-mopd (active on task:student-distillation; does not supersede method:open-mopd / method:opd)
- Added paper:ca-mopd , method:ca-mopd, recipe:ca-mopd (`code_status: none`).
- Status active (`sota_for: []`). 32.22 vs naive MOPD / paper Open-MOPD / merged init. Paper Open-MOPD is not the library 83.4% bake-off.

### 2026-10-21 — ingest method:ase (active on task:math-code-rl-dense; does not supersede method:cispo / method:eden)
- Added paper:ase , method:ase, recipe:ase (`code_status: none`).
- Status active (`sota_for: []`). Qwen3-1.7B/8B Mean@8 +4.87 / +1.87 vs GRPO.

### 2026-10-21 — ingest method:ask-to-distill (active on task:student-distillation; does not supersede method:opd)
- Added paper:ask-to-distill , method:ask-to-distill, recipe:ask-to-distill (`code_status: released`).
- Status active (`sota_for: []`). Synthesizes OPD prompt banks; code GasolSun36/Ask_to_Distill.

### 2026-10-21 — ingest method:projected-distillation (active on task:student-distillation; does not supersede method:opd)
- Added paper:projected-distillation , method:projected-distillation, recipe:projected-distillation (`code_status: none`).
- Status active (`sota_for: []`). Best specialization-retention AUC on 8/9 cells vs GRPO and OPD.

### 2026-10-21 — ingest method:rsd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:rsd , method:rsd, recipe:rsd (`code_status: none`).
- Status active (`sota_for: []`). Privileged retrospective self-distill without GT or verifier rewards; up to +59.7% relative vs base.

### 2026-10-21 — ingest method:optd (active on task:student-distillation; does not supersede method:opd)
- Added paper:optd , method:optd, recipe:optd (`code_status: none`).
- Status active (`sota_for: []`). Layer-transition matching; ~90% vs ~75% OPD gap recovery.

### 2026-10-21 — ingest method:ap-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:ap-opd , method:ap-opd, recipe:ap-opd (`code_status: none`).
- Status active (`sota_for: []`). Penalty-jump pullback for sampled-token OPD.

### 2026-10-21 — ingest method:r2s (active on task:student-distillation; does not supersede method:opd)
- Added paper:r2s , method:r2s, recipe:r2s (`code_status: none`).
- Status active (`sota_for: []`). Reward-free teacher repair then OPD; +12.8 success, 12/12 cells. Project tree-shu-zhao.github.io/r2s.

### 2026-10-21 — ingest method:hymuon (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:hymuon , method:hymuon, recipe:hymuon (`code_status: none`).
- Status active (`sota_for: []`). LLaMA-1.3B C4 2.777 vs Muon 2.903.

### 2026-10-21 — ingest method:e8-qat (active on task:full-lowbit-finetune; does not supersede method:gradcodes)
- Added paper:e8-qat , method:e8-qat, recipe:e8-qat (`code_status: released`).
- Status active (`sota_for: []`). 2-bit E8 lattice QAT; code lxy2137/E8_QAT.

### 2026-10-21 — ingest method:mupace (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:mupace , method:mupace, recipe:mupace (`code_status: none`).
- Status active (`sota_for: []`). Meta-learned Muon LoRA step size; 64-78% vs shared default.

### 2026-10-21 — ingest method:riseharness (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:riseharness , method:riseharness, recipe:riseharness (`code_status: none`).
- Status active (`sota_for: []`). Frozen-weight terminal harness self-evolution.

### 2026-10-21 — ingest method:mad-rsi (active on task:agent-harness-runtime; does not supersede method:omp2-harness)
- Added paper:mad-rsi , method:mad-rsi, recipe:mad-rsi (`code_status: released`).
- Status active (`sota_for: []`). Model-as-data harness RSI across heterogeneous LLMs; code cuiyu-ai/MaD-RSI.

### 2026-10-21 — ingest method:falca (active on task:web-search-agent-rl; does not supersede method:iris)
- Added paper:falca , method:falca, recipe:falca (`code_status: none`).
- Status active (`sota_for: []`). Propose-falsify hierarchical credit for deep-search RL. Project douzj-llm.github.io/FALCA.

### 2026-10-21 — ingest method:self-credit (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:self-credit , method:self-credit, recipe:self-credit (`code_status: none`).
- Status active (`sota_for: []`). Intra-group citation rescaling; BrowseComp-Plus +37.0 / +36.2 vs base.

### 2026-10-21 — ingest method:trajevolve (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:trajevolve , method:trajevolve, recipe:trajevolve (`code_status: released`).
- Status active (`sota_for: []`). Hindsight credit / trajectory evolution; NeurIPS 2026; code wenyiwy99/TrajEvolve.

### 2026-10-21 — ingest method:atomsd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:atomsd , method:atomsd, recipe:atomsd (`code_status: none`).
- Status active (`sota_for: []`). Procedural-atom self-distillation for agents; +9.31 vs strongest baseline.

### 2026-10-21 — ingest method:par (active on task:recurrent-encoder-decoder-lm; does not supersede method:recurrent-looped-transformer)
- Added paper:par , method:par, recipe:par (`code_status: none`).
- Status active (`sota_for: []`). Progress-aligned recurrence; swap-S5 95.5% at 16x vs RLT 55.7%.

### 2026-10-21 — ingest method:lafa (active on task:continuous-diffusion-lm-pretrain; does not supersede method:semicat)
- Added paper:lafa , method:lafa, recipe:lafa (`code_status: released`).
- Status active (`sota_for: []`). Blockwise flow LM from AR init; 2.54x AR. Code lafa-gh/large-flow-lms.

### 2026-10-21 — ingest method:dstill (active on task:diffusion-augmented-ar; does not supersede method:uno)
- Added paper:dstill , method:dstill, recipe:dstill (`code_status: none`).
- Status active (`sota_for: []`). Block-diffusion speculative drafting distillation; +28% acceptance vs DFlash; 6.45x AR.

### 2026-10-21 — ingest method:sparlax (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:sparlax , method:sparlax, recipe:sparlax (`code_status: none`).
- Status active (`sota_for: []`). Soft-CoT sparse RL relaxation on nine benches.

### 2026-10-21 — ingest method:kronlstm (active on task:linear-time-sequence-modeling; does not supersede method:mamba-2)
- Added paper:kronlstm , method:kronlstm, recipe:kronlstm (`code_status: released`).
- Status active (`sota_for: []`). Kronecker delta-rule linear attention; code NX-AI/KronLSTM.

### 2026-10-21 — ingest method:d-pal (active on task:diffusion-augmented-ar; does not supersede method:uno)
- Added paper:d-pal , method:d-pal, recipe:d-pal (`code_status: released`).
- Status active (`sota_for: []`). Acceptance-weighted speculative decoding losses; 4.50 to 4.57 T=0. Code Lucas-TY/D-PAL-SpecForge.

### 2026-10-21 — ingest paper:harness-elicitation-expansion (note on task:agent-harness-runtime; does not retarget method:omp2-harness)
- Added paper:harness-elicitation-expansion (methods: [method:omp2-harness]). Pass@1 harness gains can reverse at larger attempt budgets.

### 2026-10-21 — ingest paper:dpo-hp-landscape (note on task:direct-preference-alignment; does not retarget method:olmo-3)
- Added paper:dpo-hp-landscape (methods: [method:olmo-3]). DPO LR/beta do not transfer across scale or datasets.

### 2026-10-21 — ingest paper:reward-misspecification-cot (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:reward-misspecification-cot (methods: [method:cispo]). Misspecified rewards degrade CoT monitorability; code Lorenayannnnn/reward-misspecification-degrades-cot-monitorability.

### 2026-10-21 — ingest paper:native-safety-opd (note on task:student-distillation; does not retarget method:opd)
- Added paper:native-safety-opd (methods: [method:opd]). Native safety can transfer small-to-large through OPD; pair with paper:opd-safety-backdoor.

### 2026-10-21 — ingest paper:muon-constant-step (note on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-constant-step (methods: [method:muon2]). Constant-step Muon gain/length regimes on strongly convex quadratics.


### 2026-10-20 — weekday SOTA sweep (Polar Switch, miniTE, SPOD, Arctic-SWE, TAR, ToolOPD, HarnessRL; secondaries T-MUON, AdamPM, NVFP4 recipe, PACT NVFP4 LoRA, Agentic RL Data Scaling, CD-OPD, LOOP, ECHO, FrameGRPO, EG-GRPO, DFR, Bridged Self-Distillation, ProbePO; notes OPDArena, What RL Brings, GRPO vs RFT, Off-Policy PG Anatomy)
- Twenty active plug-ins and four paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / SCALE / Quartet-II / AQLoRA-Q / Iris / Uno / OraRL / omp2 / RecreationWorld / Claude computer-use / Miles / mini-SWE-agent / DiffusionOPSD / Self-OPD / CodeMidas / BPCO).
- Window: 2026-10-20 Librarian weekday sweep after merged PR 47 (watermark 2610.23839, 1514 nodes, b8430c0). arXiv cs.LG/cs.CL/cs.AI new listing Tue 2026-10-20 (2610.23857-2610.26863) plus HF Daily 2026-10-19 and 2026-10-20. New high id 2610.26863.
- SKIP (already skipped 2026-10-19): LEV 2610.20951; Embeddings Are Overpriced 2610.22428.
- SKIP (considered, not ingested): Muon EoS 2610.24305 (CIFAR-10); statistical Adam/Shampoo/Muon 2610.24839; DP-Muon 2610.24736; LIRQuant 2610.25675; 2-bit n-gram 2610.21810; protein LMs 2610.26651 / 2610.26747; CoworkEnv 2610.24960 (WIP env); TokenGate 2610.26754 (serving); Nash-MOPD 2610.26124; AsyncOPSD 2610.25880; RARE 2610.25434 (HarnessRL covers); LIFT 2610.24229; CSPO 2610.25092; Aperture 2610.25325; RIDGE 2610.25330; C-OPSD 2610.25842; DeGMatch 2610.24963; KronLSTM 2610.26834; RoAR-VAE 2610.26216; GCD SFT 2610.25497; DisaggKD 2610.17644; Halcyon T2I 2610.26863; BatchParScale 2610.25254; TamedFlow 2610.26025; Frechet Forcing 2610.25666; PEFT-MoE empirical 2610.26370; Cache2LoRA 2610.24107; UC-RAMP 2610.25717; WSR-Tune 2610.26443; Codpula 2610.25723; PRECOCIAL 2610.24970; safety mid-training 2610.26809; looped BPTT 2610.26030; internalizing CoT looped 2610.25998; curriculum implicit reasoning 2610.25612; data selection context extension 2610.24469; productive state-space 2610.25957; adaptive decoding RL 2610.25860; targeted CPT 2610.25836; RSRL 2610.25850; PGB 2610.25704; FRDA 2610.26685; Dynalize 2610.26496; visual OPSD 2610.26856; Fisher MOPD 2610.26525; APSD 2610.25973.


### 2026-10-20 — ingest method:polar-switch (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:polar-switch , method:polar-switch, recipe:polar-switch (`code_status: released`).
- Status active (`sota_for: []`). 15.5-18.7% lower Polar Express runtime; code zhehangdu/polar-switch.

### 2026-10-20 — ingest method:t-muon (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:t-muon , method:t-muon, recipe:t-muon (`code_status: none`).
- Status active (`sota_for: []`). head-wise identity t-Muon lowest FineWeb val PPL 51M-1.3B.

### 2026-10-20 — ingest method:adampm (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale / method:muon2)
- Added paper:adampm , method:adampm, recipe:adampm (`code_status: released`).
- Status active (`sota_for: []`). second-moment memory 1/s of Adam; code jixiaowei95/AdamPM.

### 2026-10-20 — ingest method:minite (active on task:fp4-rl-train-rollout-alignment; does not supersede method:quartet-ii / method:trace / method:triage)
- Added paper:minite , method:minite, recipe:minite (`code_status: none`).
- Status active (`sota_for: []`). 33540 tok/s; 1.39x BF16 on Qwen3-30B-A3B NVFP4 RL.

### 2026-10-20 — ingest method:nvfp4-pretrain-recipe (active on task:fp4-hardware-training; does not supersede method:quartet-ii)
- Added paper:nvfp4-pretrain-recipe , method:nvfp4-pretrain-recipe, recipe:nvfp4-pretrain-recipe (`code_status: none`).
- Status active (`sota_for: []`). stacked NVFP4 recipe vs NVIDIA 2025 / Quartet-II / TetraJet at 8B and 30B-A3B.

### 2026-10-20 — ingest method:pact-nvfp4-lora (active on task:4bit-peft-quantization; does not supersede method:aqlora-q / method:pact)
- Added paper:pact-nvfp4-lora , method:pact-nvfp4-lora, recipe:pact-nvfp4-lora (`code_status: none`).
- Status active (`sota_for: []`). NVFP4 GEMMs ~6-7x BF16 on 16 GB RTX 5080; name collides with Actor-then-Critic PACT.

### 2026-10-20 — ingest method:agentic-rl-data-scaling (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:canopy)
- Added paper:agentic-rl-data-scaling , method:agentic-rl-data-scaling, recipe:agentic-rl-data-scaling (`code_status: none`).
- Status active (`sota_for: []`). D_E* ∝ C^0.34; D_T* ∝ C^0.27; D_τ* ∝ C^0.13; N* ∝ C^0.26.

### 2026-10-20 — ingest method:tar-rlvr (active on task:math-code-rl-dense; does not supersede method:cispo / method:expdis)
- Added paper:tar-rlvr , method:tar-rlvr, recipe:tar-rlvr (`code_status: released`).
- Status active (`sota_for: []`). adaptive replay of undersampled correct RLVR modes; code wenzhilics/tar.

### 2026-10-20 — ingest method:spod (active on task:student-distillation; does not supersede method:opd / method:canopy)
- Added paper:spod , method:spod, recipe:spod (`code_status: released`).
- Status active (`sota_for: []`). +15.2 pp vs OPD; ALFWorld 16.5→82.8 peak; code Jike338/SPOD.

### 2026-10-20 — ingest method:toolopd (active on task:student-distillation; does not supersede method:opd / method:slca-grpo)
- Added paper:toolopd , method:toolopd, recipe:toolopd (`code_status: released`).
- Status active (`sota_for: []`). outcome-asymmetric action-token OPD; code MagicAgent-Search/ToolOPD.

### 2026-10-20 — ingest method:cd-opd (active on task:student-distillation; does not supersede method:opd / method:branchopd)
- Added paper:cd-opd , method:cd-opd, recipe:cd-opd (`code_status: none`).
- Status active (`sota_for: []`). +1.32 to +7.05 pp; CFR -27.4% to -56.4%.

### 2026-10-20 — ingest method:arctic-swe (active on task:agentic-async-rl; does not supersede method:sao / method:miles / method:mini-swe-agent)
- Added paper:arctic-swe , method:arctic-swe, recipe:arctic-swe (`code_status: none`).
- Status active (`sota_for: []`). Qwen3.5-4B SWE-bench Verified 62.0% raw / 65.0 curated.

### 2026-10-20 — ingest method:harnessrl (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:canopy)
- Added paper:harnessrl , method:harnessrl, recipe:harnessrl (`code_status: released`).
- Status active (`sota_for: []`). Qwen3.5-4B Rubric-Mix-10k 64.5 / 49.8 OOD; code Tongyi-ConvAI/Qwen-Character/HarnessRL.

### 2026-10-20 — ingest method:echo-mtp (active on task:diffusion-augmented-ar; does not supersede method:uno)
- Added paper:echo-mtp , method:echo-mtp, recipe:echo-mtp (`code_status: none`).
- Status active (`sota_for: []`). ECHO-1.5(3) matches ECHO-3 at half MTP overhead.

### 2026-10-20 — ingest method:framegrpo (active on task:rl-video-mllm; does not supersede method:orarl)
- Added paper:framegrpo , method:framegrpo, recipe:framegrpo (`code_status: none`).
- Status active (`sota_for: []`). complementary frame-set GRPO plus gated temporal credit.

### 2026-10-20 — ingest method:eg-grpo (active on task:web-search-agent-rl; does not supersede method:iris / method:gca)
- Added paper:eg-grpo , method:eg-grpo, recipe:eg-grpo (`code_status: none`).
- Status active (`sota_for: []`). evidence-claim step rewards mixed with GRPO.

### 2026-10-20 — ingest method:loop-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:loop-opd , method:loop-opd, recipe:loop-opd (`code_status: none`).
- Status active (`sota_for: []`). Qwen3-4B-Instruct +7.37 / +9.10 / +6.34 pp at 15/20/25% prune.

### 2026-10-20 — ingest method:dfr (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:mend)
- Added paper:dfr , method:dfr, recipe:dfr (`code_status: none`).
- Status active (`sota_for: []`). up to +29% diversity; 36-41x vs Flow-GRPO on SD3.5-M.

### 2026-10-20 — ingest method:bridged-self-distill (active on task:student-distillation; does not supersede method:opd / method:cross-tokenizer-opd)
- Added paper:bridged-self-distill , method:bridged-self-distill, recipe:bridged-self-distill (`code_status: released`).
- Status active (`sota_for: []`). trace-conditioned self-teacher without teacher logp; code TUMLegalTech/Bridged-Self-Distillation.

### 2026-10-20 — ingest method:probe-po (active on task:math-code-rl-dense; does not supersede method:cispo / method:bpco)
- Added paper:probe-po , method:probe-po, recipe:probe-po (`code_status: none`).
- Status active (`sota_for: []`). 16/18 wins; 76% less time vs VinePPO.

### 2026-10-20 — ingest paper:opdarena (note on task:student-distillation; does not retarget method:opd)
- Added paper:opdarena (methods: [method:opd]). RLVR teachers retain prior skills; SFT teachers forget more; code StellarCurtain/OPDArena.

### 2026-10-20 — ingest paper:what-rl-brings (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:what-rl-brings (methods: [method:cispo]). ~4% greedy disagreements recover 90.5% of GRPO pass@1; code CyrusZhang04/WhatRLBrings.

### 2026-10-20 — ingest paper:grpo-vs-rft (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:grpo-vs-rft (methods: [method:cispo]). GRPO beats 27-run-tuned RFT on a procedural counting task.

### 2026-10-20 — ingest paper:off-policy-pg-anatomy (note on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:off-policy-pg-anatomy (methods: [method:cispo]). off-policy PG consistency via trajectory IS or KL plus optimal-soft-value baseline.

### 2026-10-19 — weekday SOTA sweep (GR-OPD, TreeOPSD, MoEvolve, Self-HPO; secondaries BMuon, CCR, SimOPD, OPMD, MultiAgent-OPD, GCA, DiscoveryRSI, Ori, LED, MetaCurate, OpenMobile-2, MLExpert, Sigma-Delta, Lean4AgenticRL, Schedule-Free Diffusion, ToPA, MPT)
- Twenty-one active plug-ins, five paper-only notes, and a Part I paper on Looped Models Done Right. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / SAPO / SAO / CANOPY / SCALE / Iris / omp2 / RecreationWorld / Claude computer-use / Sparse-BitNet / Representation Guidance / vanilla LoRA+rsLoRA+LR sweep / VISTA / OLMo-3 / A2D / single-agent-plus-tools).
- Window: 2026-10-19 Librarian weekday sweep after merged PR 46 (watermark 2610.22282, ~1445 nodes, 187c774). arXiv cs.LG/cs.CL new listing Mon 2026-10-19 plus HF Daily 2026-10-16 tail and 2026-10-19. New high id 2610.23839.
- SKIP (duplicates, already skipped 2026-10-16): FDE-Gym 2610.22350; CoDA 2610.22362.
- SKIP (considered, not ingested): ReDiST 2610.23831 (student-conditioned traces, not a new distill kernel); BayesianPRM 2610.23223; MTEdit 2610.23751; Causal Latent Workspaces 2610.22796; LEV 2610.20951; Local proxies 2610.23145; Embeddings Are Overpriced 2610.22428; Region-Inhomogeneous 2610.22380; CADENCE 2610.22788; FrankenMerging 2610.22999; DP-μP 2610.22976; Speculative Forcing 2610.22347; SAGA 2610.22439; Finite-rank LoRA 2610.23343; Deep lifts 2610.23009; LeMA 2610.22925; inference-only DLite 2610.23787, SPOT 2610.22543, ReaDy 2610.20503, length inflation 2610.23818, Prism 2610.22985.

### 2026-10-19 — ingest method:gr-opd (active on task:student-distillation; does not supersede method:opd / method:ier-opd)
- Added paper:gr-opd (2610.23042), method:gr-opd, recipe:gr-opd (`code_status: none`).
- Status active (`sota_for: []`). Wins every setting; +10.9 / +11.5 pp with matched thinking; vanilla OPD collapses on mismatched thinking.

### 2026-10-19 — ingest method:treeopsd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:treehca)
- Added paper:treeopsd (2610.23181), method:treeopsd, recipe:treeopsd (`code_status: none`).
- Status active (`sota_for: []`). Average accuracy +4.97 vs GRPO.

### 2026-10-19 — ingest method:moevolve (active on task:math-code-rl-moe; does not supersede method:sapo / method:opd)
- Added paper:moevolve (2610.23185), method:moevolve, recipe:moevolve (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Up to +22.2 vs initial / +6.5 vs same-budget RLVR; final low-k often beats the expanded teacher.

### 2026-10-19 — ingest method:self-hpo (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:harness-rsi / method:aide2)
- Added paper:self-hpo (2610.22791), method:self-hpo, recipe:self-hpo (`code_status: none`). Mention on task:agentic-rsi-routing-posttrain.
- Status active (`sota_for: []`). Average resolve 57.8%→64.8%; joint gain exceeds harness-only plus policy-only.

### 2026-10-19 — ingest method:bmuon (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:scale)
- Added paper:bmuon (2610.23571), method:bmuon, recipe:bmuon (`code_status: none`).
- Status active (`sota_for: []`). Beats Muon under post-training MLP channel pruning (1B) and gradual structured MLP prune (ViT-S/16).

### 2026-10-19 — ingest method:ccr (active on task:math-code-rl-dense; does not supersede method:cispo / method:es-reasoning)
- Added paper:ccr (2610.22887), method:ccr, recipe:ccr (`code_status: none`).
- Status active (`sota_for: []`). 8k CCR vs GRPO 32k: 4B 975464→174957 (−82.1%); 8B 793832→165788 (−79.1%) tokens/step.

### 2026-10-19 — ingest method:simopd (active on task:student-distillation; does not supersede method:opd / method:ride)
- Added paper:simopd (2610.23306), method:simopd, recipe:simopd (`code_status: none`).
- Status active (`sota_for: []`). +2.6 same-arch / +3.1 cross-arch vs strongest paper OPD/hidden-state baselines.

### 2026-10-19 — ingest method:opmd (active on task:student-distillation; does not supersede method:opd / method:ride / method:latent-mopd)
- Added paper:opmd (2610.14022), method:opmd, recipe:opmd (`code_status: none`). HF Daily 2026-10-16 tail.
- Status active (`sota_for: []`). Highest average in all three teacher-student settings; generalizes to multi-teacher and cross-family SFT.

### 2026-10-19 — ingest method:multiagent-opd (active on task:student-distillation; does not supersede method:opd / method:single-agent-plus-tools)
- Added paper:multiagent-opd (2610.23234), method:multiagent-opd, recipe:multiagent-opd (`code_status: none`). Mention on task:multi-agent-orchestration.
- Status active (`sota_for: []`). Macro avg@4 38.68%; +4.06 vs Prompted Critic; +2.61 vs C-MAS + RL.

### 2026-10-19 — ingest method:gca (active on task:web-search-agent-rl; does not supersede method:iris / method:canopy)
- Added paper:gca (2610.23148), method:gca, recipe:gca (`code_status: none`).
- Status active (`sota_for: []`). +5.7 EM Qwen2.5-3B / +6.3 EM Qwen3-30B-A3B vs Search-R1; evidence-supported share 76.9%→93.4%.

### 2026-10-19 — ingest method:discoveryrsi (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:terminal-rsi / method:harness-rsi)
- Added paper:discoveryrsi (2610.23839), method:discoveryrsi, recipe:discoveryrsi (`code_status: released`; Gen-Verse/DiscoveryRSI).
- Status active (`sota_for: []`). Hypothesis quality 4.86→5.39 after two rounds; DiscoveryRSI-27B 6.3% vs GPT-6 2.5% / Opus 5 2.3%.

### 2026-10-19 — ingest method:ori (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale / method:pmrc)
- Added paper:ori (2610.22794), method:ori, recipe:ori (`code_status: none`).
- Status active (`sota_for: []`). Up to 69.3% gap cut vs prior GaLore-family on 1B; best on 10/16 RoBERTa-Base scenarios. No SCALE bake-off.

### 2026-10-19 — ingest method:led (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:justopd / method:canvasanneal)
- Added paper:led (2610.23122), method:led, recipe:led (`code_status: none`).
- Status active (`sota_for: []`). +11.4 (7B) / +7.7 (8B) vs MDM SFT; LED-8B SFT-only beats LLaDA2.1-16B Q-mode (CPT+SFT+RL).

### 2026-10-19 — ingest method:metacurate (active on task:coding-agent-rl-environment-construction; does not supersede method:olmo-3 / method:autosft / method:swe-at-scale)
- Added paper:metacurate (2610.23134), method:metacurate, recipe:metacurate (`code_status: none`). Mention on task:instruct-sft-alignment.
- Status active (`sota_for: []`). Highest mean SWE-Verified among compared SFT filters, including hand-authored and a 3.5x-cost training-loop baseline.

### 2026-10-19 — ingest method:openmobile-2 (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld / method:claude-computer-use / method:mai-gym)
- Added paper:openmobile-2 (2610.14157), method:openmobile-2, recipe:openmobile-2 (`code_status: none`). HF Daily 2026-10-16 tail.
- Status active (`sota_for: []`). AndroidWorld 79.9; MobileWorld 50.4; SPA-Bench 31.9→59.6. OSWorld ranking is not this card.

### 2026-10-19 — ingest method:mlexpert (active on task:agentic-async-rl; does not supersede method:sao / method:canopy)
- Added paper:mlexpert (2610.22344), method:mlexpert, recipe:mlexpert (`code_status: released`; InternScience/MLExpert).
- Status active (`sota_for: []`). MLE-Bench Lite average medal rate 37.9%→72.7%.

### 2026-10-19 — ingest method:sigma-delta-sampler (active on task:1bit-extreme-quantization; does not supersede method:sparse-bitnet / method:scaleq-158)
- Added paper:sigma-delta-sampler (2610.22621), method:sigma-delta-sampler, recipe:sigma-delta-sampler (`code_status: none`).
- Status active (`sota_for: []`). MatMul-free discrete-weight training to 2.7B.

### 2026-10-19 — ingest method:lean4-agentic-rl (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:terminal-rsi)
- Added paper:lean4-agentic-rl (2610.22448), method:lean4-agentic-rl, recipe:lean4-agentic-rl (`code_status: none`).
- Status active (`sota_for: []`). TB2.1 77.3%; +9.89 vs base; +5.07 vs second-best same-size.

### 2026-10-19 — ingest method:schedule-free-diffusion (active on task:pixel-diffusion-pretrain; does not supersede method:representation-guidance / method:diffusion-opsd)
- Added paper:schedule-free-diffusion (2610.22945), method:schedule-free-diffusion, recipe:schedule-free-diffusion (`code_status: none`). Mention on task:posttrain-diffusion.
- Status active (`sota_for: []`). Schedule-Free beats constant-LR EMA across stages; LR decay+EMA is complementary.

### 2026-10-19 — ingest method:topa (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora / method:dt-lora)
- Added paper:topa (2610.22883), method:topa, recipe:topa (`code_status: released`; scongl/ToPA).
- Status active (`sota_for: []`). Block-wise Toeplitz products vs low-rank and sparse PEFT.

### 2026-10-19 — ingest method:market-posttrain (active on task:multi-agent-orchestration; does not supersede method:single-agent-plus-tools / method:sao)
- Added paper:market-posttrain (2610.22322), method:market-posttrain, recipe:market-posttrain (`code_status: released`; Embodied-Minds-Lab/MPT).
- Status active (`sota_for: []`). Joint action+bidding co-adapts capabilities and participation vs fixed orchestration.

### 2026-10-19 — update method:looped-models-done-right (Part I paper:looped-models-done-right-i; does not retarget method:recurrent-looped-transformer / method:smelt)
- Added paper:looped-models-done-right-i (2610.23036) onto the existing Huginn-style card. Same code ifm-ai/xllm-loop.
- 730M/336B Huginn beats Ouro on all ten benches; 8BA0.8B/500B Huginn beats Ouro on nearly all; 75% fewer resident params than 112-layer FF MoE at matched FLOPs.

### 2026-10-19 — note paper:optimizer-switch-cost (gotcha on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:optimizer-switch-cost (2610.22650). 1.2B AdamW↔Muon interpolations: mismatch cost is small vs each stage's optimizer choice.

### 2026-10-19 — note paper:rank-noise-baseline (gotcha on task:lora-quality-tuning; does not retarget method:lr-matters-lora)
- Added paper:rank-noise-baseline (2610.22438). Direction-counting ranks sit near noise; stable rank sits far below; instruct vs non-instruct updates look the same.

### 2026-10-19 — note paper:progressive-misalignment (gotcha on task:privileged-teacher-opsd; does not retarget method:vista / method:opd / method:rrsi)
- Added paper:progressive-misalignment (2610.22467). Recursive self-distillation can progressively misalign even when every generation is safe.

### 2026-10-19 — note paper:posttrain-cue-routing (gotcha on task:instruct-sft-alignment; does not retarget method:olmo-3)
- Added paper:posttrain-cue-routing (2610.22937). Post-training tunes a pretrained cue-routing mechanism rather than installing a new bias circuit.

### 2026-10-19 — note paper:privileged-pi-effectiveness (gotcha on task:privileged-teacher-opsd; does not retarget method:vista / method:privileged-context-drift)
- Added paper:privileged-pi-effectiveness (2610.22512). Predict privileged-information effectiveness before OPSD rather than assuming gold context always helps.

### 2026-10-16 — weekday SOTA sweep (Waypoint-OPD, Mosaic, MRTPO, MMSearch-OPD, SCOPE-T2I, Terminal-RSI, RPO, Training-Free OPD, SCOPED, AutoSFT, SERO, EDEN; secondaries MAI-Gym, OpenGCUA, Harness-RSI, FlashMask-3, LCT, score-centering, SWE-at-Scale, OS-Helix)
- Nineteen active plug-ins and one paper-only note. No current_sota retarget (OPD / Open-MOPD / CISPO / SAO / CANOPY / CorrGRPO+DARA / Iris / omp2 / RRSI / Claude computer-use / RecreationWorld / SCALE / Muon2 / DiffusionOPSD+Self-OPD / JustOPD).
- Window: 2026-10-16 Librarian weekday sweep after merged PR 45 (watermark 2610.20607, 1387 nodes, dcaf314). New high id 2610.22282.
- SKIP (considered, not ingested): benchmarks-only (OmniCompass, RoTA-Bench, FDE-Gym, WorldMemBench, MFVSR); pure 3D/video gen without train recipe change; robot personalization CarryOn; CoDA robot sim; Minecraft / driving-only.

### 2026-10-16 — ingest method:waypoint-opd (active on task:student-distillation; does not supersede method:opd / method:open-mopd / method:justopd / method:rpd-opd)
- Added paper:waypoint-opd (2610.21601), method:waypoint-opd, recipe:waypoint-opd (`code_status: released`; hhhbxloveai/WaypointOPD). Mention on task:privileged-teacher-opsd.
- Status active (`sota_for: []`). Math +2.18/+1.59/+1.89 vs Direct-OPD; code +2.66/+1.52/+1.19; 8B math Avg 56.14 vs no-gate 53.50.

### 2026-10-16 — ingest method:mosaic (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:mosaic (2610.22174), method:mosaic, recipe:mosaic (`code_status: released`; LARK-AI-Lab/Mosaic).
- Status active (`sota_for: []`). BrowseComp Qwen3.5-4B compaction 38.86 vs 35.31 (sessions 3.17→2.35); subagent 32.46 vs 31.44.

### 2026-10-16 — ingest method:mrtpo (active on task:multi-reward-rlvr; does not supersede method:corrgrpo / method:dara)
- Added paper:mrtpo (2610.21439), method:mrtpo, recipe:mrtpo (`code_status: released`; zhaihaotian/MRTPO).
- Status active (`sota_for: []`). Qwen2.5-Coder-7B SQL avg 73.15 vs GDPO 71.55 / GRPO 70.93; MRTPO+SAW 73.41.

### 2026-10-16 — ingest method:mmsearch-opd (active on task:web-search-agent-rl; does not supersede method:iris / method:opd)
- Added paper:mmsearch-opd (2610.22240), method:mmsearch-opd, recipe:mmsearch-opd (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). 9B avg 60.2 vs Qwen3.5-9B workflow 44.9 (+15.3); vs DeepVoyager-VL-8B +9.6.

### 2026-10-16 — ingest method:scope-t2i (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:scope-opsd)
- Added paper:scope-t2i (2610.22264), method:scope-t2i, recipe:scope-t2i (`code_status: released`; MAC-AutoML/SCOPE). Distinct from method:scope-opsd.
- Status active (`sota_for: []`). +9.48% GeneVal / +7.62% T2I-CompBench vs vanilla GRPO.

### 2026-10-16 — ingest method:terminal-rsi (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:rrsi)
- Added paper:terminal-rsi (2610.22192), method:terminal-rsi, recipe:terminal-rsi (`code_status: none`).
- Status active (`sota_for: []`). TB4.0 19.84%; TB2.1 86.52%; TB3.0 16.95%; TB Hard 79.00%; LHTB 0.21→0.37.

### 2026-10-16 — ingest method:rpo (active on task:posttrain-diffusion; does not supersede method:diffusionart / method:mend)
- Added paper:rpo (2610.22282), method:rpo, recipe:rpo (`code_status: none`). Distinct from skipped root-token RPO 2610.17767.
- Status active (`sota_for: []`). Nearly 4× vs Flow-GRPO-style; dense attention restored at inference.

### 2026-10-16 — ingest method:training-free-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:training-free-opd (2610.22236), method:training-free-opd, recipe:training-free-opd (`code_status: none`).
- Status active (`sota_for: []`). Forward-only same-base specialist fusion; AIME25 rises from task-arithmetic to specialist after dropping looped answers.

### 2026-10-16 — ingest method:scoped (active on task:student-distillation; does not supersede method:opd / method:open-mopd)
- Added paper:scoped (2610.22217), method:scoped, recipe:scoped (`code_status: released`; NEUIR/SCOPED).
- Status active (`sota_for: []`). Qwen3-VL-8B +5.83 vs backbone / +3.82 vs Mix-RL.

### 2026-10-16 — ingest method:autosft (active on task:instruct-sft-alignment; does not supersede method:olmo-3)
- Added paper:autosft (2610.22194), method:autosft, recipe:autosft (`code_status: released`; Thinking-Space/AutoSFT).
- Status active (`sota_for: []`). Analysis +6.5 IFEval; synthesis +3.4 IFEval / +2.9 IFBench; code +3.7 MBPP+.

### 2026-10-16 — ingest method:sero (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy)
- Added paper:sero (2610.19397), method:sero, recipe:sero (`code_status: none`).
- Status active (`sota_for: []`). 1.5B GraphGPO ALFWorld 90.63/88.02→95.83/91.67; 7B unseen +11.20.

### 2026-10-16 — ingest method:eden (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:eden (2610.16105), method:eden, recipe:eden (`code_status: none`).
- Status active (`sota_for: []`). Pass@256 avg +6.67 vs GRPO; 7B AIME25 Pass@256 +13.33.

### 2026-10-16 — ingest method:mai-gym (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld / method:claude-computer-use)
- Added paper:mai-gym (2610.20939), method:mai-gym, recipe:mai-gym (`code_status: released`; Tongyi-MAI/MAI-Gym). Mention on task:computer-use-agent.
- Status active (`sota_for: []`). MobileWorld 78.4%; OSWorld-Verified 76.2% is not OSWorld 2.0; real phone 28.8→48.1.

### 2026-10-16 — ingest method:opengcua (active on task:computer-use-agent; does not supersede method:claude-computer-use)
- Added paper:opengcua (2610.22200), method:opengcua, recipe:opengcua (`code_status: released`; Tongyi-MAI/OpenGCUA).
- Status active (`sota_for: []`). OSWorld-v2 +19.6 partial / −53% steps vs batched GUI-only.

### 2026-10-16 — ingest method:harness-rsi (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:rrsi / method:aide2)
- Added paper:harness-rsi (2610.18813), method:harness-rsi, recipe:harness-rsi (`code_status: released`; zgcagi/Harness-RSI).
- Status active (`sota_for: []`). Formal Harness RSI + PAC admission bounds.

### 2026-10-16 — ingest method:flashmask-3 (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:flashmask-3 (2610.17901), method:flashmask-3, recipe:flashmask-3 (`code_status: released`; PaddlePaddle/FlashMask).
- Status active (`sota_for: []`). +45–141% TFLOPs vs FlashMask; 118B-A14B e2e +7.3–11.0%.

### 2026-10-16 — ingest method:lct (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale)
- Added paper:lct (2610.22179), method:lct, recipe:lct (`code_status: none`).
- Status active (`sota_for: []`). NanoGPT −24.6% mem / +7.2% step-time; Qwen3-4B −23.8% peak.

### 2026-10-16 — note paper:score-centering-pg (gotcha on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:score-centering-pg (2610.22263). Token-level regularized IS plus group-mean baseline is biased without score centering.

### 2026-10-16 — ingest method:swe-at-scale (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:mini-swe-agent)
- Added paper:swe-at-scale (2610.21359), method:swe-at-scale, recipe:swe-at-scale (`code_status: released`; cslsolow/SWE-at-scale). Mention on task:software-engineering-agent-harness.
- Status active (`sota_for: []`). Invert historical fixes into executable SWE issues.

### 2026-10-16 — ingest method:os-helix (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld / method:claude-computer-use / method:opengcua)
- Added paper:os-helix (2610.22234), method:os-helix, recipe:os-helix (`code_status: released`; os-copilot/OS-Helix). Mention on task:computer-use-agent.
- Status active (`sota_for: []`). 27B-RL OSWorld-Verified 66.44% is not OSWorld 2.0; Step-balanced GSPO.

### 2026-10-15 — weekday SOTA sweep (CAST-SSC, Muon LH-RL, RLVR Momentum, PMRC, PA1-OPD, Road MOPD, CriticOPD, ActionOPD, LatentLoop, HP-RLVR, Spectral-MoE, ReGRA, ForkGRPO)
- Thirteen active plug-ins and three paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / VISTA / SAO / CANOPY / OLMo-3 / Quartet-II / vanilla LoRA+rsLoRA+LR sweep / SCALE / MASKerade / SMELT / A2D).
- Window: 2026-10-15 Librarian weekday sweep after merged PR 44 (watermark 2610.18874, 1345 nodes, 352f2f9). arXiv cs.LG/cs.CL/cs.AI new listing Thu 2026-10-15 (2610.18877–2610.20607) plus HF Daily 2026-10-14 and 2026-10-15. New high id 2610.20607.
- SKIP (considered, not ingested): Tev 2610.18868 and DeltaTTG 2610.17666 (already skipped 2026-10-14); UltraBERT 2610.15028 (encoder recipe, not LLM train default); LLM-jp-4 2610.19331 (sovereign report, no reusable kernel); AFCS 2610.20086 (synthesis pipeline, not SYNTH); Vision-as-anchors 2610.19443 (ablation); multilingual MoE repetition law 2610.20247 (not OLMo-3 / moe-data-repetition overturn); data-density image SD 2610.19013 (vision, not LLM); COUNT 2610.20456 (n-gram host-memory niche); DTDD 2610.19302 (BranchOPD-adjacent takeover); token-utility 2610.18883 (another OPD keep-mask vs IER/IDA); RM-OPD 2610.20174 (GRM Mix-RL); VASPO 2610.20516 (PPO privileged-value); FSPO 2610.19687 (privileged temporal); SMD/Pivot 2610.18472 (few-step diffusion matching, not Self-OPD); MIPS 2610.19457 (large-outcome IPS); CCPO 2610.19103 (MCGPO/AdaStep-adjacent); Guide Assisted GRPO 2610.19349 (prefix replay vs VSR/RetireOPD); Explorer-Zero 2610.19868 (self-play env vs J-Zero); Agent-Reflex 2610.17953; WorkRover 2610.18067; reward hacking IF 2610.19525; fail gracefully 2610.20401; Advantage Guidance 2610.19783; Inverse Reasoning 2610.18878; textual critiques 2610.19367; cross-interface 2610.20576; policy-verified 2610.19372; Many Right Answers 2610.17771 (recommenders); Outcome-routed dLLM 2610.19271; verifier-reward flow 2610.19080; SALD 2610.01496; rank-one LoRA 2610.19033; Selective margin SFT 2610.19685; LayerTrim 2610.19121; Elastic Transformer 2610.20588 (vs ELR/ShellElastic); SpectrumQuant 2610.20303; NatScale 2610.20353; Titan-Llama 2610.19210; Cortex 2610.20399.

### 2026-10-15 — ingest method:cast-ssc (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:musec)
- Added paper:cast-ssc (2610.19761), method:cast-ssc, recipe:cast-ssc (`code_status: none`). Distinct from method:cast (cross-tokenizer OPD 2610.13257).
- Status active (`sota_for: []`). 19.08B MoE, 83.89B tokens, 5000 steps: mean val 1.26e-2 below SSC-constant, 2.10e-2 below SSC-cosine; AdaGC loss at step 4639 (7.2% fewer); 5.5% less time vs 5000 ClipByValue.

### 2026-10-15 — ingest method:muon-lh-rl (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:muon-lh-rl (2610.20256), method:muon-lh-rl, recipe:muon-lh-rl (`code_status: none`).
- Status active (`sota_for: []`). Async single-rollout: Muon + token-avg loss + truncated IS (C=2). MiniCPM5-2B / Qwen3.5-4B, R2E-Gym, Claude Code harness 2.1.118.

### 2026-10-15 — ingest method:rlvr-momentum (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:rlvr-momentum (2610.20413), method:rlvr-momentum, recipe:rlvr-momentum (`code_status: none`).
- Status active (`sota_for: []`). Scale β with η so η/(1-β) stays in the safe regime; Qwen2.5-32B AdamW +~2pp val by increasing β1. Beside adam-beta-cubic.

### 2026-10-15 — ingest method:pmrc (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale)
- Added paper:pmrc (2610.19844), method:pmrc, recipe:pmrc (`code_status: none`; host gist OptimAI-Lab/Minimalist_LLM_Pretraining).
- Status active (`sota_for: []`). LLaMA C4 1.3B train 2.500 vs Fira 2.657 vs GaLore 2.842; val 2.570 vs 2.730 vs 2.875. No SCALE bake-off.

### 2026-10-15 — ingest method:pa1-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:pa1-opd (2610.19601), method:pa1-opd, recipe:pa1-opd (`code_status: none`). Mention on task:pretrain-dense-7b.
- Status active (`sota_for: []`). One-step prefix-augmented OPD for continued pretrain. Stage2 Top10 surprisal adds 48.85% to KD Macro CE gain vs NTP.

### 2026-10-15 — ingest method:road-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:road-mopd (2610.13521), method:road-mopd, recipe:road-mopd (`code_status: none`). HF Daily 2026-10-15 top paper.
- Status active (`sota_for: []`). Cross-Teacher Guarding. High-conflict Medical +5.6–8.8pp vs Vanilla MOPD. Qwen3-4B 11-task 47.92 vs ExOPD 45.53.

### 2026-10-15 — ingest method:criticopd (active on task:student-distillation; does not supersede method:opd / method:cc-opsd)
- Added paper:criticopd (2610.20572), method:criticopd, recipe:criticopd (`code_status: released`; kzhao5/CriticOPD).
- Status active (`sota_for: []`). Critique, rewrite, then score. Qwen3-1.7B 50.08→54.65 (+4.57); 0.6B 34.80→38.86; AIME24/25/AMC +6.01/+7.36/+6.94. Distinct from CC-OPSD.

### 2026-10-15 — ingest method:actionopd (active on task:student-distillation; does not supersede method:opd / method:canopy)
- Added paper:actionopd (2610.19820), method:actionopd, recipe:actionopd (`code_status: released`; thu-nics/ActionOPD). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Action-level OPD without teacher token probs / tokenizer match. Qwen3-4B/8B +3.3–6.9pp OOD.

### 2026-10-15 — ingest method:latentloop (active on task:compute-matched-moe-looped-pretrain; does not supersede method:smelt)
- Added paper:latentloop (2610.19975), method:latentloop, recipe:latentloop (`code_status: none`).
- Status active (`sota_for: []`). Compress first visit, full-res second, reallocate to width. NLL 1.988: 19.0% vs MoE Base, 7.9% vs MoE Loop. Downstream +0.73–1.18 5-shot vs Loop.

### 2026-10-15 — ingest method:hp-rlvr (active on task:math-code-rl-dense; does not supersede method:cispo / method:hdl)
- Added paper:hp-rlvr (2610.20497), method:hp-rlvr, recipe:hp-rlvr (`code_status: none`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). G=1 token credit via causal vs hindsight JSD. Qwen3-8B 1.21×/1.46×/2.30× vs G=8 GRPO math/code/ALFWorld; math 65.73 vs 63.07. Distinct from HDL.

### 2026-10-15 — ingest method:spectral-moe (active on task:dense-to-moe-upcycling; does not supersede method:maskerade)
- Added paper:spectral-moe (2610.19232), method:spectral-moe, recipe:spectral-moe (`code_status: announced`; ZacharyBroveak/Spectral-MoE README-only).
- Status active (`sota_for: []`). Dynamic 25% FFN: WikiText-2 PPL −1.04/−2.96/−2.71 on Llama-2-7B/Llama-3-8B/Qwen2.5-7B. Six-task +1.5/+4.2/+3.6 at 12.5/25/50%.

### 2026-10-15 — ingest method:regra (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora / method:dt-lora)
- Added paper:regra (2610.19700), method:regra, recipe:regra (`code_status: released`; Fanyao-Li/ReGRA).
- Status active (`sota_for: []`). Two-stage residual-gradient LoRA. RoBERTa-base GLUE 84.74 vs LoRA r=8 83.21 / r=16 83.97; Llama-3-8B math 72.14 vs 70.83.

### 2026-10-15 — ingest method:forkgrpo (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:justopd / method:canvasanneal)
- Added paper:forkgrpo (2610.19408), method:forkgrpo, recipe:forkgrpo (`code_status: none`). Mention on task:posttrain-diffusion.
- Status active (`sota_for: []`). dLLM RL fork from high-entropy states. GSM8K/MATH-500/HumanEval/MBPP 90.4/46.6/51.8/49.0 vs JustGRPO +0.8/+0.6/+1.2/+0.4; ForkGRPO-fast 2.49×.

### 2026-10-15 — note paper:muon-ns-bias (gotcha on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:muon-ns-bias (2610.20112). Finite Newton-Schulz + ε sends practical Muon onto Frobenius max-margin; log-growing NS recovers spectral. Theory on linear classification, not a 7B bake-off.

### 2026-10-15 — note paper:agentic-self-distill-reality (gotcha on task:outcome-only-long-horizon-agent-rl; does not retarget method:canopy)
- Added paper:agentic-self-distill-reality (2610.19789). 10 self-distill methods vs GRPO, 132 runs, 12124.4 H800-h; no method consistently beats GRPO.

### 2026-10-15 — note paper:opd-teacher-advantage (gotcha on task:student-distillation; does not retarget method:opd)
- Added paper:opd-teacher-advantage (2610.19145). Teacher advantage lives in repeated token-level corrections, not a single flip. Repeated 28.4%→74.5% vs teacher 76.9%.

### 2026-10-14 — weekday SOTA sweep (KV4-RL, TPPO, ProRubric, Monarch-Muon, PR-OPD, Mixed Precision Scaling, Multimodal Mixtures, Scaling Repeated-Data, ShellElastic, TETPO, VSR, ReTerm, JustOPD, VRSD, DT-LoRA)
- Fifteen active plug-ins and five paper-only notes. No current_sota retarget (Muon2 / CISPO / OPD / Open-MOPD / VISTA / SAO / CANOPY / OLMo-3 / Quartet-II / vanilla LoRA+rsLoRA+LR sweep / A2D / SemiCat / TRACE/TRIAGE / CodeMidas / TerminalHorizon / Repeated-Token Worth).
- Window: 2026-10-14 Librarian weekday sweep after merged PR 43 (watermark 2610.13948, 1295 nodes, a58446e). arXiv had no Tue 2026-10-13 listing; Wed 2026-10-14 listing (cs.LG/cs.CL/cs.AI new+cross) covers both days. New high id 2610.18874. HF Daily 2026-10-13 and 2026-10-14.
- SKIP (considered, not ingested): Echo 2610.14277 (TP comm systems; revisit), ObsSpec 2610.15246, RAD 2610.14572, LEAD 2610.18256, VH-GPO 2610.14000, PreSO 2610.14001 (mentioned under PR-OPD related work only), PEARL 2610.14636, PTGPO 2610.14737, ProAS 2610.18683, DeltaTTG 2610.17666, RELAY 2610.17623, CoCA 2610.17733, Ares spectral-rank RLVR optimizer 2610.16533 (repo stub), Tev 2610.18868, Long-CoT behavioral distillation 2610.17607, Taming Softmax/Muon 2610.17588, LatentMoE shape 2610.14644, VHA 2610.17959, RPO root-token 2610.17767, dLLM RL (RePara 2610.18200, PACT-dLLM 2610.17266; `method:pact` already exists), Apertus 1.5 2610.15542.

### 2026-10-14 — ingest method:mixed-precision-scaling (active on task:fp4-hardware-training; does not supersede method:quartet-ii)
- Added paper:mixed-precision-scaling (2610.17637), method:mixed-precision-scaling, recipe:mixed-precision-scaling (`code_status: none`). Mention on task:full-param-memory-efficient-pretrain.
- Status active (`sota_for: []`). 430M Qwen3 @ 12.8B: bwd-only +0.32–0.72%, fwd-only +0.94–1.22%; law up to 11× lower MSE. Single-paper baselines.

### 2026-10-14 — ingest method:multimodal-data-mixtures (active on task:open-data-recipe; does not supersede method:olmo-3)
- Added paper:multimodal-data-mixtures (2610.14423, NeurIPS 2026 spotlight, `evidence_level: peer-reviewed`), method:multimodal-data-mixtures, recipe:multimodal-data-mixtures (`code_status: none`). Mention on task:pretrain-moe-frontier.
- Status active (`sota_for: []`). 268 MoE runs 457M–8.3B; vision α=0.50 β=0.51, text α=β=0.34, audio α=0.32; saturate ~2×.

### 2026-10-14 — ingest method:scaling-repeated-data (active on task:data-constrained-pretrain; does not supersede method:repeated-token-worth / method:repetition-count-selection)
- Added paper:scaling-repeated-data (2610.15965), method:scaling-repeated-data, recipe:scaling-repeated-data (`code_status: none`).
- Status active (`sota_for: []`). U-shaped loss vs batch size; B=64 vs 512 1.5B CE 3.124→2.977; tying+emb WD 2.971→2.946.

### 2026-10-14 — ingest method:monarch-muon (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:monarch-muon (2610.17429), method:monarch-muon, recipe:monarch-muon (`code_status: none`). Mention on task:full-param-memory-efficient-pretrain.
- Status active (`sota_for: []`). 3.06 vs 3.09 (257M vs Monarch-AdamW; dense Muon 2.99 is better); 1B MoE 2.68 vs 2.77; 6.89B peak mem −23% / opt step 1288.3→304.4 ms.

### 2026-10-14 — ingest method:shell-elastic (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:elr)
- Added paper:shell-elastic (2610.15124), method:shell-elastic, recipe:shell-elastic (`code_status: released`; jincan333/ShellElastic). Mention on task:elastic-depth-looped-lm.
- Status active (`sota_for: []`). Mean val loss 0.028/0.005/0.018 nats below best baseline; best/tied 12/15 val-loss, 14/15 5-shot. HF Daily 2026-10-14.

### 2026-10-14 — ingest method:kv4-rl (active on task:fp4-rl-train-rollout-alignment; does not supersede method:trace / method:triage)
- Added paper:kv4-rl (2610.14448), method:kv4-rl, recipe:kv4-rl (`code_status: none`). Mention on task:agentic-async-rl.
- Status active (`sota_for: []`). Qwen3-8B-Base GRPO 1.80× rollout / MATH-500 87.68 vs BF16 88.16; plain INT4 −5.24pp even with TIS.

### 2026-10-14 — ingest method:tetpo (active on task:agentic-async-rl; does not supersede method:sao / method:cispo)
- Added paper:tetpo (2610.14440), method:tetpo, recipe:tetpo (`code_status: none`). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Qwen3-Base-1.7B k=32 avg@16 44.4 vs M2PO 42.3 / GSPO 39.0; Llama-3.2-3B-Instruct 18.5 vs GEPO 16.2.

### 2026-10-14 — ingest method:tppo (active on task:token-level-critic-rl; does not supersede method:bpco / method:pact)
- Added paper:tppo (2610.16794), method:tppo, recipe:tppo (`code_status: released`; LINs-lab/TPPO).
- Status active (`sota_for: []`). Qwen3-4B/8B-Base math 41.6 vs PPO 34.6 / 45.9 vs 37.5. HF Daily 2026-10-14.

### 2026-10-14 — ingest method:vsr (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:vsr (2610.15888), method:vsr, recipe:vsr (`code_status: none`). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Qwen2.5-7B 37.6 vs GRPO 36.1; Llama-3.2-3B 19.1 vs 15.4; GiGPO+VSR BabyAI 47.6 vs 30.4. Distinct from NGU / ThinkPrior.

### 2026-10-14 — ingest method:prorubric (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:draco / method:metarubric)
- Added paper:prorubric (2609.38847), method:prorubric, recipe:prorubric (`code_status: released`; Estrellajer/ProRubric). Mention on task:multi-reward-rlvr.
- Status active (`sota_for: []`). HealthBench 4B appropriateness 36.8 vs Rubric-RL 26.0 (untrained 54.1 is not a win). HF Daily 2026-10-14.

### 2026-10-14 — ingest method:reterm (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:t1-terminal-rl / method:terminalhorizon)
- Added paper:reterm (2610.18484), method:reterm, recipe:reterm (`code_status: released`; twothsnd/ReTerm). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). ReTerm-9B Qwen3.5-9B TB2.0 Pass@1 34.8 (+14.6); SWE-Verified 58.4%.

### 2026-10-14 — ingest method:justopd (active on task:diffusion-lm-ar-delta-recycle; does not supersede method:a2d / method:opd)
- Added paper:justopd (2610.17397), method:justopd, recipe:justopd (`code_status: none`). Mentions on task:student-distillation / task:continuous-diffusion-lm-pretrain.
- Status active (`sota_for: []`). Dream-7B + Qwen3-14B L=256 GSM8K 77.03→81.80 / MATH500 31.80→39.60.

### 2026-10-14 — ingest method:pr-opd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:pr-opd (2609.36642), method:pr-opd, recipe:pr-opd (`code_status: released`; balibata/PR-OPD). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). WebShop skill 42.2→56.2; after GRPO Qwen2.5-3B-Instruct +4.7 ALFWorld / +11.7 WebShop. PreSO 2610.14001 related work only.

### 2026-10-14 — ingest method:vrsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:nsd)
- Added paper:vrsd (2610.16354), method:vrsd, recipe:vrsd (`code_status: released`; lijiazheng99/VRSD).
- Status active (`sota_for: []`). 11/12 settings; avg +3.9pp Pass@1; SQL OPSD 69.8 vs VRSD 81.0.

### 2026-10-14 — ingest method:dt-lora (active on task:lora-quality-tuning; does not supersede method:lr-matters-lora)
- Added paper:dt-lora (2610.17730), method:dt-lora, recipe:dt-lora (`code_status: announced`; Snipine/DT-LoRA README-only).
- Status active (`sota_for: []`). VTAB-1K 76.2 vs LoRA 75.7; COCO r=16 avg 46.6 (+8.2).

### 2026-10-14 — note paper:dlm-ar-compute-gap (gotcha on task:continuous-diffusion-lm-pretrain / task:diffusion-lm-ar-delta-recycle; does not retarget method:semicat / method:a2d)
- Added paper:dlm-ar-compute-gap (2610.17590). Project guanghanwang.com/dlm-scaling. ELBO MDM 17.8×; DUEL 12.8×; E2D2 b=32/8/4 = 7.8/4.6/3.0×; BD3LM 32/16/8/4 = 9.6/7.8/5.9/4.1 DUEL. Older 16× claims used ELBO/full-sequence protocol.

### 2026-10-14 — note paper:two-clocks-rlvr (gotcha on task:math-code-rl-dense; does not retarget method:cispo)
- Added paper:two-clocks-rlvr (2610.18853). WinstonLiyt/two-clocks-rlvr 404 (`code_status` announced/none). Qwen2.5-Math-1.5B 4096 fails 56–80 steps / 512 after 648, both 30–50k samples.

### 2026-10-14 — note paper:self-distillation-ood (gotcha on task:privileged-teacher-opsd; does not retarget method:vista)
- Added paper:self-distillation-ood (2610.18613). Code sleepypandu/does-sd-improve-reasoning. SDPO LCB test_unseen Qwen3-8B −2.5 vs GRPO +3.7; science OOD −7.1 to −16.6.

### 2026-10-14 — note paper:opd-failure-problems (gotcha on task:student-distillation; does not retarget method:opd)
- Added paper:opd-failure-problems (2610.18011). 8/8 fail-set configs degrade (p=0.0078) while KL drops; same pipeline +4.6pp on non-failure mix (Qwen2.5-0.5B GSM8K 43.6→48.2).

### 2026-10-14 — note paper:thinking-leakage (gotcha on task:reasoning-rl-alignment; does not retarget method:cispo)
- Added paper:thinking-leakage (2610.14270). Mention on task:math-code-rl-dense. Qwen3-8B AIME no-think 0.17→0.43 vs think-mode 0.74; 8D subspace G=0.222 removes 75%.

### 2026-10-13 — weekday SOTA sweep (ELR, MSAR, BranchOPD, SemiCat, TerminalHorizon, UGPC, SAVER, D2R, Representation Guidance, ReplaySSM, Specialists Learn Faster, LatentGRM)
- Twelve active plug-ins, three new tasks (`elastic-depth-looped-lm`, `continuous-diffusion-lm-pretrain`, `pixel-diffusion-pretrain`), three paper-only notes. No current_sota retarget of existing tasks (Muon2 / OPD / Open-MOPD / CANOPY / CodeMidas / OraRL / EfficientTDMPC / Mamba-2 / OLMo-3 / CISPO / A2D / SMELT / Looped Models Done Right). New tasks seed first hops with method `sota_for: []`.
- Window: 2026-10-13 Librarian weekday sweep after merged PR 42 (watermark 2610.13767, 1253 nodes, 14c9b58). New high id 2610.13948. HF Daily 2026-10-12 and partial 2026-10-13.

### 2026-10-13 — ingest method:elr (first hop on task:elastic-depth-looped-lm; does not supersede method:looped-models-done-right / method:smelt)
- Added paper:elr (2610.12582), method:elr, recipe:elr (`code_status: none`), task:elastic-depth-looped-lm. Mentions on task:recurrent-encoder-decoder-lm and task:compute-matched-moe-looped-pretrain.
- Status active (`sota_for: []`). Mixed-depth looped LM. 4B dense 1 loop −0.52 / 4 loops +7.25; 30B-A3B +1.04 / +4.75 (10-task avg).

### 2026-10-13 — ingest method:msar (active on task:llm-pretraining-optimization; does not supersede method:attnres / method:mhc / method:muon2)
- Added paper:msar (2610.13630), method:msar, recipe:msar (`code_status: released`; jianke0604/MSAR).
- Status active (`sota_for: []`). Beats vanilla/mHC/AttnRes on 12 benches at 18B and 28B MoE; iso-loss 1.58× vs 1.35× AttnRes, 1.30× mHC. Single-paper baselines.

### 2026-10-13 — ingest method:branchopd (active on task:student-distillation; does not supersede method:opd / method:canopy)
- Added paper:branchopd (2610.13481), method:branchopd, recipe:branchopd (`code_status: announced`; chendy25/BranchOPD empty stub). Mention on task:outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). +18.55pp math avg@16, +13.8pp ALFWorld vs vanilla OPD; ~19%/31% fewer student tokens vs n=7.

### 2026-10-13 — ingest method:semicat (first hop on task:continuous-diffusion-lm-pretrain; does not supersede method:a2d / method:canvasanneal)
- Added paper:semicat (2610.13834), method:semicat, recipe:semicat (`code_status: none`), task:continuous-diffusion-lm-pretrain. Mentions on task:diffusion-lm-ar-delta-recycle and task:posttrain-diffusion.
- Status active (`sota_for: []`). SemiCat 49.94% TinyGSM; 1.7B beats discrete diffusion on 4/6 likelihood evals. Experimental evidence.

### 2026-10-13 — ingest method:terminalhorizon (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:t1-terminal-rl)
- Added paper:terminalhorizon (2610.13166), method:terminalhorizon, recipe:terminalhorizon (`code_status: none`; project zs1314.github.io/TerminalHorizon).
- Status active (`sota_for: []`). 1,535 envs / 2,852 traj. SFT Qwen3.5-27B TB1.0 55.0 (+8.7); TB2.1 46.82→60.67.

### 2026-10-13 — ingest method:ugpc (active on task:student-distillation; does not supersede method:opd)
- Added paper:ugpc (2610.12933), method:ugpc, recipe:ugpc (`code_status: released`; Jackbrocp/Learning-More-by-Training-Less).
- Status active (`sota_for: []`). CoT-SFT contraction. Matches/beats full-data reasoning SFT at 0.22–1.91% of the optimization budget.

### 2026-10-13 — ingest method:saver (active on task:rl-video-mllm; does not supersede method:orarl)
- Added paper:saver (2610.10893), method:saver, recipe:saver (`code_status: released`; lmsdss/SAVER).
- Status active (`sota_for: []`). Dense/sparse paired-view video RL. Qwen3.5-2B 0.1fps mIoU 18.4→30.0; QA 45.9→50.8.

### 2026-10-13 — ingest method:d2r (active on task:continuous-control-world-model; does not supersede method:efficienttdmpc)
- Added paper:d2r (2610.13816), method:d2r, recipe:d2r (`code_status: none`).
- Status active (`sota_for: []`). Frozen-policy continual RL via world-model imagination. CALVIN 8 tasks 63.7%→74.8% vs LoRA FT 11.7%.

### 2026-10-13 — ingest method:representation-guidance (first hop on task:pixel-diffusion-pretrain; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:representation-guidance (2610.12978), method:representation-guidance, recipe:representation-guidance (`code_status: released`; Pan-Zihao/Representation-Guidance), task:pixel-diffusion-pretrain.
- Status active (`sota_for: []`). ImageNet-256 XL/16 FID 1.55; IN-512 FID 1.74; GenEval 0.89.

### 2026-10-13 — ingest method:replayssm (active on task:linear-time-sequence-modeling; does not supersede method:mamba-2 / method:deepseek-v41-flash)
- Added paper:replayssm (2610.13778), method:replayssm, recipe:replayssm (`code_status: released`; Johnny-Liou/ReplaySSM). Mention on task:input-heavy-agentic-moe-serving.
- Status active (`sota_for: []`). vLLM Mamba-2 / Gated DeltaNet 1.20–1.47× decode at batch 256; ~1.8× vs vLLM spec decoding on 120B-class.

### 2026-10-13 — ingest method:specialists-learn-faster (active on task:open-data-recipe; does not supersede method:olmo-3 / method:aclarena)
- Added paper:specialists-learn-faster (2610.13835), method:specialists-learn-faster, recipe:specialists-learn-faster (`code_status: none`; project horizon-lab.org/specialist/). Mention on task:agent-continual-learning.
- Status active (`sota_for: []`). Chronological specialists need fewer update steps. Data-ordering gotcha.

### 2026-10-13 — ingest method:latentgrm (active on task:reasoning-rl-alignment; does not supersede method:cispo / method:sapo)
- Added paper:latentgrm (2610.09788), method:latentgrm, recipe:latentgrm (`code_status: released`; EADMO/LatentGRM).
- Status active (`sota_for: []`). Latent-space generative RM. ~9× shorter eval trajectories; 6–7× faster at vote@5.

### 2026-10-13 — note paper:massive-activation-lifecycle (gotcha on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:massive-activation-lifecycle (2610.00423). Code apd-smcclendon/massive_activations_2. Weight decay causally controls massive-activation magnitude.

### 2026-10-13 — note paper:llm-abstention (gotcha on task:reasoning-rl-alignment; does not retarget method:cispo)
- Added paper:llm-abstention (2610.13821). RL variants did not consistently improve abstention on Qwen3-14B; learned selector TriviaQA coverage 20.2%→30.9%, error 23.0%→14.5%.

### 2026-10-13 — note paper:randomized-momentum-transport (gotcha on task:llm-pretraining-optimization; does not retarget method:muon2)
- Added paper:randomized-momentum-transport (2610.13789). Theory O(T^{-1/3}) for Muon/sign updates; MNIST1D / CIFAR-10 only.

### 2026-10-12 — weekday SOTA sweep (DiffusionART, CAST, State-OPD, RPD-OPD, SynthSelf, S3R, MCGPO, SoftwareGym, ProgramGym, AgentTune, TAPO, GPPO, DualQuant, STAPLE, TreeHCA, CV-OPD, CC-OPSD, ReHarness, CBPO, MagicBeanStalk, PPO-FP16, SoloQ, TIPS)
- Twenty-three active plug-ins. No current_sota retarget of DiffusionOPSD / Self-OPD / Cross-Tokenizer OPD / CANOPY / OPD / Open-MOPD / ACLArena / Miles / CISPO / RecreationWorld / Claude computer-use / CodeMidas / SAO / Quartet-II / MASKerade / VISTA / ACE / omp2 / VeriGate / EfficientTDMPC / A2D / SLCA-GRPO.
- Window: 2026-10-12 Librarian weekday sweep covering arXiv Mon cs.LG/CL/AI + HF Daily 2026-10-12 after merged PR 41 (watermark 2610.12444, 1184 nodes, 0149ebd). New high id 2610.13767.

### 2026-10-12 — ingest method:diffusionart (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd / method:mend)
- Added paper:diffusionart (2610.12572), method:diffusionart, recipe:diffusionart (`code_status: released`; vanzll/DiffusionART).
- Status active (`sota_for: []`). Aggregation-first reward tilting. HunyuanVideo-13B ~12× fewer GPU-hrs vs DiffusionNFT / Flow-GRPO-Fast.

### 2026-10-12 — ingest method:cast (active on task:cross-tokenizer-opd; does not supersede method:cross-tokenizer-opd)
- Added paper:cast (2610.13257), method:cast, recipe:cast (`code_status: none`).
- Status active (`sota_for: []`). Chunk-credit alignment after correspondence. +2.45 Mistral-7B / +1.32 Llama-3.1-8B vs strongest evaluated baseline.

### 2026-10-12 — ingest method:state-opd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:opd / method:pivotopd)
- Added paper:state-opd (2610.13238), method:state-opd, recipe:state-opd (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). State-grounded multi-turn OPD. Qwen3-4B macro 31.74 vs 26.07.

### 2026-10-12 — ingest method:rpd-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:rpd-opd (2610.13205), method:rpd-opd, recipe:rpd-opd (`code_status: none`).
- Status active (`sota_for: []`). Relative Δπ transfer via expert-minus-reference log-ratios. Task-specific residuals transfer; scale-only residuals do not.

### 2026-10-12 — ingest method:synthself (active on task:agent-continual-learning; does not supersede method:aclarena / method:opd)
- Added paper:synthself (2610.13113), method:synthself, recipe:synthself (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Same-family aligner rewrite + rejection sampling then off-policy train of a small student.

### 2026-10-12 — ingest method:s3r (active on task:frontier-rl-posttrain-stack; does not supersede method:miles / method:cispo)
- Added paper:s3r (2610.13202), method:s3r, recipe:s3r (`code_status: none`). Mention on task:math-code-rl-dense.
- Status active (`sota_for: []`). Same-policy sparse-draft / dense-verify RL rollouts. 1.39×–1.35× vs dense AR.

### 2026-10-12 — ingest method:mcgpo (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:sao)
- Added paper:mcgpo (2610.13755), method:mcgpo, recipe:mcgpo (`code_status: none`).
- Status active (`sota_for: []`). Matched-context pairwise credit. +3.96 / +5.16pp WebShop Qwen3-4B/8B vs GraphGPO.

### 2026-10-12 — ingest method:softwaregym (active on task:hybrid-computer-use-agent-rl; does not supersede method:recreationworld / method:claude-computer-use)
- Added paper:softwaregym (2610.12611), method:softwaregym, recipe:softwaregym (`code_status: none`). Mention on task:computer-use-agent.
- Status active (`sota_for: []`). Synthesized GUI apps. OSWorld Pass@3 41.39%→56.97% is transfer, not paper-protocol ranking.

### 2026-10-12 — ingest method:programgym (active on task:coding-agent-rl-environment-construction; does not supersede method:codemidas / method:mini-swe-agent)
- Added paper:programgym (2610.13395), method:programgym, recipe:programgym (`code_status: announced`).
- Status active (`sota_for: []`). From-scratch program reproduction. Qwen3.8-27B 34.87%→42.84% SFT / Program-Agent 55.71%.

### 2026-10-12 — ingest method:agenttune (active on task:agentic-async-rl; does not supersede method:sao / method:miles)
- Added paper:agenttune (2610.13335), method:agenttune, recipe:agenttune (`code_status: released`; Lexsi-Labs/AgentTune). Mention on task:frontier-rl-posttrain-stack.
- Status active (`sota_for: []`). Two-tier EventLog lifecycle. No Pass@1 bake-off vs SAO.

### 2026-10-12 — ingest method:tapo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:tapo (2610.13020), method:tapo, recipe:tapo (`code_status: none`).
- Status active (`sota_for: []`). Trajectory state-distribution correction. Up to +48% math / +12% coding vs GRPO, not CISPO.

### 2026-10-12 — ingest method:gppo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:gppo (2610.13015), method:gppo, recipe:gppo (`code_status: none`).
- Status active (`sota_for: []`). f-divergence PPO geometry. Up to +50% math / +14% coding vs GRPO. Sibling of TAPO.

### 2026-10-12 — ingest method:dualquant (active on task:fp4-hardware-training; does not supersede method:quartet-ii / method:kbbq)
- Added paper:dualquant (2610.13767), method:dualquant, recipe:dualquant (`code_status: none`).
- Status active (`sota_for: []`). Dual-scale calibration-free W+A PTQ. Packed W4A4 up to 2.61× memory cut.

### 2026-10-12 — ingest method:staple (active on task:dense-to-moe-upcycling; does not supersede method:maskerade)
- Added paper:staple (2610.12599), method:staple, recipe:staple (`code_status: none`).
- Status active (`sota_for: []`). Token-indexed embedding residuals, not routed experts. OLMo-2 1B +4.27 HumanEval vs continued dense.

### 2026-10-12 — ingest method:treehca (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:pact)
- Added paper:treehca (2610.12828), method:treehca, recipe:treehca (`code_status: announced`; TheBlackCat22/TreeHCA 404). Mention on task:tool-agent-segment-credit.
- Status active (`sota_for: []`). Hindsight-guided tree exploration plus turn-level backup.

### 2026-10-12 — ingest method:cv-opd (active on task:student-distillation; does not supersede method:opd / method:where-opd)
- Added paper:cv-opd (2610.13264), method:cv-opd, recipe:cv-opd (`code_status: none`).
- Status active (`sota_for: []`). Contrastive crop teachers plus visual-token gate against VLM shortcuts.

### 2026-10-12 — ingest method:cc-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:srd)
- Added paper:cc-opsd (2610.13744), method:cc-opsd, recipe:cc-opsd (`code_status: none`).
- Status active (`sota_for: []`). Critique then score. Scoring-only KL does not sit on gold error spans.

### 2026-10-12 — ingest method:reharness (active on task:agent-continual-learning; does not supersede method:aclarena / method:ace / method:omp2-harness)
- Added paper:reharness (2610.12668), method:reharness, recipe:reharness (`code_status: none`). Mentions on task:agent-harness-runtime and task:agent-memory.
- Status active (`sota_for: []`). Backward-revises retrieved reflections. Text harness, not weight-space CL.

### 2026-10-12 — ingest method:cbpo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:cbpo (2610.12830), method:cbpo, recipe:cbpo (`code_status: none`).
- Status active (`sota_for: []`). Unified reward-vs-reference regression across gold, negatives, live, and replay. +2.33 avg@32 / +4.44 pass@32 vs SFT then DAPO.

### 2026-10-12 — ingest method:magicbeanstalk (active on task:math-code-rl-dense; does not supersede method:cispo / method:verigate / method:srd)
- Added paper:magicbeanstalk (2610.12659), method:magicbeanstalk, recipe:magicbeanstalk (`code_status: none`). Mention on task:all-zero-verifier-groups.
- Status active (`sota_for: []`). Recursive calibrated children from always-fail seeds. gpt-oss-120b 61.2→69.8; DeepSeek v4Flash 72.4→77.9.

### 2026-10-12 — ingest method:ppo-fp16 (active on task:continuous-control-world-model; does not supersede method:efficienttdmpc)
- Added paper:ppo-fp16 (2610.13306), method:ppo-fp16, recipe:ppo-fp16 (`code_status: none`).
- Status active (`sota_for: []`). Residual-protected FP16 PPO for continuous control, not LLM RL. Optimizer state −71.7–74.9%.

### 2026-10-12 — ingest method:soloq (active on task:fp4-hardware-training; does not supersede method:quartet-ii / method:a2d)
- Added paper:soloq (2610.07121), method:soloq, recipe:soloq (`code_status: announced`; Intelligent-Computing-Lab-Panda/SoloQ 404). Mention on task:diffusion-lm-ar-delta-recycle. HF Daily 2026-10-12.
- Status active (`sota_for: []`). Calibration-free dLLM PTQ. NVFP4 up to 2.61× peak-memory / 2.24× e2e.

### 2026-10-12 — ingest method:tips (active on task:all-zero-verifier-groups; does not supersede method:verigate / method:srd / method:cispo)
- Added paper:tips (2609.36641), method:tips, recipe:tips (`code_status: released`; RUCBM/TIPS). Mention on task:math-code-rl-dense. HF Daily 2026-10-12.
- Status active (`sota_for: []`). Outcome-only RL inducing a generative PRM. ProcessBench F1 85.2.

### 2026-10-09 — weekday SOTA sweep (MetaOPD, DIAL-OPD, Semi-OPD, Delta-MOPD, GRPODropout, ExpDis, SCAPO, ReSPO, SRD, KLPO, COPC, ZIP-SR, Spectrally Targeted Muon, SAPD, OnlineQAT, MiMo-V2.6, OPD vanishing-signals, OPD skill-not-knowledge)
- Sixteen active plug-ins and two paper-only notes. No current_sota retarget of OPD / Open-MOPD / CISPO / SAO / Muon2 / GradCodeS / VISTA / Miles / VeriGate / SCALE.
- Window: 2026-10-09 Librarian weekday sweep covering arXiv + HF Daily 2026-10-08 and 2026-10-09 after a failed 10-08 pass; watermark was 2610.08624 (PR 40, 1134 nodes). New high id 2610.12444.

### 2026-10-09 — ingest method:metaopd (active on task:student-distillation; does not supersede method:opd)
- Added paper:metaopd (2610.11989), method:metaopd, recipe:metaopd (`code_status: none`).
- Status active (`sota_for: []`). Bilevel token weights from post-update validation NLL. Avg@8/Pass@8 +1.99/+5.97 (0.6B), +2.25/+6.41 (1.7B) vs uniform OPD.

### 2026-10-09 — ingest method:dial-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:dial-opd (2610.11659), method:dial-opd, recipe:dial-opd (`code_status: released`; EIT-NLP/DIAL-OPD).
- Status active (`sota_for: []`). Probability-space keep-mask. Up to +5.25pp at 40% tokens; Pass@16 13.33→26.67.

### 2026-10-09 — ingest method:semi-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:semi-opd (2610.11291), method:semi-opd, recipe:semi-opd (`code_status: none`).
- Status active (`sota_for: []`). Freeze rollouts at the initial student. 14/17 pairs; up to +13.6% / 11.4× vs live OPD when overlap is low.

### 2026-10-09 — ingest method:delta-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:delta-mopd (2610.10460), method:delta-mopd, recipe:delta-mopd (`code_status: none`).
- Status active (`sota_for: []`). Teacher-minus-base logit shifts. +4.11 Math / +1.95 five-benchmark. Paper Open-MOPD numbers are not the library 83.4% bake-off.

### 2026-10-09 — ingest method:grpodropout (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:grpodropout (2610.11854), method:grpodropout, recipe:grpodropout (`code_status: released`; hexuandeng/GRPODropout).
- Status active (`sota_for: []`). Drops high-probability positive-advantage traces. Abstract-backed accuracy/entropy claims only.

### 2026-10-09 — ingest method:expdis (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:expdis (2610.10536), method:expdis, recipe:expdis (`code_status: released`; SaifPunjwani/Exploration-Distillation).
- Status active (`sota_for: []`). Novelty-rewarded explorers distilled into a student without novelty. Beats DAPO at matched wall-clock.

### 2026-10-09 — ingest method:scapo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:scapo (2609.40360), method:scapo, recipe:scapo (`code_status: released`; DtYXs/SCAPO). HF Daily 2026-10-08.
- Status active (`sota_for: []`). Semifactual token credit. Qwen3-4B/1.7B AIME +5.63/+4.17 vs GRPO.

### 2026-10-09 — ingest method:respo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:respo (2609.35433), method:respo, recipe:respo (`code_status: released`; yhangchen/ReSPO-code). HF Daily 2026-10-09. Mention on task:frontier-rl-posttrain-stack.
- Status active (`sota_for: []`). Two-branch alpha-divergence sequence kernel instead of IS clip.

### 2026-10-09 — ingest method:srd (active on task:math-code-rl-dense; does not supersede method:cispo / method:verigate / method:vista)
- Added paper:srd (2610.08077), method:srd, recipe:srd (`code_status: released`; SalesforceAIResearch/SRD). HF Daily 2026-10-08. Mentions on task:all-zero-verifier-groups and task:privileged-teacher-opsd.
- Status active (`sota_for: []`). Hindsight-to-foresight when groups are silent. Up to +24.2pp; 2B all-fail 0.0% vs 60.6%.

### 2026-10-09 — ingest method:klpo (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:klpo (2610.08963), method:klpo, recipe:klpo (`code_status: released`; yifanzhang-pro/KLPO).
- Status active (`sota_for: []`). Sampler-anchored KL least-squares; one rollout; no IS clip. No numeric bake-off in the abstract.

### 2026-10-09 — ingest method:copc (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:copc (2610.09597), method:copc, recipe:copc (`code_status: none`).
- Status active (`sota_for: []`). Coupled policy-side IS and advantage-staleness TD correction. 1.7× vs sync PPO; 64-step staleness.

### 2026-10-09 — ingest method:zip-sr (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:scale)
- Added paper:zip-sr (2610.12444), method:zip-sr, recipe:zip-sr (`code_status: none`). Mention on task:full-param-memory-efficient-pretrain.
- Status active (`sota_for: []`). 4-bit AdamW second-moment codebook with preconditioner-space SR. Up to 70% TorchAO gap cut.

### 2026-10-09 — ingest method:spectrally-targeted-muon (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:spectrally-targeted-muon (2610.10965), method:spectrally-targeted-muon, recipe:spectrally-targeted-muon (`code_status: none`).
- Status active (`sota_for: []`). Thresholded orthogonalization: small singular values carry the Muon gain. Not a 7B bake-off.

### 2026-10-09 — ingest method:sapd (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:sapd (2610.09665), method:sapd, recipe:sapd (`code_status: released`; Miaow-Lab/SAPD). Mention on task:student-distillation.
- Status active (`sota_for: []`). Rollout-free step-aligned privileged distillation. ~2× vs on-policy.

### 2026-10-09 — ingest method:onlineqat (active on task:full-lowbit-finetune; does not supersede method:gradcodes)
- Added paper:onlineqat (2610.09346), method:onlineqat, recipe:onlineqat (`code_status: none`). Mention on task:student-distillation.
- Status active (`sota_for: []`). Block-wise QAT then on-policy reverse-KL. Qwen3-1.7B 57.28 W3A16 / 32.52 W2A16.

### 2026-10-09 — ingest method:mimo-v26 (active on task:frontier-rl-posttrain-stack; does not supersede method:miles)
- Added paper:mimo-v26 (2610.11959), method:mimo-v26, recipe:mimo-v26 (`code_status: announced`).
- Status active (`sota_for: []`). Omni-modal scaled-RL playbook: router freeze, groupwise agentic grading, 1568 samples / 2.7–3.7B tokens/step.

### 2026-10-09 — claim note paper:opd-vanishing-signals (no new method)
- Added paper:opd-vanishing-signals (2610.11247) on method:opd. Larger-scale teachers 25.1% vs self-RL 96.2% loss reduction after 200 updates. Code leizhao7/opd-learning-signals. Does not retarget OPD.

### 2026-10-09 — claim note paper:opd-skill-not-knowledge (no new method)
- Added paper:opd-skill-not-knowledge (2610.09639) on method:opd. Reverse-KL OPD transfers compositional skill, not new facts. Does not retarget OPD.


### 2026-10-07 — weekday SOTA sweep (Cross-Tokenizer OPD, TRACE, TRIAGE, NeMo-DCR, NP-OPD, Adam shared-β cubic, BulkBoost, DRMoET, Hierarchical MoE routing, FC-SWE, RGPO, GA-GRPO, Privileged Context as Drift, OPD-safety backdoor, A2D, MASKerade, DART-ES)
- Four new tasks (`task:cross-tokenizer-opd`, `task:fp4-rl-train-rollout-alignment` dual-active TRACE+TRIAGE, `task:diffusion-lm-ar-delta-recycle`, `task:dense-to-moe-upcycling`), fifteen active/niche methods, two paper-only notes (`paper:ga-grpo`, `paper:opd-safety-backdoor`). No current_sota retarget of CISPO / VISTA / OPD / Muon2 / AdamW / Miles / Quartet-II / ES-reasoning / Category-Aware SWE Experts / SAPO / DeepSeek-V4 / Kimi-K3 / CanvasAnneal / DiffusionOPSD.
- Window: 2026-10-07 Librarian weekday sweep after PR 39; watermark was 2610.06833. New arXiv 2610.08448, 2610.07767, 2610.07043, 2610.08430, 2610.07874, 2610.08624, 2610.07497, 2610.07207, 2610.07332, 2610.07898, 2610.07342, 2610.06861, 2610.07842, 2610.07654, 2610.08108, 2610.07809, 2610.06993.

### 2026-10-07 — ingest method:cross-tokenizer-opd (active first hop on task:cross-tokenizer-opd; does not supersede method:opd)
- Added paper:cross-tokenizer-opd (2610.08448), method:cross-tokenizer-opd, recipe:cross-tokenizer-opd (`code_status: none`). Reverse redirect from student-distillation.
- Status active (`sota_for: []`). Strict 1:1 covers 85.57–96.98% of student tokens; k=16 retains ≥96% of full shared-vocab OPD.
- Evidence: arXiv:2610.08448; verified: true; evidence_level: preprint. Top HF Daily paper 2026-10-07.

### 2026-10-07 — ingest method:trace / method:triage (dual-active on task:fp4-rl-train-rollout-alignment; does not supersede method:quartet-ii)
- Added paper:trace (2610.07767), method:trace, recipe:trace (`code_status: none`). Rollout-guided QAT; up to 5.4× rollout.
- Added paper:triage (2610.07043), method:triage, recipe:triage (`code_status: none`). Direction-aware NVFP4 mismatch; up to 2.3× rollout vs BF16.
- Status active (`sota_for: []`). No head-to-head. Reverse redirect from fp4-hardware-training.

### 2026-10-07 — ingest method:nemo-dcr (active on task:frontier-rl-posttrain-stack; does not supersede method:miles)
- Added paper:nemo-dcr (2610.08430), method:nemo-dcr, recipe:nemo-dcr (`code_status: released`; NVIDIA-NeMo/RL PR #2444).
- Status active (`sota_for: []`). Bit-exact delta-compressed refit; ~1% of BF16 weights change per step; 1T 150s vs 87.5 min.

### 2026-10-07 — ingest method:np-opd (active on task:student-distillation; does not supersede method:opd / method:nsd)
- Added paper:np-opd (2610.07874), method:np-opd, recipe:np-opd (`code_status: released`; `repo_url: https://github.com/naver-ai/np-opd`).
- Status active (`sota_for: []`). Negative-policy rollouts when teacher/student overlap is low.

### 2026-10-07 — ingest method:adam-beta-cubic (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:adamw-optimizer)
- Added paper:adam-beta-cubic (2610.08624), method:adam-beta-cubic, recipe:adam-beta-cubic (`code_status: released`; AlbertoFdezHdez/Adam_beta_rule_cubic).
- Status active (`sota_for: []`). 40.7% lower mean relative val gap vs β=0.95 on 11 workloads.

### 2026-10-07 — ingest method:bulkboost (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:bulkboost (2610.07497), method:bulkboost, recipe:bulkboost (`code_status: none`).
- Status active (`sota_for: []`). Two-band MP-calibrated spectral reweight; 0.073–0.147% loss reduction vs Muon flat.

### 2026-10-07 — ingest method:drmoet (active on task:pretrain-moe-frontier; does not supersede method:deepseek-v4 / method:kimi-k3)
- Added paper:drmoet (2610.07207), method:drmoet, recipe:drmoet (`code_status: released`; MAPS-research/DRMoET). NeurIPS 2026.
- Status active (`sota_for: []`). FLAME-MoE 10.3B seven-task avg 0.6767 vs 0.6625.

### 2026-10-07 — ingest method:hierarchical-moe-routing-control (active on task:math-code-rl-moe; does not supersede method:sapo / method:esrl / method:rpb)
- Added paper:hierarchical-moe-routing-control (2610.07332), method:hierarchical-moe-routing-control, recipe:hierarchical-moe-routing-control (`code_status: none`).
- Status active (`sota_for: []`). >10-point AppWorld / AutomationBench. Mention on outcome-only agent RL.

### 2026-10-07 — ingest method:fc-swe (active on task:swe-agent-category-expert-rl; does not supersede method:category-aware-swe-experts)
- Added paper:fc-swe (2610.07898), method:fc-swe, recipe:fc-swe (`code_status: none`).
- Status active (`sota_for: []`). SWE-bench Verified 500 Resolved@1 41.7 vs GRPO 38.9.

### 2026-10-07 — ingest method:rgpo (active on task:math-code-rl-dense; does not supersede method:cispo) + claim note paper:ga-grpo
- Added paper:rgpo (2610.07342), method:rgpo, recipe:rgpo (`code_status: released`; VietHoang1512/rgpo). NeurIPS 2026.
- Added paper:ga-grpo (2610.06861) theory/evidence on RGPO / MInTRL / CISPO. λ*=σ0²/(σ0²+Rmax²δ²T). No new method.
- Status active (`sota_for: []`). Adaptive GT rationale scaffolding.

### 2026-10-07 — ingest method:privileged-context-drift (niche on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:privileged-context-drift (2610.07842), method:privileged-context-drift, recipe:privileged-context-drift (`code_status: none`).
- Status niche (`sota_for: []`). Content drives KL 5.1× more than source.

### 2026-10-07 — claim note paper:opd-safety-backdoor (no new method)
- Added paper:opd-safety-backdoor (2610.07654) on method:opd. 3% poison → up to 70% ASR. Warning on OPD used for safety alignment. Does not retarget OPD.

### 2026-10-07 — ingest method:a2d (active first hop on task:diffusion-lm-ar-delta-recycle; does not supersede method:diffusion-opsd / method:canvasanneal)
- Added paper:a2d (2610.08108), method:a2d, recipe:a2d (`code_status: none`). Reverse redirect from posttrain-diffusion.
- Status active (`sota_for: []`). AR delta on converted dLLM approaches direct diffusion PT.

### 2026-10-07 — ingest method:maskerade (active first hop on task:dense-to-moe-upcycling; does not supersede method:deepseek-v4)
- Added paper:maskerade (2610.07809), method:maskerade, recipe:maskerade (`code_status: released`; Ming-K9/MASKerade). Reverse redirect from pretrain-moe-frontier.
- Status active (`sota_for: []`). Four 2:4 mask experts, top-2, frozen FFN.

### 2026-10-07 — ingest method:dart-es (active on task:passk-reasoning-coverage; does not supersede method:es-reasoning / method:cispo)
- Added paper:dart-es (2610.06993), method:dart-es, recipe:dart-es (`code_status: released`; szs777/DART-ES-Code).
- Status active (`sota_for: []`). GSM8K 73.53 vs ES 72.07 vs GRPO 73.26.

### 2026-10-06 — weekday SOTA sweep (ORCA, ExpertMuon-Compass, Clean, DGA-Muon, Repeated-Token Worth, Repetition-Count Selection, Looped Models Done Right, ResOPD, Flash-OPD, Prep-OPD, DiffGate, OPPD, E2-OPSD, OG-OPSD, off-policy grafting, ThunderSyncRL, LoGRA, ExPPO, MEND, OnePO)
- Twenty active plug-ins, one new dual-active task (`task:data-constrained-pretrain`), and one claim-note paper (`paper:rethink-mopd`). No current_sota retarget of muon2 / CISPO / VISTA / OPD / Open-MOPD / SAO / Miles / ACLArena / Self-OPD / OLMo-3 / RLT / SMELT.
- Window: 2026-10-06 Librarian weekday sweep after PR 38; watermark was 2610.03702. New arXiv 2610.06116, 2610.04140, 2610.04204, 2610.06578, 2610.05591, 2610.05126, 2610.06833, 2610.04882, 2610.06105, 2610.04950, 2610.04596, 2610.06804, 2610.05048, 2610.05070, 2610.04272, 2610.05872, 2610.05935, 2610.06647, 2610.04011, 2610.05954, 2610.05966.

### 2026-10-06 — claim note paper:rethink-mopd (no new method)
- Added paper:rethink-mopd (2610.04272) on method:open-mopd and siblings (sf-mopd / mopd-router / dn-mopd / pmopd / latent-mopd). Tuned SFT/Soft-KD ≈ MOPD after matching HPs; MOPD 14.8–23.1× SFT GPU-h. Announced GitHub apple-aiml-research/ml-rethink-mopd 404 as of 2026-10-06. Does not retarget Open-MOPD.

### 2026-10-06 — ingest method:onepo (active on task:instruct-sft-alignment; does not supersede method:olmo-3 / method:cispo)
- Added paper:onepo (2610.05966), method:onepo, recipe:onepo (`code_status: released`; `repo_url: https://github.com/FreedomIntelligence/HuatuoGPT-3`). Reverse redirect for SFT-free RL-only domain adaptation.
- Status active (`sota_for: []`). OnePO Adaptive Objective Evolution + Teacher Retirement; HuatuoGPT-3 27B.
- Evidence: HealthBench Total 67.2 / 20K, +2.7 vs SFT+RL / +7.4 vs pure RL; 27B 70.1 Total / 71.4 Professional (arXiv:2610.05966); verified: true; evidence_level: preprint.
- Scope checks: OLMo-3 remains instruct default; CISPO remains Pass@1.

### 2026-10-06 — ingest method:mend (active on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:mend (2610.05954), method:mend, recipe:mend (`code_status: none`; `repo_url: none found`). Reverse redirect for proximal velocity matching.
- Status active (`sota_for: []`). ~100 updates vs Flow-GRPO ~4k.
- Evidence: 5/6 evaluators at matched distance to base images; beats ReFL and DiffusionNFT under equal budget (arXiv:2610.05954); verified: true; evidence_level: preprint.
- Scope checks: DiffusionOPSD / Self-OPD remain diffusion post-train defaults.

### 2026-10-06 — ingest method:exppo (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:exppo (2610.04011), method:exppo, recipe:exppo (`code_status: released`; `repo_url: https://github.com/jinhangzhan/ExPPO`). Reverse redirect for surprisal+pass-rate advantage shaping.
- Status active (`sota_for: []`). Exploration-preserving advantage on an existing group reward.
- Evidence: abstract has no numeric table (arXiv:2610.04011); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1.

### 2026-10-06 — ingest method:logra (active on task:math-code-rl-dense / task:full-param-memory-efficient-pretrain; does not supersede method:cispo / method:scale)
- Added paper:logra (2610.06647), method:logra, recipe:logra (`code_status: none`; `repo_url: none found`). Reverse redirects for RL memory sketches.
- Status active (`sota_for: []`). Low-rank gradient sketches + predicted-KL step control.
- Evidence: up to 45.7% RL memory reduction; 27B 1100+ steps on 8 GPUs (arXiv:2610.06647); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SCALE remains full-param pretrain memory.

### 2026-10-06 — ingest method:thundersyncrl (active on task:agentic-async-rl; does not supersede method:sao / method:miles)
- Added paper:thundersyncrl (2610.05935), method:thundersyncrl, recipe:thundersyncrl (`code_status: none`; `repo_url: none found`). Reverse redirects from agentic-async-rl and frontier-rl-posttrain-stack.
- Status active (`sota_for: []`). Lossless no-staleness overlap of gradient with GRPO/OPD rollout.
- Evidence: 1.9× vs sync; +2.47pp vs async (arXiv:2610.05935); verified: true; evidence_level: preprint.
- Scope checks: SAO remains async stragglers; Miles remains the production engine.

### 2026-10-06 — ingest method:off-policy-grafting (active on task:agent-continual-learning; does not supersede method:aclarena)
- Added paper:off-policy-grafting (2610.05872), method:off-policy-grafting, recipe:off-policy-grafting (`code_status: none`; `repo_url: none found`). Reverse redirect against OPSD for continual learning.
- Status active (`sota_for: []`). Donor-checkpoint SFT then scaled merge. Distinct from method:graft (all-fail salvage).
- Evidence: off-policy merging beats on-policy self-distillation for CL in the paper (arXiv:2610.05872); verified: true; evidence_level: preprint.
- Scope checks: ACLArena remains the agent continual-learning first hop.

### 2026-10-06 — ingest method:e2-opsd / method:og-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:u-opsd)
- Added paper:e2-opsd (2610.05048), method:e2-opsd, recipe:e2-opsd (`code_status: none`). Entropy-overshoot fix; up to +4.3 mean@16 vs OPSD.
- Added paper:og-opsd (2610.05070), method:og-opsd, recipe:og-opsd (`code_status: none`). Outcome-guided FKL/RKL + entropy prefix cutoff; improves vanilla OPSD on Qwen3 1.7B/4B/8B and Qwen3-VL-2B (no numeric table in abstract).
- Linked from method:opsd-collapse-review. Status active (`sota_for: []`).
- Scope checks: VISTA remains privileged-OPSD first hop.

### 2026-10-06 — ingest method:oppd (active on task:student-distillation; does not supersede method:opd / method:cispo)
- Added paper:oppd (2610.06804), method:oppd, recipe:oppd (`code_status: released`; `repo_url: https://github.com/ArminAzizi98/OPPD`).
- Status active (`sota_for: []`). SMC against a frozen teacher's sequence-level power distribution.
- Evidence: MATH500 +23.0 / GSM8K +27.3 vs untrained; +3.8 / +4.0 / +5.4 vs GRPO on MATH500 / GSM8K / AIME (arXiv:2610.06804); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:diffgate (active on task:student-distillation; does not supersede method:opd / method:opd-then-rlvr / method:cispo)
- Added paper:diffgate (2610.04596), method:diffgate, recipe:diffgate (`code_status: none`; verl cited, no dedicated repo).
- Status active (`sota_for: []`). Difficulty-gated OPD+GRPO on failed trajectories.
- Evidence: Qwen3-0.6B/1.7B code avg@8 +1.7/+1.8, pass@8 +1.6/+5.7 vs GRPO (arXiv:2610.04596); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:prep-opd (active on task:student-distillation; does not supersede method:opd / method:scout)
- Added paper:prep-opd (2610.04950), method:prep-opd, recipe:prep-opd (`code_status: none`). Prepare-then-freeze vs SCOUT interleaved teacher RL.
- Status active (`sota_for: []`).
- Evidence: 4B→1.7B +8.28 vs OPD, +2.30 vs Relay-OPD (arXiv:2610.04950); verified: true; evidence_level: preprint. Relay-OPD is a paper baseline, not a library method.

### 2026-10-06 — ingest method:flash-opd (active on task:student-distillation; does not supersede method:opd)
- Added paper:flash-opd (2610.06105), method:flash-opd, recipe:flash-opd (`code_status: released`; `repo_url: https://github.com/Onedean/Flash-OPD`).
- Status active (`sota_for: []`). First-passage adaptive rollout horizon.
- Evidence: 2.2×–7.5× vs OPD (arXiv:2610.06105); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:resopd (active on task:student-distillation; does not supersede method:opd / method:sparse-opd-supervision)
- Added paper:resopd (2610.04882), method:resopd, recipe:resopd (`code_status: announced`; InternLM/ResOPD HTTP 404 as of 2026-10-06).
- Status active (`sota_for: []`). Tail residualization for sparse reverse-KL OPD.
- Evidence: unbiased full-vocab reverse KL and substantial variance reduction (abstract; no numeric table) (arXiv:2610.04882); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:looped-models-done-right (active on task:recurrent-encoder-decoder-lm; does not supersede method:recurrent-looped-transformer / method:smelt)
- Added paper:looped-models-done-right (2610.06833), method:looped-models-done-right, recipe:looped-models-done-right (`code_status: released`; `repo_url: https://github.com/ifm-ai/xllm-loop`). Reverse redirect from compute-matched-moe-looped-pretrain.
- Status active (`sota_for: []`). Huginn-style fixed-point loops; learned depth prior + terminal KV sharing.
- Evidence: 1.6B 3× smaller KV matches fixed-depth full-cache average; prefill distill up to 1.79×; RL saved-state grads 2× (arXiv:2610.06833); verified: true; evidence_level: preprint.
- Scope checks: RLT remains the CED experimental hop (no measurements); SMELT remains MoE looping.

### 2026-10-06 — ingest task:data-constrained-pretrain (dual-active method:repeated-token-worth + method:repetition-count-selection; does not supersede method:olmo-3 / method:moe-data-repetition)
- Added paper:repeated-token-worth (2610.05591) and paper:repetition-count-selection (2610.05126) with methods/recipes (`code_status: none`). New task current_sota lists both; method `sota_for` stays empty.
- Evidence: second epoch nearly as valuable as fresh; ~15 epochs at 127M to ~4 at 2B; consecutive shard replay up to +0.46 bits/byte (2610.05591). 520M Proof-Pile-2 r=8 beats r=16 with fewer tokens (2610.05126); verified: true; evidence_level: preprint.
- Scope checks: OLMo-3 remains the open mix; MoE data-repetition remains the sparsity gotcha.

### 2026-10-06 — ingest method:dga-muon (active on task:llm-pretraining-optimization; does not supersede method:muon2 / method:sf-normuon)
- Added paper:dga-muon (2610.06578), method:dga-muon, recipe:dga-muon (`code_status: none`).
- Status active (`sota_for: []`). Decoupled geometry-aligned scaling; NorMuon adaptivity is mostly orthogonalization geometry.
- Evidence: empirical superiority over NorMuon (abstract; no numeric table) (arXiv:2610.06578); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:clean (active on task:llm-pretraining-optimization; does not supersede method:soap / method:soap-muon-scale / method:muon2)
- Added paper:clean (2610.04204), method:clean, recipe:clean (`code_status: none`). Nyström SOAP + Q-Clean.
- Status active (`sota_for: []`).
- Evidence: Q-Clean >50% optimizer memory vs Muon on LLaMA-1.3B; Clean 26% faster wall-clock to AdamW final quality; 13B on one 80GB GPU (arXiv:2610.04204); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:expertmuon-compass (active on task:llm-pretraining-optimization / task:pretrain-moe-frontier; does not supersede method:muon2 / method:muonclip-kimi-k2)
- Added paper:expertmuon-compass (2610.04140), method:expertmuon-compass, recipe:expertmuon-compass (`code_status: none`).
- Status active (`sota_for: []`). Per-expert Muon step multipliers from update–gradient alignment.
- Evidence: FineWeb-Edu; strongest on blocked multilingual (arXiv:2610.04140); verified: true; evidence_level: preprint.

### 2026-10-06 — ingest method:orca (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:orca (2610.06116), method:orca, recipe:orca (`code_status: none`). Temporary soft-orthogonality then remove.
- Status active (`sota_for: []`).
- Evidence: LLaMA / Qwen3 / fine-grained MoE 130M–8B; lower final val loss than Muon; Muon-relative drop matches or exceeds Muon's vs Adam (arXiv:2610.06116); verified: true; evidence_level: preprint. Do not invent 0.02–0.04 or 60k-vs-100k.

### 2026-10-05 — weekday SOTA sweep (MuonIO, SF-MOPD, LMOPD, Latent-MOPD, RP-OPD, Air-OPD, RC-OPD, AdaStep, FTW, SCAD, Mesh Learning, TACM, LESSER, OPSFT, MetaRubric)
- Fifteen active plug-ins plus four claim-note papers. No current_sota retarget of muon2 / CISPO / VISTA / OPD / Open-MOPD / CANOPY / SLCA-GRPO / CorrGRPO / DARA / RLM / SAO / Miles.
- Window: 2026-10-05 Librarian weekday sweep after PR 37; watermark was 2610.02199 from PR 36. New arXiv 2610.02705, 2610.02324, 2610.02359, 2610.02381, 2610.02781, 2610.02700, 2610.03515, 2610.03223, 2610.03361, 2610.03372, 2610.02835, 2610.02404, 2610.03702, 2609.36659, 2610.02824. Claim notes 2610.03185, 2609.35259, 2610.03529, 2610.02911.

### 2026-10-05 — claim notes paper:opd-gains-collapse / paper:on-policy-or-off-policy / paper:divergence-entropy-distillation / paper:probe-the-harness (no new methods)
- Added paper:opd-gains-collapse (2610.03185) on method:opd. Teacher as implicit reward; masking 4B→Base avg 10.16→13.24. Code HancCui/opd_hacking (`code_status: released`).
- Added paper:on-policy-or-off-policy (2609.35259) on method:opd. KL direction dominates rollout on-policyness. No code.
- Added paper:divergence-entropy-distillation (2610.03529) on method:opd. Forward KL inflates student entropy; reverse KL deflates. Code NicolasZucchet/Entropy-in-distillation (`code_status: released`).
- Added paper:probe-the-harness (2610.02911) on method:cis-rl / method:carm / method:sao. TIS vs SAN ranking reversals in verl. SAN is not a library method. No code.

### 2026-10-05 — ingest method:metarubric (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:draco)
- Added paper:metarubric (2610.02824), method:metarubric, recipe:metarubric (`code_status: released`; `repo_url: https://github.com/metarubric/metarubric`). Reverse redirect for learned rubric rewards.
- Status active (`sota_for: []`). Learns rubric rewards against Vacuous Credit.
- Evidence: Qwen3-4B PubMedQA 78.40 vs GRPO 72.40 (+6.00); Gemma-e2b 72.00 vs 51.60; HealthBench-Hard 4B 13.02 vs 10.56 (arXiv:2610.02824); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains checker coverage; DRACO remains outcome-blind dynamic rubrics.

### 2026-10-05 — ingest method:opsft (active on task:instruct-sft-alignment; does not supersede method:olmo-3 / method:cispo)
- Added paper:opsft (2609.36659), method:opsft, recipe:opsft (`code_status: released`; `repo_url: https://github.com/ssfgunner/OPSFT`). Reverse redirects from instruct-sft-alignment and math-code-rl-dense.
- Status active (`sota_for: []`). Projects SFT onto the on-policy parameter-update direction.
- Evidence: Qwen3-4B DeepMath mean 40.11 vs GRPO 38.96 vs SFT 34.22 (6.4h vs 16.5h); Qwen3-8B 41.67 vs GRPO 40.31 vs SFT 38.41; post-GRPO continue 38.96→41.36 vs SFT drop 36.25 (arXiv:2609.36659); verified: true; evidence_level: preprint.
- Scope checks: OLMo-3 remains instruct default; CISPO remains Pass@1.

### 2026-10-05 — ingest method:lesser (active on task:training-data-attribution; does not supersede method:magic)
- Added paper:lesser (2610.03702), method:lesser, recipe:lesser (`code_status: none`; `repo_url: none found`). Reverse redirect for output-layer-gradient SFT/RL selection.
- Status active (`sota_for: []`). Cheaper gradient features for selection wrappers.
- Evidence: 9.7× SFT / 3.0× RL vs 4-ckpt LESS on Llama-2-7B; Jaccard 0.53 vs random 0.075; same final RL acc as GradAlign (arXiv:2610.03702); verified: true; evidence_level: preprint.
- Scope checks: MAGIC remains peak-LDS first hop.

### 2026-10-05 — ingest method:tacm (active on task:long-context-prompt-offload; does not supersede method:rlm)
- Added paper:tacm (2610.02404), method:tacm, recipe:tacm (`code_status: released`; `repo_url: https://github.com/brycesandlund/infinite-context`). Reverse redirect for trained self-call + range-read harness.
- Status active (`sota_for: []`). 8K context matching a 1M baseline on OOLONG-synth at some lengths.
- Evidence: Qwen3.6-35B-A3B 8K vs GPT-5.4 1M OOLONG-synth 40K 0.535 vs 0.600, 80K 0.561 vs 0.539, 160K 0.464 vs 0.556, 320K 0.470 vs 0.479 (arXiv:2610.02404); verified: true; evidence_level: preprint.
- Scope checks: RLM remains dumped-prompt first hop.

### 2026-10-05 — ingest method:mesh-learning (active on task:math-code-rl-dense; does not supersede method:cispo)
- Added paper:mesh-learning (2610.02835), method:mesh-learning, recipe:mesh-learning (`code_status: released`; `repo_url: https://github.com/Ayanami-0123/Open-Mesh-Learning`). Reverse redirect for catastrophic strategy collapse.
- Status active (`sota_for: []`). Coach Prompting + strategy-balancing regularization.
- Evidence: Qwen3-4B m=4 AIME26 56.7 vs GRPO 43.3; Qwen2.5-7B m=4 AIME26 13.3 vs GRPO 9.2 (arXiv:2610.02835); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1.

### 2026-10-05 — ingest method:scad (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:pivotopd)
- Added paper:scad (2610.03372), method:scad, recipe:scad (`code_status: none`; `repo_url: none found`). Reverse redirect for structured planning/subtask credit.
- Status active (`sota_for: []`). Local-context distillation for long-horizon agents.
- Evidence: Qwen3-4B text Avg 46.10 vs ATOD 41.62 / HiPER 41.49 / FoldGRPO 39.60 (+4.48); multimodal +4.19 (arXiv:2610.03372); verified: true; evidence_level: preprint. ATOD/HiPER are paper baselines, not library methods.
- Scope checks: CANOPY remains checker coverage; PivotOPD remains pivotal-mistake OPD.

### 2026-10-05 — ingest method:ftw (active on task:agentic-async-rl; does not supersede method:sao)
- Added paper:ftw (2610.03361), method:ftw, recipe:ftw (`code_status: none`; `repo_url: none found`). Reverse redirect for CEM-style critic-free RFT from replay.
- Status active (`sota_for: []`). NeurIPS 2026. Use when group rollouts are impractical.
- Evidence: Search-R1 Qwen2.5-3B-Instruct FTW-K1-C4 35.46±0.15 vs GRPO 33.6 vs PPO 32.5; Sokoban is curves only (arXiv:2610.03361); verified: true; evidence_level: peer-reviewed.
- Scope checks: SAO remains async straggler replay.

### 2026-10-05 — ingest method:adastep (active on task:tool-agent-segment-credit; does not supersede method:slca-grpo / method:canopy)
- Added paper:adastep (2610.03223), method:adastep, recipe:adastep (`code_status: none`; `repo_url: none found`). Reverse redirects from tool-agent-segment-credit and outcome-only-long-horizon-agent-rl.
- Status active (`sota_for: []`). Per-state shrinkage of step-level advantage.
- Evidence: Qwen3-4B 93.01/86.58/88.76/80.27/48.70 vs GiGPO 88.02/83.07/87.34/78.28/46.67; Qwen3-1.7B Δ vs GiGPO +2.60/+1.73/+0.75/+0.66/+9.36 (arXiv:2610.03223); verified: true; evidence_level: preprint. GiGPO is a paper baseline, not a library method.
- Scope checks: SLCA-GRPO remains segment-credit first hop; CANOPY remains checker coverage.

### 2026-10-05 — ingest method:rc-opd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:oasis)
- Added paper:rc-opd (2610.03515), method:rc-opd, recipe:rc-opd (`code_status: released`; `repo_url: https://github.com/Starrylay/RC-OPD`). Reverse redirect for root-cause-guided OPD.
- Status active (`sota_for: []`). Diagnoses the student's own failed reasoning then differentiates prefix/error distillation.
- Evidence: Table 1 Avg@4 Qwen3-1.7B/4B/8B 44.17/66.11/66.94 vs OPSD 40.28/62.50/63.33; 8B AIME25 76.67 vs OPSD 64.17 (arXiv:2610.03515); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains privileged-OPSD SOTA (64.8→66.9 bake-off unchanged).

### 2026-10-05 — ingest method:air-opd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:oasis)
- Added paper:air-opd (2610.02700), method:air-opd, recipe:air-opd (`code_status: none`; `repo_url: none found`). Reverse redirect for adaptive iterative error-to-repair OPSD.
- Status active (`sota_for: []`). Iterates error-specific repair guidance.
- Evidence: Qwen3-4B Math Avg External-G 66.7 / Self-G 65.8 vs OPSD 63.1 / GRPO 62.3 / base 61.2; 8B 67.4 / 66.9 vs OPSD 64.7 (arXiv:2610.02700); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains first hop; OASIS remains scale-collapse scaffolds.

### 2026-10-05 — ingest method:rp-opd (active on task:student-distillation; does not supersede method:opd / method:opd-then-rlvr)
- Added paper:rp-opd (2610.02781), method:rp-opd, recipe:rp-opd (`code_status: none`; `repo_url: none found`). Reverse redirects from student-distillation; do_not_use_for on opd-then-rlvr.
- Status active (`sota_for: []`). NeurIPS 2026. Rubric-privileged OPD warm start then rubric RL.
- Evidence: Qwen2.5-7B HealthBench/ResearchQA/RubricHub 0.673/0.797/0.829 vs SFT+RL 0.607/0.721/0.815; 3B 0.632/0.776/0.735; Llama-3.1-8B HealthBench 0.634 vs 0.526 (arXiv:2610.02781); verified: true; evidence_level: peer-reviewed.
- Scope checks: OPD remains matching distillation; OPD-then-RLVR remains verifiable OPD then labeled RLVR.

### 2026-10-05 — ingest method:latent-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:latent-mopd (2610.02381), method:latent-mopd, recipe:latent-mopd (`code_status: released`; `repo_url: https://github.com/fangzy96/Latent-MOPD`). Reverse redirect for hidden-state multi-teacher OPD.
- Status active (`sota_for: []`). Representation-level specialist matching.
- Evidence: same-family 1.5B last-3 Norm 1.05 vs token-only 0.90 vs uniform 0.79; GYM 52.4 / BBH 66.3 / AIME24 50.8 vs 51.8/65.4/46.0; cross-family last-1 Linear Norm 0.26 vs 0.16 (arXiv:2610.02381); verified: true; evidence_level: preprint.
- Scope checks: Open-MOPD remains token-share / gap-aware budget.

### 2026-10-05 — ingest method:lmopd (active on task:student-distillation; does not supersede method:open-mopd / method:corrgrpo / method:dara)
- Added paper:lmopd (2610.02359), method:lmopd, recipe:lmopd (`code_status: none`; `repo_url: none found`). Reverse redirects from student-distillation and multi-reward-rlvr.
- Status active (`sota_for: []`). Lexicographic priority among reward-specialist teachers.
- Evidence: 30B-A3B two-expert retained-gain pass@1 102.9 / RQ 103.3 / Conc 46.9 avg 84.4 vs Rewarded Soup 67.1 / GDPO(25,1,1) 18.9; four-expert avg 39.6 vs gated RLVR 34.4; raw pass@1 0.7450 vs base 0.7109 (arXiv:2610.02359); verified: true; evidence_level: preprint. GDPO is prior art, not a library method.
- Scope checks: Open-MOPD remains multi-teacher default; CorrGRPO/DARA remain scalarized multi-reward RL.

### 2026-10-05 — ingest method:sf-mopd (active on task:student-distillation; does not supersede method:open-mopd)
- Added paper:sf-mopd (2610.02324), method:sf-mopd, recipe:sf-mopd (`code_status: none`; `repo_url: none found`). Reverse redirect for slow/fast EMA student coupling.
- Status active (`sota_for: []`). Capability preservation in multi-teacher OPD.
- Evidence: Qwen3-VL All Avg 8B 67.7 vs MOPD 65.5 vs Open-MOPD 64.2; 4B 64.8 vs 63.6; 2B 54.2 vs 53.3 (arXiv:2610.02324); verified: true; evidence_level: preprint. Paper Open-MOPD 64.2 is not the library 83.4% bake-off.
- Scope checks: Open-MOPD remains token-share / gap-aware budget.

### 2026-10-05 — ingest method:muonio (active on task:llm-pretraining-optimization; does not supersede method:muon2)
- Added paper:muonio (2610.02705), method:muonio, recipe:muonio (`code_status: none`; `repo_url: none found`). Reverse redirects from llm-pretraining-optimization and pretrain-dense-7b.
- Status active (`sota_for: []`). Muon-style \(1\to 2\) embeddings and \(2\to\infty\) LM head instead of AdamW.
- Evidence: C4 val PPL 60M/130M/1B 28.366/23.617/14.374 vs Muon Tuned 28.502/24.238/14.527; Polar Express IO 1B 14.160 vs PE Tuned 14.361; I/O FLOPs 7Vd+3V vs AdamW 13Vd; state Vd vs 2Vd (arXiv:2610.02705); verified: true; evidence_level: preprint.
- Scope checks: Muon2 remains the hidden-layer / 7B default.

### 2026-10-03 — ingest method:sampling-sft (active on task:math-code-rl-dense; does not supersede method:cispo / method:vista)
- Added paper:sampling-sft (2610.02140), method:sampling-sft, recipe:sampling-sft (`code_status: none`; `repo_url: none found`; project https://aakaran.github.io/finetuning_with_sampling/). Reverse redirects from math-code-rl-dense and privileged-teacher-opsd.
- Status active (`sota_for: []`). MCMC / Metropolis–Hastings projection sampling rewrites off-policy expert traces toward the base model, then ordinary SFT. Vanilla SFT still loses to GRPO; do not headline “SFT beats GRPO.” Sampling SFT then GRPO is best in the math table.
- Evidence: Qwen2.5-3B MATH(3,4,5) 0.495 vs GRPO 0.457 vs UFT 0.470 vs vanilla SFT 0.243 vs base 0.315; MATH500 0.582 vs GRPO 0.313; Sampling SFT+RL 0.545 / 0.652. Chemistry 0.660 vs OPSD 0.618. Medical 0.458 vs OPSD 0.466, prior avg 0.516 vs 0.501 (arXiv:2610.02140); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; VISTA remains privileged-teacher OPSD; OPD remains matching distillation.

### 2026-10-03 — ingest task:zero-natural-data-self-play-pretrain (experimental first hop method:self-play-pretraining; does not supersede method:j-zero)
- Added task:zero-natural-data-self-play-pretrain, paper:self-play-pretraining (2609.30063), method:self-play-pretraining (`status: experimental`, `sota_for: []`, listed in the new task `current_sota`), recipe:self-play-pretraining (`code_status: released`; `repo_url: https://github.com/nourya-aliz/self_play_pretraining`). Reverse redirects from data-free-self-evolution, open-data-recipe, llm-pretraining-optimization, pretrain-dense-7b, teacher-free-on-policy-self-adaptation.
- Title confirmed from arXiv: “Self-Play Pretraining with Zero Data.” This is pretraining from random init with zero natural text (UTM generator + byte NTP), not a J-Zero post-train sibling, so it gets its own task rather than an active plug-in on task:data-free-self-evolution. J-Zero `current_sota` is unchanged.
- Evidence: DCLM exponent b=0.123 vs literature 0.048–0.099; CIFAR-10 image bytes b=0.145; Fibonacci discovery round 512 vs E[first]>53,000; 24.4M warm start ESC-50 320M vs 496M, CIFAR-10 421M vs 588M (arXiv:2609.30063); verified: true; evidence_level: preprint. Scale <25M.
- Scope checks: J-Zero remains post-train Challenger–Solver–Judge; SYNTH remains Wikipedia-seeded synthetic pretrain; OLMo-3 remains the open mix; OPSA remains unlabeled-prompt self-adaptation.

### 2026-10-03 — ingest task:synthetic-single-stage-pretrain (first hop method:synth; does not supersede method:olmo-3 / method:muon2)
- Added task:synthetic-single-stage-pretrain, paper:synth (2609.37891), method:synth (`status: sota`, `sota_for: [task:synthetic-single-stage-pretrain]`), recipe:synth (`code_status: partial`; dataset `PleIAs/SYNTH` / `SYNTH-Initiative/SYNTH`; HF `PleIAs/Baguettotron` is the 321M/200B card, not the 594M FActScore run). Reverse redirects from open-data-recipe, llm-pretraining-optimization, pretrain-dense-7b.
- Seed-grounded synthetic pretraining (58,698 Wikipedia articles + Wikibooks), not self-play and not a Dolma-3 replacement. No separate SFT/RL. Distinct from `method:hive-synth`.
- Evidence: Baguettotron-600M (594M, 158B tokens) Table 1 S/(S+C) 79.3%±2.1 / macro 41.7%±2.2 vs Qwen3-0.6B 65.7%/31.6% (~36T) and Phi-4-mini 77.4%/29.5% (~5T); iso-compute +16–17 MC / +11–14 open-ended vs FineWiki/FinePDFs-Edu; TeleQnA 41.6→56.7, 3GPP FactScore 21.5→38.8; held-out abstain 67% vs 20% in-seed (arXiv:2609.37891); verified: true; evidence_level: preprint.
- Scope checks: OLMo-3 remains the open mix; Muon2 remains the ~7B optimizer; Puro-2B remains consumer-GPU open-mix ~2B. Locked method files were not edited.

### 2026-10-02 — weekday SOTA sweep (CorrGRPO, DARA, TACO, Where-OPD, ActiveSaddler, CARM, N-OPSD)
- Seven active plug-ins plus new `task:multi-reward-rlvr` (dual-active CorrGRPO + DARA). No current_sota retarget of CISPO / VISTA / muon2 / omp2-harness / SCALE / Miles / SAPO / ES-reasoning / NeoHorse-1 / Vision-RL2.
- Window: 2026-10-02 Librarian weekday sweep after PR 35 watermark 2609.40285. New arXiv 2609.36820, 2610.00574, 2610.02199, 2610.02117, 2610.00906, 2610.02039, 2609.39687. Optional claim notes: Sharpening Tax 2610.01509, OPD same-family scaling 2609.32722.

### 2026-10-02 — ingest task:multi-reward-rlvr (dual-active method:corrgrpo + method:dara; does not supersede method:cispo)
- Added task:multi-reward-rlvr with current_sota CorrGRPO + DARA (methods stay `status: active`, `sota_for: []`). Reverse redirects from math-code-rl-dense / math-code-rl-moe.
- No head-to-head. CorrGRPO Pearson-normalizes summed GRPO covariances; DARA inverse-sqrt density on GDPO-style advantages. GDPO is prior art, not a library node.

### 2026-10-02 — ingest method:corrgrpo (active on task:multi-reward-rlvr; does not supersede method:cispo)
- Added paper:corrgrpo (2609.36820), method:corrgrpo, recipe:corrgrpo (`code_status: released`; `repo_url: https://github.com/HKUST-KnowComp/CorrGRPO`). Reverse redirect for Pearson-normalize multi-reward GRPO covariances.
- Status active (`sota_for: []`). Dual-active first hop with DARA. Plug-in mention on math-code-rl-dense / GRPO family.
- Evidence: Qwen2.5-Coder-7B-Instruct coding Avg Pass@1 51.49 vs GRPO 47.28 / GDPO 48.88 / base 47.64 (arXiv:2609.36820); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; DARA remains density-energy; SAPO remains MoE/VL; CARM remains off-policy sequence masking.

### 2026-10-02 — ingest method:dara (active on task:multi-reward-rlvr; does not supersede method:cispo / method:corrgrpo)
- Added paper:dara (2610.00574), method:dara, recipe:dara (`code_status: released`; `repo_url: https://github.com/zhaihaotian/DARA`). Reverse redirect for density-aware multi-reward aggregation.
- Status active (`sota_for: []`). Dual-active first hop with CorrGRPO. Default DARA-Asym.
- Evidence: up to 26% fewer steps to high tool-format compliance / 65% fewer steps to near-saturated math length compliance vs GDPO (arXiv:2610.00574); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; CorrGRPO remains Pearson scale; GDPO is not a library method.

### 2026-10-02 — ingest method:taco (active on task:full-param-memory-efficient-pretrain; does not supersede method:scale / method:muon2)
- Added paper:taco (2610.02199), method:taco, recipe:taco (`code_status: released`; `repo_url: https://github.com/Jichao2357/TACO_optimizer`). Reverse redirects from full-param-memory-efficient-pretrain and llm-pretraining-optimization for ternary column-wise one-sparse FT.
- Status active (`sota_for: []`). FT-axis plug-in beside SCALE. Not a pretrain-from-scratch recipe.
- Evidence: OPT-13B SST-2 94.22% at 27.5 GB peak / 0.16 GB optimizer state vs AdamW8bit 80.6 / 27.7 GB (174× state, 2.9× peak); OPT-30B / Qwen3-32B fit on one 80 GB H100 (arXiv:2610.02199); verified: true; evidence_level: preprint.
- Scope checks: SCALE remains the subspace first hop; Muon2 remains the ~7B pretrain optimizer; Quartet-II remains FP4 hardware; lr-matters-lora remains quality LoRA.

### 2026-10-02 — ingest method:where-opd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:oasis / method:vision-rl2)
- Added paper:where-opd (2610.02117), method:where-opd, recipe:where-opd (`code_status: released`; `repo_url: https://github.com/sirkosophia/Where-OPD`). Reverse redirects from privileged-teacher-opsd and mllm-finegrained-perception-rl for textual spatial-hint MLLM OPSD.
- Status active (`sota_for: []`). Teacher gets object/coord hints from synthetic scenes; student sees the same image.
- Evidence: Qwen3.5-4B real-world avg +3.23; ChartQA / EvoChart +7.20 / +10.11 (arXiv:2610.02117); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains text-math privileged-OPSD SOTA; Vision-RL2 remains region-level RL; OASIS remains scale-collapse scaffolds; u-OPSD remains no-GT.

### 2026-10-02 — ingest method:activesaddler (active on task:agent-harness-runtime; does not supersede method:omp2-harness / method:rrsi / method:aide2)
- Added paper:activesaddler (2610.00906), method:activesaddler, recipe:activesaddler (`code_status: released`; `repo_url: https://github.com/microsoft/AutoSaddler`). Reverse redirects from agent-harness-runtime and agentic-rsi-routing-posttrain for harness curriculum as a non-stationary bandit.
- Status active (`sota_for: []`). Curriculum dimension; harness-update operator unchanged.
- Evidence: GAIA2 +4.4 pp / Terminal-Bench 2.0 +7.5 pp vs the same optimizer with a frozen scenario order (arXiv:2610.00906); verified: true; evidence_level: preprint.
- Scope checks: omp2 remains the kernel; RRSI remains frozen-backbone RSI; AIDE2 remains recursive rewrite; Harness-Zero remains distill-into-weights; NeoHorse-1 remains routing-guided weight post-train.

### 2026-10-02 — ingest method:carm (active on task:frontier-rl-posttrain-stack; does not supersede method:cispo / method:cis-rl / method:miles)
- Added paper:carm (2610.02039), method:carm, recipe:carm (`code_status: none`; `repo_url: none found`). Reverse redirects from frontier-rl-posttrain-stack, math-code-rl-dense, and math-code-rl-moe for cancellation-aware off-policy sequence masking.
- Status active (`sota_for: []`). Averages absolute token log-ratios before the threshold. Token PPO/GRPO clipping unchanged.
- Evidence: math mean@16 up to +3.13 pp vs GeoMean; four-code pass@1 +2.88 pp vs strongest baseline (arXiv:2610.02039); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; CIS-RL remains per-token train–infer IS; Miles remains the engine; SAPO remains MoE/VL.

### 2026-10-02 — ingest method:n-opsd (active on task:privileged-teacher-opsd; does not supersede method:vista / method:oasis / method:dce-srcl)
- Added paper:n-opsd (2609.39687), method:n-opsd, recipe:n-opsd (`code_status: none`; `repo_url: none found`). Reverse redirect for neighborhood-expert privileged OPSD.
- Status active (`sota_for: []`). Offline greedy frozen perturbation pool; online MaxPeak + quantile routing.
- Evidence: Avg@12 +2.75 / +1.67 / +1.94 vs OPSD on Qwen3-1.7B/4B/8B, three independent runs (arXiv:2609.39687); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains first hop (64.8→66.9 bake-off unchanged); OASIS remains scaffolds; DCE+SRCL remains co-evolution; u-OPSD remains no-GT.

### 2026-10-02 — claim notes paper:sharpening-tax / paper:opd-same-family-scaling (no new methods)
- Added paper:sharpening-tax (2610.01509) on method:es-reasoning / method:cispo / task:passk-reasoning-coverage. Coverage diagnostic; PTGS is not a library method.
- Added paper:opd-same-family-scaling (2609.32722) on method:opd. Early useful-transfer linear in \(\sqrt{\mathrm{KL}}\); peak gold score saturates near student scale.

### 2026-10-01 — weekday SOTA sweep (SCOUT, PivotOPD, OASIS, LSD, HDL, RIDE, DuoOPD, ActFirst-OPD)
- Eight active plug-ins. No new task. No current_sota retarget of OPD / Open-MOPD / VISTA / CISPO / Miles / CANOPY / mini-SWE-agent / SAPO / VeriGate / u-OPSD / TrOPD / GRAFT / PMOPD.
- Window: 2026-10-01 Librarian weekday sweep after PR 34 watermark 2609.37868. New arXiv 2609.38360, 2609.40285, 2609.37915, 2609.38854, 2609.36864, 2609.36484, 2609.33711, 2609.36608. HDL 2609.36864 was SKIP on 2026-09-30 and is ingested here.

### 2026-10-01 — ingest method:scout (active on task:student-distillation; does not supersede method:opd / method:tropd)
- Added paper:scout (2609.38360), method:scout, recipe:scout (`code_status: none`; `repo_url: none found`). Reverse redirect for adapting the OPD teacher on student prefixes / off-policy teacher.
- Status active (`sota_for: []`). Keeps student reverse-KL OPD; periodically RL-adapts the teacher on student-generated prefixes. Complementary to TrOPD / SAKI student-side gating.
- Evidence: +1.2–2.6 math / +3.1 code (56.6→59.7) over frozen-teacher OPD (arXiv:2609.38360); verified: true; evidence_level: preprint.
- Scope checks: OPD remains frozen-teacher matching; TrOPD remains student-side trust-region; SAKI remains coupling-routed frozen-teacher modes; VISTA remains privileged-OPSD.

### 2026-10-01 — ingest method:pivotopd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:opd)
- Added paper:pivotopd (2609.40285), method:pivotopd, recipe:pivotopd (`code_status: announced`; project https://research.nvidia.com/labs/lpr/pivotopd/). Reverse redirect for multi-turn agent OPD at pivotal early mistakes. Soft SWE-Bench Verified mention on task:software-engineering-agent-harness.
- Status active (`sota_for: []`). Reverse-KL prevent + forward-KL recovery at teacher-named pivotal turns.
- Evidence: strongest average on ALFWorld/WebShop/Search-QA; ALFWorld +5.5 vs strongest of 13 baselines (Qwen3-1.7B); +3.2 SWE-Bench Verified vs OPD +0.2 (arXiv:2609.40285); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains AppWorld TGC; OPD remains matching; mini-SWE-agent remains the harness. SWE +3.2 is distill transfer, not a loop ranking.

### 2026-10-01 — ingest method:oasis (active on task:privileged-teacher-opsd; does not supersede method:vista / method:u-opsd)
- Added paper:oasis (2609.37915), method:oasis, recipe:oasis (`code_status: none`; `repo_url: none found`). Reverse redirect for privileged OPSD gains collapsing at scale / verified on-policy scaffolds.
- Status active (`sota_for: []`). Supervise shortest verified on-policy scaffolds; teacher context is another same-problem rollout (answer labels only).
- Evidence: vs base +3.2 to +3.8 at 1.7B/4B/8B while OPSD vs base collapses +3.05 / +1.98 / +0.14; OASIS vs OPSD +3.05 at 8B (arXiv:2609.37915); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains privileged-OPSD SOTA. Not a VISTA bake-off (64.8→66.9) retarget. u-OPSD remains unlabeled/no-GT.

### 2026-10-01 — ingest method:lsd (active on task:math-code-rl-dense; does not supersede method:cispo / method:miles)
- Added paper:lsd (2609.38854), method:lsd, recipe:lsd (`code_status: none`; `repo_url: none found`). Reverse redirects from math-code-rl-dense and frontier-rl-posttrain-stack for length-scaling tax / EMA OPD on solved groups.
- Status active (`sota_for: []`). Route solved prompt groups to on-policy distillation against an EMA of the online policy; keep RLVR on unsolved groups.
- Evidence: single-turn LST 19.0%→−3.7%; agentic LST 31.4%→13.7% without sacrificing accuracy (arXiv:2609.38854); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; Miles remains the engine; When2Think remains offline Think/NoThink IDAC.

### 2026-10-01 — ingest method:hdl (active on task:math-code-rl-dense; does not supersede method:cispo / method:graft)
- Added paper:hdl (2609.36864), method:hdl, recipe:hdl (`code_status: none`; slime host `https://github.com/THUDM/slime`). Reverse redirects from math-code-rl-dense and outcome-only-long-horizon-agent-rl for hindsight-divergence prefix reuse.
- Status active (`sota_for: []`). Branch GRPO groups at hindsight logp-change positions; reuse prefixes, train suffixes. Previously SKIP on 2026-09-30.
- Evidence: up to 2.5× fewer tokens / 1.8× faster rollouts vs GRPO; agent gains including ScienceWorld up to +12.5 (arXiv:2609.36864); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; GRAFT remains peer all-fail salvage; CANOPY remains AppWorld TGC. GRPO stays retired as Pass@1.

### 2026-10-01 — ingest method:ride (active on task:student-distillation; does not supersede method:opd / method:s2d-opd)
- Added paper:ride (2609.36484), method:ride, recipe:ride (`code_status: released`; `repo_url: https://github.com/xixixixixxxx/RIDE`). Reverse redirect for distilling RL gains via representation residuals rather than logits.
- Status active (`sota_for: []`). Layerwise hidden-state residual extrapolation from frozen RL teacher vs pre-RL reference. Same-init required.
- Evidence: only RIDE's mean meets or exceeds the RL teacher across four base/RL-teacher pairs on AIME24/AIME25/AIMO Avg@16; output-space extrapolation stays below the teacher (arXiv:2609.36484); verified: true; evidence_level: preprint.
- Scope checks: OPD remains reverse-KL matching; S2D-OPD remains Direct-OPD JSD keep-mask; OPRD remains reverse distill.

### 2026-10-01 — ingest method:duoopd (active on task:student-distillation; does not supersede method:open-mopd / method:pmopd)
- Added paper:duoopd (2609.33711), method:duoopd, recipe:duoopd (`code_status: released`; `repo_url: https://github.com/YongYuanDeAo/DuoOPD`). Reverse redirect for multi-task OPD when the teacher can be wrong on some tasks.
- Status active (`sota_for: []`). One teacher; student outcome sets direction, joint teacher–student outcome sets support. Not Open-MOPD token-share.
- Evidence: Qwen3 / Llama mean macro +2.58 / +5.98 vs OPD (arXiv:2609.33711); verified: true; evidence_level: preprint.
- Scope checks: Open-MOPD remains multi-teacher default; PMOPD remains subspace cycling; OPD remains matching; OPDVR remains student-only ReLU gate.

### 2026-10-01 — ingest method:actfirst-opd (active on task:outcome-only-long-horizon-agent-rl; does not supersede method:canopy / method:opd)
- Added paper:actfirst-opd (2609.36608), method:actfirst-opd, recipe:actfirst-opd (`code_status: announced`; `repo_url: https://anonymous.4open.science/r/ActFirst-OPD`). Reverse redirect for act-first / reason-later multi-turn OPD.
- Status active (`sota_for: []`). Inverse-dynamics acting from reference next observations; async full think-then-act reverse-KL distill.
- Evidence: 2.3× / 1.8× / 4.9× wall-clock vs Vanilla OPD on ALFWorld / WebShop / ScienceWorld; 8/9 settings match or beat compared OPD baselines (arXiv:2609.36608); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains AppWorld TGC; OPD remains matching; PivotOPD remains pivotal-mistake prevent/recover.

### 2026-09-30 — weekday SOTA sweep (DN-MOPD, CIS-RL, LSPD, EAPO, SAKI, GRAFT, PMOPD)
- MUST 1–4 plus in-scope 5–7. No new task. No current_sota retarget of OPD / Open-MOPD / VISTA / lr-matters-lora / CISPO / Miles / SAPO / VeriGate.
- Window: 2026-09-30 Librarian weekday sweep after PR 33 watermark 2609.31600. New arXiv 2609.35347, 2609.32444, 2609.35505, 2609.33781, 2609.36601, 2609.37868, 2609.34605. SKIP HDL 2609.36864, KL-free OPD 2609.33791.

### 2026-09-30 — ingest method:dn-mopd (active on task:student-distillation; does not supersede method:open-mopd / method:mopd-router)
- Added paper:dn-mopd (2609.35347), method:dn-mopd, recipe:dn-mopd (`code_status: released`; `repo_url: https://github.com/LiXin97/DN-MOPD`). Reverse redirect from student-distillation for domain-feedback-scale calibration of labeled MOPD advantages.
- Status active (`sota_for: []`). Keeps label routing; rescales each domain's OPD advantages by batch log-ratio std (clip 0.25–4). IF log-ratios 2.3–4.4× pooled; 94% of 4B combined gradient.
- Evidence: Qwen3.5 9B/4B/2B six-task Total 59.6/52.5/29.0 vs label MOPD 58.4/50.3/26.6; 16K +1.17–2.36, 8K +2.47–3.08 (arXiv:2609.35347); verified: true; evidence_level: preprint.
- Scope checks: Open-MOPD remains multi-teacher default; MOPD-Router remains unlabeled token routing; OPD remains single-teacher.

### 2026-09-30 — ingest method:cis-rl (active on task:math-code-rl-moe; does not supersede method:cispo / method:sapo / method:miles)
- Added paper:cis-rl (2609.32444), method:cis-rl, recipe:cis-rl (`code_status: released`; `repo_url: https://github.com/kzhao5/CIS-RL`). Reverse redirects from math-code-rl-dense / math-code-rl-moe / frontier-rl-posttrain-stack for MoE train–infer mismatch.
- Status active (`sota_for: []`). Truncates log-odds displacement, mapping to confidence-dependent cap \(k\le 1+\lambda(1-p)\). Slug `cis-rl` avoids CISPO collision.
- Evidence: Qwen1.5-MoE 5-bench avg 34.78 vs IcePop 34.18 / TIS 31.40; Qwen3-30B-A3B 69.88 vs IcePop 68.99 / GSPO 69.23 (arXiv:2609.32444); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SAPO remains MoE/VL loss; Miles remains the engine; GAPO remains scarcity clip width.

### 2026-09-30 — ingest method:lspd (active on task:student-distillation; does not supersede method:opd)
- Added paper:lspd (2609.35505), method:lspd, recipe:lspd (`code_status: released`; `repo_url: https://github.com/UNCSciML/LSPD`). Reverse redirect for sample-efficient / off-policy OPD.
- Status active (`sota_for: []`). Reverse-KL OPD as KL-regularized RL; Huber quadratic student–teacher logp matching + entropy; LSPD-RB replay.
- Evidence: Avg@16 31.60 (+1.59 vs baselines); LSPD-RB 31.51 Avg@16 / 54.86 Pass@16 at ~10 steps / ~25% rollouts (arXiv:2609.35505); verified: true; evidence_level: preprint.
- Scope checks: OPD remains matching default; Open-MOPD remains multi-teacher; CISPO remains Pass@1.

### 2026-09-30 — ingest method:eapo (active on task:math-code-rl-dense; does not supersede method:cispo / method:cliff)
- Added paper:eapo (2609.33781), method:eapo, recipe:eapo (`code_status: released`; `repo_url: https://github.com/wgcyeo/EAPO`; project https://eapo-explore.github.io). Reverse redirect for asymmetric entropy×sign exploration credit.
- Status active (`sota_for: []`). Reinforce high-entropy tokens on success, penalize low-entropy on failure; no auxiliary model.
- Evidence: Qwen3-4B-Base mean Avg@32 31.0 (+5.6 vs EntropyAdv); 8B-Base 34.0 (+4.3 vs 80/20) (arXiv:2609.33781); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; Cliff remains first-mistake teacher credit; VeriGate remains PRM gating.

### 2026-09-30 — ingest method:saki (active on task:student-distillation; does not supersede method:opd / method:tropd / method:routeopd)
- Added paper:saki (2609.36601), method:saki, recipe:saki (`code_status: none`; `repo_url: none found`). Reverse redirect for maximal-coupling-routed teacher supervision.
- Status active (`sota_for: []`). TRB + maximal coupling: accept keeps reverse-KL, correction is teacher top-1 NLL. Meituan / KTH.
- Evidence: 1.7B Mean@8/Pass@8 29.0/47.5 vs TRB 27.9/44.6; 4.22× speculative throughput (arXiv:2609.36601); verified: true; evidence_level: preprint.
- Scope checks: OPD remains student-rollout matching; TrOPD remains update trust-region; RouteOPD remains log-odds transport.

### 2026-09-30 — ingest method:graft (active on task:math-code-rl-dense; does not supersede method:cispo / method:verigate / method:miles)
- Added paper:graft (2609.37868), method:graft, recipe:graft (`code_status: none`; `repo_url: none found`). Reverse redirects from math-code-rl-dense and all-zero-verifier-groups for peer all-fail salvage.
- Status active (`sota_for: []`). Replace receiver all-fail groups with mixed peer groups; source advantages + compatibility / token IS clip. Distinct from VeriGate.
- Evidence: +2.1 avg over GRPO n=8 (SmolLM3 32.60→37.06; Qwen3-1.7B 31.20→33.44); stored peer +1.8 (arXiv:2609.37868); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; VeriGate remains PRM gating; Miles remains the engine.

### 2026-09-30 — ingest method:pmopd (active on task:student-distillation; does not supersede method:open-mopd / method:dn-mopd)
- Added paper:pmopd (2609.34605), method:pmopd, recipe:pmopd (`code_status: none`; `repo_url: none found`). Reverse redirect for multi-teacher OPD subspace protection / cycling.
- Status active (`sota_for: []`). Dual projection of gradients and Adafactor updates out of protected task SVD bases; conflict probe + cycling. Ant Group.
- Evidence: Qwen2.5-7B 66.97 vs MOPD 64.43 (+2.54) vs paper Open-MOPD 63.54; Llama-3.1-8B 41.04 vs 38.95 (arXiv:2609.34605); verified: true; evidence_level: preprint.
- Scope checks: Open-MOPD remains multi-teacher default. Paper Open-MOPD 63.54 is NOT the library 83.4% headroom-recovery bake-off. DN-MOPD remains domain-scale calibration.

### 2026-09-28 — weekday SOTA sweep (MOPD-Router, DCE+SRCL, READ)
- MUST 1–3. One new task (`task:lora-skill-composition`). No current_sota retarget of CISPO / CANOPY / SAO / OPD / Open-MOPD / VISTA / omp2-harness / TTPO / Miles / ACE / BPCO / CodeMidas / DiffusionOPSD / Self-OPD / mini-SWE-agent / Muon2 / NeoHorse-1 / Claude computer-use / RecreationWorld / Harness-Zero / Jev-Mem / RRSI / IER-OPD / Critical-State RL / PACT / JitMem / VHD-Play / RewardVerse / BPO / ACLArena / Category-Aware SWE / AIDE2 / Rufus-Air / LastOPD / SLCA-GRPO / S2D-OPD / lr-matters-lora / AQLoRA-Q.
- Window: America/Denver 2026-09-28 Librarian weekday sweep. New arXiv 2609.30837, 2609.30652, 2609.31600.

### 2026-09-28 — ingest method:mopd-router (active on task:student-distillation; does not supersede method:open-mopd / method:opd / method:s2d-opd / method:cal-opd / method:ier-opd / method:lastopd)
- Added paper:mopd-router (2609.30837), method:mopd-router, recipe:mopd-router (`code_status: released`; `repo_url: https://github.com/TURLEing/MOPD-Router`; verl/, benchmarks/, run.sh). Reverse redirect from Open-MOPD for token-level ExpertAlign routing over unlabeled multi-teacher pools; reverse from mopd-router back to Open-MOPD for gap-aware budget / token-share balancing defaults.
- Status active (`sota_for: []`). Token-level routing over the full teacher pool (no domain labels, no separate router train). ExpertAlign scores whether a teacher's local correction expresses that teacher's post-train specialty. SJTU / GAIR / Alibaba.
- Evidence: unlabeled mixtures +5.88 / +12.3% overall vs Mean aggregation; labeled +3.95 / +7.8% vs standard MOPD without using domain labels; strong-to-weak + same-size (arXiv:2609.30837); verified: true; evidence_level: preprint.
- Scope checks: Open-MOPD remains multi-teacher default; OPD remains single-teacher; S2D-OPD / Cal-OPD / IER-OPD / LastOPD remain their own axes.

### 2026-09-28 — ingest method:dce-srcl (active on task:privileged-teacher-opsd; does not supersede method:vista)
- Added paper:dce-srcl (2609.30652), method:dce-srcl, recipe:dce-srcl (`code_status: none`; `repo_url: none found`; reproducibility promised, no public repo as of 2026-09-28). Reverse redirect from privileged-teacher-opsd for DCE co-evolution + SRCL concise rewrites.
- Status active (`sota_for: []`). Dynamic Co-Evolution lets the privileged teacher co-evolve with the student (attacks frozen privileged-teacher OPSD); SRCL adds shorter verified rewrites of on-policy responses. Meta AI / UCR.
- Evidence: Qwen3-8B 65.97% Average@12 on four math contests; +35.62 pp vs their OPSD baseline (~30%); −7.80% mean output length vs DCE alone (arXiv:2609.30652); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains privileged-OPSD SOTA. This paper's OPSD baseline is NOT comparable to the library VISTA bake-off (~64.8→66.9). Bake before any future retarget. OPD / Self-OPD / LastOPD / S2D-OPD / Open-MOPD remain their own axes.

### 2026-09-28 — ingest method:read-lora (new task:lora-skill-composition; does not supersede method:lr-matters-lora / method:aqlora-q)
- Added paper:read-lora (2609.31600), method:read-lora, recipe:read-lora (`code_status: none`; no code in paper), task:lora-skill-composition. New task first hop; method status active with `sota_for: [task:lora-skill-composition]`. Reverse redirects from task:parameter-efficient-fine-tuning / task:lora-quality-tuning when stacking independently trained adapters / sequential skill add.
- Status active. Canonicalize LoRA factors + read-only coupling (new skill may read old input subspaces, must not write old output subspaces); fold into base weights. No routing / no inference overhead.
- Evidence: Llama-3.2-3B SuperGLUE 0.783 vs 0.605 strongest published same-adapter baseline; Domain 0.887 vs 0.846; Qwen3-4B GLUE 0.838 vs 0.775; shared 32-lineage mean lift +0.073 (95% CI +0.047–+0.101) (arXiv:2609.31600); verified: true; evidence_level: preprint.
- Scope checks: lr-matters-lora remains 24GB quality; AQLoRA-Q remains 4-bit PEFT. No locked current_sota retarget.

### 2026-09-25 — weekday SOTA sweep (Rufus-Air, LastOPD, SLCA-GRPO, S2D-OPD)
- MUST 1–4. One new task (`task:tool-agent-segment-credit`). No current_sota retarget of Miles / OPD / Open-MOPD / CISPO / CANOPY / SAO / ACE / omp2 / TTPO / FoldGRPO / PACT / Cal-OPD / IER-OPD.
- Window: America/Denver 2026-09-25 Librarian weekday sweep after 2609.27334 / HF Daily through 09-24. New arXiv 2609.28845, 2609.29050, 2609.29142, 2609.29421.

### 2026-09-25 — ingest method:rufus-air (active on task:frontier-rl-posttrain-stack; does not supersede method:miles)
- Added paper:rufus-air (2609.29421), method:rufus-air, recipe:rufus-air (`code_status: none`; `repo_url: https://github.com/THUDM/slime`; no dedicated Rufus-Air GitHub). Reverse redirect from Miles for full open post-train recipe / stage order / agentic RL infra playbook.
- Status active (`sota_for: []`). 8-stage serial pipeline on GLM-4.5-Air-Base (106B-A12B): SFT → Reasoning RL → Coding RL → IF RL → General Agent → Coding Agent → Search Agent → RLHF. Amazon.
- Evidence: vs GLM-4.5-Air IFBench 76.9 vs 33.6, LCB v6 76.4 vs 59.6, TB2.1 42.7 vs 24.7, SWE-Verified 65.6 vs 50.6 (arXiv:2609.29421); verified: true; evidence_level: preprint.
- Scope checks: Miles remains the engine; SAO remains async; CISPO remains Pass@1.

### 2026-09-25 — ingest method:lastopd (active on task:student-distillation; does not supersede method:opd / method:open-mopd / method:cal-opd / method:oprd)
- Added paper:lastopd (2609.28845), method:lastopd, recipe:lastopd (`code_status: announced`; Muyiiiii/LastOPD 404 as of 2026-09-25). Reverse redirect for latent OPD collapse / last-layer crossfade.
- Status active (`sota_for: []`). Last-layer pre-LM-head latent loss, then ~10-step crossfade into reverse top-k token OPD. Visa Research.
- Evidence: Qwen3-4B/8B → 1.7B-Base MATH-500 +5.55 / +4.02 vs token-only OPD; ~half the steps to token-OPD final score (arXiv:2609.28845); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; Open-MOPD remains multi-teacher; Cal-OPD remains TSD calibration; same-lineage latent-only stays OPRD-Vanilla.

### 2026-09-25 — ingest method:slca-grpo (new task:tool-agent-segment-credit; does not supersede method:foldgrpo / method:sao / method:pact / method:critical-state-rl / method:cispo)
- Added paper:slca-grpo (2609.29050), method:slca-grpo, recipe:slca-grpo (`code_status: announced`; SLCA-GRPO/SLCA-GRPO 404 as of 2026-09-25; HF YanZhanPKU/SLCA-GRPO-Datasets). New task first hop; method status active (`sota_for: []`). Reverse redirects from long-horizon-tool-agent / agentic-async-rl / math-code-rl-dense / token-level-critic-rl.
- Status active. Segment-locked GRPO: tool advantages to tool tokens, summary advantages to summary tokens. SGLS + HierR. Tencent PCG / PKU.
- Evidence: Qwen2.5-7B matched GRPO +2.53 pp Toucan Success@0.9 / +1.36 pp BFCL / +9.15 pp τ²-Bench (arXiv:2609.29050); verified: true; evidence_level: preprint.
- Scope checks: FoldGRPO remains folding; SAO remains async; PACT remains Actor-then-Critic; Critical-State RL remains which-turn trainability; CISPO remains Pass@1.

### 2026-09-25 — ingest method:s2d-opd (active Direct-OPD plug-in on task:student-distillation; does not supersede method:opd)
- Added paper:s2d-opd (2609.29142), method:s2d-opd, recipe:s2d-opd (`code_status: announced`; review-anonymous `anonymous.4open.science/r/S2D-OPD-8868`). Reverse redirect for Direct-OPD JSD keep-mask.
- Status active (`sota_for: []`). Direct-OPD log-ratio is mass-invariant; keep top ~10% student states by teacher–reference JSD. ECNU.
- Evidence: +0.95 mean held-out Acc over dense Direct-OPD (7/8 settings; 95% CI 0.40–1.54); no extra forwards (arXiv:2609.29142); verified: true; evidence_level: preprint.
- Scope checks: OPD remains strong-teacher matching; Cal-OPD / IER-OPD / LastOPD are different axes; OPRD remains reverse distill.

### 2026-09-24 — weekday SOTA sweep (PACT, JitMem, VHD-Play, RewardVerse)
- MUST 1–4. One new task. No current_sota retarget of CISPO / CANOPY / SAO / OPD / omp2 / TTPO / Miles / ACE / BPCO / CodeMidas / DiffusionOPSD / Self-OPD.
- Window: HF Daily 2026-09-23/24 + arXiv ≳2609.26800. FLAG: UECR-GRPO, RL-Starts-before-RL, AEWM, MemoryAthena, Agensh, JEV-as-a-Judge, EmbodiedSWE, LatentPort, WhatWorkedBench, GeoPair, FLEET.

### 2026-09-24 — ingest method:pact (active on task:token-level-critic-rl; does not supersede method:bpco / method:cispo / method:sao)
- Added paper:pact (2609.26355), method:pact, recipe:pact (`code_status: announced`; AllSpark-Research/PACT empty stub).
- Evidence: agentic-math avg 72.87% (+8.80 GRPO / +13.16 PPO); SWE-Verified 67.4% (+3.8 SAO); verified: true; preprint.

### 2026-09-24 — ingest method:jitmem (active on task:agent-memory; does not supersede method:ace)
- Added paper:jitmem (2609.27334), method:jitmem, recipe:jitmem (`code_status: none`).
- Evidence: ALFWorld/WebShop/τ² +16.2/+16.3/+3.9 abs vs strongest write-time baseline; verified: true; preprint.

### 2026-09-24 — ingest method:vhd-play (new task:mechanism-grounded-agentic-rl-env; does not supersede method:codemidas)
- Added paper:vhd-play (2609.27321), method:vhd-play, recipe:vhd-play (`code_status: none`), task:mechanism-grounded-agentic-rl-env.
- Evidence: 0.204→0.815 five-family diagnostic; E-Commerce Bench > Qwen3.7-Max; verified: true; preprint.

### 2026-09-24 — ingest method:rewardverse (active video-RM plug-in on task:posttrain-diffusion; does not supersede method:diffusion-opsd / method:self-opd)
- Added paper:rewardverse (2609.22947), method:rewardverse, recipe:rewardverse (`code_status: released`; 2kxx/RewardVerse).
- Evidence: EvalVerse SOTA pointwise/pairwise; rubric mitigates scalar drift; verified: true; preprint.

### 2026-09-23 — weekday SOTA sweep (BPO, FP8 Calibrated Clipping, ACLArena, Category-Aware SWE Experts, AIDE2)
- MUST 1–5. Two new tasks (`task:agent-continual-learning`, `task:swe-agent-category-expert-rl`). No `current_sota` retargets of CISPO / CANOPY / SAO / OPD / Open-MOPD / VISTA / omp2-harness / TTPO / Miles / Claude computer-use / ACE / mini-SWE-agent / Muon2 / NeoHorse-1 / Code2Skill / Cal-OPD / RecreationWorld / CodeMidas / Vision-RL2 / EPS / Harness-Zero / Jev-Mem / RRSI / IER-OPD / sol-pi / Critical-State RL.
- Window: America/Denver 2026-09-23 Librarian weekday sweep. SKIP: Tasteful Agent / Taste-Bench, RULER SVG, Flash-dLLM, Agensh, JEV-as-a-Judge, onPanda, EDGEGEN, SkillSpec, LatentPort, ALPINE, collusion study, StableVQ, VideoGen-Agent, already-ingested PR29 set (IER-OPD / RRSI / Harness-Zero / Jev-Mem / Critical-State RL).

### 2026-09-23 — ingest method:bpo (active critic-free PMD candidate; does not supersede method:cispo / method:sapo / method:sao)
- Added paper:bpo (2609.15987), method:bpo, recipe:bpo (`code_status: none`; `repo_url: none found`). Wired to task:math-code-rl-dense. Reverse redirect from CISPO for Bellman telescoping vs Pass@1 default.
- Status active (`sota_for: []`). Not dense Pass@1 SOTA. Practical loss replaces the IS ratio with a smoothed complementary-token mismatch weight (ε, C). Authors Apodex / Princeton.
- Evidence: Qwen3-30B-A3B-Base + DAPO-Math-17k peak AIME24–26 Avg@32 50.5% vs CISPO 47.4% (+3.1), GRPO-ClipHigher 39.5% (+11.0); also beats GSPO/DPPO under matched settings (arXiv:2609.15987); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SAPO remains MoE/VL; SAO remains async.

### 2026-09-23 — ingest method:fp8-calibrated-clipping (active FP8 clip plug-in; does not supersede method:miles / method:cispo)
- Added paper:fp8-calibrated-clipping (2609.22870), method:fp8-calibrated-clipping, recipe:fp8-calibrated-clipping (`code_status: none`; `repo_url: none found`; VeRL experiments). Wired to task:frontier-rl-posttrain-stack beside Miles. Reverse redirect from Miles for full-pipeline FP8 clip calibration.
- Status active (`sota_for: []`). Match FP8 lower-bound clipping quantile to BF16 and rebalance the upper bound. ByteDance Seed / UW–Madison.
- Evidence: restores BF16-level quality; tensorwise up to ~1.5× BF16 throughput; blockwise ~10–20%; GRPO/DAPO, 8B–32B, VeRL + vLLM + TorchAO (arXiv:2609.22870); verified: true; evidence_level: preprint.
- Scope checks: Miles remains the engine; CISPO remains Pass@1; skip on BF16-only stacks.

### 2026-09-23 — ingest method:aclarena (new task:agent-continual-learning; does not supersede method:cispo / method:sao / method:canopy / method:miles / method:mini-swe-agent)
- Added paper:aclarena (2609.23989), method:aclarena, recipe:aclarena (`code_status: released`; WillDreamer/ACLArena; HF willhx/aclarena). New task first hop; method status active (`sota_for: []`). Reverse redirects from task:math-code-rl-dense / task:agentic-async-rl / task:outcome-only-long-horizon-agent-rl / task:frontier-rl-posttrain-stack / task:software-engineering-agent-harness / task:student-distillation.
- Status active. Offline replay of high-quality trajectories plus routed LoRA experts specialized via RL. Built on slime.
- Evidence: MLE AIME26 21.04 / NQ 49.7 / τ³-Retail 32.9 / IF-Eval 85.0 vs Seq-Final 10.21 / 33.5 / 29.6 / 84.8 (arXiv:2609.23989); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SAO remains async; CANOPY remains AppWorld TGC; Miles remains the engine; mini-SWE-agent remains the loop; OPD / Open-MOPD remain text distill defaults.

### 2026-09-23 — ingest method:category-aware-swe-experts (new task:swe-agent-category-expert-rl; does not supersede method:codemidas / method:sao / method:mini-swe-agent / method:miles)
- Added paper:category-aware-swe-experts (2609.23377), method:category-aware-swe-experts, recipe:category-aware-swe-experts (`code_status: released`; alibaba/AgenticBigBang). New task first hop; method status active (`sota_for: []`). Reverse redirects from task:coding-agent-rl-environment-construction / task:agentic-async-rl / task:software-engineering-agent-harness / task:frontier-rl-posttrain-stack / task:student-distillation. SKIP'd 2026-09-22 for no public code; repo is live.
- Status active. SWE Labeler + RRE experts + label-routed MOPD (ReLU-gated reward extrapolation). No external teacher trajectories. Alibaba Logics-SWE-Qwen3.6-27B line.
- Evidence: Pro-618 58.04% (+5.39 vs base); SWE-bench Multilingual 59.00% (+2.78) (arXiv:2609.23377); verified: true; evidence_level: preprint.
- Scope checks: CodeMidas remains source-only env construction; SAO remains async; mini-SWE-agent remains issue-to-patch; Miles remains the engine.

### 2026-09-23 — ingest method:aide2 (active recursive harness RSI; does not supersede method:omp2-harness / method:rrsi / method:neohorse-1 / method:harness-zero)
- Added paper:aide2 (2609.26457), method:aide2, recipe:aide2 (`code_status: none`; `repo_url: none found`). Mention on task:agent-harness-runtime and task:agentic-rsi-routing-posttrain. Reverse redirects from both tasks, task:harness-distillation, and sibling methods. Authors Weco AI.
- Status active (`sota_for: []`). Outer-loop research agent rewrites its own harness; accepted rewrite becomes the next incumbent.
- Evidence: 8-day autonomous run, 7 accepted improvements, incumbent grade 0.703→0.778 vs AIDE_human 0.749; reward hacking 55%→32% vs human 39% (arXiv:2609.26457); verified: true; evidence_level: preprint.
- Scope checks: omp2 remains kernel spec; RRSI remains regularized frozen-backbone search; NeoHorse-1 remains routing-harness weight post-train; Harness-Zero remains harness-behavior SFT.

### 2026-09-22 — weekday SOTA sweep (IER-OPD, RRSI, Harness-Zero, Jev-Mem, Critical-State RL)
- MUST 1–5. One new task (`task:harness-distillation`). No `current_sota` retargets of CISPO / CANOPY / SAO / OPD / Open-MOPD / VISTA / omp2-harness / TTPO / Miles / Claude computer-use / ACE / mini-SWE-agent / Muon2 / NeoHorse-1 / Code2Skill / Cal-OPD / RecreationWorld / CodeMidas / Vision-RL2 / EPS / sol-pi.
- Window: America/Denver 2026-09-22 Librarian weekday sweep. SKIP: OSWorld-Pro, onPanda, Complex KDA, VideoGen-Agent, EDGEGEN, IncLoRA+Muon, iSDFT, InfoPPO, Category-Aware SWE 2609.23377 (no public code).

### 2026-09-22 — ingest method:ier-opd (active sparse-OPD reliability plug-in; does not supersede method:opd / method:cispo / method:sparse-opd-supervision / method:ida-opd / method:cal-opd)
- Added paper:ier-opd (2609.24432), method:ier-opd, recipe:ier-opd (`code_status: released`; BruceSheng1202/IER-OPD). Wired to task:student-distillation beside sparse-opd-supervision and ida-opd. Reverse redirects from student-distillation and sibling methods.
- Status active (`sota_for: []`). Not distill SOTA. IER = teacher-gradient SNR under an optimal scalar baseline; candidate-set ranking fused with usefulness (IER-OR / IER-AND); keep sampled reverse-KL OPD.
- Evidence: 0.1%–1% token budgets match/exceed full OPD on math + HealthBench (JustRL-Qwen3-4B→1.7B Bayes@32 AIME25 15.8 vs full OPD 14.4; HealthBench TIP+IER-OR 46.08 vs 45.77) (arXiv:2609.24432); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; CISPO remains Pass@1; sparse-opd-supervision remains usefulness keep-mask; IDA-OPD remains entropy A_y reweight; Cal-OPD remains TSD calibration.

### 2026-09-22 — ingest method:rrsi (active regularized harness RSI; does not supersede method:omp2-harness / method:neohorse-1 / method:sol-pi / method:mini-swe-agent / method:harness-onpolicy-correction)
- Added paper:rrsi (2609.24972), method:rrsi, recipe:rrsi (`code_status: released`; google-research/rrsi). Mention on task:agent-harness-runtime and task:agentic-rsi-routing-posttrain. Reverse redirects from both tasks and sibling methods.
- Status active (`sota_for: []`). Frozen-backbone harness search with annealed edit budget, unexplored-component proposer, critic+pruner against evolve-set memorization.
- Evidence: Terminal-Bench 2.1 evolve 64.6→78.7 (+14.1) Gemini 3.5 Flash; up to +4.7 on five OOD benches; ~30% fewer policy tokens vs unregularized; 8 benches (arXiv:2609.24972); verified: true; evidence_level: preprint.
- Scope checks: omp2 remains kernel spec; NeoHorse-1 remains routing-harness weight post-train; SoL-Pi remains Pi token-efficiency; mini-SWE-agent remains issue-to-patch; harness-onpolicy-correction remains the evolved-harness SFT gotcha.

### 2026-09-22 — ingest method:harness-zero (new task:harness-distillation; does not supersede method:omp2-harness / method:neohorse-1 / method:opd / method:open-mopd / method:sao / method:canopy)
- Added paper:harness-zero (2609.24974), method:harness-zero, recipe:harness-zero (`code_status: released`; metaevo-ai/harness-zero). New task first hop; method status active (`sota_for: []`). Reverse redirects from task:agent-harness-runtime / task:agentic-rsi-routing-posttrain / task:student-distillation / task:software-engineering-agent-harness / task:agentic-async-rl.
- Status active. Agent-as-harness corrects student replies into the target action space before execution, then SFT; drop the specialized harness at deploy.
- Evidence: Qwen3.5-9B macro success 23.3%→44.3% without specialized harness (vs 41.7% with harness); agent-as-harness 81.1% vs code-as-harness 78.1%; 82.3% recovery of 28 patterns (arXiv:2609.24974); verified: true; evidence_level: preprint.
- Scope checks: omp2 remains kernel; NeoHorse-1 remains routing RSI post-train; OPD / Open-MOPD remain text distill; mini-SWE-agent remains the loop (used here as target harness h); SAO remains async; CANOPY remains AppWorld TGC.

### 2026-09-22 — ingest method:jev-mem (active on task:agent-memory; does not supersede method:ace / method:code2skill)
- Added paper:jev-mem (2609.23986), method:jev-mem, recipe:jev-mem (`code_status: released`; libingzheren/Jev-Mem). Wired to task:agent-memory alongside ACE and Code2Skill. Redirect when System-One control of memory ops.
- Status active. Not memory SOTA. Typed System-One control plane (typing, routing, budget, traversal, scoring, stop) plus multi-relational store; System Two only for hard reasoning.
- Evidence: LoCoMo judge 0.777 vs MAGMA 0.700 (+11% rel); construction 158 s (6.6× vs Nemori 1,044 s); query 0.93 s (−36.7% vs MAGMA 1.47 s) (arXiv:2609.23986); verified: true; evidence_level: preprint.
- Scope checks: ACE remains playbook/memory default; Code2Skill remains repository-grounded skills.

### 2026-09-22 — ingest method:critical-state-rl (active multi-turn trainability diagnostic; does not supersede method:sao / method:canopy / method:cispo / method:foldgrpo)
- Added paper:critical-state-rl (2609.24985), method:critical-state-rl, recipe:critical-state-rl (`code_status: none`; `repo_url: none found`). Wired to task:agentic-async-rl. Reverse redirect for nested-sampling diagnostic vs straggler replay.
- Status active (`sota_for: []`). Diagnose which multi-turn calls are trainable (action-sufficiency, headroom, nested sampling vs continuation noise), then contextual-bandit at selected states.
- Evidence: BFCL v4 miss_func Gemma-4-26B-A4B 0.14→0.283±0.015 (~+14 pp); alternatives flat/worse (arXiv:2609.24985); verified: true; evidence_level: preprint.
- Scope checks: SAO remains async first hop; CANOPY remains AppWorld coverage; CISPO remains Pass@1; FoldGRPO remains folding.

### 2026-09-21 — weekday SOTA sweep (Cal-OPD, CodeMidas, RecreationWorld, Code2Skill, Vision-RL2)
- MUST 1–5. Three new tasks. No `current_sota` retargets of CISPO / CANOPY / SAO / OPD / Open-MOPD / VISTA / omp2-harness / TTPO / Miles / Claude computer-use / ACE / mini-SWE-agent / Muon2 / EPS.
- Window: HF Daily 2026-09-19/20 empty weekend; 2026-09-21 + arXiv ~2609.20800–2609.22086. WATCH/SKIP: GraphSkillEvo 2609.21749, IntBMoE 2609.21346, λ-Controlled GRPO 2609.22041, Matrix AdaGrad 2609.21815, Abstention and Noise Filtering 2609.22005.

### 2026-09-21 — ingest method:cal-opd (active TSD-calibration plug-in; does not supersede method:opd / method:vista / method:retireopd)
- Added paper:cal-opd (2609.21619), method:cal-opd, recipe:cal-opd (`code_status: none`; `repo_url: none found`; verl reimplementation, λ=5, 8×H20). Wired to task:student-distillation; mention on task:privileged-teacher-opsd. Reverse redirect from privileged-teacher-opsd for TSD calibration vs teacher update.
- Status active. Not distill SOTA. Probes teacher self-deviation with positive+negative privileged interventions; residual discrepancy (~52–65%) is the OPD advantage. Differentiates from RetireOPD (retirement timing).
- Evidence: Qwen3-4B→1.7B Avg@16 53.1 vs OPD 50.8; Qwen3-30B-A3B→4B 69.0 vs OPD 65.9 (arXiv:2609.21619); verified: true; evidence_level: preprint.
- Scope checks: OPD remains student distill; VISTA remains privileged-teacher adaptation; RetireOPD remains agent-RL retirement.

### 2026-09-21 — ingest method:codemidas (new task:coding-agent-rl-environment-construction; does not supersede method:canopy / method:sao / method:miles / method:mini-swe-agent)
- Added paper:codemidas (2609.22068), method:codemidas, recipe:codemidas (`code_status: none`; project `https://mimo.xiaomi.com/rl/`; no public GitHub as of 2026-09-21). New task first hop; method status active (`sota_for: []`). Mentions and reverse redirects from task:outcome-only-long-horizon-agent-rl / task:agentic-async-rl / task:software-engineering-agent-harness.
- Status active. Source-code-only env factory (explore → specs → execution-grounded tests → filter) then GRPO. 5,545 tasks / 3,185 repos / 23 languages.
- Evidence: MiMo-V2.5 GRPO DeepSWE 10.0→21.7, ProgramBench Almost Solved 4.5→21.5, Terminal-Bench v2.1 +8.5pp (arXiv:2609.22068); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains AppWorld coverage; SAO remains async; Miles remains the engine; mini-SWE-agent remains the loop.

### 2026-09-21 — ingest method:recreationworld (new task:hybrid-computer-use-agent-rl; does not demote method:claude-computer-use)
- Added paper:recreationworld (2609.22000), method:recreationworld, recipe:recreationworld (`code_status: released`; QwenLM/RecreationWorld; RecreationBench 250; HF `Qwen/RecreationBench`). New task first hop; method status active. Reverse redirect from task:computer-use-agent for hybrid GUI+code training.
- Status active. Hybrid CUA train/eval (GUI + code interleaved) across Ubuntu/macOS/Windows/Android/Web; reference-as-oracle rewards; OOD transfer.
- Evidence: GPT-6 Astra RecreationBench 58.1% overall / 2.8% full programmatic; OOD up to +17.9 pp (arXiv:2609.22000); verified: true; evidence_level: preprint.
- Scope checks: Claude computer-use remains OSWorld 2.0 ranking; mini-SWE-agent remains issue-to-patch; CANOPY remains AppWorld.

### 2026-09-21 — ingest method:code2skill (active on task:agent-memory; does not supersede method:ace)
- Added paper:code2skill (2609.05571), method:code2skill, recipe:code2skill (`code_status: partial`; ant-intl/Code2Skill pre-release; HF `ant-intl/DeveloperSkills-Code2Skill`). Wired to task:agent-memory alongside ACE. Redirect when repository-grounded skills before interaction.
- Status active. Not memory SOTA. Pipeline lifts code units into verified atomic/composite/pattern skills; CodeSkillBank ~1.0M from 19,769 repos.
- Evidence: +11.7% avg over matched baselines across 72 evals / 8 benches (42.90→47.90, 57/72); vs Trace2Skill 31.0 / ExpeL 27.9 / SkillRL-Bank 32.8, Code2Skill 49.5 (arXiv:2609.05571); verified: true; evidence_level: preprint.
- Scope checks: ACE remains playbook/memory default; mini-SWE-agent remains the loop with no bank.

### 2026-09-21 — ingest method:vision-rl2 (new task:mllm-finegrained-perception-rl; does not supersede method:eps-prompt-scaffolding)
- Added paper:vision-rl2 (2609.19745), method:vision-rl2, recipe:vision-rl2 (`code_status: released`; YuHengsss/VisionRL2). New task first hop; method status active. Reverse redirects from task:mllm-rl-prompt-curriculum / task:rl-video-mllm.
- Status active. Region-level RL on a lightweight RoI proposal network; frozen MLLM reader scores leave-one-out likelihood; sparse encoding cuts visual tokens ~4×.
- Evidence: Qwen3.5-9B six-bench avg 80.1 vs base 74.6 / Vision-OPD-9B 78.7; 4B aligned 71.1 vs SD-RPN 66.6 with 4.2× fewer tokens (arXiv:2609.19745); verified: true; evidence_level: preprint.
- Scope checks: EPS remains prompt-curriculum first hop; OraRL remains video annotation-as-rollout; CISPO remains Pass@1.

### 2026-09-18 — weekday SOTA sweep (RetireOPD, When2Think, ActObs, OPD-EOS, SoL-Pi, bias-only TTRL)
- MUST 1–6. Active/niche only. No new tasks. No false supersessions of CISPO / CANOPY / SAO / VISTA / OPD / OPSA / TTPO / omp2-harness / mini-swe-agent / NeoHorse-1 / Muon2.
- Housekeeping: `paper:deepseek-v41-flash` `arxiv_id` set to 2609.19969.

### 2026-09-18 — ingest method:retireopd (active Adaptive Retirement; does not supersede method:canopy / method:sao / method:opd / method:vista / method:opsa)
- Added paper:retireopd (2609.20784), method:retireopd, recipe:retireopd (`code_status: none`; `repo_url: none found`). Wired to task:outcome-only-long-horizon-agent-rl; mention on task:agentic-async-rl / task:student-distillation / task:privileged-teacher-opsd. Reverse redirect from agentic-async-rl for privileged self-OPD then retire to RL.
- Status active. Not AppWorld TGC SOTA. Drop the privileged teacher when discrepancy stops shrinking and the student hits a fraction of teacher success, then pure RL.
- Evidence: Qwen2.5 1.5B–7B ALFWorld SR +14.1–18.8% vs RL; WebShop +11.8–19.0%; student beats its skill-conditioned teacher in every reported setting (arXiv:2609.20784); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains checker protocol; SAO remains async; OPD remains student distill; VISTA remains privileged math OPSD.

### 2026-09-18 — ingest method:when2think (active IDAC Think/NoThink plug-in; does not supersede method:cispo)
- Added paper:when2think (2609.19671), method:when2think, recipe:when2think (`code_status: partial`; GitHub JJunShim/When2Think stub README). Wired to task:math-code-rl-dense as an efficiency plug-in.
- Status active. Not Pass@1 SOTA. Offline reference accuracy/token stats shape Think vs NoThink.
- Evidence: AIME24 Pass@3 +10.0% with tokens −27.9% vs base; AIME25 Pass@3 40.0% over compression/routing-only (arXiv:2609.19671); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SAPO remains MoE/VL; ES-reasoning remains Pass@K / no-backward.

### 2026-09-18 — ingest method:actobs (active observation-token SFT; does not supersede method:sao / method:mini-swe-agent / method:canopy)
- Added paper:actobs (2609.20715), method:actobs, recipe:actobs (`code_status: none`; `repo_url: none found`). Wired to task:agentic-async-rl; mention on task:software-engineering-agent-harness / task:outcome-only-long-horizon-agent-rl. Reverse redirect from the SWE harness for observation-token SFT before GRPO.
- Status active. SFT looks similar; GRPO exploration changes.
- Evidence: Qwen3-4B Terminal-Bench 2.0 higher pass@k at every budget vs action-only; Qwen3-8B +3.4 pp pass@16; aider-polyglot +4.2 pp pass@1 at 4B (arXiv:2609.20715); verified: true; evidence_level: preprint.
- Scope checks: SAO remains async stragglers; mini-SWE-agent remains the loop; CANOPY remains coverage.

### 2026-09-18 — ingest paper:opd-eos / method:opd-eos (niche gotcha + semantic-class stop; does not supersede method:opd)
- Added paper:opd-eos (2609.20511), method:opd-eos (status niche), recipe:opd-eos. Code: UNCSciML/opd-eos. Wired to task:student-distillation. Gotchas added on method:opd and recipe:opd (same pattern as paper:spurious-advantage-grpo).
- Teacher/student EOS mismatch inflates length under OPD; decoding-stop alignment is insufficient; semantic-class stop is the fix. Late K2-Horizon inflation can remain.
- Evidence: Qwen stop-mass → ~0 by step 150 without the fix; Gemma 7168-clip ~100% → mean ~2000 tokens (arXiv:2609.20511); verified: true; evidence_level: preprint.
- Scope checks: OPD remains student-distill default.

### 2026-09-18 — ingest method:sol-pi (active Pi token-efficiency sibling; does not supersede method:omp2-harness / method:mini-swe-agent / method:neohorse-1)
- Added paper:sol-pi (2609.20519), method:sol-pi, recipe:sol-pi. Code: NVlabs/SoL-Pi. Wired to task:agent-harness-runtime; mention on task:agentic-rsi-routing-posttrain. Reverse redirect from NeoHorse's task for Pi harness mechanisms vs routing-guided OPD.
- Status active. Action Fusion / ObservationPack / Evidence-Preserving Reducer / Online Context Compact. Opt-in, default off.
- Evidence: EdgeBench 51-task Pi parity at −44.7–49.0% token traffic / ~−1/3 API cost (arXiv:2609.20519); verified: true; evidence_level: preprint.
- Scope checks: omp2 remains the kernel spec; mini-SWE-agent remains issue-to-patch; NeoHorse-1 remains routing-harness post-train.

### 2026-09-18 — ingest method:bias-only-ttrl (niche bias-subspace TTRL; does not supersede method:ttpo)
- Added paper:bias-only-ttrl (2609.18587), method:bias-only-ttrl, recipe:bias-only-ttrl (`code_status: none`; `repo_url: none found`). Wired to task:label-free-test-time-reasoner beside TTPO.
- Status niche. Majority-vote rewards on ~100K bias params; backbone frozen.
- Evidence: MATH-500 76.67%; ~76,000× fewer trainable params than full TTRL (arXiv:2609.18587); verified: true; evidence_level: preprint.
- Scope checks: TTPO remains label-free TTT; u-OPSD remains train-time unlabeled; CISPO remains Pass@1.

### 2026-09-16 — weekday SOTA sweep (NGU, DCO)
- MUST 1–2. Active plug-ins only. No new tasks. No false supersessions of CISPO / SAPO / GRPO / ThinkPrior / DIEM / GMTS / DataFlex-RL / NoRA / Iso-LoRA / lr-matters-lora / OLMo-3 / Delta Learning / Open-MOPD.

### 2026-09-16 — ingest method:ngu (active async sampler; does not supersede method:cispo / method:sapo / method:grpo / method:thinkprior / method:diem / method:gmts / method:dataflex-rl / method:sao)
- Added paper:ngu (2609.13443), method:ngu, recipe:ngu (`code_status: partial`; `repo_url: none found`; claimed `mnoukhov/never-give-up` HTTP 404 on 2026-09-16; blog `mnoukhov.github.io/posts/ngu`). Wired to task:math-code-rl-dense; mention on task:agentic-async-rl / task:reasoning-rl-alignment. Reverse redirect from agentic-async-rl for math/code until-correct sampling.
- Status active. Not Pass@1 SOTA. Keep sampling a prompt until ≥1 correct; reallocates async compute off easy prompts onto hard ones (Matthew Effect / signal efficiency).
- Evidence: Deepscaler Qwen3-4B-Base NGU p=0.875 avg pass@1 26.5±0.6 vs GRPO K=16 24.8±1.0, hard-subset Δ 4.3±1.2 vs 1.6±0.3; Manufactoria GRPO+NGU reaches all-tests solves where GRPO stalls (arXiv:2609.13443); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SAPO remains MoE/VL; GRPO stays retired as the loss; ThinkPrior remains cold-start prompt select; DIEM/GMTS remain example/token reweight; DataFlex-RL remains the accuracy-null; SAO remains async stragglers.

### 2026-09-16 — ingest method:dco (active drift-budget instruct FT; does not supersede method:olmo-3 / method:lr-matters-lora / method:nora / method:iso-lora / method:delta-learning / method:open-mopd)
- Added paper:dco (2609.13680), method:dco, recipe:dco. Code: CONE-MT/DCO (LLaMA-Factory freeze LST; confirmed). HF collection LLaMAX/dco. Wired to task:instruct-sft-alignment; mention on task:parameter-efficient-fine-tuning. Cross-redirects PEFT ↔ instruct for drift-budget vs LoRA quality.
- Status active. Not instruct SOTA. Optimize update direction (coarse layer-selective probe) under an anchored-KL budget; reverses QA-only FT failure while keeping reasoning; stronger RL init.
- Evidence: Qwen3-8B LST b4t16 FLORES-101 xCOMET 52.66/55.60 vs ref 47.07/51.40 and Seed-X-PPO-7B 47.76/51.31; SmolInstruct FFT 59.65 dumps general avg 42.22→33.60 while LST b4t16 29.61 / 44.03 (arXiv:2609.13680); verified: true; evidence_level: preprint.
- Scope checks: OLMo-3 remains open instruct; lr-matters-lora remains 24GB LoRA quality; NoRA / Iso-LoRA remain LoRA-geometry; Delta Learning remains activation-space deltas; Open-MOPD remains multi-teacher distill.

### 2026-09-15 — weekday SOTA sweep (EPS prompt scaffolding)
- Ingested arXiv:2609.15051 (EMNLP 2026 main). New narrow task `task:mllm-rl-prompt-curriculum`. No false supersessions of CISPO / SAPO / OraRL / DataFlex / GRPO / CANOPY / DIEM.

### 2026-09-15 — ingest method:eps-prompt-scaffolding (new task:mllm-rl-prompt-curriculum; does not supersede method:orarl / method:dataflex-rl / method:cispo / method:sapo / method:grpo / method:canopy / method:diem)
- Added paper:eps-prompt-scaffolding (2609.15051), method:eps-prompt-scaffolding, recipe:eps-prompt-scaffolding (`code_status: partial`; `repo_url: none found`; project page only). Reverse redirects from task:rl-video-mllm / task:math-code-rl-dense. DataFlex mention: static-policy null vs online adaptive scaffolding.
- Status sota for the multimodal prompt-curriculum task only. EPS from on-policy GRPO rewards; teacher task-preserving rewrites; dynamic pool.
- Evidence: Qwen3-VL-4B Geo3K 65.39 vs GRPO 60.57; MMK12 71.15 vs 68.05; 2B MMK12 relatives +9.7% in-domain / +11.5% MathVision / +11.1% MMMU-Pro (arXiv:2609.15051); verified: true; evidence_level: peer-reviewed.
- Scope checks: OraRL remains video annotation-as-rollout; CISPO remains Pass@1; SAPO remains MoE/VL loss; DataFlex remains the static-policy null; GRPO stays the host; CANOPY remains outcome-only agents; DIEM remains example-reweight.

### 2026-09-14 — weekday SOTA sweep (SCOPE-OPSD, MInTRL, ESRL, PLC-DPO, SAS, Tiny Aya L2-Thinker, CanvasAnneal, EvoRS, DDO, Iso-LoRA)
- MUST 1–6 plus optional 7–10. Two new narrow tasks (`task:posttrain-attention-sparsification`, `task:multilingual-l2-reasoning-sft`). No false supersessions of CISPO / SAPO / OLMo-3 / SimPO / VISTA / OPSA / Muon2 / Miles / DeepSeek-V4 / Kimi-K3.
- Skipped: DataFlex-RL (already ingested), NSD / Musec / Nemotron IMO Gold / NCP / RLT / SMELT / V4.1-Flash (already in), COBRA-Skills, HyQuant, Thai TTS/OCR, robotics LIT. Weekend HF Daily 09-12/13 empty.

### 2026-09-14 — ingest method:iso-lora (active optimizer-shape LoRA note; does not supersede method:lr-matters-lora / method:nora / method:anlr-lora)
- Added paper:iso-lora (2609.12123), method:iso-lora, recipe:iso-lora (`code_status: partial`; `repo_url: none found`). Wired to task:lora-quality-tuning / task:parameter-efficient-fine-tuning.
- Status active. Nominal LoRA rank is capacity; AdamW vs Muon shapes effective rank. Iso-LoRA spectrally couples BA updates.
- Evidence: LLaMA-2-7B GSM8K rank-128 EM 61.87 vs Full FT 59.52 / LoRA-Pro 59.20 (arXiv:2609.12123); verified: true; evidence_level: preprint.
- Scope checks: lr-matters-lora remains the 24GB quality default; NoRA remains RLVR-stable A; AnLR remains per-rank LR.

### 2026-09-14 — ingest method:ddo (active successful-strategy coverage; does not supersede method:olmo-3 / method:simpo / method:canopy / method:draco)
- Added paper:ddo (2609.10052), method:ddo, recipe:ddo. Code: koguma00/direct_diverse_optimization. Wired to task:direct-preference-alignment; mention on task:outcome-only-long-horizon-agent-rl.
- Status active. DTC branch sets + RTO odds matching over successful alternatives.
- Evidence: strongest among DPO / DivFreq / DivProb / TieDPO on BabyAI / BabaIsAI / WebShop (arXiv:2609.10052); verified: true; evidence_level: preprint.
- Scope checks: Dolci / SimPO remain preference defaults; CANOPY / DRACO remain outcome-only first hops.

### 2026-09-14 — ingest method:evors (active Reward-DAG evolution; does not supersede method:canopy / method:draco)
- Added paper:evors (2609.12459), method:evors, recipe:evors (`code_status: partial`; `repo_url: none found`). Wired to task:outcome-only-long-horizon-agent-rl.
- Status active. On-policy designer edits an executable Reward-DAG under success / anti-hack / health / informativeness guards. Writing/roleplay domain, not AppWorld TGC.
- Evidence: WritingBench + CoSER three-judge average vs static and dynamic rubric RL (arXiv:2609.12459); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains checker protocol; DRACO remains frozen-judge step credit.

### 2026-09-14 — ingest method:canvasanneal (active discrete-DLM curriculum; does not supersede method:diffusion-opsd / method:self-opd / method:uno)
- Added paper:canvasanneal (2609.13060), method:canvasanneal, recipe:canvasanneal (`code_status: partial`; `repo_url: none found`). Wired to task:posttrain-diffusion; reverse redirect from task:diffusion-augmented-ar.
- Status active. Teacher-trace canvas anneal on LLaDA-7B-A1B-Instruct + diffu-GRPO.
- Evidence: MATH500 +6.0 / +2.0 / +0.4 vs diffu-GRPO at gen 128/256/512; GSM8K mixed (arXiv:2609.13060); verified: true; evidence_level: preprint.
- Scope checks: DiffusionOPSD / Self-OPD remain image/flow defaults; Uno remains AR serving.

### 2026-09-14 — ingest method:tiny-aya-l2-thinker (new task:multilingual-l2-reasoning-sft; does not supersede method:olmo-3 / method:cispo)
- Added paper:multilingual-bridges (2609.10445), method:tiny-aya-l2-thinker, recipe:tiny-aya-l2-thinker (`code_status: partial`; HF weights CohereLabs/tiny-aya-l2-thinker, no train GitHub), task:multilingual-l2-reasoning-sft. Reverse redirects from task:open-data-recipe / task:instruct-sft-alignment / task:math-code-rl-dense.
- Status sota for the L2-fidelity task only. MR+NR+English reasoning mix; >93% L2 rate across 60 languages at 3.35B.
- Evidence: L2 rate >93% on 6 benchmarks; PolyMath 11.1 vs Qwen3.5-4B 40.3 is a gotcha, not Pass@1 SOTA (arXiv:2609.10445); verified: true; evidence_level: preprint.
- Scope checks: OLMo-3 remains open instruct / Dolma-3; CISPO remains Pass@1.

### 2026-09-14 — ingest method:sas (new task:posttrain-attention-sparsification; does not supersede method:rlm / method:mamba-2 / method:uno)
- Added paper:sas (2609.13141), method:sas, recipe:sas. Code: Tencent-Hunyuan/Simple-Attention-Sparsification (branch `release`); HF tencent/Simple-Attention-Sparsification. Reverse redirects from task:long-context-prompt-offload / task:linear-time-sequence-modeling / task:software-engineering-agent-harness.
- Status sota for the narrow budgeted-selector task only. End-to-end LM-loss gates vs Top-K + dense-attention distillation.
- Evidence: +6.0–7.7 MATH500 and +10.6–15.5 GPQA-Diamond vs SeerAttention-R at budget 1024 on Qwen3-4B/8B/14B (arXiv:2609.13141); verified: true; evidence_level: preprint.
- Scope checks: RLM remains dumped-prompt offload; Mamba-2 remains SSM pretrain; Uno remains diffusion-augmented AR serving.

### 2026-09-14 — ingest method:plc-dpo (active noisy-label DPO; does not supersede method:olmo-3 / method:simpo)
- Added paper:plc-dpo (2608.30597), method:plc-dpo, recipe:plc-dpo. Code: VennTum99/PLC-DPO. Wired to task:direct-preference-alignment.
- Status active. Routes each pair as clean / flip / tie from a calibrated policy-reference margin. EMNLP 2026 Findings.
- Evidence: mean win rate 60.5 vs next-best 55.5 across 57 cells (arXiv:2608.30597); verified: true; evidence_level: peer-reviewed.
- Scope checks: OLMo-3 Dolci remains the open stack; SimPO remains the clean reference-free baseline.

### 2026-09-14 — ingest method:esrl (active MoE routing exploration; does not supersede method:sapo)
- Added paper:esrl (2609.13058), method:esrl, recipe:esrl. Code: strawberrymaster111/ESRL-Release (slime + SGLang patches). Wired to task:math-code-rl-moe.
- Status active. Anchored noisy expert sampling + entropy-adaptive noise + rollout expert-ID replay (R3).
- Evidence: Qwen3-30B-A3B MATH avg Pass@1/Pass@8 42.1/64.2 vs GRPO 38.9/59.7 (arXiv:2609.13058); verified: true; evidence_level: preprint. Not a SAPO bake-off.
- Scope checks: SAPO remains the MoE/VL loss default; RPB remains the router soft-anchor; CISPO remains dense Pass@1.

### 2026-09-14 — ingest method:mintrl (active sparse-intervention RLVR plug-in; does not supersede method:cispo / method:sapo / method:sao)
- Added paper:mintrl (2609.12419), method:mintrl, recipe:mintrl (`code_status: partial`; `repo_url: none found`). Wired to task:math-code-rl-dense.
- Status active. Judge Keep/Revise on short suffixes inside otherwise on-policy rollouts; sequence-level advantage regression (no IS). Paper lists long-horizon agentic eval as future work.
- Evidence: Qwen3-1.7B MInTRL-Const 35.45 math / 61.95 code vs stronger of GRPO and OPD (arXiv:2609.12419); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; SAPO remains MoE/VL; SAO remains async stragglers; CANOPY remains outcome-only agents.

### 2026-09-14 — ingest method:scope-opsd (active Fisher-subspace OPSD auxiliary; does not supersede method:vista / method:nsd / method:opsa / method:opd / method:cispo)
- Added paper:scope-opsd (2609.12579), method:scope-opsd, recipe:scope-opsd (`code_status: partial`; `repo_url: none found`). Wired to task:privileged-teacher-opsd beside VISTA / NSD.
- Status active. Projects the privileged teacher-student residual onto a frozen rank-64 Fisher-sensitive factor; matched Random control; reuses OPSD forwards.
- Evidence: Qwen3-1.7B/4B/8B step-75 Macro Avg@12 43.33 / 63.80 / 65.28 vs Pure OPSD 41.48 / 62.13 / 64.45 (arXiv:2609.12579); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains privileged-teacher first hop; NSD remains anti-collapse; OPSA remains teacher-free; OPD remains matching distill; CISPO remains Pass@1.

### 2026-09-12 — ingest method:recurrent-looped-transformer (experimental; does not supersede method:muon2 / method:deepseek-v4 / method:deepseek-v41-flash / method:ncp-archpreview)
- Added paper:recurrent-looped-transformer (tech report 2026-09-12, no arXiv), method:recurrent-looped-transformer, recipe:recurrent-looped-transformer (`code_status: partial`; GitHub yifanzhang-pro/recurrent-looped-tranformer, note spelling), task:recurrent-encoder-decoder-lm. Reverse redirects from task:latent-space-lm-pretrain / task:pretrain-moe-frontier / task:software-engineering-agent-harness / task:agent-harness-runtime.
- Status experimental. Causal encoder KV + all-token recurrent decoder; shared pretrain/SFT/sample/current-policy replay; 48+48 reference; no measured efficiency or scaling.
- Evidence: mechanisms only; verified: false; evidence_level: self-reported.
- Scope checks: Muon2 remains ~7B optimizer; NCP remains latent-space; DeepSeek-V4 / Kimi-K3 remain MoE pretrain; V4.1-Flash remains CED serving; mini-SWE-agent remains the harness.

### 2026-09-12 — ingest method:smelt (active looped-MoE recipe; does not supersede method:deepseek-v4 / method:kimi-k3 / method:ce-moe)
- Added paper:smelt (2609.01343), method:smelt, recipe:smelt (`repo_url: none found`), task:compute-matched-moe-looped-pretrain. Wired as sibling of method:ce-moe on task:pretrain-moe-frontier with reverse redirect.
- Status active. Loop middle 50% of MoE layers twice; narrow width; raise experts; residual scale 1/2; match FLOPs / non-embedding params / KV. Scales to 54B non-embedding.
- Evidence: 6.8–18.0% training FLOPs saved on the compute-optimal sparse-grid frontier; DCLM Completion 96/96; Code largest; second visit reduces attention sink (arXiv:2609.01343); verified: true; evidence_level: preprint.
- Scope checks: DeepSeek-V4 / Kimi-K3 remain MoE architecture co-defaults; CE-MoE remains the communication-layout niche.

### 2026-09-12 — ingest method:deepseek-v41-flash (new task:input-heavy-agentic-moe-serving; does not supersede method:deepseek-v4 / method:kimi-k3)
- Added paper:deepseek-v41-flash (HF tech report, no arXiv), method:deepseek-v41-flash, recipe:deepseek-v41-flash (`code_status: partial`; HF weights + inference/ + deepseek-ai/deepseek-recipe). Reverse redirect on task:pretrain-moe-frontier. Cross-link method:mhc (Single-Pass mHC) and method:recurrent-looped-transformer (experimental conceptual sibling). No prior method:deepseek-v4-flash node.
- Status sota for the serving task only. 552B CED 20+20; 8B prefill / 16B decode; CSA2; FP4 main KV ~890 B/token (~1/4 V4-Flash); SWA Bounded Replay (~1/8 persistent KV); Engram; DSpark. API news: V4-Flash / V4-Flash-Vision-Exp retired; V4-Pro routing to V4.1-Flash from 2026-09-14.
- Evidence: vendor card Terminal-Bench 2.1 90.6 / DeepSWE v1.1 74.2 / 890 B/token (HF model card + DeepSeek_V41_Tech_Report.pdf); verified: true; evidence_level: self-reported.
- Scope checks: DeepSeek-V4 / Kimi-K3 remain pretrain co-defaults. CISPO / Muon2 / OPD / VISTA / OPSA / CANOPY / SAO / Miles / NeoHorse-1 / mini-SWE-agent / Iris / Poolside / MAGIC / Nemotron IMO Gold / NCP-ArchPreview first hops unchanged.

### 2026-09-11 — wire verified artifact pointers on the 2026-09-11 sweep (no first-hop retarget)
- NSD: collection slug is `PassionPrc/nsd-negative-self-distillation` (not bare `PassionPrc/nsd`); train/eval stay in-repo verl at Prongcan/NSD (`scripts/4B_NSD/`, `scripts/eval/`).
- Nemotron IMO Gold: collection `nvidia/nemotron-labs-imo-2026`; dataset `nvidia/Nemotron-IMO-Bench`; Skills `recipes/nemotron-imo-tts`; NeMo-RL `imo-26-ultra-v3` guide; SFT/RL ckpts and Math-Proofs datasets already named.
- NCP: `ArchSpace-Collection/NCP_ArchPreview_*`; eval LUMIA-Group/ncp_olmo_eval; serving LuckySJTU/vllm_ncp_archpreview (obsolete fork; successor LuckySJTU/vllm `dev/ncp-archpreview`). `recipe:ncp-archpreview` `code_status: partial` (no official train GitHub).
- Revisiting traces: `https://github.com/naver-ai/revisiting-trace` confirmed. Harness on-policy correction stays niche stub (`repo_url: none found`).
- First hops unchanged: VISTA / CISPO / Muon2 / OLMo-3 / mini-SWE-agent. Skipped AgentGrad / HyQuant / AdamX / OPD-gating-TweetEval.

### 2026-09-11 — ingest 2026-09-11 weekday SOTA sweep (NSD, Musec, Nemotron IMO Gold, NCP, harness on-policy correction, partial traces, MoE repetition, T1)
- MUST 1–6 plus optional 7–8. Two new narrow tasks (`task:latent-space-lm-pretrain`, `task:olympiad-math-posttrain`). No false supersessions of CISPO / Muon2 / OPD / OPSA / VISTA / CANOPY / SAO / ES-reasoning / Miles / NeoHorse-1 / mini-SWE-agent / Iris / Poolside.
- Skipped WATCH: AdamX 2609.11867, unified per-token OPD gating 2609.11768, AgentGrad, HyQuant, LILA, TF-IDF CE.

### 2026-09-11 — ingest method:nsd (active sibling; does not supersede method:vista / method:cispo / method:opd / method:opsa)
- Added paper:nsd (2609.11699), method:nsd, recipe:nsd. Code: Prongcan/NSD. Wired to task:privileged-teacher-opsd; mention on task:teacher-free-on-policy-self-adaptation and method:opsd-collapse-review.
- Status active. Diverges from a self-generated negative condition instead of imitating privileged traces.
- Evidence: Qwen3-1.7B/4B/8B ΔAvg +2.3 / +7.5 / +6.0 vs OPSD/Intuitor/TTRL (Table 1, arXiv:2609.11699); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains privileged-teacher first hop; CISPO remains Pass@1; OPD remains matching distill; OPSA remains teacher-free; opsd-collapse-review stays the niche survey.

### 2026-09-11 — ingest method:musec (active Muon stability plug-in; does not supersede method:muon2 / method:muonclip-kimi-k2)
- Added paper:musec (2609.11655), method:musec, recipe:musec (Soft Musec stub on kellerjordan/modded-nanogpt). Wired to task:llm-pretraining-optimization; mention on task:pretrain-dense-7b.
- Status active. Spectral clip of momentum singular values vs Muon flattening.
- Evidence: Soft Musec stays stable where Muon variants diverge on modded-nanogpt; matches them when already well-tuned (arXiv:2609.11655); verified: true; evidence_level: preprint.
- Scope checks: Muon2 remains ~7B optimizer; MuonClip remains trillion-scale MoE recipe.

### 2026-09-11 — ingest method:nemotron-imo-gold (new task:olympiad-math-posttrain; does not supersede method:cispo / method:nemotron-3-ultra)
- Added paper:nemotron-imo-gold (2609.10712), method:nemotron-imo-gold, recipe:nemotron-imo-gold, task:olympiad-math-posttrain. Reverse redirect on task:math-code-rl-dense. Cross-link method:nemotron-3-ultra.
- Status active. SFT+RL specialists + NL generate–verify–refine TTC. Artifacts: NVIDIA-NeMo/Skills recipes/nemotron-imo-tts; NeMo-RL imo-26-ultra-v3 guide; nvidia/Nemotron-3-Labs-Ultra-Math-{SFT,RL}.
- Evidence: IMO 2026 30/42 gold threshold (arXiv:2609.10712); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; Ultra remains the base architecture; OLMo-3 remains instruct SFT.

### 2026-09-11 — ingest method:ncp-archpreview (new task:latent-space-lm-pretrain; experimental; does not supersede method:muon2 / method:olmo-3)
- Added paper:ncp-archpreview (2609.10715), method:ncp-archpreview, recipe:ncp-archpreview, task:latent-space-lm-pretrain. Reverse redirects on task:llm-pretraining-optimization / task:pretrain-dense-7b / task:open-data-recipe.
- Status experimental. Joint NTP + Next Concept Prediction; 8.9B on 5.73T Dolma-3. Weights: ArchSpace-Collection/ncp-archpreview. Eval: LUMIA-Group/ncp_olmo_eval.
- Evidence: 51.3% tokens to match OLMo-3-7B Stage-1 loss; +2.45 macro; +5.99 GSM8K (arXiv:2609.10715); verified: true; evidence_level: preprint.
- Scope checks: Muon2 remains the optimizer; OLMo-3 remains the open mix.

### 2026-09-11 — ingest method:harness-onpolicy-correction (niche gotcha; does not supersede method:mini-swe-agent / method:miles / method:neohorse-1)
- Added paper:harness-onpolicy-correction (2609.09134), method:harness-onpolicy-correction, recipe:harness-onpolicy-correction (stub; no official code). Wired to task:software-engineering-agent-harness / task:agent-harness-runtime / task:agentic-rsi-routing-posttrain.
- Status niche. Full expert-trajectory LoRA-SFT after model-specific harness evolution regresses (−4 to −30 pts); on-policy failing-turn rewrite is the fix.
- Evidence: all seven enterprise tasks, Qwen3-Coder and Gemma 4 (arXiv:2609.09134); verified: true; evidence_level: preprint.
- Scope checks: mini-SWE-agent remains the harness; Miles remains the stack; NeoHorse-1 remains RSI routing post-train.

### 2026-09-11 — ingest method:partial-reasoning-traces (active SFT-data plug-in; does not supersede method:olmo-3 / method:nemotron-cascade-2)
- Added paper:partial-reasoning-traces (2609.07103), method:partial-reasoning-traces, recipe:partial-reasoning-traces. Code: naver-ai/revisiting-trace. Wired to task:instruct-sft-alignment; mention on task:math-code-rl-dense.
- Status active. Full long CoT SFT is overfed; partial/truncated traces work; intermediate tokens contribute little.
- Evidence: EMNLP 2026 Findings; attention + token-removal studies (arXiv:2609.07103); verified: true; evidence_level: peer-reviewed.
- Scope checks: OLMo-3 / Nemotron-Cascade 2 remain instruct defaults; CISPO remains Pass@1.

### 2026-09-11 — ingest method:moe-data-repetition (niche gotcha; does not supersede method:deepseek-v4 / method:kimi-k3)
- Added paper:moe-data-repetition (2609.11917), method:moe-data-repetition, recipe:moe-data-repetition (no code). Wired to task:pretrain-moe-frontier / task:train-moe-nvl72.
- Status niche. MoEs degrade from ~4× repeats; dense 80M tolerated 8×; effect scales with total params.
- Evidence: 80M–1B active / 8.5B total (arXiv:2609.11917); verified: true; evidence_level: preprint.
- Scope checks: DeepSeek-V4 / Kimi-K3 remain MoE architecture defaults.

### 2026-09-11 — ingest method:t1-terminal-rl (active; does not supersede method:canopy / method:sao / method:miles)
- Added paper:t1-terminal-rl (2609.11042), method:t1-terminal-rl, recipe:t1-terminal-rl. Host: THUDM/slime v0.3.0. Project: jyyang26.github.io/t1. Wired as mention on task:outcome-only-long-horizon-agent-rl / task:frontier-rl-posttrain-stack / task:agentic-async-rl.
- Status active. 122B MoE terminal RL, TITO + R3. Not a new first hop.
- Evidence: Terminal-Bench 2.1 43.8%→64.0%; Long-Horizon Terminal Bench 27.9% (arXiv:2609.11042); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains AppWorld coverage; SAO remains async algorithm; Miles remains the production stack.

### 2026-09-09 — refine 2026-09-09 sweep (OPRD code, VERPO, RPB, group-correlation, OPSD collapse review)
- Corrections on the open PR: OPRD recipe now points at raymin0223/on_policy_reverse_distillation. ACE MoE PEFT was already ingested (`method:ace-moe-peft`, UbiquitousAILab/ACE). No CISPO / Muon2 / OPD / OPSA / CANOPY retarget.
- Added method:verpo (2609.06100), method:rpb (2609.08115), method:rlvr-group-correlation (2609.06386), method:opsd-collapse-review (2608.25936). WATCH skipped: FEE EnvAsScaffold 2609.08404. AnLR-LoRA / MoE HP scaling / AF1 / DataFlex-RL already landed in the first commit.
- Scope checks: VISTA remains privileged-teacher first hop; SAPO remains MoE/VL RLVR; CISPO remains Pass@1.

### 2026-09-09 — ingest method:verpo (active; does not supersede method:vista / method:cispo)
- Added paper:verpo (2609.06100), method:verpo, recipe:verpo (stub; no official code). Wired to task:privileged-teacher-opsd; mention on task:math-code-rl-dense.
- Status active. Privileged evidence as a proposal (Fisher contrast + ZPD gate) on an outcome objective.
- Evidence: five scientific/tool tasks, best-variant averages Qwen3-4B 0.6857 vs 0.6826, Qwen3-8B 0.7058 vs 0.6895, Llama-3.2-1B 0.5657 vs 0.4751 (arXiv:2609.06100); verified: true; evidence_level: preprint.
- Scope checks: VISTA remains privileged-teacher SOTA; CISPO remains Pass@1.

### 2026-09-09 — ingest method:rpb (active MoE routing candidate; does not supersede method:sapo)
- Added paper:rpb (2609.08115), method:rpb, recipe:rpb. Wired to task:math-code-rl-moe. Claimed GitHub naver-ai/rpb was 404 at ingest.
- Status active. Soft router anchoring vs re-applied LBL or unanchored FT.
- Evidence: Moonlight-16B-A3B in-domain 45.77 vs LBL 31.91 vs unanchored 29.44 (arXiv:2609.08115); verified: true; evidence_level: preprint.
- Scope checks: SAPO remains MoE/VL current_sota.

### 2026-09-09 — ingest method:rlvr-group-correlation (niche analysis; does not supersede method:cispo)
- Added paper:rlvr-group-correlation (2609.06386), method:rlvr-group-correlation, recipe:rlvr-group-correlation. Code: ethxin0011/rlvr_group_correlation. Wired as gotcha on task:math-code-rl-dense / method:grpo / method:cispo.
- Status niche. Within-group verifier-error ICC, not an optimizer.
- Evidence: ρ=0.530 [0.500, 0.560] on 24,998 k=8 groups; Kish n_eff=1.70; advantage-sign disagreement ≤0.83% (arXiv:2609.06386); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; sibling gotcha remains paper:spurious-advantage-grpo.

### 2026-09-09 — ingest method:opsd-collapse-review (niche playbook; does not supersede method:vista / method:opsa / method:cispo)
- Added paper:opsd-collapse-review (2608.25936), method:opsd-collapse-review, recipe:opsd-collapse-review (no code). Wired to task:privileged-teacher-opsd and task:teacher-free-on-policy-self-adaptation.
- Status niche. Three levers for OPSD collapse (where / what / when). Survey; no new experiments.
- Evidence: structural review only (arXiv:2608.25936); verified: true; evidence_level: preprint.
- Scope checks: VISTA / OPSA / CISPO first hops unchanged.

### 2026-09-09 — OPRD recipe code pointer (method:oprd already ingested)
- Set recipe:oprd repo_url to https://github.com/raymin0223/on_policy_reverse_distillation. Repo is an early stub at ingest; algorithm snippet unchanged. Does not retarget OPD or CISPO.

### 2026-09-09 — ingest 2026-09-09 weekday SOTA sweep (Miles, NeoHorse-1, ThinkPrior, RouteOPD, TV-OPD, DATPO, OPRD + optionals)
- Added two new first-hop tasks (`task:frontier-rl-posttrain-stack`, `task:agentic-rsi-routing-posttrain`) plus fifteen methods. No false supersessions of CISPO / Muon2 / OPD / OPSA / CANOPY / Poolside / SAO / ES-reasoning / mini-SWE-agent / Iris / Uno / W2S-OPD.
- MUST: Miles, NeoHorse-1, ThinkPrior, RouteOPD, TV-OPD, DATPO, OPRD. OPTIONAL (all landed): ACE MoE PEFT, AnLR-LoRA, KBBQ, AF1, CircuitLens, Online Draft Co-Training, DataFlex-RL, MoE sparsity HP scaling. Skipped none of the requested optionals. Already-in-library items (TGOPD, Uno, FlowBalance, Iris, sparse-OPD, OPD-then-RLVR, GAPO, RISE, layer-dropout) were not re-ingested.
- Scope checks: CISPO, Muon2, OPD, OPSA, CANOPY remain first hops on their tasks. Miles is sota only for the new frontier stack. NeoHorse-1 is sota only for the new RSI routing-harness task.

### 2026-09-09 — ingest method:miles (new task:frontier-rl-posttrain-stack)
- Added paper:miles (2609.08368), method:miles, recipe:miles, task:frontier-rl-posttrain-stack. Reverse redirects on task:industrial-model-building, task:agentic-async-rl, task:software-engineering-agent-harness, task:outcome-only-long-horizon-agent-rl.
- Status sota for the production post-train engine only. Code: radixark/miles.
- Evidence: GLM-5.2 744B-A40B Terminal-bench-2 64× GB300 median 263s (first 30 steps); KL 0.0369; reward 0.438→0.556 single run (Table 9 / Figure 5, arXiv:2609.08368); verified: true; evidence_level: preprint.
- Scope checks: Poolside remains factory process; SAO remains async algorithm; CISPO remains Pass@1; Muon2 remains 7B optimizer; mini-SWE-agent remains the harness.

### 2026-09-09 — ingest method:neohorse-1 (new task:agentic-rsi-routing-posttrain)
- Added paper:neohorse-1 (2609.08183), method:neohorse-1, recipe:neohorse-1, task:agentic-rsi-routing-posttrain. Reverse redirects on SWE harness, SAO, CANOPY, Iris, CISPO, OPD shelves.
- Status sota for routing-harness RSI post-train only. Code: TokenRhythm/NeoHorse. Weights: TokenRhythm/neohorse-1.
- Evidence: 4B 58.94→64.87 and 9B 65.60→69.04 ten-bench macro vs Qwen3.5 same size (Table 1, arXiv:2609.08183); verified: true; evidence_level: preprint.
- Scope checks: mini-SWE-agent remains the harness; SAO remains async; CANOPY remains AppWorld; Iris remains search-agent climbing; CISPO remains Pass@1; OPD remains text distill.

### 2026-09-09 — ingest method:thinkprior (active RLVR data-policy plug-in; does not supersede method:cispo / method:gapo / method:verigate)
- Added paper:thinkprior (2609.09075), method:thinkprior, recipe:thinkprior (stub; project page only). Wired to task:math-code-rl-dense; mention on task:all-zero-verifier-groups.
- Status active. Zero-rollout Beta difficulty prior for GRPO cold-start prompt selection. Loss/optimizer unchanged.
- Evidence: silent groups 23.8%→10.6%; ThinkPrior+DAPO 8256→7381 generated rollouts at 3840-update budget; accuracy +0.7 with CI crossing 0 (arXiv:2609.09075); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; GAPO remains clip-width; VeriGate remains PRM gating; DataFlex-RL is the accuracy-null cousin.

### 2026-09-09 — ingest method:routeopd (active OPD plug-in; does not supersede method:opd)
- Added paper:routeopd (2609.08337), method:routeopd, recipe:routeopd (stub; no official code). Wired to task:student-distillation.
- Status active. Pairwise log-odds transport vs sampled reverse-KL OPD.
- Evidence: four settings macro +2.70 Avg@16 vs sampled-RKL; JustRL-DeepSeek 65.53 vs 63.34 (Table 1, arXiv:2609.08337); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; RA-OPD / IDA-OPD / TGOPD remain sibling plug-ins.

### 2026-09-09 — ingest method:tv-opd (active OPD stability plug-in; does not supersede method:opd / method:ra-opd / method:tropd / method:stable-opd)
- Added paper:tv-opd (2609.08341), method:tv-opd, recipe:tv-opd (stub; no official code). Wired to task:student-distillation.
- Status active. Sign of token advantages ≈ full OPD; TV-shaped shared scale for late training.
- Evidence: late AIME24 49.58 vs Raw 46.11; LateMean 43.06 vs 40.87 (Table 2, arXiv:2609.08341); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; RA-OPD remains trajectory mask; TrOPD remains trust-region matching; Stable-OPD remains control variates.

### 2026-09-09 — ingest method:datpo (active Pass@K sibling; does not supersede method:es-reasoning / method:cispo)
- Added paper:datpo (2609.08650), method:datpo, recipe:datpo (GRPO-Zero host). Wired to task:passk-reasoning-coverage; mention on task:math-code-rl-dense.
- Status active. Difficulty-adaptive sentence-entropy tree-structured PO.
- Evidence: Qwen2.5-3B 22.4/54.9 avg@k/pass@k vs GRPO 20.7/48.2; Qwen3-4B 31.3/60.4 vs GRPO 30.1/58.3 (Table 2, arXiv:2609.08650); verified: true; evidence_level: preprint.
- Scope checks: ES-reasoning remains Pass@K / no-backward first hop; CISPO remains Pass@1.

### 2026-09-09 — ingest method:oprd (active reverse distill; does not supersede method:w2s-opd / method:opd / method:cispo)
- Added paper:oprd (2609.08798), method:oprd, recipe:oprd (stub; no official code). Wired to task:student-distillation. Updated method:w2s-opd differentiation / do_not_use_for.
- Status active. Weak-to-strong: amplify verifier-supported student gradient along teacher policy-shift. Not matching.
- Evidence: 4B→8B math avg 51.91 vs KDRL 43.99 / OPD 39.44; multi-teacher 58.77 vs Mix-RL 47.68 (Tables 1/3, arXiv:2609.08798); verified: true; evidence_level: preprint.
- Scope checks: W2S-OPD remains matching; OPD remains distill default; CISPO remains Pass@1. Table 3 vs W2S-OPD is differentiation, not a graph supersession.

### 2026-09-09 — ingest method:ace-moe-peft (active MoE PEFT; does not supersede method:lr-matters-lora or method:ace)
- Added paper:ace-moe-peft (2609.06072, EMNLP 2026), method:ace-moe-peft, recipe:ace-moe-peft. Wired to task:parameter-efficient-fine-tuning. Slug avoids collision with method:ace (Agentic Context Engineering).
- Status active. Expert-adapter consolidation. Code: UbiquitousAILab/ACE.
- Evidence: best mean on 3/4 MoE backbones; 1.31×–1.48× faster vs expert-wise LoRA (arXiv:2609.06072); verified: true; evidence_level: peer-reviewed.
- Scope checks: lr-matters-lora remains 24GB quality default; method:ace remains agent memory.

### 2026-09-09 — ingest method:anlr-lora (active LoRA LR plug-in; does not supersede method:lr-matters-lora / method:nora)
- Added paper:anlr-lora (2609.05885), method:anlr-lora, recipe:anlr-lora (stub). Wired to task:lora-quality-tuning and task:parameter-efficient-fine-tuning.
- Status active. Anisotropic per-rank learning rates, mean-normalized so the global LR is unchanged.
- Evidence: lift vs uniform-LR LoRA on commonsense / NLG / visual instruction-tuning (arXiv:2609.05885); verified: true; evidence_level: preprint.
- Scope checks: quality default remains vanilla LoRA + rsLoRA + LR sweep; NoRA remains rank-normalize A.

### 2026-09-09 — ingest method:kbbq (active W4A4 niche; does not supersede method:quartet-ii / method:mxfp4-mi355x)
- Added paper:kbbq (2609.08135), method:kbbq, recipe:kbbq (stub). Wired to task:fp4-hardware-training as a mention only.
- Status active. Predictive noise law / spectrum-flattening limits for FP4 W4A4.
- Evidence: outperforms prior flatten SOTA with no extra deploy-time compute (arXiv:2609.08135); verified: true; evidence_level: preprint.
- Scope checks: Quartet-II / MXFP4 remain native FP4 hardware-training current_sota.

### 2026-09-09 — ingest method:af1 (active 1-bit PTQ; does not supersede method:sparse-bitnet)
- Added paper:af1 (2609.06161, EMNLP 2026 Main), method:af1, recipe:af1. Wired to task:1bit-extreme-quantization. Claimed GitHub Kishon-zzx/AF1 was 404 at ingest.
- Status active. Genuine 1-bit PTQ of existing LLMs under a 1.0-BPW budget.
- Evidence: best among compared binarization PTQ; ~2.5× inference vs BF16 (arXiv:2609.06161); verified: true; evidence_level: peer-reviewed.
- Scope checks: Sparse-BitNet remains native 1.58-bit pretrain; ScaleQ-1.58 remains ternary post-train.

### 2026-09-09 — ingest method:circuitlens (active RLVR data-selection signal; does not supersede method:cispo)
- Added paper:circuitlens (2609.07183, EMNLP 2026 Findings), method:circuitlens, recipe:circuitlens (stub). Wired to task:math-code-rl-dense.
- Status active. CRS circuit-engagement ranking; low-engagement decile wins on 7B medium math.
- Evidence: lowest-CRS decile +2.0 / +1.6 / +2.9 pp vs random on GSM8K / OlympiadBench / Minerva (arXiv:2609.07183); verified: true; evidence_level: peer-reviewed.
- Scope checks: CISPO remains Pass@1; ThinkPrior remains silent-group prior; DataFlex-RL remains the accuracy-null.

### 2026-09-09 — ingest method:online-draft-cotrain (niche; does not supersede method:miles / method:uno)
- Added paper:online-draft-cotrain (2609.07108), method:online-draft-cotrain, recipe:online-draft-cotrain. Wired to task:frontier-rl-posttrain-stack; mention + redirect from task:diffusion-augmented-ar.
- Status niche. Speculative decoding co-train for long-context RL. Code: NVIDIA-NeMo/RL#3698.
- Evidence: drafts track the policy through 122B / 256K CP with rollout and e2e speedups (arXiv:2609.07108); verified: true; evidence_level: preprint.
- Scope checks: Miles remains the frontier stack; Uno remains diffusion-augmented AR serving; CISPO remains Pass@1.

### 2026-09-09 — ingest method:dataflex-rl (active negative result; does not supersede method:cispo / method:thinkprior)
- Added paper:dataflex-rl (2609.06107), method:dataflex-rl, recipe:dataflex-rl (stub). Wired to task:math-code-rl-dense.
- Status active. Controlled finding: RLVR data policies do not beat uniform GRPO at 95% CI.
- Evidence: uniform +7.76 pp vs untrained on Qwen2.5-7B-Base 12-bench; no selection method 95% CI vs uniform excludes 0 (arXiv:2609.06107); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1; ThinkPrior remains the waste-cut prior (not an accuracy claim).

### 2026-09-09 — ingest method:moe-sparsity-hp-scaling (active MoE HP guidance; does not supersede method:deepseek-v4 / method:kimi-k3)
- Added paper:moe-sparsity-hp-scaling (2609.08690), method:moe-sparsity-hp-scaling, recipe:moe-sparsity-hp-scaling (stub). Wired to task:pretrain-moe-frontier.
- Status active. LR/batch vs activation-ratio transfer laws.
- Evidence: ~1,800 MoE pretrain runs; held-out 12B 1/64 predicted HPs close to observed optima (arXiv:2609.08690); verified: true; evidence_level: preprint.
- Scope checks: DeepSeek-V4 / Kimi-K3 remain architecture current_sota; Muon2 remains dense optimizer.

### 2026-09-08 — catch-up ingest method:iris / method:sparse-opd-supervision / method:opd-then-rlvr (completes the weekday sweep to seven)
- Completes the 2026-09-08 weekday sweep. Original four (FlowBalance, TGOPD, OT optimizer schedules, Uno) unchanged. Added Iris (new `task:web-search-agent-rl`), sparse OPD supervision, and OPD-then-RLVR. No false supersessions of CISPO / Muon2 / OPD / OPSA / CANOPY / RISE / GAPO / OPDVR / SAO / mini-SWE-agent / FoldGRPO.
- Still skipped (WATCH): FactoSR, Refuse-without-Refusal, over-editing, CoSkill, ConsensusBench, Multi-Harness RL, Scale-QLoRA, Train-What-You-Deploy, OPSD survey 2608.25936, EmbodiedSkills, ENEAS, revision-propagation, 2609.04575, 2609.04453, 2609.05309, 2609.05274.
- Scope checks: CISPO, Muon2, OPD, CANOPY, SAO remain first hops on their tasks. Uno remains sota only for `task:diffusion-augmented-ar`. Iris is sota only for the new search-agent task.

### 2026-09-08 — ingest method:iris (new task:web-search-agent-rl)
- Added paper:iris (2609.04304), method:iris, recipe:iris, task:web-search-agent-rl. Reverse redirects on task:agentic-async-rl, task:outcome-only-long-horizon-agent-rl, task:long-horizon-tool-agent, task:software-engineering-agent-harness, task:math-code-rl-dense.
- Status sota for live-web search-agent training only. Code/weights: AllSpark-Research/Iris.
- Evidence: Iris-mini 82.2/84.8/86.9/52.3 and Iris-pro 88.6/85.1/92.9/56.4 on BrowseComp / BrowseComp-ZH / DeepSearchQA / HLE-text with discard-all CM (Table 1); no-CM BrowseComp 64.7 / 72.6 (Table 2, arXiv:2609.04304); verified: true; evidence_level: preprint.
- Scope checks: CANOPY remains AppWorld; SAO remains async; mini-SWE-agent remains the harness; FoldGRPO remains folding; CISPO remains Pass@1.

### 2026-09-08 — ingest method:sparse-opd-supervision (active OPD plug-in; does not supersede method:opd / method:cispo)
- Added paper:sparse-opd-supervision (2609.04565), method:sparse-opd-supervision, recipe:sparse-opd-supervision (stub; no official code). Wired to task:student-distillation; optional mention on task:math-code-rl-dense.
- Status active. Keep-mask on sampled-token OPD: 1–2 tokens (~0.05%) can match/beat full-token OPD.
- Evidence: Family 8 avg@8 mean pctltail 0.05% 30.1 vs plain OPD 27.5; Family 9 minmaxtok 49.3 vs plain 47.5 vs teacher 46.8 (Tables 3/5, arXiv:2609.04565); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; CISPO remains Pass@1; IDA-OPD remains the entropy-shrink plug-in.

### 2026-09-08 — ingest method:opd-then-rlvr (active stacking order; does not supersede method:opd / method:cispo / method:opdvr)
- Added paper:opd-then-rlvr (2609.04108), method:opd-then-rlvr, recipe:opd-then-rlvr. Wired to task:student-distillation and task:math-code-rl-dense; related mention on task:distill-reasoner-verifier. Code: StringNLPLAB/opd-rlvr.
- Status active. OPD then RL beats pure OPD, pure GRPO, and joint one-step fusion. Not a graph supersession of the algorithms.
- Evidence: logic pass@1 mean 80.6 vs GRPO 49.4 vs OPD 53.9 vs KDRL 62.8; math 31.8 vs OPD 31.0 vs GRPO 28.4 (Table 2, arXiv:2609.04108); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; CISPO remains Pass@1 RLVR (paper RL stage is GRPO); OPDVR remains single-step gated OPD+RLVR.

### 2026-09-08 — ingest 2026-09-08 weekday SOTA sweep (FlowBalance, TGOPD, OT optimizer schedules, Uno)
- Added four methods without stealing CISPO / Muon2 / OPD / OPSA / CANOPY / RISE / GAPO current_sota. Uno is sota only for the new `task:diffusion-augmented-ar`. Per-method receipts follow.
- Skipped (WATCH only): 2608.25936 OPSD critical review; EmbodiedSkills; ENEAS; revision-propagation; training-free MoE expert halving (2609.04575); expert pruning under over-dispersion (2609.04453); mHC residual analysis (2609.05309); Speculative Uncertainty draft-gate (2609.05274). Tue arXiv /new still showed Mon 7 Sep listings at sweep time; HF Daily Papers 2026-09-08 used as extra signal.
- Scope checks: no half supersessions; CISPO, Muon2, OPD remain first hops on their tasks.

### 2026-09-08 — ingest method:flowbalance (active; does not supersede method:cispo / method:opsa / method:opd / method:vista / method:u-opsd / method:rise / method:canopy)
- Added paper:flowbalance (2609.03241), method:flowbalance, recipe:flowbalance. Wired to task:math-code-rl-dense; related mentions on task:teacher-free-on-policy-self-adaptation and task:privileged-teacher-opsd.
- Status active. Privileged same-model token logp-gains aggregated to trajectory self-guidance, sign-gated by verifier group advantage, fitted by profiled trajectory balance. Code: alexhuang13/FlowBalance.
- Evidence: Qwen3-4B five-bench avg 64.26 vs FlowRL 63.22 vs GRPO 62.31; Qwen3-8B 67.61 vs 65.85 / 65.49; AIME24@16 89.33 vs FlowRL 86.67 (Table 1, arXiv:2609.03241); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1 default; OPSA remains supervision-free; VISTA remains privileged-teacher adaptation.

### 2026-09-08 — ingest method:tgopd (active OPD plug-in; does not supersede method:opd / method:cispo / method:opsa / method:open-mopd)
- Added paper:tgopd (2609.02998), method:tgopd, recipe:tgopd (stub; no official code). Wired to task:student-distillation; optional mention on task:math-code-rl-dense.
- Status active. Prompt-level teacher probes then exclusive dense OPD vs GRPO. Sibling of RA-OPD / IDA-OPD / VISTA.
- Evidence: 4B LCB Vanilla OPD 42.3 closes 21% of 39.4→53.3 gap, TGOPD 47.1 closes 55%; 35B LCB TGOPD 64.0 vs base 61.0 vs teacher 62.7 (only positive transfer); 4B SOPD teacher GPU 9.8%→78.9% (Table 1/3, arXiv:2609.02998); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; CISPO remains Pass@1 RLVR; Open-MOPD remains multi-teacher.

### 2026-09-08 — ingest method:optimizer-memory-schedules (active; does not supersede method:muon2) and thin method:adana
- Added paper:optimizer-memory-schedules (2609.04577), method:optimizer-memory-schedules, recipe:optimizer-memory-schedules (stub; no official code). Wired to task:llm-pretraining-optimization and task:pretrain-dense-7b. Thin method:adana + paper:adana (2602.05298) as the primary ADANA cite; `sota_for: []`.
- Status active. OT horizon changes optimizer rank and optimal LR/WD/memory. WD $\sim\sqrt{\mathrm{OT}}$; LR schedule ranking reverses; longer OT favors longer fixed memory.
- Evidence: 51M $1\times$ linear LR vs $8\times$/$32\times$ cosine; $c_{\mathrm{uniform}}=8\sqrt{f}$; Muon token multiplier vs AdamW $\sim 1.4\times$–$1.7\times$; ADANA equivalent-OT exponent 1.15–1.20 vs AdamW (arXiv:2609.04577); verified: true; evidence_level: preprint. 51M–253M only — not a 7B bake-off.
- Scope checks: Muon2 remains ~7B optimizer; Puro-2B remains consumer ~2B.

### 2026-09-08 — ingest method:uno (new task:diffusion-augmented-ar)
- Added paper:uno (2609.04010), method:uno, recipe:uno, task:diffusion-augmented-ar. Reverse redirects on task:posttrain-diffusion and task:llm-pretraining-optimization.
- Status sota for diffusion-augmented AR serving/train-addon only. Code: ifm-ai/uno.
- Evidence: 8B Uno SWE-Verified 68.4 vs DiffusionGemma 18.7; system throughput 5255 vs 1136 / 1197 tok/s; Uno Qwen 1.6× vs base AR at max H200 batch, >5700 tok/s (Table 1 / §5.2, arXiv:2609.04010); verified: true; evidence_level: preprint.
- Scope checks: does not supersede method:diffusion-opsd, method:self-opd, method:muon2, or method:cispo.

### 2026-09-07 — ingest 2026-09-07 weekday SOTA sweep (GAPO, RISE, layer-dropout, OPD hard-CoT, PTA)
- Added five active/niche methods without stealing current_sota. CISPO, OPD, OPSA, Muon2, CANOPY, SAO, and FoldGRPO remain first hops. Per-method receipts follow.
- Skipped (WATCH only): Iris 2609.04304 (search-agent SFT-RL climbing recipe; domain-specific); ACE expert skipping 2609.05228 (training-free MoE inference); MaxKernel 2609.04523 (TPU kernel agents); mHC residual analysis 2609.05309 (interpretability of existing mHC).
- Scope checks: no half supersessions; cheat-sheet first hops unchanged.

### 2026-09-07 — ingest method:pta (active; does not supersede method:opd / method:cispo / method:canopy / method:sao / method:foldgrpo)
- Added paper:pta (2609.04773, EMNLP 2026 Main), method:pta, recipe:pta. Wired to task:student-distillation; related mentions on task:long-horizon-tool-agent and task:agentic-async-rl.
- Status active. OPKD for tool-using agents: student-induced but teacher-committed rollouts; chunk-level verification + turn-level commitment; persistent lookahead. No official GitHub.
- Evidence: Search-R1 PTA+RL macro best@4 34.59 vs OPKD+RL 32.07; DeepEyes 70.00 vs 67.20; lookahead 0.644 vs 0.519 samples/s (arXiv:2609.04773); verified: true; evidence_level: preprint (EMNLP accept noted).
- Scope checks: OPD remains text distill; CISPO remains Pass@1 RLVR; CANOPY remains outcome-only agent RL; SAO remains async policy train; FoldGRPO remains folding.

### 2026-09-07 — ingest method:gapo (active plug-in; does not supersede method:cispo)
- Added paper:gapo (2609.00444, EMNLP 2026 Main), method:gapo, recipe:gapo. Wired to task:math-code-rl-dense.
- Status active. Adapts GRPO/GSPO IS-ratio clip to rollout advantage (reverse-KL trust-region). No reward shaping. Code: Sheng-J/GAPO.
- Evidence: R1-Distill-Qwen-1.5B AIME24 Pass@1/16 GAPO 44.0/76.7 vs GSPO 41.3/73.3; DeepCoder LCB-v5 24.8 vs 22.4 (arXiv:2609.00444); verified: true; evidence_level: preprint (EMNLP accept noted).
- Scope checks: CISPO remains Pass@1 default; OPD / OPSA / CANOPY unchanged.

### 2026-09-07 — ingest method:rise (active; does not supersede method:opd / method:cispo / method:opsa)
- Added paper:rise (2609.05295), method:rise, recipe:rise. Wired to task:student-distillation; related mentions on task:math-code-rl-dense and task:teacher-free-on-policy-self-adaptation.
- Status active. Synthetic teacher from the model's own RLVR trajectory via param/logit extrapolation. No official GitHub.
- Evidence: Qwen3-8B Math Avg RISE (weight) 62.7 vs GRPO 60.0; OLMo3-7B 56.4 vs 47.6; ALFWorld 84.4 vs 75.0 (arXiv:2609.05295); verified: true; evidence_level: preprint.
- Scope checks: OPD remains single-teacher distill; CISPO remains labeled RLVR; OPSA remains supervision-free; VISTA remains privileged-gold OPSD.

### 2026-09-07 — ingest method:layer-dropout (active; does not supersede method:muon2)
- Added paper:dont-drop-dropout (2609.05275, ICML 2026 extended), method:layer-dropout, recipe:layer-dropout. Wired to task:llm-pretraining-optimization, task:pretrain-dense-7b; optional note on task:budget-consumer-pretrain.
- Status active. Structured layer dropout with $r_{\mathrm{train}}=1/\rho$. Practical code: torchtune layer_dropout.py / fairseq LayerDrop (override residual scale).
- Evidence: 1.8B val 1.836 vs dense 1.849 at 15% FLOP save; 8.2B 25% FLOP save; ~1.5× self-speculative inference (arXiv:2609.05275); verified: true; evidence_level: peer-reviewed.
- Scope checks: Muon2 remains ~7B optimizer; Puro-2B remains consumer ~2B recipe.

### 2026-09-07 — ingest method:opd-hard-cot-selection (niche; does not supersede method:opd or method:opd-one-example)
- Added paper:opd-hard-cot-selection (2609.05198), method:opd-hard-cot-selection, recipe:opd-hard-cot-selection. Wired to task:student-distillation; cross-linked with method:opd-one-example.
- Status niche. Hard/long-CoT selection on OPD (not high token entropy); 8 hard examples match 17K. Sibling to OPD-II's diversity-vs-volume finding.
- Evidence: R1-Distill-Qwen-1.5B 8-hard avg 53.6 vs 17K 53.7; 7B 8-shot 59.5 vs 59.6 (arXiv:2609.05198); verified: true; evidence_level: preprint.
- Scope checks: OPD remains distill default; OPD-II remains the diversity/volume note.

### 2026-09-04 — ingest 2026-09-04 weekday SOTA sweep (OPD-II, Cliff, CANOPY, DIEM, IDA-OPD, Self-Routing, DRACO, spurious-advantage gotcha)
- Added task:outcome-only-long-horizon-agent-rl (CANOPY current_sota; DRACO active sibling). Plug-ins wired beside CISPO/OPD/VeriGate without stealing current_sota. `paper:spurious-advantage-grpo` is a gotcha only (no new method). Per-method receipts follow.
- Does not supersede method:cispo, method:opd, method:sao, method:opsa, method:mini-swe-agent, method:verigate, method:foldgrpo, method:open-mopd, method:ra-opd, or method:omp2-harness.
- Scope checks: new agent-RL task redirects async → agentic-async-rl, folding → long-horizon-tool-agent, dense math/code → math-code-rl-dense, harness → software-engineering-agent-harness, kernel → agent-harness-runtime. Reverse redirects added on those tasks.

### 2026-09-04 — ingest method:opd-one-example (niche; does not supersede method:opd)
- Added paper:opd-one-example (2609.04172), method:opd-one-example, recipe:opd-one-example. Wired to task:student-distillation; Part-II pointer on method:opd / recipe:opd.
- Status niche. OPD is data-overfed but algorithm-starved: one query recovers most full-data gain; ~16 semantically diverse queries match full-data / MOPD.
- Evidence: R1-Distill-1.5B math avg@16 one-shot 68.5 vs full-data 69.8 at step 300; state coverage 71.5% / 98.9% at 1 / 16 queries (arXiv:2609.04172); verified: true; evidence_level: preprint. Code: Thinking-Space/One-Shot-OPD.
- Scope checks: does not supersede method:opd, method:cispo, method:opsa, method:open-mopd, or method:ra-opd.

### 2026-09-04 — ingest method:cliff (active plug-in; does not supersede method:cispo)
- Added paper:cliff (2609.02817), method:cliff, recipe:cliff. Wired to task:math-code-rl-dense, task:reasoning-rl-alignment, task:all-zero-verifier-groups.
- Status active. First-mistake Pitfall Step → token advantages on GRPO/DAPO-style trainers. Not a PRM. Default λ=0. No public code.
- Evidence: Qwen3-4B math avg Cliff 65.66 vs GRPO 61.68 vs OPD 58.17; abstract +15% vs OPD / +7% vs GRPO across 12 scenarios (arXiv:2609.02817); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1 default; VeriGate remains gated-PRM default; OPD remains distill default.

### 2026-09-04 — ingest method:canopy (new task:outcome-only-long-horizon-agent-rl)
- Added paper:canopy (2609.01245), method:canopy, recipe:canopy, task:outcome-only-long-horizon-agent-rl.
- Status sota for outcome-only long-horizon agent RL when a programmatic checker exists. Code listed: AlibabaResearch/SignalCoverageRL.
- Evidence: AppWorld Feb 2026 leaderboard Qwen3-14B TGC 86.9 / 67.6; SWE-bench Verified Qwen3.5-9B mean@4 31.3 → 47.9 (+16.6) (arXiv:2609.01245); verified: true; evidence_level: preprint.
- Scope checks: does not supersede method:sao, method:foldgrpo, method:cispo, method:mini-swe-agent, method:omp2-harness, or method:draco.

### 2026-09-04 — ingest method:diem (active example-reweight; does not supersede method:cispo)
- Added paper:diem (2608.29252), method:diem, recipe:diem. Wired to task:math-code-rl-dense / task:reasoning-rl-alignment.
- Status active. Gradient-alignment importance + constrained batch reweight. Like GMTS: optional. Code: hrtan/DIEM.
- Evidence: Qwen3-4B five-bench avg 40.66 vs GRPO 37.30; Qwen2.5-VL-7B six-bench 61.8 vs RFT 59.1 (arXiv:2608.29252); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1 default; GMTS remains the token-filter plug-in.

### 2026-09-04 — ingest method:ida-opd (niche sampled-token entropy plug-in; does not supersede method:opd)
- Added paper:ida-opd (2608.29846), method:ida-opd, recipe:ida-opd. Wired to task:student-distillation beside ra-opd / opsa / opd.
- Status niche. Keep entropy-expanding A_y; shrink I_H(y)<0 by |q-p|/(q+p). No public code.
- Evidence: Qwen3-8B pass@16 AIME24/25 83.3/76.7 vs OPD 79.1/70.7; Qwen3-4B AIME24 pass@16 83.3 vs OPD 78.7 (arXiv:2608.29846); verified: true; evidence_level: preprint.
- Scope checks: does not replace CISPO or OPD.

### 2026-09-04 — ingest method:self-routing (active recipe router; does not supersede method:cispo or method:opsa)
- Added paper:self-routing (2609.01422), method:self-routing, recipe:self-routing. Wired to task:math-code-rl-dense / task:reasoning-rl-alignment / task:teacher-free-on-policy-self-adaptation (neighbor only).
- Status active. Sample-level GRPO / OPSD / REG / skip from rollout correctness+confidence. No external teacher. ms-swift code planned, not released.
- Evidence: Qwen3-4B six-bench avg 73.7 vs GRPO 66.8 vs OPSD 70.4; Qwen3.5-4B 86.6 vs 79.8 / 83.0 (arXiv:2609.01422); verified: true; evidence_level: preprint.
- Scope checks: CISPO remains Pass@1 default; OPSA remains teacher-free unlabeled default (Self-Routing's OPSD branch needs gold answers).

### 2026-09-04 — ingest method:draco (active outcome-blind sibling; does not supersede method:canopy)
- Added paper:draco (2609.04094), method:draco, recipe:draco. Wired to task:outcome-only-long-horizon-agent-rl beside CANOPY.
- Status active. Dynamic rubrics + closed-form step credit when no programmatic checker. Code: IBM/draco.
- Evidence: Qwen3.6-27B AppWorld TN TGC p^1 85.3 vs base 69.4 vs outcome-reward GRPO 80.0; τ-bench SR 20.4 vs base 15.8 (arXiv:2609.04094); verified: true; evidence_level: preprint.
- Scope checks: does not supersede method:sao, method:cispo, method:canopy, or method:foldgrpo. Different backbone/protocol than CANOPY's 86.9; not a bake-off.

### 2026-09-04 — ingest paper:spurious-advantage-grpo (gotcha only; no new method)
- Added paper:spurious-advantage-grpo (2609.04063). Updated Gotchas on method:grpo, method:cispo, recipe:cispo, recipe:grpo-trl-training.
- SignBalance is documented in the paper node and is **not** a library method. current_sota unchanged (CISPO).
- Evidence: Qwen2.5-0.5B Avg-8 SignBalance 36.61 vs GRPO 34.24, lift on bounded-answer benches; MATH-7.5K 55.95% bounded answer shapes (arXiv:2609.04063); verified: true; evidence_level: preprint.

### 2026-09-02 — ingest method:omp2-harness (new task:agent-harness-runtime)
- Added paper:harness-playbook (Stencil blog, Can Bölük; no arXiv), method:omp2-harness, recipe:omp2-harness, task:agent-harness-runtime.
- Status sota for production harness-runtime architecture only. Does not supersede method:mini-swe-agent, method:cca, method:openhands-codeact, method:sao, method:foldgrpo, method:rlm, method:magic, method:cispo, method:muon2, method:mcp, or method:ace. omp/Pi are informal predecessors, not library nodes.
- Evidence: Pi official examples 2/78 correct (Appendix A); 5-tool median wall 36.6s vs Codex 42.2s vs Pi 37.0s on task sol (6-run median); renderer 267s → 90ms; speculative compaction ~10% before limit. verified: false; evidence_level: self-reported.
- Scope checks: new agents-shelf task; redirects issue-to-patch/locked eval → software-engineering-agent-harness, train agent RL → agentic-async-rl, dumped long prompt → long-context-prompt-offload, tool protocol → agent-communication. Reverse redirect on the SWE harness task for production engines; that task's current_sota stays mini-swe-agent.

### 2026-09-01 — ingest Agents shelf (harness, RLM, comms)
- Added domain `agents` and method categories `agent-harness`, `agent-protocol`, `agent-memory`, `agent-recursion`.
- New tasks: software-engineering-agent-harness (mini-swe-agent), long-context-prompt-offload (rlm), long-horizon-tool-agent (foldgrpo), agent-communication (mcp), agent-memory (ace), computer-use-agent (claude-computer-use / OSWorld 2.0 paper protocol), multi-agent-orchestration (single-agent-plus-tools; default do not).
- Evidence: official SWE-bench Verified JSON mini+Claude 4.5 Opus (high) 76.8% (2026-02-17); vals.ai locked mini Claude Opus 5 97.00% / DeepSeek V4 Pro 0813 96.40% (2026-09, different snapshot); RLM GPT-5 OOLONG-Pairs d=1 58.0 vs compaction 0.1 (2512.24601); FoldGRPO Seed-OSS-36B BrowseComp-Plus 0.620 vs ReAct 327K+GRPO 0.540 (2510.11967); ACE AppWorld 59.4 vs ReAct 42.4 (2510.04618); OSWorld 2.0 Opus 4.8 20.6% binary / 54.8% partial (2606.29537). Do not mix vals.ai 97% with official JSON 79.2%; do not mix OSWorld 2.0 paper 20.6% with aggregator 70.6%.
- Scope checks: does not retarget CISPO, Muon2, OPD, OLMo-3, poolside-model-factory, BMSSP, OPSA, SAE, MAGIC/Bergson, or SAO (`task:agentic-async-rl` remains SAO). AutoMixer `sota_for` empty. `task:agentic-async-rl` gained a redirect to the harness task for build-not-train; current_sota unchanged.

### 2026-09-01 — ingest method:bergson shelf (new task:training-data-attribution)
- Added task:training-data-attribution; paper:bergson (2606.11660), paper:magic (2504.16430), paper:trackstar (2410.17413), paper:source-tda (2405.12186), paper:ek-fac (2308.03296); method:bergson (active, sota_for empty), method:magic (sota for the new task only), method:trackstar (active), method:ek-fac (active), method:source-unrolling (niche); recipe:bergson-magic-gpt2-wikitext, recipe:bergson-trackstar.
- MAGIC is current_sota for training-data-attribution only (GPT-2 WikiText LDS 0.983). Bergson does not supersede MAGIC (library vs algorithm). No method in this shelf supersedes another. Training defaults unchanged: CISPO, Muon2, OPD family, OLMo-3, factory process, BMSSP, OPSA, SAE (sasa/circuitsteer/fega). AutoMixer pattern: optional factory component, not mix/kernel SOTA.
- Evidence: Bergson Table 1 GPT-2 WikiText FT LDS (50 queries, N=400, Adam) MAGIC 0.983 ± 0.005 vs SOURCE 0.387 vs EK-FAC 0.257 vs TrackStar 0.184; sorted-subset MAGIC 1.000 / EK-FAC 0.865 / TrackStar 0.803; Appendix C 8×A100 grad-dot 72B / EK-FAC 7B (Kronfluence EK-FAC 14B); WMDP bio token reweight +4.61 pp vs unweighted FT +3.11 pp. verified: true; evidence_level: preprint.
- Scope checks: new diagnostic task in interpretability / category data-attribution; redirects mix search → open-data-recipe, SAE → mechanistic-interpretability-dictionaries, factory → industrial-model-building. 405B intro scale recorded as design, not verified.

### 2026-09-01 — receipt: OPSA sweep #12 (4a8406e1)
- Squash-merged ingest of OPSA, NoRA, GMTS, RA-OPD, Qwen3.8-Next, CE-MoE, and GradCodeS, plus new tasks `task:teacher-free-on-policy-self-adaptation` (OPSA) and `task:full-lowbit-finetune` (GradCodeS). Training defaults unchanged: CISPO, Muon2, OPD family, OLMo-3, factory process, BMSSP. Per-method receipts follow.

### 2026-09-01 — integrity: mirror supersedes for method:muon-optimizer
- `method:muon-scalable.supersedes` now includes `method:muon-optimizer` so the existing `superseded_by` pointer is bidirectional. No SOTA retarget.

### 2026-09-01 — ingest method:opsa (new task:teacher-free-on-policy-self-adaptation)
- Added paper:opsa, method:opsa, recipe:opsa, task:teacher-free-on-policy-self-adaptation.
- Status sota for teacher-free / label-free on-policy self-adaptation only. Does not supersede method:cispo, method:opd, method:u-opsd, method:ttpo, method:self-opd, method:vista, or method:j-zero.
- Evidence: Qwen3-1.7B AIME24 Avg@32 48.85 vs base 13.44 vs OPD 32.08 (arXiv:2608.31046); verified: true; evidence_level: preprint.
- Scope checks: new niche; redirects for labeled RLVR, teacher distillation, consensus unlabeled, test-time, data-free, and flow matching.

### 2026-09-01 — ingest method:nora (active; does not supersede method:lr-matters-lora)
- Added paper:nora, method:nora, recipe:nora. Wired to task:parameter-efficient-fine-tuning and task:lora-quality-tuning.
- Status active. Recommended RLVR-stable LoRA upgrade. 24GB quality default remains vanilla LoRA + rsLoRA + LR sweep.
- Evidence: Llama-3.2-3B SFT avg 43.37 vs LoRA 37.93 vs RSLoRA 41.28; RLVR avg 44.4 vs LoRA 42.8 with PiSSA/MiLoRA collapse (arXiv:2608.31036); verified: true; evidence_level: preprint.
- Scope checks: PEFT shelf; no supersession because the paper does not rerun the library LR-sweep protocol of 2602.04998.

### 2026-09-01 — ingest method:gmts (niche token-filter; does not supersede method:cispo)
- Added paper:gmts, method:gmts, recipe:gmts. Wired to task:math-code-rl-dense.
- Status niche. Optional plug-in for GRPO/DAPO/CISPO-family token truncation via |E·ω|.
- Evidence: Qwen2.5-Math-7B DAPO+GMTS 50.14 vs DAPO+ETS 48.81; Qwen3-8B DAPO+GMTS 56.08 vs 53.71 (arXiv:2608.30632); verified: true; evidence_level: preprint.
- Scope checks: in-scope as train-rlvr add-on; CISPO remains Pass@1 default.

### 2026-09-01 — ingest method:ra-opd (niche teacher-OPD filter; does not supersede method:opd or method:opsa)
- Added paper:ra-opd, method:ra-opd, recipe:ra-opd. Wired to task:student-distillation.
- Status niche. Keep trajectories with (2R−1)G≥0; no extra rollouts.
- Evidence: Qwen3-8B-Base math avg@k 49.43 vs OPD 44.34 vs ExOPD 46.95; DeepSeek-R1-Distill-Qwen-7B 69.34 vs OPD 64.43 (arXiv:2608.27960); verified: true; evidence_level: preprint.
- Scope checks: modular filter on teacher OPD; tension with OPSA teacher-noise finding documented, not a supersession.

### 2026-09-01 — ingest method:qwen38-next (active architecture recipe; does not supersede method:muon2 or method:deepseek-v4)
- Added paper:qwen38-next, method:qwen38-next, recipe:qwen38-next. Wired to task:pretrain-moe-frontier, task:pretrain-dense-7b, task:linear-time-sequence-modeling.
- Status active. GDN hybrid + Gated Residual + QSA CPT + off-accelerator n-gram + Muon/AdamW split. Public code is FlashQLA.
- Evidence: 125B-A6B leads 397B-A17B on 8/14 benches at ~1/9 FLOPs; GDN hybrid avg 53.81 vs full attn 49.87; FlashQLA 2–3× forward (arXiv:2608.30320); verified: true; evidence_level: preprint.
- Scope checks: adjacent mHC/AttnRes/GDN; Muon2 and DeepSeek-V4/Kimi-K3 defaults unchanged.

### 2026-09-01 — ingest method:ce-moe (niche MoE layout; does not supersede method:deepseek-v4)
- Added paper:ce-moe, method:ce-moe. No public code; no recipe.
- Status niche. Concentrate experts in fewer routed layers.
- Evidence: 2B–31.5B matched params; 33.3% fewer GPU-hours at 31.5B with better downstream and throughput (arXiv:2608.28511 abstract); verified: true; evidence_level: preprint.
- Scope checks: optional train-moe layout; DeepSeek-V4 / Kimi-K3 remain architecture defaults.

### 2026-09-01 — ingest method:gradcodes (new task:full-lowbit-finetune)
- Added paper:gradcodes, method:gradcodes, recipe:gradcodes, task:full-lowbit-finetune.
- Status sota for fully low-bit code-space fine-tune only. Does not supersede method:aqlora-q or method:quartet-ii.
- Evidence: Llama-3.2-1B-Instruct GSM8K fully 4-bit GradCodeS Full 41.63 vs PV-Tuning 36.92 vs QLoRA-4Merge 24.79 (arXiv:2608.30908); verified: true; evidence_level: preprint.
- Scope checks: new niche; redirects for mixed-precision 4-bit PEFT, native FP4 hardware train, and 24GB quality LoRA.
