# Paper Daily Reading - 2026-12-19

## 1. DUET: Dual-Axis View Differentiation for Deep Graph Clustering (Full Paper)

- Authors: Jiayi Qu, Longlong Lin
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.5848911524034484
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28483v1
- PDF: https://arxiv.org/pdf/2612.28483v1
- Local PDF: pdf/2026-12-19_01_DUET_ Dual-Axis View Differentiation for Deep Graph Clustering (Full Paper).pdf

Contrastive learning has become a prominent deep graph clustering paradigm by aligning augmented views to learn cluster-friendly representations. Despite their success, existing methods still suffer from two limitations. First, their views are usually differentiated along a single axis, either attributes or topology, which may produce homogeneous views dominated by similar low-pass signals. Such homogenization can weaken boundary-level discrimination and restrict the discovery of long-range cluster membership. Second, cluster-guided supervision is often treated as a beneficial auxiliary objective. However, our empirical study shows that this assumption does not hold uniformly: the same cluster-guided loss improves accuracy by up to 1.53% on some datasets but degrades it by as much as 6.36% on others, a behavior we call the Polarity Latency Phenomenon (PLP). To address these issues, we propose DUET, a dual-axis contrastive graph clustering framework. Specifically, DUET first constructs a spectral-axis view through the proposed Community-Boundary Spectral Composition strategy, which combines residual low-pass community evidence with a Laplacian high-pass term to provide a controllable boundary-sensitive response. Then, it constructs a topological-axis view through the proposed Attribute-Routed Topology Reconstruction technique, which uses node-attribute-node graph diffusion to induce sparse long-range connections before propagating the original attributes. Finally, to address the PLP issue, it introduces Polarity Probing, a lightweight probe-then-decide mechanism that activates the cluster-guided loss and retains it only when the unsupervised silhouette score improves beyond a margin. Extensive experiments on five real-world attributed graphs demonstrate that DUET achieves superior performance when compared to eight baselines.

## 2. MolToken: Scaling a Molecular Foundation Model with Unified Graph Tokenization across Chemical and Biological Space

- Authors: Shanyuan Cui, Zeyuan Guo, Enmao Diao, Xinhao Song, Chunchen Wang, Li Sun, Philip S. Yu, Chuan Shi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.4956999705097513
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28622v1
- PDF: https://arxiv.org/pdf/2612.28622v1
- Local PDF: pdf/2026-12-19_02_MolToken_ Scaling a Molecular Foundation Model with Unified Graph Tokenization across Chemical and Biological Space.pdf

A central goal of molecular foundation modeling is to jointly model chemical and biological space. However, existing molecular foundation models often retain class-specific representations and encoding schemes even in joint modeling, while scaling behavior under a unified chemical representation remains underexplored. We introduce MolToken, a molecular foundation model with unified graph tokenization across chemical and biological space. MolToken maps small molecules, peptides, proteins, DNA, and RNA into a unified atom-level graph space. Strictly reversible Frequency Dual Depth First Search (FDDFS) serialization and Byte Pair Encoding (BPE) yield a unified vocabulary for joint pre-training with a single autoregressive Transformer. BPE reduces the total length of FDDFS sequences by a factor of approximately 71.8, making atom-level modeling more tractable. We systematically compare joint and single-domain pre-training across model sizes and data scales. Within the evaluated range, compute-optimal model and data scales follow power laws, while optimal loss decreases approximately linearly with log compute. Out-of-sample experiments support loss prediction at substantially larger compute. Cross-domain comparisons reveal domain-dependent benefits and trade-offs of joint training and suggest that single-domain scaling cannot substitute for cross-domain data coverage. Downstream fine-tuning further demonstrates the adaptability of the unified pretrained backbone to molecular generation and design.

## 3. Accurate tiling of spatial single-cell data with Tessera

- Authors: Daniel J. Stein, Miles Tran, Radhika Sonthalia, Ilya Korsunsky
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-17
- DOI: https://doi.org/10.1038/s41467-026-80509-5
- Categories: Single-cell and spatial transcriptomics, Cell Image Analysis Techniques, Topological and Geometric Data Analysis
- Relevance: 3.412210458085454
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80509-5
- PDF: Unavailable
- Local PDF: Not downloaded

Single-cell spatial transcriptomics reveals how individual cells are arranged in healthy and diseased tissues, creating a need for tissue segmentation methods that accurately define discrete compartments and organize cells into functional multicellular units. Most existing methods rely on spatial smoothing to define broad spatial domains, often blurring boundaries between adjacent tissue regions. We describe Tessera, an algorithm that addresses tissue segmentation with a distinct approach, dividing the tissue into small multicellular tiles whose edges align with natural tissue boundaries. Tessera integrates edge-preserving smoothing, topological data analysis, and agglomerative spatial clustering informed by tissue morphology. Through systematic benchmarking, we demonstrate that Tessera more accurately defines spatial domains with sharp boundaries. We further show that Tessera identifies known anatomical structures in healthy mouse brain and human lymph nodes, as well as precise tumor-stromal boundaries in colorectal cancer and disease-associated niches in lung cancer. Tessera scales to millions of cells and hundreds of samples across a wide range of spatial transcriptomics and proteomics technologies, consistently delineating diverse tissue structures with accurate boundaries.

## 4. Iditarod: What Makes a Good Distributed Trace Representation?

- Authors: Hugo Miccinilli, Ben Cohen, Ameet Talwalkar, Othmane Abou-Amal, David Asker, Wassila Ouerdane, Mikhail Khodak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.38408797159874
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29133v1
- PDF: https://arxiv.org/pdf/2612.29133v1
- Local PDF: pdf/2026-12-19_04_Iditarod_ What Makes a Good Distributed Trace Representation.pdf

