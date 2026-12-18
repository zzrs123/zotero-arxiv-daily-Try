# Researcher Tracking - 2026-12-18 (daily)

Total new tracked papers: 4
Highlighted papers: 4

## 1. Can Weight-Space Programming Replace GRPO for LLM Post-Training?

- Authors: Kuiye Ding, Zhen Huang, Han Chen, Ying Zhang, Lu Qin, Hanchen Wang
- Source hits: arxiv
- Matched researchers: Hanchen Wang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: llm agent
- Journal/source: arxiv
- Publication date: 2026-12-16
- Article: http://arxiv.org/abs/2612.25872v1

Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP against GRPO under a matched protocol across language models and four reasoning benchmarks, introducing the Format-Content Split (FCS) to disentangle recovering unparsed correct answers from genuine content improvements. Experiments show that WSP functions as a format and termination repair rather than a substitute for GRPO. Specifically, WSP gains stem from questions whose base answer is unparsed or truncated; on questions with a parsed base answer, WSP improves only one of 20 settings, whereas GRPO improves 12. Ablations explain this pattern: WSP gains come mostly from rescaling the embeddings of one or two tokens, typically the end-of-turn token or the tokens that form the answer tags, which control when the model stops and how it marks its final answer. Consistent with this, the gains from constrained decoding, which needs no training and modifies no weights, match those of WSP, and WSP edits transfer poorly across tasks.

## 2. WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models

- Authors: Xuan Lv, Yuhang Huang, Junyan Xu, Yijie Tang, Zhiyuan Yu, Zhinan Yu, Shilong Zou, Jiazhao Zhang, Xinwang Liu, Wei Chen, Renjiao Yi, Chenyang Zhu, Ruizhen Hu, Kai Xu
- Source hits: arxiv
- Matched researchers: Xinwang Liu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: diffusion
- Journal/source: arxiv
- Publication date: 2026-12-16
- Article: http://arxiv.org/abs/2612.26898v1

Learning from experience collected across embodiments can improve manipulation capabilities and reduce the need to demonstrate every skill on each platform. Video-based World Action Models (WAMs) pursue this goal through joint observation and action prediction, with action representations shaping both cross-robot knowledge sharing and the use of pretrained video priors. We present World Action Image Models (WAIM), which render end-effector poses and gripper states as action-image sequences. A consistent rendering convention provides a common motion target across embodiments, while placing motion in the same visual domain as future observations provides a route for applying pretrained dynamics priors. WAIM jointly predicts action images and future RGB observations with a pretrained video diffusion backbone. Within a jointly trained Mixture-of-Transformers architecture, lightweight embodiment-specific decoders read shared visual features to generate numerical actions. WAIM benefits from additional cross-embodiment demonstrations with target-embodiment action-labeled data held fixed, and transfers skills to target-robot tasks demonstrated only by other robots. Trained on around 7,000 hours of cross-embodiment demonstrations, a single model achieves state-of-the-art performance on LIBERO, LIBERO-Plus, RoboTwin 2.0, and RoboColiseum without benchmark-specific post-training. Across three real-world tasks on Franka and AgiBot G2, one jointly trained WAIM model outperforms the separately trained $π_{0.5}$ by 10.84 percentage points in average success rate.

## 3. DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation

- Authors: Xiangyu Chen, Chuhao Zhou, Jiaxiao Shi, Yuxuan Hu, Yue Yang, Jianfei Yang
- Source hits: arxiv
- Matched researchers: Yuxuan Hu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-16
- Article: http://arxiv.org/abs/2612.25982v1

Diverse hardware, sensing modalities, and learning algorithms offer complementary capabilities for dexterous manipulation, but fragmented implementations hinder their systematic investigation and integration. We present DextraVerse, a unified and versatile research platform that addresses this fragmentation through shared control and data interfaces connecting teleoperation, multimodal sensing, imitation learning (IL), reinforcement learning (RL), and execution in simulation and on real robots. These interfaces support two complementary capabilities: identifying common patterns across learning paradigms and combining platform components into new manipulation workflows. Tactile representation benchmarks across IL and RL reveal that compact force-based inputs can improve task performance, while deformation maps offer substantial benefits in selected evaluations but remain challenging to exploit consistently. To demonstrate component integration, we use simulation-trained RL hand skills to assist real-world demonstration collection for downstream IL, enabling a single operator to collect approximately 75 demonstrations per hour. Tactile-informed rewards provide another example of component integration, using contact information to guide finger participation and grasp configuration. To support further extension of these workflows, DextraVerse provides Repository Retrieval Maps for AI-assisted development. A seven-agent study reports average reductions of 51.3% in repository-inspection calls and 25.2% in token usage with these maps across the full sample. Together, these studies demonstrate DextraVerse's utility as a reusable experimental foundation for investigating sensing and learning choices and integrating complementary components for multifingered dexterous manipulation.

## 4. JevAgent: Bringing Decision Models into Agent Systems

- Authors: Tao Zhang, Ziqi Zhang, Zongyang Ma, Kang Rong, Yuxin Yang, Nian Liu, Bing Li, Chunfeng Yuan, Dongnuan Cai, Yifan Sun, Fengyun Rao, Jing Lyu, Weiming Hu
- Source hits: arxiv
- Matched researchers: Ziqi Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-16
- Article: http://arxiv.org/abs/2612.26255v1

Existing agent systems typically make decisions in a System 2-like manner, relying on Large Language Models to generate a chain of thought before predicting the next action, and the latency of sequential token generation restricts their applicability to tasks that demand rapid responses. To investigate whether agents can respond quickly while performing long-horizon tasks effectively, we propose JevAgent, which for the first time introduces Jev to select the next action in an interactive environment through a single forward pass, emulating System 1 decision-making. We first build Jev by replacing the vocabulary prediction head of a pretrained Vision-Language Model with a linear decision head. Then the Jev model is fine-tuned on general vision-language understanding tasks to develop preliminary decision-making capabilities, and further trained on single step decisions from expert trajectories to adapt interactive tasks. Finally, reinforcement learning is applied using task-level rewards to improve long-horizon sequential action selection, with importance sampling over decision steps to reduce the computational cost of policy updates. Extensive experiments show that JevAgent ranks first in four of the six BALROG games, and also outperforms leading mobile GUI agents in step accuracy on AndroidControl and task success rate on AndroidWorld. These results highlight the potential of Jev-based agent systems for interactive tasks.
