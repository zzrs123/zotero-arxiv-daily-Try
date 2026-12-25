# Paper Daily Reading - 2026-12-25

## 1. When Should Gene Semantics Correct Graph-Based Perturbation Predictions?

- Authors: Binrui Zhang, Chunchen Wang, Li Sun, Guangyu Wang, Philip S. Yu, Chuan Shi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.6813785412160427
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38866v1
- PDF: https://arxiv.org/pdf/2612.38866v1
- Local PDF: pdf/2026-12-25_01_When Should Gene Semantics Correct Graph-Based Perturbation Predictions.pdf

Single-cell perturbation assays measure gene-expression responses to genetic interventions, but their condition space precludes exhaustive measurement. Prediction can therefore prioritize unmeasured conditions. Gene dependencies are naturally represented as graphs: coexpression and functional relations let graph models transfer observed effects, yet sparse training or graph support weakens extrapolation. Pretrained representations provide complementary knowledge, but may perturb reliable graph responses in the current context. Thus, for each unmeasured condition, the model must decide whether semantic information should correct the graph prediction and by how much without observing its response. We propose Graph-grounded Semantic Routing (GSR), a framework for single-cell perturbation prediction. GSR builds a topology-aware graph response, maps frozen text-derived semantics through a zero-initialized translator to a candidate perturbation-track residual, and uses a label-free Evidence Gate for bounded condition-wise admission. To our knowledge, GSR is the first perturbation-prediction framework to make graph-semantic reliability explicit, label-free, and auditable at the condition level. Across six benchmark datasets evaluated with Systema, GSR has the highest three-seed mean 20-DE correlation, with relative gains of up to 67.5% over the strongest non-GSR baseline. Analyses show that reliability varies by condition and that unconditional semantic admission can degrade prediction.

## 2. CREST: Contrastive Metric Learning for Perturbation Modeling and Retrieval

- Authors: An Wang, David Richmond, Meena Subramanian, Alexander P. Wu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: q-bio.QM, cs.AI
- Relevance: 3.478770248396409
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38195v1
- PDF: https://arxiv.org/pdf/2612.38195v1
- Local PDF: pdf/2026-12-25_02_CREST_ Contrastive Metric Learning for Perturbation Modeling and Retrieval.pdf

In target and drug discovery, the vast combinatorial space of genetic and compound perturbations makes exhaustive screening intractable, positioning candidate retrieval -- the in silico prioritization of promising conditions for physical validation -- as a central practical application. Yet current models frequently fail to rank candidates reliably across unseen cellular contexts, suffering from mode collapse, a behavior encouraged by pointwise reconstruction losses that lack geometric constraints to separate distinct perturbation signatures. We present CREST (Contrastive Retrieval of Expression State Transitions), a metric learning framework that co-embeds context-conditioned perturbation queries and measured transcriptional responses via contrastive alignment, learning a shared geometry that separates distinct conditions for similarity-based candidate ranking. On LINCS L1000 profiles, CREST substantially outperforms all evaluated baselines on candidate retrieval under cell line holdout, and as context diversity scales to 92 cell line-modality pairs, CREST exhibits near-linear gains in retrieval, while capacity-matched pointwise models remain nearly flat. Beyond candidate ranking, CREST's discriminative space flexibly extends to transcriptional response prediction: retrieving nearest-neighbor reference profiles for unseen queries yields response estimates that match or outperform dedicated models. Moreover, CREST extends natively to multi-context single-cell Perturb-seq: on a recently released benchmark for inverse perturbation retrieval across unseen contexts, it significantly outperforms 12 of 13 baselines and achieves near-parity with the top method despite training on fewer cellular contexts. Overall, CREST highlights contrastive metric learning as an effective, scalable foundation for candidate prioritization and perturbation response prediction within a single geometric framework.

## 3. Cluster Structure Predicts and Improves Transfer Across Graphs

- Authors: Ayan Chatterjee
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.4663019979737477
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39367v1
- PDF: https://arxiv.org/pdf/2612.39367v1
- Local PDF: pdf/2026-12-25_03_Cluster Structure Predicts and Improves Transfer Across Graphs.pdf

Graph foundation models (GFMs) must classify the nodes of graphs they were not trained on, from a few labels per class. We show that cluster structure helps them in two places, at test time and in pretraining, and that in both what counts is whether the clusters follow the new graph's classes. At test time, we treat the clusters of the target graph, found without labels, as domains under label shift. We prove that re-weighting a model's posterior by the class prior of its cluster is then at least as accurate as both the model and the purity of the clusters, with a gain bounded by how much the clusters depend on the classes. Cluster-prior inference (CPI), a training-free step built on this result, runs after any model that outputs class scores. With every confirmatory test registered before it was run, CPI raised the few-shot accuracy of GraphAny, a published GFM, by 1.9 points over 16 graphs with up to 2.4 million nodes (95% CI 0.8 to 3.1, better on 13; 7.5 points on ogbn-arxiv) and that of four simpler models by 1.7 to 3.7 points. The gain grew with the class dependence of the clusters, as the bound predicts. In pretraining, raising the weight of a prototype loss shared across source graphs raised accuracy on 12 held-out graphs by 4.5 points on average, but the change on each graph followed the change in agreement between its clusters and its classes (Spearman 0.82), not the change in how tight the clusters were (0.09). Shuffled clusters lowered every model's accuracy under CPI, and frozen encoders like ours still trail their own input features on average.

## 4. ENIGMA: Equivalent but Non-Isomorphic Computational Graphs for Model Training Acceleration -- LLM-Guided Optimization of Step Time, Peak Memory, and Numerical Error

- Authors: Zheng Li, Jerry Cheng, Huanying Helen Gu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.3040902829095864
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38482v1
- PDF: https://arxiv.org/pdf/2612.38482v1
- Local PDF: pdf/2026-12-25_04_ENIGMA_ Equivalent but Non-Isomorphic Computational Graphs for Model Training Acceleration -- LLM-Guided Optimization of.pdf

