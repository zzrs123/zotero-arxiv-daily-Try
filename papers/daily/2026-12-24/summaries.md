# Paper Daily Reading - 2026-12-24

## 1. BRIDGE: Brain Regional Identity-Guided Expert Routing for Adaptive Graph Learning with Large Language Models

- Authors: Mujie Liu, Falih Gozi Febrinanto, Xinyang Zhao, Tao Tang, Shuo Yu, Veeky Baths, Xin Zheng, Xiuzhen Zhang, Feng Xia
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.743255941537976
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35823v1
- PDF: https://arxiv.org/pdf/2612.35823v1
- Local PDF: pdf/2026-12-24_01_BRIDGE_ Brain Regional Identity-Guided Expert Routing for Adaptive Graph Learning with Large Language Models.pdf

Brain graph learning provides a powerful framework for studying psychiatric disorders by modeling interactions among brain regions. However, existing approaches often treat brain regions as homogeneous nodes and overlook their distinct structural identities when selecting relational inductive biases. Although mixture-of-experts (MoE) learning enables adaptive modeling, existing routing strategies are predominantly feature-driven and lack biologically grounded guidance. We propose BRIDGE, a large language model (LLM)-enhanced framework for identity-guided expert routing in brain graph learning. BRIDGE converts subject-specific brain graphs into compact structural tokens that capture topology-aware regional roles. An LLM serves as an offline semantic prior generator, integrating structural evidence, domain knowledge, and abnormal connectivity patterns to guide adaptive expert selection and graph representation learning. This design enables heterogeneous brain regions to select complementary local, global, and multi-scale graph-processing mechanisms. Experiments on ABIDE and ADHD-200 show that BRIDGE achieves the highest mean accuracy, AUC, and precision among the evaluated baselines, reaching AUC scores of 70.82\% and 65.82\%, respectively. Additional controls support the utility of structural identity and semantic-guided expert selection. Network-level routing analyses characterize model-derived processing preferences, offering exploratory insights into heterogeneous brain connectivity patterns. The code repository is https://github.com/mjliu99/BRIDGE.

## 2. Exploring multicellular regulatory networks with a multi-agent AI system

- Authors: Xiao Xiao, Jiashu He, Sizhuang He, Shiyang Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: q-bio.QM
- Relevance: 3.6056550141459343
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35868v1
- PDF: https://arxiv.org/pdf/2612.35868v1
- Local PDF: pdf/2026-12-24_02_Exploring multicellular regulatory networks with a multi-agent AI system.pdf

Identifying ligand--receptor interactions that drive pathogenic cell states can reveal targets for therapeutic intervention. Yet linking intercellular signals to downstream transcriptional programs remains challenging: it requires both single-cell spatial resolution and transcriptome-wide coverage from scRNA-seq and imaging-based spatial transcriptomics but imputation results varies across methods, statistical models with different inductive bias and assumpations often disagree, and running multiple pipelines and evaluating their predictions against existing database and literature remain labor-intensive. Here we present MCRN-agent, a multi-agent framework for exploring multicellular regulatory networks through a graphical interface and natural-language queries. Given paired imaging-based spatial transcriptomics and single-cell RNA sequencing data, MCRN-agent prioritizes LR interactions by consensus across imputation methods and spatial signaling models, then integrates evidence from 12 curated resources and the literature through large language model reasoning. In breast cancer and Alzheimer's disease, MCRN-agent identified LR interactions significantly associated with \textit{MRC1} expression in tumor-associated macrophages and microglial immune activation, respectively, with support across imputation methods and statistical models, databases and published studies. MCRN-agent enables systematic exploration of multicellular regulatory networks and prioritization of signaling interactions for experimental investigation.

## 3. Graph Diffusion Generates Biological Pathways Supported by Independent Transcriptomic Evidence

- Authors: Lennart Benedikt Otte, Christer Hogstrand, Adil Mardinoglu, Miao Guo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.5659020110291606
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36060v1
- PDF: https://arxiv.org/pdf/2612.36060v1
- Local PDF: pdf/2026-12-24_03_Graph Diffusion Generates Biological Pathways Supported by Independent Transcriptomic Evidence.pdf

Curated metabolic reconstructions encode established biochemical knowledge but remain incomplete. We develop a graph diffusion framework that generates biological pathway candidates by jointly modeling genes, enzymes and metabolites as well as their interaction connectivity. Using human and Escherichia coli metabolic reconstructions, we test the capability of 3 competing diffusion models as well as a VAE baseline to construct pathways consistent with transcriptomic co-expression and perturbation evidence. The generated pathways recover biologically coherent entity groups: subsystem purity and gene co-expression are comparable to held-out subgraphs, while proposed links exhibit 1.6 to 2.3 fold enrichment for propagated co-expression relative to matched random non-edges. Read in context, the same denoiser recovers hidden reactions beyond a degree-based baseline (AUC 0.76) and proposes ranked repairs, mostly missing transport or localisation steps, for 42 dead-end metabolites of Human-GEM. These results establish a computational route to prioritising pathway hypotheses while identifying biochemical wiring.

## 4. Geometric Deep Learning for Molecular Modelling and Design

- Authors: Chaitanya K. Joshi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: 10.17863/CAM.128675
- Categories: cs.LG, cs.AI
- Relevance: 3.4591984106083737
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35952v1
- PDF: https://arxiv.org/pdf/2612.35952v1
- Local PDF: pdf/2026-12-24_04_Geometric Deep Learning for Molecular Modelling and Design.pdf

