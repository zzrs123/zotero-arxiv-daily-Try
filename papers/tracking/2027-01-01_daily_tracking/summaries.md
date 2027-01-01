# Researcher Tracking - 2027-01-01 (daily)

Total new tracked papers: 2
Highlighted papers: 2

## 1. DriveOPD: Multi-Teacher On-Policy Distillation for Closed-Loop Autonomous Driving

- Authors: Yubing Gao, Rui Cai, Qifeng Li, Zhiliu Liu, Xinyan Chen, Sizhuo Zhou, Neng Zhang, Hang Xu, Xiaosong Jia, Junchi Yan
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-31
- Article: http://arxiv.org/abs/2612.49845v1

Combining the complementary strengths of multiple driving experts trained via reinforcement learning (RL) offers an appealing route to a unified planner with strong closed-loop performance. However, inefficient exploration complicates expert training, while distribution shifts hinder closed-loop capability transfer. We propose DriveOPD, an efficient framework that enables specialized policy improvement and closed-loop capability consolidation for flow-matching planners. DriveOPD introduces structured exploration in second-order-difference space, inducing temporally correlated trajectory perturbations for efficient RL. Using this strategy, we first train specialized experts on scenario subsets identified by distinct failure modes. Their complementary capabilities are then distilled into a unified student planner through closed-loop multi-teacher on-policy distillation (OPD). Experts supervise the student at both the environment states induced by its driving decisions and the intermediate flow states visited during trajectory generation. Efficient optimization is achieved through single-point flow approximation for RL and local velocity-field matching for OPD, without backpropagating through full flow integration. Experiments on nuPlan and interPlan demonstrate state-of-the-art planning performance, with DriveOPD outperforming the strongest prior methods by 4.84/2.28 points (NR/R) on Test14-hard and 3.41/7.09 points on interPlan10/Full.

## 2. Momentum Visual Margin for Mitigating Hallucinations in Diffusion Multimodal Large Language Models

- Authors: Yanyu Qian, Yue Tan, Yiming Xu, Xin Zheng, Enguang Zuo, Yixin Liu
- Source hits: arxiv
- Matched researchers: Yixin Liu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: diffusion, large language model, multimodal large language model
- Journal/source: arxiv
- Publication date: 2026-12-30
- Article: http://arxiv.org/abs/2612.48331v1

Diffusion multimodal large language models (dMLLMs) offer a promising paradigm for multimodal text generation but remain vulnerable to hallucinations. During denoising, confidence-based position selection may commit visually unsupported predictions, introducing misleading context for subsequent steps. To address this issue, we propose Momentum Visual Margin, a training-free decoding method that guides position selection using relative visual support. Specifically, we define Visual Margin to assess how the image strengthens or weakens the model's current preference. Then, we introduce candidate-consistent momentum to stabilize this signal and progress-aware weighting to gradually shift emphasis from visual support to prediction confidence as decoding progresses. Together, these components reweight prediction confidence to prioritize visually supported predictions while allowing weakly supported choices to be reconsidered before commitment. Experiments across multiple backbones and benchmarks demonstrate consistent improvements over existing baselines, with ablation and sensitivity analyses supporting the effectiveness and robustness of Momentum Visual Margin.
