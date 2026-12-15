# Paper Daily Reading - 2026-12-15

## 1. Dual-Query Graph Memory Learning (Technical Report)

- Authors: Qi Wen, Yingbo Zhou, Nan Zhang, Yutong Ye, Xiang Lian, Mingsong Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-12
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.882140053305873
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20080v1
- PDF: https://arxiv.org/pdf/2612.20080v1
- Local PDF: pdf/2026-12-15_01_Dual-Query Graph Memory Learning (Technical Report).pdf

Graph self-supervised learning has emerged as an effective paradigm for learning graph representations in label-scarce scenarios. Existing bootstrapping-based methods typically constrain node-level consistency by aligning the representations of the same node across different augmented views. However, these methods rarely explicitly model associations between nodes and potential groups, leaving group structure to be induced implicitly by the encoder and graph augmentation process. Although graph contrastive learning can provide richer relationship supervision, its expensive node interaction costs limit its large-scale graph applications. To address these limitations, we propose the Dual-Query Graph Memory Learning (DQGML) framework. DQGML constructs content queries and structure queries based on node representations and structural role statistics, respectively. The two types of queries are independently retrieved from their respective learnable prototype repositories, and the resulting soft prototype assignments are used to characterize nodes' membership in potential groups. In this way, DQGML supplements node-level consistency learning with explicit group-level supervision. Furthermore, prototype retrieval avoids exhaustive node comparisons, achieving efficient and scalable group-aware graph representation learning. We evaluate DQGML on five real-world graph benchmark datasets for multiple downstream tasks. Experimental results show that DQGML outperforms the compared methods on most datasets while incurring lower computational and memory overhead, achieving a favorable balance between predictive performance and scalability.

## 2. Generalized Graph Structure Learning

- Authors: Jiayang Su, Mengmeng Zhan, Tao Tong, Jiangzhang Gan, Jincheng Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG, cs.GR
- Relevance: 3.815673888420858
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20523v1
- PDF: https://arxiv.org/pdf/2612.20523v1
- Local PDF: pdf/2026-12-15_02_Generalized Graph Structure Learning.pdf

Self-supervised graph structure learning has gained significant attention due to its ability to uncover latent relationships among the nodes in the graph structures. However, most of them ignore the generalization ability for graph representation learning, and thus producing representations to fit the training objective well but to unseen data bad. Besides, existing graph fusion strategies usually ignore the node diversity by treating different graph structures as equally important for all nodes. In this paper, we propose a new self-supervised multi-graph structure learning method to address the above issues. To do this, we improve the generalization ability of representation learning through two sequential modules. First, we randomly mask elements in the original feature matrix to generate multiple feature matrices. We then conduct multiple graph structure learning to recover the masked elements, aiming at learning the randomness among nodes. We further prove our method achieves the generalization ability. Given multiple representations for every node, we investigate a fusion generalization module to fuse them for achieving the generalization ability again as well as to consider the node diversity. Finally, we investigate a graph contrastive learning to improve the effectiveness of representation learning. Experimental results on benchmark datasets demonstrate the effectiveness of our proposed method, compared to SOTA methods. The code is released at: https://github.com/SUDERS/DGSF

## 3. Modeling disease-associated topological evolution of brain connectomes via Graph Diffusion Optimal Transport Network

- Authors: Xiaoqi Sheng, Jiawen Liu, Jiaming Liang, Yiheng Zhang, Sankar Mondal, Ye Li, T Q Zhang, Bing Liu, Jiangning Song, Hongmin Cai
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-14
- DOI: https://doi.org/10.1101/gr.282229.126
- Categories: Functional Brain Connectivity Studies, Advanced Neuroimaging Techniques and Applications, Topological and Geometric Data Analysis
- Relevance: 3.565994308096616
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282229.126
- PDF: https://www.biorxiv.org/content/biorxiv/early/2026/03/07/2026.03.05.709693.full.pdf
- Local PDF: Not downloaded

Structural connectivity (SC) and functional connectivity (FC) offer complementary perspectives for understanding the neurobiological basis of cognitive differences. However, genetic variation and individual-specific brain dynamics may contribute to substantial heterogeneity in brain networks at both topological and functional levels. Existing methods mainly model SC as the fixed topological basis of FC or directly combine SC and FC representations, overlooking higher-order structural dependencies and subject-specific genetic context, thereby limiting disease identification performance. To tackle this issue, we propose the Graph Diffusion Optimal Transport Network (GDOT-Net) for modeling disease-associated topological evolution in brain networks. GDOT-Net models higher-order structural evolution through graph diffusion and, when genotype data are available, refines the resulting structural representation with a subject-specific SNP token. This coupled process captures complex topological reorganization and reveals disease-relevant connectivity patterns beyond conventional SC-FC coupling. Furthermore, GDOT-Net integrates a pattern-specific alignment mechanism based on optimal transport to reconcile structural and functional topology through soft cross-modal correspondence rather than direct concatenation or rigid edge-wise matching. Finally, a neural graph aggregator is introduced to model nonlinear and complex interactions among brain regions. By leveraging this coupled pipeline, GDOT-Net generates highly discriminative representations for brain disorder diagnosis. Experiments on REST-meta-MDD and ADNI demonstrate that GDOT-Net outperforms the compared state-of-the-art methods in identifying structural-functional misalignments and disorder-specific subnetworks.

## 4. Beyond Graph Vocabulary: Embedded Token Flow for Graph Foundation Models

- Authors: Haonan Yuan, Qingyun Sun, Jingsheng Zhang, Xingcheng Fu, Tianyu Chen, Peng Cui, Jianxin Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-12
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.5586632240116267
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19690v1
- PDF: https://arxiv.org/pdf/2612.19690v1
- Local PDF: pdf/2026-12-15_04_Beyond Graph Vocabulary_ Embedded Token Flow for Graph Foundation Models.pdf