Molecules are the foundations of biological life and physical materials. Computational modelling of molecular behaviour remains a grand challenge as molecules span a spectrum of complexity: from periodic crystals to non-periodic biomolecules; from small drug-like molecules to massive proteins; and from data-rich to data-scarce domains. Despite this diversity, all molecular systems share fundamental building blocks: atoms and their interactions in 3D space governed by physical laws. This thesis develops Geometric Deep Learning models that leverage these shared principles to advance molecular modelling. The first part establishes unified foundations for molecular representation learning and generative modelling. I introduce the Geometric Weisfeiler-Leman Test (GWL), a mathematical framework that characterizes the expressive power of invariant and equivariant Graph Neural Networks, and offers mechanistic insights into how they distinguish 3D molecular structures. Building on these insights, I introduce the All-atom Diffusion Transformer (ADiT), a unified generative architecture that models both periodic crystals and non-periodic molecules. ADiT shows that joint training across diverse datasets enables scaling capabilities analogous to large language models, achieving state-of-the-art performance across molecular generation benchmarks. The second part introduces gRNAde, a structure-conditioned RNA language model for inverse design that addresses the limited data and inherent flexibility of RNA molecules. Validated through wet lab experiments, gRNAde outperforms physics-based methods and achieves human expert-level accuracy in pseudoknotted RNA design while remaining fully automated and scalable. Most notably, gRNAde generates functional RNA enzymes that are evolutionarily distant from known sequences, opening new avenues for designing RNA structures with programmable functions.

## 5. Bridging Common Data Models and AI: A Hybrid Neuro-Symbolic Architecture for Biomedical Interoperability

- Authors: Ivo D. Dinov, Simeone Marino
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-07-13
- DOI: Unavailable
- Categories: cs.DB, cs.LG
- Relevance: 3.45799629340888
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35554v1
- PDF: https://arxiv.org/pdf/2612.35554v1
- Local PDF: pdf/2026-12-24_05_Bridging Common Data Models and AI_ A Hybrid Neuro-Symbolic Architecture for Biomedical Interoperability.pdf

Biomedical interoperability is commonly pursued by transforming heterogeneous data into common data elements, controlled terminologies, ontologies, or common data models. These schema-first approaches remain indispensable for reproducible analysis, regulatory reporting, and explicit provenance, but they require costly early commitment to shared definitions and often lag behind rapidly changing, multimodal data. Modern representation models, large language models, retrieval-augmented generation, vector indexes, and knowledge graphs support a complementary form of semantic interoperability where candidate correspondences and relevant records are identified at query time rather than exhaustively encoded before use. This article develops a rigorous hybrid framework for that transition. The framework distinguishes discoverability, semantic comparability, statistical comparability, and decision-grade reproducibility; formalizes data-element descriptions, probabilistic mapping relations, transformation rules, calibrated abstention, and hybrid retrieval; and separates federated search, federated statistical analysis, and federated model training. A reference architecture combines immutable source data, a minimal typed anchor, a semantic representation layer, an auditable mapping registry, policy-aware query planning, site-local execution, and protected aggregation. The framework does not treat vector proximity or language-model output as proof of semantic equivalence. Instead, AI components generate and rank hypotheses that must satisfy datatype, unit, value-domain, temporal, population, and provenance constraints and must be validated at the level required by the intended use. This architecture provides a viable alternative to universal up-front harmonization for discovery and data onboarding while preserving structured models wherever exact semantics, estimands, and auditability are required.

## 6. CoverKG: Coverage and Compactness Dual Rewards for Knowledge Graph Extraction

- Authors: Wenzhuo Fan, Xintong Li, Yaoze Zhang, Qinyuan Qin, Gaopeng Wang, Yao Zhu, Botian Shi, Chunlong Huang, Pinlong Cai
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.3805194990989866
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36662v1
- PDF: https://arxiv.org/pdf/2612.36662v1
- Local PDF: pdf/2026-12-24_06_CoverKG_ Coverage and Compactness Dual Rewards for Knowledge Graph Extraction.pdf

Knowledge-graph-based retrieval-augmented generation relies on an LLM extractor to build a graph index, the quality of which directly governs retrieval effectiveness and storage efficiency. Yet existing methods supervise the extractor only through downstream QA accuracy. This sparse, end-to-end signal cannot diagnose whether failures arise from insufficient semantic coverage or from redundant extractions that introduce noise into retrieval.We introduce CoverKG, a framework that characterizes index quality through two complementary objectives, namely coverage and compactness, and converts this characterization into a construction-time training signal that can be computed for every source chunk and used to optimize the extractor with reinforcement learning.Coverage aligns the source sentences with the extracted graph elements to pinpoint missing semantics at the sentence level. Compactness evaluates each element's marginal contribution relative to the other elements in the same extraction, directly penalizing redundancy. A composite reward balancing both objectives drives policy optimization. The framework is readily applicable to the graph construction stage of various graph-based RAG systems.Experiments across multiple graph-based RAG pipelines and QA benchmarks show that, even under the same downstream evaluation protocol as prior work, extractors trained with CoverKG consistently achieve higher accuracy with more compact graph indices, demonstrating that per-chunk, dual-objective supervision at index construction time yields both more effective retrieval and more efficient storage.

## 7. Unlocking diverse molecular binding modes using latent feature sampling

- Authors: Houtim Lai, Peng Zhou, Huaxian Jia, Geyan Ye, Kun Xie, Wei Liu, Alexander Ng, Xiangxiang Zeng
- Source: openalex
- Venue type: journal
- Journal: Nature Machine Intelligence
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1038/s42256-026-01352-3
- Categories: Protein Structure and Dynamics, Computational Drug Discovery Methods, Machine Learning in Bioinformatics
- Relevance: 3.2971918002002862
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42256-026-01352-3
- PDF: https://www.nature.com/articles/s42256-026-01352-3.pdf
- Local PDF: pdf/2026-12-24_07_Unlocking diverse molecular binding modes using latent feature sampling.pdf

Deep learning has revolutionized the prediction of biomolecular structures, yet accurately identifying diverse intermolecular binding sites remains a persistent challenge. Current state-of-the-art models often stagnate in dominant local minima determined by co-evolutionary biases, failing to sample biologically critical alternative conformations. Here we present DynaHelix, a framework that actively steers the generative process to unlock diverse binding modes encoded within the latent space of structure prediction models. Unlike methods relying on stochastic perturbations of MSAs, DynaHelix analyses intermediate pairwise features to identify potential interaction hot spots. These are converted into targeted geometric constraints that drive the diffusion model to explore specific, under-represented interfaces. We demonstrate that DynaHelix outperforms leading open-source models including Protenix, Chai-1 and Boltz-1 across comprehensive benchmarks such as FoldBench and challenging targets from CASP15 and CASP16. In particular, our approach achieves superior structural accuracy for complex antibody–antigen and protein–DNA interactions and reduces the computational sampling budget by an order of magnitude. By enabling deterministic control over the sampling landscape, DynaHelix offers a generalizable pathway for resolving high-ambiguity molecular interactions essential for mechanistic biology and drug discovery.

