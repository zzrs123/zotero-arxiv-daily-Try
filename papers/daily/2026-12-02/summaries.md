# Paper Daily Reading - 2026-12-02

## 1. Tissue reconstruction with generative AI

- Authors: Tingyang Yu, Chanakya Ekbote, Nikita Morozov, Antonio Herrera, Jiashuo Fan, Albert Dominguez Mantes, Salvatore Novello, Hilal Ahmed Lashuel, Pascal Frossard, Stéphane d’Ascoli, Gioele La Manno, Maria Brbić
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1038/s41592-026-03332-2
- Categories: Single-cell and spatial transcriptomics, Cell Image Analysis Techniques, Gene expression and cancer classification
- Relevance: 3.780200076040093
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03332-2
- PDF: https://www.nature.com/articles/s41592-026-03332-2.pdf
- Local PDF: pdf/2026-12-02_01_Tissue reconstruction with generative AI.pdf

The spatial arrangement of cells is fundamental to their function, but single-cell RNA sequencing dissociates cells from their native spatial context. Here we present LUNA, a generative AI model that reconstructs tissue architecture from dissociated gene expression profiles by learning spatial priors from spatially resolved transcriptomics datasets. We validate LUNA by reconstructing the MERFISH mouse brain atlas comprising over 1.2 million cells, inferring the spatial locations of dissociated cells in a mouse central nervous system single-cell RNA sequencing atlas, and enriching the Slide-tags data by imputing the locations of nuclei lost during profiling. LUNA generalizes to previously unseen cell types in the MERFISH mouse brain atlas and to pathological samples, identifying regions of disease-associated alterations in a mouse model of Parkinson’s disease. Our results establish generative tissue reconstruction as an approach for overcoming current technological limitations in spatial biology and advancing our understanding of tissue organization and function.

## 2. Benchmarking Graph Self-Supervised Learning for Node-Level Tasks: Insights and a Strong Baseline

- Authors: Dmitry Eremeev, Gleb Bazhenov, Oleg Platonov, Artem Babenko, Liudmila Prokhorenkova
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.7173761621478207
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.02140v1
- PDF: https://arxiv.org/pdf/2612.02140v1
- Local PDF: pdf/2026-12-02_02_Benchmarking Graph Self-Supervised Learning for Node-Level Tasks_ Insights and a Strong Baseline.pdf

Self-supervised learning (SSL) has received notable attention in the graph machine learning community, enabling the efficient use of unlabeled data. However, evaluation setups vary significantly across studies, and baseline tuning often receives limited attention, making it difficult to draw reliable conclusions about model performance. In this paper, we reevaluate four representative graph SSL methods within a unified setup across a diverse set of node classification and regression tasks. We focus on rigorously tuning both SSL and supervised methods by employing enhanced GNN architectures and comprehensive hyperparameter optimization. We observe that, contrary to prior literature, two popular generative methods, MaskGAE and GraphMAE, regularly fail to outperform well-tuned supervised baselines under the linear probing evaluation protocol. In contrast, the contrastive methods BGRL and GRACE consistently perform better than both the generative methods and supervised baselines. We hypothesize that this discrepancy arises because BGRL and GRACE capture information from both graph structure and node features, whereas MaskGAE and GraphMAE focus on a single source of information. We support this hypothesis through an analysis on carefully designed synthetic data. Motivated by our observations, we advocate for designing SSL objectives that capture both feature and structural information. To verify the effectiveness of this approach, we propose a simple generative method, GrASP, which reconstructs both graph structure and node features. Despite its simplicity, GrASP outperforms all other evaluated approaches and can be considered a strong baseline in future studies.

## 3. RegChat: inferring cell–cell communication using intercellular and intracellular signaling-informed graph attention network

- Authors: Caiwei Zhen, Qing Hua Nie, Lihua Zhang
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1186/s13059-026-04366-7
- Categories: Single-cell and spatial transcriptomics, Gene Regulatory Network Analysis, Bioinformatics and Genomic Networks
- Relevance: 3.6846003219404446
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04366-7
- PDF: Unavailable
- Local PDF: Not downloaded

Single-cell and spatial multi-omics enable the delineation of intercellular and intracellular signaling in cell–cell communication (CCC). However, Many CCC methods infer interactions primarily from ligand–receptor expression, while integrating context-specific intracellular regulation remains challenging. Here, we introduce RegChat, a method that integrates transcriptomic and epigenomic data to infer spatially resolved CCC at single-cell resolution. Using a signaling-informed neural network with graph contrastive learning and bidirectional attention, RegChat accurately models multilayer signaling. Applied to diverse single-cell and spatial multi-omics datasets, RegChat outperforms existing methods resolves communication-associated cellular states in the brain and disease-associated niches in psoriatic skin and breast cancer.

## 4. Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs

- Authors: Tim Stelzner, Marian Renz, Felix Igelbrink, Martin Atzmueller
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CV
- Relevance: 3.674206283781709
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01472v1
- PDF: https://arxiv.org/pdf/2612.01472v1
- Local PDF: pdf/2026-12-02_04_Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs.pdf

3D Semantic Scene Graphs (3DSSGs) are an essential representation for embodied AI, effectively modeling environments by combining geometry, semantics, and relational information. Such 3DSSGs can be inferred using specialized heterogeneous Graph Neural Networks (Heterogeneous GNNs (H-GNNs)) by integrating complex, multi-modal sensory observations, which are increasingly augmented with external knowledge graphs (KGs) to improve relational reasoning. However, the black-box nature of these models obscures their internal decision-making processes, making it difficult to determine whether predictions genuinely rely on the integrated semantic priors or merely exploit sensor-data-based correlations. To address this transparency gap, we introduce a diagnostic evaluation framework for the systematic quantification of knowledge utilization in knowledge-augmented H-GNNs. We adapt existing Explainable AI (XAI) methods for heterogeneous graph structures and propose specialized metrics to quantify topological enrichment and semantic concept alignment. Our evaluation reveals a disconnect: without explicit architectural constraints, baseline models largely bypass the semantic structures of the Knowledge Graph (KG) in favor of learned, data-driven visual shortcuts. When we introduce architectural gating constraints to enforce semantic alignment, concept-level utilization drastically increases. Crucially, however, this enforcement triggers a substantial drop in relationship prediction performance. For the architecture and knowledge graph examined here, our findings question how effectively the integrated semantics are utilized, and they demonstrate that XAI can serve not only as a post-hoc descriptive tool but as a structural diagnostic instrument for examining symbolic knowledge integration in deep networks.

