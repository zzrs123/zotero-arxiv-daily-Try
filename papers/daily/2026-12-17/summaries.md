# Paper Daily Reading - 2026-12-17

## 1. SpeCo: Unifying Draft Model Training for Speculative Decoding

- Authors: Peixiang Tan, Shuang Li, Runping Chen, Shuai Yuan, Jihuan Li, Yiran Xiong, Hengan Zhou, Minjie Zhang, Zeyong Cai, Yunxing Chen, Beirong Zhou, Meiqing Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7767700976888827
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23918v1
- PDF: https://arxiv.org/pdf/2612.23918v1
- Local PDF: pdf/2026-12-17_01_SpeCo_ Unifying Draft Model Training for Speculative Decoding.pdf

Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL). However, newly released target models require standalone drafter training, while policy updates during RL may rapidly degrade fixed drafters. We introduce SpeCo, a unified framework supporting both standalone pre-training and online co-training alongside iteratively updated RL policies. For standalone training, SpeCo decouples target feature generation from drafter optimization via asynchronous execution and reference-based delivery. For online co-training, SpeCo reuses rollout responses and captures target features during existing old-policy computations, eliminating redundant forward passes. Furthermore, acceptance-guided control and coordinated weight publication minimize adaptation overhead across synchronous and asynchronous RL, while Bubble Time overlaps drafter updates with rollout idle windows. By reusing RL computation and hiding adaptation overhead, SpeCo accelerates RL training while producing an optimized drafter on the fly. Experiments with Qwen3-8B demonstrate that SpeCo achieves rollout and end-to-end training-step speedups of $2.80\times$ and $1.50\times$ on GPUs, and $2.68\times$ and $1.58\times$ on NPUs, respectively, including all online adaptation costs. In standalone training, SpeCo matches mainstream acceptance lengths across two hardware platforms and five datasets, while timing measurements further exhibit modestly lower training step latency and reduced data waiting overhead. Code is released at https://github.com/verl-project/verl-SpeCo.

## 2. EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback

- Authors: Junyi Bian, Chenghao Yang, Haipang Wu, Qiang Wang, Jitao Sang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.7699544227011823
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24603v1
- PDF: https://arxiv.org/pdf/2612.24603v1
- Local PDF: pdf/2026-12-17_02_EvoDRL_ Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback.pdf

Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework that compresses black-box LLM capabilities into a compact 0.8B student by reusing the same sparse feedback across evolution, distillation, and reinforcement learning. In Stage 1 (Evolve), sparse feedback drives a black-box LLM (deepseek-v4.1-flash) to evolve a deduplicated portfolio of 22 strategy teachers that annotate 9,500 unlabeled contexts (D_U). In Stage 2 (Distill), we train a Qwen3.5-0.8B student on per-teacher hard pseudo-label streams rather than small-dev calibrated soft targets while isolating held-out gold labels from SFT. In Stage 3 (Reinforce), we apply few-shot RL on held-out gold feedback anchored by forward KL on D_U toward smoothed multi-teacher votes (optionally blended with unlabeled self-ensemble predictions). Across 3-seed evaluations on an 11-domain recommendation benchmark (public6400, disclosed as an exposed development set), single-model Qwen3.5-0.8B macro Hit@1 climbs from 21.1% (base) and 32.8% (gold SFT) to 38.47% (1-teacher KD), 43.79%-44.63% (22-teacher KD), and 45.58%-45.79% after Stage 3 RL, surpassing a zero-shot 27B base (39.64%) with 34x fewer parameters. Over each model's own Stage 2 start, Stage 3 adds +0.95 pp via 18-step exact policy gradient and +1.99 pp via vote-and-self-ensemble GRPO, while ablations explain why naive SFT-to-RL (-2.46 pp), unanchored GRPO (-0.27 pp), gold CE (-0.16 pp), and explicit routing (-1.55 pp) fail.

## 3. Initializing Kolmogorov-Arnold Networks by Weight-Space Programming

- Authors: Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki, Takashi Sano
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.752975466726517
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23884v1
- PDF: https://arxiv.org/pdf/2612.23884v1
- Local PDF: pdf/2026-12-17_03_Initializing Kolmogorov-Arnold Networks by Weight-Space Programming.pdf

Kolmogorov-Arnold Networks (KANs) learn a univariate function on every edge, and where their training ends depends strongly on where it starts. Rigas et al.\ showed this dependence and improved training by choosing the scale of the initial weights, which they linked to a well-conditioned neural tangent kernel (NTK). A scale, however, carries no information about the target, so every random start must still find the univariate pieces the target is made of. We instead initialize KANs by weight-space programming (WSP): a large language model (LLM) sees 40 samples of the target and writes all KAN weights in one reply, without tools or gradients, and standard training starts from these weights. In exploratory experiments on 57 random compositions generated for this study, with 100 training points, WSP initialization makes KAN training more reliable. Under L-BFGS, 2\% of written runs end above half the error of a constant predictor, against 10\% from the \texttt{pykan} default and 13--27\% from our reimplementation of the schemes of Rigas et al., and a single written start ends at 1.09$\times$ the error of the best of ten random restarts (95\% CI [0.74, 1.61]), so neither is clearly better. Under Adam, the optimizer Rigas et al.\ used, it beats that best of ten (0.36$\times$). KANs are also easier to write than MLPs: in a pre-registered contrast at equal parameter count and equal structural information, written KANs have 0.71$\times$ the error of written MLPs before training; after training, both with L-BFGS, WSP-initialized KANs have 0.11$\times$ the error of WSP-initialized MLPs (exploratory).

## 4. SpillScan: Black-Box Detection and Functional Reconstruction of Natural-Language Backdoor Triggers in LLMs

- Authors: Yichen Liu, Jinqian Jiang, Yang Luo, Qingni Shen, Zhixuan Huang, Zhonghai Wu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.CR, cs.AI
- Relevance: 2.7226724998012646
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23082v1
- PDF: https://arxiv.org/pdf/2612.23082v1
- Local PDF: pdf/2026-12-17_04_SpillScan_ Black-Box Detection and Functional Reconstruction of Natural-Language Backdoor Triggers in LLMs.pdf

