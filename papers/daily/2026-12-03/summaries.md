# Paper Daily Reading - 2026-12-03

## 1. Geometry-aware deep learning for single-cell batch correction via explicit disentanglement and optimal transport

- Authors: Chenghan Jiang, Ren Zheng, Yongle Ji, Shubin Cao, Yanhua Fang, Zhe Wang, Ruoyu Wang, Shanshan Liang, Shuai Tao
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1101/gr.282012.126
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Gene Regulatory Network Analysis
- Relevance: 3.5825454551768834
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282012.126
- PDF: https://www.biorxiv.org/content/biorxiv/early/2026/02/20/2026.02.17.706490.full.pdf
- Local PDF: pdf/2026-12-03_01_Geometry-aware deep learning for single-cell batch correction via explicit disentanglement and optimal transport.pdf

Single-cell RNA sequencing enables high-resolution characterization of cellular heterogeneity, yet integrating datasets from diverse sources remains challenging due to batch effects. Current methods rely on implicit feature disentanglement and lack geometric constraints, often resulting in under-correction, over-correction, or compromised biological fidelity. Here, we present iDLC, a geometry-aware deep learning framework that performs dual-level correction through explicit feature disentanglement and optimal transport-regularized adversarial alignment. iDLC separates biological and technical components within a structured latent space, then leverages high-confidence mutual nearest neighbor pairs to guide geometrically constrained distribution alignment. Systematic evaluation across pancreatic cancer datasets with varying batch effect intensities, multi-cancer drug perturbation datasets, multi-source human immune cells, and large-scale cross-species atlases demonstrates that iDLC robustly eliminates complex batch effects while preserving fine-grained cell subtypes, continuous developmental trajectories, and rare populations. The framework scales efficiently to datasets approaching one million cells and shows favorable performance over existing methods in both batch correction and biological conservation metrics. iDLC provides a principled and reliable tool for constructing unified single-cell reference atlases across diverse experimental conditions and biological systems.

## 2. Benchmarking niche identification via domain segmentation for spatial transcriptomics data

- Authors: Yuxuan Wang, Yuhan Chen, Luqi Yang, Cheng Wang, Jinpu Cai, Hongyi Xin
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1186/s13059-026-04346-x
- Categories: Single-cell and spatial transcriptomics, Genomics and Chromatin Dynamics, Cell Image Analysis Techniques
- Relevance: 3.3246407893609344
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04346-x
- PDF: Unavailable
- Local PDF: Not downloaded

Tissue niches are spatially organized microenvironments in which coordinated multicellular interactions shape cellular states and biological functions. Currently, niche identification is routinely performed using domain segmentation frameworks. While interrelated, spatial domains and niches are not fundamentally equivalent. The former emphasizes intra-domain compositional consistency and transcriptomic homogeneity, whereas the latter is defined by biological properties such as localized signaling gradients and functional reciprocity between cell lineages. Here, we present a high-resolution reference by thoroughly annotating single-cell resolution CosMx ST data of a human follicular lymphoid hyperplasia lymph node, a dynamic tissue containing several critical immune niches defined by specific lineage architectures. We benchmark 16 contemporary domain segmentation algorithms, demonstrating that most methods in their default configurations fail to recapitulate biologically defined niche boundaries. Our analysis reveals that the definitive, disjoint spatial distributions of key functional lineages are frequently obscured by the stochastic infiltration of peripheral cell types. Such reduction in the spatial signal-to-noise ratio represents a primary bottleneck for existing algorithms, which prioritize local transcriptomic variance over global architectural logic. Following this observation, we demonstrate that strategic weighting of core functional lineages can restore the resolution of spatial niches in select domain segmentation frameworks. Cross-comparison against compartmentalized tissues further underscores the unique challenges of niche identification in non-mechanically separated environments and clarifies the divergence between structural domain segmentation and functional niche discovery. Our work delineates the limitations of current paradigms and advocates for the development of specialized computational approaches tailored specifically to the complexity of functional microenvironments.

## 3. A self-supervised foundation model for robust and generalizable representation learning in STED microscopy