## 5. DAG-PnP: Plug-and-Play Causal Discovery with Diffusion Priors

- Authors: Nicolas Zilberstein, Ali Azizpour, Gonzalo Mateos, Santiago Segarra
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.550273535223912
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00302v1
- PDF: https://arxiv.org/pdf/2612.00302v1
- Local PDF: pdf/2026-12-02_05_DAG-PnP_ Plug-and-Play Causal Discovery with Diffusion Priors.pdf

Causal discovery from observational data is challenging: outside specific identifiable regimes the joint distribution does not uniquely determine a directed acyclic graph (DAG), and even when uniqueness holds the combinatorial search over DAGs is notoriously hard at finite sample sizes. These difficulties motivate structural priors beyond data fit. Continuous optimization methods such as NOTEARS and DAGMA enforce acyclicity via differentiable penalties but do not incorporate learned priors over graph structure. We propose DAG-PnP, a plug-and-play algorithm that combines gradient steps on a linear structural equation model (SEM) data-fidelity objective with a DAGMA acyclicity penalty. It then applies denoising steps from a diffusion model trained on weighted DAGs. A barrier-aware step-size rule handles the singular geometry near the DAGMA feasible boundary. We establish a local fixed-point convergence result for the deterministic iteration under denoiser regularity assumptions. On synthetic SEMs and real-world cell signaling data, DAG-PnP recovers more plausible DAG structures than DAGMA or NOTEARS alone.

## 6. Mapping disease critical spatially variable gene programs by integrating spatial transcriptomics with human genetics

- Authors: Hanbyul Lee, Haochen Sun, Xuewei Cao, Berke Karaahmet, Zhijian Li, Hans‐Ulrich Klein, Mariko F. Taga, Gao Wang, Philip L. De Jager, David Alan Bennett, Luca Pinello, Xin Jin, Rahul Mazumder, Kushal K. Dey
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1038/s41467-026-79696-y
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Spatial and Panel Data Analysis
- Relevance: 3.450549613247042
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79696-y
- PDF: Unavailable
- Local PDF: Not downloaded

Spatial gene expression patterns underlie tissue organization, development, and disease, yet current methods for detecting spatially variable genes (SVGs) lack the flexibility to capture multi-scale structure, ensure robustness across platforms, and integrate with genetic data to assess disease relevance. We present Spacelink, a unified framework that models spatial variability of a gene at both whole-tissue and cell-type resolution using an adaptive mixture of data-driven spatial kernels and summarizes it using an Effective Spatial Variability (ESV) metric. Spacelink achieved up to 3.2x higher detection power over eight existing global SVG and cell-type SVG methods while showing consistently superior FDR control across 34 different simulation settings and also showed superior cross-platform concordance in matched tissue Visium and CosMx datasets. Applied to 3 healthy CosMx human tissues (brain cortex, lymph node, liver), Spacelink revealed that SVGs are highly informative for 113 complex traits and diseases (average N = 340,406). Spacelink showed up to 2.2x higher disease informativeness over competing methods in tissue-relevant complex diseases and traits, conditional on putative non-spatial expression-level confounders. Applied to a mouse organogenesis Stereo-seq atlas (8 developmental stages), Spacelink identified 145 genes with stage-associated ESV within brain independent of mean expression, that are enriched in pathways like Wnt signaling and Rap1 signaling characterizing early and late development, respectively. Integration with in vivo Perturb-seq targeting 35 de novo ASD risk genes revealed that perturbations in excitatory neurons and astrocytes preferentially altered spatially structured downstream gene programs (1.7-2.2x higher average ESV across stages than other cell types), many of which were enriched for polygenic autism GWAS loci. In neurodegeneration, analysis of 32 Visium dorsolateral prefrontal cortex samples spanning Alzheimer's disease (AD) pathology stages identified 334 genes with decreasing ESV along amyloid burden (enriched for glycolysis) and 216 genes with decreasing ESV along tau tangle accumulation (enriched for apoptotic pathways). Several AD risk genes (PKM, CLU, GPI) showed conserved reductions in spatial variability with AD pathology in both human and 5xFAD mouse, with PKM linking to a colocalized splicing QTL and amyloid burden QTL variant. These results highlight the utility of Spacelink in decoding spatially variable gene programs that connect tissue architecture to disease genetics.

## 7. Sparse Autoencoders Find Causal, Lineage-Specific Context Features in Chromatin Foundation Models

- Authors: Nicole Ching, Ayushi Mehrotra
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-08-06
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.429938134055947
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00003v1
- PDF: https://arxiv.org/pdf/2612.00003v1
- Local PDF: pdf/2026-12-02_07_Sparse Autoencoders Find Causal, Lineage-Specific Context Features in Chromatin Foundation Models.pdf

Sparse autoencoders (SAEs) have produced important insights in language model interpretability, but their utility on transformers trained on scientific data remains underexplored. We extend the SAE-plus-causal-intervention toolkit to an epigenomics foundation model, EpiBERT, and ask whether it internally encodes a biologically meaningful contrast: in vitro (cell line) vs. in vivo (primary tissue) chromatin context. We train layer-wise Sparse Autoencoders with BatchTopK activations across six matched ATAC-seq conditions spanning blood, liver, and lymph lineages, introduce the Context Divergence Score---a contrastive $t$-statistic applicable to any probed transformer---to identify context-specific features, and validate them through causal ablation, linear context-steering, and three-level biological annotation (ChromHMM, HOMER, GO:BP). We find a depth-stratified context representation: context-specific features grow 3.8-fold from early to late layer (57 $\to$ 215 Bonferroni-significant), mirroring the late-layer concentration of high-level features in language model SAEs. Causal ablation of CDS-selected features yields a large effect, context-steering closes 11.2% of the prediction gap at $4.5{\times}$ above random, and biological annotation grounds the discovered features in lineage-defining transcription factors. These results demonstrate that the SAE methodology transfers cleanly from language to genomics, and that CDS provides a general primitive for identifying contrastive concepts in any probed transformer. Code is available at https://github.com/nicoleching515/gene_expression_predictions

## 8. Improving Multimodal Alignment for Foundation Models Via Indra Representation

