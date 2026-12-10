# Researcher Tracking - 2026-12-10 (daily)

Total new tracked papers: 3
Highlighted papers: 3

## 1. Dataset as Policy: Generalizing Dexterity through Agentic Composition

- Authors: Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An, Yuxuan Hu, Yuman Gao, Jianfei Yang
- Source hits: arxiv
- Matched researchers: Yuxuan Hu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-09
- Article: http://arxiv.org/abs/2612.14378v1

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into programs for new tasks. We segment a public 300-hour teleoperation dataset of two 22-DoF tactile hands at changes in hand-object contact into contact snippets, short segments in which a hand grasps, manipulates, or releases an object. Snippets with compatible hand states are linked into a graph, so that motions from different demonstrations can be composed. Given a new instruction, the agent plans a path on this graph, fits each snippet to the object with stereo vision and fingertip touch, and writes the motions that no snippet covers. On a real robot, DaP unscrews the caps of three unseen bottles, picks and places under flashing colored light, and completes an eight-stage task absent from the dataset, without policy training or new demonstrations. Over these tasks, it succeeds in 80% of trials, against 18% for a coding agent without contact snippets and 0% for a VLA model fine-tuned on the same dataset. DaP also turns verified runs into demonstrations that teach a VLA model a new task, which the model then performs faster than DaP.

## 2. TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands

- Authors: Jingliang Li, Jindou Jia, Yuman Gao, Jiahua Dong, Yuxuan Hu, Tuo An, Jinpeng Liu, Daoyuan Zhu, Bofan Lyu, Jiayi Li, Jianfei Yang
- Source hits: arxiv
- Matched researchers: Yuxuan Hu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: flow matching
- Journal/source: arxiv
- Publication date: 2026-12-09
- Article: http://arxiv.org/abs/2612.14276v1

Dexterous hands could let robots handle everyday objects as humans do. Toward this goal, flow-matching policies are increasingly used to imitate dexterous skills from diverse demonstrations. However, when the load, friction, or fragility of an object changes beyond the demonstrations, even policies with tactile input often fail to adapt their grip force, since imitation alone cannot handle such changes. This paper introduces TACT, which adaptively controls the grip force of a flow-matching policy by tuning its initial noise. During training, each demonstration is paired with an initial noise whose component along a fixed force axis increases with its grip force. For an optimally trained policy, we prove that each value of this component commands a fixed quantile of the demonstrated grip forces, so moving the noise along this axis changes how firmly the hand grasps. During execution, TACT moves the noise along this axis toward the grip force that the load requires, in a closed loop with fingertip tactile feedback. With further real-time chunk interpolation, each correction takes effect within the current action chunk, so sudden load changes need not wait for the next policy inference. In simulation, on four tasks with unknown load, friction, and fragility, TACT keeps a stable grasp in 85.7% of episodes, against 57.3% to 73.0% for the same architecture trained with prevalent flow matching, tactile input, or a force condition. On a real hand, it succeeds in 81.3% of 80 trials across two tasks with unknown loads, against at most 51.3% for the baselines.

## 3. Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos

- Authors: Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang
- Source hits: arxiv
- Matched researchers: Ziqi Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-09
- Article: http://arxiv.org/abs/2612.14568v1

Monocular 4D scene reconstruction is a challenging yet important task for immersive 3D applications. Existing optimization-based methods require multi-view inputs and costly per-scene optimization, while camera-controlled video generation lacks explicit 3D representations and demands repeated inference for new camera trajectories; recent feedforward 3D reconstruction models perform well on static scenes but suffer from severe geometric and inter-frame inconsistencies on dynamic scenes. To address these challenges, we introduce Mono4D, a framework built upon geometry-aligned temporal Gaussian consolidation that lifts single-image feedforward 3DGS models to monocular dynamic videos without extra 4D training or per-scene optimization, enabling efficient nearby novel view rendering. Given a monocular video, Mono4D first estimates camera poses and obtains frame-wise 3DGS predictions from the feedforward backbone, then aligns per-frame Gaussian primitives into a shared world coordinate via geometry alignment and cross-frame correspondence. Background Gaussians across frames are aggregated into a globally coherent representation via spatial fusion, while foregrounds are modeled as temporally indexed Gaussian sequences. A boundary-aware Gaussian assignment strategy reduces edge artifacts near fine structures. We further propose motion-aware spatiotemporal Gaussian encoding leveraging spatial sparsity and temporal redundancy via Gaussian pruning, cluster-level motion encoding and residual coding for compact 4D scene representation. Experiments on novel view synthesis benchmarks show that Mono4D outperforms existing approaches for monocular 4D reconstruction in visual fidelity and inference efficiency.