- Authors: Anthony Bilodeau, Frédéric Beaupré, Julia Chabbert, Kamylle Thériault, Andréanne Deschênes, Jean-Michel Bellavance, Koraly Lessard, Renaud Bernatchez, Paul De Koninck, Christian Gagné, Flavie Lavoie‐Cardinal
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1038/s41592-026-03358-6
- Categories: Cell Image Analysis Techniques, Advanced Fluorescence Microscopy Techniques, Advanced Neural Network Applications
- Relevance: 3.021991340190906
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03358-6
- PDF: https://www.nature.com/articles/s41592-026-03358-6.pdf
- Local PDF: pdf/2026-12-03_03_A self-supervised foundation model for robust and generalizable representation learning in STED microscopy.pdf

Foundation models (FM) have dramatically increased the potential and power of deep learning algorithms through general capacities over a variety of tasks; however, their application in specialized fields like biomedical imaging and fluorescence microscopy remains difficult due to distribution shifts, dataset size and annotation scarcity. To overcome these challenges, we introduce STED-FM, a foundation model tailored for super-resolution stimulated emission depletion (STED) microscopy. STED-FM uses a vision transformer architecture trained via masked autoencoding on a new dataset of nearly 1 million STED images. Without requiring extensive manual annotations, it learns expressive and discriminative latent representations that lead to strong performance across a wide array of downstream tasks. We demonstrate that STED-FM considerably reduces supervision requirements for fully supervised classification and segmentation. Furthermore, its representations enhance deep learning-based image denoising and improve generative quality in diffusion models, enabling latent attribute manipulation for the discovery of subtle nanostructures and phenotypes. Finally, we integrate STED-FM’s powerful structure retrieval capabilities directly into automated STED acquisition pipelines, establishing a robust, scalable foundation for state-of-the-art algorithms in super-resolution microscopy.

## 4. Crab$^{+}$: A Scalable and Unified Audio-Visual Scene Understanding Model with Explicit Cooperation

- Authors: Dongnuan Cai, Henghui Du, Chang Zhou, Xi Chen, Dan Guo, Hongyuan Zhang, Xuelong Li, Di Hu
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1109/tpami.2026.3759299
- Categories: Multimodal Machine Learning Applications, Multisensory perception and integration, Speech and Audio Processing
- Relevance: 2.9075056261613796
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3759299
- PDF: https://arxiv.org/pdf/2603.04128
- Local PDF: pdf/2026-12-03_04_Crab$^{+}$_ A Scalable and Unified Audio-Visual Scene Understanding Model with Explicit Cooperation.pdf

Developing Audio-Visual Large Language Models (AV-LLMs) for unified scene understanding is a pivotal pursuit in multimodal intelligence. While instruction tuning enables pre-trained models with multi-task abilities, we observe that conventional multi-task unification methods often suffer from severe negative transfer, where nearly 56% of tasks degrade compared to single-task training. We attribute this phenomenon to audio-visual task heterogeneity, characterized by disparate task granularity and divergent capability demands, which lead to negative interference under joint training. To tackle this, we present Crab$^{+}$, a scalable and unified audio-visual scene understanding model that addresses task heterogeneity through explicit cooperation from both data and model perspectives. From the data perspective, we introduce AV-UIE v2, a comprehensive Audio-Visual Unified Instruction-tuning dataset with Explicit reasoning processes. It contains approximately 222K samples spanning 17 datasets and 7 tasks, enabling the model to uncover task-specific interactions and capture cross-task relationships at different levels of granularity. From the model perspective, we design a unified input-output interface to align heterogeneous task formulations. To resolve divergent capability demands, we propose Interaction-aware LoRA (I-LoRA), which explicitly models inter-task relationships via dynamic routing to coordinate distinct audio-visual interaction patterns, thereby mitigating parameter interference. Extensive experiments demonstrate that Crab$^{+}$ covers a broader range of tasks than existing unified models while outperforming specialized models on various benchmarks. We successfully reverse the negative transfer trend, achieving positive transfer where multi-task learning surpasses single-task baselines in over 88% of tasks. These results are consistently observed across diverse AV-LLM paradigms and validated through in-depth visualization, suggesting Crab$^{+}$ serves as a robust step towards holistic audio-visual scene understanding.

## 5. Benchmarking tissue- and cell type-of-origin deconvolution in cell-free transcriptomics

- Authors: Alexis Ioannou, Elias T. Friman, Carsten O. Daub, Wendy A. Bickmore, Simon Cameron Biddie
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1186/s13059-026-04362-x
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Genomics and Phylogenetic Studies
- Relevance: 2.714204125605116
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04362-x
- PDF: Unavailable
- Local PDF: Not downloaded

