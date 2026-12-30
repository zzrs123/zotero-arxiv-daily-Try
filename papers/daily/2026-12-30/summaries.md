# Paper Daily Reading - 2026-12-30

## 1. Graph Fourier Enhancement and Dual Attention for Spatial Transcriptomics Clustering

- Authors: Jianping Mei, Yuxin Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-27
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 4.3570016266703355
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43254v1
- PDF: https://arxiv.org/pdf/2612.43254v1
- Local PDF: pdf/2026-12-30_01_Graph Fourier Enhancement and Dual Attention for Spatial Transcriptomics Clustering.pdf

Spatial transcriptomics offers an important approach for identifying tissue regions with distinct molecular characteristics, yet expression noise and heterogeneous neighborhood relationships still constrain the reliability of spatial clustering. Existing graph-based methods are prone to being limited by local context and lack collaborative modeling of transcriptional expression and spatial information. To address these issues, this paper proposes a Graph Fourier Enhanced Dual Attention Network (stGDA) for spatial transcriptomics clustering, which integrates global expression optimization with adaptive multi-view interaction. The core of the method is to integrate raw and enhanced expression at both the graph structure and representation levels, thereby expanding spatial context while preserving a learning channel for transcriptional details. Furthermore, through spatial topology reconstruction, it coordinates neighborhood fusion and embedding learning using a shared structural reference. Competitive clustering performance is achieved on the DLPFC and human breast cancer dataset HBC, validating the effectiveness of the proposed stGDA in identifying cortical structures and cancer subregions.

## 2. Geometry-Aware Dual-Stage Self-Supervised Learning with a Unified Objective and Cross-Level Filtering

- Authors: Mohamed Mahmoud Amar, Nairouz Mrabah, Mohamed Bouguessa, Abdoulaye Banire Diallo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.9395028430175367
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.42424v1
- PDF: https://arxiv.org/pdf/2612.42424v1
- Local PDF: pdf/2026-12-30_02_Geometry-Aware Dual-Stage Self-Supervised Learning with a Unified Objective and Cross-Level Filtering.pdf

Graph self-supervised learning (GSSL) has become a key strategy for exploiting graph structure and semantics without relying on costly annotations. Current approaches can be classified into four levels of granularity: node, proximity, cluster, and graph. However, GSSL methods vary in objectives and augmentations across levels, tasks, and datasets, obscuring cross-level interactions. We introduce a unified contrastive objective, dubbed UniGSSL, instantiated at the four levels with a fixed augmentation pipeline across tasks, datasets, and levels. The unified contrastive loss enables a controlled study of dual-stage training where pretraining and finetuning occur at different levels. Our geometric study identifies abrupt changes in latent representations during naive level switching, reflected by the gap between linear and intrinsic dimensions (LID--ID). To mitigate this, we introduce a filter that uses low-dimensional spectral confidence to gradually partition nodes between source- and target-level losses. Across six benchmarks, the single-stage model (SS-UniGSSL) matches or surpasses state-of-the-art level-specific baselines, while the dual-stage model (DS-UniGSSL) further improves downstream performance. Finally, DSF-UniGSSL, the filtered dual-stage model, achieves strong overall performance and generally smoother LID--ID transitions, supporting the effectiveness of the pretraining-filtering-finetuning paradigm. The implementation is available for reproducibility at https://github.com/MMAMAR/DSF-UniGSSL.

## 3. Models and Their Worlds: Representation, Generation, and Biological Discovery

- Authors: Andreas Bjerregaard
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.LG, cs.CL, q-bio.GN
- Relevance: 3.635841292270465
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43757v1
- PDF: https://arxiv.org/pdf/2612.43757v1
- Local PDF: pdf/2026-12-30_03_Models and Their Worlds_ Representation, Generation, and Biological Discovery.pdf

When we fit a model to data, we build a mathematical world: a space of possible observations and the relationships between them. This thesis is about both building such worlds and using them to study biology.
  The first part concerns how models represent and generate data. Because latent geometry shapes the patterns a model can express, we develop a method for learning representations directly on chosen manifolds. For genomic sequences, we design attention mechanisms that let long DNA queries draw on aligned relatives across species. For discrete diffusion language models, we learn a lightweight joint distribution over missing tokens so parallel generation stays coherent in fewer steps, giving nearly a twofold speedup in practice.
  The second part uses trained models as scientific instruments. Following decoder gradients lets us trace gene-expression changes across cell states, embryonic development, and cancer survival risk, and we test whether the risk-linked genes hold up in independent patient cohorts. Finally, we benchmark genomic models on DNA design and find that accurate average predictions can mask weak performance on the cell-type differences and genetic interactions that design requires.

## 4. Context-aware hierarchical GNN with temporal-decay graph diffusion for dynamic graph anomaly detection

- Authors: Chunjing Xiao, Yunshu Zhang, Haoyuan Wang, Fei Xie, Jin Zhang, Chong Tang, Ying Ma
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-27
- DOI: 10.1016/j.neucom.2026.134902
- Categories: cs.LG, cs.SI
- Relevance: 3.556919016287337
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43697v1
- PDF: https://arxiv.org/pdf/2612.43697v1
- Local PDF: pdf/2026-12-30_04_Context-aware hierarchical GNN with temporal-decay graph diffusion for dynamic graph anomaly detection.pdf

Dynamic graph anomaly detection is crucial for identifying abnormal interactions in a wide range of real-world systems, such as social media, e-commerce, and cybersecurity. Existing methods commonly encode graph snapshots independently and subsequently aggregate their temporal representations, limiting their ability to preserve temporally relevant long-range evidence while explicitly capturing fine-grained structural evolution across snapshots. Moreover, directly extending the historical observation window may introduce irrelevant information and excessive computational cost. To address these challenges, we propose CHGNN, a Context-Aware Hierarchical Graph Neural Network that jointly captures long- and short-term dependencies for edge-level anomaly detection in dynamic graphs. For long-term modeling, CHGNN employs a temporal-decay graph diffusion strategy that assigns larger sampling budgets to recent snapshots and smaller budgets to distant ones, and then connects the sampled subgraphs through shared target nodes to construct a compact global graph. This design enables efficient cross-temporal information propagation while suppressing less relevant historical information. For short-term modeling, a context-aware hierarchical aggregation mechanism treats adjacent snapshots as contextual environments to encode fine-grained structural transitions, while attention-based propagation on the global graph captures long-term structural evolution. A learnable feature-wise gating module subsequently integrates the complementary short- and long-term representations for anomaly scoring. Experiments on five benchmark datasets against twelve representative baselines under three anomaly ratios show that CHGNN achieves the highest mean AUC across all evaluated settings. Ablation and sensitivity analyses further confirm its effectiveness and robustness.

