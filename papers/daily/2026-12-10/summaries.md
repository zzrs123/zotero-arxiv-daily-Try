# Paper Daily Reading - 2026-12-10

## 1. STEAM: spatial enrichment of genetically implicated genes identifies putative causal tissue structures for complex traits

- Authors: Linda Kvastad, Aaron Kollotzek, Rasool Saghaleyni, C.J. Chang, Tianze Cao, Tuuli Lappalainen
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-08
- DOI: https://doi.org/10.1186/s13059-026-04342-1
- Categories: Single-cell and spatial transcriptomics, Bioinformatics and Genomic Networks, Gene expression and cancer classification
- Relevance: 3.5842337699799742
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04342-1
- PDF: https://link.springer.com/content/pdf/10.1186/s13059-026-04342-1.pdf
- Local PDF: pdf/2026-12-10_01_STEAM_ spatial enrichment of genetically implicated genes identifies putative causal tissue structures for complex trait.pdf

Spatial transcriptomics enables mapping of disease-associated molecular processes within tissues. We develop STEAM (Spatial Trait Enrichment Analysis with perMutation testing), a permutation-based framework integrating genetically implicated disease genes with spatial transcriptomic data. Across 31 human and mouse datasets spanning eight organs and 32 diseases, STEAM identifies trait-enriched structures and spatially coexpressed disease-gene subsets, recovers known biology, and reveals novel disease-associated niches. Integration with single-cell datasets demonstrates complementary insights into disease-relevant tissue organization. STEAM also enables the spatial prioritization of drug targets for repurposing. The STEAM R package provides a robust, generalizable framework for mapping trait-relevant tissue structures and cell types.

## 2. GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding

- Authors: Jie Wang, Honghua Huang, Xi Ge, Jianhui Su, Wen Liu, Shiguo Lian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.3990746620462082
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14382v1
- PDF: https://arxiv.org/pdf/2612.14382v1
- Local PDF: pdf/2026-12-10_02_GMM-RAG_A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding.pdf

Retrieval-Augmented Generation (RAG) has emerged as a powerful paradigm for enhancing the factual accuracy and interpretability of Large Language Models (LLMs). However, existing RAG frameworks predominantly focus on unimodal (text-only) retrieval, failing to fully exploit the implicit and relational features of multimodal data. To address this limitation, we propose GM-RAG, a novel Cross-Modal Retrieval-Augmented Generation Framework with Knowledge Graph Enhancement and Unified Multimodal Embedding. Within this framework, a novel Unified Multimodal Embedding module is introduced, which leverages state-of-the-art open-source multimodal embedding models to seamlessly map diverse modalities - including text, images, and videos - into a shared, high-dimensional semantic space. This unified representation effectively bridges the cross-modal semantic gap, enabling direct and precise similarity calculations between heterogeneous data types. Furthermore, we incorporate a graph enhancement mechanism to enrich the retrieved contexts with structured relational information, thereby significantly improving the model's reasoning capabilities. Extensive experiments demonstrate that our framework achieves superior performance compared to existing methods. The studies confirm the effectiveness of both the unified embedding strategy and the graph-enhanced retrieval. This work provides a robust and efficient MultiModal-RAG solution for next-generation multimodal AI systems.

## 3. Locating and Editing Factual Associations in Graph Transformers

- Authors: Bingqing Liu, Wei Liu, Yuhua Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.3891157489024284
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14774v1
- PDF: https://arxiv.org/pdf/2612.14774v1
- Local PDF: pdf/2026-12-10_03_Locating and Editing Factual Associations in Graph Transformers.pdf

Graph Transformers have achieved state-of-the-art performance in complex graph learning, yet the factual knowledge encoded within their parameters remains static post-training. Updating this knowledge to correct errors or incorporate new data is essential, but conventional solution--full retraining and naive fine-tuning--are either computationally prohibitive or prone to severe catastrophic forgetting. Although knowledge editing has enabled surgical, low-cost updates in large language models, its adaptation to graph-structured data remains unexplored due to the non-Euclidean topology and complex relational dependencies inherent to graphs. In this work, we bridge this gap by introducing the first knowledge editing framework tailored for Graph Transformers. We begin with a causal mediation analysis that identifies the specific modules and layers causally responsible for retrieving factual associations. Guided by these mechanistic insights, we restrict parameter updates to localized components and formulate a targeted editing objective based on key-value remapping, which simultaneously injects new knowledge and preserves unrelated facts. We evaluate our method on eight benchmark datasets spanning three graph learning tasks: graph classification, node classification, and link prediction. The experiments systematically cover three practical scenarios: single-fact editing, multi-fact batch editing, and multi-fact sequential editing. Across all settings, our approach consistently and significantly outperforms existing adaptation strategies for knowledge updates, achieving high editing accuracy while incurring substantially lower forgetting rates on pre-trained knowledge. Code is available at https://github.com/lbq8942/GraphKE.

## 4. Latent Geometry Compression for Spatially Intelligent Multimodal LLMs

- Authors: Davide Caffagni, Adrian Bulat, Alberto Baldrati, Ioannis Maniadis Metaxas, Lorenzo Baraldi, Marcella Cornia, Georgios Tzimiropoulos
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.CL, cs.MM
- Relevance: 3.3064368048940826
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15037v1
- PDF: https://arxiv.org/pdf/2612.15037v1
- Local PDF: pdf/2026-12-10_04_Latent Geometry Compression for Spatially Intelligent Multimodal LLMs.pdf

Spatial intelligence remains a key weakness of Multimodal Large Language Models (MLLMs). Current solutions either couple the MLLM with a heavy 3D foundation model at inference, or supervise its visual tokens with frame-level geometric signals, such as camera poses or latent features. However, spatial questions typically require a holistic understanding of the scene that local supervision does not enforce. We introduce GeoZip, a framework that compresses the latent geometry of a 3D foundation model into a compact set of tokens that summarize the scene. These geometry tokens are read by a lightweight predictor trained to reconstruct cross-view features that a frozen 3D teacher extracts from all frames. Since both the teacher and the predictor are discarded after training, GeoZip needs neither 3D annotations nor a 3D encoder at inference. Applied to different MLLMs, GeoZip yields a family of state-of-the-art spatial understanding models: measured on the challenging VSI-Bench, GeoZip at the 2B parameter scale already outperforms all competing methods at comparable size and backbone, and surpasses or competes against models up to $4\times$ larger requiring heavy 3D encoders at inference time.