The growing hardware demands of large models have made training increasingly inaccessible to universities and small research institutions. How much of this computational cost is intrinsic to the model, and how much depends on how we compute it? We formulate the entire training process, including forward computation, loss evaluation, backpropagation, and optimization, as a unified state transition. The same mathematical state transition can be realized through numerous equivalent but non-isomorphic computation graphs. We propose ten claims to guide large language models in discovering such graphs for faster computation, lower memory consumption, and higher numerical accuracy. Across six model families on one RTX A6000, the rewritten updates achieved a median $1.408\times$ speedup over compiled baselines in 83 timed comparisons. Two further workloads fit only after rewriting. We plan to release the implementations at https://huggingface.co/UniversalAlgorithmic/ENIGMA

## 5. A simple neighborhood baseline is hard to beat: leakage-safe, patient-held-out evaluation of masked-gene prediction in spatial transcriptomics

- Authors: Sadia Ruhama
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: q-bio.GN
- Relevance: 3.277402449403507
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37767v1
- PDF: https://arxiv.org/pdf/2612.37767v1
- Local PDF: pdf/2026-12-25_05_A simple neighborhood baseline is hard to beat_ leakage-safe, patient-held-out evaluation of masked-gene prediction in s.pdf

Predicting unmeasured genes from measured ones is common in spatial transcriptomics, and neighbor-conditioned models are reported to benefit from spatial context. Such reports are hard to interpret when targets remain visible in neighboring spots, data are split by spot, and simple baselines are absent. We evaluated masked-gene prediction on Visium data from clear-cell renal cell carcinoma (two 12-case cohorts and an independent eight-donor study) and prostate cancer (44 patients), hiding targets in every spot, holding out whole patients, and pre-specifying decision rules. The largest shortcuts changed results by several times the true spatial effect: splitting by spot lowered error by 8-10%, and running our implementation of a prior multiview model under a within-sample protocol (with fewer trees) made it 14% more accurate, from worse than our baseline to 6-9% better. Without leakage, ridge regression on neighbor averages lowered root-mean-square error over a spot-only model by about 1.5% on average in kidney cancer, improving every held-out case, and by 1.1% in prostate cancer. In kidney cancer, it outperformed graph neural networks and three existing models. The gain required real neighbors; 124 of 166 testable genes improved significantly (FDR 10%) and none worsened significantly. The gain held across normalizations and after depth residualization, although a depth-covariate test was not significant in one cohort. Only ~15% of within-section variance was reproducible at half depth. Spatial imputation methods should be tested on held-out patients with targets hidden everywhere; for cohorts of this size, a simple linear model is a sufficient default.

## 6. Taming the Wild Evolution: Aligning Multi-Modal Temporal Knowledge Graphs

- Authors: Runhao Zhao, Weixin Zeng, Ziqian Wang, Wentao Zhang, Chong Chen, Jiuyang Tang, Yawen Li, Xiang Zhao, Zhenghua Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 3.1121055517796483
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39186v1
- PDF: https://arxiv.org/pdf/2612.39186v1
- Local PDF: pdf/2026-12-25_06_Taming the Wild Evolution_ Aligning Multi-Modal Temporal Knowledge Graphs.pdf

Multi-modal temporal knowledge graphs (MTKGs) store multi-modal knowledge that evolves over time. MTKGs from different sources are often incomplete, making entity alignment essential for integrating distributed knowledge. However, existing alignment methods assume that the attributes of an entity are static or observed at the same time, whereas in MTKGs the multi-modal information of an entity (e.g., images, text, audio, and video) is recorded at different times and differs between sources. We investigate multi-modal temporal knowledge graph alignment (MTKGA), which aims to discover equivalent entities by reasoning over time-indexed multi-modal evidence streams. The core challenge is temporal evidence evolution. Because observations emerge, change, or disappear at different times in different MTKGs, the evidence of two equivalent entities is often not directly comparable and not equally reliable, so it is unclear when entities should be compared and which evidence should be trusted. To address this, we propose EvoWildAlign, which reserves in-depth reasoning for the entities that need it. Through conditional projection space construction, it first projects time-indexed multi-modal evidence into a comparable evolution hypergraph. Then, through uncertainty-driven selective decision, it estimates the alignment entropy of each modality layer, invokes cross-modal reasoning with a large language model (LLM) only for uncertain entities, and refines the alignments with temporal-structural evidence. This strategy handles missing modalities and temporal asynchrony while sparing most entities from LLM calls. We construct two benchmarks spanning four modalities with temporally evolving evidence and compare EvoWildAlign with 37 baselines on three benchmarks. EvoWildAlign achieves the best Hits@1 on all benchmarks, with up to 33.3% relative improvement over the strongest baseline on MTKGA.

## 7. AdaGeoVLN: Selective Geometry Across Representation Depth and Navigation Time for Vision-Language Navigation

- Authors: Quan-Dung Pham, Anh Dao, Danh Vinh Le, Nguyen Viet Tri Pham, The-Anh Nguyen, Zhirui Dai, Yiyu Chen, Tuyen P. Le, Truong Nguyen, Quan Nguyen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-09-16
- DOI: Unavailable
- Categories: cs.RO, cs.AI, cs.CL, cs.CV
- Relevance: 3.1026741474753927
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2609.18789v1
- PDF: https://arxiv.org/pdf/2609.18789v1
- Local PDF: pdf/2026-12-25_07_AdaGeoVLN_ Selective Geometry Across Representation Depth and Navigation Time for Vision-Language Navigation.pdf