## 5. Efficient Histopathology Representation Learning for Spatial Gene Expression Prediction

- Authors: Srihith Chennareddy, Alisa Yurovsky
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: q-bio.QM, cs.CV
- Relevance: 3.5505310654829336
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43776v1
- PDF: https://arxiv.org/pdf/2612.43776v1
- Local PDF: pdf/2026-12-30_05_Efficient Histopathology Representation Learning for Spatial Gene Expression Prediction.pdf

Spatial Transcriptomics (ST) enables spatially resolved molecular characterization of tissue but remain resource intensive compared to Hematoxylin and Eosin (H&E)-stained histology. Predicting spatial gene expression directly from Whole Slide Images (WSIs) offers a scalable alternative to molecular assays. However, existing models are computationally expensive and lack spatial context within the tumor microenvironment (TME). We propose ePathST, a lightweight model for Efficient Histopathology Representation Learning for Spatial Gene Expression Prediction. ePathST is a 3.39 million-parameter ConvNeXt V2-Atto student distilled from 1.1 billion-parameter H-Optimus-0 using patient-disjoint CPTAC WSIs across breast, colorectal, and kidney cancer cohorts. We created a scale-aware PNA-based graph neural network (GNN) that integrates local, mesoscopic, and macroscopic tissue context to predict spatial gene expression beyond patch-level morphology. Across HEST-1K, ePathST achieves an average Pearson correlation coefficient (PCC) of 0.3687, retaining almost 94% performance of billion-parameter state of the art pathology foundation models (PFMs) with 215x smaller parameter size and 533x less compute per WSI. Further, ePathST achieves a new compute-performance Pareto frontier. External evaluation on independent TCGA cohorts, comprising over 31 million tissue patches, demonstrated significant positive molecular correlations across the HVG50 genes, including CD3E in BRCA (rho = 0.47). Combined clinical and ePathST predicted gene expression risk scores were associated with COAD progression and KIRC mortality, providing spatial molecular features for prognostic modeling in precision oncology. Overall, ePathST provides an efficient and scalable model for gene expression prediction from routine histology with significantly fewer computational resources.

## 6. PolyGCL: Graph Contrastive Learning via Learnable Spectral Polynomial Filters

- Authors: Jingyu Chen, Runlin Lei, Zhewei Wei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.4872128651292797
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44376v1
- PDF: https://arxiv.org/pdf/2612.44376v1
- Local PDF: pdf/2026-12-30_06_PolyGCL_ Graph Contrastive Learning via Learnable Spectral Polynomial Filters.pdf

Recently, Graph Contrastive Learning (GCL) has achieved significantly superior performance in self-supervised graph representation learning. However, the existing GCL technique has inherent smooth characteristics because of its low-pass GNN encoder and objective based on homophily assumption, which poses a challenge when applied to heterophilic graphs. In supervised learning tasks, spectral GNNs with polynomial approximation excel in both homophilic and heterophilic settings by adaptively fitting graph filters of arbitrary shapes. Yet, their applications in unsupervised learning are rarely explored. Based on the above analysis, a natural question arises: \textit{Can we incorporate the excellent properties of spectral polynomial filters into graph contrastive learning?} In this paper, we address the question by studying the necessity of introducing high-pass information for heterophily from a spectral perspective. We propose \themodel, a GCL pipeline that utilizes polynomial filters to achieve contrastive learning between the low-pass and high-pass views. Specifically, \themodel utilizes polynomials with learnable filters to generate different spectral views and an objective that incorporates high-pass information through a linear combination. We theoretically prove that \themodel outperforms previous GCL paradigms when applied to graphs with varying levels of homophily. We conduct extensive experiments on both synthetic and real-world datasets, which demonstrate the promising performance of \themodel on homophilic and heterophilic graphs. Code is available at https://github.com/ChenJY-Count/PolyGCL

## 7. Beyond Discrete Samples: Embeddings as Geometric Lenses on High-Dimensional Data

- Authors: Xinyu Zhang, Klaus Mueller
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: cs.LG, cs.HC
- Relevance: 3.4557321590319443
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.42233v1
- PDF: https://arxiv.org/pdf/2612.42233v1
- Local PDF: pdf/2026-12-30_07_Beyond Discrete Samples_ Embeddings as Geometric Lenses on High-Dimensional Data.pdf

Low-dimensional embeddings provide a view of high-dimensional data, yet their scatter plots reveal only discrete sample positions. Even when these positions faithfully preserve sample relationships, the geometry surrounding and connecting them remains largely unseen. We address this geometric incompleteness by treating each embedding as a geometric lens on the data space. By differentiating, integrating and inverting its induced out-of-sample map, we unify the exploration of tangent spaces, paths, finite neighbourhoods and preimages. We introduce the flow layer, a finite indicatrix: the image of a finite neighbourhood beyond its first-order approximation, revealing nonlinear deformation and breaks of the map. Compared across embeddings of the same data, these readings show which observations persist across lenses and which depend on the choice of lens. We realize this framework in an interactive visual analytics system. Case studies in single-cell lineage tracing and intensive-care data illustrate how visually similar structures can arise from different geometric mechanisms and how different embeddings emphasize different aspects of the same data. Experiments on data with known geometry show what the readings capture. Across nine DR methods, the maps range from linear to discontinuous, and the share of a neighbourhood that a first-order reading describes spans three orders of magnitude. The underlying operations agree with pointwise evaluation of the map at a fraction of its cost.

## 8. Single-cell lineage prediction and cell-state transition marker discovery with the spatiotemporal dynamic deep learning framework scLineagePred

- Authors: Hongye Wang, Zeyu Tang, Liying Wang, Jiayuan Zhong, Rui Liu
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-28
- DOI: https://doi.org/10.1101/gr.282468.126
- Categories: Single-cell and spatial transcriptomics, Gene Regulatory Network Analysis, Developmental Biology and Gene Regulation
- Relevance: 3.2538143259511108
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282468.126
- PDF: Unavailable
- Local PDF: Not downloaded