Graph Foundation Models seek to transfer knowledge across diverse graph domains and tasks, yet their generalization and scaling abilities remain largely limited by the absence of a unified and extensible token interface. Although the great success of Large Language Models suggests tokenization as a simple but powerful scaling principle, graph tokens differ fundamentally from language tokens: they lack explicit supervision, emerge at multiple structural scales, and vary with target contexts, which makes the finite and discrete graph vocabulary set insufficient for modeling the open and continuous space of transferable graph semantics. To address these challenges, we propose FlowGFM, a token-flow framework that conditionally generates context-aware graph tokens in a continuous embedding space for few-shot GFM adaptation. To learn a transferable token interface without explicit token-level supervision, we propose a self-supervised pre-training mechanism to construct a multi-scale token memory. To extrapolate from the finite graph vocabulary set to an open token space, we establish the conditional continuous flow over token embeddings for contextual token generation. To selectively inject generated tokens without introducing negative transfer, we introduce sparse-attentive token prompting for contextual fine-tuning. Extensive experiments on extreme few-shot node and graph classification tasks demonstrate that FlowGFM outperforms 16 state-of-the-art baselines on seven benchmarks in terms of effectiveness, robustness, and efficiency.

## 5. BioScout: Agentic Evidence Navigation for Biomedical Knowledge Graph Link Prediction

- Authors: Pengcheng Wu, Jiahua Rao, Yuedong Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.5298106311257547
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20542v1
- PDF: https://arxiv.org/pdf/2612.20542v1
- Local PDF: pdf/2026-12-15_05_BioScout_ Agentic Evidence Navigation for Biomedical Knowledge Graph Link Prediction.pdf

Link prediction over biomedical knowledge graphs (KGs) supports drug repurposing, drug-drug interaction prediction, and target discovery. Compared with general KGs, biomedical KGs involve specialized relation semantics, with query-relevant evidence often sparse and distributed across multiple hops. Large language models (LLMs) can leverage biomedical knowledge and entity semantics but cannot process a full KG, requiring a compact, query-specific evidence subgraph. Most methods either fix evidence before prediction, preventing refinement during reasoning, or generate post-hoc explanations that cannot inform prediction. Here, we introduce BioScout, an agentic framework that integrates multi-turn evidence acquisition from query-relevant KG regions with relation prediction within a single trajectory. We further design two complementary tools for biomedical KGs that expose relation-diverse connecting paths and type-matched structural analogies. The agent is trained in three stages comprising biomedical knowledge adaptation, KG interaction behavior cloning, and agentic policy optimization. Experiments on three public biomedical benchmarks show that BioScout outperforms all baselines, while a single checkpoint consistently outperforms same-scale LLM baselines across heterogeneous relation-prediction tasks on PrimeKG. Ablations and evidence interventions further validate the training pipeline and confirm that predictions depend on query-relevant graph evidence.

## 6. A Generalizable Cell Segmentation Foundation Model Enables Cell-resolved Profiling across Microscopy Modalities

- Authors: Linshan Wu, Cheng Jin, Yihui Wang, Junlin Hou, Qian Zeng, Zhixuan Chen, Shu Yang, Jiaxin Zhuang, Yingcong Chen, Xi Wang, Hao Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.4805139321864327
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19181v1
- PDF: https://arxiv.org/pdf/2612.19181v1
- Local PDF: pdf/2026-12-15_06_A Generalizable Cell Segmentation Foundation Model Enables Cell-resolved Profiling across Microscopy Modalities.pdf

Characterizing cellular heterogeneity requires resolving the molecular phenotypes, morphology, and spatial organization of individual cells in diverse microscopy images. Precise cell segmentation is fundamental to these analyses, yet the scarcity and limited diversity of labeled microscopy datasets significantly constrain the generalizability of existing models. Here we introduce MicroAtlas, a generalizable cell segmentation foundation model that pioneers the use of large-scale unlabeled microscopy images to support cell-resolved profiling across diverse microscopy modalities. We first curate MicroAtlas-2B, a large-scale dataset comprising 5 million microscopy images from 45 diverse sources, encompassing heterogeneous types of cells, tissues, stains, and imaging modalities. By generating over 2 billion cell masks in the MicroAtlas-2B dataset, we transfer segmentation knowledge from limited labeled data to massive unlabeled data via a simple-yet-effective semi-supervised learning framework, thereby establishing a powerful and generalizable cell segmentation foundation model. Without any further manual annotation for task-specific training, MicroAtlas effectively improves transcript coverage and marker recovery in spatial transcriptomics analysis, supports cell phenotyping and tumor-immune spatial analysis in multiplexed protein imaging, and enhances morphological profiling of drug-perturbed cancer cells. MicroAtlas can further extend to joint nuclear segmentation and classification in histological images, yielding nuclear composition profiles across different cancer types. Overall, our study opens a promising avenue for advancing cell segmentation in microscopy images and establishes a powerful tool for cell-resolved profiling across microscopy modalities.

## 7. Causal Discovery with Metadata-Informed Latent Types

- Authors: Philippe Brouillard, Alexandre Drouin, Dhanya Sridhar
- Source: arxiv
- Venue type: preprint
- Journal: Proceedings of the 42nd Conference on Uncertainty in Artificial Intelligence, PMLR 337:785-818, 2026
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.4668484457595996
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20973v1
- PDF: https://arxiv.org/pdf/2612.20973v1
- Local PDF: pdf/2026-12-15_07_Causal Discovery with Metadata-Informed Latent Types.pdf

Causal discovery seeks to recover causal structure from data but the underlying graph is typically identifiable only up to its Markov equivalence class. Yet real-world systems often exhibit redundancy, where groups of variables share similar causal roles. We introduce a Bayesian causal discovery framework that leverages variable-level metadata to infer latent types and constrain causal interactions across variables. We model causal graphs as type-consistent DAGs and propose t-DiBS, a fully differentiable method that jointly learns variable types, graph structure, and metadata representations. Our approach enables principled uncertainty quantification and integrates expressive neural models for metadata. We provide theoretical results showing that, under structured assumptions, metadata combined with typing can improve identifiability beyond classical limits. Empirically, we demonstrate improved performance over standard causal discovery methods on synthetic and pseudo-real datasets, with detailed analysis demonstrating the benefit of joint type and structure learning. These results establish metadata-driven typing as a principled approach to identifiable causal discovery.

## 8. Unraveling the growth mechanisms of complex networks with information thermodynamics