## 8. Identifiable Feedback-Controlled Latent Flow for Unpaired Single-cell Spatio-Temporal Dynamics

- Authors: Jianle Sun, Kun Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-05
- DOI: Unavailable
- Categories: q-bio.QM
- Relevance: 3.2727498610945878
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35877v1
- PDF: https://arxiv.org/pdf/2612.35877v1
- Local PDF: pdf/2026-12-24_08_Identifiable Feedback-Controlled Latent Flow for Unpaired Single-cell Spatio-Temporal Dynamics.pdf

Reconstructing the gene regulatory dynamics underlying tissue development from unpaired, cross-sectional spatial transcriptomic snapshots poses a significant challenge in single-cell biology. While recent optimal transport and flow-based methods have advanced trajectory interpolation, their unconstrained latent dynamics lack identifiability, hindering reliable discovery of the underlying regulatory mechanisms. To address this, we propose single-cell Identifiable Feedback-controlled Latent Flow (scIFLF), a generative framework that introduces a physics-inspired structural prior that decomposes the latent flow into a macroscopic developmental drift and a restorative feedback toward functional attractors. Crucially, the gene-regulatory Jacobian is shown to be uniquely identifiable, invariant to the latent ambiguity, enabling principled discovery of gene regulations directly from the learned flow. Implemented with a multimodal Neural ODE, scIFLF aligns latent trajectories using entropy-regularized optimal transport. Benchmark experiments demonstrate that scIFLF outperforms state-of-the-art methods in trajectory interpolation and spatial coherence, while successfully recovering key driver genes of tissue development and organogenesis, bridging the gap between deep generative flexibility and biological interpretability.

## 9. Graph Neural Networks for Capturing System Structure in Surrogate Simulation Models

- Authors: Wang Cen, Peter J. Haas
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.2556775160608407
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36302v1
- PDF: https://arxiv.org/pdf/2612.36302v1
- Local PDF: pdf/2026-12-24_09_Graph Neural Networks for Capturing System Structure in Surrogate Simulation Models.pdf

For large, complex simulation models, metamodeling enables rapid operational prediction and simulation-based optimization over many alternative designs. Existing metamodeling methods, including stochastic kriging and standard neural networks, are limited to fixed-length numerical input vectors and scalar outputs, and cannot handle settings where a simulation model's structure (e.g., a queueing network topology or stochastic activity network layout) varies across designs. We introduce a new simulation metamodeling framework that addresses this gap in two complementary ways. First, we employ graph neural networks (GrNNs) to encode variable graph structure alongside real-valued and integer-ordered parameters, yielding "graph metamodels" (GMMs). Second, we combine GrNNs with generative neural networks (conditional variational autoencoders and LSTMs) so a single fitted metamodel can produce summary statistics like E[Y], i.i.d. samples from the output distribution, or stochastic process trajectories mimicking simulation dynamics, enabling estimation of arbitrary output statistics. Our metamodels can serve as surrogates in operational or large-scale system-design settings. Furthermore, we introduce HiLo, a novel metamodel-training method leveraging common random numbers and difference learning to substantially reduce simulation expenditure without sacrificing accuracy. An infinite-width neural network analysis of HiLo provides, to our knowledge, the first formal link between neural-network and classical Gaussian-process (stochastic kriging) metamodels, yielding closed-form asymptotic expressions that illuminate when and why HiLo outperforms direct training. Empirically, GMMs accurately model diverse simulation models, and HiLo outperforms generic active-learning methods, reducing required training simulation replications by up to approximately 80%.

## 10. Cellpose4: improved generalization for biological segmentation

- Authors: Marius Pachitariu, Michael Rariden, Carsen A. Stringer
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1038/s41592-026-03283-8
- Categories: Cell Image Analysis Techniques, Advanced Neural Network Applications, Medical Image Segmentation Techniques
- Relevance: 3.2305733452574166
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03283-8
- PDF: https://www.nature.com/articles/s41592-026-03283-8.pdf
- Local PDF: pdf/2026-12-24_10_Cellpose4_ improved generalization for biological segmentation.pdf

Modern algorithms for biological segmentation perform well on images that are similar to their training set. For practical deployment in novel experimental conditions, it is useful to create models that generalize broadly to unseen image categories. Here, to obtain improved generalization, we adapted the pretrained transformer backbone of two foundation models (Segment Anything Model v1 and DINO v3) to the Cellpose framework. The resulting models substantially outperform interhuman agreement. The models are also robust to channel shuffling, cell size, contrast inversions, shot noise, undersampling, isotropic blur and anisotropic blur. The new models can be readily adopted into the Cellpose ecosystem, which includes fine-tuning, human-in-the-loop training, image restoration and three-dimensional segmentation approaches.

## 11. Local Constraint-Based Causal Discovery in the Presence of Cycles and Latent Variables

- Authors: Zheng Li, Feng Xie, Haocheng Zhang, Mingjie Chen, Xichen Guo, Hao Zhang, Shuigeng Zhou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 3.2297720839452007
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36205v1
- PDF: https://arxiv.org/pdf/2612.36205v1
- Local PDF: pdf/2026-12-24_11_Local Constraint-Based Causal Discovery in the Presence of Cycles and Latent Variables.pdf

Local causal discovery is of practical importance because many practical needs call only for identifying the causal structure surrounding a single target variable, making recovery of the entire global structure unnecessary. However, existing local methods typically assume acyclicity or the absence of latent variables. We study local causal discovery when cycles and latent variables are both present. We first characterize a local region sufficient for target-specific structure learning and establish which locally learned causal information is consistent with that obtained from global discovery. Building on these results, we propose a local constraint-based algorithm and prove that, under standard assumptions, it is sound and complete, recovering the same identifiable structure around the target as global causal discovery. Extensive experiments on random and real-world structures demonstrate the effectiveness and efficiency of our method.

## 12. CoFUSE-MIL: Consensus-Guided Multi-Foundation Model Fusion for Reliable Whole-Slide Classification