## 5. Decomposition-Adaptive 2-FWL: Efficient Graph Representation Learning via Cut Vertices and Separation Pairs

- Authors: Rongqin Chen, Lei Lu, Xuanyi Pan, Fan Mo, Yan Li, Pak Lon Ip, Dan Wu, Leong Hou U
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG, cs.DS
- Relevance: 3.161949566802943
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15180v1
- PDF: https://arxiv.org/pdf/2612.15180v1
- Local PDF: pdf/2026-12-10_05_Decomposition-Adaptive 2-FWL_ Efficient Graph Representation Learning via Cut Vertices and Separation Pairs.pdf

Higher-order graph neural networks based on 2-dimensional Folklore Weisfeiler--Leman refinement (2-FWL) match 3-WL in graph-distinguishing power and exceed standard message-passing networks, but evaluate $Θ(n^3)$ pair--pivot interactions per round. Prior block--cut sparsification (Co-Sparsify) exploits one-vertex cut vertices yet leaves every biconnected block dense. We introduce \textbf{Decomposition-Adaptive 2-FWL} (\textbf{DA-2-FWL}), a canonical sparsification that extends structural boundaries to two-vertex separation pairs via the SPQR decomposition. It retains complete pair--pivot domains inside each cycle-like or triconnected piece, communicates across pieces through ordinary pair states indexed by shared separator vertices, and uses original edges for global connectivity. With $n$ vertices, $m$ edges, and largest piece $s_{\max}$, one round uses $O(\min\{n^2,s_{\max}(n+m)+m+n\})$ pairs and $O(\min\{n^3,s_{\max}^{2}(n+m)+m+n\})$ triples (cubic on long cycles or large triconnected pieces). We prove isomorphism invariance, within-piece completeness, global reachability, expressivity strictly beyond 1-WL, and Dense-2-FWL equivalence on $R$-free (including treewidth-$\leq 2$) graphs. Across evaluated benchmarks, stable DA-2-FWL matches Dense-2-FWL's binary decisions on smaller domains, and DA-PPGN cuts interactions, peak GPU memory, and dataset-dependent epoch time over CoSp-PPGN with comparable fidelity.

## 6. Decoupling Preconditioning from Prioritization: Covariance-Aligned Flow Matching for Representation Autoencoders

- Authors: Yifei Zhu, Mingyi Shi, Yangyang Cai, Miao Cheng, Taku Komura, Yoshifumi Kitamura
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 3.1518102047316363
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14441v1
- PDF: https://arxiv.org/pdf/2612.14441v1
- Local PDF: pdf/2026-12-10_06_Decoupling Preconditioning from Prioritization_ Covariance-Aligned Flow Matching for Representation Autoencoders.pdf

Representation autoencoders (RAEs) expose diffusion models to semantically rich but strongly anisotropic latents. We show that the linear shaping transforms applied to such latents act twice: they set the coordinate preconditioning the network trains under, and they set the metric that prioritizes its prediction errors. Every constant positive-definite metric preserves the population-optimal velocity field; finite models learn its metric-weighted projection, at rates set by learnability times metric weight. This yields a feature-priority criterion: weight the directions that are learnable, still wrong, and valuable after decoding. A coordinate-metric factorial on a DINOv2 RAE pipeline confirms the account--restoring only the metric inside ZCA coordinates recovers 93% of the whitening FID gap--and decoder-band probes locate decoded value almost entirely in the covariance head. These measurements motivate the latent covariance as a zero-parameter instance of the criterion--covariance-aligned flow matching (CovAlign)--which on ImageNet 256x256 with DiT-B reduces FID-50k from 42.53 to 20.22 without guidance and from 17.15 to 9.73 under per-model guidance tuning, and reaches the equal-MSE 400k quality within the first quarter of the budget.

## 7. MIRA: Multimodal Interleaved Reasoning with Adaptive Visual Tokens

- Authors: Kuei-Chun Wang, Hung-Kai Chung, Chang-Hsun Wu, Yu-Yang Sheng, Chi-Pin Huang, Yu-Chiang Frank Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.LG
- Relevance: 3.117977610012738
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15131v1
- PDF: https://arxiv.org/pdf/2612.15131v1
- Local PDF: pdf/2026-12-10_07_MIRA_ Multimodal Interleaved Reasoning with Adaptive Visual Tokens.pdf

Vision-Language Models (VLMs) have demonstrated remarkable semantic understanding. Yet, their reliance on discrete linguistic tokens fundamentally bottlenecks performance on vision-centric tasks that demand fine-grained perceptual understanding, such as spatial localization, depth estimation, and detailed visual recognition. Recent advances in latent reasoning attempt to mitigate this by operating in continuous spaces. However, current latent methods either lack meaningful visual representations or adopt fixed reasoning templates that generate a predetermined set of visual tokens regardless of the input task. To overcome these limitations, we propose MIRA (Multimodal Interleaved Reasoning with Adaptive Visual Tokens), a novel framework that augments the conventional text vocabulary with continuous visual latent tokens distilled from vision foundation models. Our generated sequences seamlessly alternate between text and visual tokens, forming an interpretable interleaved reasoning chain. We further introduce Interleaved Reasoning Policy Optimization (IRPO), which incentivizes the model to actively select task-relevant visual tokens while preserving perceptual fidelity. Extensive evaluations demonstrate that MIRA significantly improves spatial and functional reasoning capabilities across diverse vision-centric benchmarks.

## 8. LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation

- Authors: Yuanhe Guo, Yunkai Ji, Ninghao Lu, Liuyang Bai, Haoming Liu, Hongyi Wen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.AI, cs.CV, cs.IR
- Relevance: 3.063831940126473
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14821v1
- PDF: https://arxiv.org/pdf/2612.14821v1
- Local PDF: pdf/2026-12-10_08_LoRA Scope_ Semantic Change Probing for LoRA Search and Evaluation.pdf

