# Researcher Tracking - 2026-12-01 (daily)

Total new tracked papers: 8
Highlighted papers: 8

## 1. LAMP: Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs for Generative Recommendation

- Authors: Yixuan Xu, Yuheng Chen, Fan Zhang, Hailin Liu, Zhixi Xiong, Chao Yang, Yang Xiang, Chenji Pan, Can Yang
- Source hits: arxiv
- Matched researchers: Can Yang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.41409v1

Generative recommenders retrieve next items by predicting discrete semantic IDs (SIDs), yet existing decoders face an acute tension among index resolution, decoding efficiency, and multi-intent expressiveness. Autoregressive decoders serialize long codes across multiple backbone passes and risk pruning valid targets via beam search. Parallel decoders score flat codes in one pass, but predicting a single set of position-wise marginals breaks intra-item codeword coupling and can tie unsupported "ghost" tuples with plausible purchases. We introduce LAMP (Language-Aligned Multi-Intent Parallel Decoding), a single-pass generative recommender that preserves codeword coupling by scoring each candidate's complete ID under multiple learned intent slots before pooling via LogSumExp. During training, a soft winner-take-all mixture loss concentrates gradients on slots that better explain the observed target, while two training-only bidirectional language objectives -- next-title prediction and item-text-to-SID alignment through the shared code head -- anchor slot specialization in discrete code space at zero inference cost. Across three Amazon domains and three seeds, LAMP improves NDCG@10 by 25.0-29.9% over RPG; on the same Qwen3-0.6B backbone, it outperforms MiniOneRec-SFT-AR by 89.2-127.9% while cutting single-request p95 latency by 4.7x-11.9x and raising batched throughput by 13.4x-78.3x. Controlled ablations confirm that bidirectional grounding significantly widens the four-slot advantage over single-readout baselines across all three domains, while item-text alignment yields its largest lifts on low-frequency targets (+37.5-71.8%). LAMP further transfers to training-free SimHash IDs, improves on Toys from 0.6B to 4B parameters, and ranks a resampled one-million-item catalog in 24.0 ms at p95.

## 2. Grounding and Communication Effort in Human-Robot Collaboration: The Influence of Robot Response Strategies

- Authors: Yan Zhang, Jarrod Knibbe, Jorge Goncalves, Wafa Johal
- Source hits: arxiv
- Matched researchers: Jorge Goncalves
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.40513v1

Effective human-robot collaboration depends critically on communication. Current robot design often places the communicative work, e.g. grounding (establishing mutual understanding and repairing misunderstandings), on the robot, reflecting a seemingly human-centred goal of minimising human effort. Research on human-human teams, however, suggests that communication is a shared accomplishment, raising the question of whether a robot carrying more of the communicative work actually makes communication feel less effortful for humans. We investigated this question in a mixed-design empirical study with 32 participants, examining how explicitness and correctness of a robot's responses affect participants' perceived grounding and communication effort. The robot responded to participants' instructions either explicitly or implicitly (with or without verbally confirming its understanding), and either correctly or incorrectly interpreted the participants' intent. All participants completed tasks of two severity levels, in which errors carried either low or high consequences. The results show that perceived effort was associated with correctness. Participants experienced correct implicit responses as the least effortful, whereas incorrect implicit responses shifted the burden of detecting and repairing the misunderstanding onto them. In high-severity tasks, however, explicit responses changed this pattern. Participants valued the communication effort shared by both partners over minimising it. These findings suggest a principle of balanced communication effort, context-dependent and shared rather than always minimised, with implications for the design of collaborative robots.

## 3. DUPLEX: A Dual-Plane Architecture for Monitored and Staged Repo-Level Code Repair

- Authors: Yinuo Deng, Kaiyu Deng, Hanchen Wang, Longbin Lai, Shiqi Yang, Ying Zhang
- Source hits: arxiv
- Matched researchers: Hanchen Wang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.40186v1