- Authors: Jianglin Lu, Hailing Wang, Kuo Yang, Yitian Zhang, Yun Fu
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-30
- DOI: https://doi.org/10.1109/tpami.2026.3758756
- Categories: Multimodal Machine Learning Applications, Domain Adaptation and Few-Shot Learning, Topic Modeling
- Relevance: 3.417195945648957
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3758756
- PDF: https://arxiv.org/pdf/2604.04496
- Local PDF: pdf/2026-12-02_08_Improving Multimodal Alignment for Foundation Models Via Indra Representation.pdf

Recent studies have observed that unimodal foundation models trained with different architectures, objectives, and data modalities often learn highly convergent representations. While conceptually appealing, the specific form of convergent representations, as well as their ultimate convergent targets, remains unclear. In this work, we propose a structural perspective on representation convergence inspired by the philosophical metaphor of Indra's Net, which views entities as mutually defined through their relationships. We formalize this intuition through the Indra Representation Hypothesis, positing that well-trained unimodal foundation models implicitly encode a common relational structure of reality. To operationalize this hypothesis, we introduce the Indra Representation, a principled framework grounded in $\mathcal {V}$-enriched category theory. By modeling datasets as cost-enriched categories and constructing representations via the enriched Yoneda embedding, each sample is represented by its relational profile with respect to all others. We establish that the Indra Representation is faithful, complete, and structure-preserving. We further present a practical instantiation based on angular distances between foundation model embeddings, enabling dimension-free and model-agnostic alignment across modalities without joint training. A landmark-based approximation is introduced to improve scalability. Extensive experiments across unimodal, vision-language, and speech-language settings demonstrate consistent improvements on representation alignment, highlighting relational structure as the key invariant underlying representation convergence.

## 9. Mixture-of-Hierarchical Experts: Optimized Mamba Architecture for Vision Diffusion

- Authors: Yejun Jung, Dongyun Kim, Jinsun Park
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.381114258586263
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01271v1
- PDF: https://arxiv.org/pdf/2612.01271v1
- Local PDF: pdf/2026-12-02_09_Mixture-of-Hierarchical Experts_ Optimized Mamba Architecture for Vision Diffusion.pdf

Existing Mamba-based diffusion backbones primarily rely on sequential propagation, providing limited mechanisms for explicitly modeling spatial and multi-scale representations. We address this limitation by proposing Mixture-of-Hierarchical Experts (MoH), a Mamba-based diffusion backbone that introduces hierarchical Mamba scanning across multiple spatial resolutions. This hierarchy allows Mamba to capture complementary representations ranging from coarse global structure to fine-grained spatial details. However, the representations and computations required for denoising vary substantially across timesteps, making a fixed hierarchical computation suboptimal. Rather than using a fixed hierarchy, MoH organizes choices in representation scale, feature transformation, and Mamba propagation depth into a structured expert space. These choices are dynamically coordinated according to the denoising state, allowing both spatial representation and sequential processing to evolve throughout denoising. At comparable model scales, MoH substantially improves generation quality in both unconditional and text-conditional settings, reducing FID from 14.27 to 7.99 on CelebA-HQ $256\times256$ and from 41.80 to 20.00 on MS-COCO, while also reducing GFLOPs and inference latency. Code will be available at https://github.com/yejun2/Mixture-of-Hierarchical-Experts.

## 10. YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction

- Authors: Chaoyi Chen, Qiange Wang, Zihan Wang, Jingqi Gao, Hao Yuan, Xiaofei Gao, Zhenbo Fu, Peizheng Li, Ge Yu, Yanfeng Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.DB, cs.AI
- Relevance: 3.3463143196190708
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01727v1
- PDF: https://arxiv.org/pdf/2612.01727v1
- Local PDF: pdf/2026-12-02_10_YiGraph_ Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction.pdf

Due to the semantic complexity of graph data and the diversity of graph analysis algorithms, non-expert users struggle to effectively translate high-level business requests into executable graph analysis workflows. In particular, solving real problems typically requires a multi-stage workflow involving multiple graph algorithms and graph queries. This hinders the broader adoption of graph analytics algorithms. To bridge the gap between end users and graph analytics techniques, we present YiGraph, an agentic system for autonomous graph data analytics. YiGraph employs the LLM as intelligent coordination hub and deterministic graph analytics algorithms as its core computational engine. Through an algorithm-centric unified orchestration framework, it bridges high-level intent and low-level execution, enabling automatic construction of multi-stage workflows over diverse graph algorithms, dependency-aware intermediate data transforming, and robust multi-step execution with effective failure recovery model. Experiments on both publicly available benchmarks and a complex problem benchmark derived from real-world business scenarios show that YiGraph achieves accuracy comparable to human experts, reduces end-to-end deployment and execution overhead by 75.62%-95.74%, and improves accuracy by 0.33%-86.00% over representative agentic baselines.

## 11. MVCBench: a multimodal benchmark for drug-induced virtual cell phenotypes

- Authors: Bo Li, Qing Wang, Shihang Wang, Bob Zhang, Yuzhong Peng, Pinxian Zeng, Chengliang Liu, Mengran Li, Ziyang Tang, Xiaojun Yao, Chu‐Xia Deng, Qianqian Song
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-11-30
- DOI: https://doi.org/10.1038/s41467-026-80303-3
- Categories: Computational Drug Discovery Methods, Single-cell and spatial transcriptomics, Bioinformatics and Genomic Networks
- Relevance: 3.3356761029889603
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80303-3
- PDF: https://www.nature.com/articles/s41467-026-80303-3_reference.pdf
- Local PDF: pdf/2026-12-02_11_MVCBench_ a multimodal benchmark for drug-induced virtual cell phenotypes.pdf

Predicting how drugs reshape cellular states is central to virtual cell modeling, however, identifying representations that reliably capture these responses remains challenging. Here we introduce MVCBench, a systematic benchmark evaluating 24 drug and gene representation methods across nearly 1.1 million transcriptomic and morphological profiles. Here we show that representation effectiveness depends strongly on the cellular phenotype being predicted. Learned drug representations provide greater improvements in morphological prediction, while classical molecular fingerprints remain competitive for predicting drug-induced gene expression changes. Specialized gene representations can also match or outperform those derived from general-purpose foundation models. However, predictive performance declines substantially across unseen compounds, cell lines, assay plates and datasets, highlighting persistent barriers to generalization. Integrating transcriptomic and morphological information improves prediction, with optimal loss weighting and fusion strategies varying across prediction tasks. Together, MVCBench provides systematic evidence to guide representation selection and the development of more reliable, generalizable virtual cell models.