The rapid growth of LoRA adapters for text-to-image diffusion models has made them difficult to understand, evaluate, and search beyond thumbnails and accompanying documentation. We introduce LoRA Scope, a framework that represents each LoRA by what it changes: the CLIP-space difference between matched base and LoRA-adapted generations. It connects three complementary components via diagnostic prompts and generated images. LoUPE (LoRA Understanding through Prompt Exploration) constructs adapter-specific diagnostic prompts using LLM-guided exploration and VLM-guided refinement; the LoUPE Score measures the stability, precision, and strength of the induced changes and correlates with human judgments; and LoCAL (LoRA CLIP Aligner) aligns LoRA weight representations with CLIP embeddings of these prompts and LoRA-generated images through learned query adapters, enabling both text- and image-to-LoRA retrieval without query-time diffusion generation. On a large corpus of real-world LoRAs, LoRA Scope provides interpretable adapter characterization, human-aligned quality assessment, and scalable, metadata-free retrieval directly from LoRA weights.

## 9. ASAP-3R: Towards Training-Free Extreme Sparsity in Geometric Foundation Models

- Authors: Ryan Lu, Yuchen Zhang, Jianing Yang, Wenshan Wang, Joyce Chai, Sebastian Scherer
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.RO
- Relevance: 3.0593281787146207
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14391v1
- PDF: https://arxiv.org/pdf/2612.14391v1
- Local PDF: pdf/2026-12-10_09_ASAP-3R_ Towards Training-Free Extreme Sparsity in Geometric Foundation Models.pdf

Geometric foundation models predict cameras and dense geometry for hundreds of views, but the cost of their global attention grows quadratically with the number of views. In this work, we analyze global attention and find that attention patterns are query-specific for geometric foundation models: each query attends to its own few top keys, the keys with the highest attention weights for that query. Methods that choose keys by a fixed pattern, such as a grid, do not target each query's top keys. Our analysis reveals that the top keys are important, play different roles in each head, and are shared by similar queries. Guided by these findings, we propose ASAP-3R, a training-free method that clusters similar queries and lets each query attend to the top keys of its cluster. On Depth Anything 3 (DA3) and VGGT-$Ω$, ASAP-3R achieves state-of-the-art or competitive accuracy among prior training-free sparse methods when each query attends to 25%, 10% or 5% of the keys. At 5%, it gives up to a 7.0x speedup over dense attention at 512 views and 1.6x over the fastest prior training-free sparse method. Our findings on multi-view attention point to the potential of top-key selection for extreme sparsity and speedup.

## 10. Metric-Based Few-Shot Learning with Stochastic-Lyapunov Regularization

- Authors: Mohammed Ayalew Belay, Amirshayan Haghipour
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.9914818248740707
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15391v1
- PDF: https://arxiv.org/pdf/2612.15391v1
- Local PDF: pdf/2026-12-10_10_Metric-Based Few-Shot Learning with Stochastic-Lyapunov Regularization.pdf

Prototypical networks classify a query by its distance to class prototypes, the mean embeddings of a few support examples. Because the embedding is updated after every training episode, each prototype traces a trajectory through the embedding space, and we observe that these trajectories wander rather than settle: projected onto their principal components they form long, looping and jagged paths, so the class centers and the decision boundaries between them keep moving throughout training. We explain this behavior by modeling the prototype dynamics as a stochastic differential equation driven by the episodic gradient and by sampling noise, and we show that the episodic loss provides no restoring force along the directions in which prototypes drift. We then introduce two stability-inducing penalties on the prototype trajectory: a velocity term that damps the displacement between consecutive prototypes and a stochastic-Lyapunov term that pulls prototypes toward an exponential moving average of their own history. We show that the regularized recursion admits a Lyapunov function whose expectation is uniformly bounded, and we derive an identity showing that the regularizers attenuate the accumulated gradient impulse by an explicit factor, which shrinks drift linearly and diffusion quadratically in that factor. Trajectory statistics on four benchmarks, namely path length, temporal variance, inter-class spread and drift, confirm that the regularized prototypes are confined and smooth, and a sweep of the regularization weight exposes the trade-off between prototype stability and few-shot accuracy

## 11. Text-to-Image Diffusion Distillation with Conditional Attraction and Marginal Repulsion

- Authors: Lu Wang, Zhenyu Zhou, Can Wang, Chun Chen, Zeyu Zheng, Defang Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.978242524973323
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14481v1
- PDF: https://arxiv.org/pdf/2612.14481v1
- Local PDF: pdf/2026-12-10_11_Text-to-Image Diffusion Distillation with Conditional Attraction and Marginal Repulsion.pdf

Few-step text-to-image generation can be achieved by distilling a pretrained diffusion model with Distribution Matching Distillation (DMD), or by training a generator directly on data with drifting models. These methods impose distinct training requirements: DMD incurs substantial overhead from training an auxiliary diffusion model, whereas drifting models require large sets of generated samples for each condition to estimate the drifting field. Both limitations arise from estimating the evolving conditional generator distribution. To address this issue, we propose Conditional Attraction and Marginal Repulsion (CAMR), a framework that preserves conditional attraction while defining repulsion against the marginal reference. CAMR combines a teacher-derived field formed from the conditional-unconditional score difference with a sample-derived field that repels from the evolving generator marginal, approximated using a queue shared across conditions. This formulation removes the need for auxiliary score estimation and large sample sets for each condition. Experiments on three Stable Diffusion 3 backbones demonstrate that CAMR achieves superior generation quality while reducing training time by approximately 80% compared to DMD2. Project page: https://zju-pi.github.io/diff-distiller/camr/.

## 12. Conditional Walk-Jump Sampling: Predictor-Free Guidance for Antibody Design