Background Plasma cell-free RNA (cfRNA) reflects tissue- and cell-type-specific activity across pathological states and is a promising biomarker for organ injury and disease. Computational deconvolution methods are widely used to infer organ and cell-type contributions to cfRNA profiles. However, most were originally developed for single-tissue bulk transcriptomes and their performance in body-wide cfRNA settings, where any tissue or cell type can contribute, remains poorly characterised. Results We present a systematic benchmarking of tissue- and cell type-of-origin deconvolution for plasma cfRNA that considers both methodological and reference-related sources of variability under realistic cfRNA simulation settings. We evaluated eight deconvolution methods, across distinct algorithmic classes and multi-organ reference configurations derived from bulk and single-cell atlases. We assessed performance using simulation frameworks that model multi-organ mixtures, technical noise, transcript degradation, and reduced gene detectability. We further examined deconvolution methods across multiple previously published clinical cfRNA cohorts spanning diverse disease contexts. Across both tissue- and cell-type-level analyses, deconvolution performance was strongly influenced by both method choice and reference parameters. Tissue-of-origin inference was comparatively robust across simulated and clinical datasets, recovering disease-associated organ signals and concordance with biochemical markers. In contrast, cell type-of-origin inference showed greater variability and reduced consistency across analytical settings, leading to divergent interpretations across simulations and clinical cohorts. Conclusions Methodological and reference-related variability are major sources of uncertainty in cfRNA deconvolution, particularly for cell type-of-origin inference. Our benchmarking framework provides guidance for reference selection and comparative interpretation of tissue- and cell-type deconvolution results in plasma cfRNA studies.

## 6. Chromatin and gene-regulatory dynamics of human pulmogenesis by single-cell multi-omic sequencing

- Authors: Samuel H. Kim, Soon Il Higashino, Lea C. Steffes, Li Li, Anca M. Pașca, Maya E. Kumar, Christin S. Kuo, Mark A. Krasnow, William James Greenleaf
- Source: openalex
- Venue type: journal
- Journal: Cell Genomics
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1016/j.xgen.2026.101428
- Categories: Single-cell and spatial transcriptomics, Genomics and Chromatin Dynamics, Developmental Biology and Gene Regulation
- Relevance: 2.7010070473211667
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1016/j.xgen.2026.101428
- PDF: Unavailable
- Local PDF: Not downloaded

Human lung development is governed by complex gene regulatory networks that orchestrate cellular differentiation and organogenesis. We present a single-cell multi-omic atlas of human pulmogenesis that simultaneously captures both the chromatin accessibility profile and the transcriptome from each cell across post-conception weeks (PCWs) 12 to 23. We identified 44 distinct developing cell clusters and mapped 581,745 candidate cis -regulatory elements and nominated 121,486 non-redundant peak-to-gene linkages. Trajectory analysis and interpretable cell type-specific convolutional neural network models identified regulatory programs driving key developmental transitions. Furthermore, we identified distinct vascular smooth muscle subpopulations with unique spatial associations to arterial or venous structures with reciprocal signaling within each niche. We also uncovered the regulatory modules of surfactant production in alveolar progenitors. Finally, we prioritized variants associated with pulmonary diseases and nominated disrupted transcription factors. Overall, this multi-omic atlas reveals the gene-regulatory architecture underlying human pulmogenesis with cellular and nucleotide precision.

## 7. Fragment‐aware latent diffusion with Pareto‐guided reinforcement learning enables experimentally supported multi‐objective molecular design

- Authors: Kai Xu, Qin Li, Yanan Tian, Kangliang Pan, Weihong Li, Kewei Zhou, Shaolong Lin, Jieying Zang, Chenchen Wang, Yuquan Li, Huanxiang Liu, Xiaojun Yao
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-11-28
- DOI: https://doi.org/10.1002/advs.78652
- Categories: Computational Drug Discovery Methods, Machine Learning in Materials Science, Synthesis and Characterization of Heterocyclic Compounds
- Relevance: 2.5924482602080174
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.78652
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.78652
- Local PDF: Not downloaded