Recent advances in large language model (LLM)-driven agents have significantly improved software repair automation. While state-of-the-art LLMs achieve strong results, mainstream LLMs are more affordable but often struggle with repo-level repair due to limited controllability and weak long-horizon progress management. We introduce \textsc{DUPLEX}, an end-to-end repo-level repair agent with a two-plane architecture: a Monitor Plane for stagnation detection and context backoff, and a Worker Plane for staged repair under independent contexts with controlled communication. On SWE-bench Verified, \textsc{DUPLEX} improves repair accuracy by 10.0\% over baseline methods with open-source models. These results demonstrate that agent architecture can substantially improve repo-level repair performance across open-source models of different scales.

## 4. Streaming Visual Memory for Generative World-Action Models

- Authors: Shizhuo Zhang, Jiajun Wen, Yuanpeng He, Hao Tang, Fan He, Liang Chai, Hao Wang, Zhiliang Chen, Yifan Zhao, Yuchen Liu, Huixin Zhang, Jianhua Han, Hang Xu, Xiaodan Liang
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.40433v1

Generative world-action models (WAMs) jointly denoise future video and robot actions, yet manipulation often depends on visual evidence that is no longer visible. Explicitly conditioning on past frames increases the context processed at every denoising iteration. We introduce streaming visual memory for generative WAMs, which pairs a compressed visual memory with an efficient streaming procedure for maintaining and using it. Sampled multi-view observations are written patch by patch into a fixed-size memory state with a gated delta rule. The current observation extracts features from the strictly-past state, and the readout enters the video-side condition as memory tokens alongside initial-frame tokens, leaving the backbone unchanged. Across action requests, the state incorporates only newly sampled frames. Within a request, one readout is reused in every denoising iteration. With EWAM as the backbone, we compare this design with No-history, Window-history, and Full-history on six memory-dependent RoboDojo tasks using checkpoints trained for 30K updates. Streaming-history achieves 21.3% success, compared with 7.7%, 18.3%, and 16.7% for No-history, Window-history, and Full-history, respectively, while representing history with a fixed-size state and conditioning sequence. The largest gains occur on Cover Blocks, where success depends on recalling evidence that is no longer visible. On one RTX 5090 with the same rotary-position caching applied to all methods, Streaming-history has a median request latency of 1.119 s, 25% lower than Window-history and a $3.9\times$ paired per-request speedup over Full-history.

## 5. Edge-Colored Clustering with Soft-Penalized Node Deletions

- Authors: Abhinav Sairam, Srikar Yalam, Nate Veldt
- Source hits: arxiv
- Matched researchers: Nate Veldt
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.41816v1

Given an edge-colored hypergraph, the edge-colored clustering (ECC) problem seeks to delete a minimum number of edges in order to remove conflicts, i.e., overlapping edges of different colors. This provides a framework for clustering data based on categorical group interactions. We present algorithms for a new generalization of the problem where one is additionally allowed to delete nodes to resolve conflicts. The cost of node deletion is governed by a tunable parameter, and we provide constant-factor approximation algorithms that work for any choice of parameter. We also show how to obtain approximate solutions for a sequence of parameters while ensuring solutions across different parameters are correlated by a natural nesting property. In particular, if a node is deleted for one value of the penalty parameter, it will also be deleted for all smaller penalty parameter. We demonstrate the performance and utility of our algorithms on hypergraph datasets where node deletions are especially useful for identifying outliers, including results on a new edge-colored hypergraph with over 1 million hyperedges, encoding posts on Stackexchange.

## 6. Teal: Verifiable Kernel Compilation through Instruction-Centric Lifting

- Authors: Shriram Chandran, Alexandru Calotoiu, Marcin Copik, Torsten Hoefler
- Source hits: arxiv
- Matched researchers: Torsten Hoefler
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.41077v1