Distributed traces (graph-based records of individual request executions) are critical for understanding and operating production software systems across industries, supporting security, performance optimization, and debugging. However, they have received comparatively little attention in machine learning, despite rapid progress in both AI-driven software engineering and graph representation learning. We address this gap with Iditarod, the first multitask benchmark for distributed trace representation learning on real-world data. Iditarod combines a new corpus of 3.18 million traces from Datadog's internal systems with a subset of the Uber trace corpus. Its four tasks evaluate two complementary aspects of representation quality: (a) preserving key properties of individual traces through two intrinsic tasks and (b) providing efficient and performant embeddings for downstream applications through the Trace Retrieval task and the multimodal Faulty Deployment detection task over traces and time series. Our evaluation of twenty different trace embedding methods on Iditarod includes models that process traces as either serialized text, call-path collections, or graphs. We find that to match or outperform language encoders on the intrinsic tasks and Trace Retrieval, graph neural networks often need to exploit the directed acyclic structure of traces. On Faulty Deployment, meanwhile, we find that no encoder produces trace embeddings that improve upon using time series alone, while a handcrafted feature extractor does, revealing a gap in current graph representation capabilities. Iditarod's data and evaluation code are available under the Apache 2.0 License.

## 5. Bridging Temporal Priors and Spatial Dependencies for Urban Computing: Graph Adaptation of Time-Series Foundation Models

- Authors: Jinghong Xu, Shengdong Du, Xiuwen Yi, Jie Hu, Yan Yang, Junbo Zhang, Tianrui Li, Yu Zheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.3628070293131183
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27840v1
- PDF: https://arxiv.org/pdf/2612.27840v1
- Local PDF: pdf/2026-12-19_05_Bridging Temporal Priors and Spatial Dependencies for Urban Computing_ Graph Adaptation of Time-Series Foundation Models.pdf

In urban computing, recent spatio-temporal foundation models (STFMs) have demonstrated strong transferability and forecasting capabilities in both zero-shot and few-shot settings. However, these models typically require large-scale spatio-temporal pre-training and substantial computational resources. Moreover, spatial dependencies are often highly domain-specific, making it difficult for a pre-trained spatio-temporal backbone to generalize across heterogeneous spatial structures. To address these limitations, we propose Graft, a framework that integrates lightweight graph adaptation into frozen time-series foundation models (TSFMs), extending them to downstream spatio-temporal forecasting without modifying the foundation backbone. Specifically, Graft extracts latent forecast tokens from the frozen TSFM while constructing temporally aligned relational graph tokens from historical observations, node attributes, and target-domain graph structures. The graph tokens are projected into the forecast-token space and adaptively integrated with the forecast tokens through gated temporal-graph fusion. We further develop a causal-mediated graph adapter (CMGA) that models hierarchical graph dependencies and dynamically injects graph-structured corrections into the temporal representations. Experiments on seven spatio-temporal forecasting benchmarks show that Graft achieves competitive few-shot forecasting performance, while substantially reducing GPU memory consumption compared with full TSFM fine-tuning. Additional experiments on multivariate time-series anomaly detection further demonstrate the applicability of the proposed graph adaptation design to inter-variable dependency graphs.

## 6. MisLocus: A single-cell imaging benchmark for protein mislocalization

- Authors: Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, Anne E. Carpenter, Shantanu Singh, Runxi Shen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.LG, q-bio.QM, q-bio.SC
- Relevance: 3.2877356808488245
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29218v1
- PDF: https://arxiv.org/pdf/2612.29218v1
- Local PDF: pdf/2026-12-19_06_MisLocus_ A single-cell imaging benchmark for protein mislocalization.pdf

Genetic variants that alter the location of proteins within cells can disrupt protein function and contribute to disease. Microscopy can detect protein mislocalization, but benchmarking image representations for automated detection requires data for reference (healthy) proteins and their variants, with replicates that separate biological signal from technical variation. We introduce MisLocus, a single-cell imaging benchmark for variant-induced protein mislocalization. It contains approximately 3.3 million single-cell images, covering 250 reference proteins and 1,291 variants, with experimental replicates spanning imaging wells, plates, and batches. We evaluate 19 image representations from five model families (CellProfiler, Cytoself, SubCell, MorphEM, and DINOv3), including handcrafted features, pretrained representations, and models retrained or fine-tuned on MisLocus, alongside four intensity and cell-count baselines. We assess representations along three complementary axes: detecting variant-induced mislocalizations, testing agreement between mislocalization scores and clinical pathogenicity, and organizing reference proteins by annotated subcellular localization. We find that no single representation dominates all evaluation axes. When a supervised classifier is trained for each reference-variant pair, all image representations achieve similar agreement with expert visual mislocalization annotations and clinical variant classifications. However, when evaluated directly in embedding space without classifier training (via nearest-neighbor retrieval), representations diverge sharply: a SubCell model fine-tuned on MisLocus best aligns with expert and clinical labels and best organizes proteins by subcellular localization. MisLocus establishes a controlled and reproducible framework for benchmarking how well single-cell microscopy representations detect protein mislocalization.

## 7. GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck

- Authors: Junhua Shi, Qingyun Sun, Haonan Yuan, Jianxin Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.246534964767871
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28435v1
- PDF: https://arxiv.org/pdf/2612.28435v1
- Local PDF: pdf/2026-12-19_07_GFM-UIB_ Unlearning for Graph Foundation Models via Information Bottleneck.pdf

While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications. Information Bottleneck (IB) is naturally suited to unlearning: suppressing information specific to the forget set as irrelevant while preserving information relevant to the retain set. Motivated by this, we propose GFM-UIB, a framework for Graph Foundation Model Unlearning via Information Bottleneck. We propose an unlearning information bottleneck objective, which characterizes the trade-off between forgetting and utility preservation. To formalize forgetting, GFM-UIB minimizes the mutual information between the deleted data and the model representations, and constructs a contrastive proxy objective to provably control this mutual information, thereby providing a guarantee for reducing residual information leakage. To preserve utility, we retain the mutual information between the representations and the remaining data by anchoring the remaining nodes via knowledge distillation to prevent disruption of the representation space. To achieve efficient unlearning, we update only low-rank adapters in the affected domains, avoiding modification of the shared backbone. Extensive experiments on 7 datasets show that GFM-UIB outperforms 5 state-of-the-art graph unlearning baselines in both unlearning effectiveness and downstream utility preservation.

## 8. Behavior Gradient Fields: The Geometry and Steering of Inducing Datasets

- Authors: Alexis Fox, David Alvarez-Melis
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.1544037330955224
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29203v1
- PDF: https://arxiv.org/pdf/2612.29203v1
- Local PDF: pdf/2026-12-19_08_Behavior Gradient Fields_ The Geometry and Steering of Inducing Datasets.pdf