Single-cell RNA sequencing and lineage tracing have revealed rich spatiotemporal gene expression dynamics during development and disease progression. However, experimental clonal annotations are often incomplete or unavailable in time-resolved single-cell data sets. Here, we introduce scLineagePred, a spatiotemporal dynamical deep learning framework for predicting cell lineage progression from single-cell data with incomplete clonal annotations. scLineagePred first employs a dynamic optimal transport strategy to reconstruct continuous pseudoclonal trajectories from single-cell data lacking explicit clonal labels. It then uses a spatiotemporal dynamical deep learning model to infer cell lineage progression from locally observed trajectory prefixes, enabling cell fate prediction using only cells observed up to the prediction point. Furthermore, perturbation of the learned latent dynamics enables prioritization of candidate cell-state transition markers and pathways associated with lineage divergence and terminal stabilization. Applications to five real-world single-cell data sets demonstrate that scLineagePred provides a unified and powerful framework for reconstructing dynamic pseudoclonal developmental trajectories, predicting early cell fate specifications, recovering terminal transcriptional programs, and prioritizing biologically interpretable markers associated with cell type or cell-state transitions, while achieving higher accuracy than existing methods.

## 9. Programmatic Reasoning with Structural Schema: A Unified Framework for Multi-Table Inference

- Authors: Jialin Chen, Brandon A. Mayer, Mikhail Galkin, Sami Abu-El-Haija, Rex Ying, Bryan Perozzi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.235157050407866
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44086v1
- PDF: https://arxiv.org/pdf/2612.44086v1
- Local PDF: pdf/2026-12-30_09_Programmatic Reasoning with Structural Schema_ A Unified Framework for Multi-Table Inference.pdf

Large language models (LLMs) have shown strong performance in single-table reasoning but struggle to generalize to multi-table scenarios due to schema heterogeneity, long input contexts, and the lack of structural awareness. We introduce StrucTab-R1, a schema-centric reasoning framework that decouples relational reasoning from raw data exposure. Our approach encodes relational databases as heterogeneous schema graphs, where tables, columns, and foreign-key constraints form distinct node and edge types, and employs a heterogeneous graph encoder with question-conditioned cross-attention pooling to distill compact, semantically grounded schema tokens. Rather than serializing table rows into the context, the LLM plans over the schema representation and emits a Chain-of-Execution: an executable reasoning trace that first identifies the relevant schema subgraph and then performs a sequence of composable tool-function calls (e.g., filter, join, aggregate). These calls are executed externally, with compact observations returned to support subsequent reasoning steps. This design confines the model's attention to relevant subgraphs, mitigating hallucinations in multi-hop join reasoning. To further improve reliability, we train the model with supervised traces followed by structure-aware reinforcement learning, where the reward jointly optimizes answer correctness, schema-region precision, and execution consistency. Experiments on single-table and multi-table benchmarks show that StrucTab-R1 improves execution accuracy over strong general-purpose and table-specialized LLMs and remains effective on large-schema settings where raw-context baselines fail.

## 10. RefineICL-2: Thinking in Two Spaces

- Authors: Tian Zhou, Beverly Jin, Linxiao Yang, Xue Wang, Wenwei Wang, Bingqing Peng, Mengni Ye, Jinjie Gu, Liang Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.2101465784249084
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44248v1
- PDF: https://arxiv.org/pdf/2612.44248v1
- Local PDF: pdf/2026-12-30_10_RefineICL-2_ Thinking in Two Spaces.pdf

A tabular foundation model can view the same feature in its original units or as a percentile. When these views disagree, which should it trust? When they agree and still fail, what did they miss? We introduce RefineICL-2, a general-purpose tabular foundation model for classification and regression. Its Thinking policy learns from the frozen model's errors on held-out training examples through recursive Fourier feature generation in two spaces. In prediction space, it learns how much to trust each view. In representation space, it changes how the model attends to labeled examples, enabling it to correct errors shared across views. We further introduce paired transfer to efficiently extend adaptation to large ensembles. Across TabArena and BeyondArena, RefineICL-2-Thinking outperforms all open-source baselines on three of four tasks. We release the complete Thinking policy and model weights, a first among the Thinking systems evaluated here. https://huggingface.co/inclusionAI/LingSante-Pulse-RefineICL-2

## 11. Beyond Instruction or Scene: Complementary Guidance for Training-Free Visual Token Selection in 3D MLLMs

- Authors: Yuhui Lin, Siyue Yu, Guangliang Cheng, Jimin Xiao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.161529659204747
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43223v1
- PDF: https://arxiv.org/pdf/2612.43223v1
- Local PDF: pdf/2026-12-30_11_Beyond Instruction or Scene_ Complementary Guidance for Training-Free Visual Token Selection in 3D MLLMs.pdf

Scene-level 3D multimodal large language models (3D MLLMs) provide strong scene understanding and spatial reasoning capabilities, but their inference efficiency is limited by numerous object-level visual tokens in complex 3D scenes. Existing training-free visual token pruning methods rely on either instruction semantics or scene structure, which may discard essential structural context or task-relevant objects, respectively. To address this issue, we propose Complementary Selector (CoSelector), a training-free instruction and scene joint guidance strategy for efficient visual token selection in scene-level 3D MLLMs. CoSelector jointly models instruction-to-visual semantic similarity and inter-visual structural similarity to measure task relevance and structural importance, respectively. CoSelector progressively selects a compact subset of object-level visual tokens through greedy search and dynamically balances the marginal gains from instruction semantics and scene structure according to their discriminability and magnitude. Consequently, CoSelector preserves instruction-relevant targets together with background context, spatial references, and relational cues while substantially reducing LLM inference overhead. Extensive experiments on five 3D vision-language benchmarks demonstrate that CoSelector outperforms existing training-free visual token pruning methods, even at a 90\% pruning ratio.

## 12. CSG-BERT: A Contrastive Signed Graph Diffusion Network with DNABERT Sequence Embeddings for Predicting Crop Gene-Phenotype Associations