High-performance tensor kernel compilation faces a two-sided challenge as accelerator hardware diverges. Kernel authors need a way to express target-specific execution schedules without manually encoding low-level pointer addressing, memory layouts, or assembly intrinsics, while compiler engineers need a way to realize schedules on new architectures without requiring custom lowering and transformation passes for every ISA. We present Teal, a two-sided programming model and compiler that treats both the target architecture's hardware specification and the kernel's schedule as programmable inputs to a shared compilation pipeline. On the machine side, a reusable dialect program specifies a target's processor description, memory hierarchy, instruction set, and synchronization protocols. On the client side, a kernel program composes that declared vocabulary over symbolic tensor views using generic operators, processor scopes, and data dependencies. Rather than recovering machine instructions from loop nests, the Teal compiler performs compositional instruction-centric lifting: it combines the machine dialect and client schedule to automatically derive and statically verify tile loops, physical data layouts, memory and register addresses, data dependencies, and synchronization validity. Supporting a new accelerator or instruction set therefore requires programming only its dialect specification and bindings, while reusing the lifting, verification, and composition compiler to provide a compact, statically checked kernel language for a client. We evaluate Teal across heterogeneous architectures and kernels, demonstrating that Teal can represent schedules that match or outperform hand-optimized vendor baselines while enabling high compiler reuse and rapid kernel synthesis on complex pipelines.

## 7. Dynamic Soft Embodiment Grouping for Cross-Embodiment Offline Reinforcement Learning

- Authors: AmirAli Fakhari Zavareh, Jianming Ma, Zhenzhe Sun, Yue Gao
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-11-30
- Article: http://arxiv.org/abs/2611.40344v1

Cross-embodiment offline reinforcement learning offers a potential way to address the limited availability of robot interaction data. It aims to learn a shared policy from datasets collected across robots with different physical configurations. However, these differences can lead to conflicting updates during shared actor training. Existing Embodiment Grouping (EG) uses fixed groups based on robot morphology and does not update their assignments as actor gradients change. We introduce Dynamic Embodiment Grouping (DEG), which periodically combines morphology and current actor-gradient information to refresh groups and compute soft robot contributions to sequential group updates. Across 16 simulated robots, we compare 31 experimental configurations that vary grouping, gradient processing, and policy architecture under a common evaluation protocol. In the evaluated grouping comparisons, soft assignments yield higher mean returns than hard assignments when morphology and gradients are combined; this ordering reverses for gradient-only grouping. Across five seeds on the evaluated 70% Suboptimal Forward dataset, DEG achieves a mean return of 52.79, 4.51 points higher than static EG (48.28), and a standard deviation of 2.13, compared with 5.88 for static EG. However, this improvement is not consistently observed on expert and replay datasets, suggesting that DEG's effectiveness depends on the data regime being evaluated.

## 8. Do single-cell foundation models need 512 dimensions for one number?

- Authors: Lecheng Zhang, Yuhao Yang, Stan Z. Li
- Source hits: arxiv
- Matched researchers: Stan Z. Li
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: annotation, foundation model, model, perturbation, single-cell, single-cell-computation, single-cell-perturbation
- Journal/source: arxiv
- Publication date: 2026-11-29
- Article: http://arxiv.org/abs/2611.40040v1

Single-cell foundation models represent counts through high-dimensional value embeddings or ranked feature tokens. We asked how many dimensions counts need and what the network computes. In a controlled Transformer, a four-dimensional value track separated from a wide gene-identity backbone retains nearly all masked-prediction net gain, and an affine value encoder replaces pretrained value curves with little transfer loss. Across cohorts, clamping detected-gene values retains most gain in annotation, surface-protein prediction and perturbation-shift consistency, consistent with prevalent single-molecule counts. A two-feature encoder combining tie-free rank and within-cell standardised magnitude improves controlled retraining and preserves annotation when grafted onto pretrained scGPT. Gene offsets and three linear cell-level scalars approximate masked prediction and predict responses to count thinning. Depth leads in the controlled model; cell type leads in scGPT. Matched controls show that attribution, attention, dictionary and probe readouts can reflect depth, gene frequency, hub degree or directions that transfer little output.