Understanding which datasets produce models with a desired behavior has direct consequences for robustness, safety, and the compatibility of learning objectives. For any target behavior, the set of datasets that induce that behavior through training is large and diverse, yet poorly understood; practitioners typically know only a few, generated by simple data-mixing procedures. This multiplicity is consequential: different inducing datasets can encode different spurious correlations, conflict with other objectives, or leave behavior fragile to small data or training changes. We introduce behavior gradient fields, which propagate behavior objectives back through training to model weight and data spaces, and data steering maps, practical algorithms that follow these fields to discover diverse inducing datasets. Empirically, we investigate spurious correlations in image classification and the steering of refusal and sycophancy in large language models. We find that: (i) dormant spurious correlations manifest as disjointness in behavior fields, and that data steering maps can find paths that avoid them; (ii) steering paths can be highly concentrated, with refusal sensitive to changes even in non-safety data; (iii) interactions between behavior fields predict unexpected side effects and enable principled multi-objective steering; and (iv) metagradient data steering is effective for behaviors -- notably sycophancy -- where activation-based methods fail.

## 9. Beyond Object-Centric Explanations: A Mechanistic View of Spatial Reasoning in Vision-Language Models

- Authors: Jie Cai, Jingcheng Niu, Cong Wang, Zhejian Zhou, Xi Ye, Fan Yang, Jesse Thomason
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.1455125644602866
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27517v1
- PDF: https://arxiv.org/pdf/2612.27517v1
- Local PDF: pdf/2026-12-19_09_Beyond Object-Centric Explanations_ A Mechanistic View of Spatial Reasoning in Vision-Language Models.pdf

We peek into the inner workings of vision-language models (VLMs) and provide a mechanistic account of how they perform spatial reasoning, a foundational yet little-understood capability. Building on these insights, we control, head by head, how much of the image the model sees, cutting the visual KV cache to less than 30% of its full size without losing accuracy. Through region-level interventions on positional encodings and attention flow, we reveal distinct contributions of target-object positional encodings and background-token interactions across the vision encoder (VE) and the large language model (LLM). Interactions among background tokens supply the spatial context needed for reasoning, and the LLM reads this information through sparse, specialized attention heads. Across different VLMs, restricting the selected 2.4-19.6% of heads to background-only or target-only visual access preserves near-full accuracy. Building on these findings, we propose a head-specific visual KV compression method, which keeps the complete visual context for the identified background heads and compresses the visual KV for the remaining heads instead of applying the same token budget to every head. Our method maintains accuracy on both spatial reasoning and general vision-language benchmarks while retaining less than 30% of visual KV entries. Our results provide insights into the spatial reasoning mechanisms in VLMs that directly translate to more efficient inference. Code will be made publicly available at https://github.com/JcaiJcai/SpatialXAI upon acceptance.

## 10. Fast Local Graph Clustering via $\ell_1$ Diffusion

- Authors: Malika Satayeva, Meher Chaitanya Pindiprolu, Aristides Gionis
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.SI, cs.LG
- Relevance: 3.129526455344875
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29304v1
- PDF: https://arxiv.org/pdf/2612.29304v1
- Local PDF: pdf/2026-12-19_10_Fast Local Graph Clustering via $_ell_1$ Diffusion.pdf

Local graph clustering aims to find the cluster around one or more seed nodes without processing the entire graph. When nodes carry side information, such as attributes, labels, or metadata, existing methods commonly incorporate it by reweighting the graph before running a flow-based diffusion. Such an approach of incorporating side information improves clustering quality, but the diffusion estimation still requires an iterative solver.
  We propose a faster alternative that uses a lightweight classifier to estimate node-level cluster-membership scores. Combined with the graph topology, these scores define a prior over which edges are likely to lie within the target cluster. Rather than fixing the edge diffusion strengths, we optimize them jointly with the flow under this prior. Eliminating these strengths yields a weighted $\ell_1$ diffusion whose edge costs define a shortest-path metric. In the single-seed, uniform-capacity setting, the resulting cluster is a metric ball around the seed.
  This new characterization yields a simple algorithm: convert the scores into edge lengths and run a dynamically stopped single- or multi-source Dijkstra search until the optimal metric-ball boundary is found. A uniform prior gives a topology-only special case, and exact recovery holds whenever the induced metric separates the target cluster. Across $10$ real-world attributed graphs, our method achieves an average $F_1$ gain of $6.4$ points and an average speedup of $8.9\times$ over cut-based and flow-diffusion baselines.

## 11. FlexNM: Adaptive Sparse Planes for Semi-structured LLM Compression

- Authors: Meng Li, Peisong Wang, Hongli Wen, Qinghao Hu, Zhihui Wei, Jian Cheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.113602118482246
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28182v1
- PDF: https://arxiv.org/pdf/2612.28182v1
- Local PDF: pdf/2026-12-19_11_FlexNM_ Adaptive Sparse Planes for Semi-structured LLM Compression.pdf

Large language models incur substantial storage and computational costs. Semi-structured N:Msparsity offers an effective trade-off between compression and efficient execution, yet most existing training-free N:M methods optimize weight selection only within local groups under predefined sparsity patterns. This local formulation overlooks model-wide capacity heterogeneity and the potential importance of weights pruned by local masks. We propose FlexNM, a training-free complementary dual-plane framework for global N:M sparse-capacity allocation. Given an initial pruning mask, FlexNM decomposes each dense functional unit into two complementary N:M sparse planes. Using the second moments of structural gradients computed on a small calibration set, it estimates the importance of the base plane and the conditional importance of its complementary plane. FlexNM then globally allocates complete sparse planes under a resource constraint, enabling flexible model-level sparsity through non-uniform allocation while preserving regular local N:M patterns. FlexNM is responsible only for global capacity allocation, while the base pruner performs its original local mask selection and weight processing under the resulting configuration. Experiments on LLaMA-2, LLaMA3, and Qwen models show that FlexNM consistently improves representative N:M base pruners and provides additional gains when combined with distribution-transformation methods. It further achieves a favorable accuracy--sparsity trade-off compared with existing adaptive sparsity approaches under the evaluated settings.

## 12. ULoC: A Sparse Foundation Model for the Unified Ladder of Causation