Designing drug-like molecules that simultaneously satisfy potency, physicochemical, and safety requirements remains a major challenge in early-stage drug discovery. Here we present FLDR-MD, a unified framework integrating fragment-aware latent diffusion, Pareto-guided reinforcement learning, ADMET-aware prioritization, molecular dynamics simulation, and experimental validation. FLDR-MD generates structurally diverse molecules in a fragment-informed latent space and optimizes up to twelve competing objectives using Pareto ranking, diversity regularization, and adaptive weighting. On ZINC250K and ChEMBL_36, FLDR-MD maintained perfect validity and achieved 2.65-fold and 1.50-fold higher compliance, respectively, with five simultaneous drug-likeness constraints relative to REINVENT4. ADMET-integrated optimization increased preferred candidates from 16 to 103 for CNS-derived LRRK2 and from 1 to 17 for ChEMBL_36-derived HPK1. Three independent 100-ns simulations per target supported stable binding of selected candidates. Experimental testing of five HPK1 candidates identified a submicromolar HPK1 inhibitor, hpk1_mol1274 (IC50 = 564 nm), and a micromolar hit, hpk1_mol936 (IC50 = 6.495 µm), both structurally differentiated from known potent HPK1 inhibitors. FLDR-MD also improved dual-target pass rates across four target pairs, supporting its utility for multi-objective molecular design.

## 8. LoRetta: A Foundation Model and Extensive Dataset for Global-Scale Remote Sensing Dense Image Matching

- Authors: Siwei Yu, Han Guo, Zhenwei Shi, Zhengxia Zou
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1109/tpami.2026.3759282
- Categories: Satellite Image Processing and Photogrammetry, Advanced Image and Video Retrieval Techniques, Advanced Vision and Imaging
- Relevance: 2.5197148527106106
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3759282
- PDF: https://arxiv.org/pdf/2608.04106
- Local PDF: pdf/2026-12-03_08_LoRetta_ A Foundation Model and Extensive Dataset for Global-Scale Remote Sensing Dense Image Matching.pdf

Dense image matching establishes pixel-wise correspondences and underpins broad applications in computer vision and photogrammetry. However, extending dense matching to global-scale remote sensing remains challenging because image pairs may differ in acquisition time, season, viewpoint, spatial resolution, and land-cover state. The resulting large geometric offsets, partial overlap, and intrinsically unmatchable regions make direct dense correspondence prediction unreliable and inefficient. We thus reformulate dense matching as localization-and-registration: first localizing the matchable overlap and affine geometry, then refining dense residuals within the aligned frame. Based on this formulation, we propose LoRetta, a foundation model coupling matchability-aware affine localization with guided dense registration. We also introduce LEVIR-GM, a global-scale multi-temporal optical matching benchmark with dataset-native matchability labels (103K aligned, 827K augmented pairs, six continents, five years, 0.5-1024 m resolution). We further establish a unified evaluation protocol for sparse, semi-dense, and dense matchers. On LEVIR-GM, LoRetta achieves an area under the curve (AUC) of 83.3%, outperforming the strongest baseline RoMa v2 by 1.6 points, with larger percentage of correct keypoints (PCK) gains of 6.5 and 8.2 points at 1 and 2 pixels, while reducing inference latency by 47.8%. Astronaut-to-satellite and unmanned aerial vehicle (UAV)-to-satellite geolocalization and large-image registration experiments further demonstrate its transferability as a reusable geometric aligner.

## 9. Identifying regulatory RNA binding proteins in Drosophila UTRs using a genomic foundation model and explainable AI

- Authors: Logan Brase, Declan R. Creamer, Yuliya Shapovalova, Mark Ashe, Hilary L. Ashe, Magnus Rattray
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-11-30
- DOI: https://doi.org/10.1186/s13059-026-04371-w
- Categories: RNA Research and Splicing, RNA and protein synthesis mechanisms, Genomics and Phylogenetic Studies
- Relevance: 2.4780082351746366
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04371-w
- PDF: Unavailable
- Local PDF: Not downloaded