- Authors: Xin Yang, Ye Yuan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.1421820896345736
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44193v1
- PDF: https://arxiv.org/pdf/2612.44193v1
- Local PDF: pdf/2026-12-30_12_CSG-BERT_ A Contrastive Signed Graph Diffusion Network with DNABERT Sequence Embeddings for Predicting Crop Gene-Phenoty.pdf

Predicting gene-phenotype association direction can prioritize candidates for crop improvement. We present CSG-BERT, a framework that integrates DNA sequence representations with contrastive learning on signed graphs. Its feature branch uses frozen DNABERT-2 embeddings to encode sequence information, while its contrastive design combines a nonlinear inter-view projection head with a sign-aware objective. Signed diffusion and stochastic edge removal generate complementary graph views, and separate positive and negative encoders preserve association direction. The classifier learns from signed observations and sampled unobserved pairs. Evaluation on held-out signed pairs reports AUC and binary, micro-, and macro-F1. The reported CSG-BERT configurations achieve AUC values of 0.8035 on cotton and 0.6973 on rapeseed. Configuration comparisons describe the recorded results of sequence-feature and projection-head variants.

## 13. SolidGeoGen: Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation

- Authors: Peijie Wang, Ming-Liang Zhang, Yinggao Wang, Jun Cao, Zhong-Zhi Li, Pi Bu, Hongda Sun, Houwen Peng, Fei Yin, Cheng-Lin Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.099399963336679
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45237v1
- PDF: https://arxiv.org/pdf/2612.45237v1
- Local PDF: pdf/2026-12-30_13_SolidGeoGen_ Advancing Multimodal Solid-Geometry and Spatial Reasoning through Verifiable Symbolic Generation.pdf

Solid geometry requires multimodal large language models (MLLMs) to jointly interpret 3D structures and perform mathematical and spatial reasoning, yet high-quality data with aligned diagrams and verifiable solutions remains scarce. Existing data-generation methods focus primarily on plane geometry, while solid-geometry problem generation remains limited in both diversity and reliability. We present SolidGeoGen, a symbolic framework for generating diverse solid-geometry problems with aligned diagrams, formal representations, and verifiable reasoning traces. This design ensures high-quality, internally consistent data for both training and evaluation. Building on SolidGeoGen, we construct S$^2$Bench, a Solid-Spatial Benchmark comprising 2,000 problems across ten solid-geometry and spatial-reasoning tasks. We further build S$^2$Train, a training corpus containing 10,000 examples. Leveraging S$^2$Train, we propose VISTA, a Visual-structure-Informed and Symbolic-Trace-Assisted training framework. Extensive evaluation highlights the difficulty of S$^2$Bench: all evaluated open-source MLLMs achieve below 30% average accuracy, while even the strongest proprietary model reaches only 67.2%. VISTA substantially improves accuracy on S$^2$Bench at both 9B and 27B scales, while achieving consistent gains on external benchmarks for multimodal math reasoning and spatial intelligence. These results demonstrate that symbolic generation can provide scalable and reliable supervision for advancing complex multimodal reasoning in MLLMs.

## 14. Measuring molecular recoverability in pathology foundation models

- Authors: Sagnik Bhadury, Reva Kulkarni, Arvind Rao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-27
- DOI: Unavailable
- Categories: q-bio.QM, cs.CV, cs.LG
- Relevance: 3.091987471340827
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43722v1
- PDF: https://arxiv.org/pdf/2612.43722v1
- Local PDF: pdf/2026-12-30_14_Measuring molecular recoverability in pathology foundation models.pdf

Benchmarks compare pathology foundation models by the performance of classifiers trained on their embeddings. We introduce PathMI, a sparsity-adaptive, marginal-likelihood-based framework for operational measurement of molecular recoverability in specified pathology representations. We distinguish represented, incremental and usable recoverability, reporting permutation calibration, numerical reproducibility, patient-level uncertainty and patient-held-out evaluation. Across 693 TCGA patients, three molecular states, four models and 192 configurations, measured recoverability varies with the analytical representation, and many model contrasts are small relative to measurement variability. Recoverability Records document the measurement protocol, evidence status and sampling sensitivity; nine of twelve meet the operational resolution criterion. Simulations show that positive pooled recoverability can coexist with absent information in a subgroup. For linear mean-pooled representations, the fitted patient-level logit decomposes exactly into tile-level contributions, enabling visualization of model-associated evidence.

## 15. Generalization through Bayesian Prediction in Diffusion Models

- Authors: Tomoei Takahashi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG, cond-mat.dis-nn
- Relevance: 3.0785048468286105
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.45077v1
- PDF: https://arxiv.org/pdf/2612.45077v1
- Local PDF: pdf/2026-12-30_15_Generalization through Bayesian Prediction in Diffusion Models.pdf

Why diffusion models generalize from limited data is an intriguing and fundamental question in machine learning and in the statistical mechanical analysis of generative models. Recent analyses have identified conditions that favor generalization, including early stopping and low model complexity. Yet the underlying mechanism remains unclear. We propose that by implicitly learning the Bayesian predictive distribution, diffusion models can approach the true distribution even with relatively few training examples. We recast diffusion models in a Bayesian framework and use the replica method to derive the Bayes generalization loss analytically. Our calculation accounts for correlations between all pairs of time steps in the reverse diffusion process. We compare the model distribution, the Bayesian predictive distribution at the temperature that minimizes this loss, and the true distribution. We measure their pairwise distances using the root mean square of one-dimensional 2-Wasserstein distances along the principal axes of the training data. This measure satisfies the triangle inequality. During training, the model distribution approaches the Bayesian predictive distribution more rapidly than it approaches the true distribution. By closely approximating the predictive distribution, the model ultimately approaches the true distribution as well and thus generalizes. These findings suggest that learning the score field of the training data at multiple noise levels in a single run implicitly captures information about fluctuations across repeated training runs and thereby contributes to generalization.

## 16. Energy-Based Models: A Tutorial from Hopfield Networks to Joint-Embedding Predictive Architectures

- Authors: Md Mehedi Hasan, Mehmet Engin Tozal
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.0675652309141945
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41656v1
- PDF: https://arxiv.org/pdf/2612.41656v1
- Local PDF: pdf/2026-12-30_16_Energy-Based Models_ A Tutorial from Hopfield Networks to Joint-Embedding Predictive Architectures.pdf

