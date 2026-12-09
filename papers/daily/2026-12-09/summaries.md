# Paper Daily Reading - 2026-12-09

## 1. Laminar: Querying Biology at Any Scale with Tissue Embedding Fields

- Authors: Elyas Heidari, Mohammad Tinati, Darui Jin, Vahid Balazadeh-Meresht, Domenico Calafato, Oliver Stegle, Moritz Gerstung
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.AI, q-bio.GN
- Relevance: 3.9029323778428737
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12003v1
- PDF: https://arxiv.org/pdf/2612.12003v1
- Local PDF: pdf/2026-12-09_01_Laminar_ Querying Biology at Any Scale with Tissue Embedding Fields.pdf

Biology is organized at nested spatial scales, from molecules to cells to multicellular neighborhoods. Imaging-based spatial transcriptomics (iST) captures all these scales in a single experiment, measuring up to billions of transcripts, each with its gene identity and sub-micrometer position. Existing foundation models typically pool transcripts into predefined units before learning, tying the representation to the scale of those units and obscuring the molecular organization within them. We introduce tissue embedding fields, which encode local and broader tissue context in a unit vector at each measured transcript. A region of any size or shape is represented by summing and normalizing the vectors of its transcripts. The tissue is therefore encoded once, and the spatial unit of analysis is chosen at query time. To compute such fields at billion-transcript scale, we introduce Laminar, a local-to-global encoder whose interaction cost grows linearly with transcript count. Self-supervised training combines multi-scale joint-embedding prediction with a second objective that predicts relative transcript abundances. We pretrain Laminar on 22.2 billion transcripts from 632 public iST sections (96.8 million cells). We evaluate the frozen encoder alongside 14 other methods on seven transfer tasks spanning cell, multicellular and tissue-core scales. Tissue embedding fields learned with attention blocks from three other spatial Transformer architectures are each rated above every published method by Elo, and Laminar is rated highest. Models pretrained on cells or cell neighborhoods typically perform best at their own scale, and each ranks 12th or lower on at least one task. Laminar has the best mean rank and is the only method in the top three on all seven. Code: https://github.com/gerstung-lab/laminar Weights: https://huggingface.co/Elihei/laminar-b Website: https://elihei2.github.io/laminar

## 2. Scalable continuous functional tensor modeling of spatial transcriptomics with ASTER

- Authors: Fuzhao Chen, Runhan Yin, Zeyang Zhang, Zewei Zhao, Zechen Zhang, Yuehua Cui, Haitao Yang
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-07
- DOI: https://doi.org/10.1038/s41467-026-80099-2
- Categories: Single-cell and spatial transcriptomics, Tensor decomposition and applications, Gene expression and cancer classification
- Relevance: 3.8277907125781097
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80099-2
- PDF: https://www.nature.com/articles/s41467-026-80099-2_reference.pdf
- Local PDF: pdf/2026-12-09_02_Scalable continuous functional tensor modeling of spatial transcriptomics with ASTER.pdf

Spatial transcriptomics maps gene expression within intact tissues, but current computational approaches rely on discrete representations and local graphs, potentially limiting scalability and recovery of continuous spatial patterns in large, high-resolution datasets. Here we present ASTER (Adaptive Spatial Tensor Expression Representation), which models spatial transcriptomics as a continuous gene expression field using low-rank tensor factorization and coordinate-based neural representations. Extending tensor models into function space, ASTER accommodates grid-based and irregular single-cell data without explicit graph construction. It handles whole-slide datasets containing hundreds of thousands of cells while preserving global spatial structure. Across simulated and experimental datasets from multiple platforms, ASTER improves gene expression reconstruction and spatial domain identification compared with alternatives. In human cancer tissues, it reveals continuous spatial organization, including gradients at tumor invasive fronts and structured microenvironmental niches, clarifying tissue architecture difficult to resolve from raw measurements. ASTER provides a general, scalable framework for larger, more complex datasets.

## 3. Advances in Neural Optimal Transport

- Authors: Théo Uscidda
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 3.809321591417204
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12713v1
- PDF: https://arxiv.org/pdf/2612.12713v1
- Local PDF: pdf/2026-12-09_03_Advances in Neural Optimal Transport.pdf

This thesis develops neural methods for learning optimal transport maps and couplings from samples. Four contributions structure the manuscript. The Monge gap enables transport-map learning with general architectures and ground costs by separating distribution matching from transport optimality. An extension to unbalanced transport jointly learns reweighting functions and a map to accommodate differences in mass and population composition. GENOT uses conditional flow matching to represent entropic couplings, including Gromov-Wasserstein couplings between potentially incomparable spaces. Finally, the Gromov-Monge gap turns geometry preservation into a learning objective for representations and latent-factor disentanglement. These approaches combine theoretical analysis with applications to single-cell biology, domain translation and representation learning.

## 4. Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection

- Authors: Satoshi Kanno, Hiroki Goto, Yoshi-aki Shimada, Adam Connolly, Ahmed Bhayat, Cahit Kargı, Colin Krawchuk, Ifan Williams, Ismail Akhalwaya, Kevin Xie, Kentaro Yamamoto, Nikhil Khatri, Pranav Kalidindi, Stephen Clark
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.LG, cs.CG, math.AG, quant-ph
- Relevance: 3.7725441406099214
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12686v1
- PDF: https://arxiv.org/pdf/2612.12686v1
- Local PDF: pdf/2026-12-09_04_Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection.pdf

Graph neural networks (GNNs) have achieved strong performance on graph-structured data, but standard message-passing architectures can struggle to distinguish structures with similar local neighborhoods. We introduce finite-power Laplacian moments derived from the Hodge Laplacian as multiscale, higher-order structural features for augmenting GNN representations. Unlike Betti numbers, which describe global topology, finite-power Laplacian moments retain information from low-eigenvalue spectral components and can therefore capture structural characteristics at intermediate scales. As the power increases, they converge to normalized Betti numbers, linking finite-scale spectral information with global topological invariants. From a diffusion-like perspective, the simplicial order determines the structural dimension being observed, while the power controls the observation scale. We compute these features on node-centered ego-graphs and concatenate them with conventional node features before GNN training. Experiments on stochastic block models show that Laplacian moments capture mesoscale community structure. Synthetic experiments using motifs that are indistinguishable by the one-dimensional Weisfeiler-Leman test demonstrate that the proposed features provide structural information that standard message passing cannot readily capture. On a telecommunications fraud-detection benchmark, adding Laplacian moments consistently improves GNN performance across multiple evaluation metrics. These results demonstrate that finite-power Laplacian moments are practical spectral-topological features for graph-based learning and motivate their future use in quantum-assisted feature generation for high-order and polynomially increasing scale problems.