Large language models (LLMs) are vulnerable to backdoor attacks that associate hidden triggers with attacker-specified behavior. Existing backdoor scanning and trigger inversion methods often require model internals, known targets, or exhaustive search over a vast discrete trigger space, limiting their applicability to API-only LLMs. Prior work has observed that natural-language triggers may remain effective under semantic variations, but this semantic spillover has not been systematically studied or exploited for black-box scanning. We systematically evaluate spillover across model architectures, trigger types, semantic relations, and target behaviors, showing that semantically related expressions can induce functionally consistent backdoor behavior. We hence develop SpillScan, a black-box framework for backdoor detection and trigger reconstruction. Rather than searching for exact trigger strings, SpillScan scans semantic neighborhoods and identifies candidates that induce coherent deviations across benign prompts relative to semantically distant controls. It then expands suspicious regions to reconstruct multi-token triggers or functionally equivalent expressions. Evaluations on 6 LLMs with 4 architectures across 2 attack settings show that SpillScan performs well in detection and reconstruction while substantially reducing query cost relative to exhaustive trigger search.

## 5. Population genomics of four-dimensional cardiac motion reveals non-myocyte regulatory programmes

- Authors: Soodeh Kalaie, Nirmal Vadgama, Zheng Jin, Lara Curran, Kathryn A. McGurk, Yue Qin, Mattia Corianò, Khaled Waleed Younis Rjoob, Parisa Gifani, Qingjie Meng, Michela Noseda, Wenjia Bai, Christian Bender, Declan P. O’Regan
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-14
- DOI: https://doi.org/10.1038/s41467-026-79587-2
- Categories: Genetic Associations and Epidemiology, Cardiac electrophysiology and arrhythmias, Cardiovascular Function and Risk Factors
- Relevance: 2.721520556990771
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79587-2
- PDF: https://www.nature.com/articles/s41467-026-79587-2.pdf
- Local PDF: pdf/2026-12-17_05_Population genomics of four-dimensional cardiac motion reveals non-myocyte regulatory programmes.pdf

Genome-wide studies of cardiac structure and function have relied on global imaging metrics that fail to capture the full complexity of myocardial behaviour, leaving the genetic and environmental architecture of motion largely unexplored. Here we apply unsupervised deep learning to four-dimensional cardiac imaging from 78,113 adult participants in the UK Biobank to derive latent representations of left-ventricular motion. Genome-wide association analysis of these traits reveals 39 genetic loci, two-thirds undetected by conventional indices, and exposes distinct cell-type-specific regulatory programmes validated across single-cell atlases of the human heart. Conventional traits resolve to cardiomyocyte and conduction-system regulatory elements, while motion-specific variants converge on non-myocyte programmes encompassing autonomic neuronal, endocardial, fibroblast, and endothelial compartments. All of Us, FinnGen and GPMap data provided locus-level corroboration. Motion models also allowed mapping of how rare variants and environmental exposures associate with complex patterns of spatio-temporal function in the left ventricle.

## 6. Emergent directedness in social contagion

- Authors: Fabian Tschofenig, Douglas Guilbeault
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-14
- DOI: https://doi.org/10.1038/s41467-026-79967-8
- Categories: Complex Network Analysis Techniques, Language and cultural evolution, Opinion Dynamics and Social Influence
- Relevance: 2.714799171520372
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79967-8
- PDF: https://www.nature.com/articles/s41467-026-79967-8_reference.pdf
- Local PDF: pdf/2026-12-17_06_Emergent directedness in social contagion.pdf

The pathways contagions follow through social networks are often difficult to predict. Here, we develop a causal modeling framework that (i) simulates possible network pathways as contagions spread and (ii) predicts which edges and nodes are most impactful on diffusion. We find that if people require exposure to multiple peers to adopt a contagion (‘complex contagions’), the pathways that emerge often only work in one direction. This emergent directedness problematizes canonical theories. Weak ties - widely thought to facilitate cultural integration - prove, instead, to privilege diffusion from one community to another. Relatedly, emergent directedness disproportionately channels contagions from the periphery to the core, inverting standard centralities. Lastly, as networks rewire and grow, they are biased toward forming directed paths, but cultural factors (e.g., triadic closure) can curtail this bias, with implications for organizational strategy. These findings indicate that directed flow dynamics may be fundamental to collective behavior and cultural evolution.

## 7. MIND-EEG: Scaling EEG Foundation Models with 800k Hours of Heterogeneous Data

- Authors: Zhige Chen, Zehao Liu, Chengxuan Qin, Rui Yang, Kay Chen Tan, Jibin Wu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.712496515102847
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24072v1
- PDF: https://arxiv.org/pdf/2612.24072v1
- Local PDF: pdf/2026-12-17_07_MIND-EEG_ Scaling EEG Foundation Models with 800k Hours of Heterogeneous Data.pdf

Whether electroencephalography (EEG) foundation models (FMs) improve consistently with increasing pretraining data and model capacity remains an open question. Recent benchmarks support the benefits of data scaling but reveal no consistent relationship between parameter count and downstream performance across existing models. Here, we introduce MIND-EEG, a topography-aware EEG FM, and demonstrate favorable scaling along both dimensions. We pretrain MIND-EEG on approximately 800,000 hours of heterogeneous EEG data from 353 datasets, constituting, to our knowledge, the largest reported multi-domain pretraining corpus for a general-purpose EEG FM. Across 20 downstream datasets and 20 comparison models, MIND-EEG achieves the highest performance of both cross-subject and within-subject evaluations. Scaling experiments reveal that increasing pretraining data from 56k to 800k hours improves cross-subject balanced accuracy by 3.5\%, while increasing model capacity from 18M to 108M parameters improves balanced accuracy by 5.1\%. These gains demonstrate that both larger pretraining datasets and greater model capacity can strengthen downstream generalization. Together, our findings establish large-scale heterogeneous pretraining as an effective approach to EEG representation learning and provide empirical support for further scaling EEG FMs. We will release the code and pretrained checkpoints to support reproducible evaluation and further investigation of EEG scaling at https://mind.eeg.fm.

## 8. Don't Restart the Loop: Carrying State in Looped Diffusion Language Models