An energy-based model assigns a scalar energy to every configuration, with low energy for plausible ones. Energies can rank configurations and guide a search, and exponentiating and normalizing an energy gives probabilities, although the normalizing constant is intractable for most neural energies. This tutorial is for readers who know calculus and probability but have not studied these models. We separate four model objects from the methods that train them and cover four training routes, with worked examples and common pitfalls. We grade each link to diffusion models and self-supervised learning as an identity, a special case, or an analogy, so that a reader can tell which results carry over, and we state InfoNCE as ranking noise-contrastive estimation under explicit conditions. An experiment in two dimensions, where densities can be computed on a grid, shows that a short sampling chain can match the data while the density of the same energy does not. The tutorial closes with starting points for practice and eight open problems.

## 17. Large language models as knowledge-guided optimizers for interpretable small-sample tabular learning

- Authors: Xinzhe Peng, Jielin Li, Kun Feng, Mengyuan Zhao, Jijun Tang, Xueying Zhan, Zhao Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: cs.LG, q-bio.QM
- Relevance: 3.064306162460176
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.42039v1
- PDF: https://arxiv.org/pdf/2612.42039v1
- Local PDF: pdf/2026-12-30_17_Large language models as knowledge-guided optimizers for interpretable small-sample tabular learning.pdf

Learning reliable predictive models from limited tabular data remains challenging, particularly in biomedicine. Whereas conventional algorithms rely primarily on empirical observations, large language models (LLMs) possess extensive pretrained domain knowledge. Here we present MetaFit, an agentic learning framework that integrates pretrained knowledge with empirical evidence to construct and optimize decision trees. MetaFit elicits domain knowledge from task metadata and iteratively refines trees through empirical feedback, yielding interpretable models requiring no LLM at inference. Across nine classification tasks, MetaFit improves macro-F1 by 8.0% on average with 60-100 labelled samples and outperforms XGBoost by 3.5% using 40% fewer samples. Replacing a 4-billion-parameter LLM with a 1.6-trillion-parameter model improves performance by 16.2%. We further introduce TreeDiff for decomposing empirical risk differences between trees and release both methods as an open-source Python library. MetaFit offers a complementary learning paradigm for scientific domains where labelled data are scarce and interpretability is essential.

## 18. TableOrder: Rethinking Cell Ordering for Table Understanding in Large Language Models

- Authors: Yujie Tian, Kun Zhang, Yuxuan Zhang, Qiuyu Li, Le Wu, Richang Hong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: 10.1145/3862868.3871194
- Categories: cs.CL, cs.AI
- Relevance: 3.0534684413209874
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44254v1
- PDF: https://arxiv.org/pdf/2612.44254v1
- Local PDF: pdf/2026-12-30_18_TableOrder_ Rethinking Cell Ordering for Table Understanding in Large Language Models.pdf

Tables organize information through two-dimensional row-column structures, whereas large language models (LLMs) process one-dimensional token sequences. Existing table understanding methods typically linearize tables using predefined serialization strategies. However, direct full-table serialization may disperse structurally related cells and their headers across long sequences, while a single fixed cell order may fail to generalize across tables with diverse structures. We conduct controlled experiments with five representative ordering strategies across five table spatial reasoning tasks. Cell order substantially affects model performance. Different tasks exhibit distinct order preferences, and no single traversal order consistently performs best. Motivated by these findings, we propose TableOrder, a unified framework that preserves local table structures and constructs input-adaptive cell-order representations. Specifically, TableOrder first introduces Structure-Preserving Table Blocking (SPTB), which organizes long tables into header-aware local blocks, bringing structurally related cells and their corresponding headers into more explicit local contexts. Based on SPTB, TableOrder develops Sparse Order Fusion Attention (SOFA), a shared-and-routed order selection mechanism that adaptively combines multiple traversal orders to learn data-specific cell order patterns. In addition, TableOrder adopts a two-stage learning strategy that first builds a stable table-understanding prior with a fixed cell order and then activates SOFA for adaptive exploration. Experiments on four public datasets with three LLM backbones demonstrate the effectiveness of TableOrder over fixed serialization strategies across multiple table understanding tasks. With MiniCPM as the backbone, TableOrder achieves an average performance improvement of 4.02% across all evaluated datasets.

## 19. OpenFuse: An Extensible, Zero-Retraining Framework for Pathology Foundation Model Fusion

- Authors: Shiquan Ai, Jun Shi, Hexiang Mao, Wenhua Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-27
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.0297263009266806
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43182v1
- PDF: https://arxiv.org/pdf/2612.43182v1
- Local PDF: pdf/2026-12-30_19_OpenFuse_ An Extensible, Zero-Retraining Framework for Pathology Foundation Model Fusion.pdf

Pathology foundation models (PFMs) are evolv-ing rapidly, yet diverse pre-training paradigmsand datasets yield complementary representa-tions with no single model dominating all tasks-motivating extensible multi-PFM fusion. However, existing fusion frameworks rely on fixed,model-specific projections, requiring architec-tural changes and costly retraining to incorpo-rate emerging PFMs. Directly inserting unseenPFMs also degrades performance due to cross-space misalignment, while indiscriminately aggregating raw features compounds model-specific noise and artifacts. To address these challenges, we propose OpenFuse, a zero-retraining, plug-and-play multi-PFM fusion framework with three core components: (1) a weight-shared, dimension-agnostic SequenceEncoder that maps arbitrary-dimensional embeddings into a unified space; (2)a Translator that aligns unseen PFM features in to the base fusion space without retraining; and(3) a Common-Unique disentanglement mechanism that absorbs model-specific noise into a training-only Unique branch discarded at inference. Across five computational pathology bench-marks, OpenFuse consistently outperforms existing baselines in the closed-set setting. More importantly, when plugging in three unseen PFMs with frozen fusion weights and zero retraining,OpenFuse further improves average ACC by 1.79pp (to 73.30%) and Macro-F1 by 1.66 pp (to65.30%), demonstrating efficient extensibility in the rapidly evolving PFM ecosystem.

## 20. The Speed--Accuracy--Diversity Trilemma in Diffusion Language Models