- Authors: Yuqian Wang, Yekai Shen, Zishun Liao, Wenting Chen, Rui Yan, S Kevin Zhou, Qingsong Yao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: eess.IV, cs.AI, q-bio.QM
- Relevance: 3.0981145296535653
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37403v1
- PDF: https://arxiv.org/pdf/2612.37403v1
- Local PDF: pdf/2026-12-24_12_CoFUSE-MIL_ Consensus-Guided Multi-Foundation Model Fusion for Reliable Whole-Slide Classification.pdf

Pathology foundation models (FMs) provide heterogeneous representations of whole-slide images (WSIs), offering complementary perspectives on diverse tissue morphologies. However, effectively integrating these representations remains challenging: slide-level ensembling overlooks cross-FM interactions, while dense patch-level fusion must handle numerous high-dimensional features. We propose CoFUSE-MIL, a consensus-guided multi-FM fusion framework that organizes diagnostic evidence at the patch-group level. First, Consensus-Evidence Patch Grouping (CEPG) identifies representative patches of shared interest across FMs, capturing evidence from diverse tissue morphologies while fusing heterogeneous representations over shared tissue supports. Second, FM-Specific Residual Evidence (FSRE) explores information not adequately captured by the shared groups, extracting complementary residual evidence to refine the consensus prediction. Finally, Evidence Stability Calibration (ESC) averages predictions over randomly retained evidence-group subsets and derives confidence from the resulting probability distribution. Together, these designs leverage the complementary strengths of heterogeneous FMs through patch-group-level evidence fusion, supporting WSI classification and uncertainty quantification. Experiments across 15 tasks spanning 11 dataset groups demonstrate that CoFUSE-MIL improves balanced accuracy by an average of 2.87 percentage points over the strongest reported baseline on eight subtyping tasks. Notably, our method achieves the best uncertainty calibration among competing approaches while maintaining accurate and reliable predictions.

## 13. Measuring and Improving Sparse Autoencoder Monosemanticity

- Authors: Yunhang Yao, Shijie Ren, Haoyang Zhou, Xiting Wang, Zongwei Wang, Jialing Tao, Jiaqi Weng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.0936999552405404
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36745v1
- PDF: https://arxiv.org/pdf/2612.36745v1
- Local PDF: pdf/2026-12-24_13_Measuring and Improving Sparse Autoencoder Monosemanticity.pdf

Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and interpretable features. However, the training objectives of most existing SAEs primarily focus on reconstruction fidelity and sparsity, without explicitly encouraging semantic disentanglement. As a result, many SAE features are not monosemantic in a strict sense: a single feature often responds to multiple unrelated patterns, which limits both interpretability of SAE features and the effectiveness of feature-level model interventions. In this paper, we investigate the monosemanticity of features learned by SAEs. Specifically, we first introduce a simple monosemanticity metric that measures the monosemanticity of a feature by computing the similarity among context-aware embeddings of all tokens that strongly activate a given feature. We then propose the Contrastive Latents Sparse Autoencoder (CLSAE), which imposes contrastive learning constraints on SAE latent representations and jointly optimizes reconstruction and contrastive objectives. This training paradigm encourages polysemous latent units to decompose into a larger set of semantically purer latent units, thereby improving the monosemanticity of the learned features. Extensive experiments conducted on Llama-3.2-1B-Instruct demonstrate that CLSAE extracts more interpretable features and achieves higher monosemanticity scores. Moreover, CLSAE enables more effective control of model behavior in downstream model steering tasks. The code is available at https://anonymous.4open.science/r/CLSAE-C621

## 14. MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers

- Authors: Andrew Bond, Hakan Çapuk, Riad Shahbazov, Sinemis Toktas, Ilkin Umut Melanlioglu, Erkut Erdem, Aykut Erdem
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.087118909891604
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37440v1
- PDF: https://arxiv.org/pdf/2612.37440v1
- Local PDF: pdf/2026-12-24_14_MIRAGE_ Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers.pdf

Many pretrained vision transformers produce representations that can be decoded into structured outputs through their task-specific heads. For example, VGGT maps a shared representation to depth maps, camera poses, and 3D point maps. We show that these representations can themselves be generated directly, turning a pretrained transformer into a generative model whose existing frozen heads decode the generated samples. We introduce MIRAGE (Multi-modal Implicit Representation Aligned GEneration), which learns a compact latent representation of pretrained ViT features using a hybrid spherical VAE, and generates these latents with a geometry-aware diffusion transformer trained using manifold rectified flow. Self-representation alignment (self-REPA) aligns intermediate diffusion features with the target ViT to improve generation quality. For long sequences, temporal compression and per-frame flow times allow the same model to generate clips in parallel or roll forward beyond its training window. We evaluate MIRAGE on four geometric encoders. Compared with diffusion directly in the features of PAGE-4D, Depth Anything V2, and DUSt3R, MIRAGE achieves depth-FVD within 1-6% of the baselines using latents that are 16-64x smaller, while sampling 2x faster with 4-13x less peak memory beyond model weights. It also achieves lower depth-gradient divergences, indicating better preservation of local geometric structure. Controlled ablations show that combining spherical directions with log-normal radii improves depth-FVD over Gaussian and direction-only latents of comparable reconstruction quality. We also demonstrate applicability to DINOv2 features decoded to RGB and to audio. MIRAGE thus turns pretrained transformers with task heads into generative models of their own task-aware representations, covering multiple output modalities without modeling each one separately.

## 15. NILES: A Circuit Language for Foundation Models in Generative Physical Design

- Authors: Arash Hassibi, Pouria Mistani, Soheil Nazar Shahsavani
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL
- Relevance: 3.062218052036827
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36133v1
- PDF: https://arxiv.org/pdf/2612.36133v1
- Local PDF: pdf/2026-12-24_15_NILES_ A Circuit Language for Foundation Models in Generative Physical Design.pdf