- Authors: Zhang Zhang, Ran Xu, Weiwei Gu, Manlio De Domenico, Jiang Zhang, Yizhuang You
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-12
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.4152815033615855
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20057v1
- PDF: https://arxiv.org/pdf/2612.20057v1
- Local PDF: pdf/2026-12-15_08_Unraveling the growth mechanisms of complex networks with information thermodynamics.pdf

Complex networks underpin natural and social systems, enabling the transport of energy, matter, and information. Yet generative models usually learn wiring patterns and let function emerge afterwards, limiting functional design and mechanism inference. Recent work shows network partition functions characterizing information thermodynamics can capture information flow and diffusion dynamics across scales. Here we make this descriptor generative. Guided by the diffusion-based partition function $Z(τ)=\mathrm{Tr}(e^{-τL})$, a neural generator grows networks node by node, exposing attachment probabilities as interpretable growth rules. Comparisons with established network-generation theories show that the framework can infer data-consistent mechanisms and refine standard hypotheses, rather than merely reproduce target graphs. It also designs networks with prescribed dynamical properties and produces function-matched synthetic data that improves downstream graph learning tasks. This interpretable framework generates networks from prescribed dynamics, with potential uses in biological, social and technological systems where generative mechanisms remain hidden and task-relevant datasets are scarce.

## 9. SCLineage integrates hierarchical lineage inference with conditional cell-state generation

- Authors: Xichen Yan, Mengran Li, Bingo Wing-Kuen Ling, Fuji Yang, Stan Z. Li, Zelin Zang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: q-bio.GN
- Relevance: 3.252435091597526
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19119v1
- PDF: https://arxiv.org/pdf/2612.19119v1
- Local PDF: pdf/2026-12-15_09_SCLineage integrates hierarchical lineage inference with conditional cell-state generation.pdf

We introduce SCLineage to predict how an observed cell might develop along a specified branch. It learns a hierarchy of cell states from single-cell transcriptomes and uses the resulting paths to pair cells during training and condition a generative flow model. In a synthetic benchmark, SCLineage recovered the known branching structure and developmental order. Across 978 day-4 clones in mouse hematopoiesis, the mean total variation distance between predicted and barcode-linked day-6 fate distributions was 12.4% lower with SCLineage than with Monocle3. The model achieved the highest mean nearest-neighbour precision and recall on all three held-out days and ranked first in ten of twelve comparisons across four population metrics. Changing the requested path redirected predictions from the same source cells towards different branches. When fitted separately to an independent pancreatic time course, SCLineage also improved coverage of cell states at the held-out stage.

## 10. MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery

- Authors: Yuan Le
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 3.249235965644309
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.21466v1
- PDF: https://arxiv.org/pdf/2612.21466v1
- Local PDF: pdf/2026-12-15_10_MARL-CD_ Cooperative Multi-Agent Reinforcement Learning for Causal Discovery.pdf

Score-based causal discovery from observational data seeks a directed acyclic graph (DAG) minimizing a regularized goodness-of-fit score over a super-exponential search space. Existing single-agent reinforcement learning (RL) methods face sharp trade-offs: one-shot graph decoders (RL-BIC) suffer from $O(d^2)$ credit assignment and wasted cyclic evaluations; ordering-based policies (CORL) incur $O(d^3)$ autoregressive decoding over complete super-DAGs; and stateless continuous policy gradients (ALIAS) sacrifice data conditioning, node-level credit assignment, and matched-budget efficiency. We introduce MARL-CD, a cooperative multi-agent RL framework casting DAG discovery as a variable-level Markov game on the strict DAG manifold $\mathbb{D}_d$. Assigning one parameter-shared agent per variable with complete 1-step operators (Add, Delete, Reverse, No-Op), MARL-CD guarantees 100% acyclicity at every step via Two-Phase Conflict-Resolved DAG Coordination, replaces soft matrix-exponential penalties with exact reachability masking, and enables node-level credit assignment via exact/counterfactual BIC decomposition and potential-inspired shaping. A permutation-equivariant, shared-graph CTDE architecture combining observational priors, a Transformer encoder, and BidirectionalDynamicGCN is trained with MAPPO, Boltzmann elite warm-starts, topological macro-relocation (OrdElite), and GMM-rectified distillation. Across nine linear ($d=12,30$), nonlinear (QR/GPR), and Sachs benchmarks over 50 seeds against 13 baselines from six paradigms, MARL-CD cuts SHD by 4x-14x over RL-BIC (3.6x-9.2x in full-budget audits at ~20x fewer evals), matches or outperforms CORL-2 on 8/9 benchmarks (up to 7.2x fewer evals), beats 2026 foundation models on 8/9 benchmarks ($p<10^{-7}$) with 100% valid DAGs, and outperforms ALIAS on 6/6 10-12 node and Sachs tasks under matched budgets.

## 11. Cross-Marker Correlation Improves Masked Autoencoding of Multiplexed Images

- Authors: Adriano Martinelli, Marianna Kruithof-de Julio, Marianna Rapsomaniki
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-08
- DOI: Unavailable
- Categories: cs.CV, q-bio.QM
- Relevance: 3.2331498798152447
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19160v1
- PDF: https://arxiv.org/pdf/2612.19160v1
- Local PDF: pdf/2026-12-15_11_Cross-Marker Correlation Improves Masked Autoencoding of Multiplexed Images.pdf

Masked autoencoders (MAEs) are increasingly applied to multiplexed tissue images, although their standard reconstruction objective was developed for natural images and does not explicitly account for the distinct statistical and biological properties of multiplexed tissue images. To address this gap, we augment MAE pretraining with an auxiliary loss for predicting whole-tile cross-marker correlations from partially masked imaging mass cytometry images and examine signal-conditional reconstruction loss weighting. We evaluate frozen representations in lung (Cords) and breast (Danenberg) cancer cohorts using tile-level cell-type abundance regression and patient-level clinical classification. Using common downstream readouts, we compare our models against vanilla MAEs, channel statistics, untrained encoders and VirTues, a foundation model for spatial proteomics. To distinguish objective effects from model capacity, we vary encoder and decoder capacity independently, evaluating four configurations. Correlation supervision improves five-fold mean scores at every matched capacity across all six endpoints. Furthermore, the smallest correlation-supervised MAE exceeds every evaluated vanilla configuration in mean score across all six endpoints, and VirTues on five of six. Simple image statistics remain competitive, with channel correlations achieving higher mean scores than the default vanilla MAE and VirTues on several endpoints. Signal-conditional weighting improves vanilla MAE abundance prediction on Cords but provides no additional benefit alongside correlation supervision. Increasing encoder capacity improves abundance prediction, whereas decoder scaling yields smaller gains on average. These results show that adapting the training objective provides larger and more consistent gains than increasing model capacity, while highlighting the importance of statistical and untrained controls.