- Authors: Emmanouil Angelis, Tobias Höppe, Vincent Pauline, Kalyan Varma Nadimpalli, Stefan Bauer
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.706346035171187
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24815v1
- PDF: https://arxiv.org/pdf/2612.24815v1
- Local PDF: pdf/2026-12-17_08_Don't Restart the Loop_ Carrying State in Looped Diffusion Language Models.pdf

Looped diffusion language models combine masked diffusion, which unmasks a sequence over many denoising steps, with looped transformers, which apply the same block of layers several times. They iterate along two axes, over denoising steps and over loop iterations within each step, and along each, more iterations buy quality at the cost of speed. In their standard form, however, both axes meet the same bottleneck: only the partially unmasked sequence passes from one denoising step to the next, while the final hidden states and predictions at the positions that stay masked, and the state of the loop, are discarded. Carries relieve this bottleneck by passing the discarded state on to the next step: horizontal carries, developed for non-looped models, pass on the final hidden states or predictions, and a vertical carry starts the next step's loop from where the previous one ended. Our main goal is to study the two carries separately and, above all, in combination, which the doubly iterative nature of looped diffusion models makes natural. To obtain models suited to evaluating carries on challenging generative tasks, we first compare looped and non-looped models trained from scratch in the standard language-modeling setting at up to 1.3B parameters. As for autoregressive models, looping improves likelihood and every downstream task, most of all math and reasoning. We find that horizontal carries improve quality when denoising steps are many and that the vertical carry lets the model loop less; together, on unconditional generation and on mathematical reasoning (GSM8K), they give the best quality at a lower cost per denoising step.

## 9. Cascade-Balanced Optimization: Learning to Interact with Rules for E-commerce Relevance Modeling

- Authors: Xizi Luo, Xiangjiang Tang, Yifan Ma, Li Huang, Weida Zhu, Renqian Zhang, Zian Zhai
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-05
- DOI: Unavailable
- Categories: cs.IR, cs.AI
- Relevance: 2.689176906967798
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22992v1
- PDF: https://arxiv.org/pdf/2612.22992v1
- Local PDF: pdf/2026-12-17_09_Cascade-Balanced Optimization_ Learning to Interact with Rules for E-commerce Relevance Modeling.pdf

E-commerce search relevance often depends on fine-grained domain rules, yet existing large language model approaches typically determine rule use through prompting, external retrieval, or reward design. We introduce a learned rule interaction mechanism in which the model selects applicable rules for each query-item pair from a compact index, and the environment returns their full texts for subsequent reasoning and staged decisions. The resulting structured trajectories vary substantially in both component length and decision depth, causing standard token-level objectives to implicitly couple optimization weight with token count and trajectory depth. To address this issue, we propose Cascade-Balanced Optimization (CBO), which hierarchically normalizes objectives across semantic units and active decision stages. We instantiate CBO for both supervised fine-tuning and group relative policy optimization. On an industrial benchmark containing 60K query-item pairs, our method achieves 85.83% accuracy and 83.77% Macro-F1, outperforming the strongest structured reinforcement learning baseline by 1.24 and 1.53 points, respectively. Ablations support the contributions of learned rule interaction, cascade-balanced aggregation, and dynamic sampling.

## 10. Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science

- Authors: Chen Jin, Kexin Xu, Hossein A. Rahmani, Mozhgan Saeidi, Colleen McGregor, Chloe Hyun-Jung Lee, David Fawkner-Corbett, Chaeeun Lee, Meng Zhou, Liqun Zhao, Jamie Albert Park, Yishu Malhotra, Amrutha Saseendran, Emine Yilmaz, Dino Oglic, Tom Diethe, Chris Rands, Sergio Arredondo, Greet De Baets, Daniel Muthas, Daniel J. B. Marks, Daniel C. Alexander, Mihaela van der Schaar, Agne Antanaviciute, Ryutaro Tanno, Philip Teare
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.6810954188503984
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24873v1
- PDF: https://arxiv.org/pdf/2612.24873v1
- Local PDF: pdf/2026-12-17_10_Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science.pdf

Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from their own experience. This challenge is particularly prominent in biomedical science, where feedback is often missing, noisy or delayed, and where apparently plausible analytical decisions may only be shown to be incorrect through later independent or experimental validation. An agent must therefore decide what to keep from its experience before knowing whether it was correct. Here we introduce a new class of self-improving AI agent, which we call DiME (Distilled Memory Evolution) agents. DiME agents come equipped with an external memory coupled with a fixed language model. The external memory continually evolves and is distilled through experience enabling the agents to improve given scientific experience without model retraining or correct-answer labels. On BioMysteryBench's open-ended bioinformatics problems on real data, a DiME agent built on Claude Opus 5.5 reaches 85.6%, above the best leaderboard entry, and one built on DeepSeek V4.1 Flash rises from 67.8% to 76.7%. Gains hold on six further benchmarks, and memory transfers between agents. In Crohn's disease, principles learned on practice tasks change how a DiME agent analyses a published study's unseen data, and blinded experts prefer its interpretations to those made without DiME. Most drug targets it nominates keep their direction of change in an independent cohort of over 3,000 patients. With readable, checkable memory, DiME agents could accumulate methodology in biomedical and other sciences where confirmation comes late.

## 11. Asymmetric 2D Transform-Coding Autoencoders for Low-Compute LLM Weight Compression

- Authors: Harsh Kumar
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.6688277736924904
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23087v1
- PDF: https://arxiv.org/pdf/2612.23087v1
- Local PDF: pdf/2026-12-17_11_Asymmetric 2D Transform-Coding Autoencoders for Low-Compute LLM Weight Compression.pdf

