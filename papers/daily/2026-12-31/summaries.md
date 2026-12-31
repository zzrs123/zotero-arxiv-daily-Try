# Paper Daily Reading - 2026-12-31

## 1. Structural Neglect Matters: Overfitting and Its Mitigation in Graph Contrastive Learning

- Authors: Chengpei Wu, Lilin Zhang, Yang Lou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.7521622227663065
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46091v1
- PDF: https://arxiv.org/pdf/2612.46091v1
- Local PDF: pdf/2026-12-31_01_Structural Neglect Matters_ Overfitting and Its Mitigation in Graph Contrastive Learning.pdf

Graph contrastive learning (GCL) has emerged as an effective framework for unsupervised graph representation learning, typically relying on GNN-based encoders to capture informative representations from both node attributes and graph structure. Despite the common expectation that optimizing contrastive objectives improves the discriminability of representations for downstream tasks, we reveal that excessive optimization of the graph contrastive objective can instead degrade the learned representations. Specifically, as optimization proceeds, the encoder progressively loses structural information, ultimately reducing the discriminability of the resulting representations for downstream tasks. We refer to this phenomenon as contrastive overfitting. Through theoretical analysis and extensive empirical investigation, we further identify the mechanism underlying contrastive overfitting and characterize how excessive contrastive optimization leads to the progressive degradation of structural information. Guided by these findings, we propose Progress--Adaptive REgulation (PARE), a simple yet effective adaptive training strategy that can be integrated into existing GCL methods to mitigate contrastive overfitting. Extensive experiments demonstrate the effectiveness of PARE across various GCL methods.

## 2. SALF: A Similarity-Aware Association Learning Framework for Cold-Start Protein--Protein Interaction Prediction

- Authors: Wenbo Zhang, Qingxu Xian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: q-bio.QM, cs.AI, cs.LG
- Relevance: 3.7033537793251723
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45780v1
- PDF: https://arxiv.org/pdf/2612.45780v1
- Local PDF: pdf/2026-12-31_02_SALF_ A Similarity-Aware Association Learning Framework for Cold-Start Protein--Protein Interaction Prediction.pdf

Cold-start protein--protein interaction (PPI) prediction supports functional characterization of newly discovered proteins and the investigation of host--pathogen mechanisms. The central difficulty is to model similarities between unseen and known proteins, yet existing methods capture these cross-protein relationships only implicitly and therefore fail to fully exploit potentially transferable association information when PPI records are sparse or absent. To address this issue, we develop a Similarity-Aware Association Learning Framework (SALF) with two complementary designs: (1) a graph neural network encoder learns complementary protein representations by adaptively aggregating multimodal knowledge graphs; (2) a similarity-guided association retrieval module identifies related training proteins from their shared biomedical neighbors and conditionally incorporates the available interaction evidence into the neural prediction. These designs explicitly model similarities between unseen and known proteins and exploit latent association information beyond sparse or unavailable PPI neighborhoods. Experiments on two human PPI datasets show that SALF consistently achieves superior overall performance over six representative baselines across both cold-start tasks.

## 3. Parsimonious Bounded-Spectrum Diffusion for Graph Generation

- Authors: Guoqing Zhang, Hanyu Ouyang, Chunbo Luo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 3.4724036172146344
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45481v1
- PDF: https://arxiv.org/pdf/2612.45481v1
- Local PDF: pdf/2026-12-31_03_Parsimonious Bounded-Spectrum Diffusion for Graph Generation.pdf

Synthesizing realistic graphs powers critical applications across de novo drug discovery, protein design, crystalline material synthesis, physical mesh construction, and relational network modeling, demanding global topological validity and rapid throughput. Existing graph diffusion models confront a trilemma across dense $O(n^2)$ matrix noising on an $n$-vertex graph, relational transformers consuming heavy floating-point operations (FLOPs), and spectral models on unbounded adjacency spectra or the curved orthogonal group $O(n)$. We introduce Efficient Spectral Graph Diffusion (ESGD), decoupling offline orthonormal eigenvector frames $U \in O(n)$ of the shifted symmetric normalized Laplacian (SNL), a traceless operator $S$ centered by subtracting the identity from the standard SNL, from $O(n)$ diffusion over vertex features and bounded eigenvalues. Coupling score networks solely via $S_t = U \mathrm{diag}(Λ_t) U^\top$ at diffusion time $t$ cancels eigenvector sign and multiplicity ambiguity, while degree normalization confines clean spectra $Λ_0$ to a compact $O(1)$ interval aligned with a unit Gaussian prior. We prove vertex permutation invariance, establish degree-independent spectral signal-to-noise ratio (SNR) and score Jacobian bounds, and solve the coupled degree inverse problem in closed form, predicting an exact covalent bond boundary ($Δ_{\max}^{-1} = 0.25$) verified by a molecular phase transition. Across eleven generic and molecular benchmarks, ESGD achieves high topological and chemical fidelity at millisecond latency and end-to-end FLOPs near direct generators, while Grassmannian subspace audits, $O(n)$ Lie algebra perturbations, and iterative retraining reveal unseen eigenspace generalization, zero-shot novelty, and intrinsic planar stabilization.

## 4. Looping in Context: Node Classification with Looped Prior-Fitted Networks

- Authors: Jeongwhan Choi, Jonghyeok Shin, Jongwoo Kim, Woosung Kang, Noseong Park
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.291948015307218
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45524v1
- PDF: https://arxiv.org/pdf/2612.45524v1
- Local PDF: pdf/2026-12-31_04_Looping in Context_ Node Classification with Looped Prior-Fitted Networks.pdf