Vision-language navigation requires aligning language with visual observations while maintaining spatial understanding over time. Geometry foundation models (GFMs) expose intermediate representations throughout their hierarchy, but how navigation policies should use these features and retain historical geometric evidence remains unresolved. We introduce \method{}, a streaming VLN framework that addresses these questions across \textbf{representation depth} and \textbf{navigation time}. Hierarchical GFM--VLM fusion couples earlier, intermediate, and later GFM representations to successive policy stages instead of repeatedly injecting a terminal feature. Navigation-aware GFM memory retains historical VGGT global-attention KV states according to instruction relevance, geometric confidence, and transition novelty under a bounded per-layer budget. Retained states provide geometric context for subsequent observations before fusion with the policy. Across R2R-CE and RxR-CE, \method{} achieves strong performance using a single RGB stream without additional navigation-specific external data. Controlled ablations show that multi-depth coupling substantially outperforms repeated terminal-feature injection at matched fusion locations. Bounded navigation-aware retention preserves navigation performance while considerably reducing GFM-KV memory relative to larger-memory temporal retention. These findings support jointly examining the geometric representations exposed to the policy and the historical evidence retained for future inference. Code will be released upon acceptance at https://humanoid-research.github.io/adageovln/.

## 8. STODA: Structured Tiling via Orthogonal Design Adapters

- Authors: Harshavardhan Adepu, Vikas Singh
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.068205788964028
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37934v1
- PDF: https://arxiv.org/pdf/2612.37934v1
- Local PDF: pdf/2026-12-25_08_STODA_ Structured Tiling via Orthogonal Design Adapters.pdf

Modern foundation models increasingly rely on functional decomposition, representing complex mappings as mixtures of simpler primitives. Sparse Mixture-of-Experts (MoE) architectures provide an efficient realization of this principle, but often suffer from expert collapse. Existing load-balancing heuristics encourage statistical uniformity, yet do not enforce functional diversity by construction. We propose STODA: Structured Tiling via Orthogonal Design Adapters, a framework that partitions the global mapping space using algebraic structures derived from Orthogonal Designs. Each expert follows a lightweight view-core-unview architecture: a fixed Hurwitz-Radon (HR) view transform, a learnable core module, and an inverse mapping. The anti-commutativity and skew-symmetry of the HR family provide a tractable algebraic mechanism for expert diversification: at the generator level they yield orthogonal token views and non-degenerate mixing, while for linearized cores they identify collapse conditions and balanced cross-term structure under routed mixtures. To validate the framework under strict resource constraints, we study STODA in the Parameter-Efficient Fine-Tuning (PEFT) setting for diffusion models. Empirically, STODA matches or surpasses state-of-the-art methods while requiring dynamic computation and fewer active parameters.

## 9. Pseudonymized entity resolution with large language models

- Authors: Zhisheng Tang, Mayank Kejriwal
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.0615138993387325
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38044v1
- PDF: https://arxiv.org/pdf/2612.38044v1
- Local PDF: pdf/2026-12-25_09_Pseudonymized entity resolution with large language models.pdf

Entity resolution identifies the records in a dataset that refer to the same real-world entity. Large language models (LLMs) have shown great promise for this task, matching records accurately without labeled training data. The most accurate models, however, are available only as hosted services whereas many datasets, such as patient records, may not leave their organization. Local models alone are insufficient: in our experiments, they found at most about half of the true matches shown to them under a generic instruction. We propose Blueprint, a method that separates the design of a resolution from its execution. A hosted model designs the resolution by generating identity rules that state when two records denote the same entity, and blocking keys, which select the records to compare. A local model makes every matching decision, first over records, then over resolved entities (clusters of records). Unlike prior LLM-based methods, Blueprint sends the hosted model no real record. It uses a privacy filter to replace every identifying value with a synthetic value of the same form, and a validator to check every outgoing item, offering pseudonymization guarantees. On six benchmark datasets, including a new synthetic patient benchmark, using two local models, Blueprint is found to outperform the strongest of three prior LLM-based methods by 2 to 40 $F_1$ points. Where measured, rules generated from rewritten records and pairs lost at most about one point of recall against rules from real records. Blueprint thus makes hosted frontier models usable for data and applications that cannot leave their organization's boundaries.

## 10. Context-induced functional states configure flexible computation in large language models

- Authors: Ningyu Xu, Xuanjing Huang, Xipeng Qiu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.001735961369284
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38319v1
- PDF: https://arxiv.org/pdf/2612.38319v1
- Local PDF: pdf/2026-12-25_10_Context-induced functional states configure flexible computation in large language models.pdf

Flexible behavior requires neural systems to dynamically configure computation in response to changing contexts. Research on human cognition has identified representational properties critical for such flexibility, yet how abstract task information inferred from context becomes functionally organized to guide subsequent processing remains unclear. Large language models (LLMs) also exhibit context-dependent flexibility, raising questions about whether and how they achieve such functional organization, and what they might reveal about the computational principles underlying flexible cognition. Here, we identify a context-induced, functionally effective internal state in a pretrained LLM, enabling us to investigate its formation, organization, and computational roles. This state emerges at an intermediate stage of processing, and its organization becomes increasingly consistent across contexts as evidence about the task accumulates. Within this state, task-associated activity shared across queries and structured, task-conditioned query variation play partially dissociable yet complementary computational roles. Crucially, selective manipulation of the state can redirect predictions by reconfiguring the subsequent processing of the same query according to an alternative task. Together, these findings support a functional-state framework for flexible computation without parameter updates. Parallels with representational properties identified in human cognition suggest potentially shared organizational principles underlying flexible computation in biological and artificial neural systems.

## 11. Finding the Zeitgeist in Time Series Foundation Models

- Authors: Felix Divo, Paul Rabich, Maurice Kraus, Ruben Härle, Simon Kohaut, Patrick Ahrend, Devendra S. Dhami, Kristian Kersting
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.994268026610911
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39630v1
- PDF: https://arxiv.org/pdf/2612.39630v1
- Local PDF: pdf/2026-12-25_11_Finding the Zeitgeist in Time Series Foundation Models.pdf

Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable temporal patterns. Moving beyond only probing for hypothesized concepts, SAEs cast opaque model internals into disentangled, often monosemantic features. To structure their large latent space, we establish Zeitgeist, an unsupervised method for fully automated characterization of individual latent features. Zeitgeist enables creating a characterizing atlas of activating geometries, captions, frequency, locality, and positional affinity, describing the inner workings of TSFMs. We demonstrate Zeitgeist's generality across 9 TSFMs, spanning 3 architectural families, and provide new insights into their systematic differences in representation structure. Moreover, we show that Zeitgeist's internal representations are not only a tool for interpretability but can also be leveraged for targeted interventions on a TSFM's activations, providing a strong foundation for steering downstream applications.