Compressing the weights of Large Language Models (LLMs) with learned autoencoders promises a single tiny shared codec instead of per-layer codebooks or heavy matrix factorizations. However, we identify two barriers that limit naive weight autoencoders: (1) continuous dimensionality-reducing bottlenecks (2x latent reduction in FP16) hit an information-theoretic approx 3.01 dB Signal-to-Noise Ratio (SNR) ceiling because trained LLM weight tiles are locally near-white rather than low-pass like natural images; and (2) standard Conv2d/ConvTranspose2d codecs require hundreds of multiply-accumulate operations (MACs) per reconstructed weight, making dequantization far costlier than microscaling formats such as MXFP6.
  We propose 2D-TCAE (2D Transform-Coding Autoencoder), an asymmetric single-codec architecture shared across all target linear layers of an LLM. Offline, a depthwise-separable 2D Conv encoder (98.5 MACs/weight) predicts residual outlier-smoothing corrections around an orthogonal 4x4 Walsh--Hadamard backbone over 8x8 weight tiles (64 dimensions preserved), trained under Straight-Through Estimator (STE) quantization and variance-normalized NMSE loss. Online, a lightweight split-matrix nonlinear decoder combines grouped 1x1 convolutions, SiLU activation, a zero-MAC cross-group transpose shuffle, and the inverse 4x4 Hadamard transform in only 8.0 MACs/weight (of which 4.0 are multiply-free additions) using fewer than 5K codec parameters (4,784 trainable parameters) for the entire model. Across INT8 (8.25 BPW) and packed INT4 (4.25 BPW) regimes, 2D-TCAE bridges the gap between neural weight codecs and fast hardware-friendly quantization.

## 12. ReSight: Agentic Tracking for Referring Video Object Segmentation

- Authors: Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.6675107220721044
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25148v1
- PDF: https://arxiv.org/pdf/2612.25148v1
- Local PDF: pdf/2026-12-17_12_ReSight_ Agentic Tracking for Referring Video Object Segmentation.pdf

Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percentage points over propagating the same initial selection without further intervention. This result highlights the value of revisiting target identity and acting on new visual evidence throughout a video.

## 13. SoloSpec: Turning Any LLM into Its Own Diffusion Drafter

- Authors: Pavlo Molchanov, Ali Taghibakhshi, Gongfan Fang, Yonggan Fu, Shih-Yang Liu, Jindong Jiang, Lexington Whalen, Ruisi Cai, Marianne Arriola, Pin-Jui Ku, Hao Guo, Chenhan Yu, Nicolai Oswald, Andrii Skliar, Jan Kautz
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL
- Relevance: 2.6653977418536448
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23239v1
- PDF: https://arxiv.org/pdf/2612.23239v1
- Local PDF: pdf/2026-12-17_13_SoloSpec_ Turning Any LLM into Its Own Diffusion Drafter.pdf

We show that a frozen autoregressive (AR) model can serve as its own speculative drafter. SoloSpec trains only a LoRA on the attention layers: with it on, the model drafts a block bidirectionally in one forward pass; with it off, the same weights verify the block causally, preserving the output distribution. It needs no separate draft model, no extra KV cache (reuses from verifier), and adds up to 19x fewer parameters than released external drafters. SoloSpec introduces (1) a prediction carry that seeds each draft with the verifier's distributions on rejected tokens, (2) a new training objective that maximizes the expected accepted length, (3) LiteTree, a learned head that re-scores draft candidates for tree verification, (4) lossy drafting (lower precision, fewer experts, sparse attention) under exact verification, and (5) a one-pass variant that verifies one block while drafting the next in a single forward pass. Across seven dense, MoE, hybrid, looped, and diffusion-trained targets and three GPUs, it accepts 1.3-2.3x as many tokens per verification as the fastest released drafter and, at batch size one, is up to 3.7x as fast as AR and 1.5x as fast as DFlash.

## 14. Let Solvers Reason and Models Understand: Proof-Obligation-Guided Bridging

- Authors: Huan Sun, Zhongyu Huang, Chaozhou Li, Zhekai Chen, Youbang Sun, ChaoChao Lu, Xia Hu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-05
- DOI: Unavailable
- Categories: cs.AI, cs.LG, cs.LO
- Relevance: 2.6609267629035296
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22994v1
- PDF: https://arxiv.org/pdf/2612.22994v1
- Local PDF: pdf/2026-12-17_14_Let Solvers Reason and Models Understand_ Proof-Obligation-Guided Bridging.pdf

Neuro-symbolic approaches aim to combine the flexible language understanding of neural models with the rigorous reasoning of symbolic solvers. These approaches typically use a large language model (LLM) to translate the problem expressed in natural language (NL) into formal representations and a symbolic solver to reason over these representations. However, even when individual NL statements are faithfully formalized, their semantically related expressions may still be mapped to symbolically unrelated predicates, leading to failures in downstream symbolic reasoning. To overcome this challenge, we propose Proof-Obligation-Guided Bridging (POGB). During autoformalization, POGB maintains a grounding table that records the NL semantic grounding for each formal element. When the solver encounters an unresolved proof obligation, POGB identifies candidate semantic bridges and uses an LLM to evaluate them against the recorded grounding information, thereby recovering semantic relations missing from the formal representations. This design keeps all logical reasoning under the solver's control while restricting the LLM's role to autoformalization and the evaluation of candidate semantic bridges. By letting solvers reason and models understand, POGB leverages their complementary strengths to advance neuro-symbolic integration. Theoretical analysis proves the soundness of POGB, and extensive experiments on diverse logical reasoning benchmarks demonstrate its superior performance.

## 15. ChemLean: Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4

- Authors: Junyi Gong, Zijie Qiu, Shuquan Ye, Ben Fei, Zhihui Wang, Ben Zhong Tang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: physics.chem-ph, cs.AI
- Relevance: 2.638371071325309
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24774v1
- PDF: https://arxiv.org/pdf/2612.24774v1
- Local PDF: pdf/2026-12-17_15_ChemLean_ Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4.pdf

Chemical theories are often stated with implicit premises and relations. We present ChemLean, a distributed platform in which human-directed AI agents formalise chemical theories in Lean 4 and construct machine-checked relations between accepted formalisations. A versioned submission protocol checks package structure, compilation, forbidden constructs and axiom dependencies; relation tasks additionally require an explicit candidate space, symbol mapping and bridge premises. We analyse the protocol and a frozen public-corpus snapshot containing 125 accepted theory formalisations and 41 author-certified relation packages. Two case studies examine what these artefacts establish. In enzyme kinetics, parameter restrictions connect mixed, competitive, non-competitive and uncompetitive inhibition, while distinguishability results depend on an explicit bridge identifying the uninhibited maximum rate and Michaelis constant. In linear response, combining whole-axis losslessness with the adopted Kramers--Kronig formalisation forces the linear susceptibility to vanish, exposing an incompatibility between two literal idealisations. These are not new chemical laws; the contribution is a reproducible record of the statements and premises under which the comparisons hold. Operationally, 33 formalisations came from three external accounts, but repeated submissions by individual tasks and accounts strongly affect aggregate acceptance statistics. Two certified relation packages were subsequently found to have primary declarations that did not express their reported relations. All reviews were performed by the authors, relation-kind labels remain provisional, and pair coverage is 0.53%. The snapshot therefore supports a feasibility and failure analysis of the workflow, not independent certification of a comprehensive chemical corpus.