- Authors: Rongyao Cai, Tian Zhou, Linxiao Yang, Wenwei Wang, Bingqing Peng, Kexin Zhang, Hang Yu, Liang Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.027708546457746
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41707v1
- PDF: https://arxiv.org/pdf/2612.41707v1
- Local PDF: pdf/2026-12-30_20_The Speed--Accuracy--Diversity Trilemma in Diffusion Language Models.pdf

Discrete diffusion language models (dLLMs) decode tokens in parallel, but lose accuracy under few-step generation. Recent reinforcement learning (RL) and self-distillation recover strong parallel accuracy. We uncover a sharp cross-decoding reversal: under sequential decoding, post-trained models lose distinct solutions and trail base models at large budgets. We provide the first formal proof of a Speed-Accuracy-Diversity Trilemma in factorized dLLMs. Independent parallel sampling makes competing solutions collide, yielding a closed-form capacity inequality linking speed, accuracy, diversity, and coordination. This bound unifies diverse phenomena, explaining sequential reversal and why KL anchoring preserves diversity at the cost of collisions. We introduce a pass-rate-free coverage metric cDV@m and evaluate ten checkpoints plus controlled code and math runs. Both unregularized RL and entropy-penalized self-distillation raise single-shot Pass@1 by pruning diversity, cutting cDV@m by up to 57.5%. To break this barrier without pruning, our bound yields two criteria: architectural cross-token coordination, or establishing conditional independence before parallel unmasking. To realize the latter on frozen bases, we propose training-free serial-early parallel-terminal (SE-PT) scheduling and online entropy-gated H-Gated. With explicit boundaries across six code models, SE-PT recovers 76.5%-92.1% of the parallel-sequential gap. In free generation on DiffuCoder-7B, H-Gated reaches near-sequential accuracy at 1.61x speedup with 95% base diversity.

## 21. ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation

- Authors: Jiarun Liu, Yutang Ge, Xueqing Chen, Changhao Nai, Boxiao Wang, Zhaoran Feng, Yaning Cui, Hanzheng Li, Peng Jin, Fanjie Xu, Xiaohong Ji, Tianci Yangfeng, Junjie Wang, Yongqi Jin, Zheng Zhang, Hongshuai Wang, Muhao Ge, Dongxu Cui, Qi Wen, Zexu Xiao, Kun Liu, Jiankun Wang, Jinbo Hu, Wenbo Shen, Baoshuo Jia, Ye Li, Ruoxue Liao, Linfeng Zhang, Weinan E, Guojiang Zhao, Zhifeng Gao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.0243861979789353
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44685v1
- PDF: https://arxiv.org/pdf/2612.44685v1
- Local PDF: pdf/2026-12-30_21_ShiftMind_ Dual-System Reinforcement Learning for NMR Structure Elucidation.pdf

A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We introduce dual-system reinforcement learning (RL) and use it to train ShiftMind, an agent that infers molecular structures from nuclear magnetic resonance (NMR) spectra. A frozen specialist (System 1) proposes candidates, which a reasoning language model (System 2) verifies and revises using chemical knowledge acquired during pretraining. A dual reward credits correct identifications and gives a bonus for recovering the answer when every call to System 1 ranks another molecule first. From 400613 molecular records we construct 23808 bilingual question pairs, grouped by available evidence to define a curriculum for mixed RL. Alignment RL then teaches the agent to request missing evidence and explain its ranking. We also study world modeling and on-policy distillation. ShiftMind-176B combines a looped Transformer with recursive self-improvement at inference time. Built on Flash Next with 6B active backbone parameters per token, it leads both benchmarks with Top-1 accuracies of 91.41% on Spectune-524 and 90.20% on FairNMR-500 with formula (90.82% overall). On Spectune-524, its Top-1 accuracy exceeds the specialist's top-20 coverage by 4.01 percentage points. These results suggest that agents can help chemists recover overlooked structures, raising the question of whether similar gains are possible beyond NMR.

## 22. 3DPoV: Improving 3D understanding via Patch Ordering on Videos

- Authors: Ioana Simion, Mohammadreza Salehi, Shashanka Venkataramanan, Cees G. M. Snoek, Yuki M Asano
- Source: arxiv
- Venue type: preprint
- Journal: Proceedings of the 43rd International Conference on Machine Learning, PMLR 306:113231-113256, 2026
- Publication status: preprint
- Publication date: 2026-12-27
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.0201889631392396
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43730v1
- PDF: https://arxiv.org/pdf/2612.43730v1
- Local PDF: pdf/2026-12-30_22_3DPoV_ Improving 3D understanding via Patch Ordering on Videos.pdf

Visual foundation models have achieved remarkable progress in scale and versatility, yet understanding the 3D world remains a fundamental challenge. While 2D images contain cues about 3D structure that humans readily interpret, deep models often fail to exploit them, underperforming on tasks such as multiview semantic consistency--crucial for applications including robotics and autonomous driving. We propose a self-supervised approach to enhance the 3D understanding of vision foundation models by (i) introducing a temporal nearest-neighbor consistency loss that finds corresponding points across video frames and enforces consistency between their nearest neighbors, (ii) incorporating reference-guided ordering that requires patch-level features to be not only expressive but also consistently aligned, and (iii) constructing a mixture of video datasets tailored to these objectives, thereby leveraging rich 3D information. Our method, 3DPoV, achieves state-of-the-art performance in keypoint matching under viewpoint variation, as well as in depth and surface normal estimation, and consistently improves a diverse set of backbones, including DINOv3. Code is available at https://github.com/Ioana-Simion/3DPoV.

## 23. Predicting cell type–specific coverage profiles from DNA sequence

- Authors: Johannes Linder, Han Yuan, David R. Kelley
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-28
- DOI: https://doi.org/10.1101/gr.281028.125
- Categories: RNA Research and Splicing, Single-cell and spatial transcriptomics, Genomics and Rare Diseases
- Relevance: 3.002330360086225
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.281028.125
- PDF: https://www.biorxiv.org/content/biorxiv/early/2025/06/11/2025.06.10.658961.full.pdf
- Local PDF: Not downloaded