Background The regulation of mRNA decay and translation is crucial for cellular function and development; however, the complex interplay of RNA-binding proteins (RBPs) regulating these processes remains incompletely understood. Recent advances in genomic foundation models present new opportunities for decoding the regulatory grammar embedded within mRNA untranslated regions (UTRs). Here, we leverage explainable artificial intelligence to systematically identify RBP motifs that influence translation and mRNA decay during Drosophila melanogaster development. Results We extend the training of GENA-LM Fly, a genomic foundation model, on all 5' and 3' UTR pairs from the Drosophila melanogaster genome. We separately fine-tune it using ribosome density and mRNA decay (half-life) data from the embryonic maternal-to-zygotic transition. Using SHapley Additive exPlanations (SHAP) analysis, we identify the sequence regions most influential for prediction and perform motif enrichment analysis to discover associated RBP binding sites. We identify 42 unique RBPs associated with increasing ribosome density, such as Rnp4f and Mxt, or decreasing ribosome density, such as Aret/Bruno, Rox8, Sxl, and Orb2. 18 unique RBPs are associated with both increasing and decreasing mRNA half-life. Using publicly available PAR-CLIP data, we validate our Orb2 signal in a Drosophila cell line. Our approach significantly outperforms naïve high-versus-low ribosome density comparisons, demonstrating the power of model explainability in biological discovery. Conclusions This study demonstrates that genomic foundation models, when combined with explainability methods, can recover meaningful biology. These results provide a prioritized set of RBPs suitable for functional validation as post-transcriptional regulatory elements that govern ribosome density and decay during Drosophila development.

## 10. Functional Cell‐Type Identification in Neuronal Networks Using High‐Density Microelectrode Arrays

- Authors: Philipp Hornauer, Lorenzo Davide Dodi, Hsiu-Chuan Lin, Tobias Gänswein, Maria Pascual-Garcia, Manuel S. Schröter, Andreas R. Hierlemann
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1002/advs.78280
- Categories: Neuroscience and Neural Engineering, Neural dynamics and brain function, Neuroscience and Neuropharmacology Research
- Relevance: 2.4378055097877374
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.78280
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.78280
- Local PDF: Not downloaded

The reliable identification of neuronal cell types-in particular, the distinction of excitatory (E) and inhibitory (I) neurons from extracellular recordings without post-hoc immunostaining or genetic labeling-remains a key challenge in neural-circuit analysis. High-density microelectrode arrays (HD-MEAs) offer a powerful approach to address this challenge by enabling simultaneous single-cell and network-level electrophysiology. Here, we present two complementary strategies for establishing cell-type ground truth based on HD-MEA recordings: (i) chemogenetic interneuron activation to label neurons according to their functional response, and (ii) controlled mixing of excitatory and inhibitory hiPSC-derived populations at defined ratios. A classifier combining action potential waveform morphology and autocorrelogram-based discharge dynamics achieves robust cell-type discrimination in in vitro recordings of rat primary cortical cultures and hiPSC-derived networks, as well as in in vivo recordings of rat and mouse-i.e., across species, recording modalities, and preparation types. Applied to unlabeled data, the classifier reveals cell-type-specific network dynamics during bursts, including an inhibition activity signature preceding burst onsets. Label-free electrophysiological footprint reconstruction additionally enables the morphological characterization of putative E and I neurons without post-hoc staining. The classification pipeline provides a scalable framework for functional cell-type phenotyping with broad relevance for precision neural-circuit analysis and disease modeling.

## 11. Physics-based, data-driven cell-scale membrane simulations with HMFF

- Authors: Valentin J. Maurer, Marc Siggel, Rasmus K. Jensen, Julia Mahamid, Jan G. Kosiński, Weria Pezeshkian
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1038/s41592-026-03248-x
- Categories: Lipid Membrane Structure and Behavior, Advanced Electron Microscopy Techniques and Applications, Protein Structure and Dynamics
- Relevance: 2.381410984509726
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03248-x
- PDF: https://www.nature.com/articles/s41592-026-03248-x.pdf
- Local PDF: pdf/2026-12-03_11_Physics-based, data-driven cell-scale membrane simulations with HMFF.pdf

Simulating entire cells represents the next frontier of computational biology. Achieving this goal requires methods that accurately describe cellular membranes across spatial and temporal scales. Although three-dimensional electron microscopy enables detailed membrane visualization, limitations on acquisition geometry, data quality and field of view often result in fragmented membrane representations incompatible with simulations. Here, to resolve this, we introduce Helfrich Monte Carlo flexible fitting (HMFF), an approach that integrates experimental density data into physical simulations to determine membrane structure. Through the accompanying Mosaic software platform, we apply HMFF to influenza virus-like particles, Mycoplasma pneumoniae cells and entire eukaryotic organelles. The resulting models enable multiscale simulations spanning millions of lipids and proteins at experimentally determined positions, support quantitative morphological analysis, assess uncertainty in membrane localization and reveal physical effects implicit in the data. Together, these capabilities establish a foundation for data-driven cell-scale membrane simulations.