## 16. Human-LLM Workflows in Knowledge Engineering: Patterns, Design Dimensions and Opportunities

- Authors: Lise Stork, Yihang Zhao, Antonio De Santis, David Corsar, Alexis Ellis, Arpita Gado, Dmitrii Orlov, Cogan Shimizu, Nasim Shirvani-Mahdavi, Elena Simperl, Milan Markovic
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-06
- DOI: Unavailable
- Categories: cs.HC, cs.AI
- Relevance: 2.638047410618233
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23005v1
- PDF: https://arxiv.org/pdf/2612.23005v1
- Local PDF: pdf/2026-12-17_16_Human-LLM Workflows in Knowledge Engineering_ Patterns, Design Dimensions and Opportunities.pdf

Knowledge Engineering (KE) requires knowledge engineers and subject matter experts (SMEs) to collaborate effectively to translate human expertise into formal semantic representations, a process that is difficult, time-consuming, and costly. Hybrid workflows that integrate large language models (LLMs) with human expertise aim to combine the complementary strengths of each: seeking to enhance reliability while improving scalability. Fully realising this potential, however, requires a more systematic consideration of how work is decomposed, allocated, and coordinated across human and LLM agents. This paper examines hybrid human-LLM workflows through the lens of crowdsourcing and human-AI interaction research, two fields that have studied these questions extensively. We derive design dimensions and operationalise them as a coding scheme for annotating hybrid KE workflow papers. Our analysis of 25 papers reveals that in current practice, workflows are predominantly sequential pipelines organised around coarse-grained tasks that mirror conventional KE methodology steps. Humans act primarily as operators and reviewers of LLM-generated content rather than as equal collaborators, parallel redundancy, which is a key quality mechanism in crowdsourcing, is largely absent from LLM generation steps, and task decomposition remains underexplored, limiting opportunities for targeted human oversight and quality control. Based on our analysis, we discuss gaps and underexplored design opportunities for hybrid KE workflows.

## 17. Multimodal Learning Analytics for Engagement Pattern Recognition in Collaborative Learning

- Authors: Stella Xin Yin, Zhengyuan Liu, Dion Hoe-Lian Goh, Nancy F. Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-07
- DOI: Unavailable
- Categories: cs.HC, cs.AI
- Relevance: 2.63472939042118
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23008v1
- PDF: https://arxiv.org/pdf/2612.23008v1
- Local PDF: pdf/2026-12-17_17_Multimodal Learning Analytics for Engagement Pattern Recognition in Collaborative Learning.pdf

Understanding student engagement in collaborative learning environments requires capturing multimodal interactions that unfold dynamically over time. Traditional assessments rely on static, outcome-based measures that fail to reveal the underlying mechanisms of active learning. While recent advances in multimodal learning analytics (MMLA) have begun addressing these limitations, existing approaches mainly focus on individual learners, prioritize visual signals over conversational dynamics, and reduce rich behavioral data to numerical predictions. In this paper, we address these gaps by introducing a novel hierarchical MMLA framework that leverages large language models to dynamically recognize engagement patterns in collaborative settings. Our approach moves beyond static scoring by integrating verbal dialogue and non-verbal behavioral cues, and identifies and represents evolving engagement trajectories in an interpretable, descriptive form. We demonstrate the framework's effectiveness on a dataset of 1,072 video recordings from 13 groups performing 102 pair-programming tasks in a computational thinking course. Results show that the framework effectively extracts and aggregates multimodal features to track engagement patterns. Our work presents a novel method for gaining actionable, data-driven insights into collaborative learning processes, with significant implications for pedagogical practice and intervention design.

## 18. DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics

- Authors: Ruyu Li, Qiuyuan Huang, Yifan Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.6152039578178887
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24662v1
- PDF: https://arxiv.org/pdf/2612.24662v1
- Local PDF: pdf/2026-12-17_18_DataAmbigBench_ Benchmarking Ambiguity-Aware Reasoning in Data Analytics.pdf

Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientific conclusions. For example, "profit" may mean gross profit or net income, while "Community Board 1" may refer to different boards depending on the borough. We introduce DataAmbigBench, a benchmark for ambiguity-aware reasoning in data analytics. Our main evaluation uses 1,600 ambiguous queries from eight real-world source subsets spanning financial statements and tables, business transactions, encyclopedic documents, public-opinion surveys, federal statutes, and city service records. Each query is paired with a data context (tables, documents, or statutory text), a gold ambiguity dimension, interpretations that resolve the ambiguity, and condition-specific answers, yielding 4,462 interpretation-answer pairs. The eight ambiguity dimensions are metric definition, temporal, unit, name, perspective, legal scope, event status, and geography. DataAmbigBench supports ambiguity detection, condition-given answer generation, and end-to-end ambiguity resolution. We evaluate five models from the GPT, Gemini, and Claude families. When given the resolving condition, the models achieve mean accuracies of 83.4% to 94.6% across the eight subsets. In the open end-to-end setting, models receive no explicit hint that a query may be ambiguous. The rate at which they return answers for multiple interpretations ranges from 18.0% to 62.9% across models. On matched model-query pairs, mean answer-only recall is 74.86% in the hinted setting and 46.30% in the open setting.

## 19. HotSwap-VLM: Adaptive Token Reactivation via Dynamic Masking for Video-LLMs Under Extreme Compute Budgets