## 5. Bridging Local and Global Knowledge Gap: An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extraction

- Authors: Haolong Xiang, Jiayi Wan, Xiaolong Xu, Kun Yi, Lianyong Qi, Fanzhen Liu, Wei Fan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.745608207718921
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13115v1
- PDF: https://arxiv.org/pdf/2612.13115v1
- Local PDF: pdf/2026-12-09_05_Bridging Local and Global Knowledge Gap_ An LLM Augmented Dual-Scale Graph Learning Framework for Joint Information Extr.pdf

Joint Information Extraction (IE) serves as a pivotal step in automated Knowledge Graph construction. Current joint IE methods focus on constructing dependency graphs with identified entities and triggers to capture cross-instance or cross-task dependencies, thereby facilitating accurate extraction of information. However, existing graph-based prediction models employ fully connected graphs to model interactions, neglecting positional awareness and global semantics, which leads to the loss of fine-grained information and inaccurate dependency modeling. To address these limitations, we propose a novel Dual-Scale Graph Learning framework that enhances instance representations at both fine-grained and coarse-grained levels. At the fine-grained level, we introduce Neural Ordinary Differential Equations to model continuous positional dynamics, generating position-sensitive node representations that inject directionality and distance-awareness into the graph structure. Concurrently, an adaptive distance decay mechanism is designed to dynamically adjust connection strengths between nodes based on relation types, enabling precise modeling of spatial dependencies at various scales. At the coarse-grained level, we construct a global information prompt library using a Large Language Model (LLM) and employ a density-adaptive fusion strategy to dynamically balance local positional information with global semantic knowledge. Extensive experiments on four benchmark datasets demonstrate that our proposed framework outperforms state-of-the-art baselines, validating the effectiveness of our framework.

## 6. Orthogonal Dual-Stalk White-Box Cellular Sheaf Networks for Joint IoT Emitter Authentication, Spoofing Defense, and Spatial Sensing

- Authors: Fengchong Yao, Hailin Deng, Yanxin Peng, Jianbing Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: eess.SP, cs.AI, cs.DC
- Relevance: 3.4232269448827797
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12684v1
- PDF: https://arxiv.org/pdf/2612.12684v1
- Local PDF: pdf/2026-12-09_06_Orthogonal Dual-Stalk White-Box Cellular Sheaf Networks for Joint IoT Emitter Authentication, Spoofing Defense, and Spat.pdf

Distributed Internet of Things (IoT) infrastructures---spanning Cell-Free access-point (AP) networks and coherent antenna gateways---form non-Euclidean bipartite wireless graphs. However, Graph Representation Learning (GRL) for joint physical-layer authentication, spoofing defense, and spatial sensing faces three obstacles: static position shortcuts, homophilic corruption under Medium Access Control (MAC) spoofing and asynchronous AP oscillators, and overparameterization with open-set collapse in black-box neural sheaves. We propose \textbf{PhySheaf}, a white-box cellular sheaf framework modeling multipath coupling, oscillator offsets, and MAC spoofing via orthogonal subspace splitting, vertex-anchored gauge trivialization, and coboundary jumps. A closed-form QR--Wiener stem (zero learned weights) partitions each preamble into orthogonal hardware and spatial stalks, on which cohomological unfolding strips drift-invariant 1-cochain oscillator offsets, applies per-AP Givens alignment, and severs forged links via tri-coboundary gating. Bidirectional readout shields unseen-device forward-Friis maximum a posteriori (MAP) trilateration, cancels unknown EIRP bias via unlabeled hardware affinity, and executes nullspace-identifiable unbalanced Dustbin--Sinkhorn transport without convolutions or BatchNorm, requiring only 25.0K--42.1K parameters (7.7x--12.2x fewer than O(d)-NSD). Across five benchmarks against 10 published GRL baselines and two controls over five seeds, PhySheaf boosts mean identification Macro-F1 by +5.9\% (+6.3\% with repulsion) and open-set AUROC by +19.6\% over O(d)-NSD, cuts AP-outage localization RMSE by 2.19--2.34~m below all published GRL baselines, and raises regime F1 by +12.8\% (+15.2\% with repulsion) over HGT. Standalone code will be released upon acceptance.

## 7. Sensitivity of Expression-Derived Domains to Analysis Choices in Three Visium Sections

- Authors: Sparsh Roy, Kevin Zhou, Adharv Pemmasani, Arhaan Shah, Samuel Girmachew, William Langille, Aarush Verma, Ishant Ghimiray, Fayzan Khan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: q-bio.GN, stat.AP
- Relevance: 3.3858412347619407
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13346v1
- PDF: https://arxiv.org/pdf/2612.13346v1
- Local PDF: pdf/2026-12-09_07_Sensitivity of Expression-Derived Domains to Analysis Choices in Three Visium Sections.pdf

Spatial transcriptomics analyses involve many reasonable choices, from normalization to clustering resolution, and a study usually reports one. We ran a curated set of 30 pipelines on three public Visium sections (two mouse-brain, one breast-cancer) and all 864 combinations of our listed options on two of them, and measured how much the results agree. On the mouse-brain H&E section, the number of expression-derived domains ranged from 8 to 23 across curated pipelines (mean pairwise ARI 0.68); in the factorial, mean pairwise ARI was 0.63 in brain and 0.51 in tumor. In a main-effects ANOVA on the factorial, clustering resolution had the largest share of variance in domain count (81% in brain, 63% in tumor), followed by the neighbor-graph size. These are descriptive results for three sections; our per-spot agreement score depends on a reference pipeline, our tests ignore spatial dependence, and we report the consensus estimator and single-pipeline predictor as exploratory. Code and configuration are public.

## 8. Discovering Circuits by Factorizing Weight-Activation Products