Predicting RNA-seq expression profiles directly from DNA sequence provides a powerful approach for universal variant effect prediction, enabling researchers to score variants that affect total gene expression and relative isoform abundances. While these models can be repurposed for new prediction tasks through transfer learning, current base models train primarily on bulk RNA-seq profiles derived from tissues and cell lines, overlooking the wealth of single-cell 3′-seq data that capture cell type–specific gene regulation. Here, we extend the capabilities of our recently developed Borzoi model by training on single-cell 3′-seq expression profiles from the Tabula Sapiens, Tabula Muris, and the Adult Brain Atlas, aggregated by cell type. This new model, Borzoi Prime, enables accurate variant interpretation across diverse cells, spanning erythrocytes to microglia, and performs well in new cellular contexts with fine-tuning. Incorporating 3′-seq profiles also improves the model’s ability to predict cell- and tissue-specific alternative polyadenylation, even in the original bulk RNA-seq data. Through UTR-wide simulation and mutagenesis experiments of alternatively polyadenylated genes, we reveal determinants of cell type–specific 3′ UTR regulation learned by the model. This cell type–resolved approach opens new possibilities for understanding genetic variant effects via multiple layers of regulation in specific cellular contexts.

## 24. OrgLaw: Bridging Organizational Topology and Context Representation via Scaling Laws

- Authors: Yuzhou Chen, Yifan Zhu, Yan Wang, Yu Mi, Xuekun Zhang, Runze Jiang, Shuaike Dong, Licheng Pan, Bingyu Zhu, Longtao Huang, Zhixuan Chu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.9996440030455993
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44876v1
- PDF: https://arxiv.org/pdf/2612.44876v1
- Local PDF: pdf/2026-12-30_24_OrgLaw_ Bridging Organizational Topology and Context Representation via Scaling Laws.pdf

Organizational contexts for large language model agents span heterogeneous sources, intricate role and access structures, and multi-domain tasks, yet existing long-context methods treat context as flat token sequences and overlook how organizational and task structure shape performance and cost. To study this systematically, we build OrgGrid, a controlled benchmark covering 84 organizational worlds, 2,688 tasks, and five context representations, and evaluate ten models to derive OrgLaw, empirical scaling laws for organizational context. We show that both task success and execution cost are closely governed by measurable organizational context dimensions, with regression scaling models achieving an average $R^2 = 0.842$ for success and $R^2 = 0.993$ for cost across six diverse models, while no single representation is universally optimal across regimes. Guided by OrgLaw, condition-aware selection identifies the optimal representation in 85% of unseen regimes, improving success by +3.45 percentage points over raw context on average across six models while outperforming even the per-model best fixed representation at lower token cost, with up to 30.9% token savings on our primary backbone.

## 25. Reaction machines: universality, memory and complexity of biomolecular computation

- Authors: Corentin Briat
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: q-bio.MN, cs.CC, cs.ET, math.DS, q-bio.QM
- Relevance: 2.982281160459906
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.42287v1
- PDF: https://arxiv.org/pdf/2612.42287v1
- Local PDF: pdf/2026-12-30_25_Reaction machines_ universality, memory and complexity of biomolecular computation.pdf

Cells continuously compute on signals from their environment. Which computations can biochemical reaction networks perform, and at what cost? We introduce reaction machines, a mathematical framework for studying computation in living cells. We prove a universality theorem for mass-action networks with at most bimolecular reactions. For any uniformly positive operator with fading memory and any prescribed accuracy, we construct a network in which the input modulates a single synthesis reaction. After a common transient, the deterministic concentration of one output species tracks the target to that accuracy for every input satisfying prescribed bounds on magnitude and rate of change. We quantify single-cell errors over finite observation intervals. We identify mechanisms of persistent memory and limitations on what simpler networks can compute. We quantify the costs of computation in molecules, reaction events, time, energy and cells. These results lay the foundations for a theory of computability and complexity in living cells.

## 26. Structured Voxel Diffusion for 3D Generation

- Authors: Yizhao Xu, Hongyuan Zhu, Diedong Feng, Caiyun Liu, Keyu Chen, Tianfu Wang, Zechen Li, Sicheng Xu, Jiaolong Yang, Nicholas Jing Yuan, Shengli Sun, Qi Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-25
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.975059171305854
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41992v1
- PDF: https://arxiv.org/pdf/2612.41992v1
- Local PDF: pdf/2026-12-30_26_Structured Voxel Diffusion for 3D Generation.pdf

Recent 3D generative models often rely on multiview intermediates or learned latent representations, separating the generated variables from the final geometry. We introduce GRAVER, an image-conditioned framework that combines compact latent modeling of coarse structure with direct generation of fine geometry in an explicit sparse representation. Direct high-resolution geometric generation is challenging because volumetric cost grows cubically while the surface signal is highly sparse. GRAVER addresses this challenge with a staged block-UDF formulation that predicts (i) active blocks on a global grid, (ii) local surface-support masks within those blocks, and (iii) fine unsigned distance values only near the predicted support. The first two stages organize sparse structure, whereas the final stage predicts explicit UDF values without a geometry autoencoder. This decomposition concentrates computation near surfaces, accommodates open and non-watertight geometry, and reconstructs meshes through sparse marching cubes. The same spatially indexed representation also enables native local editing by preserving selected support and UDF values, and supports a preliminary adaptation to blockwise PBR prediction. Experiments show competitive image-shape alignment, validate the support-conditioned fine-UDF design, and demonstrate strong preservation of fixed regions during editing.

## 27. CANest: Converting a Dense LLM into a Prefix-Nested Backbone for Multi-Budget Adaptive Inference

- Authors: Yanqi Zhang, Xindian Ma, Peng Zhang, Yangang Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-26
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9738871464767396
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.42694v1
- PDF: https://arxiv.org/pdf/2612.42694v1
- Local PDF: pdf/2026-12-30_27_CANest_ Converting a Dense LLM into a Prefix-Nested Backbone for Multi-Budget Adaptive Inference.pdf