## 12. Dysregulation of Hippo and Wnt Signaling in Leydig Cell Tumors: An Integrated Spatial Transcriptomics and Micro‐Proteomics Study

- Authors: Zhongkai Guo, Jun Zhu, Chenyao Deng, Qiancheng Zhao, Yizhuo Ai, Zishui Fang, Aixiang Wang, Jiaxing Li, Yuzhuo Yang, Zirun Jin, Hui Jiang
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-01
- DOI: https://doi.org/10.1002/advs.79029
- Categories: Testicular diseases and treatments, Hippo pathway signaling and YAP/TAZ, Single-cell and spatial transcriptomics
- Relevance: 2.345245652263812
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79029
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79029
- Local PDF: Not downloaded

Leydig cell tumors (LCTs) constitute the most prevalent subtype of testicular sex cord-stromal tumors in males. While the majority follow a benign clinical trajectory, approximately 5%-10% exhibit aggressive biological behavior, which is associated with a dismal prognosis. Nevertheless, the molecular mechanisms governing LCT oncogenesis and progression remain poorly characterized. In this study, we employed an integrative multi-omics strategy combining spatial transcriptomics (ST) and micro-proteomics (MOP) to comprehensively map the spatial molecular architecture of three LCT cases. ST analysis resolved 18 distinct transcriptional clusters, thereby elucidating profound intratumoral heterogeneity. Moreover, pseudotime trajectory inference delineated a branched evolutionary trajectory underpinning malignant progression. Integrated ST and MOP analyses identified the Hippo and Wnt signaling cascades as pivotal regulatory nodes driving tumorigenesis, and these findings were rigorously validated at both cellular and murine levels. Collectively, our data posit that therapeutic interception of these signaling axes represents a promising strategy for managing aggressive LCTs.

## 13. LUMA4D: Generative Prior-Guided Relightable Volumetric Performance Reconstruction With Disentangled Motion-Appearance Gaussians

- Authors: Yi Sun, Huan Wang, Chenyang Wang, Shunyuan Zheng, Boyao Zhou, Yebin Liu, Shengping Zhang
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-30
- DOI: https://doi.org/10.1109/tpami.2026.3757443
- Categories: 3D Shape Modeling and Analysis, Computer Graphics and Visualization Techniques, Advanced Vision and Imaging
- Relevance: 2.254741262181021
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3757443
- PDF: Unavailable
- Local PDF: Not downloaded

We present LUMA4D, a novel relightable volumetric performance reconstruction method for dynamic human performances, enabling photorealistic free-viewpoint rendering under diverse illumination. Existing approaches often suffer from temporal inconsistencies and the ill-posed nature of inverse rendering under unknown lighting. LUMA4D addresses these challenges by integrating generalizable geometry and material priors from foundation models into a disentangled, temporally consistent motion-appearance Gaussian representation. To provide the geometric basis for constructing this representation, we introduce Dynamic Feature SDF (DF-SDF), a multi-plane hash-encoded dynamic signed distance field that captures rich spatio-temporal features and reconstructs continuous geometric representations. From the first-frame DF-SDF mesh, we uniformly sample sparse motion Gaussians as a reference frame and explicitly track their deformations to ensure structural correspondences. Building on the tracked motion Gaussians, dense appearance Gaussians are bound to their motion backbone and enriched with high-dimensional spatio-temporal features to resolve pose-dependent texture ambiguities. Finally, our physically-based rendering (PBR) pipeline, guided by strong geometry and material priors from foundation models, incorporates ray visibility and indirect illumination modeling to achieve precise intrinsic decomposition and realistic global-illumination effects. Extensive experiments on synthetic and real datasets demonstrate that LUMA4D achieves superior overall reconstruction and relighting performance.

## 14. Uncovering RNA dependencies in lung cancer through CRISPR–Cas13d functional genomics