## 12. What and Where: Side-Decoupled Language-Image Pre-Training

- Authors: Jinghua Hou, Zhe Liu, Yuxiang Lu, Zhenya Yang, Hengshuang Zhao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.307154699966055
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.02243v1
- PDF: https://arxiv.org/pdf/2612.02243v1
- Local PDF: pdf/2026-12-02_12_What and Where_ Side-Decoupled Language-Image Pre-Training.pdf

Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works attempt to enhance the spatial capability of CLIP-style vision encoders. However, by incorporating both semantic and spatial information into the same patch tokens, these methods ultimately end up sacrificing one capability in exchange for the other. Taking inspiration from biological vision, where semantic ("what") and spatial ("where") information are processed by separate cortical pathways, we model the two information as decoupled token sets within a single encoder. We present Side-Decoupled Language-Image Pre-Training (SdLIP), a vision foundation model that decouples visual representation into a full set of patch tokens and a small set of learnable composer tokens. The composer tokens interact with the patch tokens and are aligned to language through captioning supervision on image-text pairs, while the patch tokens are preserved through spatial alignment with the pre-trained SSL backbone. SdLIP surpasses the spatial capability of DINOv3 backbone on depth estimation and semantic segmentation, matches SigLIP2 on general VQA, and achieves the best overall spatial intelligence while substantially improving robotic intelligence. These results suggest that decoupling the "what" and the "where" into complementary token sets inside one encoder is a practical method toward stronger visual representation for physical intelligence.

## 13. Reliable evaluation for small molecule machine learning

- Authors: Leopold Brinkmann, Rayk Kretzschmar, Jonas A. Emmert, Gordan Prastalo, Alberto Dalla Tomba, Fleming Kretschmer, Sebastian Böcker
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.2800004484460126
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01328v1
- PDF: https://arxiv.org/pdf/2612.01328v1
- Local PDF: pdf/2026-12-02_13_Reliable evaluation for small molecule machine learning.pdf

Cross-validation (CV) allows us to assess the generalizability of machine learning models for small molecule property prediction. Yet, checking whether evaluation results carry over to the target application domain is non-trivial. We introduce a method for comparing any CV split of small molecules against any chosen domain of application. We find that existing splitting methods produce test sets far from the application domain and are prone to data leakage. Next, we introduce a new splitting method based on Maximum Common Edge Subgraph (MCES) distances, and show that resulting CV splits align much better with the application domain of biomolecules. We evaluate five baseline and nine foundation models on different splits, and find that the strongest baseline consistently outperforms all but four of the foundation models on commonly used experimental datasets. All models show a drop of about 0.06 and 0.1 AUROC for MCES splits, indicating that previous splits substantially overstate real-world performance. Notably, pretraining data of foundation models overlaps substantially with downstream evaluation datasets. In the future, our methods may help to reach reliable evaluations for other graph-based machine learning tasks.

## 14. How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation

- Authors: Jiyu Tian, Liming Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.255364365219701
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01979v1
- PDF: https://arxiv.org/pdf/2612.01979v1
- Local PDF: pdf/2026-12-02_14_How to Guide Relation-Free Graphs_ Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagatio.pdf

Relation-free graph-based retrieval-augmented generation avoids complex relationship extraction and is crucial for improving large language model performance. However, while existing methods reduce offline indexing costs, they are prone to relation mismatch during graph propagation and overlook the diverse coverage of evidence across query relationships. To address these issues, we propose SynCoRAG, a lightweight graph retrieval method that integrates Syntactic constraints and evidence Coverage awareness. Specifically, we first construct a relation-free syntactic hierarchical graph that incorporates syntactic knowledge in the offline indexing stage and use syntactic relation matching as a complementary constraint beyond semantic similarity in the online propagation stage, which achieves relation-aware entity activation while maintaining linear scalability. Furthermore, we design a coverage-aware evidence retrieval mechanism that uses Personalized PageRank to recall globally relevant passages and then evaluates the marginal coverage gain of candidate passages for different query relations in the local context, thereby balancing retrieval relevance and relation completeness. We conduct large-scale experiments on 4 multi-hop question answering benchmark datasets. Experimental results show that SynCoRAG improves performance under a limited budget and provides a competitive solution for multi-hop retrieval on relation-free graphs.

## 15. Lattice: From Tabular Foundation Models to General-Purpose Predictive Systems

- Authors: Si-Yang Liu, Hao-Run Cai, Yi-Chen Zhu, Wei-Xiang Mao, Guo Yu, Zhen Xu, Heng-Zhuang Li, Guannan Lai, Di-Fei Song, Yu-Sheng Li, Zi-Rong Li, Hong-Lin Ren, Jin-Hao Sheng, Shao-De Dong, Zhanli Li, An-Yang Ji, De-Chuan Zhan, Lan-Zhe Guo, Jun-Peng Jiang, Han-Jia Ye
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.181941699061764
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.02229v1
- PDF: https://arxiv.org/pdf/2612.02229v1
- Local PDF: pdf/2026-12-02_15_Lattice_ From Tabular Foundation Models to General-Purpose Predictive Systems.pdf

Large-scale pretraining has enabled foundation models to acquire transferable generative capabilities. Complementing content generation, prediction aims to infer unknown outcomes from observed data and constitutes a fundamental capability of intelligent systems. We present Lattice, a family of tabular foundation models designed as the predictive core of general-purpose predictive systems. Through large-scale synthetic pretraining, Lattice acquires transferable predictive capabilities and adapts to new tasks via in-context learning without fine-tuning. We develop classification and regression models with approximately 10M and 38M parameters. Evaluations on TabArena, TALENT, BeyondArena, and TabBench-Bio show that Lattice outperforms strong task-specific tabular methods and is competitive with tabular foundation models of comparable size, with favorable trade-offs between predictive accuracy and inference efficiency. Our native multi-output model, Lattice-MT, shares computation across targets to substantially reduce inference costs while maintaining competitive predictive quality. Pretrained solely on synthetic tabular tasks, Lattice also transfers directly to frozen image and audio embeddings for few-shot classification without modality-specific training. For broader applications, we introduce the Predictive Harness, which maps domain-specific problems to a unified context-query prediction interface and converts predictions into application-specific outputs or decisions. We demonstrate its effectiveness in robotic manipulation, game-based decision making, EEG decoding, SAT solver selection, causal effect estimation, and black-box optimization. These results demonstrate the reusability of pretrained predictive capabilities across target structures, input modalities, and application domains, providing a foundation for general-purpose predictive systems.