- Authors: Taylor Joren, Sarah A. Robinson, Homa MohammadiPeyhani, Sai Pooja Mahajan, Edith Lee, Stephen Lillington, Qixin Bei, Saeed Saremi, Jae Hyeon Lee, Richard Bonneau, Isidro Hötzel, Vladimir Gligorijević, Simon Kelow, Nathan C. Frey
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.LG, q-bio.BM
- Relevance: 2.9199277944628452
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14017v1
- PDF: https://arxiv.org/pdf/2612.14017v1
- Local PDF: pdf/2026-12-10_12_Conditional Walk-Jump Sampling_ Predictor-Free Guidance for Antibody Design.pdf

Controllable generation in discrete sequence spaces remains a significant challenge, particularly when navigating sparse, high-dimensional manifolds without the computational overhead of external classifiers. While continuous diffusion models successfully employ predictor-free guidance to steer generation, adapting this steering mechanism to discrete, non-autoregressive frameworks presents distinct modeling challenges. We introduce Conditional Walk-Jump Sampling (cWJS), a method that adapts predictor-free guidance to the discrete domain by incorporating context into both the Langevin "walk" and the denoising "jump" of discrete Walk-Jump Sampling. cWJS uses a joint conditional and unconditional score function, allowing it to steer the sampling trajectory toward user-specified contexts -- defined by categorical or numerical properties -- without relying on external predictors. We validate this approach on antibody design, conditioning on V-gene context classes and joint contexts defined by V-gene assignment, J-gene assignment, and CDR3 length. We demonstrate that cWJS can be trained on 86 million sequences and evaluate controllability on selected contexts from repertoires containing thousands of distinct context classes. Empirically, we find that in local data regimes, increasing the guidance weight $w$ can improve sample diversity and fidelity to the target class, with increases in nearest-training-sequence distance in selected experiments. When conditioned on SARS-CoV-2 binding-enriched V-gene pairs, cWJS generates more candidates within five sequence edits of known binders than when conditioned on binding-depleted pairs, demonstrating steerable exploration of discrete sequence landscapes.

## 13. What and How: A Content-Style Dual-View Framework for Machine-Revised Text Detection

- Authors: Zhe Luo, Di Wu, Xuezheng Liu, Chunyu Guo, Guocong Quan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.9191755886419966
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14875v1
- PDF: https://arxiv.org/pdf/2612.14875v1
- Local PDF: pdf/2026-12-10_13_What and How_ A Content-Style Dual-View Framework for Machine-Revised Text Detection.pdf

The widespread adoption of large language models (LLM) has led to a proliferation of machine-revised text-such as polished, expanded, or rewritten text-across diverse domains, posing serious threats to information integrity and credibility. In response, a variety of detection methods have been developed to differentiate between human-written text (HWT) and machine-revised text (MRT). However, most existing methods predominantly rely on likelihood- or distribution-based statistical features to capture LLM fingerprints, resulting in detectors that are overly sensitive to surface vocabulary preferences and fluency patterns. Consequently, these models often degrade substantially under distribution shifts, particularly when transferred to new domains or tasks. To address this issue, we design a novel Content-Style Dual-view Framework (CSDF) that jointly leverages Content ("what is written") and Style ("how it is written"), enabling more accurate detection across diverse domains and tasks. The two views are naturally complementary: the content view extracts semantic features from the representation space, while the style view captures generation preferences from the distribution space. Specifically, (1) in the content view, we propose Hierarchical Content Modeling (HCM) and Content Preference Perception (CPP) to capture multi-granularity content features and characterize differences between HWT and MRT; (2) in the style view, we introduce Style Preference Learning (SPL) to capture style patterns from both HWT and MRT, which are then combined with content features to enable robust detection. We conduct experiments across four domains, eight model families, and four types of machine-operated texts. Using only 500 sample pairs and less than 10 minutes of training, CSDF achieves an average absolute improvement of 17.93 percentage points on texts modified by mainstream closed-source models.

## 14. Shared roots, national divides: Mapping the commercial data supply network for large language models

- Authors: Haolang Zhao, Yunbo Long, Alexandra Brintrup
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.AI, cs.CY
- Relevance: 2.9088615486056812
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15301v1
- PDF: https://arxiv.org/pdf/2612.15301v1
- Local PDF: pdf/2026-12-10_14_Shared roots, national divides_ Mapping the commercial data supply network for large language models.pdf

The structure of data supply chains for large language model (LLM) developers has not been analysed, limiting our understanding of critical dependencies in LLM supply chains. We reconstructed the commercial supply network from multiple public sources to assess risks from shared dependence and trace cross-border sourcing patterns. In our framework, research agents actively traced supply ties from both developers and suppliers, guided by an initial ontology of entities and relationships derived from a systematic scoping review of 341 works. We then applied ontology-based extraction, hierarchical attribution, entity resolution and independent source verification to the retrieved evidence, identifying 1,950 typed supply relationships among 1,386 nodes. These transactions yielded the first network-wide map of the main flows of data, annotation labour and models. Network analysis showed that leading developers, including OpenAI, Google and Anthropic, shared direct data and labour suppliers more extensively than expected given the number of trading partners on each side. Faulty inputs at a shared supplier could thus affect several LLMs, and contamination could spread downstream via model reuse. Community detection without geographic labels revealed clusters along national lines, the two largest centred on US and Chinese firms. Domestic labour and in-house or equity-linked sourcing were more common in mainland China, while US developers relied more on independent suppliers and overseas labour. Among the main communities, direct ties between US and Chinese firms were sparse. US firms mainly provided model access to Chinese buyers, while Chinese firms mainly supplied data or annotation to US buyers. The network not only offers a system-wide view of commercial data supply, its shared risks and geopolitical structure but also gives regulators a tool to set priorities and choose oversight methods.

## 15. Metamorphic and Reference-Free Evaluation of a Hybrid LLM Causal Discovery Pipeline on Alzheimer's Cohorts

- Authors: Vaishnavi Jadhav, Wenrui Hao, Lu Cheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: stat.ME, cs.AI, cs.LG
- Relevance: 2.8951359931710052
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14201v1
- PDF: https://arxiv.org/pdf/2612.14201v1
- Local PDF: pdf/2026-12-10_15_Metamorphic and Reference-Free Evaluation of a Hybrid LLM Causal Discovery Pipeline on Alzheimer's Cohorts.pdf