## 12. Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces

- Authors: QingChang Ma, Hui Ma, Fei Xing, Yang Xu, Yang Jiao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9399727407900844
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38377v1
- PDF: https://arxiv.org/pdf/2612.38377v1
- Local PDF: pdf/2026-12-25_12_Trace Bilevel Skills_ Learning Reusable Agent Skills from Execution Traces.pdf

Large Language Model (LLM) agents are increasingly deployed in long-horizon tasks, yet static parametric knowledge limits their adaptability. Distilling reusable skills from execution traces is promising, but existing methods rely on local heuristics that poorly reflect downstream utility and decouple trace retention from skill updating without provenance control, accumulating noisy, redundant, or conflicting knowledge. To address this, we propose Trace-guided Bilevel Skill Learning (TBS), an optimization-driven framework whose upper level retains high-value, non-redundant traces guided by deployment feedback, while its lower level determines skill additions, deletions, and revisions under evidence-support and edit-compatibility constraints. Exploiting the piecewise-affine lower-level structure, we recast TBS as a response-constrained single-level problem and develop a cutting-plane algorithm with region verification, cut maintenance, and theoretical guarantees. Across diverse benchmarks and LLM backbones, TBS consistently improves task performance with broad cross-model applicability and superior optimization efficiency.

## 13. LongVLM++: Structure-Aware Hierarchical Compression for Long Video Understanding

- Authors: Yulu Zhou, Sihao Lin, Yifan Ge, Mingfei Han, Xiaojun Chang, Bohan Zhuang
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1109/tpami.2026.3766770
- Categories: Multimodal Machine Learning Applications, Advanced Neural Network Applications, Human Pose and Action Recognition
- Relevance: 2.928952569987846
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3766770
- PDF: Unavailable
- Local PDF: Not downloaded

Long-video understanding with multimodal large language models (MLLMs) is fundamentally limited by the rapid growth of visual tokens with video duration, leading to prohibitive computation and memory costs. While visual token compression is a promising remedy, existing methods are largely developed under plain Transformer assumptions and primarily target redundancy reduction. This perspective becomes insufficient for modern video-MLLMs, whose structure-sensitive backbones impose additional requirements on compressed visual tokens. In particular, effective compression should preserve architecture-relevant structure, including local structural plausibility, topological positional consistency, and visual-language interface consistency. We therefore propose LongVLM++, a structure-aware hierarchical compression framework that reformulates clip-wise visual compression as a coordinated process of token reduction, structural restoration, and cross-layer trace propagation. Concretely, it integrates Spatio-Temporal Locality (STL) to suppress implausible long-range aggregation, Token Position Reconstruction (TPR) to restore source-consistent token order after compression, and Trace-Guided Alignment (TGA) to maintain consistency at the visual-language interface during LLM prefilling. LongVLM++ adopts a streamlined single-stream design and is fully plug-and-play, requiring no additional parameter updates. Experiments on Qwen3-VL and Enhanced LLaVA-OneVision across representative long-video benchmarks show that LongVLM++ achieves a favorable accuracy-efficiency trade-off and remains robust under aggressive token budgets.

## 14. Drift-Proof RAG: Contrastive Hypothesis and Debate for Robust Rare Disease Diagnosis

- Authors: Qi Yang, Hao Wang, Maolin Liu, Ruibin Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-08
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.875710897769798
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39138v1
- PDF: https://arxiv.org/pdf/2612.39138v1
- Local PDF: pdf/2026-12-25_14_Drift-Proof RAG_ Contrastive Hypothesis and Debate for Robust Rare Disease Diagnosis.pdf

Retrieval-Augmented Generation (RAG) is increasingly used in medical Large Language Models, but its reliability degrades for rare disease diagnosis due to a phenomenon we characterize as Retrieval-Induced Reasoning Drift: standard retrievers, biased by the disproportionate representation of common diseases in medical corpora, tend to surface semantically relevant but diagnostically generic evidence, overshadowing the subtle cues needed for long-tail diagnosis. Building on the insight that causal structure can improve retrieval filtering, we instantiate this principle specifically for the differential-diagnosis setting, where the goal is not merely causal filtering but actively surfacing evidence that discriminates a rare condition from its common mimics. We propose Drift-Proof RAG,

## 15. Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

- Authors: Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, Alireza Habibzadeh, Alper Ozdemir, Saba Hashemi, Parastoo Azizeddin, Didem Zeynep Unal, Lucine L. Oganesian, Maryam M. Shanechi
- Source: arxiv
- Venue type: preprint
- Journal: ICLR 2027
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG, cs.AI, q-bio.NC
- Relevance: 2.8690573605581102
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39699v1
- PDF: https://arxiv.org/pdf/2612.39699v1
- Local PDF: pdf/2026-12-25_15_Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings.pdf

Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled data are limited. We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels. During pretraining, an information bottleneck enforces reconstruction through these summary tokens, explicitly encouraging them to capture temporal and population-level structure. For downstream decoding, we use the learned summary representations across a range of iEEG tasks. Our results show that explicitly training the summary representations during pretraining improves downstream transfer across tasks with different spatial requirements. Also, we show that these representations capture task-relevant information and selectively aggregate signals from channels and time patches that contribute to downstream decoding. Finally, across diverse iEEG datasets spanning a wide range of decoding tasks, our model outperforms prior iEEG foundation models.

## 16. When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing Evidence Gathering and Precedent Search