## 16. PatientSpace: A multimodal graph-based latent representation framework for modeling neurodegenerative disease heterogeneity

- Authors: Dorian Manouvriez, Gregory Kuchcinski, Simon Lecerf, Helene Lahousse, Antoine Rogeau, Nicolas Villain, Aurelie Kas, Nadya Pyatigorskaya, Mathilde Nguyen, Sonja Petrovic, James H. Cole, Mariam Zabihi, Barnabe Hache, Maxime Bertoux, Thibaud Lebouvier, Vincent Roca, Renaud Lopes, for Alzheimer's Disease Neuroimaging Initiative, for Frontotemporal Lobar Degeneration Neuroimaging Initiative, for MEMENTO study group, for SOCRATES study group
- Source: arxiv
- Venue type: preprint
- Journal: NeuroImage 338 (2026) 122136
- Publication status: preprint
- Publication date: 2026-11-26
- DOI: 10.1016/j.neuroimage.2026.122136
- Categories: cs.LG, cs.CV
- Relevance: 3.177994920228967
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00036v1
- PDF: https://arxiv.org/pdf/2612.00036v1
- Local PDF: pdf/2026-12-02_16_PatientSpace_ A multimodal graph-based latent representation framework for modeling neurodegenerative disease heterogene.pdf

Neurodegenerative diseases such as Alzheimer's disease (AD) and frontotemporal dementia (FTD) exhibit substantial biological and clinical heterogeneity, complicating diagnosis, subtype characterization, and prediction of disease progression.
  We introduce PatientSpace, a multimodal graph-based latent representation framework designed to model neurodegenerative disease heterogeneity using T1-weighted MRI and FDG-PET. PatientSpace is built upon a structured variational autoencoder that integrates multimodal neuroimaging features while organizing patients within a latent space constrained by age, diagnosis, and a consistency regularization term encouraging similarity between neuroimaging phenotypes. This design enables the construction of an interpretable patient graph in which neighborhood relationships reflect biological similarity.
  Applied to cohorts of cognitively normal individuals, AD, and FTD patients, PatientSpace revealed multiple disease clusters associated with distinct neuroimaging patterns and clinical severity. Diagnostic classification achieved performance comparable to state-of-the-art deep learning models, while graph-based neighborhood inference enabled prediction of structural volumes, metabolic activity, and cognitive severity. Projection of mild cognitive impairment (MCI) subjects from an independent cohort further showed that cluster membership was associated with differential risks of dementia conversion and distinct longitudinal trajectories.
  Together, these results demonstrate that PatientSpace provides an interpretable framework linking multimodal neuroimaging representations to disease subtypes, patient-level characterization, and progression modeling in neurodegenerative disorders.

## 17. Prompt-Induced Residual Trajectories: A Schema-Free Framework for Latent Dimension Discovery with Large Language Models

- Authors: Francesco Corielli
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.171352843384928
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01493v1
- PDF: https://arxiv.org/pdf/2612.01493v1
- Local PDF: pdf/2026-12-02_17_Prompt-Induced Residual Trajectories_ A Schema-Free Framework for Latent Dimension Discovery with Large Language Models.pdf

Quantitative social science, finance, and computational linguistics increasingly rely on Large Language Models (LLMs) to extract latent structural variables from large corpora of unstructured text. Most current pipelines treat the LLM as an automated coder, prompting the model to project texts onto discrete, researcher-authored taxonomies. While useful when categories are known ex ante, this practice represents a substantial underuse of modern Transformer architectures when the empirical goal is discovering latent structure. Forcing an instruction-tuned model to emit discrete labels compresses high-dimensional geometric information at the unembedding bottleneck, imposes exogenous categories, and can conflate underlying structural variation with instruction-following compliance and surface register artifacts. Conversely, static contrastive embeddings yield representations largely shaped by surface nouns, domain vocabulary, and native language. We propose an alternative measurement framework: Prompt-Induced Residual Trajectory (PIRT) measurement. Rather than asking an LLM to classify texts, we give every document the exact same constrained qualification prompt and set aside the generated output tokens as the primary measurement object. Treating the LLM as a standardized computational transducer, we define each document's latent coordinates by the internal geometric trajectory traced in the model's residual stream while generating its response. We establish formal information-theoretic identification conditions, prove asymptotic equivalence for downstream two-way cluster-robust dyadic regressions alongside unsupervised diffusion maps, and illustrate the method across N = 5,672 multilingual parliamentary speeches (16,082,956 dyads).

## 18. Cells as single-molecule protein proximity networks

- Authors: Filip Karlsson, Michele Simonetti, Christina Galonska, Max Karlsson, Hanna van Ooijen, Divya Thiagarajan, Tomasz Kallas, Maud Schweitzer, Ludvig Larsson, Vincent van Hoef, Pouria Tajvar, Johan Dahlberg, Florian De Temmerman, Louise Leijonancker, Vanessa Trombin, Sylvain Geny, Rikard Forlin, Erika Negrini, Beijing Wu, Liu Xi, Stefan Petkov, Lovisa Franzén, Jessica Bunz, Christine Moge, Henrik Everberg, Petter Brodin, Álvaro Martínez Barrio, Simon Fredriksson
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1038/s41592-026-03318-0
- Categories: Advanced biosensing and bioanalysis techniques, Biotin and Related Studies, Single-cell and spatial transcriptomics
- Relevance: 3.115897766481333
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03318-0
- PDF: https://www.nature.com/articles/s41592-026-03318-0.pdf
- Local PDF: pdf/2026-12-02_18_Cells as single-molecule protein proximity networks.pdf

Cellular functions depend on dynamic interactions of proteins and their spatial organization. While transcriptomic and proteomic methods of molecular parts lists have enabled single-cell profiling based on abundance, scalable technologies allowing high-resolution measurements of protein organization at scale are lacking. Here we present the proximity network assay (PNA), a DNA-based method for constructing three-dimensional nanoscale maps of 155 plasma membrane proteins in single cells without the use of optics. PNA uses barcoded antibodies and in situ rolling circle amplification to generate >40,000 spatial nodes per cell, which are linked through proximity-dependent gap-fill ligation and decoded by DNA sequencing forming single-cell proximity networks. PNA captures abundance, self-clustering and ~12,000 pairwise colocalization relationships per single cell, validating established protein interactions. This new modality provides a framework to uncover novel spatial biomarkers, reveal functional mechanisms and advance translational studies in immunology, oncology and cell therapy.