LLMs are increasingly used for causal discovery, alone or as agents. Since an LLM's answer is hard to verify, a hybrid pipeline grounds it in a statistical algorithm. The algorithm decides from the data what it can, and the LLM fills in the remaining directions from the literature without overruling the data. Standard metrics score only the final graph and offer no insight into whether the LLM helped. The LLM can contribute only if the data leaves pairs undecided and it answers on them. We count both without a reference graph. Whether its answers are right is tested with the swap test, a metamorphic test that swaps the order of the two variables, which can expose an incorrect answer but not confirm a correct one. We report each F1 with its floor, the F1 of the complete graph, and gains with bootstrap intervals. We use two real Alzheimer's cohorts. On ADNI, the data leaves no pair undecided, and the literature almost never commits when asked. On NACC, the literature commits and directed F1 increases from 0.133 to 0.400, but the interval includes zero, and the swap test shows that the directions matching the reference follow the listing order.

## 16. OmniSyntax: Code as a Unified Multimodal Representation for Agents

- Authors: Yuanhao Ban, Hengguang Zhou, Jiaqi Feng, Xiaohuan Pei, Justin Cui, Cho-Jui Hsieh
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8716523553516486
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15424v1
- PDF: https://arxiv.org/pdf/2612.15424v1
- Local PDF: pdf/2026-12-10_16_OmniSyntax_ Code as a Unified Multimodal Representation for Agents.pdf

Multimodal models typically require a dedicated encoder and alignment training for each new modality. We introduce OmniSyntax, a training-free framework that represents images, video, audio, 3D scans, and robot scenes as executable programs. A coding agent, the reconstructor, writes and revises each program to reconstruct its input, and we verify the reconstruction by running the program without access to the source. A reasoning agent, the solver, can then read programs from multiple modalities together to answer questions or control a robot. To evaluate how well agents can write and interpret code representing multimodal contexts, we propose OmniRead, which tests reconstructors and solvers across five multimodal tasks. We found that OmniSyntax enables perception without a modality encoder, allowing models to reason over modalities they were never trained on: GPT-6-Astra, which cannot accept audio input, achieves 62% accuracy on a video-audio question answering subtask, comparable to the performance of the native multimodal model Gemini 4 Argon at 64%. OmniSyntax also enhances cross-modal fusion: for GPT-6-Astra, it outperforms the original context by 3.0, 4.0 and 16.7 points on image-table, image-3D and image-robot-state fusion, respectively. Together, these results establish executable code as a unified, universal, inspectable medium for multimodal perception and fusion.

## 17. Rank Directions Matter: Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning

- Authors: Hao Yu, Quan Cheng, Lijun Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 2.8705818442345943
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15207v1
- PDF: https://arxiv.org/pdf/2612.15207v1
- Local PDF: pdf/2026-12-10_17_Rank Directions Matter_ Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning.pdf

Continual learning (CL) requires models to learn from sequential tasks while preserving knowledge acquired from earlier tasks. Low-rank adaptation (LoRA) adapts foundation models parameter-efficiently, yet sequentially updating a shared adapter can overwrite earlier knowledge, whereas accumulating task-specific components increases storage and may require component routing at inference. Within a shared adapter, LoRA's rank-one decomposition lets us select a fixed number of active directions from a persistent pool. Under this global budget, preserving important directions shrinks trainable capacity as module demands shift, while deactivating unselected directions removes the gradients needed to assess their relevance to subsequent tasks. We formulate continual LoRA as temporal role allocation and propose $\mathrm{R}^3$-LoRA, which Retains, Reallocates, and Reactivates directions. It retains historically important directions, scores active candidates using history and current-task sensitivity, and scores inactive candidates using module-conditioned evidence. Both groups then compete globally for the remaining slots across modules. $\mathrm{R}^3$-LoRA stores no past training examples and uses a single shared adapter without task-dependent routing at inference. Experiments on CLIP-based class-incremental learning and multimodal continual instruction tuning demonstrate improved continual performance, with reduced adaptation storage and efficient merged inference in the latter setting.

## 18. A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning

- Authors: Yixuan Wang, Yujie Tang, Guannan He
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.843408791378275
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15417v1
- PDF: https://arxiv.org/pdf/2612.15417v1
- Local PDF: pdf/2026-12-10_18_A Spatially Structured Field-to-LLM Interface for Scientific Numerical Reasoning.pdf

Numerical simulations represent physical quantities as spatial fields, whose analysis often requires retrieving values and comparing different locations or regions. Large language models (LLMs) offer a natural-language interface for such queries, but connecting their token-based computation to numerical fields requires preserving both scalar values and spatial relationships. We introduce a spatially structured interface that enables a frozen LLM to answer natural-language questions about single-variable, two-dimensional numerical fields. The interface partitions each field into rectangular blocks and represents each block with paired contextual and numerical features. A field encoder and spatial adapter capture spatial context, while a numerical encoder embeds the scalar values within each block. Through gated cross-attention, the LLM uses contextual features to locate relevant spatial evidence and combines contextual and numerical features to generate numerical values or coordinates. We train the interface with autoregressive answer generation and auxiliary numerical reconstruction, keeping the pretrained LLM fixed. We evaluate the interface through multiple-choice and generative question answering. It achieves 92.54% validation macro accuracy on multiple-choice questions and 76.31% test macro accuracy on generated numerical and coordinate answers.

## 19. CoPE: Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning

- Authors: Heming Lu, Chao Zhang, Hang Zou, Li Wang, Samson Lasaulce, Lingyan Zhang, Kehua Guo, Merouane Abdelkader Debbah
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8299994501471915
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14972v1
- PDF: https://arxiv.org/pdf/2612.14972v1
- Local PDF: pdf/2026-12-10_19_CoPE_ Correcting Propagated and Coupled Compression Errors for Post-Training LLM Pruning.pdf