- Authors: Takumi Yamaguchi, Kazuki Takasan, Daisuke Hashimoto
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.IR, cs.AI
- Relevance: 2.863244006967922
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38552v1
- PDF: https://arxiv.org/pdf/2612.38552v1
- Local PDF: pdf/2026-12-25_16_When Does Symbolic Structure Help Retrieval from Meeting Archives_ Comparing Evidence Gathering and Precedent Search.pdf

Advances in large language models (LLMs) and retrieval-augmented generation (RAG) have made grounded question answering widely practical. In enterprise settings, a natural application is supporting decision-making over meeting archives. Such archives face two distinct retrieval needs: gathering broad evidence across meetings, and finding historical precedents from a current situation and task alone. Unstructured summaries blend context, actions, and outcomes into one vector, whereas open entity-relation graphs add extraction and LLM cost without fixed type boundaries. We study a Schema-Fixed, Content-Open neuro-symbolic episodic memory that structures episodes into utterance-grounded Situation ($S$), Task ($T$), Action ($A$), and Result ($R$) types, forming the STAR schema, and extracts STAR-typed concept tags separately from $S$ and $T$ at write time. Across two within-series dense-retrieval benchmarks on 55 International Computer Science Institute (ICSI) meetings totaling 1,145 episodes, structuring reveals a task- and budget-dependent trade-off. For broad evidence gathering, unstructured summaries achieved the highest criterion recall under dense retrieval at the largest retrieval budget we tested, whereas BM25 and hybrid search showed no such advantage. In an exploratory precedent-retrieval study, combining episode text with concept tags from STAR's $S$ and $T$ fields achieved the highest Recall@1 in our main comparison. STAR $S,T$ tags also substantially beat untyped summary tags, and swapping $S,T$ alignments reduced Recall@1. These results suggest typed schemas best serve queries targeting specific episode parts, while unstructured text remains a strong default for broad dense evidence gathering. Finally, we share an enterprise use case and preliminary expert evaluation on real organizational decision-support data.

## 17. Evolvable Out-Of-Distribution Detection

- Authors: Haiyun Yao, Tingting Yu, Rui Chen, Hang Zhang, Tao Luo, Changqing Zhang, Zongbo Han
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 2.843270149907673
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39268v1
- PDF: https://arxiv.org/pdf/2612.39268v1
- Local PDF: pdf/2026-12-25_17_Evolvable Out-Of-Distribution Detection.pdf

Out-of-distribution (OOD) detection is crucial for the reliable deployment of machine learning models. Traditional methods typically rely on fixed knowledge acquired during training, which limits their ability to generalize across diverse and unpredictable OOD scenarios encountered in real-world deployment. To address this limitation, we propose a novel framework that enables OOD detectors to continuously evolve and learn from test environments after deployment. Our approach represents OOD knowledge through textual descriptions and leverages large language models (LLMs) to dynamically optimize these descriptions during testing. We introduce a semantic-induced optimization algorithm that combines cosine similarity scores with OOD descriptions to prompt LLMs to generate refined descriptions through in-context learning. This effectively optimizes the OOD description set while maintaining interpretability and mitigating the risk of catastrophic forgetting. Extensive experiments demonstrate that our framework achieves competitive performance across multiple large-scale benchmarks.

## 18. Self-Distillation for Multi-Objective Alignment

- Authors: Yisheng Zhong, Sijia Liu, Zhuangdi Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.827228682219387
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38087v1
- PDF: https://arxiv.org/pdf/2612.38087v1
- Local PDF: pdf/2026-12-25_18_Self-Distillation for Multi-Objective Alignment.pdf

Foundation model (FM) alignment is inherently a multi-objective optimization problem that requires balancing competing goals, such as suppressing undesirable behaviors while complying with legitimate requests. Existing solutions typically optimize weighted combinations of objective-specific losses or reconcile conflicting gradients, but often require extensive hyperparameter tuning and may favor certain sub-objectives. We identify a central need for effective multi-objective alignment: characterizing an ideal posterior distribution of each alignment objective that provides richer supervision while reducing negative transfer. Motivated by FMs' few-shot learning ability to produce steerable predictive distributions, we propose a divide and conquer strategy that constructs objective-specific supervision from the target model itself. Specifically, the model is conditioned on goal-specific instructions, which generates self-supervised teacher distribution that better characterizes the target distribution yet mitigates the distributional divergence across alignment goals. We evaluate our method in two settings where goal conflicts are especially pronounced: unlearning and safety alignment. Comprehensive evaluations show that our method achieves the strongest overall balance among competing objectives without sacrificing performance on individual learning objectives.

## 19. Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention

- Authors: Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, Ashish Reddy Tummuri
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.IT, cs.LG
- Relevance: 2.8104466350188515
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39658v1
- PDF: https://arxiv.org/pdf/2612.39658v1
- Local PDF: pdf/2026-12-25_19_Seeing Behind the Frames_ Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attent.pdf

A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features with poses when views are few, but its errors stay large, because a pose does not say how far away things are. This motivates our main model, which distils depth from a frozen LiDAR autoencoder, turns each patch into an uncertain 3D point, and lets patches of different views attend to each other when they may be the same place. We train it with questions that can be inferred from the given frames, and a teacher that sees the answers. On held-out ARKitScenes rooms, this training pipeline lifts the VGGT, CUT3R and Point3R architectures from 0.17-0.23 to 0.56 F1 on unseen surface, in every room. Inside the pipeline, our attention recovers more hidden surface than the VGGT and CUT3R mixers, at a cost linear in k.

## 20. See the Text: From Text Tokenization to Input-Side Visual Reading

- Authors: Ling Xi Xing, Rui Yan, A F Wang, Zechao Li, Jinhui Tang
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1109/tpami.2026.3766086
- Categories: Multimodal Machine Learning Applications, Natural Language Processing Techniques, Topic Modeling
- Relevance: 2.803145954075048
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3766086
- PDF: https://arxiv.org/pdf/2510.18840
- Local PDF: pdf/2026-12-25_20_See the Text_ From Text Tokenization to Input-Side Visual Reading.pdf

