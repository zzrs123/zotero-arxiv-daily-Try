# Researcher Tracking - 2026-12-30 (daily)

Total new tracked papers: 3
Highlighted papers: 3

## 1. Programmatic Reasoning with Structural Schema: A Unified Framework for Multi-Table Inference

- Authors: Jialin Chen, Brandon A. Mayer, Mikhail Galkin, Sami Abu-El-Haija, Rex Ying, Bryan Perozzi
- Source hits: arxiv
- Matched researchers: Bryan Perozzi
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-28
- Article: http://arxiv.org/abs/2612.44086v1

Large language models (LLMs) have shown strong performance in single-table reasoning but struggle to generalize to multi-table scenarios due to schema heterogeneity, long input contexts, and the lack of structural awareness. We introduce StrucTab-R1, a schema-centric reasoning framework that decouples relational reasoning from raw data exposure. Our approach encodes relational databases as heterogeneous schema graphs, where tables, columns, and foreign-key constraints form distinct node and edge types, and employs a heterogeneous graph encoder with question-conditioned cross-attention pooling to distill compact, semantically grounded schema tokens. Rather than serializing table rows into the context, the LLM plans over the schema representation and emits a Chain-of-Execution: an executable reasoning trace that first identifies the relevant schema subgraph and then performs a sequence of composable tool-function calls (e.g., filter, join, aggregate). These calls are executed externally, with compact observations returned to support subsequent reasoning steps. This design confines the model's attention to relevant subgraphs, mitigating hallucinations in multi-hop join reasoning. To further improve reliability, we train the model with supervised traces followed by structure-aware reinforcement learning, where the reward jointly optimizes answer correctness, schema-region precision, and execution consistency. Experiments on single-table and multi-table benchmarks show that StrucTab-R1 improves execution accuracy over strong general-purpose and table-specialized LLMs and remains effective on large-schema settings where raw-context baselines fail.

## 2. FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL

- Authors: Zhanxiang Cao, Simiao Wang, Mingrui Yu, Jiaxi Huang, Liangyu Qin, Xiaofan Li, Tianyue Zhan, Haoyang Li, Liyun Yan, Yang Zhang, Keqi Zhu, Yizhi Chen, Shengcheng Fu, Chuxuan Huang, Jiangwei Zhong, Qiao Sun, Chen Zhang, Hanqing Cui, Yufei Jia, Yue Gao
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-28
- Article: http://arxiv.org/abs/2612.45543v1

Generalist humanoid whole-body tracking seeks one onboard controller for hundred-thousand-clip motion libraries. Differentiable world-model reinforcement learning (MBRL) has compressed such training from week-long GPU clusters to a single GPU, but learned dynamics surrogates trade fidelity for speed: prediction errors can compound into closed-loop global drift, and discontinuous contacts, strong domain randomization, non-flat terrain, and new morphologies strain surrogate accuracy. We ask whether off-policy model-free RL (MFRL), trained directly inside rigid-body physics, can reach the same single-GPU regime. We present FlashMimic, an algorithm-system co-design that pairs a batch-independent residual policy and per-channel distributional value decomposition with single-process dual-stream CUDA graphs and host-pinned zero-copy motion storage. Trained for 1.5 h on one H200 GPU, FlashMimic completes 99.97% of a 129k-clip library fall-free with sub-centimeter local error and 58.9% lower mean root drift than the equal-budget PartyMimic world model; it generalizes to 52 held-out actors (94.13% strict), training-excluded LAFAN1 (62.45% strict), and unseen MotionDecode-228 with the lowest root drift among compared methods. World models retain higher survival on supine floor recovery, while in controlled same-engine experiments our MFRL agent tracked more accurately than our own world-model implementation on flat ground, sharp-edge terrain, multi-contact recovery, and unobservable disturbances. The same framework trains unsharded on consumer GPUs, extends to elevation-aware terrain and a second humanoid morphology, and a hardware-randomized variant runs on a physical Unitree G1 without real-world fine-tuning.

## 3. MimicDuo: Co-Designed Differentiable Physics and Policy Learning for General Humanoid Motion Tracking in Minutes

- Authors: Yufei Jia, Zhanxiang Cao, Simiao Wang, Zifan Wang, Meng Li, Heng Zhang, Hanqing Cui, Yue Gao, Mingrui Yu
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-28
- Article: http://arxiv.org/abs/2612.45358v1

Training one whole-body humanoid tracking policy on a hundred thousand motions involves two time scales: pose error is local and correctable as it appears, while falls often stem from yaw or gait-phase drift begun seconds earlier. Short-window differentiable simulation gives accurate gradients but cannot see such drift, so existing methods screen the library with a learned world model. Finding drift needs only full-clip forward rollouts, and correcting it only short-window gradients: the state the policy reaches, not the gradient, should cross the long horizon. The simulator must sweep the library repeatedly and backpropagate through short windows in little memory, on the same dynamics, so algorithm and engine must be co-designed. We present MimicDuo, which co-designs policy optimization with MotrixGrad, a differentiable solver for a fixed rigid-body topology, and trains on two horizons in one physics simulation without a world model. On a single RTX 5090, evaluated in independent MuJoCo-Warp with self-collision forces on all 129,514 BONES-SEED motions, MimicDuo at 85 seconds surpasses the fastest world-model baseline at equal time in return, failures, global error, and self-contact. After about 15 minutes, all three seeds reach zero failures, with 30% lower global error and the highest zero-shot return on an unseen library.