Post-training pruning reduces the inference cost of large language models without retraining. Most existing methods prune each linear layer in isolation,overlooking errors propagated from previously pruned layers and errors introduced when projections involved in the same attention operation are pruned independently.We present CoPE, which formulates post-training pruning as a sequence of dependent sparse projections. Each projection is defined by a corrected target and two curvature matrices constructed from the model pruned so far, allowing propagated and coupled errors to be expressed within the same sparse reconstruction objective. For propagated errors, CoPE estimates the inherited output residual from paired dense and progressively pruned streams and uses it to shift the projection target before mask selection. For coupled errors, CoPE first prunes one projection. It then uses the pruned projection to set the target and curvature for pruning its partner against the dense output of the complete attention operation.Across OPT and LLaMA models, integrating CoPE into Wanda, SparseGPT, and OBR improves performance under both unstructured and semi-structured sparsity, reducing perplexity by up to 46% while retaining practical post-training efficiency. These results extend layer-wise pruning beyond isolated weight reconstruction by correcting errors across sequential pruning steps and interdependent attention operations.

## 20. Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection

- Authors: Md Mizanur Rahaman Nayan, Azad J Naeemi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG, cs.AR
- Relevance: 2.8262347552576923
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15449v1
- PDF: https://arxiv.org/pdf/2612.15449v1
- Local PDF: pdf/2026-12-10_20_Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection.pdf

Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model. In this work, we present an energy efficient, fast and scalable time-domain similarity search engine with three contributions. First, a reconfigurable chunk interconnect supports variable vector dimensions with multiple connection configurations, reducing transmission-gate count by 79.2% versus all-to-all connection for 16 CAM chunks with 4 max connection per row. Second, a top-1 selection circuit operates directly on time-domain distances, using triggered level-sensitive latches that require fewer transistors than edge-triggered latches and provide a tunable latching window. Third, a counter-controlled latching window enables fixed-radius search, retrieving all neighbors within a programmable time-distance of the top-1 candidate. Implemented in TSMC 28nm, we achieves 2.1 ns latency and 0.51 pJ/search, with 7.4x lower energy and 17.4x smaller area than Winner-Takes-All (WTA) tree baseline at matched accuracy of 92% on CIFAR-10.

## 21. cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents

- Authors: Shiwali Mohan, Nate Derbinsky
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.AI, cs.SC
- Relevance: 2.821924961789912
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15388v1
- PDF: https://arxiv.org/pdf/2612.15388v1
- Local PDF: pdf/2026-12-10_21_cognition_ Neurosymbolic Foundation for Trustworthy Autonomous Agents.pdf

Large language models (LLMs) have enabled agents to handle complex, real-world interaction, yet they remain unreliable on tasks that require multi-step reasoning under strict rules: accuracy degrades as complexity grows, outputs vary from run to run, and decisions cannot be audited. Neurosymbolic AI address these failures by pairing LLMs with explicit representations and symbolic reasoning, and have achieved strong results in domains from law to planning and optimization. We present \cog, an open Python framework that builds on these successes to provide an \emph{integrative} agent architecture, in which designers combine several modes of neurosymbolic reasoning within a single agent. LLMs and symbolic reasoning play complementary roles: LLMs interpret and generate natural language by translating it to and from typed domain objects, while symbolic components make decisions and reason deterministically. We demonstrate the generality of \cog with six agents spanning health-data de-identification, combinatorial problems, legal eligibility validation, policy-compliant incident triage, payments policy enforcement, and logistics price quoting. On de-identification, a \cog agent with a local 20B-parameter model outperformed an LLM-only agent using Claude Sonnet~5.5 in every run. On the combinatorial problems, \cog agents solved every instance within seconds on a CPU, whereas GPT-5.5's accuracy declined with complexity and its latency grew to minutes.

## 22. Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models

- Authors: Ankit Kumar Upadhyay, Fedor Zolotarev, Ekaterina Nepovinnykh, David Kimiti, Martha Fischer, Daniel Rubenstein, Charles V. Stewart
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.7886845538750893
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14262v1
- PDF: https://arxiv.org/pdf/2612.14262v1
- Local PDF: pdf/2026-12-10_22_Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models.pdf

Photographic re-identification (re-ID) supports wildlife censuses by matching individuals across images, but upstream classifiers must first determine which detections are usable. Viewpoint (VP) classification groups detections by the visible side so that only same-side annotations are compared. Census-annotation (CA) classification retains annotations whose identifying region is visible, sharp, and unoccluded enough for reliable matching. Conventional pipelines train a separate convolutional network for each task and species, requiring labelled data and GPU retraining. We instead use SAM 3 and a frozen DINOv3 vision transformer to embed each animal and fit only a lightweight CPU classifier. We compare full crops with background-masked crops. Across eight species, seven public datasets, and 13 task settings, our approach reaches within 0.03 of full-data macro F1 using 66-1,560 annotations; six of nine terrestrial settings require at most 286. At a shared performance target, when both approaches use the same masked or unmasked crops, it requires fewer annotations than fine-tuned CNNs in 10 of 13 settings, ties in two, and requires more in one. Its full-data F1 is higher in eight of nine terrestrial settings and remains within 0.03 of the CNN in all four aquatic settings. Under matched source-target preprocessing, masked pipelines score numerically higher in all three zero-shot tests, but the difference ranges from 0.007 F1 for same-species dataset transfer to 0.257 when both dataset and species change; cross-event and cross-county CA transfer scores 0.864 versus 0.835 macro F1. Frozen foundation features are thus a data-efficient alternative to end-to-end CNN fine-tuning, while the choice between masked and unmasked inputs should be made using validation data.

## 23. QUASAR: Query-Adaptive Sparse Attention with Recovery for Video Generation

- Authors: Jingru Li, Gaojun Li, Zhi Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.7696386758161484
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14231v1
- PDF: https://arxiv.org/pdf/2612.14231v1
- Local PDF: pdf/2026-12-10_23_QUASAR_ Query-Adaptive Sparse Attention with Recovery for Video Generation.pdf