- Authors: Fernanda Guadalupe Arriaga-González, Nithila A. Joseph, Stefan Peidli, Demetrios Aspris, Josephine Ilott, Jamie Billington, Eliza Yankova, Maria Eleftheriou, Siân Evans, Victoria J. Harle, Rebeca Olvera-León, Rafaela Fagundes, Larissa Satiko Alcântara Sekimoto Matsuyama, Wolfgang K. Huber, Sunay Usluer, David J. Adams, Konstantinos Tzelepis
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1186/s13059-026-04374-7
- Categories: CRISPR and Genetic Engineering, Cancer-related molecular mechanisms research, Chromatin Remodeling and Cancer
- Relevance: 2.1876209672619105
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04374-7
- PDF: Unavailable
- Local PDF: Not downloaded

Background Functional genomics largely relies on CRISPR–Cas9 to interrogate genetic dependencies in cancer. However, this system causes double-stranded DNA breaks that can introduce context-specific artefacts, while its dependence on nonsense-mediated decay restricts its application to protein-coding genes. Results We establish CRISPR–Cas13d as a versatile RNA-targeting platform for systematically interrogating both protein-coding and non-coding transcripts using pooled, arrayed and single-cell perturbation screens across lung cancer cell lines. Cas13d achieves efficient and specific target transcript knockdown, producing outcomes comparable to those obtained with Cas9 while avoiding artefacts that complicate the analysis of Cas9 screening data. Transcriptome-wide analyses reveal known and novel dependencies in lung cancer cells, including long non-coding RNAs (lncRNAs) with strong context-specific effects. In particular, we identify SNHG15 and SNHG16 as oncogenic lncRNAs that interact with MYC signalling. Their depletion reduces c-MYC protein levels, arrests cell-cycle progression and suppresses proliferation. Single-cell CaRPool-Seq analysis further links these lncRNAs to MYC-driven programmes, highlighting mechanistic convergence with a major cancer driver. Conclusions These results establish Cas13d as a robust platform for the scalable interrogation of loss-of-function vulnerabilities in both coding and non-coding transcripts in lung cancer.

## 15. AgentHealer: Self-Healing Defense Against Tool-Invocation Hijacking in LLM Agents

- Authors: Bo Liu, Peiwen Zhu, Pingyi Hu, Zhaoyan Xu, Shaofeng Zhao, Yao Wu, Mengli Zhai, Xiaokang Wang, Joey Tianyi Zhou, Laurence T. Yang
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-30
- DOI: https://doi.org/10.1109/tpami.2026.3758290
- Categories: Adversarial Robustness in Machine Learning, Security and Verification in Computing, Network Security and Intrusion Detection
- Relevance: 2.181251646850549
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3758290
- PDF: Unavailable
- Local PDF: Not downloaded

LLM agents are vulnerable to indirect prompt injection: malicious instructions hidden in untrusted external data sources, such as web pages, emails, or documents, can hijack agent behavior and induce unauthorized actions. Most existing defenses either rely on hardened prompts, which remain brittle against tool-aware payloads, or block suspicious executions, protecting security at the cost of task completion. Recent correction attempts, meanwhile, do not restore the execution state. These limitations motivate recovery mechanisms that preserve legitimate task progress. We present AgentHealer, a runtime defense that treats IPI as a recoverable contamination problem. AgentHealer maintains a Logical Dependency Tree to track the causal provenance of agent execution through sanitized semantic summaries. A detection module uses this structure to detect invocations whose task anchor deviates from the user's request, while a Healer module sanitizes contaminated tool returns and rolls the agent back to a clean checkpoint. On the AgentDojo benchmark, AgentHealer reduces ASR from 23.50% to 1.16%, achieves higher utility under attack than the undefended baseline, and preserves near-baseline overhead on benign tasks. Across multiple attack variants and different LLM models, AgentHealer substantially suppresses unauthorized tool use, although targeted attribution attacks expose remaining vulnerabilities. These results show that correction and rollback can substantially weaken the security&utility tradeoff of tool-using agents.

## 16. Multi-omics analysis of human bone marrow across fetal and adult stages informs strategies for in vitro B lymphopoiesis