- Authors: Max Pagels
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.0926896632069836
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27545v1
- PDF: https://arxiv.org/pdf/2612.27545v1
- Local PDF: pdf/2026-12-19_12_ULoC_ A Sparse Foundation Model for the Unified Ladder of Causation.pdf

Practitioners are typically interested in answering three types of questions from tabular data: what will happen given what we have observed (association), what will happen if we intervene by changing the value of a variable (intervention), and what would have happened to an individual had some different set of choices been taken (counterfactuals).
  We present ULoC (Unified Ladder of Causation), a prior-data fitted network trained on synthetic structural causal models and public datasets. ULoC supports causal graph discovery, observational prediction, interventions, fusion of observational and experimental data, and individual counterfactuals in a single pretrained network. The architecture combines sparse row attention with induced column attention to process wide and tall tables, an important real-world consideration.

## 13. Composable and Exact Context Parallelism for Million-Token LLM Training

- Authors: Honghao Ma, Hengmao Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI, cs.DC, cs.LG
- Relevance: 3.0313424160477496
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28227v1
- PDF: https://arxiv.org/pdf/2612.28227v1
- Local PDF: pdf/2026-12-19_13_Composable and Exact Context Parallelism for Million-Token LLM Training.pdf

Training large language models on sequences of one million tokens is now routine, but the blocks that process them are not: a single model may alternate between softmax attention, block-sparse attention driven by a learned indexer, linear attention with a chunked delta rule, a vision tower, and lookup tables holding tens of billions of parameters. Context parallelism (CP) is what makes such sequences fit. Different modules, however, require different dependencies and partitioning choices. We focus on the sequence each module's correct computation relies on. We formalize this dependency as a per-module contract, map six classes of model modules onto five CP schemes, and show that every class admits a formulation numerically exact with respect to the whole sequence, while the cost structures differ sharply. Because a real model uses several schemes in one training step, we state seven correctness conditions for composing them, each illustrated by an observed failure. We also address vision towers, which we shard by image, and lookup tables, which we shard by row; exchanging the tokens across each shard boundary keeps every n-gram window identical to the whole-sequence computation. For sparse attention we show how a global-index constraint forces selection into global coordinates, and give a localized formulation whose communication scales with the number of selected tokens, not with sequence length. Across seven models, we tailor the partitioning scheme to each model's structure in order to reach one million tokens: the reported runs select a scheme per module and reach 512K-1024K tokens within 30-60 GB per rank and, at equal sequence length, halves memory and step time relative to a single scheme.

## 14. A context-aware single-cell proteomics analysis pipeline

- Authors: Carla Salomo-Coll, Agata N Makar, Alejandro J. Brenes, Joseph Inns, Matthias Trost, Neil Rajan, Simon Wilkinson, Alex von Kriegsheim
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1038/s41467-026-81115-1
- Categories: Advanced Proteomics Techniques and Applications, Single-cell and spatial transcriptomics, Metabolomics and Mass Spectrometry Studies
- Relevance: 3.0142858829228993
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-81115-1
- PDF: Unavailable
- Local PDF: Not downloaded

Single-cell proteomics by mass spectrometry can now quantify hundreds to thousands of proteins per cell, but the field lacks standardised analysis pipelines that accommodate the diversity of instruments, sample preparation workflows and biological contexts encountered in practice. Existing workflows, largely adapted from single-cell transcriptomics, do not account for the informative missingness, ambient protein contamination and limited feature numbers of proteomic data, and cell type annotation remains a manual bottleneck that is subjective and hard to reproduce. Here we present Context-Aware Single-Cell Proteomics Analysis (CASPA), an end-to-end pipeline that combines adaptive quality control, entropy-guided iterative batch correction, multi-modality marker discovery and context-aware annotation by large language models. Benchmarking on published datasets from developing human brain and glioblastoma-associated neutrophils revealed systematic annotation failures, which we mitigated with a three-round prompt architecture that derives dataset-specific constraints before marker evidence is presented. In held-out validation on a skin tumour dataset, annotations agreed with fluorescence-activated cell sorting labels for 226 of 249 cells, and in the caerulein-injured pancreas immunohistochemistry supported the annotated macrophage, stellate and immune populations. CASPA delivers annotations that are stratified by confidence, interpretable and fully auditable, supporting expert review rather than replacing it.

## 15. AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding

- Authors: Yulun Zhang, Yimin Tang, Erdem Bıyık, Sven Koenig, Jiaoyang Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.MA, cs.AI, cs.RO
- Relevance: 3.0124420428008616
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27881v1
- PDF: https://arxiv.org/pdf/2612.27881v1
- Local PDF: pdf/2026-12-19_15_AutoGGO_ LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding.pdf

Multi-Agent Path Finding (MAPF) seeks collision-free paths from agents' starts to their goals. Lifelong MAPF (LMAPF) continuously assigns agents new goals upon reaching their current ones. Prior work shows that optimizing a \emph{guidance graph} can mitigate congestion and improve throughput, measured in goals reached per timestep. A guidance graph is a directed weighted graph encoding moves in both directions and waits, with edge weights specifying action costs. Existing Guidance Graph Optimization (GGO) methods use evolutionary algorithms (EAs), treating the multi-robot system as a black box and optimizing edge weights through random mutation to maximize throughput. However, EA struggles in high dimensions, and optimized graphs lack explainability. We investigate large language models (LLMs) for automatically generating guidance graphs and ask three questions. (1) Can LLMs understand GGO and discover novel GGO methods that outperform the state of the art? (2) Can these methods transfer zero-shot to unseen larger graphs with similar topology? (3) Can LLMs discover explainable GGO methods that inform future GGO and LMAPF research? We present AutoGGO, a framework using LLMs to discover and test GGO methods that construct guidance graphs directly or iteratively refine them using LMAPF simulation feedback. The best LLM-discovered guidance graphs improve throughput over the state of the art on five of six maps, by up to 36.5\%. One discovered warehouse method generalizes to larger warehouses with similar layouts, improving throughput by up to 24.0\% over the state of the art. We summarize and discuss the key insights discovered by LLMs while designing these methods.

## 16. Joint Discrete Diffusion