NILES is a language that represents an implemented circuit as aligned token sequences, analogous to SMILES for molecular graphs. Each sequence is a traversal with branch delimiters for fan-out and paired markers for reconvergent loops, and aligned tracks carry relative pointers, logic function, electrical characterization, and physical implementation. A single grammar describes the inside of a standard cell, a routed net, and a connected netlist subgraph, so transformers can read circuit structure and physics from the same aligned sequence, with no separate graph encoder. NILESformer is a foundation model for circuits built from three such transformers: cell2vec, net2vec, and netlist2vec encode the three levels, where netlist2vec composes the cell and interconnect states into a contextual representation of the subgraph. Trained on an optimized design and controlled perturbations evaluated with a commercial place-and-route tool, NILESformer jointly learns two capabilities: a prior over the cell variants that the place-and-route flow selects and a differentiable predictor of timing, power, leakage, and area. As a first demonstration, it sizes the cells of a subgraph with masked discrete diffusion, which resolves their variant tokens step by step: the prior proposes likely choices and the predictor steers them toward the optimum of the sizing objective, replacing candidate-by-candidate tool analysis without enumerating every combination of cell variants. On unseen stages of an industrial 7 nm block, NILESformer achieves sub-picosecond timing accuracy (0.29 ps median error) and, when used as a differentiable simulator, finds the global optimum of its sizing objective on 98% of enumerable subgraphs and processes 666 subgraph-sizing calls per second on four A100 GPUs. Inside a commercial place-and-route tool, NILESformer repairs 67-71% of stages whose timing limits are tightened by 10%.

## 16. Masked Generative Pretraining Improves Cross-Dataset Transfer in Pixel-Space Diffusion

- Authors: Shu Wei, Jiachen Lei, Jiahong Wu, Xiangxiang Chu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.0579083964753506
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36664v1
- PDF: https://arxiv.org/pdf/2612.36664v1
- Local PDF: pdf/2026-12-24_16_Masked Generative Pretraining Improves Cross-Dataset Transfer in Pixel-Space Diffusion.pdf

Pixel-space diffusion models have recently seen a revival in image generation, yet their training remains less efficient than that of their latent-space counterparts. Existing methods reduce this cost by equipping diffusion models with external representations from clean images. In contrast, representation consistency training, a new generative pretraining paradigm, stands out as it eliminates the need for any off-the-shelf semantic encoders. It proposes pretraining the diffusion model to simultaneously capture meaningful visual semantics from clean images while aligning them with data points across various noise levels. Nevertheless, its training depends on contrastive learning with hand-crafted augmentations. These augmentations impose predefined invariances during pretraining, potentially limiting model performance when transferred to downstream target distributions that substantially deviate from the pretraining manifold. To address this, we propose Masked Pixel-space Generative Pretraining (MPG), an augmentation-free framework based on masked image modeling. MPG trains the encoder to recover masked image regions and aligns the resulting predictions across different noise levels. Under the same architectures and fine-tuning settings, MPG produces better generation performance across seven downstream datasets, while retaining competitive generation quality on ImageNet-256. Further analyses show that MPG exhibits weaker invariance to hand-crafted augmentations and better preserves its pretrained representation geometry during downstream fine-tuning. These results suggest masked generative pretraining as a practical alternative for training pixel diffusion models.

## 17. Non-parametric diffusion models for proteins

- Authors: Wujie Wang, Junhao Xiong, Liam Bai, Rian Kormos, John Ingraham, Gevorg Grigoryan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG, q-bio.BM, stat.ML
- Relevance: 3.0294177795497705
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37480v1
- PDF: https://arxiv.org/pdf/2612.37480v1
- Local PDF: pdf/2026-12-24_17_Non-parametric diffusion models for proteins.pdf

Most modern generative protein design methods rely on neural networks. Can new proteins instead be generated directly from data? Diffusion models offer a natural setting for non-parametric generation: recurring local geometry in proteins can guide denoising across scales without copying training structures. We introduce OracleDiff, a family of protein diffusion models that constructs an approximate denoiser from known structures. At each step, OracleDiff retrieves and averages fragments across unrelated proteins to assemble new structures. Without training, OracleDiff generates designable, novel, and diverse backbones competitive with trained models, while sampling a chain takes seconds on a CPU. The same framework extends without retraining to motif scaffolding, unseen topologies from sketches, and all-atom sequence and side-chain design. Explicit retrieval also yields approximate likelihoods and energies for ranking structures and sequences. Generating directly from data also provides an interpretable probe of protein space, showing where retrieval memorizes training structures and where it generalizes.

## 18. Do Neurons Stay Clean When a Language Model Becomes a Retriever?

- Authors: Benyu Zhang, Jianpeng Cheng, Qiang Zhang, Huiying Li, Yanli Liu, Jun Xiao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.027743745821244
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36120v1
- PDF: https://arxiv.org/pdf/2612.36120v1
- Local PDF: pdf/2026-12-24_18_Do Neurons Stay Clean When a Language Model Becomes a Retriever.pdf

Search and recommendation systems increasingly build retrievers from large language models, often as encoders that turn a request or item into one vector. If such a retriever could be understood by reading its neurons, one could check why an item was retrieved. \citet{cammarata2026clean} had a model explain neurons in Qwen3-32B, and 89.6\% of explanations passed a test: a tester, seeing only an explanation, generates examples that should activate the neuron and near misses that should not, and, by our reading, the explanation passes if more examples than near misses activate it strongly. We apply this test to three 30B models from one lineage: a language model and a text encoder fine-tuned from it, both open-weight, and a retriever we fine-tuned on public short-video histories, optionally steered by an instruction such as ``\texttt{Next category:~real estate marketing}''. First, by this test, neurons stay nearly as clean after retrieval training. Second, no small set of neurons shared by all users recovers the retriever's precision gains. Third, for each category the shift is low-dimensional at the retriever's output: ten sparse-autoencoder features recover 90\% of that gain, and other users' average shift recovers 93\%. In summary, most sampled neurons stay clean, but the retriever's decisions combine many of them.

## 19. HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval

- Authors: Shuning Tang, Wei Peng, Xu Liu, Tingsong Jiang, Yang Yang, Benrong Zhang, Peng Wu, Wen Yao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI, cs.IR
- Relevance: 3.024842909832822
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36907v1
- PDF: https://arxiv.org/pdf/2612.36907v1
- Local PDF: pdf/2026-12-24_19_HighwayRAG_ Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval.pdf