## 12. SameAs Is Not Enough: Relational Role-Guided Message Passing for Entity Alignment Foundation Models

- Authors: Yuanning Cui, Zequn Sun, Wei Hu, Kexuan Xin, Yanchun Xie, Ziniu Chen, Ming Li, Daoyong Fu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.223379653386803
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.21571v1
- PDF: https://arxiv.org/pdf/2612.21571v1
- Local PDF: pdf/2026-12-15_12_SameAs Is Not Enough_ Relational Role-Guided Message Passing for Entity Alignment Foundation Models.pdf

Entity alignment foundation models aim to align unseen knowledge graph (KG) pairs by using known seed alignments as anchors. However, existing anchor-conditioned models initialize active anchors uniformly, leaving their heterogeneous structural roles implicit in cross-KG reasoning. To make these roles explicit, we propose R2MP, a relational role-guided message-passing framework that uses query-conditioned role embeddings for anchor initialization and role-pair channels for cross-KG propagation. R2MP clusters all entities in each KG according to their relation-incidence patterns and summarizes each resulting role using a sparse role profile. Role guidance is incorporated at both the representation and propagation levels. At the representation level, a query-conditioned role instantiation module interprets each profile under the current relation context and produces role embeddings for anchor initialization. At the propagation level, a role-pair encoder transforms observed role correspondences into channels for cross-KG message passing. Extensive experiments on 29 EA datasets support the effectiveness and transferability of R2MP across diverse EA settings.

## 13. Automated Knowledge Graph Construction for Job Recommendation

- Authors: Roan Schellingerhout, Mesut Kaya, Toine Bogers, Francesco Barile, Nava Tintarev
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: 10.1145/3862322.3863701
- Categories: cs.AI
- Relevance: 3.223208693129924
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22270v1
- PDF: https://arxiv.org/pdf/2612.22270v1
- Local PDF: pdf/2026-12-15_13_Automated Knowledge Graph Construction for Job Recommendation.pdf

Graph neural networks (GNNs) have become increasingly popular for job recommendation in recent years, due to their strong ranking performance and ability to incorporate structured and unstructured data. However, these models require graphs as input, which can be costly to create. To alleviate this downside, we introduce a pipeline that makes use of large language models (LLMs) to automatically generate knowledge graphs from textual data. We then train and evaluate a GNN on the graphs generated by three different LLMs using three different prompting strategies and compare its performance to traditional text-based models. We also evaluate the user- and provider-side fairness of the GNN trained on the different model-prompt combinations and again compare to text-only baselines. Our results show that a GNN trained on automatically generated knowledge graphs strongly outperforms text-only baselines in terms of ranking performance, while showing varying levels of user- and provider-side fairness depending on the configuration.

## 14. Unsupervised Concept Discovery with Dirichlet Concept Diffusion Models

- Authors: Yuchong Geng, Ao Tang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-12
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.2159709413730413
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20190v1
- PDF: https://arxiv.org/pdf/2612.20190v1
- Local PDF: pdf/2026-12-15_14_Unsupervised Concept Discovery with Dirichlet Concept Diffusion Models.pdf

We show that a generative model can discover concepts from data in an unsupervised setting while learning to generate. The Dirichlet Concept Diffusion Model (DCDM) embeds concept discovery into diffusion-based generation. DCDM learns concept centers and infers a Dirichlet distribution over them for each input. The resulting weighted center shapes the forward diffusion mean and reverse denoising process, so components are learned through the same evidence lower bound used to model the data. The method uses no class labels, attribute annotations, captions, pretrained text-to-image priors, or semantic concept supervision. Analysis shows how the formulation preserves concept-level information along diffusion paths and reduces denoising ambiguity, creating pressure for concept centers to capture stable modes. Experiments across diverse image domains show that the learned components form coherent prototypes, support interventions, and reflect recurring visual structure. Code is available at https://github.com/Yuchong-Geng/dcdm.

## 15. PACO: Partial-order-Augmented Continuous Optimization for Differentiable Causal Discovery

- Authors: Xiaoxuan Li, Junda Wu, Julian McAuley, Lina Yao, Tong Yu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-12
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.2032103355224892
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19650v1
- PDF: https://arxiv.org/pdf/2612.19650v1
- Local PDF: pdf/2026-12-15_15_PACO_ Partial-order-Augmented Continuous Optimization for Differentiable Causal Discovery.pdf

Differentiable structure learning transforms DAG discovery from a combinatorial search into a continuous optimization problem, enabling gradient-based recovery of causal structures. In many applications, researchers possess partial-order priors over the variables (e.g., from biological signaling cascades or temporal ordering), which substantially narrow the space of plausible causal graphs. Existing approaches integrate such priors by decomposing the prior order graph into a collection of paths and evaluating prior-aware acyclicity constraints path by path; this is correct but its constraint-evaluation cost scales linearly with the number of induced maximal paths, a bottleneck for multi-chain priors. We propose PACO, Partial-order-Augmented Continuous Optimization, which encodes the same partial-order compatibility through a single masked-reachability matrix, that masks the matrix exponential of the learned graph by the strict transitive closure of the prior. The constraint and its Frechet-adjoint gradient are computed in a single $2d{\times}2d$ block matrix exponential whose dominant cost is independent of the number of induced prior paths. We prove that PACO has the same exact zero-level feasible set as the path-decomposition formulation. Across synthetic and real-data experiments under matched priors and dataset seeds, PACO matches path-decomposition on structural recovery and substantially reduces wall-clock cost in multi-chain prior settings.