Long spatiotemporal attention in video Diffusion Transformers becomes an inference bottleneck as sequences grow. Existing sparse attention methods can be tightly coupled to sparse-operator implementations, while accuracy compensation may be insufficient or overly complex, limiting the speed-accuracy trade-off of sparse attention. We propose QUASAR, which uses a block-relevance score to select KV blocks for exact computation and restores the contributions of the remaining blocks. Selection has two variants: Full-Domain scores all legal KV blocks, while Candidate-Constrained applies the same score within a candidate set provided by an external sparse-attention method. Recovery estimates the contributions of unselected blocks within the selection domain by default from block summaries of their key/value statistics and combines them with exact attention under the same normalization, with Recovery states at different query granularities. We prove a candidate coverage theorem, an exact selected-set change bound, and a hierarchical recovery bound that separates value dispersion, mass mismatch, and branch normalization. In Wan2.1, QUASAR with per-query Recovery at 85% sparsity achieves VBench AVG5 of 0.8301 (Dense: 0.8347) with 1.54x end-to-end speedup. At 720p, QUASAR reaches up to 2.41x end-to-end speedup with more than 93% sparsity while retaining AVG5 0.8215, within 0.0053 of dense attention. Results across sparse-attention backends, video models, KV-block geometries, and hardware demonstrate portability of QUASAR.

## 24. See Together, Understand Better, Drive Smarter: A Vision-Language Reasoning and Planning Benchmark for Cooperative Autonomous Driving

- Authors: Ying Yuan, Wenze Zhang, Chunmian Lin, Lei Yang, Chuang Zhang, Kan Guo, Zhanwen Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.AI, cs.RO
- Relevance: 2.763718998374059
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14725v1
- PDF: https://arxiv.org/pdf/2612.14725v1
- Local PDF: pdf/2026-12-10_24_See Together, Understand Better, Drive Smarter_ A Vision-Language Reasoning and Planning Benchmark for Cooperative Auton.pdf

Multimodal Large Language Models (MLLMs) have opened a new frontier for individual-vehicle intelligence, yet their potential in vehicle-infrastructure cooperation remains conspicuously untapped. At the core of this gap lies the absence of a rigorous benchmark tailored for the coupled demand of cross-view understanding and trajectory generation. To this end, we introduce CoVL-Bench, the first vision-language reasoning and planning benchmark for cooperative driving. Specifically, a human-in-the-loop pipeline is developed for heterogeneous-view alignment, enrichment, annotation and verification, resulting in CoVL-QA dataset with more than 10K viewpoint-specific scene description and 164K Q&A pairs. On the top of it, we propose CoVL-Drive, an open-ended scene comprehension and end-to-end motion planning framework that incorporates cross-view grounding (CVG) for spatially-valid correspondence with adaptive interaction modeling (AIM) for jointly spatial-temporal association across multimodal tokens. Empirical studies demonstrate that CoVL-Drive achieves the state-of-the-art reasoning and planning performance against all counterparts, with particularly substantial relative reductions in average L2 error and collision rate by 35.8% and 95.0%, respectively.

## 25. LigerMoE: Efficient Expert Parallelism via Warp-Specialized Communication-Compute Fusion

- Authors: Jari Kolehmainen, Chun-Mao Lai, Vaibhav Jindal, Autinn Au-Yeung, Chen Zhu, Arup De, Yiming Yue
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-08-06
- DOI: Unavailable
- Categories: cs.DC, cs.AR, cs.LG
- Relevance: 2.749741152034668
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13720v1
- PDF: https://arxiv.org/pdf/2612.13720v1
- Local PDF: pdf/2026-12-10_25_LigerMoE_ Efficient Expert Parallelism via Warp-Specialized Communication-Compute Fusion.pdf

State-of-the-art large language models rely on Mixture-of-Experts (MoE) layers to scale model capacity while maintaining computational efficiency. At scale, MoE models rely on expert parallelism, whose efficiency is limited by many small expert matrix multiplications and expensive all-to-all communication. To address these bottlenecks, we present persistent, fused MoE kernels for both the forward and backward passes that leverage warp specialization to overlap communication with computation. The kernels use remote direct memory access (RDMA) to access data on remote GPUs without bidirectional sender-receiver coordination, while preallocated symmetric buffers support CUDA Graph execution without requiring a predefined per-expert token capacity. On the Qwen3-30B-A3B MoE model, our forward kernel achieves 35% and 129% higher throughput than the strongest available baselines on 8xH200 and 8xB200 GPUs, respectively. For the backward pass, our method improves throughput by 4% and 58% on the same systems. In end-to-end BF16 training on 8xH100 GPUs, our implementation reduces training step time by 57% while retaining higher-precision intermediate computations than Megatron's default MoE implementation.

## 26. UNTRACE: Visual Analytics of Uncertainty Dynamics in LLM Reasoning Traces

- Authors: Bahar İlgen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.HC, cs.AI, cs.CL
- Relevance: 2.7439756271191125
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14917v1
- PDF: https://arxiv.org/pdf/2612.14917v1
- Local PDF: pdf/2026-12-10_26_UNTRACE_ Visual Analytics of Uncertainty Dynamics in LLM Reasoning Traces.pdf

Large language models (LLMs) increasingly support decision-making in domains where transparency and reliability are critical. Existing approaches primarily characterise uncertainty at the output level or within individual traces, offering limited insight into how uncertainty evolves within and across multiple reasoning chains. This paper presents UNTRACE, a visual analytics framework for investigating uncertainty dynamics in generated reasoning traces. For each question, UNTRACE samples multiple reasoning chains, segments them into steps, and aligns semantically related steps across chains, combining token entropy and cross-chain semantic divergence to characterise step-level predictive uncertainty and semantic variability. It introduces a conceptual model of seven dynamics (emergence, accumulation, amplification, divergence, propagation, collapse, and resolution) and operationalises them as detectable patterns. Coordinated overview, trajectory, and flow views enable analysts to identify questions with unusual uncertainty dynamics, locate divergence, and relate elevated uncertainty to final-answer agreement and correctness. We evaluate UNTRACE through quantitative analysis of 500 biomedical questions across three open-weight reasoning models from two model families, including tests of pre-specified hypotheses and complementary case studies. In two of the three models, incorrect consensus was associated with a higher proportion of elevated-uncertainty positions along aligned reasoning trajectories than correct consensus. UNTRACE enables analysts to investigate uncertainty dynamics that may remain obscured by output-level assessments, even when reasoning chains agree on a final answer.