People see text. Humans read by recognizing words as visual objects, including their shapes, layouts, and patterns, before connecting them to meaning, which enables us to handle typos, distorted fonts, and various scripts effectively. Modern large language models (LLMs), however, predominantly rely on subword tokenization, fragmenting text into pieces from a fixed vocabulary. While effective for high-resource languages, this approach over-segments low-resource languages, yielding long, linguistically meaningless sequences and inflating computation. In this work, we investigate whether the native visual pathway of a pretrained multimodal large language model (MLLM) can serve as an alternative to input-side text tokenization. Our method, SEETOK, renders text as images (visual-text) and processes them through the vision encoder and projector, allowing textual inputs to be represented visually while retaining the LLM and its text generation pathway. Across different language task categories, SEETOK substantially improves visual-text instruction following and achieves a balance between performance and computation, requiring 4.43× fewer input tokens in English and reducing FLOPs by 70.5% under a 64-token generation setting, with additional gains in multilingual X-to-English translation, reduced sensitivity to surface perturbations, and higher orthographic structural fidelity. Together, these results suggest that the native visual pathway of pretrained MLLMs offers a promising alternative to conventional input-side text tokenization.

## 21. Diffusion-Based Data Augmentation for Grapevine Disease Classification via Three-Level Token Conditioning

- Authors: Ruben Pascual, Inés Hernández, Salvador Gutiérrez, Javier Tardaguila, Pedro Melo-Pinto, Daniel Paternain, Mikel Galar
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.784271368255235
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38970v1
- PDF: https://arxiv.org/pdf/2612.38970v1
- Local PDF: pdf/2026-12-25_21_Diffusion-Based Data Augmentation for Grapevine Disease Classification via Three-Level Token Conditioning.pdf

Limited access to annotated field images constrains deep learning for plant disease classification. Diffusion models offer a promising approach to expanding training datasets, but pretrained models may struggle to reproduce specialized disease symptoms without domain-specific adaptation. In this work, we propose DB3T, a three-level multi-token fine-tuning strategy for diffusion-based data augmentation in grapevine disease classification. The strategy assigns separate conditioning tokens to shared grapevine leaf characteristics, health conditions, and instance-specific morphology. This design learns all target classes within a single diffusion model and supports class-conditioned generation with diverse leaf appearances. We evaluate DB3T against single-token and two-level diffusion fine-tuning strategies, classical augmentation methods, GAN-based generation, and the diffusion-based dataset generation method DataDream, using convolutional and transformer-based classifiers at three input resolutions. Experiments cover healthy leaves and leaves affected by downy mildew or spider mite, with evaluation restricted to held-out leaf crops extracted from field-acquired canopy images. Training exclusively on synthetic images yields lower balanced accuracy than training on real images, whereas adding DB3T-generated samples to the real training set at a 1:1 ratio improves balanced accuracy with both classifiers (by 0.020 to 0.034 with ResNet-18 and by 0.009 to 0.011 with ViT-Tiny) and at all evaluated resolutions, outperforming all other evaluated augmentation methods. These results support the jointly trained three-level conditioning as an effective approach to generating complementary training data for grapevine disease classification.

## 22. Hidden Human-Like Nature of Machine-Generated Texts: Theory and Detection Enhancement

- Authors: Chenwang Wu, Yiu-ming Cheung, Bo Han, Defu Lian
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1109/tpami.2026.3766972
- Categories: Authorship Attribution and Profiling, Spam and Phishing Detection, Misinformation and Its Impacts
- Relevance: 2.7722299114466282
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3766972
- PDF: Unavailable
- Local PDF: Not downloaded

Machine-generated texts (MGTs) produced by large language models (LLMs) are increasingly prevalent across various applications, while their potential misuse in fake news propagation and phishing has raised serious concerns, highlighting the need for MGT detection. Existing paragraph-level detection methods commonly treat MGTs as entirely machine-like, overlooking the hidden human-like nature of machine-generated texts: even fully machine-generated texts may contain spans that are highly consistent with human writing. To this end, we first reveal the existence of such hidden human-like spans, and then theoretically analyze their impact on detection. Our analysis shows that these spans increase the sentence complexity for detection, thereby making MGT detection intrinsically harder. Based on this finding, we propose a model-agnostic stacked enhancement framework that improves existing detectors by reducing the influence of hidden human-like spans. Specifically, we model span-level retention decisions as a latent-variable problem and instantiate the optimization with a hard-EM-inspired procedure, where the detector iteratively filters confidently human-like subsequences and refines itself on the remaining text. Extensive experiments across various LLMs and practical scenarios demonstrate that the proposed framework consistently enhances existing detectors. Notably, the framework can also work in a training-free manner, offering flexibility and scalability for practical deployment.

## 23. PASTree: Pairwise-Scored Tree-Based Speculative Decoding for Block-Parallel Drafters

- Authors: Soohyun Cha, Joonseok Oh, Jungwon Lee, Eunji Jeong, Jijoong Moon
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7711677903418312
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38485v1
- PDF: https://arxiv.org/pdf/2612.38485v1
- Local PDF: pdf/2026-12-25_23_PASTree_ Pairwise-Scored Tree-Based Speculative Decoding for Block-Parallel Drafters.pdf

Block diffusion drafters have emerged as the state of the art for speculative decoding due to their low drafting overhead, but extending them to tree-structured candidates is non-trivial. Unlike autoregressive drafters, they predict a block of tokens in parallel rather than conditioning each token on the preceding one. Existing work thus builds trees using marginal probabilities, which we find suboptimal, since the ranking of candidates at each position remains the same regardless of the preceding token. We observe that recent block diffusion drafters include modules that score adjacent token pairs, and these scores can serve as a first-order approximate conditional probability that ranks candidates more accurately. Based on this observation, we propose PASTree, a training-free, pairwise-scored tree-based speculative decoding framework that scores tree nodes with this approximate probability. On the system side, we find that higher acceptance lengths do not directly translate into speedup in production serving frameworks due to non-negligible tree verification overhead. PASTree therefore also optimizes the two key verification operations, attention and gated delta net, by exploiting the tree topology. We implement PASTree in SGLang and evaluate it across various models, datasets, and hardware platforms. In our main evaluation, it achieves 1.17x and 1.14x average speedup over the state-of-the-art chain- and tree-based baselines, respectively, by both improving acceptance length and reducing verification overhead with tree-aware kernels.