- Authors: Seunghun Lee, Junsang Park, Duhyeon Kim, Dahoon Park, Kyonghwan Jin, Jaeha Kung
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.6123789046811208
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24366v1
- PDF: https://arxiv.org/pdf/2612.24366v1
- Local PDF: pdf/2026-12-17_19_HotSwap-VLM_ Adaptive Token Reactivation via Dynamic Masking for Video-LLMs Under Extreme Compute Budgets.pdf

Video large language models process a massive number of visual tokens, incurring high prefill costs. This can be mitigated by pruning less important visual tokens. However, existing training-free compression methods suffer from a large accuracy drop: pre-LLM compression prunes tokens without considering their relevance to the question, while in-LLM compression risks removing important tokens based on unreliable text-to-image attention in early decoder layers. In this paper, we propose HotSwap-VLM, a dynamic token masking method that substantially reduces in-LLM computation while keeping a larger pre-LLM token pool under the same compute budget. Instead of permanently removing low-attention visual tokens, HotSwap-VLM retains them as cold tokens and re-evaluates their importance for their reactivation as hot tokens. At each layer, cold tokens are removed from the query to reduce their associated FLOPs, while their contributions are considered via key-value paths. Also, the hidden states at cold token positions are estimated using the state changes of hot tokens to minimize the accuracy loss. Across three models and six baselines, HotSwap-VLM achieves the highest benchmark-average accuracy at every budget from 1% to 10% of dense prefill FLOPs. On LLaVA-Video-7B at an extreme 1% budget, it retains 87.6% of dense-model accuracy, whereas the best baseline retains 81.6%. At the same budget, HotSwap-VLM achieves a 29.2x speedup in LLM prefill latency over the dense model on MLVU.

## 20. From Squeezing to Grounding: Visual Guided DPO for Multimodal Hallucination Mitigation

- Authors: Wenqi Liu, Hongxin He, Yunxiao Wang, Xuemeng Song, Yupeng Hu, Yinwei Wei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.611366208486886
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24442v1
- PDF: https://arxiv.org/pdf/2612.24442v1
- Local PDF: pdf/2026-12-17_20_From Squeezing to Grounding_ Visual Guided DPO for Multimodal Hallucination Mitigation.pdf

Direct Preference Optimization (DPO) is widely used to reduce hallucination in Multimodal Large Language Models (MLLMs). Prior studies and our observations show that during DPO training, the log probabilities of chosen and rejected responses can decrease simultaneously, revealing the squeezing effect. For MLLMs, the redistributed probability mass may move toward responses driven by language priors rather than visual evidence, weakening the role of the image and amplifying hallucination. Existing squeezing-aware methods constrain rejected updates with V-usable information or generation confidence, while methods with anchor terms regularize the DPO implicit reward of chosen responses. Neither explicitly grounds the control signal in visual evidence. We propose Visual Guided Direct Preference Optimization (VGDPO), which relaxes negative updates on rejected responses according to multimodal squeezing risk. VGDPO estimates this risk by combining token-level visual dependency with phrase-level hallucination localization, defining a hallucination ratio for each rejected response. We further apply a related reweighting principle to a visual contrastive objective, providing additional supervision for chosen responses under the original image. Experiments on four hallucination benchmarks and five MLLM backbones show that VGDPO improves DPO log probability dynamics and reduces multimodal hallucination while maintaining informative responses.

## 21. StrWAEs to Invariant Representations

- Authors: Hyunjong Lee, Yedarm Seong, Sungdong Lee, Joong-Ho Won
- Source: arxiv
- Venue type: preprint
- Journal: Proceedings of the 41st International Conference on Machine Learning, PMLR 235:26902-26928, 2024
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: stat.ML, cs.LG
- Relevance: 2.6100697607041523
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23671v1
- PDF: https://arxiv.org/pdf/2612.23671v1
- Local PDF: pdf/2026-12-17_21_StrWAEs to Invariant Representations.pdf

Autoencoders have become an indispensable tool for generative modeling and representation learning in high dimensions. Imposing structural constraints such as conditional independence in order to capture invariance of latent variables to nuisance information has been attempted through adding ad hoc penalties to the loss function mostly in the variational autoencoder (VAE) context, often based on heuristics. This paper demonstrates that Wasserstein autoencoders (WAEs) are highly flexible in embracing such structural constraints. Well-known extensions of VAEs for this purpose are gracefully handled within the framework of WAEs. In particular, given a conditional independence structure of the generative model (decoder), corresponding encoder structure and penalties are derived from the functional constraints that define the WAE. These structural uses of WAEs, termed StrWAEs ("stairways"), open up a principled way of penalizing autoencoders to impose structural constraints. Utilizing these advantages, we present handful of results on semi-supervised classification, conditional generation, and invariant representation tasks.

## 22. MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment

- Authors: Yongyao Wang, Ziqi Miao, Xie Yu, Jingyuan Wang, Chao Li, Lijun Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.6073894049331154
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24434v1
- PDF: https://arxiv.org/pdf/2612.24434v1
- Local PDF: pdf/2026-12-17_22_MobiWeaver_ A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment.pdf

Human mobility generation aims to synthesize realistic point-of-interest (POI) trajectories for individual users, which requires a model to capture both transferable mobility regularities and fine-grained POI decision processes. Existing Large Language Model (LLM) approaches typically use a single policy to jointly optimize these two objectives, potentially causing gradient conflicts. Meanwhile, standard rollout-level reinforcement learning overlooks the heterogeneity of POI decisions, thereby introducing noisy credit signals. To address this challenge, we propose MobiWeaver, a hierarchical multi-agent framework for human mobility generation. MobiWeaver decomposes generation into a city-agnostic planner that predicts coarse itineraries and a tool-augmented searcher that grounds these itineraries to concrete trajectories. To stabilize training, we further introduce Tool-Anchored Credit Policy Optimization (TACPO). TACPO localizes POI-related action tokens and converts rollout-level advantage into action-level credit signals using effectiveness-aware and position-aware advantage rescaling. TACPO protects valuable search actions from downstream failures and emphasizes early decisions that anchor subsequent mobility generation. Experiments on three held-out cities show that MobiWeaver achieves the best performance across five JSD metrics and reduces the average JSD by 16.59% relative to the second-best baseline for each city-metric pair.