Prior-fitted networks (PFNs) for graphs classify nodes on arbitrary graphs in a single forward pass. However, how their predictions are formed across layers remains unclear. For tabular foundation models, mechanistic studies show that depth performs iterative refinement and that a single looped transformer block can recover a full-depth model. We investigate whether this holds for graphs, where each layer also performs one hop of propagation. Six mechanistic experiments on the 12-layer NodePFN across 23 benchmarks show that depth plays two roles. The attention branch transfers the labels in the first layer and becomes redundant and self-repairing in later layers. The message-passing branch remains necessary on homophilous graphs, where the loss caused by removing one hop persists to the last layer. The depth at which predictions form increases with homophily in both NodePFN and GraphPFN, and a two-class analysis explains why no fixed depth is optimal across homophily levels. We propose Looped NodePFN, which applies a single block repeatedly and selects its depth for each graph in context from held-out labeled nodes, without gradient updates or additional parameters. With one-tenth of the parameters, it achieves a mean score of 64.0%, compared with 64.6% for the 12-layer model, although it is less accurate on heterophilous graphs, and predicts up to 5.1 times faster once its depth is selected. Thus, a single block suffices for NodePFN, provided that its iterations and message-passing steps are chosen per graph.

## 5. LIMUNE: Likelihood-Integrated Multi-Scale Neighbour Embedding for Local and Global Structure

- Authors: Omid Shams Solari
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.IR, stat.ME, stat.ML
- Relevance: 3.275137415941397
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45805v1
- PDF: https://arxiv.org/pdf/2612.45805v1
- Local PDF: pdf/2026-12-31_05_LIMUNE_ Likelihood-Integrated Multi-Scale Neighbour Embedding for Local and Global Structure.pdf

Two-dimensional embeddings of high-dimensional data traditionally prioritise either local neighbourhood preservation (t-SNE, UMAP) or macro-scale metric fidelity (MDS, Isomap). Recent hybrid methods (DREAMS, AnchorMap, MERIDIAN) combine a t-SNE core with global regularisers or multi-phase schedules, leaving the local-versus-global trade-off implicit rather than governed by one stationary objective. We introduce LIMUNE, which minimises a unified objective coupling two per-pair log-likelihoods via one scalar $λ$: (i) the Kullback-Leibler divergence from an adaptive multi-scale neighbour distribution to a Student-$t$ embedding kernel, eliminating single-perplexity tuning, and (ii) a monotone rank-copula distance loss over a symmetric $K_{\mathrm{glob}}$-regular random pair graph (with profile-Gaussian and log-normal special cases), eliminating the $N/L$ degree imbalance and radial hub drift of bipartite landmark graphs in $O(N)$ time. Target distances (ambient, geodesic, diffusion) are selected via an intrinsic Gauss-developability screen or held-out local fit. We derive the exact gradient, scale-identifiability direction and curvature, pair a parameter-free $C^1$ repulsion homotopy with a Jacobi preconditioner, and provide damped-Newton conditional MAP placement with split-conformal and Mondrian novelty $p$-values. Across 16 methods (five seeds) on 71 development and 32 disjoint held-out datasets, LIMUNE ranks first on all-scale $R_{\mathrm{NX}}$ AUC on both suites and on all-pairs global Spearman across all 103 sets, controls novelty FDR at $\le 0.049$ at nominal $q=0.10$ across 6/6 atlases (vs. 0.11-0.56 for uncalibrated heuristics), cuts out-of-sample refit drift by 19.4%, and scales to $10^7$ points on one 24 GB GPU via fused Triton CUDA kernels. Code and archive: https://github.com/osolari/LIMUNE and https://doi.org/10.5281/zenodo.25730245.

## 6. Synapo: Contrastive Character Learning for Image-Based Phylogenetic Inference

- Authors: Yang Song, Yan Li, Lingfa Meng, Zhongxiang Dai, Samir Bhatt, Hengguan Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.268731519592693
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46814v1
- PDF: https://arxiv.org/pdf/2612.46814v1
- Local PDF: pdf/2026-12-31_06_Synapo_ Contrastive Character Learning for Image-Based Phylogenetic Inference.pdf

Inferring evolutionary relationships from photographs requires more than visual similarity. Visual foundation models provide rich continuous features, but these representations are not explicitly trained to distinguish candidate tree topologies. Meanwhile, established maximum-likelihood tools infer evolutionary relationships from character states, requiring a suitable representation to connect continuous visual features to their discrete-state models. We introduce Synapo, a phylogenetic Boltzmann machine that learns discrete visual features, called characters, with soft state assignments. To learn characters that distinguish tree structures, we design a topology-contrastive loss that compares candidate-tree likelihoods and favors the relationships specified by training reference trees. Experiments on synthetic and real-world benchmarks show improvements over strong image-based baselines, with ablations and feature analyses examining the role of each design choice.

## 7. ATOM: A Shared Interface for 3D Atomic Geometry in Large Language Models

- Authors: Keqiang Yan, Sheng Gong, Menghang Wang, Wen Yan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.137714273873346
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45595v1
- PDF: https://arxiv.org/pdf/2612.45595v1
- Local PDF: pdf/2026-12-31_07_ATOM_ A Shared Interface for 3D Atomic Geometry in Large Language Models.pdf

We introduce ATOM (Atomic Tokenization of Matter), a simple and versatile extension that enables a pretrained large language model to process three-dimensional atomic coordinates directly alongside text. ATOM represents each atom with a single element token and uses the model's existing rotary position embeddings to encode its location in space. Differences in rotary positions encode interatomic displacements, while a structure-aware mask allows bidirectional attention within each structure and preserves autoregressive text generation. This design requires no separate geometric encoder and preserves the backbone's Transformer layer architecture. We demonstrate the efficiency and versatility of ATOM by fine-tuning Qwen3.8-27B across molecules, proteins, and crystals. Compared with fine-tuning on coordinates written as text, ATOM may reduce training cost. Compared with specialized scientific models, ATOM may approach comparable accuracy.

## 8. REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash

- Authors: Yang Liu, Junhao Hu, Hongyan Chen, Huayi Jin, Canhui Chen, Guanjie Chen, Ruozhou He, Chenchen Hong, Tiancheng Hu, Nianqi Li, Anmin Liu, Yifei Liu, Yilong Luo, Mingxiao Ma, Bing Tian, Boyu Wang, Yuzheng Wang, Zhiyong Wang, Biao Zhang, Zhaokai Luo, Tao Xie
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI, cs.SE
- Relevance: 3.0867993964597162
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46785v1
- PDF: https://arxiv.org/pdf/2612.46785v1
- Local PDF: pdf/2026-12-31_08_REDKNOT-MLA_ Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash.pdf

Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

## 9. MedRule: Rethinking rule-based medical image analysis in the era of large language models

- Authors: Chulong Zhang, Chenghao Qiu, Feiyang Du, Zhenyu Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.071413996714054
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45907v1
- PDF: https://arxiv.org/pdf/2612.45907v1
- Local PDF: pdf/2026-12-31_09_MedRule_ Rethinking rule-based medical image analysis in the era of large language models.pdf

Classical medical image classifiers typically learn from a fixed set of measurements. We investigated whether large language models (LLMs) could design the measurements themselves and produce classical predictors competitive with modern neural networks. In MedRule, agents use whole images and class labels to revise both feature extraction code and statistical classifiers. The resulting programs run without an LLM or a neural feature extractor. We compared open-ended and hypothesis-driven searches, with separate sessions at limits of 5, 12 and 50 rounds of development feedback. We locked 190 prediction sets across seven source and three external cohorts before scoring. On two new internal holdouts, the 50-round open-ended programs achieved areas under the receiver operating characteristic curve (AUROCs) of 0.882 for melanoma on dermoscopy and 0.770 for SARS-CoV-2 PCR positivity on chest CT. The highest test AUROCs among networks trained from scratch were 0.874 and 0.763, respectively. The best average precision (AP) among these networks exceeded that of the corresponding program on both tasks. The five-round open-ended programs exceeded the development-selected fixed-feature classifiers on both AUROC and AP in all seven source cohorts. On external chest CT, the five-round open-ended and hypothesis-driven programs achieved AUROCs of 0.783 and 0.792, whereas transfer was weak for cardiac MRI. MedRule shows that LLMs can design competitive classical predictors while giving researchers explicit procedures for comparing color, spatial structure and motion.

## 10. Neural-to-Symbolic Web Content Extraction at Billion Scale

- Authors: Yang Zhou, Zhixian Xie, Rijian Luo, Lei Yan, Pinhan Zhang, Xiaozhao Wang, Shengfeng He
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.068749546741567
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46084v1
- PDF: https://arxiv.org/pdf/2612.46084v1
- Local PDF: pdf/2026-12-31_10_Neural-to-Symbolic Web Content Extraction at Billion Scale.pdf

Efficient web content extraction remains a fundamental challenge in web data mining. While large language models (LLMs) achieve remarkable extraction quality through their reasoning capabilities, applying them to billions of web pages via per-page inference is computationally prohibitive. We propose Neural-to-Symbolic Reasoning (NSR), a paradigm that shifts LLMs from online inference engines to offline synthesizers of reusable symbolic programs. Instead of performing expensive per-page LLM inference, NSR distills LLM reasoning into compact Symbolic Decoders, interpretable and deterministic programs that execute efficiently on CPUs at negligible cost. To enable scalable synthesis, NSR first partitions web pages into structurally consistent clusters, allowing pages with shared layouts to reuse the same decoder. It then introduces \emph{Agentic Searching}, where LLMs autonomously generate, evaluate, and refine candidate symbolic programs, ultimately synthesizing an expert symbolic decoder for each cluster. NSR achieves state-of-the-art extraction quality across multiple benchmarks while producing higher-quality corpora for both LLM pre-training and Web-QA. We further deploy NSR in a production search engine processing over 50 billion web pages. By amortizing neural reasoning into reusable symbolic programs, NSR reduces GPU computation by orders of magnitude while preserving extraction quality, establishing a practical paradigm for interpretable, web-scale content extraction in the LLM era.

## 11. How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents

- Authors: Daanish Aleem Qureshi, Syed Asad Rizvi, Jenel Armstrong, Aakash Patel, Shiyang Zhang, Sizhuang He, Peiwen Li, Albert Higgins-Chen, David van Dijk
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.DB, q-bio.GN
- Relevance: 3.053709719516089
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46034v1
- PDF: https://arxiv.org/pdf/2612.46034v1
- Local PDF: pdf/2026-12-31_11_How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents.pdf

AI agents answer biological questions by querying databases and knowledge graphs, yet how the storage format of that knowledge affects their accuracy and efficiency has not been measured. In this work, we conduct a controlled study of different data storage formats for DNA methylation data, a domain which requires structured retrieval. We introduce MethylGraph, a multilayer heterogeneous knowledge graph with over 131,000 entities and 766,000 edges covering DNA methylation concepts and literature. Holding the facts fixed, we give the same agent MethylGraph or one of four other storage formats and compare accuracy and token use on MethylForms, a benchmark of 701 questions derived from existing DNA methylation databases. On ordinary questions, MethylGraph with gpt-5.6-luna as the model was as accurate as SQL (97.7% against 98.3%, 95% CI for the difference -1.7 to 0.5) and used 32% fewer tokens. On long-path questions spanning many relation types, MethylGraph was more accurate than SQL by 52.3% (100% against 47.7%, 95% CI 42.4 to 62.1) and used 83% fewer tokens, showing that graph traversal outperforms SQL on these questions. The open-weight Qwen3.8-27B was also more accurate with MethylGraph on these questions. We will release MethylForms and supporting code.

## 12. Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling

- Authors: Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, Juncheng Hu, Zhenji Li, Guotao Liang, Rijie Zeng, Jing Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 2.9882982995417096
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46670v1
- PDF: https://arxiv.org/pdf/2612.46670v1
- Local PDF: pdf/2026-12-31_12_Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling.pdf

A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of the modified elements. In this paper, we reformulate web world modeling as node-level DOM mutation prediction. We decouple structure and content prediction using two heads of a single lightweight, action-conditioned graph neural network (GNN). A structural head labels each existing node as kept, modified, or deleted (which elements change), and a parallel, non-autoregressive content head predicts the updated attributes of modified nodes (what they become). Without language model fine-tuning, our GNN achieves a structural F1 of 0.843 on RLVR-World, close to the 0.847 achieved by a generative expert fine-tuned with reinforcement learning. On the same inputs, median latency per action is 16.1 ms for our GNN to locate changes and 2.92 s for the expert to generate edits, a roughly 180-fold difference. In a matched ablation with the same GNN backbone, separating change localization from attribute prediction raises mean full F1 from 0.591 to 0.612. These results show that separating change localization from content prediction enables web agents to efficiently compare multiple candidate actions. We release our code at https://github.com/theignorantt/WebGNN.

## 13. Train on the Detour: Forward-Efficient Data Selection from Label-Anchored Flows

- Authors: Jingwen Zhang, Lixin Zhan, Ke Qi, Xiaonan Lu, Zheng Wang, Yaping Wang, Kaixuan Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9839616142481895
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45975v1
- PDF: https://arxiv.org/pdf/2612.45975v1
- Local PDF: pdf/2026-12-31_13_Train on the Detour_ Forward-Efficient Data Selection from Label-Anchored Flows.pdf

In online data selection, estimating training utility from per-example gradients requires costly backward passes through large language models. We therefore examine representations already available from the forward pass. Examples with similar prediction losses can exhibit markedly different representation trajectories across layers. We investigate whether these trajectories can help determine which examples to train on next. We propose Label-Anchored Geodesic Discrepancy (LAGD), a forward-efficient framework for online data selection. To construct a reference, LAGD projects each layer's token states onto a low-rank Grassmannian subspace and defines a label-anchored target subspace; the geodesic from the initial state to this target yields a minimum-energy reference trajectory. For scoring, we compare the observed layer-wise trajectory against this reference, detrend the endpoint-induced shift, and decompose the discrepancy into endpoint mismatch and low-frequency interior deviation. We sum the two standardized components to obtain the selection score without computing model-parameter gradients. Our experimental results demonstrate that training on only the top $10\%$ of data selected by LAGD can outperform full-data training while requiring substantially less selection time than gradient-based baselines. These results suggest that label-anchored trajectory discrepancies can serve as a useful signal for efficient data selection in instruction tuning.

## 14. AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs

- Authors: Jiujiu Chen, Yazheng Liu, Sihong Xie, Hui Xiong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.923168864136183
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46789v1
- PDF: https://arxiv.org/pdf/2612.46789v1
- Local PDF: pdf/2026-12-31_14_AoG_ Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs.pdf

The strong reasoning capabilities of large language models (LLMs) enable LLM-based agents to solve complex reasoning tasks through interactions with external tools and knowledge base. These interactions incur token and latency costs, but their benefits vary across decisions. In knowledge graph reasoning under a limited action budget, uniform exploration effort can waste actions on clear relation choices while leaving ambiguous ones insufficiently inspected. Reusing execution feedback poses another challenge: agents must avoid repeating verified failures without excluding actions that may be valid in a changed context. To address these challenges, we introduce \method, a training-free reasoning agent over knowledge graphs that couples on-demand evidence acquisition with retry-scoped exact traversal exclusions. It uses uncertainty to switch relation exploration policy and bounded graph inspection. Verified local failures are retained in the current retry state as exact traversal exclusions. The key is scoped to the current query and chain fingerprint and does not encode all semantic context fields. Evaluation across three KGQA benchmarks shows that \method achieves a favorable balance of answer quality and inference cost when compared with training-free agents under the reported inference settings.

## 15. The Canonical Subspace Hypothesis: A Persistent Low-Rank Geometry for LLM Generation

- Authors: Firas Laakom, Haobo Chen, Jürgen Schmidhuber, Yuheng Bu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.921173569027975
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46713v1
- PDF: https://arxiv.org/pdf/2612.46713v1
- Local PDF: pdf/2026-12-31_15_The Canonical Subspace Hypothesis_ A Persistent Low-Rank Geometry for LLM Generation.pdf

Large language models predict the next token from vocabularies exceeding \(10^5\) tokens, suggesting an extremely high-dimensional output space. Yet it remains unclear whether their predictive distributions exploit this enormous space, or instead vary within a much smaller structure as context varies. We develop a spectral framework that characterizes this geometry directly in probability space. By separating the model's predictive marginal from context-dependent probability variation, the framework decomposes LLM next-token prediction into orthogonal token-side canonical modes, revealing both the dimensionality and orientation of the predictive geometry. Surprisingly, we find that LLM prediction is organized around a much smaller canonical geometry despite their vast vocabulary. Across model families and context distributions, nearly all context-dependent predictive variation is captured by a small set of dominant token modes: only \(9.7\%\)--\(24.0\%\) of the token-space dimensions account for \(99.9\%\) of this variation. More surprisingly, this geometry remains largely intact under downstream adaptation. Fine-tuning changes the model's conditional predictions while largely preserving the concentration of the canonical spectrum and the dominant canonical token subspace, even across different downstream tasks. These observations motivate the \emph{Canonical Subspace Hypothesis}: pretrained language models organize next-token prediction around a low-dimensional canonical token geometry that downstream adaptation largely reuses rather than reconstructs. More broadly, our framework provides a general tool for studying how the geometry of LLM prediction is formed, preserved, and transformed throughout training.

## 16. Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models

