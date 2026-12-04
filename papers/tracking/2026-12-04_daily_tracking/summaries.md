# Researcher Tracking - 2026-12-04 (daily)

Total new tracked papers: 3
Highlighted papers: 3

## 1. Flow Once, Act Many: Towards Zero-Step Flow Policies for Robot Manipulation

- Authors: Yuxuan Hu, Jindou Jia, Jiaxiao Shi, Xiangyu Chen, Chuhao Zhou, Jiaqi Bai, Yue Yang, Zirui Li, Jianfei Yang
- Source hits: arxiv
- Matched researchers: Yuxuan Hu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-03
- Article: http://arxiv.org/abs/2612.04832v1

Generative policies have become a leading approach to robot manipulation, but larger models increase inference costs on compute-limited platforms. One-step flow policies reduce sampling cost but still repeat visual encoding and flow prediction at every policy query. In this paper, we ask whether the flow vector must be recomputed for every action chunk. We propose 0-step Flow policy (0-Flow), which computes the flow once and reuses it for several subsequent chunks. Our key insight is that, during temporally coherent motion, the latent displacement from recent motion to future actions may remain similar across consecutive queries. In a one-step flow from the robot's history, this displacement is exactly the flow vector, whose prediction dominates inference cost. 0-Flow caches this flow vector and adds it to a starting point encoded from the latest robot states, generating new action chunks with zero flow-network evaluations on reuse queries. A reused vector alone does not guarantee accurate actions, so 0-Flow is trained to predict current actions using earlier flow vectors from the same demonstration. An adaptive reuse gate decides when to recompute. Compared with recomputing at every query, 0-Flow saves 55.4% of inference time on 15 LIBERO tasks and 54.6% on five real-robot tasks, with similar success rates. The adaptive reuse gate trades some time savings for more reliable execution, particularly on long-horizon tasks.

## 2. TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing

- Authors: Baojun Guo, Yingtian Xu, Yi Liu, Liangsong Lu, Qing Zhu, Ziqi Zhang, Siyuan Wang, Yuan Yin, Jiancheng Lai
- Source hits: arxiv
- Matched researchers: Ziqi Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: foundation model
- Journal/source: arxiv
- Publication date: 2026-12-03
- Article: http://arxiv.org/abs/2612.04906v1

Egocentric (EGO) data play a critical role in training robot foundation models. High-quality egocentric data for embodied foundation models can be substantially more useful when paired with accurate hand pose and contact information; such information is currently acquired primarily using sensing gloves. However, sensing gloves alter the visual appearance of the hand, degrading the performance of hand trackers designed for bare hands and thereby reducing hand-tracking accuracy. We present TachinPose-VET, an egocentric 3D hand tracking framework that fuses stereo vision with wrist-local electromagnetic sensing (EMF) and full-hand tactile signals from TachinGlove_Pro-E gloves under optical motion capture (MoCap) supervision. We evaluate four modality configurations on a dataset of 161 synchronized MoCap-supervised sessions using a session-disjoint split. Compared with the EgoHand-based stereo visual baseline, the full model reduces Procrustes-aligned mean per-joint position error (PA-MPJPE) by 27.47%, wrist-relative MPJPE (Rel-MPJPE) by 14.04%, and camera-space absolute MPJPE (Abs-MPJPE) by 4.63%. EMF observations account for most of the articulation improvement, while tactile signals provide additional gains when fused with EMF.

## 3. Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research

- Authors: Bohan Lyu, Hengyu Fu, Zhifei Li, Siqiao Huang, Jiaru Zhang, Fang Wu, Wenduo Cheng, Wenkun He, Zichen Wang, Ji Xie, Shuaike Shen, Bingda Tang, Qixin Xu, Haozhe Jiang, Zixuan Wang, Xingyu Dang, Jingxu Xie, Zhining Zhang, Yucheng Yang, Haixu Wu, Kazusato Oko, Gan Luo, Ruogu Chen, Ming Liu, Jayden Teoh, Kunjun Li, Zirui Wang, Zeyun Deng, Benhao Huang, Sumanth Varambally, Salva Rühling Cachay, Kun Wang, Hantao Lou, Yihan Geng, Hermann Kumbong, Yichuan Wang, Wenhao Chai, Xingyang Li, Runhan Huang, Xiangcheng Zhang, Yanay Rosen, Xinyue Ai, Zeyuan Hu, Evan Trop, Fan Nie, Haotian Ye, Yiran Zhang, Rushi Qiang, Yunjia He, Xinghan Li, Yuetai Li, Xinyang Han, Chengshuai Shi, Yadi Cao, Ruqi Zhang, Ziran Wang, Chao Beyond Zhou, Rose Yu, Serina Chang, Max Simchowitz, Louis-Philippe Morency, Jian Ma, Yilun Du, Kannan Ramchandran, Trevor Darrell, Pieter Abbeel, Jason D. Lee, Jose Blanchet, Jure Leskovec, Ravi Netravali, Tri Dao, Danqi Chen, Jiantao Jiao, Ion Stoica, Dawn Song
- Source hits: arxiv
- Matched researchers: Jure Leskovec
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-02
- Article: http://arxiv.org/abs/2612.03329v1

Large language models (LLMs) now make superhuman progress in fields with reliable verification, like mathematics and theoretical computer science. In empirical machine learning (ML), LLMs have not yet made such a breakthrough, because the field lacks trustworthy verification of progress. Benchmarks for AI-driven ML research have proliferated, but many are built automatically or by crowdsourcing, with limited involvement and validation by domain experts, and recent audits report issues in many of them. We introduce FantasticML, an expert-verified benchmark at the active frontier of ML research, with 48 tasks whose questions are among the most significant and active across its subfields in 2026. Each task re-establishes the frontier of its field by reproducing the competing methods up to the current state of the art. Its environment tests generalization and transfer, lets an agent change anything the question concerns and withstands reward hacking. At least two experts from the relevant field are deeply involved in every aspect of each task, holding it to the field's own standards. We also propose the first scoring rule that models how a research field actually progresses without heuristic anchors. Our results show that frontier LLMs develop methods that outperform the human state of the art on nearly every task. Expert review finds some non-trivial improvements and a few new mechanisms. Most methods, however, show breadth more than depth, exploiting existing techniques without diagnosing why existing methods fall short. All tasks still leave ample headroom above these methods, and we will maintain FantasticML as an open, living benchmark that tracks progress on each research question. To facilitate more efficient model development, we also develop FanML-Alchemy, a lightweight question-answering dataset that predicts a model's performance without agent runs.