- Authors: Johannes Bertram, Luciano Dyballa
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 3.3286578459072413
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13196v1
- PDF: https://arxiv.org/pdf/2612.13196v1
- Local PDF: pdf/2026-12-09_08_Discovering Circuits by Factorizing Weight-Activation Products.pdf

Interpretability research has largely held that a network's concepts are distributed across populations of neurons rather than localized to single cells. These distributed concepts are produced by the connections between neurons, yet the field's dominant tools decompose a layer's activations, leaving those connections-the network's actual mechanism-unexamined. We introduce Backward Factor Tracing (BFT), a method that takes those connections as its object of analysis, decomposing a trained network's computation into interpretable circuits: trees of connectivity patterns that trace a decision from the output layer back to the input. At each layer we form an arbor matrix, with one row per stimulus, recording each weight--activation product before it is summed into a neuron's output. We factorize it with Non-negative Matrix Factorization (NMF); the resulting factors reveal recurring patterns of co-active connections, which BFT propagates backward layer by layer to yield circuits. The method requires no reference input, no gradient computation, and no architectural modification. From a small multilayer perceptron (MLP) to a pretrained SqueezeNet, the output-layer circuits are class-selective, and one layer back they resolve into subclasses the training never named: distinct digit sub-circuits inside a parity class, appearance-based groups inside a CIFAR-10 class. The SqueezeNet circuits even align with coarse super-categories the classifier was never trained to produce. We find the recovered circuits are functionally real, not factorization artifacts: pruning a circuit's weights collapses its class far faster than pruning them at random or by low factor importance, and pruning a sub-circuit degrades its own subgroup most. BFT traces a network's organization through its connections, recovering not just what each layer represents but how it is built.

## 9. RiboLoop: A parameter-efficient and interpretable RNA foundation Model

- Authors: Jiahao Zhang, Shiyu Jiang, Xinyue Xu, Jiayuan Ding, Hao Wang, Mohsen Guizani, Fakhreddine, Karray, Le Song, Chenglong Li, Adrian Weller, Yanjun Li, Lijie Hu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: q-bio.BM, cs.AI, cs.LG
- Relevance: 3.2279017087049593
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12434v1
- PDF: https://arxiv.org/pdf/2612.12434v1
- Local PDF: pdf/2026-12-09_09_RiboLoop_ A parameter-efficient and interpretable RNA foundation Model.pdf

RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations traceable across successive loops. Across 31 non-coding RNA assays, RiboLoop models ranked first and second overall in zero-shot prediction of mutation effects on RNA activity. The top-ranked RiboLoop model outperformed Evo 2 (40B) using approximately 1/260 as many parameters while maintaining high inference throughput. With identical small predictors trained on each model's frozen representations, RiboLoop predicted secondary structure best on three of four standard test sets, and led in protein-binding prediction (22 data sets), non-coding RNA classification, and splicing-event prediction. Beyond performance, sparse autoencoder analyses identified features associated with RNA function, structure, and molecular interactions. Tracing representations across loops further revealed distinct computational trajectories: RNA function predictions approached final performance within the first few loops, whereas secondary structure predictions improved more gradually. Results establish that RiboLoop is parameter-efficient for RNA property prediction and for investigating how functional and structural information emerges through iterative computation, with potential in drug discovery and therapeutic design.

## 10. Manifold-Based Alignment and Integration of Multi-Batch High-Dimensional Noisy Data: A Diffusion Perspective

- Authors: Xiucai Ding, Chao Shen, Hau-Tieng Wu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: stat.ML, cs.LG, stat.ME
- Relevance: 3.224322936577142
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12142v1
- PDF: https://arxiv.org/pdf/2612.12142v1
- Local PDF: pdf/2026-12-09_10_Manifold-Based Alignment and Integration of Multi-Batch High-Dimensional Noisy Data_ A Diffusion Perspective.pdf

We study the problem of aligning and integrating multiple independently sampled high-dimensional datasets that share a common latent manifold structure but are affected by batch-specific geometric distortions, sampling variation, and noise. We propose a diffusion-based multibatch alignment algorithm, {coined {\em Manifold-based Alignment and Multi-batch Biological data Analysis} (MAMBA)}, that constructs affinities only across different batches, sets all within-batch affinity blocks to zero, applies batch-size weighting, and normalizes the resulting matrix into a Markov transition matrix. The spectral embedding of this cross-batch transition matrix provides a unified low-dimensional representation for integration and batch-specific embeddings for alignment. We also introduce an adaptive bandwidth-selection procedure that combines pair-specific cross-batch distance quantiles with a global spectral-stability criterion. Theoretically, we formulate a shared latent manifold model for independent multi-batch point clouds, define batch effects {explicitly and rigorously} through batch-specific geometry and sampling distributions, derive the population limiting operator, establish finite-sample control in the clean setting, and prove robustness guarantees under high-dimensional sub-Gaussian noise. Numerical simulations show that the proposed method removes scale and rotation batch effects, recovers cross-batch correspondence, and improves downstream spectral clustering by borrowing structure across batches. Real-data applications to single-cell RNA-sequencing datasets further demonstrate competitive performance on a two-batch PBMC example and strong cell-type recovery on a challenging nine-batch pancreas benchmark.

## 11. TopoLearner: Topological Continual Learning for Large Language Models

- Authors: Abdulkadir Erol, Tran Gia Bao Ngo, Santu Karmaker, Cuneyt G. Akcora, Mubarak Shah
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 3.203263504051799
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12846v1
- PDF: https://arxiv.org/pdf/2612.12846v1
- Local PDF: pdf/2026-12-09_11_TopoLearner_ Topological Continual Learning for Large Language Models.pdf