- Authors: Akshit Srivastava, Pin-Yu Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.920403583816796
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47121v1
- PDF: https://arxiv.org/pdf/2612.47121v1
- Local PDF: pdf/2026-12-31_16_Democratizing AI Safety Training_ A Framework for Federated Inference Guardrail Deployed on Language Models.pdf

Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained centrally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small, locally deployed models. Hence, this paper presents Federated Inference Guardrail (FIG), a framework in which LLM deployments contribute their activation statistics across harmful and benign data classes captured during inference to build a shared guardrail in a closed form and in a single round, without prompt sharing and with no iterative optimizations. Across two model families and three safety tasks, FIG matches a centrally trained probe on all data, improving AUPRC by up to 2.6x over a guardrail built by a single deployment alone, and outperforms dedicated guard models while adding over 40x less latency. Within FIG, adding noise once to the shared statistics comes within 0.015 AUPRC of differentially privacy training (DP-SGD) at a strong privacy, in one round instead of about 1,200 training rounds.

## 17. GHOST: Gene-regulation and Homeostasis in Optimal Single-cell Transport

- Authors: Heather A. Harrington, Asgar Jamneshan, Leyi Jiang, Martin Keller-Ressel, Kelly Maggs, Maximilian Wiesmann
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: math.OC, math.ST, q-bio.MN
- Relevance: 2.9172493183342003
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46729v1
- PDF: https://arxiv.org/pdf/2612.46729v1
- Local PDF: pdf/2026-12-31_17_GHOST_ Gene-regulation and Homeostasis in Optimal Single-cell Transport.pdf

We infer evolutionary dynamics for cell populations in homeostasis from single time-snapshot data modeled as transport plans of Markov processes. Additional biological input is provided by a gene regulatory network. Consistency with its regulatory relations constrains the dynamics of the inferred transport plan. Combined with the principle of least effort this is encoded in a discrete optimal transport problem with equal marginals. No assumption on a pre-specified SDE model is being made: the underlying process is Markovian with transitions determined by the transport plan. On a simulated Waddington landscape, we use a Hodge decomposition to distinguish cyclic motion from branching towards two terminal cell fates. In human dermal fibroblasts, GHOST recovers the known direction of cell-cycle progression in the first two principal components, using only the signs of RNA splicing and decay as regulatory input.

## 18. How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System

- Authors: Yue Zhang, Nhan Nguyen, Radhika Bhargava
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.909239779528071
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45484v1
- PDF: https://arxiv.org/pdf/2612.45484v1
- Local PDF: pdf/2026-12-31_18_How Many Agents Can an LLM Route Over_ Accuracy, Latency, and Cost in a Production Multi-Agent Routing System.pdf

With the rapid increase in sub-agents (tools, or skills), routing at scale becomes a critical bottleneck in building effective multi-agent systems. Listing all sub-agents in the native function-calling interface or prompts fails at scale due to limited context length, attention degradation, and prohibitive latency and cost. Several work investigated finetuning retrieval models with a large collection of curated tool-use datasets or enriching embedded texts with agent pre-execution traces. However, these solutions are not deployment friendly in practical applications. The current work employs a three-staged, training-free approach that combines semantic search, cross-encoder reranker and LLM selection, all using the off-the-shelf models. The approach is validated on an internal, real-world enterprise routing dataset (1.2K+ sub-agents) curated from the production traffic at AWS Support. The results demonstrate that the three-stage approach strike balance between routing performance, latency and cost despite its simplicity, elevating the routing performance of the smaller Haiku 4.5 model to Opus 4.8 level with only 10% of the Opus model cost. On a public benchmark (9.7K+ sub-agents), our training-free approach reaches performance comparable to the fine-tuned model. We share learning from the production deployment, along with several ablation study and investigation on the effective capacity that LLM can route over, providing insights and practical guidance for practitioners building agent routing for multi-agent systems at scale.

## 19. Roll Out and Roll Back: Diffusion LLMs are Their Own Efficiency Teachers

- Authors: Fanqin Zeng, Feng Hong, Yu Geng, Huangjie Zheng, Xiaofeng Cao, Ya Zhang, Bo Han, Yanfeng Wang, Jiangchao Yao
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-28
- DOI: https://doi.org/10.1109/tpami.2026.3768438
- Categories: Natural Language Processing Techniques, Topic Modeling, Generative Adversarial Networks and Image Synthesis
- Relevance: 2.898222047158614
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3768438
- PDF: https://arxiv.org/pdf/2605.16941
- Local PDF: pdf/2026-12-31_19_Roll Out and Roll Back_ Diffusion LLMs are Their Own Efficiency Teachers.pdf

Diffusion Large Language Models (DLLMs) promise fast parallel generation, yet open-source DLLMs still face a severe quality-speed trade-off: accelerating decoding by revealing multiple tokens often causes substantial quality degradation. We attribute this dilemma to a train-inference mismatch amplified by irreversible decoding. While training reconstructs tokens from randomly corrupted states, efficient inference requires an adaptive denoising order, where easier tokens are revealed earlier and context-dependent ones are deferred. This view motivates two complementary methods: an inference-time method that makes parallel decoding revokable, and a training-time extension that distills the reliable order exposed by this revokable process. Accordingly, we first propose Wide-In, Narrow-Out (WINO), a training-free decoding algorithm that enables revokable parallel generation. WINO aggressively drafts multiple tokens, verifies generated tokens with enriched global context, and re-masks unreliable ones for later refinement. Building on this discovered order, we further introduce WINO+, which injects the verified denoising trajectories produced by WINO into model parameters, aligning training with efficient inference. Experiments on LLaDA and MMaDA show that WINO improves both quality and efficiency, while WINO+ further strengthens this progression. On GSM8K, WINO improves accuracy from 73.24% to 75.82% with a 6.10× step reduction, and WINO+ further achieves 76.58% with a 6.83× reduction. On Flickr30K, WINO+ reaches a 16.22× step reduction with improved CIDEr. These results demonstrate that DLLMs can serve as their own efficiency teachers by first discovering reliable denoising orders through revokable decoding and then learning to follow them for faster generation.