## 16. GLaD: Global Latent Diffusion for Flexible Reasoning

- Authors: Anika Misra, David Jurgens
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.1973255674250476
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20502v1
- PDF: https://arxiv.org/pdf/2612.20502v1
- Local PDF: pdf/2026-12-15_16_GLaD_ Global Latent Diffusion for Flexible Reasoning.pdf

Long chain-of-thought reasoning improves LLM performance but requires slow, expensive inference, since tokens are generated one-by-one. Furthermore, autoregressive methods impose sequential generation on reasoning tasks that need not follow a linear order. Recent latent diffusion methods explore reasoning in a continuous space, but reasoning steps are still generated sequentially. We propose GLaD (Global Latent Diffusion), which learns to compress entire reasoning chains of up to 5,000 tokens into a small number of latent blocks (2 to 14), and then generate these latent representations in parallel with a diffusion model. GLaD also incorporates hierarchical configurations, inspired by top-down, coarse-to-fine reasoning. On Llama-3.1-8B, GLaD demonstrates not only estimated inference speedups of up to 165x, but also improved reasoning performance on most configurations compared to an autoregressive chain-of-thought baseline. These results demonstrate the potential of global latent diffusion to improve both reasoning accuracy and efficiency.

## 17. CASCADE: Calibration-Aligned, Structure-Aware, Self-Consistent Refinement of Noisy Knowledge Graphs

- Authors: Haji Gul, Piotr Koniusz
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.170975999662412
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22468v1
- PDF: https://arxiv.org/pdf/2612.22468v1
- Local PDF: pdf/2026-12-15_17_CASCADE_ Calibration-Aligned, Structure-Aware, Self-Consistent Refinement of Noisy Knowledge Graphs.pdf

Knowledge graphs (KGs) are contaminated by erroneous triples that degrade downstream tasks such as Knowledge Graph Completion (KGC). Existing LLM-based cleaners rely on a single greedy judgment, accept uncalibrated answers, and refine triples using semantic similarity alone, neglecting uncertainty and graph structure. We propose CASCADE (Calibration-Aligned, Structure-Aware, Self-Consistent Adaptive Detection and rEfinement), a neuro-symbolic framework that (1) aggregates K stochastic self-consistency reasoning chains into a soft vote, using disagreement entropy as an uncertainty signal; (2) fuses the LLM vote with GNN-style structural plausibility and calibrates the result to minimise Expected Calibration Error (ECE); (3) uses an adaptive abstention gate to defer low-confidence decisions for review; and (4) refines flagged triples using semantic similarity, structural plausibility, and LLM agreement, committing a correction only when it clears an acceptance threshold. On WN18RR and FB15k-237 under 10%, 20%, and 30% injected noise, CASCADE improves noise-detection F1 over the strongest prior LLM-based detector (LLM_sim) by up to 2.7 points, reduces ECE by 70%, and lifts refinement accuracy by 4 to 6 points. It yields the best downstream KGC performance among all evaluated noise-handling baselines, most notably under high-noise conditions, where reliable uncertainty estimates matter most.

## 18. SCALE Catalysis: A Community Framework for Evolving Knowledge

- Authors: Hongliang Xin, Frederick G. Baddour, Elizabeth J. Biddinger, Juliana S. A. Carneiro, Fanglin Che, Kamal Choudhary, Sutanay Choudhury, Phillip Christopher, Massimiliano Delferro, Raúl Díaz, Rui Ding, Anatoly I. Frenkel, Rebecca Fushimi, Joseph A. Gauthier, Bryan R. Goldsmith, Rajamani Gounder, Lars C. Grabow, G. T. Kasun Kalhara Gunasooriya, Tanjin He, Guoxiang Hu, Ayman M. Karim, John R. Kitchin, Heather J. Kulik, Stephanie Kwon, Jaehyung Lee, Wan-Lu Li, Suljo Linic, Chong Liu, Cong Liu, Fudong Liu, Andrew J. Medford, Tianyou Mou, Sukrit Mukhopadhyay, Mariefel V. Olarte, Joel A. Paulson, Jiayu Peng, Cory Phillips, Marc D. Porosoff, Long Qi, Robert M. Rioux, Joshua A. Schaidle, Marcel Schreier, Yuyan Shao, Wendy J. Shaw, Kara J. Stowers, Ji Su, Tibor Szilvási, Johannes Voss, Kirsten T. Winther, Qin Wu, Victor M. Zavala, Zisheng Zhang, Huiyuan Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.DL, cond-mat.mtrl-sci, cs.AI, physics.chem-ph
- Relevance: 3.1343823940999394
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.21094v1
- PDF: https://arxiv.org/pdf/2612.21094v1
- Local PDF: pdf/2026-12-15_18_SCALE Catalysis_ A Community Framework for Evolving Knowledge.pdf

Science advances by connecting observations to explanations and revisiting those connections as new evidence emerges. Yet the context needed to interpret and reuse scientific findings is unevenly preserved across publications, laboratory records, and data repositories. Herein, we introduce SCALE (Shared Concepts, Attributes, and Links with Evidence), a community-driven framework for evolving scientific knowledge, with catalysis as a testbed. SCALE employs a two-layer schema with a science kernel for general concepts, such as observations and claims, and a module for catalysis-specific vocabularies. SCALE uses this schema to organize scientific records into knowledge graphs that connect methodologies, experimental observations, computational predictions, and scientific claims, while preserving their context, provenance, and uncertainties. Building on existing ontologies and data resources, SCALE integrates three recurring tasks: developing the schema, organizing source information into structured records, and querying the resulting graphs. In this framework, AI agents prepare and evaluate proposed revisions in response to new scientific findings, laboratory needs, and community feedback, then implement changes after human approval. The repository brings together specifications, agent skills, and tools in versioned releases, supporting continued revision of the schema and curated records while keeping earlier interpretations traceable. SCALE helps researchers query scientific knowledge, identify sources of disagreement, generate hypotheses, and plan experiments.

## 19. Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs

- Authors: Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil, Hanif Muhammad Zhafran, Muhammad Risqi Firdaus, Nur Ahmadi, Achmad Imam Kistijantoro, Rahmat Mulyawan, Dessi Puji Lestari, Mehdi Saligane, Gregory Kielian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 3.119135348069752
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20658v1
- PDF: https://arxiv.org/pdf/2612.20658v1
- Local PDF: pdf/2026-12-15_19_Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs.pdf

Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES+ by extracting last token activations across layers and measuring cross-lingual representational geometry using silhouette scores, complemented by dendrograms. We study 79 languages spanning diverse linguistic properties and evaluate 6 LLMs varying in architecture and property. We find that Residual Post MLP representations yield clearer and more stable trajectories than other extraction points, making multilingual interpretability analysis more reliable. We also show that interactions among multilingual text representations depend on certain specific factors related to both the linguistic features of the inputs and the architectural design choices of the models. Our study establishes a foundation for large-scale model interpretability analysis and provides groundwork insights for the further development of large language models.

## 20. FuseCorrect: Beyond Pointwise Recovery for Layer-Pruned LLMs via Causal Token-Graph Unrolling

- Authors: Jie Wang, Longyi Liu, Hongxiang Peng, Jun Wu, Jiangtao Wen, Yuxing Han
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-12
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.100156915730871
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19916v1
- PDF: https://arxiv.org/pdf/2612.19916v1
- Local PDF: pdf/2026-12-15_20_FuseCorrect_ Beyond Pointwise Recovery for Layer-Pruned LLMs via Causal Token-Graph Unrolling.pdf

Layer pruning deletes a contiguous segment of decoder layers, shortening every token's forward path but leaving the retained layers with inputs they were never trained to consume. Existing boundary correctors -- channel alignment, per-token replacement -- are pointwise: they repair token-local mismatch but cannot, by construction, reproduce the cross-token response of the removed self-attention sublayers. Reinserting attention would restore that response at exactly the cost pruning seeks to remove. We introduce FuseCorrect: from a shared anchor produced by closed-form channel alignment, a pointwise affine branch and a causal token-graph branch run in parallel. The graph branch learns sparse local connectivity from feature distances and unrolls graph-smoothness-inspired diffusion updates, giving constrained cross-token refinement at a cost linear in sequence length. Across five OPT and Llama backbones under seven-layer compression, FuseCorrect trains only 0.21-0.53M parameters -- 20-49 times fewer than fine-tuned LinearPatch (LP+FT) -- yet attains the lowest six-corpus aggregate perplexity (up to 24% below LP+FT) and the highest mean multiple-choice accuracy among evaluated compressed methods on every backbone. Controlled ablations further show that its learned connectivity contributes beyond added pointwise capacity and fixed local topologies.

## 21. Encode to Decode: Scalable Knowledge Graph Foundation Models from Embedding Models

- Authors: Jaejun Lee, Joyce Jiyoung Whang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.085219694511797
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22051v1
- PDF: https://arxiv.org/pdf/2612.22051v1
- Local PDF: pdf/2026-12-15_21_Encode to Decode_ Scalable Knowledge Graph Foundation Models from Embedding Models.pdf

Hyper-relational knowledge graphs (HKGs) effectively represent complex facts. While inferring new knowledge in HKGs is a critical problem, current methods cast it as a simple link prediction, assuming that nearly all entities and relations within a fact are known, leaving only a single blank to be filled. However, this restricted assumption may not hold in real-world scenarios in which multiple, or even all, constituent components of a fact may be missing simultaneously. To bridge this gap, we introduce a task called fact generation: generating a valid hyper-relational fact from an arbitrarily masked query, i.e., completing a partially observed fact or generating a fact from scratch. We propose MUZE, the first generative representation learning method for HKGs that learns to model the probability distributions of missing components conditioned on the local fact components and global structure of HKGs via a masked discrete diffusion. MUZE models both the intra-fact dependencies by contextual message passing and inter-fact correlations by aggregating stochastically sampled contexts. MUZE seamlessly unifies link prediction and fact generation within a single training framework, achieving state-of-the-art performance on standard HKG link prediction benchmarks and outperforming LLM-based baselines in generating novel and correct facts.

## 22. MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models

- Authors: Dengzhe Hou, Kazunori D Yamada
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG, cs.NE
- Relevance: 3.0626597873785846
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20369v1
- PDF: https://arxiv.org/pdf/2612.20369v1
- Local PDF: pdf/2026-12-15_22_MSP_ From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models.pdf

Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture baselines solved none of the 11 architecture and joint tasks, while coding agents passed up to 28 of 33 runs. In case studies, agents' architecture edits lifted Uni-Mol chirality AUROC from chance to above 0.87 and recovered overlapping cells in Cellpose-SAM, where fixed-architecture baselines failed. These results show that a model's input representation and output space bound what weight editing can repair. MSP makes the architecture an editable target for zero-gradient repair, and MSP-Bench offers a common protocol to test when joint edits are needed and whether they preserve normal behavior.

## 23. Zero-Shot Logical Reasoning for Arbitrarily Structured Queries on Knowledge Graphs

- Authors: Seheon Kim, Jaejun Lee, Joyce Jiyoung Whang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.048848288289845
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22311v1
- PDF: https://arxiv.org/pdf/2612.22311v1
- Local PDF: pdf/2026-12-15_23_Zero-Shot Logical Reasoning for Arbitrarily Structured Queries on Knowledge Graphs.pdf

Real-world complex logical query answering (CLQA) requires reasoning over arbitrarily structured existential first-order (EFO) queries on unseen knowledge graphs (KGs). However, existing methods are often restricted to tree-shaped queries or fixed KGs. Moreover, they often rely on link predictors designed to predict a missing entity for a single triplet, making them suboptimal for queries involving multiple atoms that form complex structures. We propose VASIL, the first foundation model for CLQA designed to directly answer EFO queries with arbitrary structures in a zero-shot manner. Given an EFO query on a KG, VASIL autoregressively infers probability distributions of the variables while jointly predicting mutually dependent variables. At each step, it labels the entities and relations in the KG based on the atoms involving the variables being resolved and performs message passing over the labeled KG. The resulting representations are used to resolve the variables, yielding predictions conditioned on both the KG and the query. To train VASIL across diverse query structures, we construct queries by merging multiple random walks, a procedure that theoretically covers all conjunctive EFO query structures. Because variables are predicted based solely on the structures of the query and the labeled KG, VASIL can perform CLQA on KGs containing unseen entities and relations. Experiments on 37 benchmarks show that VASIL outperforms baselines in answering queries requiring reasoning beyond simple link prediction, including non-tree-shaped or multi-free-variable queries.