## 23. Fewer Flags, More Silent Failures: Verifier-Guided Repair Shifts Risk onto the Human Reviewer of SLM-Written Clinical Workflows

- Authors: Mouhammed Soliman, Moritz Langenberg, Benjamin Hamm, Peter Neher, Klaus Maier-Hein, Maximilian Fischer
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.5882034036499335
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23323v1
- PDF: https://arxiv.org/pdf/2612.23323v1
- Local PDF: pdf/2026-12-17_23_Fewer Flags, More Silent Failures_ Verifier-Guided Repair Shifts Risk onto the Human Reviewer of SLM-Written Clinical Wo.pdf

Hospitals that cannot send data to cloud models can instead use small language models (SLMs) that run on premises to draft analysis workflows from a clinician's plain-language request. Such a system is safe only as a human-machine team: an automatic verifier accepts some drafts and routes the rest to an engineer. Two error types matter to that engineer: rejected drafts cost review time; accepted but wrong drafts (silent failures) are never reviewed at all. We study this split, deliberately restricted to small models that fit modest clinical hardware, on a 60-request benchmark for the Kaapana medical-imaging platform. Across 9 SLMs from four families (0.5-7B parameters, 540 workflows), a reference-free verifier grounded in a knowledge graph (KG) of the platform's operators cuts silent failures by 66% (95% CI 52-79%) relative to a cheap validity check, and raises the share of accepted workflows that are correct from 0.57 to 0.79. We then let two models repair rejected drafts with the verifier's explanation as feedback, against content-free feedback and plain resampling. KG feedback empties the review queue fastest (41->22 and 14->2 drafts), but it does so largely by producing drafts that satisfy the verifier without being correct: silent failures rise from 3 to 13 and from 9 to 18. Content-free feedback changes almost nothing, because the models mostly return the same draft. A verifier that is also used to steer the generator stops being a trustworthy signal for the human downstream; we discuss what this means for the design of human-in-the-loop review.

## 24. NL2KS: Generating Kripke Structures from Natural Language

- Authors: Andrea Capone, Angelo Ciaramella, Francesco Noviello, Vadim Malvone, Aniello Murano
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 2.5802253190806654
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24695v1
- PDF: https://arxiv.org/pdf/2612.24695v1
- Local PDF: pdf/2026-12-17_24_NL2KS_ Generating Kripke Structures from Natural Language.pdf