## 20. Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation

- Authors: Lihao Zhuang, Wei Chen, Delu Zeng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8281376203376474
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46268v1
- PDF: https://arxiv.org/pdf/2612.46268v1
- Local PDF: pdf/2026-12-31_20_Token-Efficient Reasoning in Large Language Models_ Understanding, Methods, and Evaluation.pdf

Large Reasoning Models trained with reinforcement learning and long Chain-of-Thought supervision perform well on mathematics, formal logic, programming, and scientific tasks, but their reasoning traces frequently become longer and more repetitive than accuracy gains justify. This survey reviews single-trajectory methods for maintaining or improving accuracy with fewer output tokens, counting both reasoning and answer tokens while setting aside parallel test-time scaling, serving-system optimizations, multi-model routing, tool-augmented agents, and readability analyses. We first review empirical causes of inefficiency, including overthinking, underthinking, training-induced length bias, limits on self-correction, redundancy-detection criteria, and token utility. For explicit methods, we separate two distinct dimensions: process efficiency controls how much explicit thinking a model performs, and representation efficiency changes the form of intermediate steps. We then cover implicit and latent reasoning methods, where output-token counts alone do not capture internal computation and must be read alongside latent depth, FLOPs, and latency. Covering literature through December 2026, we summarize evaluation metrics, reported accuracy-length trade-offs, multimodal extensions, and open evaluation problems.

## 21. TACTdiff: Type-Aware Conditional Temporal Diffusion for Synthetic Clinical Data

- Authors: Nazia Nafis, Raffaele Marchesi, Alvaro Martinez-Perez, Maria-Cruz Villa-Uriol, Venet Osmani
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.7935621647415063
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46607v1
- PDF: https://arxiv.org/pdf/2612.46607v1
- Local PDF: pdf/2026-12-31_21_TACTdiff_ Type-Aware Conditional Temporal Diffusion for Synthetic Clinical Data.pdf

We introduce TACTdiff, a latent diffusion model that decodes each variable type through a dedicated output head, preserves temporal coherence, and uses group conditioning to generate either full synthetic populations or specific demographic groups. We benchmarked it against five baselines on three clinical cohorts (Sepsis, Hypotension, eICU) and two non-clinical datasets, evaluating fidelity, privacy, downstream utility, fairness and bias mitigation. TACTdiff achieved the lowest Wasserstein distance across all five datasets, with membership-inference attacks at chance. In the Sepsis cohort, a classifier trained solely on TACTdiff's synthetic data predicted mortality nearly as accurately as one trained on real data (AUROC 0.742 vs 0.748). In the Hypotension cohort, where the minority group was disadvantaged, augmenting real training data with TACTdiff's synthetic minority patients increased minority-group AUROC from 0.738 to 0.782 without degrading majority-group performance. In eICU, TACTdiff reproduced the rare mortality rate (1.9% vs 1.8% real), whereas three generative baselines produced less than half of it. Explicitly modelling mixed variable types alongside their temporal trajectories enhances the utility of synthetic clinical data for downstream predictive modelling. Furthermore, reliable conditional generation of targeted subgroups provides a practical foundation for bias mitigation.

## 22. Towards Efficient Consistency Models via Variance-Reduced Distillation

- Authors: Useok Choi, Seungjoon Lee, MyeongAh Cho
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 2.776386040552757
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47028v1
- PDF: https://arxiv.org/pdf/2612.47028v1
- Local PDF: pdf/2026-12-31_22_Towards Efficient Consistency Models via Variance-Reduced Distillation.pdf

Diffusion models have demonstrated remarkable performance across a wide range of generative tasks; however, their high sampling cost remains a critical bottleneck. To address this, Consistency Distillation was proposed, offering a reduction in sampling cost by distilling a pretrained diffusion model. However, achieving generative quality comparable to diffusion models requires extensive training for distillation process, posing a substantial computational challenge. In this paper, we introduce Variance-Reduced Consistency Learning (vrCL), a novel distillation technique that enables stable and efficient training of consistency models without relying on teacher model evaluations. By leveraging student-guided sample pair, vrCL ensures training stability while significantly reducing computational costs. This design eliminates the need for repeated teacher model evaluations during training, resulting in high computational efficiency and significantly reduced training time. Empirical results demonstrate that vrCL achieves competitive generative performance with high training efficiency, reaching strong results within just 100k training iterations.

## 23. ENS-LLM-IDS: Ensembles of Large Language Models for Network Intrusion Detection

- Authors: Mustafa Abdallah
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.CR, cs.LG, cs.NI
- Relevance: 2.7739559407702585
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45647v1
- PDF: https://arxiv.org/pdf/2612.45647v1
- Local PDF: pdf/2026-12-31_23_ENS-LLM-IDS_ Ensembles of Large Language Models for Network Intrusion Detection.pdf

Network attacks continue to grow in number and complexity, which calls for accurate and adaptable intrusion detection. Large language models (LLMs) can classify network flows from a short prompt and need little or no training data. However, the performance of a single LLM varies strongly with the model, the prompting mode and the chosen examples. In this work, we study whether ensemble learning can overcome this limitation. We therefore develop ENS-LLM-IDS, a framework that combines the decisions of several LLMs without retraining them. ENS-LLM-IDS uses five open-weight LLMs, namely Qwen2.5, Gemma4, Llama3.3, Qwen3.8 and Phi4, in zero-shot, few-shot and retrieval modes. It covers more than 20 ways of combining them, including voting, bagging, boosting, stacking and hybrids with classical models. We evaluate these methods on two public datasets, 5G-NIDD and IDS2025. The experiments show that stacking helps most when the single models are weak. For example, it raises zero-shot accuracy on 5G-NIDD from 0.513 to 0.834. In retrieval mode, no LLM-only ensemble is significantly better than the best single LLM. A random forest trained on the same labelled flows is also stronger than stacked LLMs in zero-shot and few-shot modes. The LLMs add value on attack types that are absent from all labelled data. Combining them with a random forest raises mean recall on such attacks from 0.55 to 0.69 on 5G-NIDD, with a false positive rate of 0.07. We release our source code to support further research.