## 24. SMASH: Structured Memory from Agent Session Hypergraphs

- Authors: Yi Lin, Guanye Li, Hanyuan Zhu, Kuai Fang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.765701977784775
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38062v1
- PDF: https://arxiv.org/pdf/2612.38062v1
- Local PDF: pdf/2026-12-25_24_SMASH_ Structured Memory from Agent Session Hypergraphs.pdf

Large language model (LLM) agents increasingly rely on past experience to guide present decisions, yet critical prior observations can be hard to retrieve and subsequent changes may invalidate earlier conditions. Agent interaction logs offer a natural structure for both challenges. We introduce SMASH (Structured Memory from Agent Session Hypergraphs), layering intra-session execution hyperedges and cross-session dependency links directly above unmodified session logs without external embeddings. Within sessions, SMASH traces invocation hyperedges backward across compaction checkpoints to recover decision-relevant observations while distinguishing prior observations from concurrently issued tool calls. Across sessions, SMASH separates read-time disclosure from task-scoped write authorization, withholding unsupported conclusions and blocking writes linked to invalidated procedures regardless of tool-call order -- a guarantee mechanized in Lean 4 under fixed dependencies and call attribution.
  We evaluate both mechanisms separately across benchmarks and jointly in controlled simulations, as existing benchmarks rarely combine context compaction during tool execution with cross-session state changes. On simulated compacted code-localization sessions (Repo-Compacted-SWE), execution-hyperedge traversal raises localization F1 by 12.56 percentage points over a checkpointed dataflow graph (47.39% vs. 34.83%). In dependency enforcement, closure withholding raises MEME v1.1 accuracy from 50.73% with row-level storage to 88.45%, task-scoped guarding cuts unsafe writes from 25/48 under call-scoped guarding to 0/48 in controlled replanning with gold dependencies (11-14/48 under frozen automated extraction), and the coupled system reaches 91.7% conformance (88/96) with zero unsafe writes on simulated Diary-Compacted-Guard.

## 25. VALID: Validation Aware Leaf Influence-weighted Data Mixing for Physical AI Fine-tuning

- Authors: Anjali Parashar, Apoorva Sharma, Heng Yang, Wenhao Ding, Zheng Lian, Chenyu Zhang, Boris Ivanovic, Chuchu Fan, Marco Pavone, Rachel Luo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.RO, cs.AI
- Relevance: 2.737660868506107
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38122v1
- PDF: https://arxiv.org/pdf/2612.38122v1
- Local PDF: pdf/2026-12-25_25_VALID_ Validation Aware Leaf Influence-weighted Data Mixing for Physical AI Fine-tuning.pdf

Physical AI foundation models need to be fine-tuned for deployment scenarios that may be underrepresented in training data. This can be done by data mixing, which adjusts sampling rates to improve validation performance. Existing methods reweight fixed sources, overlooking fine-grained operational diversity within each source. We propose VALID, Validation-Aware Leaf Influence-weighted Data mixing, which groups examples into scenario leaves based on operational scenario attributes such as road topology, traffic, lighting conditions, etc. These fine-grained units enable targeted mixing but create a sparse influence-estimation problem. VALID addresses this through a hierarchical Bayesian model that uses shared attributes to estimate influence of scenarios for deployment with fewer measurements, while a validation-anchored prior increases exposure to target-relevant leaves. Together, these components guide KL-regularized mirror descent to refine the training mixture under a limited influence-estimation budget. Across three fine-tuning tasks in robotic manipulation and autonomous driving, VALID improves validation performance by up to 46% over no mixing and generalizes across tasks.

## 26. DynAI: Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation

- Authors: Zhuoyuan Yang, Zengshi Wang, Wenbin Liao, Jun Han
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AR, cs.DC, cs.LG, cs.PF
- Relevance: 2.737505769995706
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38243v1
- PDF: https://arxiv.org/pdf/2612.38243v1
- Local PDF: pdf/2026-12-25_26_DynAI_ Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation.pdf

Frontier large language models (LLMs) rely on four coupled input- and state-dependent dynamic mechanisms: Mixture-of-Experts (MoE) routing, cross-request Prefix KV reuse, Dynamic Sparse Attention page selection, and Speculative Decoding (SpecDec) with uncertain draft acceptance. Existing system simulators either omit these behaviors via static uniform abstractions or model them as decoupled per-token histograms, causing severe inaccuracies in load balance, memory bandwidth, and tail latency that distort architectural decisions. Collecting hardware traces on datacenter GPU clusters is equally impractical: frontier models evolve rapidly, and hardware-bound traces cannot transfer to unbuilt hardware.
  We present DynAI, a two-stage extract-then-synthesize framework that decouples hardware-independent model behavior from hardware-specific timing backends for end-to-end 4D dynamic simulation. Guided by an empirical study revealing sharp sensitivity asymmetries across quantization, on- vs. off-policy sampling, and rejected draft tokens, DynAI-Extract acquires compact coupled calibration pools from models up to 671B parameters on consumer 24 GB GPUs via $O(N)$ fused sparse-attention kernels and layer-streaming execution. DynAI-Synth then calibrates a lightweight, conditionally coupled generative model that synthesizes million-token traces on CPUs at up to 318K tok/s, driving a stack-configurable multi-GPU HBM and High-Bandwidth Flash (HBF) simulator through DynAI-Bridge without re-running the LLM. Across four frontier MoE models up to 671B parameters, DynAI cuts multi-GPU Expert-Parallel P99 step-latency error on pure-HBM clusters from -44.2% (uniform) and -11.9% (decoupled histograms) to -2.3%, while preserving 100% hardware-configuration ranking fidelity in tiered HBM-HBF design space exploration (DSE).