- Authors: Andreas Bjerregaard, Ole Winther
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL
- Relevance: 2.998031321915291
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29437v1
- PDF: https://arxiv.org/pdf/2612.29437v1
- Local PDF: pdf/2026-12-19_16_Joint Discrete Diffusion.pdf

Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling. Two ideas make this work in practice: a low-rank contextual parameterization of the pairwise transitions that adds little overhead, and a reveal-all objective that scores all missing tokens at once. Standard small-reveal ELBO training rarely reveals neighboring tokens together and therefore weakly supervises token dependence; reveal-all training removes this bottleneck and lets a single head work on any denoising budget. Across four frozen backbones (iLLaDA, Dream, MDLM, and Duo), a single $\sim$100k-parameter head outperforms native decoding in half the steps ($1.9\times$ throughput) and matched token entropy. From human text-arena evaluations on iLLaDA, reviewers strongly prefer JoDD over both a $1.7\times$ slower finetuned model and other joint approaches. Finally, a single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly $1.2\times$ faster --- tasks where sampling multiple tokens per step is inherently difficult.

## 17. TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery

- Authors: Jiawei Wang, Shenghao Wang, Zexin Huang, Peijie Ye, Chuanqi Wang, Qiwei Ma, Quanlin Chen, Zheqi Lv, Xueqi Li, Da Cao, Tat-Seng Chua
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI, cs.CV, cs.IR, cs.MM
- Relevance: 2.9811948738423073
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29210v1
- PDF: https://arxiv.org/pdf/2612.29210v1
- Local PDF: pdf/2026-12-19_17_TriLoupe_ A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery.pdf

Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from evidence that is fixed in advance. They cannot reason over image, DNA, and taxonomic text evidence jointly or acquire further evidence when a known or an undescribed species closely resembles its known relatives. To address this limitation, we propose TriLoupe, a self-evolving multimodal agent for hierarchical taxonomic identification and discovery that takes image, DNA, or paired queries, reasons over image, DNA, and taxonomic text evidence jointly, and answers at the most specific rank that the evidence supports. TriLoupe consists of two components. First, progressive tri-modal evidence reasoning uses a taxonomic harness of tools and skills to retrieve reference evidence step by step and to combine whichever modalities are available, through the model's own comparison or through tools that compute on their features. Second, taxonomic harness self-improvement records harness versions with their reasoning traces and scores in an evolution history graph. Over this graph, it iterates Taxonomic Harness Analysis, Evolution, and Evaluation to improve the tools and skills on both identification and discovery. To evaluate both tasks, we build BIOSCAN-Nova on BIOSCAN-5M, the first multimodal benchmark for hierarchical taxonomic identification and discovery. Extensive experiments on BIOSCAN-Nova show that TriLoupe achieves the highest joint identification and discovery score with both image queries and DNA queries.

## 18. Faster, lighter, better: compressed earth observation foundation models

- Authors: Mengting Ai, Alice L. Fan, Xinrui He, Xinyu He, Sirui Chen, Yikun Han, Maggie Zarekarizi, Kommy Weldemariam, Hanghang Tong, Jingrui He
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9496104549200908
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28965v1
- PDF: https://arxiv.org/pdf/2612.28965v1
- Local PDF: pdf/2026-12-19_18_Faster, lighter, better_ compressed earth observation foundation models.pdf

Earth observation foundation models (EOFMs) support diverse geospatial tasks, but adapting and deploying them could be computationally expensive. We introduce NewOrder, a framework for structured pruning of EOFMs before full downstream fine-tuning. Structural importance can change as the pretrained encoder and a newly initialized decoder learn together, while heterogeneous EO data make importance estimates sensitive to the calibration inputs. NewOrder addresses these challenges by combining output-sensitive scoring, progressive pruning, and representative calibration. Across four encoders and four tasks, three-seed evaluation at approximately 50% encoder compression gives the best mean performance among the compared pruning methods in 14 of 16 settings and exceeds the dense mean in 8. Accuracy gains are task-dependent: task averages improve on HLS and DFC2020, remain close on MMEarth, and decrease on Five-Billion-Pixels. Additionally, full efficiency profiling shows up to 1.73x inference speedup, 1.72x training-step speedup, and 33.4% lower peak training memory. These findings suggest that deciding which pretrained structures to retain is an integral part of downstream adaptation, with potential benefits for both predictive performance and computational efficiency. The code can be found at https: //github.com/famous-blue-raincoat/Efficient_EOFM.

## 19. The Jacobian Energy Deficit in Generative Modeling

- Authors: Konpat Preechakul, Jorge Diaz Chao, Donghoon Ahn, Runqian Wang, A. Sophia Koepke, Nicolas Dufour, Alexei A. Efros
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.9432757209911395
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27729v1
- PDF: https://arxiv.org/pdf/2612.27729v1
- Local PDF: pdf/2026-12-19_19_The Jacobian Energy Deficit in Generative Modeling.pdf

Why are noise-to-image generative models hard to train? Why do the best ones need many sampling steps? Why does guidance help so much? We argue that these questions are connected through a single quantity, the Jacobian Energy (JE), which measures how much the noise-to-image map stretches. For a given noise, JE indicates how typical (close to the training set) the resulting image will be. Measured across many noises, a model's JE tracks how good the model is. JE rises when a model is trained for longer, made larger, sampled with more steps or guided. A model's JE also indicates how difficult one generative task is relative to another. The reason behind these connections is that generative modeling demands high JE. Turning a smooth, typically unimodal noise distribution into a multimodal data distribution demands a map that stretches sharply, such that nearby noises may need to map to very different images. The neural network that implements this map must meet that demand, but due to their smoothness bias, neural networks tend to prefer solutions with low JE. In other words, neural networks have a JE deficit, the difference between the JE the task demands and the JE the network supplies. This JE deficit applies to all push-forward generative models, and we observe it across one-step and multi-step diffusion, GANs, and Drifting models. We demonstrate that one can reduce the JE deficit and improve generation by 1) choosing low-JE noises, which repairs broken images; 2) using models that supply more JE, which generate better images; and 3) using data that demands less JE, which is easier to generate. Finally, by estimating how much stretch a latent space demands, we can predict which latent spaces will give better FID before any generator is trained.

## 20. In STeP: Speculative Tensor Parallelism for Concurrent Heterogeneous Inference of LLMs