Continual fine-tuning requires large language models to acquire new tasks while limiting catastrophic forgetting and training cost. Existing parameter-efficient methods reduce the number of trainable parameters but do not identify which pretrained components should remain stable across tasks. We introduce TopoLearner, a topology-guided continual learning framework that measures structural changes in attention projection matrices and uses them to guide sequential adaptation. TopoLearner represents each projection matrix through its row vectors, summarizes their geometry using persistent homology, and compares successive model states using Wasserstein distance. The resulting task-induced topological profile ranks structurally sensitive projections for selective freezing. We develop policies that reuse, replace, smooth, or conditionally refresh this profile throughout a task sequence. On the standard continual learning benchmark, TopoLearner achieves an average accuracy of 80.2%, improving over sequential full fine-tuning and sequential LoRA by 5.3 and 5.0 percentage points, respectively. On the large number of tasks benchmark, it achieves 72.0% average accuracy, exceeding the same baselines by 2.2 and 9.1 points. Among the evaluated parameter-efficient methods, TopoLearner achieves the highest average accuracy on both benchmarks. Relative to sequential LoRA, the strongest parameter-efficient baseline, TopoLearner reduces total adaptation time, including topological profiling, by 41-58% and changes only 9.1% of the pretrained parameters, 49% fewer than sequential LoRA. These results establish topology as a practical source of model-specific guidance for accurate and efficient continual adaptation.

## 12. WebLinker: State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents

- Authors: Maosheng Qin, Xinyu Hu, Jinglei Chen, Jiexiang Wang, Sheng Guo, Haobo Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.1103938569838565
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13085v1
- PDF: https://arxiv.org/pdf/2612.13085v1
- Local PDF: pdf/2026-12-09_12_WebLinker_ State-Transition Graph Guided Trajectory Synthesis for Autonomous Web Agents.pdf

Large Language Models (LLMs) have advanced the capabilities of Web Agents to handle complex tasks. However, acquiring high-quality scalable trajectory data remains a critical bottleneck for training these agents in dynamic web environments. Conventional human annotation is resource-intensive and inconsistent, while existing synthetic approaches suffer from task hallucination and noisy, stuck trajectories. To address these challenges, we propose WebLinker, a framework mirroring the human cognitive process of Discovery, Trial-and-Error, and Mastery. Specifically, (1) we first construct a skeletal State-Transition Graph by exploring the website to discover its main structure. (2) An experience-augmented loop is then employed to densify the graph through iterative trial-and-error. (3) To master web tasks, a Semantic Walker navigates the graph to sample long-horizon, complex trajectories. By generating instructions from observed interactions, WebLinker delivers highly executable supervision while substantially reducing task hallucination and trajectory noise. Strong empirical results on the WebArena and Mind2Web benchmarks demonstrate the importance of executability and logical coherence in synthetic supervision. The code is released at https://github.com/QMMMS/WebLinker.

## 13. Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation

- Authors: Praveenbalaji Rajendran, Mingzhe Hu, Shansong Wang, Keyur D. Shah, Hania Al-Hallaq, Zhen Tian, Chih-Wei Chang, Jun Zhou, Xiaofeng Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CV, cs.AI, physics.med-ph
- Relevance: 3.076926121120076
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13337v1
- PDF: https://arxiv.org/pdf/2612.13337v1
- Local PDF: pdf/2026-12-09_13_Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation.pdf

In medical imaging, foundation models (FMs) have emerged as powerful backbones for a wide range of downstream tasks.However, existing FMs are constrained by fixed input resolutions, fragmented task-specific knowledge, and the need for large-scale training corpora and substantial computational resources. To address these limitations, we propose multiteacher consolidation through self-supervised agglomerative distillation for computed tomography (MOSAIC), a resolution-flexible multi-teacher self-supervised distillation framework for CT representation learning that consolidates complementary knowledge from diverse medical imaging FMs. Specifically, MOSAIC integrates feature-level distillation from multiple expert teachers with an image-based joint-embedding predictive architecture (I-JEPA) objective, enabling the model to learn robust anatomical, semantic, and contextual representations from multi-resolution computed tomography (CT) slices by predicting masked target features. We evaluated MOSAIC across various clinically relevant validation benchmarks spanning visual question answering (VQA), classification, segmentation, image registration, and survival prediction. Across these tasks, MOSAIC consistently outperformed or matched its teachers, demonstrating the effectiveness of consolidating complementary FMs into a unified, resolution-flexible CT representation model utilizing ~1.5M 2D CT slices rather than massive-scale pretraining.

## 14. Exclusive Lasso: A network diffusion perspective

- Authors: Clarence Chew, Subhro Ghosh, Samriddha Lahiry, Soumendu Sundar Mukherjee, Kin Aun Tan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: math.ST, stat.ME, stat.ML
- Relevance: 3.07651774237459
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13151v1
- PDF: https://arxiv.org/pdf/2612.13151v1
- Local PDF: pdf/2026-12-09_14_Exclusive Lasso_ A network diffusion perspective.pdf

The exclusive Lasso is a sparsity-inducing method that promotes coordinatewise sparsity within groups, rather than sparsity in the number of active groups. We develop a graph-diffusion formulation of the exclusive Lasso for structured predictors, in which the groups arise as the connected components of a weighted predictor graph. By diffusing coefficient magnitudes and suitably normalizing the resulting heat-kernel averages, we construct a convex penalty that interpolates between Euclidean-norm regularization and the exclusive Lasso, recovering the latter in the long-time limit. This formulation incorporates the geometry of the graph Laplacian directly into the penalty, allowing relationships among predictors within each group to influence regularization at finite diffusion times.
  For general convex and differentiable loss functions, we derive estimation and prediction guarantees by combining objective approximation with a localized curvature analysis. Our analysis also extends the existing statistical theory for the ordinary exclusive Lasso by establishing high-probability bounds under independent sub-Gaussian designs, allowing for unbounded predictors and improving upon the earlier error bounds. To give concrete examples, we specialize our general results to linear regression with Gaussian noise and to logistic regression. We further consider several notions of recovery, including signed-support recovery, active-group identification, and within-group representative selection, and establish sufficient conditions under which each can be achieved through thresholding and ranking. These results quantify the statistical effects of finite diffusion and provide a unified framework for analyzing exclusive regularization across a broad class of loss functions.

## 15. Atlas: Autoregressive View Synthesis from Reconstruction to Generation