## 19. Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models

- Authors: Haowen Wan, Wenqing Zhou, Zhaoyang Li, Qianqian Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.048368049889058
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01614v1
- PDF: https://arxiv.org/pdf/2612.01614v1
- Local PDF: pdf/2026-12-02_19_Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models.pdf

Equipping large language models (LLMs) with external knowledge through retrieval-augmented generation (RAG) has become standard for knowledge-intensive reasoning. Yet prevailing vector- and graph-based retrieval pipelines organize external corpora via semantic similarity or deterministic entity-relation links. Lacking an explicit joint probability distribution over task variables, such systems struggle to exploit statistical dependencies across historical records or to judge which missing observations matter most under partial observability. In this paper, we introduce a retrieval-augmented reasoning framework grounded in updatable Bayesian graphical memory. Our approach abstracts recurring task variables and discrete states from historical records into a Bayesian network that explicitly captures conditional dependencies. Given a query with incomplete evidence, the framework performs Bayesian inference to estimate target posteriors, measures predictive uncertainty via posterior entropy, and prioritizes unobserved candidate evidence by expected information gain. Observed evidence, inferred posteriors, and uncertainty summaries are then fused with the textual input to guide LLM prediction. Evaluations across six LLMs demonstrate consistent improvements over vector- and graph-based baselines in predictive accuracy, retrieval efficiency, and continual memory updating.

## 20. WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation

- Authors: Shaobin Zhuang, Zhipeng Huang, Canmiao Fu, Xiaoqiang Zhou, Hao Lu, Ying Zhang, Chen Li, Jing Lyu, Yali Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.0326607482978125
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01618v1
- PDF: https://arxiv.org/pdf/2612.01618v1
- Local PDF: pdf/2026-12-02_20_WeGen2_ Native Pixel-Space Modeling for Unified Multimodal Creation.pdf

We present WeGen2, a native unified foundation model for multimodal creation with text, images, and their involving context. To address complex creation scenarios in practice, we systematically design WeGen2 with flexible model structure and concise training paradigm. First, we develop an Asymmetrical Mixture-of-Transformer (A-MoT), which unifies understanding and generation in a native pixel-space architecture. For the first time to our best knowledge, it tails attention residuals transformer into MoT, via asymmetrical attention and expert design for understanding and generation branches respectively. Such distinct adaptation integrate power from both model structures, allowing our WeGen2 to alleviate task conflict as well as lift model capacity for complex creation. Second, we introduce a Progressive Heterogeneous Training (PHT) paradigm, which optimizes A-MoT with heterogeneous task types and progressive visual resolutions via compositional training stages of alignment and creation. Such multi-granular optimization effectively boost our WeGen2 for diversified creation. With 61B total / 7B activated parameters, our WeGen2 achieves the top-tier performance on 11 generation/editing benchmarks, and shows elaborate creation capacity on various challenging commercial applications.

## 21. Reusable Latent Reward Interfaces for Diffusion Alignment

- Authors: Yuwei Zhang, Chubin Chen, Hao Chen, Zongyan Zhang, Yonggang Qi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 3.0285001254920703
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.02052v1
- PDF: https://arxiv.org/pdf/2612.02052v1
- Local PDF: pdf/2026-12-02_21_Reusable Latent Reward Interfaces for Diffusion Alignment.pdf

Reward-based alignment has become a key technique for improving diffusion and flow models. Existing reward models, however, operate on decoded images and recent latent reward models remain tightly coupled to specific generators, requiring repeated large-scale preference training for each diffusion architecture. Consequently, latent reward evaluation has yet to become a reusable infrastructure for alignment. In this work, we target a reusable latent reward interface consisting of LATENT CRITIC and LATENT BRIDGE. LATENT CRITIC predicts human preference directly from noisy diffusion latents using features extracted from a frozen diffusion backbone, enabling decoding-free reward evaluation at arbitrary noise levels with a single forward pass. LATENT BRIDGE further aligns heterogeneous latent spaces to a shared canonical representation without additional preference annotations or retraining of the critic. Together, they amortize the cost of latent reward modeling across both architectures and alignment pipelines, replacing repeated large-scale preference training with inexpensive annotation-free latent adaptation. Experiments on multiple diffusion backbones demonstrate that the proposed framework enables a single frozen critic to be reused across heterogeneous generators for both post-training and inference-time alignment, while achieving up to 1.36 times faster post-training and 1.77 times faster inference without sacrificing alignment quality.

## 22. Graph-Aware Token Coarsening for Efficient Transformer-Based Wireless Foundation Models

- Authors: Omar Erak, Fang Fang, Omar Alhussein
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.LG, eess.IV, eess.SP
- Relevance: 3.0165522813916636
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00256v1
- PDF: https://arxiv.org/pdf/2612.00256v1
- Local PDF: pdf/2026-12-02_22_Graph-Aware Token Coarsening for Efficient Transformer-Based Wireless Foundation Models.pdf

Wireless foundation models (WFMs) support IoT applications such as localization, sensing, and radio-frequency (RF) classification, but their dense token sequences make inference costly for resource-constrained devices. Token merging can reduce this cost, yet conventional feature-similarity-based methods do not explicitly preserve the graph-structured relationships induced by wireless measurement layouts and may overlook distinctive local features. We therefore propose Wireless-aware Coarsening and Merging (WiCoM), a training-free graph-based token coarsening framework that exploits sparse measurement graphs and local signal information to guide representation reduction. WiCoM constructs row-path graphs connecting neighboring tokens within the original patch grid and performs successive edge contractions while preserving contiguous original-patch support. For CSI inputs, a graph-Laplacian-guided merging rule favors pairs that resemble both each other and their neighbors, helping retain locally distinctive features. For RF waterfall images, a signal-aware variant uses patch intensity and contrast to prioritize background-like pairs, discourage merges across signal-background transitions, and give signal-like features greater weight during fusion. By reducing token sequences, WiCoM lowers both attention and feed-forward computation without modifying model weights. Experiments on positioning, human activity sensing, and RF classification show improved performance-throughput tradeoffs over ToMe and PiToMe. At 20 merges per block, encoder computation decreases by 47.9%, while throughput increases by up to 69.2% relative to unmerged models. At 16 merges per block, positioning error decreases by 10.5% relative to PiToMe and 15.4% relative to ToMe. At 12 merges per block, sensing and RF mean per-class accuracy exceed PiToMe by 1.01 and 3.59 percentage points, respectively.