## 27. Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation

- Authors: Kunyi Tang, Shupei Gong, Haojie Zhang, Jing Wang, Shuailong Mou, Jun Wu, Qiuguo Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.RO, cs.LG
- Relevance: 2.7337773841545623
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39328v1
- PDF: https://arxiv.org/pdf/2612.39328v1
- Local PDF: pdf/2026-12-25_27_Beyond Representation Collapse_ How Action Learning Reshapes JEPA Features for Robot Manipulation.pdf

Representation collapse is a central challenge in training joint-embedding predictive architectures (JEPAs). LeWorldModel (LeWM) uses sketched isotropic Gaussian regularization (SIGReg) to prevent collapse. Whether a closer Gaussian match yields more useful visual features for manipulation remains unclear. We study a compact LeWM variant pretrained on robot demonstrations. Across four adaptation settings, neither a closer Gaussian match nor higher effective rank consistently predicts better control. Retaining SIGReg during fine-tuning improves the match but lowers success in all three training runs. Paired trials on three tasks indicate that projector adaptation mainly affects contact, whereas full adaptation mainly improves completion after contact. To adapt the visual encoder end-to-end, we design a compact action head that combines consecutive observations with a separate task token and decodes action chunks through a conditional mixer. Training the 17M-parameter base policy end-to-end raises mean success on 40 LIBERO tasks from 54.77% with frozen features to 86.82%, compared with 83.08% for OFT-style regression (58M) and 81.13% for flow matching (83M). With history and gripper readers, the full policy achieves 91.54% under the main protocol and 95.25% in a separate full-data experiment. On three Piper tasks, it succeeds in 101 of 120 trials versus 83 for a PSG-JEPA baseline.

## 28. LevUCB: Data Selection with Sample-Level Semantic Exploration for Language Model Pretraining

- Authors: Zailin Ma, Quzhe Huang, Yujun Li, Yaodong Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.7313873409414806
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38774v1
- PDF: https://arxiv.org/pdf/2612.38774v1
- Local PDF: pdf/2026-12-25_28_LevUCB_ Data Selection with Sample-Level Semantic Exploration for Language Model Pretraining.pdf

Enhancing dataset diversity on top of quality-based data selection has long been a critical challenge in pre-training Large Language Models (LLMs). Existing joint data selection approaches either rely on clustering for coarse-grained diversity modeling, or achieve finer sample-level granularity at the cost of training an auxiliary learning algorithm to recompute sampling weights across the entire dataset. To address these issues, we propose LevUCB, a simple, learning-free, sample-level joint data selection method that incorporates quality with statistical leverage score in an Upper Confidence Bound (UCB) formulation to iteratively select top-scoring samples, simultaneously optimizing for subset quality and diversity. Under a 100B-token training budget with a 1.1B-parameter model, applying LevUCB built upon the DCLM-fastText quality score consistently outperforms existing joint selection and the pure-quality baselines across three distinct evaluation domains. Specifically, compared to DCLM-fastText, LevUCB improves accuracies on general language tasks by 0.62\% and reduces bits-per-byte ($\times 10^{-2}$) by 0.30 and 0.11 on code and math tasks, respectively. Furthermore, our algorithm yields a more scalable diversity-only selection paradigm, FastLev, which accelerates over the existing method Lev by $10.28\times$ while achieving stronger diversification performance. These findings establish LevUCB as an efficient, scalable, and principled solution for data selection in large-scale LLM pre-training.

## 29. Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics

- Authors: Andrius Tamošiūnas
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI, astro-ph.CO, astro-ph.IM, hep-th
- Relevance: 2.7100224441896206
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.38051v1
- PDF: https://arxiv.org/pdf/2612.38051v1
- Local PDF: pdf/2026-12-25_29_Are Multiple AI Agents Smarter than One_ Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics.pdf

Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduce MAS-Babel, an open-source library of common multi-agent architectures, and use it to compare MAS with single models on benchmarks of theoretical physics (quantum field theory, high-energy physics and cosmology) and competition-level mathematics. We generally find that MAS can outperform single models in many scenarios, but at a significant cost. We also identify an MAS architecture, the agreement cascade, which achieves performance comparable to the best tested single model at 33-61% of its cost. Finally, a meta-analysis is performed to determine when and how MAS make mistakes.

## 30. Rethinking Abstraction in AI

- Authors: Filip Ilievski, Zeynep G. Saribatur, Claus-Christian Carbon, Robert L. Goldstone, Pascal Hitzler
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-24
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 2.7095307413450804
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37879v1
- PDF: https://arxiv.org/pdf/2612.37879v1
- Local PDF: pdf/2026-12-25_30_Rethinking Abstraction in AI.pdf

As AI systems, especially foundation models, become societally impactful agents, understanding their abilities and shortcomings becomes increasingly important. Today's statistical AI often learns patterns that fail to generalize to novel contexts, prompting renewed interest in abstraction. We argue that abstraction remains a key challenge for AI meant to empower users reliably, and that progress requires critically examining what abstraction entails. Specifically, four aspects that current AI leaves implicit should become explicit objects of modeling and evaluation: the levels at which abstraction operates, the purpose that selects among them, the ambiguity that keeps alternative interpretations open, and the interaction through which abstractions are revised. We view abstraction as a process of representational reorganization in which levels are constructed and invoked in context. Its purposes range from generalization and problem solving to explanation, communication, and creative exploration, and each goal shapes what an abstraction must preserve. Ambiguity plays a productive role, signaling where an abstraction can be further reified or contextualized. Finally, abstraction is abductive: it proposes, tests, and revises hypotheses about what matters, and interaction with others supplies the surprises and challenges that drive this revision. These observations point to a vision for AI that abstracts, requiring taxonomies of abstraction levels, new evaluation approaches, and methods that abstract productively in human-AI collaboration.