- Authors: Atlas Team, Keunhong Park, Justin Johnson, Ben Mildenhall, Panini Bhamidipati, Jason Bunk, Minhao Chen, Zeyi Chen, Jen-Hao Cheng, Karan Desai, Mohamed El Banani, Raghav Garg, Nikunj Gupta, Winnie Lin, Baqiao Liu, Bailey Miller, Eryn Qian, Katja Schwarz, Gowthami Somepalli, Chris Wendler, Chao-Yuan Wu, Chongjie Ye, Hao Zhang, Bingbing Zhuang, Daniel Chao, Mukesh Hira, Yi Hua, Eunjae Kim, Neilson Koerner-Safrata, Oscar Lorentzon, Anushka Sagar, Joned Sarwar, Madhumitha Sivaraj, Vibhaa Sivaraman, Andreas Sundquist, Zach Teed, David Tian, Jos van der Westhuizen, Yunhua Zhang, Yufeng Zhou, Martin Casado, Bardienus Duisterhof, Sheldon Lewis, Alexander Mcneilly, David Pantera, Li Fei-Fei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.0508019199275527
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12474v1
- PDF: https://arxiv.org/pdf/2612.12474v1
- Local PDF: pdf/2026-12-09_15_Atlas_ Autoregressive View Synthesis from Reconstruction to Generation.pdf

Reconstructing and generating 3D worlds are critical problems in computer vision and AI that share the requirement of producing consistent views of a world. Yet the community has studied reconstruction and generation as separate tasks. We argue that they lie at opposite ends of a single spectrum with inputs that constrain it to varying degrees. We present Atlas, a framewise autoregressive model, which spans this spectrum and unifies the two tasks. Atlas is a diffusion model that operates on text, images, depth maps, and timestamps, producing one frame at a time conditioned on all prior frames, whether observed or generated. We introduce a novel camera encoding scheme and represent worlds as posed spacetime images. This design allows Atlas to train on large-scale image and video data. On novel view synthesis benchmarks, Atlas beats previous methods in nearly every setting, from dense to sparse inputs. When post-trained on depth data, Atlas outperforms specialist models designed for 3D reconstruction.

## 16. Attention Dynamics and Context Spectroscopy Theory for Dataset Characterization with Specialized LLM Probes

- Authors: Fu Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.0487963616828018
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.11863v1
- PDF: https://arxiv.org/pdf/2612.11863v1
- Local PDF: pdf/2026-12-09_16_Attention Dynamics and Context Spectroscopy Theory for Dataset Characterization with Specialized LLM Probes.pdf

We develop Attention Dynamics and Context Spectroscopy (ADCS), a quantitative theoretical framework that establishes contextual relationships among discrete tokens through attention dynamics and represents their evolution in a continuous frequency domain. Using complementary statistical and neural probes, we demonstrate that dataset characteristics can be quantitatively identified through their projections into probe-specific spectral response spaces. This formulation establishes a foundation for interpreting contextual information processing in large language models. We treat attention trajectories as the dynamical objects and construct normalized context line shapes from their accumulated phase response. The theory establishes continuity, order sensitivity, contraction, spectral overlap, mixture geometry, and multi-probe fingerprints. As a first application, four instruments (Bayesian, Pythia, SmolLM2, and SmolVLM) characterize 41 controlled conditions through 164 group spectra. The statistical reference distinguishes context count from statistical separation. On matched records, the probes reveal different spectral relationships among the same groups; controlled contrasts resolve statistical, textual, and visual characteristics. The measurements generalize dataset analysis from nominal diversity to complementary spectral maps. This foundation motivates context-focused LLM training, characteristic model fingerprints, and expert-resolved spectroscopy.

## 17. When Negative Triples Aren't Completely False: A Schema Injection Approach for Link Prediction