Multi-hop question answering (QA) requires large language models to combine evidence from multiple passages. Graph-based retrieval-augmented generation (GraphRAG) links passages through entities and retrieves evidence using graph algorithms such as Personalized PageRank (PPR). However, iterative PPR repeatedly updates passage and entity scores, increasing online retrieval cost. To identify which evidence benefits most from graph propagation, we compare coverage across retrieval methods: graph propagation provides greater gains for evidence whose retrieval depends on intermediate answers, while dense retrieval already covers most evidence for initial reasoning steps at low cost. These complementary strengths motivate dense passage seeding followed by efficient passage-to-passage propagation. We therefore propose HighwayRAG, which compiles entity-mediated PPR walks offline into weighted passage highways. Each highway aggregates multi-step walk contributions, allowing a small, fixed number of online passage-level propagation steps without updating intermediate entities. Finally, candidates from graph propagation, dense retrieval, and lexical retrieval are fused for complementary evidence coverage. Controlled experiments on MuSiQue show a 13.3-fold propagation-module speedup over original-graph PPR with nearly unchanged coverage. Across three multi-hop QA benchmarks, HighwayRAG achieves leading retrieval and answer quality while accelerating retrieval. This efficiency advantage persists on a larger corpus pooling passages from all three benchmarks, with over $550\times$ faster retrieval than LinearRAG, the fastest competing graph-based baseline.

## 20. ETHOGRAM: Clustering Tool-Use Traces by Executable Behavior

- Authors: Harsh Amin, Evren Yortucboylu, Vishaal Kapoor, Sarthak Ahuja, Mariam Dundua, Neda Kordjazi, Rebecca Steinert
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.SE, cs.AI
- Relevance: 3.019598522262675
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35583v1
- PDF: https://arxiv.org/pdf/2612.35583v1
- Local PDF: pdf/2026-12-24_20_ETHOGRAM_ Clustering Tool-Use Traces by Executable Behavior.pdf

Production LLM agents emit large volumes of tool-use traces, most of which repeat a small number of underlying procedures. We present ETHOGRAM, a system that clusters agent traces by their executed behavior, the ordered sequence of tool calls, rather than by the user request that triggered them, to distill redundant traffic into representative scenario candidates and surface traces that match no known behavior as potential drift for review. Two difficulties shape the design. Execution order carries signal, so we embed each tool call separately and align traces with Dynamic Time Warping (DTW); a controlled comparison shows order-agnostic optimal transport and retry-penalizing edit distance both do worse. And with no ground-truth labels, we validate with a label-free suite spanning three independent families (structure from the raw calls, a held-out cross-modal check on user text the clusterer never sees, and an LLM-perceptual audit), plus a matched-coverage test that separates real gains from methods that merely cluster fewer traces. On two production corpora from different agent architectures, per-call embedding with DTW raises tool-set contrast, an embedding-independent measure of how much more tool vocabulary traces share within a cluster than across clusters, by about 24% over the deployed baseline, and in production it distills recurring traffic into a few hundred candidate regression scenarios.

## 21. The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation

- Authors: Suchitra Roy, Suprio Ray
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.DB, cs.AI, cs.IR
- Relevance: 3.0072177742714996
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35915v1
- PDF: https://arxiv.org/pdf/2612.35915v1
- Local PDF: pdf/2026-12-24_21_The Art of Multi-Modal RAG Search in Vector-Relational Databases_ a Systematic Evaluation.pdf