- Authors: Viren Luke Radhakrishnan, Dhruva Kashyap, Pranav K Nayak, Chiranjib Bhattacharyya, Prakash Raghavendra
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-24
- DOI: Unavailable
- Categories: cs.DC, cs.AI
- Relevance: 2.9358371732961928
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27245v1
- PDF: https://arxiv.org/pdf/2612.27245v1
- Local PDF: pdf/2026-12-19_20_In STeP_ Speculative Tensor Parallelism for Concurrent Heterogeneous Inference of LLMs.pdf

Running dense, open-weight large language models on commercially accessible workstations or single-GPU cloud setups is increasingly desirable due to cost and privacy constraints, particularly on tasks like coding and reasoning. Starting at around 24B parameters, however, they exceed the available GPU VRAM on these setups, forcing reliance on offloading methods that limit throughput, while leaving substantial CPU compute underutilized. Heterogeneous CPU-GPU speculative decoding is the dominant lossless-acceleration framework in this regime, but existing methods are limited by what we refer to as the heterogeneity gap: their CPU and GPU do not co-execute, their draft is a separate set of weights rather than a subnetwork of the verifier, and their VRAM footprint cannot scale to fill the available budget. We observe that channel-saliency methods induce an ordering on the transformer's FFN channels so that the top-k prefix closely approximates the full output, with graceful degradation as k decreases. Building on this observation, we introduce Speculative Tensor Parallelism (STeP), a training-free, self-speculative method that extracts a subnetwork of the verifier as a GPU-resident draft, places the remainder on the CPU, and verifies via concurrent CPU and GPU computation, provably preserving the verifier's sampling distribution. Across dense models from 24B to 123B, GPU memory budgets from 32 to 192 GB, and five benchmarks, STeP outperforms SpecExec and SubSpec by up to 1.6x under greedy decoding and 2.2x at sampling temperature 0.6, surpasses either tensor parallelism or speculative decoding alone, maximally utilizes the available VRAM, and closes the heterogeneity gap.

## 21. Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference

- Authors: Whoi Ree Ha, Tackgeun You, Hwasup Lim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9309354312846905
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28082v1
- PDF: https://arxiv.org/pdf/2612.28082v1
- Local PDF: pdf/2026-12-19_21_Dependency-guided Partitioning and Scheduling for Accelerating Vision-Language-Action Inference.pdf

Diffusion-based vision-language-action (VLA) models incur substantial computation and data movement during iterative action generation, challenging real-time robot control. Identifying reusable computation across these iterations is difficult because reuse boundaries depend on model-specific attention and conditioning mechanisms. We introduce VLA-DPS, a dependency-guided partitioning and scheduling framework for accelerating VLA inference without approximating the original computation. Starting from annotated inputs, VLA-DPS propagates dependencies through a captured dataflow graph to extract reusable and atomic subgraphs, minimizing redundancy as well as enhancing pipeline flexibility. Its runtime manages boundary tensors and overlaps subgraph execution while preserving the original intermediate and output values. Evaluated on LIBERO and DROID, VLA-DPS achieves average amortized inference speedups of 1.82$\times$, 1.73$\times$, and 1.45$\times$ for GR00T-N1.6, GR00T-N1.7, and $π_{0.5}$, respectively.

## 22. Toward Wireless Foundation Models: Architecture, Training Pipeline, and Case Study

- Authors: Feibo Jiang, Chaofan Shen, Li Dong, Kezhi Wang, Cunhua Pan, Xianbin Wang, Jiangzhou Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-29
- DOI: Unavailable
- Categories: cs.NI, cs.IT, cs.LG
- Relevance: 2.9277213592251847
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27269v1
- PDF: https://arxiv.org/pdf/2612.27269v1
- Local PDF: pdf/2026-12-19_22_Toward Wireless Foundation Models_ Architecture, Training Pipeline, and Case Study.pdf

Driven by the intelligentization of 6G networks, Wireless Foundation Models (WFMs) have become a new paradigm of future networks by establishing unified representations for heterogeneous communication and sensing data, while supporting multimodal inputs, multi-task learning, and cross-scenario generalization. However, the development of WFMs still faces three key challenges: data modality heterogeneity, diverse task modeling, and cross-scenario adaptation. To address these challenges, this paper proposes a design framework for WFMs. First, a collaborative data engine integrating real-world and synthetic data is constructed, where multi-source heterogeneous data are uniformly preprocessed in terms of data consistency, quality control, and metadata organization. Second, multimodal encoders and fusion modules are designed to map multimodal inputs into a unified shared representation space, thereby enabling cross-modal information interaction. Furthermore, a shared backbone network with multi-task output heads is developed to jointly support general feature modeling and multi-task learning based on unified representation learning. Finally, a multi-stage training pipeline is proposed, in which pre-training, fine-tuning, and alignment are sequentially performed to guide the model toward general wireless representation learning, task capability construction, and dynamic environment calibration. We further conduct experimental validation using an integrated sensing and communication (ISAC) foundation model as a case study, demonstrating the effectiveness and robustness of the proposed framework.

## 23. Compile-on-Read or Compile-on-Write? A Hybrid Context Graph for Agentic Retrieval

- Authors: Arun Menon, Jitesh Chandra Mishra, Himanshu Gupta
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-27
- DOI: Unavailable
- Categories: cs.IR, cs.AI, cs.CL
- Relevance: 2.9233490252213223
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27248v1
- PDF: https://arxiv.org/pdf/2612.27248v1
- Local PDF: pdf/2026-12-19_23_Compile-on-Read or Compile-on-Write_ A Hybrid Context Graph for Agentic Retrieval.pdf

AI agents increasingly rely on long-lived memory infrastructure to maintain context across sessions, tools, and users. Two architectural patterns dominate this design space for agentic information retrieval: compile-on-write systems that pre-synthesize knowledge as it arrives, and compile-on-read systems that preserve raw events and synthesize only at retrieval time. The former supports fast, browsable retrieval but necessarily reflects editorial choices and can obscure contradictions; the latter preserves source fidelity but forces each query to reconstruct context from scratch. We argue that, for agentic IR, these are not alternatives but layers. We present Engram, a context graph deployed in PayPal's agent platform that combines an immutable event ledger with a regenerable, provenance-annotated graph projection. The paper's primary contribution is a hybrid memory architecture for agentic IR that separates immutable event capture from regenerable graph projection; two supporting contributions are a provenance-preserving graph schema in which derived memories remain structurally linked to source events, and a contradiction-aware retrieval substrate that preserves incompatible beliefs instead of reconciling them during synthesis. We argue that this layered design supports agentic retrieval scenarios where auditability, source fidelity, and disagreement preservation are more important than producing a single reconciled memory summary.