## 23. Large Language and Vision-Language Models as World Models: A Survey

- Authors: Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam, Md Rizwan Parvez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: 10.18653/2026.findings-aacl.80
- Categories: cs.LG, cs.CL, cs.CV
- Relevance: 3.0103733337266725
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00190v1
- PDF: https://arxiv.org/pdf/2612.00190v1
- Local PDF: pdf/2026-12-02_23_Large Language and Vision-Language Models as World Models_ A Survey.pdf

Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence. This review surveys Large Language Models (LLMs) and Vision-Language Models (VLMs) not merely as text or vision processors, but as predictive systems capable of modeling state, causality, and dynamics. We organize the literature with a dual taxonomy: a theoretical taxonomy covering pixel-space generative simulators, latent-space predictive architectures, neuro-symbolic and code-coupled models, autoregressive foundation models, and hybrid mixtures of world models; and an application taxonomy covering autonomous driving, embodied robotics, interactive simulation and gaming, and social and agentic simulation. Synthesizing recent works, we conclude that although autoregressive transformers exhibit emergent topological and causal reasoning, robust physical world modeling requires moving beyond next-token prediction toward hybrid architectures that integrate generative diffusion models with symbolic grounding.

## 24. Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs

- Authors: Janis Zenkner, Christian Bartelt, Markus Herre, Mihail Birsan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.982711754940566
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01168v1
- PDF: https://arxiv.org/pdf/2612.01168v1
- Local PDF: pdf/2026-12-02_24_Neural Engineering with Weight-Space Programming_ Efficient Tabular Predictors Built by LLMs.pdf

Tabular foundation models (TFMs) are the most accurate tabular predictors, but they pay for this accuracy at every prediction: each query conditions on the training data again, and the data, or a cache derived from them, must ship with the model. Cheaper predictors, such as tree ensembles and distilled networks, give up accuracy, and all of them set their parameters by optimisation. We ask whether a small predictor obtained without optimisation can strike a better balance. We propose CoreTab, a weight space programming (WSP) framework in which a general-purpose large language model (LLM) agent engineers every weight of a sparse ReLU network from the training data, under a contract that forbids fitting. Only this network is deployed; it needs no LLM, no training data and no cache. On 30 binary classification tasks from TabArena, the engineered networks lie on the Pareto front of ROC-AUC and inference time. With a median of 238 nonzero weights, they are level with an EBM, a tuned RealMLP and default CatBoost and slightly behind tuned CatBoost; they predict faster than every tree model on the same CPU and 238x faster than TabPFN-3.5 with a KV cache on a GPU. Trained by gradient descent, the same architecture is worse on 22 of 30 tasks, which supports our hypothesis that what holds small networks back is how their weights are set. Finally, given TabPFN-3.5 as a teacher, an engineered student is as accurate as a distilled MLP while remaining sparser and faster.

## 25. Does Cross-Panel Pretraining Transfer Under Marker Heterogeneity? A Large-Scale Empirical Study in Clinical Flow Cytometry

- Authors: Zixin Zhuang, Benjamin S. Mashford, T. Daniel Andrews
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.LG, q-bio.QM
- Relevance: 2.974627506078291
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01058v1
- PDF: https://arxiv.org/pdf/2612.01058v1
- Local PDF: pdf/2026-12-02_25_Does Cross-Panel Pretraining Transfer Under Marker Heterogeneity_ A Large-Scale Empirical Study in Clinical Flow Cytomet.pdf

Flow cytometry is the primary assay for single-cell immune profiling, yet cross-study modelling remains under-explored. The challenge is two-fold: Studies measure different marker panels, inducing feature-space inconsistency, while batch effects shift signals even on shared markers, making transfer harder than in vision or language where input spaces are stable. We conduct a large-scale empirical study, pretraining an encoder on 89,324 samples from 112 public studies spanning 525 distinct marker panels. We evaluate it frozen --- isolating representation quality from task-specific adaptation, on five clinical tasks under a taxonomy of panel-overlap conditions, including three panel-zero-shot tasks whose marker panels were unseen during pretraining, and one negative control with no expected discriminative signal. We further characterise transfer across scaling axes and probe robustness to marker removal at test time. Despite heterogeneity that disrupts direct transfer, the frozen encoder matches or exceeds in-distribution specialist encoders on 4 of 5 tasks, including all three novel-panel tasks, and behaves as expected on the negative control. Scaling analyses reveal saturation in both encoder capacity and random corpus subsampling, and representations degrade gracefully under marker reduction. These results suggest a pretrained encoder can serve as a general-purpose feature extractor for clinical cytometry data, without task-specific retraining. Code, corpus information and model weights are available at https://doi.org/10.5281/zenodo.23787478 .

## 26. From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction

- Authors: Leye Zhang, Shijiao Tang, Hongjun Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.9512158665595796
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01462v1
- PDF: https://arxiv.org/pdf/2612.01462v1
- Local PDF: pdf/2026-12-02_26_From Treatment Diary of Frozen Shoulder to Knowledge Graph_ LLM-Based Information Extraction.pdf

Taking a ten-year treatment diary of frozen shoulder written by the third author as the data source, this paper uses a large language model(LLM) to perform information extraction and construct a frozen shoulder knowledge graph. Each extracted record takes a fixed four-field form (thing, disease, effect, record), in which 'thing' denotes drugs, foods, behaviors and other factors acting on the disease, 'disease' is confined to frozen shoulder and triceps brachii soreness, and 'effect' is confined to effective, ineffective and aggravating; each record quotes the corresponding original sentence verbatim so that it can be traced back manually. The 4232-character diary is split at paragraph boundaries into 6 chunks, each of which is sent to the cloud-based Doubao LLM to output a JSON array; the whole extraction takes 43 s and yields 127 records. The records are then written into the Neo4j graph database with MERGE statements, forming a knowledge graph of 103 nodes and 127 relationships. The results show that a colloquial treatment diary can be converted, through information extraction with a general-purpose LLM, into a visualizable and queryable knowledge graph.

## 27. Inference-time Steering in Biological Design with Multimodal Meta Flow Maps