Model checking can verify a system only against a formal model of it, and besides state explosion a second obstacle comes earlier: writing that model from an informal description is still a manual, error-prone step. We study whether large language models (LLMs) can take over this step, and how to measure it exactly: a model checker cannot tell whether a model is the one a text describes, but bisimulation with a reference model can. We introduce NL2KS, a benchmark of 3{000 explicit descriptions paired with Kripke structures from five domains, with 2 to 28 states and six difficulty levels, correct by construction and automatically checked against the text. LLMs answer in a canonical text that a deterministic parser turns into a Kripke structure, compared with the ground truth by bisimulation up to the renaming of propositions, with no human or LLM judge. On two domains unseen in training and with few-shot prompts, a 9B model fine-tuned with QLoRA reaches 92.4% bisimilar answers, against 57.0% before fine-tuning and 79.6\% for Gemini~3.5 Flash-Lite: it is significantly better than Gemini, not significantly different from a 31B model in most fine-tuning runs, and below the strongest model we evaluate, a 27B. The remaining errors concentrate on structures larger than any training example and on the most indirect descriptions.

## 25. AdaELF: Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $\hat{x}_0$-Decoding

- Authors: Fei Zuo, Yizhou Huang, Kezhi Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.5746933589505137
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23806v1
- PDF: https://arxiv.org/pdf/2612.23806v1
- Local PDF: pdf/2026-12-17_25_AdaELF_ Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $_hat{x}_0$-Dec.pdf

Embedded Language Flows (ELF) achieve state-of-the-art quality among diffusion-based text generators, yet require 32-64 iterative denoising steps per sample, a 32-64$\times$ overhead over single-pass models that severely limits deployment in latency-sensitive applications. Existing diffusion acceleration methods cannot be applied to ELF: discrete-diffusion early stopping relies on per-token confidence that is absent in continuous embedding space, while image-diffusion schedulers operate on pixel-space metrics that do not correspond to text quality. In this work, we observe that under ELF's x-prediction parameterization, the clean embedding estimate $\hat{x}_0^{(t)}$ converges well before the sampling trajectory completes, and that decoding from this early estimate yields equal or superior quality to the trajectory endpoint. Exploiting this property, we propose AdaELF, a training-free adaptive sampling method that monitors embedding drift (the L2 change between consecutive $\hat{x}_0$ predictions) to determine per-sample stopping points with negligible overhead. AdaELF reduces neural function evaluations (NFE) by 79% on WMT14 De-En (64$\to$13.2 steps) at 30.8 BLEU with 3.9$\times$ wall-clock speedup, 85% on XSum with 4.2$\times$ speedup, and 66% on OpenWebText with 3.0$\times$ speedup while improving perplexity from 23.4 to 21.0 (distinct-2 from 0.485 to 0.327). Preliminary experiments on Diffusion-LM show that the early $\hat{x}_0$ convergence phenomenon extends beyond ELF, suggesting broader applicability to continuous embedding-space language models.

## 26. Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization

- Authors: Lin Gao, Ziqi Liu, Zhe Xiao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.573044248272376
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23217v1
- PDF: https://arxiv.org/pdf/2612.23217v1
- Local PDF: pdf/2026-12-17_26_Bundle Within, Hand Off Across_ Decision Ownership for LLM Kernel Optimization.pdf

LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners. Free-scope agents mix several changes in one edit, so it is unclear which change helped, and the edit history of every kernel is hard to read. Staged agents follow a preset order and cannot track a bottleneck that moves as the kernel is optimized. We propose decision ownership, which gives each of these decisions a clear owner. We implement this principle in MEAKO, Mixture of Expert Agents for Kernel Optimization. Tuning decisions are divided into optimization directions, and each direction belongs to one expert, which bundles the related changes within its direction into one edit, using its own profile filter, playbook, and private memory. Search decisions belong to an LLM router: at each step it reads the profiles and lineages of the candidate kernels, selects one from the dynamic pool, and hands it off across directions to the experts that address its measured bottleneck. A rule-based progress monitor controls the exploration mode. On KernelBench with an NVIDIA A100 GPU, under an evaluation protocol that closes known loopholes, MEAKO reaches a geometric mean speedup of 3.23x over PyTorch across all three levels, 1.28x to 1.54x that of existing agent frameworks, and it also leads them at equal cost.

## 27. NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions

- Authors: Hyunwoo Seo, Byeongyeon So, Jiwon Kim, Seoyoung Jin, Minseong Kim, Youngjun Song, Woon-Hong Yeo, Chiehyeon Lim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.5685347508291962
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23873v1
- PDF: https://arxiv.org/pdf/2612.23873v1
- Local PDF: pdf/2026-12-17_27_NERVE_ Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions.pdf

Electroencephalography (EEG) is central to brain-computer interfaces (BCIs) and many clinical applications, measuring electrical brain activity. Recently, EEG foundation models have gained attention as task-agnostic, universal representation learners, addressing heterogeneity across tasks and datasets. However, prior work largely focuses on handling signals with diverse formats and often overlooks signal acquisition challenges, including low signal-to-noise ratios (SNR), high variability across samples, and spatial dependencies arising from electrode placement and latent cortical interactions, which can degrade generalization in real-world setting. To address these challenges, we propose NERVE, a novel noise-variability-robust EEG foundation model with soft electrode-cortical interactions. Specifically, a noise-robust neural tokenizer is trained through temporal-spectral reconstruction from noise-augmented inputs, learning discrete EEG tokens that are resilient to noise with high-level semantic information. Then, NERVE is pre-trained to predict the neural codes of masked EEG patches, integrated with a variability-robust objective that promotes uniform EEG representations. To capture acquisition-induced electrode-cortical spatial dependencies, we introduce an electrode-cortical-routing transformer that models electrode interactions through latent cortical groups. NERVE achieves competitive performance across diverse BCI tasks, improves robustness to noise and variability, and shows measurable gains on a real-world consumer-grade EEG benchmark compared with existing EEG foundation models.

## 28. Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems

- Authors: Wanfang Yang, Zechen Bai, Weiming Han, Zijian Zhang, Rui Yan, Fuwei Zhang, Min Li, Alex Jinpeng Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.5656201286270064
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24283v1
- PDF: https://arxiv.org/pdf/2612.24283v1
- Local PDF: pdf/2026-12-17_28_Orderbench_ A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI System.pdf

Intelligent systems that operate in the real world, whether generating future predictions, executing embodied instructions, or interpreting complex visual scenes, share a common prerequisite: the ability to reason about when and why events occur. Despite this shared dependency, multimodal large language models (MLLMs), world models, and vision-language-action systems (VLAs) have historically been evaluated in isolation, with no unified framework for exposing their common limitations in temporal reasoning and event progression understanding. We introduce Orderbench, which identifies temporal ordering as a natural intersection across these model families and enables task-aligned evaluation under a shared event-centric data foundation. Orderbench adapts this foundation to each model family's strengths: frame ranking for MLLMs, task progress estimation for VLAs, and future-frame prediction for world models. The resulting benchmark contains 4,000 event sequences spanning the Daily Life and Robot domains. Extensive experiments show that even advanced models struggle substantially: in the two ordering-based protocols, the best performance remains below 40% accuracy, with gaps of approximately 10-20 percentage points between daily and robotic scenarios. We further investigate training-free contextual and reasoning strategies, together with supervised fine-tuning. The results show that structured context and explicit relational reasoning yield modest gains, while supervised adaptation more clearly improves complete-sequence recovery. We believe Orderbench will support future research on temporally robust and causally aware world models and embodied AI systems.

## 29. Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic

- Authors: Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats, Onkar Thorat, Yixin Mao, Silvio Savarese, Shafiq Joty, Chien-Sheng Wu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.5653210744907047
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23324v1
- PDF: https://arxiv.org/pdf/2612.23324v1
- Local PDF: pdf/2026-12-17_29_Guarding Agentic Conversations_ Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic.pdf

AI agents increasingly negotiate, delegate and transact across organizational boundaries, introducing risks beyond conventional content safety. Existing guards primarily judge isolated messages against fixed harm taxonomies, overlooking contextual violations and tenant-specific policies. We introduce A2X-MultiLabel, a multi-label benchmark for agent-to-agent conversations spanning privacy, behavioral integrity and coordination failures. We also introduce A2X-Semantic-Guard, a family of guard models that evaluate each message in session context, with branched architectures that support independently editable policies. Our best guards achieve more than twice the micro F1 of a hosted general-purpose decision model, with over twentyfold fewer false alarms at comparable message-level detection rates. These findings highlight the importance of contextual, multi-label and policy-conditioned guarding for agentic traffic.

## 30. Hidden Confidence: Certified LLM Judgment via Adaptive Representation Search

- Authors: Yanji He, Tao Zhong, Wei Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.54991357571827
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24822v1
- PDF: https://arxiv.org/pdf/2612.24822v1
- Local PDF: pdf/2026-12-17_30_Hidden Confidence_ Certified LLM Judgment via Adaptive Representation Search.pdf

When a large language model (LLM) grades answers, which grades can we accept without human review? At similar levels of confidence, some grades closely match human scores while others differ sharply. Certified Adaptive Representation Search (CARS) trains several predictors to estimate this gap from the frozen model's hidden states. Each ranks grades by predicted error, smallest first. Reviewers score one random sample per batch. CARS uses this audit to test how far down each list it can go while limiting the average error. It stops at the first failed test on each list and selects the largest group that passes. Across five benchmarks, each audit covered 350 source items (5%) and all their grades. We set the limit on mean normalized absolute error to 0.30. The probability that CARS certifies any group above this limit is at most 0.10. Over 300 paired in-distribution audits, we measured the share of unaudited grades we could accept. It averaged 0.152 with output-token entropy, 0.246 with a fixed hybrid score, and 0.407 with CARS. The CARS rate was 1.65 times that of the fixed hybrid and 1.99 times that of flat Bonferroni correction (0.205). CARS never exceeded the error limit in these audits.