## 24. Task-Oriented Cross-Layer Adaptive Residual Enhancement for EEG Foundation Models

- Authors: Chenchao Yu, Yanbo Meng, Zhouyang Xu, Yulong Liu, Yonghao Song, Ge Rong, Xuan Wen, Haojie Xiao, Sirui Han, Yike Guo, Xiaorong Gao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.HC
- Relevance: 2.769828636092865
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46309v1
- PDF: https://arxiv.org/pdf/2612.46309v1
- Local PDF: pdf/2026-12-31_24_Task-Oriented Cross-Layer Adaptive Residual Enhancement for EEG Foundation Models.pdf

Downstream adaptation of electroencephalography (EEG) foundation models typically relies on final-layer representations, whereas directly fusing hierarchical features may introduce redundant or task-irrelevant information. To address this limitation, this study proposes cross-layer adaptive residual enhancement (CLARE), which extracts candidate complementary information through cross-layer prediction and selectively integrates the predictive residuals through dynamic gating. Its task-oriented extension, TO-CLARE, adds auxiliary classification supervision to construct layer-specific task spaces, aligning residual extraction with the downstream classification objective. Both are evaluated on four EEG foundation models and three EEG decoding tasks under within-subject and cross-subject protocols. With EEG-JEPA frozen as the encoder, TO-CLARE achieves mean balanced accuracy (BA) of 57.33% and macro-averaged F1 score (Macro-F1) of 56.47% across the three datasets and two protocols, improving BA over Final-layer only, Concatenation, Sum, and Attention-based fusion by 3.73, 5.21, 1.70, and 5.09 percentage points, respectively, and exceeding CLARE by 1.79 and 1.61 percentage points in BA and Macro-F1. This comes at the cost of 446,773 additional parameters, about 9.1% of the frozen encoder. Ablations show that predictive residuals outperform full auxiliary-layer features in most settings and that additional auxiliary layers help within-subject performance. On the other three foundation models (CBraMod, LaBraM-Base, and REVE-Base), TO-CLARE improves over the final-layer baseline in 17 of 18 dataset-protocol settings, whereas simple concatenation remains stronger on FACED with CBraMod. These findings indicate that task-oriented cross-layer predictive residual learning is a promising way to improve the downstream use of hierarchical representations in EEG foundation models.

## 25. CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference

- Authors: Cunyang Wei, Prajwal Singhania, Abhinav Bhatele, Yafan Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.DC, cs.AI, cs.LG
- Relevance: 2.7598257340873538
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45583v1
- PDF: https://arxiv.org/pdf/2612.45583v1
- Local PDF: pdf/2026-12-31_25_CacheSplice_ An Efficient Self-Speculative System for Long-Context Large Language Model Inference.pdf

Large language models (LLMs) are increasingly used in long-context applications, such as code understanding, document analysis, and agents. In long-context inference, the key-value (KV) cache becomes the bottleneck of both GPU memory and decoding speed. Existing optimizations for long-context inference cannot achieve low GPU memory, high speed, and high accuracy at the same time. We present CacheSplice, an efficient self-speculative inference system that tackles these challenges. We introduce an efficient KV representation that keeps a low-bit KV cache in GPU memory for drafting and offloads the residual bits to host memory. To preserve the accuracy with little data movement, we propose mixed-precision verification, which splices the residual bits back for only the important entries and uses the low-bit KV cache for the rest of the context. We further develop efficient attention kernels that compute directly on the low-bit KV cache, and adapt the configuration to the model, hardware, and workload. We evaluate CacheSplice on A100 systems, where it reduces the KV cache in GPU memory by up to 5.5x and improves the decoding throughput by up to 3.3x over vLLM, while matching the accuracy of full-precision inference.

## 26. Step-Opt++: Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling

- Authors: Junran Pan, Yang Wu, Yifan Zhang, Yang Huang, Ning Xu, Jian Cheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.745420589042633
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46786v1
- PDF: https://arxiv.org/pdf/2612.46786v1
- Local PDF: pdf/2026-12-31_26_Step-Opt++_ Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling.pdf

Large Language Models have been increasingly applied to automated optimization modeling in Operations Research. However, three challenges limit their reliability on complex tasks: 1) existing training corpora are dominated by structurally simple formulations and offer limited exposure to problems involving intricate logical couplings, mixed-integer variables, or nonlinear terms; 2) generated solver code frequently executes without error yet silently deviates from the intended specification, a class of semantic failures that standard execution-based validation cannot detect; and 3) reinforcement learning from solver feedback receives little positive signal on hard problems, for which a group of sampled solutions rarely contains a correct one. We propose Step-Opt++, a framework that addresses these issues by learning only from verified experience, at the level of both data generation and policy training. An Evolutionary Data Synthesis mechanism, governed by a meta-controller Planner, evolves a small seed pool into a structurally diverse corpus through targeted strategies that progressively introduce complex modeling elements. A Dual-Reflector then verifies both problem descriptions and solver implementations, filtering out instances that are executable yet semantically misaligned. On the resulting corpus, the model is warmed up by supervised fine-tuning and then refined with Self-Imitation GRPO, which locally repairs failed rollouts by resampling from execution-guided truncation points and imitates solver-verified fixes with difficulty-aware weights, distilling solutions discovered through local search and solver feedback into single-pass generation. Experiments on seven benchmarks show that Step-Opt++ built on Qwen3-8B attains an average accuracy of 81.76%, compared with 70.24% for the state-of-the-art specialized baseline.