- Authors: Roser Vilarrasa‐Blasi, Seungjoon Kim, Jakov Korzhenevich, Franziska Schmidt, J. Patrick Pett, Batuhan Çakır, Michael Svatoň, Chenqu Suo, Oxana Nashchekina, Frederick C.K. Wong, Di Zhou, Carmen Sancho‐Serra, Ryan M. Colligan, Yale S. Michaels, Carla Zimmerman, Kevin Troulé, Yinshui Chang, Rina Sakata, Hananeh Aliee, Valentina Lorenzi, Marie Moullet, Davide Carra, Leonardo Morsut, Elena Prigmore, Martin Prete, Moritz Florian Mayr, Hagen Schmal, Khalid Shoumariyeh, Roser Vento-Tormo, Charlotte U. Zajc, Iva Kelava, Sarah Amalia Teichmann, Klaus Warnatz, Biola M. Javierre, Luz García‐Alonso, Peter W. Zandstra, Marta Rizzi, Roser Vento‐Tormo
- Source: openalex
- Venue type: journal
- Journal: Nature Genetics
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1038/s41588-026-02836-z
- Categories: Single-cell and spatial transcriptomics, T-cell and B-cell Immunology, Hematopoietic Stem Cell Transplantation
- Relevance: 2.089450565118403
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41588-026-02836-z
- PDF: https://www.nature.com/articles/s41588-026-02836-z.pdf
- Local PDF: pdf/2026-12-03_16_Multi-omics analysis of human bone marrow across fetal and adult stages informs strategies for in vitro B lymphopoiesis.pdf

Human bone marrow becomes the site of B lymphopoiesis from the second trimester of pregnancy onward. Prenatal and adult B cell progenitors contribute differently to hematopoietic malignancies, with an unclear molecular basis. Here we created a single-cell atlas of gene expression and chromatin accessibility from over 1.5 million bone marrow cells covering immune and stromal compartments across the human lifespan. Integration of our cohort with public datasets resolved intrinsic and extrinsic regulators of prenatal and adult B lymphopoiesis. Despite similar B cell developmental trajectories, we identify a postnatal ‘preProB-like’ population and uncover prenatal cells with leukemia-associated features, including enhanced proliferation, higher RAG1/RAG2 activity, extrinsic IL7 signaling and reduced bone marrow retention. Our dataset informed a feeder-free protocol for B cell precursor generation from human induced pluripotent stem cells. Together, our in vivo and in vitro atlas provides a resource for investigating the molecular features of B lymphopoiesis and hematological malignancies.

## 17. Altered organization of the cortical morphometric similarity gradient reveals multiscale neural correlates of tobacco use disorder

- Authors: Guohao Lu, Longyao Ma, Yichen Guo, Yang Liu, Sha Zhou, Mengzhe Zhang, Weijian Wang, Shaoqiang Han, Yong Zhang
- Source: openalex
- Venue type: journal
- Journal: Communications Biology
- Publication status: published
- Publication date: 2026-11-30
- DOI: https://doi.org/10.1038/s42003-026-11424-0
- Categories: Functional Brain Connectivity Studies, Smoking Behavior and Cessation, Advanced Neuroimaging Techniques and Applications
- Relevance: 2.006794497440976
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42003-026-11424-0
- PDF: https://www.nature.com/articles/s42003-026-11424-0_reference.pdf
- Local PDF: pdf/2026-12-03_17_Altered organization of the cortical morphometric similarity gradient reveals multiscale neural correlates of tobacco us.pdf

Tobacco use disorder is associated with distributed cortical abnormalities, but how these changes are organized along a leading axis of cortical morphology remains unclear. We constructed individualized morphometric similarity networks from five T1-weighted MRI features in 51 men with tobacco use disorder and 41 healthy controls and derived the first non-trivial cortical morphometric gradient using diffusion map embedding. Participants with tobacco use disorder showed lower relative gradient positions in bilateral temporal-parahippocampal regions and the right temporal pole, a higher position in the right lateral orbital sulcus, and network-level differences involving the frontoparietal, dorsal attention, and limbic systems. A structurally informed, targeted five-node spDCM follow-up identified direction-specific effective-connectivity differences among the implicated regions. At the whole-cortex level, the group-effect pattern showed spatial correspondence with distributed normative neurochemical architecture beyond the canonical functional gradient. Two selective network-gradient associations with smoking motivation survived correction, and the seven-network MSN-G1 profile showed modest exploratory, internally cross-validated prediction of nicotine dependence severity. Together, these findings characterize altered organization of the cortical morphometric similarity gradient in tobacco use disorder across regional, circuit, molecular, and clinical levels.