Large language models (LLMs) achieve strong performance but remain expensive to deploy across devices with different compute and memory budgets. Dense-to-Mixture-of-Experts (MoE) conversion enables adaptive inference by reorganizing a pre-trained dense model into dynamically selected experts. However, existing conversion methods produce irregular, non-nested active sets that fragment execution and key/value (K/V) caching. Efficient adaptive inference therefore depends on the structure of the active set, not just its size. We propose Computation-Adaptive Nesting (CANest), a lightweight post-training framework that converts a dense LLM into a single shared prefix-nested backbone for multi-budget inference. To build this backbone, CANest reorders feed-forward network (FFN) channels and aligned attention groups using prefix-conditioned gain so that one ordering serves all widths, and repairs smaller prefixes via conflict-aware low-rank updates that preserve full-width fidelity. For each target budget, it pairs a learned, input-independent layer-wise attention schedule for compact K/V caching with token-adaptive FFN routing over contiguous prefix slices. Across LLaMA-2, LLaMA-3, and Qwen-2.5, CANest improves five-task average accuracy over LoRA-repaired dense-to-MoE baselines by up to 5.2 points. Relative to dense LLaMA-3 8B, it achieves up to $1.48\times$/$1.74\times$ forward throughput and cuts K/V-cache memory to 60%/52% at the 60%/50% budgets, while speeding up 50%-budget single-request decoding by $1.41$-$1.44\times$ across 2K-8K contexts.

## 28. Transformer-based Hi-C upscaling reveals 3D genome structure at low-resolution sequencing

- Authors: Chong Li, Mohammad Erfan Mowlaei, Lingbin Ni, HGSVC Functional Analysis Working Group, Vincenzo Carnevale, Sudhir Kumar, Mark J. P. Chaisson, Evan E. Eichler, Xinghua Mindy Shi
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-28
- DOI: https://doi.org/10.1101/gr.281939.126
- Categories: Genomics and Chromatin Dynamics, Genomic variations and chromosomal abnormalities, Protein Structure and Dynamics
- Relevance: 2.9628005132548356
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.281939.126
- PDF: Unavailable
- Local PDF: Not downloaded

High-throughput chromosome conformation capture sequencing (Hi-C) is a key technology for studying the three-dimensional (3D) structure of genomes and chromatin folding. Hi-C data reveal underlying patterns of genome organization, such as topologically associating domains (TADs) and chromatin loops, with critical roles in transcriptional regulation and disease etiology and progression. However, the low sequencing depth of existing Hi-C data often hinders robust and reliable inference of 3D structures, resulting in limited capabilities to investigate the impact of 3D genome organization. Hence, we propose TRUHiC, a new computational method that leverages recent state-of-the-art deep generative modeling to augment low-resolution Hi-C data for the characterization of 3D chromatin structures. Applied to low-coverage Hi-C data from the GM12329 cell line, NA19317 cell line, and an independently generated ultra-high-resolution data set from the same individual, as well as additional human and mouse data sets, TRUHiC consistently improves the 3D genome structure characterization resulting from these Hi-C data, facilitating more reliable identification of TADs and loops across diverse cell lines and species. We further present a pretrained TRUHiC-LCL model for human lymphoblastoid cell lines (LCLs) that can be adaptable and transferable to improve chromatin characterization and understand the underlying mechanisms of 3D genome organization of various cell lines, tissues, and species.

## 29. YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention

- Authors: YuLan Hybrid Team
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-27
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.9592346518919332
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.43935v1
- PDF: https://arxiv.org/pdf/2612.43935v1
- Local PDF: pdf/2026-12-30_29_YuLan-Hybrid_ A MoE Language Model with Hybrid Linear and Sparse Attention.pdf

Pre-training large language models (LLMs) remains computationally demanding, posing significant barriers to research groups with limited access to large-scale computing infrastructure. In this report, we present YuLan-Hybrid, a 34B-parameter Mixture-of-Experts (MoE) language model with 2B activated parameters per token, developed under constrained computational resources. YuLan-Hybrid integrates linear and sparse attention mechanisms to improve the computational efficiency of long-context modeling and supports context lengths of up to 512K tokens. To reduce computational costs, we progressively transform our previously developed 2.42B-parameter dense model, YuLan-Mini, into the target hybrid architecture through three major stages: linear attention conversion, MoE upcycling, and sparse attention conversion, involving approximately 1T additional training tokens in total. Throughout this process, despite severe computational constraints, we systematically explore architectural variants, data curation strategies, and training optimizations, while developing and optimizing our training infrastructure across both GPUs and NPUs. Extensive evaluations of both the base and instructed models show that YuLan-Hybrid is competitive on selected mathematical and coding benchmarks and achieves strong results on the evaluated agentic benchmarks. Related resources will be released at https://github.com/RUCAIBox/YuLan-Hybrid.

## 30. ZYMA: falsification-driven self-evolving modeling across multi-scale biocatalysis

- Authors: Yu Wang, Hao Li, Gongbo Zhang, Jingjie Zhang, Liuzhenghao Lv, Shenyao Peng, Yutian Liu, Li Yuan, Yuyang Liu, Yonghong Tian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-28
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.95320682456563
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.44748v1
- PDF: https://arxiv.org/pdf/2612.44748v1
- Local PDF: pdf/2026-12-30_30_ZYMA_ falsification-driven self-evolving modeling across multi-scale biocatalysis.pdf

Self-evolving AI agents are reshaping scientific discovery by automating hypothesis generation, code synthesis and experimentation, yet remain largely confined to domains with deterministic verifiers or static tool orchestration. Enzymatic catalysis poses a harder frontier, spanning twelve orders of magnitude from sub-angstrom electron rearrangements and mutant kinetics to isoform selectivity and multistep metabolism: no single architecture fits every physical regime, and unconstrained autonomous search systematically overfits dataset artifacts. Here we present ZYMA, a falsification-driven, self-evolving modeling framework that treats representations and model designs as falsifiable hypotheses. Under strict blind-test isolation, every candidate must survive adversarial out-of-distribution stress tests across unseen scaffolds, low-homology enzymes, unseen enzyme families and cross-study splits, promoting only compact generalizable solutions while archiving refuted shortcuts in negative memory. Over 832 autonomous generations (>5,200 episodes; 240 falsifications), ZYMA outperforms domain baselines on 32 of 34 multi-scale benchmarks, surpasses greedy autonomous search on unseen chemistry, and reveals how each physical scale selects distinct inductive biases. Transferred zero-shot across 46,893 labelled external entities and 511,582 human metabolites, ZYMA localizes orphan pockets strictly from sequence beyond evolutionary conservation, sharpens parent-conditioned environmental MS/MS screening without regression, and stratifies clinical CYP liabilities across chemical mechanisms.