## 27. When Can We Stop Evaluating a Large Language Model? Synchronous Elimination and Optimal Query Costs on Finite Benchmarks

- Authors: Zhikai Jia, Qiufen Xia
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7313353990498674
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46254v1
- PDF: https://arxiv.org/pdf/2612.46254v1
- Local PDF: pdf/2026-12-31_27_When Can We Stop Evaluating a Large Language Model_ Synchronous Elimination and Optimal Query Costs on Finite Benchmarks.pdf

Evaluating large language models typically requires every model to answer every benchmark question. To select the best model, we can stop evaluating a candidate once we have enough evidence to rule it out. Existing methods exploit correlations by asking models the same questions. We observe that when strong models err on different questions, their average score can be more stable than any individual score. We propose Refresh, a synchronous elimination algorithm that compares each candidate with a weighted average of its rivals. We derive optimal weights from per-model query lower bounds for finite benchmarks. Refresh updates the weights periodically using observed paired score differences, without historical data. We prove that Refresh controls the probability of selecting a suboptimal model on every fixed score table and simultaneously attains all per-model lower bounds in our asymptotic regime. At the same error tolerance, our method outperforms all baselines in both average query cost across benchmarks and mean query cost on the worst benchmark.

## 28. Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration

- Authors: Muzammil Behzad
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.721811301392702
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46468v1
- PDF: https://arxiv.org/pdf/2612.46468v1
- Local PDF: pdf/2026-12-31_28_Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration.pdf

AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task success, end-to-end latency, device energy, transmitted bytes, monetary cost, resilience to intermittent connectivity, and the privacy and security of data sent upstream. To unify these perspectives, this paper reviews the research on agent benchmarks, efficiency benchmarks, LLM routing, and IoT and edge simulation to examine end-to-end evaluation of small-large model collaboration. We formalize the collaborative agent as a routed, multi-tier decision process and define metrics that decompose latency, energy, communication, and cost across the device, network, edge, and cloud. We also present a taxonomy with four dimensions and ten metric families, covering effectiveness, efficiency, collaboration and resilience, and trustworthiness and statistical validity. The taxonomy includes formal definitions for more than twenty metrics. Our comparison of nineteen benchmarks and frameworks finds broad coverage of task success and tool use, but limited evaluation of network conditions, disconnection, collaboration, privacy, and security. The presented analytical models illustrate eight effects that single-number leaderboards can obscure, including how network round-trip time affects speculative decoding, when offloading reduces energy use, how errors compound across agent steps, and how small benchmarks limit statistical resolution. Finally, we describe a reference evaluation harness and reporting card, and identify directions for standardized, trace-driven, and trustworthy evaluation of collaborative agents in real-world IoT environments.

## 29. OrbitTune: Input-Output Task-Orbit Symmetrization for Reliable Fine-Tuning of Tabular Foundation Models

- Authors: Jiansheng Li, Xingxuan Zhang, Peng cui
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.719013072724252
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46040v1
- PDF: https://arxiv.org/pdf/2612.46040v1
- Local PDF: pdf/2026-12-31_29_OrbitTune_ Input-Output Task-Orbit Symmetrization for Reliable Fine-Tuning of Tabular Foundation Models.pdf

Fine-tuning tabular foundation models typically optimizes performance in a single representation of a downstream table, even though feature scales, category codes, class-label IDs, and target units can be arbitrary coordinates of the same prediction task. We propose OrbitTune, an input-output task-orbit objective that fine-tunes models across equivalent task views. OrbitTune consistently reparameterizes query features, context features, context labels, and query targets, and evaluates predictions after decoding to the original output coordinates. This preserves the semantic supervision while encouraging consistent predictions across task representations. We establish fixed-task semantic preservation and characterize Bayes equivariance under a task-orbit symmetric prior. On controlled structural causal model classification tasks, standard fine-tuning exhibits confidence saturation and loss concentration, whereas OrbitTune changes sample-level training dynamics and improves negative log-likelihood and calibration error. Ablations of query removal and task-view replacement over entire updates support the usefulness of samples that become more variable under OrbitTune. On TabZilla, OrbitTune improves mean accuracy, AUC, and macro-F1 over full-parameter fine-tuning and the evaluated augmentation baselines for both LimiX-16M and TabPFN-2.5. On TabArena, its two backbone variants attain the highest classification Elo point estimates among the compared methods. These results support task-level input-output reparameterization as a practical strategy for adapting tabular foundation models.

## 30. Large Language Measurement: Stability and Validity in LLM-Assisted Text Coding

- Authors: Margaret J. Foster
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.CL, cs.AI, stat.ME
- Relevance: 2.7090455608544928
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.46497v1
- PDF: https://arxiv.org/pdf/2612.46497v1
- Local PDF: pdf/2026-12-31_30_Large Language Measurement_ Stability and Validity in LLM-Assisted Text Coding.pdf

Researchers increasingly use large language models (LLMs) to code text. However, validating the resulting data remains expensive and reintroduces the bottleneck of human attention. One solution to this scaling problem is to look for validation signals that do not require human annotation, such as consistency across coding runs and models. We test how informative these signals are in corpora that span medicine, law, and social sciences. We find that differences across documents and corpora account for considerably more variation in coding accuracy than differences across the five models we test. The corpora differ in features such as document length, technical vocabulary, and the judgment required to apply the coding scheme. How consistently a model extracts a label helps researchers identify labels that merit review. However, consistency is much less informative about the accuracy of a new dataset. We demonstrate the implications of LLM coding variability on a corpus of records of public investment in critical materials. By varying models and rules for evaluating consistency and stability, we produce 114 versions of a potential critical materials investment dataset. The resulting datasets differ in the estimated distribution of activities across the critical materials value chain and in the uncertainty around those estimates.