- Authors: Ulrik Unneberg, Shiyi Wang, Dinko Franceschi, Ziyu Xiong, Boris Kozinsky, Ellen D. Zhong, Michael S. Albergo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: q-bio.QM, cs.LG
- Relevance: 2.9409531218739344
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00791v1
- PDF: https://arxiv.org/pdf/2612.00791v1
- Local PDF: pdf/2026-12-02_27_Inference-time Steering in Biological Design with Multimodal Meta Flow Maps.pdf

Biological design problems naturally have continuous (e.g. molecular structures), discrete (e.g. DNA residue types) and often both modalities (e.g. protein structure-sequence co-design). Diffusion and CTMC-based methods have been developed for multimodal generation, and, for cross-modal tasks, the two are typically combined. However, it remains challenging to adapt these methods at inference-time to fulfill design constraints. Recent developments of one-shot samplers such as Meta Flow Maps (MFM) have demonstrated high controllability for image generation, showcasing the power of inference-time steering with accurately estimated reward gradients. Here, we adapt Meta Flow Maps to biological domains, and develop an MFM framework both in discrete (dMFM) and multimodal settings (multiMFM). We demonstrate dMFM by designing DNA sequences with a target mechanical property. MultiMFM trained on the molecular datasets QM9 and GEOM-Drugs are applied to design molecules of a given physical property. Once distilled, a single sampler can steer its base generator toward new design objectives without retraining. On QM9, the same multiMFM sampler achieves lower mean absolute error than the published TFG-Flow reference on all six properties, counting all generated molecules. On a four-motif design task with 400-base-pair DNA sequences, dMFM meets the same accuracy, diversity, and uniqueness thresholds as Feynman-Kac steering in about one-third of the sampling time.

## 28. Towards LLM-KG Symbiosis for Reducing Factual Hallucinations

- Authors: Tommaso Dolci, Milos Jovanovik, Katja Hose
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.9339040544584765
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.01543v1
- PDF: https://arxiv.org/pdf/2612.01543v1
- Local PDF: pdf/2026-12-02_28_Towards LLM-KG Symbiosis for Reducing Factual Hallucinations.pdf

The widespread adoption of Large Language Models (LLMs) has increased concerns about hallucinations, i.e., the generation of incorrect or nonsensical claims. While popular approaches to reduce hallucinations (e.g., RAG) are promising, they still suffer from intrinsic hallucinations and remain largely limited to closed-domain scenarios, where the external source of knowledge is complete and sufficient to generate a response. Recently, knowledge graphs (KGs) have emerged as trustworthy sources to detect and mitigate hallucinations either before or after generation, but their adoption remains challenging for open-domain questions and long responses containing a mixture of correct, incorrect, and opinionated claims. This paper discusses the main opportunities and limitations of current approaches for reducing LLM hallucinations by KG grounding, and presents a framework for LLM-KG symbiosis to address the following open challenges: factuality assessment of multiple-claim responses, KG-grounded retrieval under incomplete data, and uncertainty management.

## 29. Breaking Data Bottlenecks in Hyperspectral Remote Sensing: The OFA-HSI Dataset

- Authors: Sirui Wang, Jiang He, Zhenghang Yuan, Shanwen Wang, Xin Sun, Xiao Xiang Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.933368702954028
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.00671v1
- PDF: https://arxiv.org/pdf/2612.00671v1
- Local PDF: pdf/2026-12-02_29_Breaking Data Bottlenecks in Hyperspectral Remote Sensing_ The OFA-HSI Dataset.pdf

Hyperspectral remote sensing offers significant po- tential for Earth observation (EO). Its development remains con- strained by long-standing data limitations. Existing benchmark datasets are typically small and geographically restricted, while large-scale hyperspectral archives often lack reliable annotations and multimodal alignment. These limitations become increasingly critical in the era of foundation models (FMs), which rely on large-scale, diverse data for pre-training. Moreover, emerging multimodal and conditional generative paradigms further require structured semantic and language-level signals. This paper reviews the evolution of hyperspectral datasets and foundation models, identifying key data bottlenecks that limit current research. We argue that the lack of large-scale mul- timodal hyperspectral datasets remains a fundamental barrier. To address this issue, we propose the One-for-All Hyperspec- tral Image dataset (OFA-HSI), which integrates multi-resolution hyperspectral imagery, multispectral imagery (MSI), land-cover annotations, and text-based descriptions across diverse regions. OFA-HSI provides a unified data infrastructure for hyperspectral learning and supports the development of general-purpose mod- els for pre-training foundation models. We further establish a benchmarking framework to evaluate hyperspectral foundation models on multiple tasks. OFA-HSI is designed not merely as a hyperspectral archive but as a reusable data infrastructure connecting pretraining, adaptation, and downstream evaluation. The dataset (except EnMAP) and code will be publicly shared at [https://github.com/zhu-xlab/OFA-HSI].

## 30. SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing

- Authors: Guoqiang Yang, Yuedong Tan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-01
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.909703894502841
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.02106v1
- PDF: https://arxiv.org/pdf/2612.02106v1
- Local PDF: pdf/2026-12-02_30_SCORE_ Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing.pdf

Multimodal alignment connects vision and language through shared semantic representations, providing a foundation for multimodal retrieval and understanding. Quantization offers an effective approach to deploying multimodal models under different storage and computational constraints. However, existing quantization methods often overlook the accumulation of quantization errors across successive network blocks, which can distort semantic flow trajectories and disrupt cross-modal alignment. Moreover, the semantic flows at the outputs of different blocks vary substantially in their sensitivity to quantization precision, making it difficult for static quantization strategies to exploit this input dependence. To address these challenges, we propose SCORE, a semantic-flow-correction-driven dynamic mixed-precision routing framework that integrates adaptive precision allocation, flow-matching-based blockwise semantic correction, and alignment-risk optimization under precision constraints. Specifically, SCORE dynamically selects blockwise computation paths with different bitwidths for individual queries and introduces bitwidth-conditioned flow matching to correct quantized representations at each block, thereby mitigating the accumulation and propagation of quantization errors through subsequent blocks. Through dynamic routing, SCORE transforms quantization perturbations that would otherwise impair semantic representations into input-adaptive computational flexibility, creating richer semantic trajectories under shared weights and unlocking the representational potential of low-precision models to enhance cross-modal semantic expressiveness. Experiments across diverse vision-language models show that SCORE consistently preserves cross-modal semantic alignment under precision budgets ranging from 2 to 7 bits.