- Authors: Nicolas Robert, Pierre Monnin, Catherine Faron
- Source: arxiv
- Venue type: preprint
- Journal: The 42nd ACM/SIGAPP Symposium on Applied Computing (SAC '27), Apr 2027, Gwangju, South Korea
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.045267452174686
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13369v1
- PDF: https://arxiv.org/pdf/2612.13369v1
- Local PDF: pdf/2026-12-09_17_When Negative Triples Aren't Completely False_ A Schema Injection Approach for Link Prediction.pdf

Due to their semi-automatic construction process, Knowledge Graphs (KGs) inherently suffer from incompleteness. To tackle this issue, several approaches of link prediction have been proposed, the most promising of which are based on knowledge graph embedding models. However, the latter often disregard KG schemas, albeit containing relevant knowledge such as domain and range of relations. Recent approaches inject schema axioms into loss functions during training, but these are loss-specific. In this work, we introduce a new generic approach of schema injection in loss functions based on a share of truth granted to negative triples that are coherent with the schema. Compared with related work on realistic scenarios with incomplete schema (e.g., no domain or range for some relations), our proposal showcases significant improvements on both rank-based and semantic-based metrics.

## 18. LEAP: Label-Efficient Evidence-Augmented Prompting for Annotation-Scarce Large-Label-Space In-Context Learning

- Authors: Ruixuan Sun, Fausto Giunchiglia, Yingji Li, Rui Song, Hao Xu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 3.0443981919939174
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12709v1
- PDF: https://arxiv.org/pdf/2612.12709v1
- Local PDF: pdf/2026-12-09_18_LEAP_ Label-Efficient Evidence-Augmented Prompting for Annotation-Scarce Large-Label-Space In-Context Learning.pdf

Large language models (LLMs) have shown strong in-context learning (ICL) abilities, but their performance remains limited in annotation-scarce classification tasks with large and fine-grained label spaces. Existing ICL methods mainly focus on demonstration retrieval while treating prediction over the full label space as a single-stage decision process. As the label space grows, this formulation introduces excessive label competition and makes fine-grained semantic distinctions increasingly difficult. In this paper, we propose LEAP, a Label-Efficient Evidence-Augmented Prompting framework for annotation-scarce large-label-space ICL. We reformulate this ICL task as a two-stage semantic reasoning problem. Instead of directly predicting labels from the entire label space, LEAP first localizes a compact candidate label set and then performs semantic boundary refinement within the reduced search space. In the first stage, a Query-Label Matching Retriever (QLMR) scores query-label pairs to recall a compact candidate label set with high gold-label coverage. Then, LEAP performs ICL within the recalled label space using demonstrations and label cards as label-level evidence for fine-grained discrimination. Experiments on seven datasets ranging from 28 to 451 labels and eight LLMs show that the accuracy of LEAP consistently outperforms the strongest baselines by 1.79%--3.52%. Extensive analyses further verify the complementary roles of candidate label localization and semantic boundary refinement, validating the effectiveness of the proposed two-stage reasoning framework.

## 19. A standardized schema for automated meta-analysis of white-matter tracts literature

- Authors: Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: q-bio.NC, cs.CL, q-bio.QM
- Relevance: 3.025012669256198
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13658v1
- PDF: https://arxiv.org/pdf/2612.13658v1
- Local PDF: pdf/2026-12-09_19_A standardized schema for automated meta-analysis of white-matter tracts literature.pdf

Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and is vital for understanding development, aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major WM tracts across individuals. However, rapid literature growth and a lack of standardized reporting hinder automated information extraction. To address this, we developed a schema-based, LLM-driven WM extraction framework featuring a harmonized tract vocabulary derived from atlases, pipelines (e.g., TractSeg), and biomedical ontologies (Uberon, SNOMED CT). Evaluated on a manually annotated dataset of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by up to 18% across four of five LLMs (all q < 0.001). This demonstrates that vocabulary-guided LLM extraction can scale WM research synthesis, advancing large-scale meta-analysis.

## 20. Hypercomplex Operational Latent Spaces

- Authors: Scott H. Hawley, Joseph P. Miller, Eleonora Grassucci, Danilo Comminiello
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.LG, cs.AI, stat.ML
- Relevance: 3.0159510518085186
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12214v1
- PDF: https://arxiv.org/pdf/2612.12214v1
- Local PDF: pdf/2026-12-09_20_Hypercomplex Operational Latent Spaces.pdf

When learned transformations are applied in sequence, the embedding produced by one operator becomes the input to the next, allowing errors to propagate across steps. To learn transformations for such sequences from single-step examples, we introduce Hypercomplex Operational Latent Spaces (HOpLaS). Building on Operational Latent Spaces, HOpLaS combines a learned map into an operational space with parameterized hypercomplex (PH) operators that transform real-valued embeddings within that space. HOpLaS learns the multiplication rule in a hypercomplex domain of dimension $n$, where the order $n$ is a model hyperparameter. Experiments on image representations and knowledge graphs test repeated application, composition to query relations withheld during training, and reuse of a fixed operator with a newly learned input map. We compare HOpLaS with PH operators with counterparts using quaternion-based operators, affine similarities with orthogonal cores, and dense matrix operators. Results show that HOpLaS maintains higher class accuracy than the tested dense and rotation-based baselines under repeated image transformations and gives the strongest retrieval at longer horizons when a single relation operator is applied repeatedly. Across the experiments, multi-step accuracy varies with the choice of operator and can also vary across learned representations for the same operator family.

## 21. EndoVLG: Region-to-Region Vision-Language Modeling for Endoscopy Report Generation

- Authors: Khanh Truong Long, Tung Nguyen Vu, Cong Nguyen Chi, Trang Mai Xuan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.013410091360298
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12749v1
- PDF: https://arxiv.org/pdf/2612.12749v1
- Local PDF: pdf/2026-12-09_21_EndoVLG_ Region-to-Region Vision-Language Modeling for Endoscopy Report Generation.pdf

Gastrointestinal endoscopy is essential for early cancer screening. However, diagnostic reports are still written manually. This is timeconsuming and inconsistent, and busy clinicians often omit clinical detail. Automating report generation with multimodal large language models (MLLMs) is a natural direction, but existing MLLM approaches encode each endoscopic image as a single global feature vector. This dilutes small pathological cues, such as polyps, within surrounding-tissue noise, and it discards the surface-texture and geometric morphology that a professional report requires. We propose EndoVLG to address this gap: an automated endoscopy report generation framework built on a Fine-Grained Region-to-Region mechanism that decomposes each image into three clinically meaningful streams (Global Context, Local Texture, and Geometry) instead of one undifferentiated feature vector, so that overall context and fine lesion detail are both preserved. EndoVLG is trained through a three-stage progressive strategy. The BKAI-IGH NeoPolyp dataset supplies image-mask pairs for vision-encoder pretraining and a balanced malignant/benign diagnostic-alignment stage. The large-scale Kvasir-VQAx1 benchmark then provides complexity-stratified question-answer supervision for semantic alignment and LoRA-based report generation. On the Kvasir-VQA-x1 test set, EndoVLG outperforms the strongest published baseline on 5 of 8 standard NLG metrics, including the highest BERT-F1 (95.78), while remaining competitive on the rest. These results show that decoupling and re-fusing global, textural, and geometric cues improves alignment with reference reports. Code is available at https://github.com/khanhlong247/EndoVLG.

## 22. A Small-Model Approach to Zero-Shot Perturbation Response Prediction

- Authors: Yusif Mukhtarov, Aleksandr Sharipov, Igor Molybog
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.0003366932054676
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12026v1
- PDF: https://arxiv.org/pdf/2612.12026v1
- Local PDF: pdf/2026-12-09_22_A Small-Model Approach to Zero-Shot Perturbation Response Prediction.pdf

Predicting a genetic perturbation's response is a central open problem in cell modeling. Much recent progress has come from training large generative models on extensive single-cell datasets. We examine whether such scale is necessary. We study compositional zero-shot prediction: each test perturbation is measured only in other cell lines, and the target cell line only under other perturbations, so every test pair of perturbation and cell line is unseen. Our compact model obtains the best average rank across seven evaluation metrics when placed alongside the published results of twenty-six other entries: an average rank of 8.43, ahead of the two published generative models in the comparison, at average ranks of 9.29 and 10.00. Many generative approaches predict the full post-perturbation gene expression vector. We predict the response and add it to gene expression vectors from control cells. This construction preserves measured control-population variation and limits the learned quantity to the perturbation response. The model combines measured perturbation responses from existing datasets through kernel ridge regression, per-gene ridge regression, and a small neural network. It also ranks above six controlled baselines on the H1 cell line and on a second cell line, K562. It provides an interpretable and inexpensive comparison with increasingly large perturbation-response models. Its behavior also identifies limitations of the available data: each of three further datasets from other cell lines that we averaged into the model worsened its average rank.

## 23. Weight Space Reasoning: Reading and Writing Weights of Computer Vision Models

- Authors: Moritz Grävinghoff, Aron Asefaw, Tobias Ettling, Konstantinos Tzevelekakis, Léo Meynent, Damian Falk, Rico Städeli, Boris Knyazev, Damian Borth
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.998778102762158
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13259v1
- PDF: https://arxiv.org/pdf/2612.13259v1
- Local PDF: pdf/2026-12-09_23_Weight Space Reasoning_ Reading and Writing Weights of Computer Vision Models.pdf

Can a large language model (LLM) tell how well a neural network performs just by looking at its weights, or even generate the weights of a working network itself? Weight space learning (WSL) addresses such questions with dedicated models trained on large populations of networks. Meanwhile, LLMs are increasingly used as off-the-shelf, general-purpose reasoners, far beyond natural language. As an extension to WSL, we propose weight space reasoning (WSR), which solves weight space tasks by prompting an LLM with a natural-language task description and, where applicable, representations of a query network and few-shot demonstrations. Since raw weights make the prompt grow linearly with the size of the network, we use compact network representations, specifically per-layer weight statistics and learned model embeddings, which require a fraction of the tokens. We evaluate frontier open-weight and proprietary LLMs on predicting the performance, hyperparameters, and training dataset of vision models across architectures, and on generating and improving the weights of image classifiers. We find that frontier LLMs perform WSR without any task-specific training, that weight statistics are a far more efficient input than raw weights, and that LLMs can generate small functional networks of modest accuracy from scratch.

## 24. PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale

- Authors: Christophe Thomassin, Marçal Comajoan Cara, Margarita Geleta, David Bonet, Benet Oriol Sabat, Daniel Mas Montserrat, Alexander G. Ioannidis
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.LG, q-bio.QM
- Relevance: 2.9952795680643014
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12226v1
- PDF: https://arxiv.org/pdf/2612.12226v1
- Local PDF: pdf/2026-12-09_24_PM1_ A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale.pdf

Precision medicine relies on integrating diverse patient data, including genetic variants, clinical phenotypes, and medical imaging, to inform personalized prevention, diagnosis, and treatment. However, learning general patient-level representations from these heterogeneous modalities remains challenging due to their high dimensionality and pervasive missingness. We propose Precision Medicine 1 (PM1), a multimodal foundation model that learns patient-level representations across genetic, clinical, and imaging data from 337,129 individuals in the UK Biobank, with a focus on ocular and systemic traits. To address high data dimensionality, PM1 adopts an intermediate fusion architecture with modality-specific encoders and a shared transformer backbone, where a pathway-based genotype encoder learns compact representations of genetic variation within selected biological pathways while preserving trait-relevant variation. In addition, a contrastive loss robust to modality missingness allows PM1 to learn patient-level representations despite less than 14% of UK Biobank participants having complete modality coverage. By partitioning modalities into interpretable tokens, PM1 enables interpretability methods to investigate known and potentially novel associations across genetic, clinical, and imaging features. Evaluated across downstream tasks, including phenotype prediction, conditional image generation, and attribution analyses, PM1 demonstrates the value of multimodal patient representations, improving predictive performance over unimodal baselines and competing methods despite heterogeneous and incomplete patient data.

## 25. GNN-GVAE pipeline for DNA-gyrase inhibitor antibiotic discovery: a case study on ChEMBL data

- Authors: Mohamed Maharoof, Alireza Daneshkhah, Amir Ghajar, Fei He, Omid Chatrabgoun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.988097696934655
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12201v1
- PDF: https://arxiv.org/pdf/2612.12201v1
- Local PDF: pdf/2026-12-09_25_GNN-GVAE pipeline for DNA-gyrase inhibitor antibiotic discovery_ a case study on ChEMBL data.pdf

A DNA gyrase inhibitor antibiotic is a type of antibacterial drug that kills bacteria by blocking the DNA gyrase enzyme, which bacteria need to copy and repair their DNA. Discovering new drugs in this class is critically important because they offer a potent way to combat resistant bacterial infections, especially for Gram negative bacteria like E. coli, where many existing antibiotics are failing. In this study, we present a GNN GVAE pipeline applied as a case study for DNA gyrase inhibitor discovery using a curated subset of CHEMBL. A graph neural network is first trained to predict molecular bioactivity from node edge representations, providing a data driven Quantitative Structure Activity Relationship (QSAR) model tailored to this target class. To explore chemical space beyond the training set, we incorporate a Graph Variational Autoencoder (GVAE) that learns a continuous latent representation of molecular graphs and enables the generation of synthetically feasible, chemically valid structures. Although not intended as a novel architecture, the combined predictive generative framework illustrates how graph-based deep learning can support early stage antibiotic discovery under data limited conditions. The case study demonstrates that the model can prioritise known active scaffolds and propose new variants with favourable predicted properties, highlighting the potential and limitations of GNN GVAE pipelines for assisting target-focused molecular design.

## 26. Transformers Can Learn Multiclass Classification In-Context: Isotropy Governs Generalization

- Authors: Daehan Yoon, Chulhee Yun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 2.9713212088727214
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12209v1
- PDF: https://arxiv.org/pdf/2612.12209v1
- Local PDF: pdf/2026-12-09_26_Transformers Can Learn Multiclass Classification In-Context_ Isotropy Governs Generalization.pdf

In-context learning plays a central role in transformer-based large language models, yet its theoretical understanding remains limited. In this work, we study multiclass in-context classification under more realistic settings, including anisotropic class centers and label imbalance, by introducing a spectral data generation framework that constructs class-center matrices with a prescribed singular spectrum. We first show that the isotropy of class-center vectors, as quantified by the stable rank, improves ICL generalization performance. From a meta-learning perspective, our theorem shows that linear transformers can learn multiclass in-context classification with near-optimal per-label sample complexity, extending prior guarantees beyond the binary setting. In the test label imbalance regime, our analysis reveals that queries from majority classes are easier to classify, while those from minority classes are more error-prone; moreover, robustness to this bias improves with the stable rank. Finally, we empirically demonstrate that our theory is consistent with observations on transformers and pretrained large language models.

## 27. HAT-GPT-S: A Structurally-Aware Foundation Model for Hierarchical Transaction Sequences

- Authors: Jacek Haneczok, Simone Vettorel, Katarzyna Baraniak, Szymon Hryniewski, Ilia Kotelnikov, Alvaro Paez Ramirez, Karol Pysiak, Chiranjeet Chetia
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.9676832291462407
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13142v1
- PDF: https://arxiv.org/pdf/2612.13142v1
- Local PDF: pdf/2026-12-09_27_HAT-GPT-S_ A Structurally-Aware Foundation Model for Hierarchical Transaction Sequences.pdf

We introduce HAT-GPT-S, a foundation model for hierarchically structured sequences, demonstrated on payment transaction data: histories with inherent structure across multiple levels, yet typically modeled as flat sequences. HAT-GPT-S composes Transformers hierarchically along the levels of data organization: a causal encoder learns temporal patterns locally within transactions grouped by categorical attributes, and a bidirectional encoder aggregates them into higher-level, entity-wide representations. Amounts are modeled numerically rather than discretized, preserving additivity across hierarchy levels, and a quantile objective at the group and aggregate levels trains the group forecasts toward one consistent scenario per quantile level, rather than leaving consistency to post-hoc reconciliation. We evaluate five real-world downstream tasks in two regimes: cashflow forecasting, spending-activity prediction, and trend detection are read by direct inference from the model's predictions; churn and fraud are assessed through the learned embeddings. Against classical (XGBoost), tabular-foundation (TabDPT), and relational-foundation (KumoRFM-2) baselines, the model matches the strongest baseline at the group level and exceeds all baselines at the entity level, while learning reusable representations that support broad downstream adaptation.

## 28. Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models

- Authors: Mohit Prabhushankar, Ghassan AlRegib
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.IT
- Relevance: 2.9669433292504097
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.12325v1
- PDF: https://arxiv.org/pdf/2612.12325v1
- Local PDF: pdf/2026-12-09_28_Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models.pdf

Foundation models are billion-parameter neural networks that are trained under statistical learning principles to reason inductively regarding multifarious tasks at inference. However, foundation models are increasingly deployed in settings where the statistical principles that they were trained on may not hold. During deployment, users intervene in these systems' functionality through prompts, instructions, demonstrations, analogies, retrieval, tool calls, memory, verification, search, and multi-step reasoning. These operations change the effective knowledge state available at inference time, all of which are not well described by induction alone. This paper argues that Michalski's Inferential Theory of Learning (ITL) provides a useful conceptual basis for describing deployed foundation models as multistrategy, goal-directed inference systems. In ITL, learning is modeled as the transformation of knowledge through transmutations such as generalization, specialization, abstraction, concretion, association, discrimination, explanation, derivation, reformulation, insertion, deletion, replication, and sorting. We reinterpret these classical transmutations in the context of modern test-time computation techniques, showing that the functionality of reasoning models, intelligent prompting, retrieval-augmented generation, tool use, memory, and agentic search can be understood as transmutation programs over knowledge states. We then identify limitations of classical ITL for contemporary machine learning and propose a probabilistic extension in which transmutations are stochastic operators selected under uncertainty and cost. Finally, we connect this view to a system-level information bottleneck principle, quantifying the new knowledge that is acquired during the inference process. The resulting framework positions ITL as a bridge between reasoning, prompting, and agentic foundation models.

## 29. Remember, but Drop the Clocks: Training-Free Denoising Residuals for Multimodal Diffusion Language Models

- Authors: Federico Melis, Thomas Bertolani, Leonardo Zini, Alberto Compagnoni, Sara Sarto, Marcella Cornia, Lorenzo Baraldi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.CL, cs.MM
- Relevance: 2.9524240788129132
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.11920v1
- PDF: https://arxiv.org/pdf/2612.11920v1
- Local PDF: pdf/2026-12-09_29_Remember, but Drop the Clocks_ Training-Free Denoising Residuals for Multimodal Diffusion Language Models.pdf

Diffusion language models are emerging as a compelling alternative to autoregressive models, and their multimodal variants now address visual understanding and image generation. At inference time, however, each denoising step works in isolation, discarding the continuous representations it has just computed. Existing remedies either learn a channel across steps on text-only models, or intervene within the current step without reusing past computation. In this work, we propose Denoising Residuals, a training-free mechanism built on a simple principle: keep what the model has computed, drop when it was computed. Denoising Residuals carries each attention output to the next denoising step after subtracting the denoising progress it encodes. We show that this temporal signal differs between masked and decoded tokens, and estimate it with one clock per token state, leaving weights and architecture untouched. On five multimodal diffusion models, Denoising Residuals improves mathematical and scientific reasoning by up to 7.2 points on average and instruction following for every model, consistently improves reasoning when decoding multiple tokens per step, and can also be applied to image generation. Source code will be made publicly available.

## 30. Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models

- Authors: Fan Gao, Yahui Liu, Zhaoxing Zhang, Jiyang Qi, Jiahui Yang, Dongjia Zhao, Chunsheng Shi, Chao Yuan, Cheng Chen, Mu Chuan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.890212743859299
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.13392v1
- PDF: https://arxiv.org/pdf/2612.13392v1
- Local PDF: pdf/2026-12-09_30_Homework in the Wild_ Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models.pdf

Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spatial relations in human-legible photographs. We term this mismatch between advanced reasoning and fragile visual perception the Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured student photographs with corresponding digital versions. Across 15 frontier MLLMs, accuracy drops by 21.0-60.0 percentage points on photographs, with a mean drop of 33.9 points. Extended reasoning, using token budgets up to 96K or provider-specific maximum reasoning settings, does not close this gap: the best observed wild-image accuracy is 69.0%, and some models regress by up to 13.0 points. Error analysis identifies perceptual errors in 87.8% of 288 audited clean-correct/wild-incorrect responses, involving glyph recognition, spatial relation binding, and separation of printed content from student annotations. Attention analysis, together with image rotation correction and handwriting removal, provides further evidence for these perceptual failures. Motivated by these findings, we develop a self-alignment method that trains a model on its own verified clean-image solutions paired with synthetically degraded views. This approach improves wild accuracy by 7.0-9.0 points and reduces the clean-wild gap by 23.7%-31.6%, alongside a 2-3-point decline in clean-image accuracy. Together, our benchmark, diagnostic analyses, and self-alignment method provide a systematic approach to identifying and reducing perceptual failures in real-world multimodal reasoning.