## 24. From Pixels to Structure: Compact State-Space Memory for Video World Models

- Authors: Qinwei Ma, Meiqi Gu, Jingzhe Shi, Yinqi Lai, Hazel Yim-Hei Chan, Alex Lamb
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.024941689383809
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.21326v1
- PDF: https://arxiv.org/pdf/2612.21326v1
- Local PDF: pdf/2026-12-15_24_From Pixels to Structure_ Compact State-Space Memory for Video World Models.pdf

Video world models predicting agent views should have effective memory of the space. Past image views offer abundant visual evidence for the world but each capturing only a partial view, requiring the world model to extract the underlying shared environment: its layout, appearance, and geometry: these are naturally compacted. However, existing DiT-based world models might be limited by transformer algorithm capacity, with no prior designed for such compact nature. A question comes: can these models be augmented with light and compressed representations that offer extracted and useful information about the environment? We introduce state-space memory to learn such an accumulated representation implicitly and use it to condition a diffusion world model alongside visual context. Context frames provide detailed visual evidence, while state-space memory learns to represent the underlying environment structure shared across views. We evaluate our approach across video world modeling settings and observe improved generation quality. These findings point toward video world models that learn to remember the shared world behind their observations, motivating memory representations grounded in the underlying structure of visual experience.

## 25. Kirchhoff-inspired Graph Neural Network for Building Energy Modeling

- Authors: Leandro Von Krannichfeldt, Vinay Sharma, Ján Drgoňa, Kristina Orehounig, Olga Fink
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: eess.SY, cs.LG
- Relevance: 3.0170291761546695
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.22185v1
- PDF: https://arxiv.org/pdf/2612.22185v1
- Local PDF: pdf/2026-12-15_25_Kirchhoff-inspired Graph Neural Network for Building Energy Modeling.pdf

Accurate multi-zone indoor temperature prediction supports energy-efficient building operation, but requires capturing thermal interactions whose effective behavior is difficult to specify in real buildings. Building topology identifies which zones exchange heat, while outdoor conditions, solar radiation, HVAC systems, and occupancy contribute through distinct physical mechanisms. Representing a building as a graph captures its connectivity, but does not by itself describe how different sources contribute to temperature evolution. Prescribing heat-transfer equations introduces additional assumptions that may limit the model's ability to capture unresolved or partially observed effects. The challenge is therefore to preserve the structure of thermal interactions while retaining sufficient flexibility to learn their behavior from measurements. We propose Kirchhoff-inspired Graph Neural Network (KGNN) that preserves building topology, typed thermal interactions, and additive temperature updates within a heat-balance formulation, while learning edge-level heat-flow functions directly from data. Rooms, outdoor environment, HVAC heating and cooling, HVAC ventilation, solar gains, and occupancy are represented as structured graph components, enabling distinct interaction mechanisms to be learned for different physical sources. We evaluate on an extensive real-world building dataset under varying data availability and operating conditions, comparing it against data-driven and physics-constrained baselines and conducting architectural ablations. The results demonstrate accurate and physically plausible predictions and show that more restrictive physical constraints can reduce predictive accuracy without improving physical consistency. These findings support preserving topology, interaction types, and heat-balance structure while learning the functions governing individual thermal contributions.

## 26. LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems

- Authors: Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, Raghuram Malpe Pai, Krishna Suman Dara
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.AI, cs.CR, cs.DC, cs.LG, cs.NI
- Relevance: 3.0149069328717837
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.21308v1
- PDF: https://arxiv.org/pdf/2612.21308v1
- Local PDF: pdf/2026-12-15_26_LatentJoin_ Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agen.pdf

Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a verifier node. Re-reading the merged context from raw tokens wastes compute, yet reusing precomputed Key-Value (KV) caches on Multi-Head Latent Attention (MLA) models raises three architecture, verification, and governance challenges. Shifting a worker branch in Rotary Position Embedding (RoPE) space breaks its earlier attention to the shared prompt and omits sibling attention. Existing repair methods such as CacheBlend unpack MLA's 512-dimensional cache vectors into per-head tensors, multiplying memory and network traffic by 8.89x (measured on 16-head DeepSeek-V2-Lite) and analytically up to 71.11x on 128-head DeepSeek-V3. Accepting remote KV caches also exposes the verifier to HijackKV poisoning, where hidden upstream directives steer decisions despite clean visible text. We present LatentJoin, a fork-join MLA architecture that repairs caches directly in compressed 512-dimensional space and enforces pre-load governance through a Spectral Latent-Cone Guard. Across 50 multi-agent triage and forensics tasks on DeepSeek-V2-Lite-Chat, LatentJoin speeds up single-node join Time-to-First-Token by 4.05x (4.28x on systems triage) while matching or beating CacheBlend in perplexity, KL divergence, and fact recall with 8.89x less KV memory. Over a live two-node TCP link, LatentJoin runs 6.38x faster than CacheBlend at 2K tokens and 10.41x faster at 4K tokens. Against standard, stealth, and scalar-damped adaptive HijackKV attacks, its Layer-3 Spectral Guard reduces attack success from 90%-95% to 0.0% with 0.0% false positives in 1.40 ms.

## 27. ClusterEncoder: Structured Latent Representation Learning for Memory-Centric and Compute-in-Memory AI Architectures

- Authors: Sara Ameli
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: nlin.PS, cs.LG
- Relevance: 2.995599321517112
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20549v1
- PDF: https://arxiv.org/pdf/2612.20549v1
- Local PDF: pdf/2026-12-15_27_ClusterEncoder_ Structured Latent Representation Learning for Memory-Centric and Compute-in-Memory AI Architectures.pdf