The ever-growing volumes of unstructured data, often associated with different modalities, necessitate efficient management of such data. Traditional relational databases are not well-suited for managing and querying multi-modal unstructured data. Advances in Large Language Model (LLM) have ushered in a new paradigm that enables natural language processing tasks on unstructured text. Since LLMs are susceptible to `hallucination', Retrieval Augmented Generation (RAG) guided by vector indexes has emerged as a key enabler for LLM oriented data analysis. Consequently, several specialized vector database systems have been proposed. However, maintaining different data systems for different data tasks is fraught with challenges. A unified vector-relational database can offer the best of both worlds and hence may be preferable over custom solutions. Although vector-relational databases, based on vector extensions, have been introduced recently, their functionalities and performance vary widely. Recent innovations in LLMs technology have led to Vision-Language Models (VLMs) that can incorporate visual inputs. This has opened up new possibilities for analyzing multimedia data, besides text, through multi-modal retrieval. In this paper, we present a multi-faceted and systematic experimental evaluation of VLM supported multi-modal RAG search with two open-source vector-relational databases. For our experimental analysis, we utilize an AI-assisted personalized nutrition application that we have developed, as well as a synthetic dataset with different data volumes to evaluate the scalability. Our study reveals several interesting findings and a few issues with existing systems, and it points to some future research directions.

## 22. BioSerenity-H1: Pretraining EEG Foundation Models with Entropy-Based Deep Clustering

- Authors: Antoine Honoré, Mohamed Rahmouni, Samuel Graepler, Ruggero G. Bettinardi, Ulysse Gimenez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.9955082044093997
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.37439v1
- PDF: https://arxiv.org/pdf/2612.37439v1
- Local PDF: pdf/2026-12-24_22_BioSerenity-H1_ Pretraining EEG Foundation Models with Entropy-Based Deep Clustering.pdf

Foundation models pretrained without labels on large EEG corpora promise representations that transfer to clinical tasks, where labeled recordings are scarce. Most of them are pretrained by masked reconstruction, which gives no explicit control over the structure of their embedding space. We introduce BioSerenity-H1, a family of EEG foundation models that adds an entropy-based clustering regularizer of the embeddings to masked reconstruction. The clustering loss treats each embedding as cluster assignment logits. It lowers the entropy of each assignment and raises the entropy of their batch mean. We pretrain four model sizes, from 7.1M to 109.2M parameters, on up to 36k hours of clinical and sleep EEG. The clustering loss is compared with an effective-rank regularizer and with reconstruction alone. Both regularizers raise the effective rank for a few percent of the compute cost. The clustering loss reorganizes the embedding space into many small, tight groups. It keeps more of the spectral content of the patches than the effective-rank regularizer. Probing on 13 downstream tasks shows that a regularized backbone is the best at every size. The gain of the clustering loss over reconstruction alone grows with model size, up to +0.024 AUPRC for our largest model. On 20 tasks of the NeuralBench benchmark, with its leaderboard protocol, our largest model has the best average rank of 19 models (4.8, against 5.5 for LaBraM). On the 7 clinical tasks, it is second to BioSerenity-E1. It ranks first on sleep staging.

## 23. Image Keys and Values are Asymmetric in MLLM Text-to-Image Attention

- Authors: Yiyang Liu, Qifan Wang, Dongfang Liu, James Chenhao Liang, Tianyang Wang, Ying Nian Wu, Heng Fan, Cheng Han
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.9782495328502994
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36056v1
- PDF: https://arxiv.org/pdf/2612.36056v1
- Local PDF: pdf/2026-12-24_23_Image Keys and Values are Asymmetric in MLLM Text-to-Image Attention.pdf

Multimodal Large Language Models (MLLMs) integrate visual information via text-to-image (T2I) attention in the decoder. While recent studies identify various T2I attention phenomena, the underlying signals driving this attention remain underexplored. We investigate this through a structural analysis of image Key and Value representations, decomposing each into a visual prior and an instance-aware residual. This uncovers two Key-Value asymmetries: image Keys are generally prior-dominated while Values are residual-dominated; across layers, the residual grows in Values but fades in deep-layer Keys. A cross-distribution analysis further shows the Key prior is input-agnostic, retaining high similarity under extreme distributional shifts. This reveals a routing-content gap: deep layers carry rich instance-aware content in Values, yet route attention through Keys dominated by an input-agnostic prior. Notably, within the same model family, the larger model exhibits a greater instance-aware component in its image Keys, providing complementary support for residual amplification. We therefore propose Image Key Steering, a training-free approach that amplifies the instance-aware component of deep-layer image Keys. Across four MLLMs and ten benchmarks, Image Key Steering consistently improves base-model performance, with the largest gains on tasks requiring precise visual grounding.

## 24. OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design

- Authors: Pedram Hosseini, Alexander J. Kral, Poorya Hosseini
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI, cs.LG, q-bio.QM
- Relevance: 2.973355422470058
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36282v1
- PDF: https://arxiv.org/pdf/2612.36282v1
- Local PDF: pdf/2026-12-24_24_OligoBench_ Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design.pdf

Machine learning approaches to oligonucleotide design typically predict activity from predefined molecular representations, leaving much of the biological context of the RNA target outside the representation-learning problem. We introduce OligoBench, a framework for benchmarking whether general-purpose foundation models can autonomously discover biologically informative features for oligonucleotide design. Rather than predicting activity directly, models receive an oligonucleotide and its complete target transcript, without the binding site or activity label, and return executable feature functions evaluated through fixed downstream predictors. Across four activity datasets spanning antisense oligonucleotides (ASOs) and siRNAs, foundation models from multiple model families consistently improve over oligonucleotide-only baselines. The models recover relevant target context, construct distinct representations, and produce clear differences in predictive gains across model families and datasets. OligoBench provides a reusable benchmarking framework for comparing biological feature-discovery capabilities across foundation models and for extending evaluation to new model generations, RNA-targeting modalities, datasets, and prediction endpoints. Fully reproducible code for running the experiments, and for evaluating any new model in the same harness, is available at https://github.com/CollageBio/OligoBench.

## 25. Evolution Strategies in Place of Diffusion Generate Tabular Data in CPU Seconds

- Authors: Nguyen Viet Tuan Kiet, Tran Cong Dao, Huynh Thi Thanh Binh
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.NE, cs.AI
- Relevance: 2.9474842006011865
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35702v1
- PDF: https://arxiv.org/pdf/2612.35702v1
- Local PDF: pdf/2026-12-24_25_Evolution Strategies in Place of Diffusion Generate Tabular Data in CPU Seconds.pdf

Diffusion models now generate tables of impressive quality, but they train a neural network on every noise level for hours and denoise each row over many steps. Since this process is known to be an evolutionary algorithm, we ask the converse question: can an evolution strategy stand in for reverse diffusion as a generator of data? The obstacle is that evolution needs a fitness function, while data offers only samples. We show that a reverse step is selection by a density ratio, and that on the noise ladder of masked diffusion it becomes a tournament among siblings that differ in one column, whose error does not depend on the width of the table. The same fitness identifies a real row among kin built from similar rows, so it is learned once from the training table, before any population exists. The resulting method, BREED, grows every row gene by gene with boosted-tree critics as fitness and trains no generator. On seven standard benchmark tables with their official evaluation, BREED has lower column-shape and pair-trend error than six published generators on every table and a detection score of 1.0000, after fitting for 4 to 36 seconds on a single Apple M4 CPU.

## 26. Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs

- Authors: Mingxuan Liu, Pengfei Cao, Zhuoran Jin, Kang Liu, Jun Zhao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9383175030478723
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36849v1
- PDF: https://arxiv.org/pdf/2612.36849v1
- Local PDF: pdf/2026-12-24_26_Know-Surgery_ An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs.pdf

Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individual operations, requiring repeated adaptation across tasks, models, and datasets. We present Know-Surgery, an agent-ready workbench that unifies knowledge injection, editing, and unlearning, supporting factual, event, procedural, and rule knowledge in structured, free-text, and multimodal forms. Through modular interfaces, pre-execution compatibility checks, a GUI, and 19 reusable Agent Skills, researchers and coding agents can conduct auditable experiments and reuse or extend experimental components. Evaluations on WikiDYK, zsRE, and MLLMU-Bench reveal trade-offs between update efficacy and capability retention, while a six-task coding-agent study shows that Skills increase full task completion from 3/6 to 6/6 with 22.6% fewer tokens. Know-Surgery facilitates cross-task knowledge updates and provides an extensible foundation for reproducible research on model knowledge updates.

## 27. Study Provenance and Evaluation Sensitivity in Single‐Cell Foundation Model Benchmarks

- Authors: Hao Chi, Shaoqiu Chen, Hua Yang, Youping Deng
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-20
- DOI: https://doi.org/10.1002/advs.79375
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Scientific Computing and Data Management
- Relevance: 2.9332727065208752
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79375
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79375
- Local PDF: Not downloaded

Single-cell foundation models are pretrained on public atlases and evaluated on the same resources, yet benchmarks rarely establish whether test data were training data or how evaluation choices shape comparisons. A record-matching procedure, validated against the documented training inventories of Universal Cell Embedding (UCE), scCello and Geneformer, recognizes 73%-100% of listed studies from publication records when inventory entries carry or resolve to study metadata and calls no study released after an inventory, but cannot identify which cells a model saw. On identical cells of blood, skin and lung cohorts (108 donors, 125 000 cells), Geneformer and scGPT, used without fine-tuning, do not exceed a well-configured expression baseline in macro recall, whereas the position of UCE depends on the baseline, classifier and metric. Thirty-two configurations of the expression baseline span 8-18 percentage points, as much as the encoders differ. scGPT reads 34%-41% of each cell's counts, and its deficit largely disappears against a baseline masked to the same genes; Geneformer reads 92%-97% and its deficit persists. Swapping among five lung references reverses some encoder-vs.-expression differences, and the held-out unit and metric change the meaning and even the sign of split effects. A benchmark result is therefore a statement about its configuration.

## 28. From Adaptive Filtering to Diffusion Models on Natural Image Manifolds: A Primer

- Authors: Peyman Milanfar, Mauricio Delbracio
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.LG
- Relevance: 2.9271885705943026
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35771v1
- PDF: https://arxiv.org/pdf/2612.35771v1
- Local PDF: pdf/2026-12-24_28_From Adaptive Filtering to Diffusion Models on Natural Image Manifolds_ A Primer.pdf

We show that modern diffusion and flow-matching models can be understood as multi-scale generalizations of classical data-adaptive pseudo-linear filters operating on curved image manifolds. Applying an optimal denoiser in one shot blurs fine details, and naively cascading denoisers either collapses the spectrum or distorts coarse and fine scales; embedding the clean-signal predictor inside a discretized reverse-ODE step avoids both failures by blending an identity term with the denoiser across a shrinking noise aperture. For bias-free Diffusion Transformers (DiTs), including conditional classifier-free guidance (CFG), this locally linear operator is exact across all noise scales via the scale-invariant network Jacobian. Meanwhile, by Tweedie's covariance identity, the Bayes-optimal (MMSE) denoiser Jacobian is proportional to the symmetric positive semi-definite local posterior covariance. Tracking its eigen-structure reveals how denoising becomes generation through two coupled spectral tasks: Basis Locking, where eigenvectors lock onto global training-corpus principal axes at high noise and rotate onto an image's local tangent space while nulling normal directions; and Eigenvalue Telescoping, where consecutive ODE steps lift single-step variance shrinkage into the exact standard-deviation scaling needed to synthesize sharp images from white noise. This spectral view offers a compact and intuitive perspective on feature caching, classifier-free guidance, high-order ODE solvers, looped diffusion transformers, prediction correctors, and one-step generators, supported by experiments on exact-ground-truth Gaussian and manifold benchmarks as well as ImageNet-256 SiT-B/2 and SiT-XL/2.

## 29. MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI

- Authors: Jialan Zheng, Zihan Li, Xun Yuan, Mingxuan Liu, Ziang Wang, Kasidit Annmahapong, Hongjia Yang, Yifei Chen, Rui Li, Yi Liao, Haibo Qu, Ziyu Li, Qiyuan Tian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: physics.med-ph, cs.LG
- Relevance: 2.9027688836298715
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36086v1
- PDF: https://arxiv.org/pdf/2612.36086v1
- Local PDF: pdf/2026-12-24_29_MicroAgent_ Agentic Learning for Microstructure Quantification from Diffusion MRI.pdf

Self-supervised learning can improve microstructure quantification from sparsely sampled diffusion MRI (dMRI), but its performance depends on data-specific choices of input representation, network architecture, and training strategy. We present MicroAgent, a physics-informed agentic framework that learns to design self-supervised quantification algorithms conditioned on data characteristics and the target diffusion model. Using in-context reinforcement learning (ICRL), MicroAgent iteratively refines candidate configurations from multidimensional reward feedback and consolidates search experience into transferable skills that guide configuration for unseen data. Across four heterogeneous, highly accelerated acquisition settings, MicroAgent achieved lower diffusion tensor imaging (DTI) metric errors than conventional fitting and self-supervised methods. On the highly accelerated CHCP dataset, it also reduced errors for all evaluated neurite orientation dispersion and density imaging (NODDI) parameters. A qualitative tumor-data experiment showed improved recovery of peritumoral white-matter trajectories from fivefold accelerated data. ICRL achieved the highest search efficiency on a representative configuration-search task. On the multi-resolution phantom, the learned skills reduced DTI metric errors by more than 70% relative to the skill-free agent and generated configurations that adapted to spatial resolution. MicroAgent provides an automated approach to configuring self-supervised microstructure quantification across heterogeneous dMRI datasets.

## 30. Perturbed Visual Keys and Values as a Contrastive Reference for Multi-Image Reasoning

- Authors: Yiyang Liu, Qifan Wang, James Chenhao Liang, Dongfang Liu, Ying Nian Wu, Heng Fan, Cheng Han
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-22
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.894118197300722
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.36105v1
- PDF: https://arxiv.org/pdf/2612.36105v1
- Local PDF: pdf/2026-12-24_30_Perturbed Visual Keys and Values as a Contrastive Reference for Multi-Image Reasoning.pdf

Multi-image reasoning requires multimodal large language models (MLLMs) to integrate visual evidence across images. However, how cross-image interaction shapes the visual representations used for generation remains unclear. We examine this interaction through visual Keys and Values, which govern how text queries attend to and aggregate visual information. We observe that cross-image interaction changes both components: disabling its induced change in either one lowers accuracy. Describing later-image Keys and Values as coefficients along directions defined by earlier images, we find that cross-image interaction makes more of these coefficients negative. Removing or reversing the negative reconstruction terms in the current representation progressively weakens support for the correct answer. This degradation serves as an effective reference branch for Key-Perturbed Contrastive Decoding (K-PCD) and Value-Perturbed Contrastive Decoding (V-PCD), two training-free methods that contrast original predictions against internally perturbed visual branches at inference time. Across seven models from three families and four multi-image benchmarks, K-PCD and V-PCD achieve the two highest average accuracies and outperform state-of-the-art baselines in cross-model average accuracy on three of four benchmarks. Code is available at https://github.com/comeandcode/Perturbed-KV-Contrastive-Decoding-MultiImage-MLLM.