## 27. VEC-TTA: Visual-Evidence-Calibrated Test-Time Adaptation for Compact Multimodal Language Models

- Authors: Chen He, Ping Hu, Lei Wang, Yuhao Wu, Fumin Shen, Heng Tao Shen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.7382979301330765
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.14657v1
- PDF: https://arxiv.org/pdf/2612.14657v1
- Local PDF: pdf/2026-12-10_27_VEC-TTA_ Visual-Evidence-Calibrated Test-Time Adaptation for Compact Multimodal Language Models.pdf

Test-time computation provides an opportunity to improve multimodal large language models (MLLMs) beyond their pretrained capabilities. However, reinforcing model predictions does not ensure that the resulting answers are driven by query-relevant visual evidence. Models can favor answers elicited without visual evidence even when the original image is present, and retain original answers after critical visual evidence is altered. To address these limitations, we propose Visual Evidence Calibrated Test-Time Adaptation (VEC-TTA), an instance-specific adaptation framework for compact MLLMs that performs temporary low-rank updates while keeping the backbone frozen. Specifically, VEC-TTA comprises three complementary modules: (1) Query-Conditioned Evidence Elicitation (QEE), which constructs pseudo-supervision from the current image--query instance; (2) Invariant Evidence Consolidation (IEC), which supplements answer fitting with visual consistency, jointly fitting pseudo-targets and aligning predictions across online content-preserving views; and (3) Counterfactual Evidence Calibration (CEC),which constrains persistent answer support by encouraging stronger support for the same pseudo-target when visual content is present than when it is removed. Experiments on two compact MLLMs across multiple benchmarks show consistent improvements over representative test-time methods.

## 28. Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups

- Authors: Di Zhu, Zihan Chen, Lei Nico Zheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.LG, cs.MA
- Relevance: 2.733293428668513
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15369v1
- PDF: https://arxiv.org/pdf/2612.15369v1
- Local PDF: pdf/2026-12-10_28_Learning to Share, Not to Reason_ What Recursive Collective Intelligence Teaches LLM Agent Groups.pdf

Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent with every fact available is right 0.84 to 0.89 of the time in every generation, and one curve per lineage reproduces the accuracy of all eight trained models within 0.03. With that curve fixed, accuracy under RCI is bounded by 0.86 to 0.87, below the 0.92 of one agent given every fact. (3) One generation of RCI is worth two extra copies of every fact, and a model of transmission and integration predicts accuracy at each level of redundancy: training makes facts arrive, and an arrived fact is used about four times in five. (4) Recursion needs the group's latest output: continuing on the untrained model's output loses sharing and costs 0.10 to 0.14 in accuracy at the third generation. On hidden-profile tasks, RCI removes a communication failure and leaves the reasoning of the members where it was: the recursion compounds the behaviour that its check rewards, and the base model's reasoning caps accuracy.

## 29. A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models

- Authors: Bingxi Liu, Hao Chen, Xuanyi Li, Junning Qiu, An Li, Ziyin Yue, Bowen Gong, Chenxu Wang, Qianer Li, Huaqi Tao, Shuixin Luo, Yang Wang, Yiqun Wang, Hong Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.RO, cs.AI, cs.CV
- Relevance: 2.7301491249432823
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15254v1
- PDF: https://arxiv.org/pdf/2612.15254v1
- Local PDF: pdf/2026-12-10_29_A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models.pdf

Annotating untrimmed video for embodied learning demands both accurate temporal localization and faithful semantic description of fine-grained interactions. Although general-purpose multimodal large language models (MLLMs) can readily summarize video content, their ability to produce precise, event-level annotations directly remains underexplored. We benchmark six general-purpose MLLMs across six datasets spanning conventional action detection, egocentric interactions, and robotic manipulation under explicit zero-shot constraints, without target-task training or labeled demonstrations. A unified prompting interface elicits temporal boundaries and semantic attributes, while evaluation preserves each dataset's native schema and metrics. To extend this evaluation to embodied manipulation, we introduce Ego-Engine, a dataset of 402 videos and 5,188 annotated events covering everyday human activity and factory robot execution. Both subsets provide event boundaries and descriptions, while the human subset additionally supports hand-action-object evaluation, with 200 human videos reserved for a competition with non-public ground truth. Controlled studies with Qwen isolate the effects of visual sampling, spatial resolution, temporal context, reasoning effort, and timestamp placement. Complementary diagnostics show that strong temporal overlap can conceal imprecise boundaries, semantic errors persist among temporally matched events, and model rankings shift across tasks and localization tolerances. Together, our benchmark, dataset, and diagnostic analyses pinpoint where current MLLMs fall short of reliable temporal annotation and clarify how inference choices govern annotation quality.

## 30. Dial2Lang: Distilling Linguistic Memory for Emergent Language and Zero-Shot Transfer with LLMs

- Authors: Xinghai Wei, Tingting Yuan, Jie Yuan, Hwei-Ming Chung, Xiaoming Fu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-25
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.7181372069703977
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13755v1
- PDF: https://arxiv.org/pdf/2612.13755v1
- Local PDF: pdf/2026-12-10_30_Dial2Lang_ Distilling Linguistic Memory for Emergent Language and Zero-Shot Transfer with LLMs.pdf

Enabling agents to develop and share emergent language is a key challenge for scalable multi-agent systems, particularly in the context of large language models (LLMs). Existing approaches either require predefined symbolic language specifications or rely on raw dialogue that lacks the abstraction needed for stable and transferable linguistic conventions. We present Dial2Lang, a novel memory-driven framework in which agents iteratively distill interaction histories into role-specific linguistic insights, without any parameter updates or prior language knowledge. Experiments on the referential game and SwarmBench demonstrate that Dial2Lang achieves at least a 16% improvement in task success rate over prior LLM-based emergent language methods, yields more compositional and consistent language, and enables language transfer using as little as 0.3% of the tokens required for relearning from scratch. Our results reveal that (i) rule-based prior knowledge can harm long-term language evolution by constraining linguistic exploration, and (ii) the speaker's insights are the dominant driver of language emergence. Dial2Lang provides a foundation for scalable, training-free cooperative communication among LLM agents.