## 24. $M^3$-DETECT: Black-Box Auditing of Benchmark Contamination in Medical Multimodal Large Language Models

- Authors: Yuezhe Yang, Xingbo Dong, Hao Wang, Zhe Jin, Jinman Kim, Lei Bi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9179484252037597
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28670v1
- PDF: https://arxiv.org/pdf/2612.28670v1
- Local PDF: pdf/2026-12-19_24_$M^3$-DETECT_ Black-Box Auditing of Benchmark Contamination in Medical Multimodal Large Language Models.pdf

Benchmark contamination can overstate the performance of medical multimodal large language models (MLLMs), yet independent evaluators rarely have access to model internals or training corpora. Generated reports alone are difficult to interpret because radiology templates, prompt sensitivity, and language familiarity can all resemble training-data reuse. We present $M^3$-DETECT, a black-box audit that uses only generated responses and organizes the analysis into three layers. Layer 1 measures recovery of distinctive content from a candidate report. Layer 2 tests whether this recovery persists across prompts and remains clinically consistent according to an external labeler. Layer 3 examines whether the signal follows the image-report association using matched, no-image, and clinical-decoy queries. Controlled correct-versus-shuffled pairing experiments and reverse queries test this attribution. Across controlled experiments, preserved image-report pairings produced a repeatable attribution signal. Shuffling suppressed this signal, and querying the image assigned during training restored it. The result was consistent across independent training runs and transferred across models and datasets, while detectability varied with exposure strength and model configuration. With frozen thresholds, the full pipeline yielded no observed false positives on held-out controls. Code available: https://github.com/Bean-Young/M3-DETECT

## 25. Training Recipes Leak Through Behavioral Fingerprints in Text-to-Image Diffusion Models

- Authors: Shovon Paul, Xiali Hei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.9090956302926987
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29242v1
- PDF: https://arxiv.org/pdf/2612.29242v1
- Local PDF: pdf/2026-12-19_25_Training Recipes Leak Through Behavioral Fingerprints in Text-to-Image Diffusion Models.pdf

A deployed text-to-image diffusion model exposes generated images while keeping its fine-tuning procedure hidden. Training choices such as LoRA rank and scaling, learning rate, batch size, and training steps therefore appear inaccessible to a black-box user. We show that generated images can nevertheless reveal these choices. We present the first systematic study of whether fine-tuning hyperparameters of text-to-image diffusion models can be inferred from generated images alone. Given only black-box query access, we probe a target model with a fixed set of prompts and summarize its generations into a behavioral fingerprint using semantic, perceptual, and low-level image statistics. We then train predictors on fingerprints from shadow models with known recipes to infer the target model's hidden hyperparameters. Across 297 LoRA models, we recover five of six varied hyperparameters at rates significantly above chance. LoRA rank leaves the strongest fingerprint: we recover it with 85.4% exact accuracy and 100% accuracy within one grid step. When we consider all six predictions jointly, we recover the complete recipe exactly in 9.8% of cases, compared with a 0.21% uniform-chance baseline, a 48-fold increase over chance. We continue to recover rank significantly above chance across changes in model architecture, base-model weights, and fine-tuning data, and we find that controlling for adapter drift does not remove the signal. We also recover rank using only 96 generated images and continue to detect its fingerprint under substantial output perturbations. In contrast, LoRA dropout exhibits weak and classifier-dependent evidence of recovery. These results show that fine-tuning leaves persistent but uneven behavioral fingerprints in generated images, allowing black-box outputs to reveal parts of an otherwise hidden training recipe.

## 26. PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents

- Authors: Fan Shu, Yite Wang, Ruofan Wu, Boyi Liu, Zhewei Yao, Yuxiong He, Feng Yan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8408290871175454
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27692v1
- PDF: https://arxiv.org/pdf/2612.27692v1
- Local PDF: pdf/2026-12-19_26_PRISM-DS_ Closing the Task-Profile-to-Skill Loop for Data-Science Agents.pdf

Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the evaluation metrics, and task-specific challenges. Existing agents often lack explicit diagnostic mechanisms; instead, they rely on parametric memory or external resources that are weakly tied to the problem. This often results in generic or misaligned designs. To bridge this gap, we propose PRISM-DS, a framework that closes the loop between profiling and skill retrieval. PRISM-DS employs a profiler to extract structured task characteristics, which serve as queries for an LLM retrieval agent. PRISM-DS then searches a taxonomy-aligned knowledge base of 4,421 curated skills distilled from 1,504 medal-winning notebooks, with optional web tools. These retrieved skills guide initial solution generation. During block refinement, the retrieval is performed again by combining the task characteristics with the stage specific pipeline to obtain stage-targeted skills. To ensure reliable candidate selection, we further integrate fixed-split validation and submission verifier. On DSBench with GPT-5, the core loop alone achieves 62.48% RPG, while the full system reaches 64.01%, compared with 54.99% for the strongest baseline under matched CPU-only solution budgets. The full system also reaches 48.38 on DareBench modeling tasks and secures medals on 52.94% of MLE-Bench-Lite tasks, versus 35.29% for the strongest baseline in our matched-budget comparison.

## 27. Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data

- Authors: Hadi Tavassol, Wujing Xian, Eric First, Shashir Reddy, Vahab Mirrokni, MohammadHossein Bateni
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8365690691379846
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28288v1
- PDF: https://arxiv.org/pdf/2612.28288v1
- Local PDF: pdf/2026-12-19_27_Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data.pdf