Autoencoders provide compact latent representations of high-dimensional data, but their continuous embeddings can be costly to store and process in resource-constrained AI systems. This paper introduces ClusterEncoder, a prototype-based framework that organizes latent representations around representative vectors while preserving within-cluster variation. The framework connects continuous representation learning with soft clustering and vector quantization and can be applied to different encoder architectures.
  We investigate fully connected, convolutional, and pretrained feature-extraction architectures using K-means, Gaussian mixture models (GMMs), and fuzzy C-means (FCM) on MNIST and STL-10. We also evaluate a two-stage variational autoencoder (VAE)-GMM approach against jointly trained VAE models.
  Results demonstrate that clustering performance depends on the interaction between representation quality and the clustering algorithm. On MNIST, GMM generally achieves the strongest performance among the evaluated clustering methods. The VAE-GMM approach also outperforms the evaluated Joint-VAE configurations across ACC, NMI, ARI, and AMI for both dense and convolutional encoders. On STL-10, pretrained and self-supervised representations show strong clustering performance.
  Finally, we present an analytical assessment of prototype storage and assignment computation for SRAM, compute-in-memory, and content-addressable memory architectures. The estimates highlight potential efficiency benefits and trade-offs involving prototype count, numerical precision, and peripheral overhead.
  Overall, this work examines the relationship between latent-space clustering performance and hardware-aware prototype-based inference.

## 28. CatalytOne: A Graph-Language Multimodal Model for Catalytic Materials

- Authors: Yanjie Li, Jian Xu, Shiming Xiang, Weijun Li, Cheng-lin Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG, cond-mat.mtrl-sci, cs.AI
- Relevance: 2.9942939430860562
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20583v1
- PDF: https://arxiv.org/pdf/2612.20583v1
- Local PDF: pdf/2026-12-15_28_CatalytOne_ A Graph-Language Multimodal Model for Catalytic Materials.pdf

Property prediction and inverse design are two core tasks in data-driven materials discovery, yet existing methods typically model them separately. In mainstream closed-loop inverse design systems, structure generation and property evaluation are often performed by two independent models. Differences in their representation spaces and data distributions may lead to mismatched domains of applicability, introducing distribution shifts and evaluation biases that reduce the reliability and stability of the generation-evaluation process. In this work, we propose CatalytOne, a graph-text multimodal large language model that unifies catalytic material property prediction and CIF-level inverse generation within a shared representation space. CatalytOne adopts a two-stage training strategy. In the first stage, multimodal supervised fine-tuning jointly learns property prediction and inverse design, capturing the bidirectional relationship between catalytic configurations and target properties within a shared representation space. In the second stage, Group Relative Policy Optimization (GRPO) is introduced together with a multi-objective reward function that accounts for factors such as the physical plausibility of generated CIFs, thereby improving structural quality. Experimental results demonstrate that CatalytOne achieves strong performance on both property prediction and inverse design tasks.

## 29. SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty

- Authors: Junzhao Huang, Tai Yu, Yiming Zhou, Ziyi Guo, Zhenhua Xu, Fengqi Yu, Yunyang Lu, Ziqian Gao, Changchun Zhou, Liang Xie
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9913508527023147
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.20394v1
- PDF: https://arxiv.org/pdf/2612.20394v1
- Local PDF: pdf/2026-12-15_29_SHORE_ Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty.pdf

Masked diffusion large language models (dLLMs) generate tokens in parallel by iteratively unmasking a response canvas within a fixed forward-pass budget. Abandoning left-to-right order introduces spatial uncertainty over where a response ends and which masked slots can be committed together. Ranking slots independently can cause premature truncation and same-pass repetition, whereas fixed blocks restrict lookahead and static positional schedules remain sensitive to canvas length. We propose SHORE, a training-free decoder that addresses both global boundary and local positional uncertainty without extra forward passes. Globally, change-point horizon pacing separates active content from tail padding, scales per-pass quotas by entropy, and reopens premature stops within budget. Locally, readout-aligned footprint repulsion spaces out uncertain near-duplicates without delaying confident adjacent tokens. At 64 passes, SHORE improves mean accuracy over the strongest baseline across four math and code benchmarks by 14.77 percentage points on LLaDA-8B and 17.54 on Dream-7B. It remains robust across the tested canvas lengths, transfers directly to Chinese math, and adapts to base models through a structural stopping rule. On a matched timing panel, 32-pass SHORE with horizon-guided dual KV caching achieves lower latency and higher pooled accuracy than 64-pass cached semi-autoregressive decoding. Our code is available at https://github.com/sugarblock233/SHORE.

## 30. One Adapter per Token: Plug-and-Play Multi-Concept LoRA Composition on Multimodal Diffusion Transformers

- Authors: Yerin Yoon, Ho Bae
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.982405774320932
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.21383v1
- PDF: https://arxiv.org/pdf/2612.21383v1
- Local PDF: pdf/2026-12-15_30_One Adapter per Token_ Plug-and-Play Multi-Concept LoRA Composition on Multimodal Diffusion Transformers.pdf

A LoRA adapter teaches a text-to-image model one new subject from a few photos, then loads and unloads without a trace. Creators train and share such adapters across companies and open communities, so generating one learned subject is easy. Generating two or more learned subjects in one image still fails: traits leak, positions go wrong, and identities drift. On the strongest open backbones, blending the adapters at tuned ratios only rescales each subject's update. Every token still receives every adapter. We reframe composition from blending adapters to binding, assigning each prompt word and each image patch to at most one owning concept. Three findings ground the binding. First, two adapters' updates collide rather than mix when summed on the same token, and the collision grows with training. Second, no tested merge weight escapes: an update below its trained strength loses its subject. Third, in the tested settings the base model, not the adapters, sets where each subject stands, as routing moves a subject less than a new seed does. From these findings we propose Token-Wise Exclusive LoRA Routing (TWLR), a generation-time binding with no retraining and no user-drawn layout. We also enable plug-and-play over a loaded LoRA library through the same binding. The prompt alone picks which adapters act, and adapters it never names never touch the image. On the MMDiT backbone FLUX, TWLR outperforms or matches every training-free composition method we test, on Qwen-Image it beats merging, and its Random Split configuration delivers most of the gain at 1.26x merging's cost.