Large language models (LLMs) are becoming central tools in scientific discovery. We present a chemically grounded agentic nuclear magnetic resonance (NMR) elucidation pipeline that assigns molecular connectivity from a formula and experimental 1D data ($^{1}\text{H}$, $^{13}\text{C}$), reducing errors by verifying each candidate via forward simulation, which single-pass solvers lack and spectral libraries cannot offer for novel compounds. It pairs physics-guided simulation with a modular Gemini agent and simulated 2D correlations (COSY, HSQC, HMBC, NOESY) to aid structure elucidation and verification. Forward simulation achieves 0.101-0.168 ppm non-labile $^{1}\text{H}$ mean absolute error (MAE) across four datasets. On a 20-compound experimental inverse-problem benchmark designed to challenge the base agent, standalone models score 50.0%-80.0% exact match, reflecting frontier LLMs' growing capability in chemistry. Without web or database access, the agentic pipeline (operated by an Agents Team with Gemini 4 Argon) reaches 95.0% (19/20) Top-1 and 100.0% (20/20) Top-3 exact match (mean Morgan Tanimoto 0.98), nearly saturating the benchmark and demonstrating capabilities for frontier structure elucidation. A 2$\times$2 ablation on Gemini 4 Argon suggests this lift requires both multi-agent reasoning and the NMR verifier (single agent with verifier 65.0%; Agents Team without verifier 35.0%). Deeper Search stress-tests ambiguous predictor-agent picks against 10.26$\times$ more close contenders on average without changing Top-1 accuracy, and localized parity analysis separates isomers whose global shift errors differ by only 0.045-0.069 ppm ($^{1}\text{H}$) and 0.15-0.28 ppm ($^{13}\text{C}$). We release the reference specification, benchmark dataset, and Antigravity Teamwork guides in the Supplementary Information to regenerate and adapt a variant of the pipeline.

## 28. AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction

- Authors: Zirui Zhang, Litao Liu, Zilin Yuan, Jingjin Yu, Lijun Yu, Chengzhi Mao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI, cs.CV
- Relevance: 2.830699047575421
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29152v1
- PDF: https://arxiv.org/pdf/2612.29152v1
- Local PDF: pdf/2026-12-19_28_AutoFlow_ Autoregressive Normalizing Flows for Next Vector Prediction.pdf

Next-token prediction gives language models a simple interface for both understanding and generation. Extending this idea to continuous signals such as images and robot actions is challenging because these signals are continuous vectors rather than discrete tokens. We introduce AutoFlow, a framework for next-vector prediction in autoregressive foundation models. Our key idea is to equip a language model with a conditional normalizing flow head that predicts the next continuous vector while leaving the autoregressive backbone unchanged. We find that this simple formulation better connects generation and understanding than diffusion-based alternatives: models trained for image generation transfer more effectively to visual understanding, while also supporting interleaved image-text reasoning and robot action prediction. AutoFlow further generates continuous outputs in a single forward evaluation and provides their likelihood directly. Our results suggest that next-vector prediction via AutoFlow is a simple and effective formulation for joint autoregressive modeling of discrete and continuous data, which provides a new path towards omnimodal generative models.

## 29. Street to Earth: Image Geo-localization with Earth Embedding Fields

- Authors: Zichao Zeng, Junyuan Liu, Xinglei Wang, Yitai Cheng, Konstantin Klemmer, Tao Cheng, James Haworth, Jan Boehm
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.8257763492861034
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28734v1
- PDF: https://arxiv.org/pdf/2612.28734v1
- Local PDF: pdf/2026-12-19_29_Street to Earth_ Image Geo-localization with Earth Embedding Fields.pdf

Image geo-localization is commonly formulated as retrieval against geo-referenced ground-level images, aerial imagery, or rendered maps. However, such reference galleries can be costly to collect, store, update, and scale to dense geographic coverage. Recent Earth observation foundation models offer a simpler reference source: broadly available satellite observations are transformed into location-indexed, compact, precomputed embedding fields which are easy to update and rich in natural and built-environment semantics. We formulate Street-view to Earth-embedding Geo-Localization (S2EGL), a task setting that localizes street-view images against dense Earth embedding fields. To support systematic evaluation, we align multi-city street-view data with several Earth embedding sources and design approaches for both labeled-gallery retrieval and dense city-scale search. We further benchmark combinations of visual foundation models and Earth embeddings under a unified cross-representation alignment framework. As a lightweight spatial baseline for this setting, we introduce Spatial Earth-Embedding Kernel (SEEK), which aggregates center and neighboring Earth embeddings with shared kernel weights to address local spatial mismatch. Within-city experiments across multiple visual encoders and Earth embedding models establish S2EGL baselines and show consistent retrieval gains from local Earth embedding structure. Compared with higher-dimensional reference descriptors, low-dimensional Earth descriptors reduce storage by up to 132 times and speed up exact search by up to 66 times.

## 30. RootReasoner: Root Cause Analysis with Self-Rectified LLMs

- Authors: Pengcheng Zhang, Hui He, Yi Zhang, David Lo, Debin Gao, Guansong Pang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8238485214155484
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.28117v1
- PDF: https://arxiv.org/pdf/2612.28117v1
- Local PDF: pdf/2026-12-19_30_RootReasoner_ Root Cause Analysis with Self-Rectified LLMs.pdf

Despite significant advances in reasoning capabilities, large language models (LLMs) still struggle to reason over heterogeneous multi-source telemetry streams and integrate diagnostic evidence across long temporal horizons in root cause analysis (RCA). Consequently, LLMs often lack the reliable reasoning processes necessary for accurate failure diagnosis. While a straightforward solution is to use large-scale, fine-grained, human-annotated reasoning data to adapt LLMs for RCA, generating such supervision data is prohibitively costly. In this paper, we propose \textbf{RootReasoner}, a novel LLM reasoning framework for RCA, which synthesizes RCA-structured reasoning rationale with fine-grained distribution optimization-based self-rectification to address these challenges. The basis of RootReasoner is a novel \textbf{RCA-specific rationale chain-of-thought (CoT)} schema that decomposes the reasoning over the long-horizon, heterogeneous telemetry into a sequence of progressive, system-transferable stages for RCA. To ensure reliable execution under this reasoning schema, a fine-grained \textbf{self-rectification mechanism} is further introduced to directly optimize token-level distributions throughout the generated reasoning trajectory. Together, RootReasoner offers a principled approach for reliable RCA reasoning without requiring human-annotated reasoning data. Extensive experiments on four datasets from diverse RCA domains show that RootReasoner substantially outperforms conventional and LLM-based methods in root cause diagnosis and localization, delivering average gains of 16.96\%, 27.05\%, and 23.98\% in location accuracy, type accuracy, and macro-F1, respectively.
