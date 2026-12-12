# Paper Daily Reading - 2026-12-12

## 1. Dissection of context-dependent RNA colocalization landscapes from subcellular spatial transcriptomics data

- Authors: Xu Chen, Runze Li, Yuanyuan Zeng, Xuerui Yang
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-11
- DOI: https://doi.org/10.1038/s41592-026-03366-6
- Categories: Single-cell and spatial transcriptomics, RNA Research and Splicing, Biotin and Related Studies
- Relevance: 3.1873864590887657
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03366-6
- PDF: https://www.nature.com/articles/s41592-026-03366-6.pdf
- Local PDF: pdf/2026-12-12_01_Dissection of context-dependent RNA colocalization landscapes from subcellular spatial transcriptomics data.pdf

The spatial organization of RNA molecules is critical for fundamental processes such as translation, decay and modification. Here, leveraging high-resolution spatial transcriptomics, we developed the subcellular colocalized RNA interaction network (SCRIN) analysis, a computational framework that uses hypergeometric testing to quantify local enrichment of different RNA species. SCRIN robustly reconstructs cell- and tissue-specific RNA colocalization networks with high precision. These context-dependent networks are closely linked to gene functions and biological processes traditionally studied at the protein level. We demonstrate that RNA colocalization patterns dynamically reorganize during embryonic development and adaptively rewire upon physiological perturbations. Together, our results establish spatiotemporally coordinated RNA interactions as an influential, tightly regulated, yet underexplored layer of post-transcriptional control, a substantial extension beyond the well-studied protein interaction networks. SCRIN thus provides both a generalizable analytical framework and a comprehensive resource for driving new functional and mechanistic insights into subcellular transcriptome organization in physiological and disease contexts.

## 2. Pretraining context length yields task- and architecture-dependent effects in genomic foundation models

- Authors: Li Liu, Xiangxiang Zeng, Yeyun Gong, Chen Lin
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-11
- DOI: https://doi.org/10.1101/gr.281731.125
- Categories: Machine Learning in Bioinformatics, Genomics and Phylogenetic Studies, Genomics and Chromatin Dynamics
- Relevance: 2.814703261002986
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.281731.125
- PDF: Unavailable
- Local PDF: Not downloaded

Genomic foundation models (GFMs) aim to learn generalizable representations from vast genomic sequences, enabling effective transfer across diverse downstream tasks. A key challenge for GFMs, analogous to natural language processing (NLP), is handling long-range dependencies, often addressed by extending the pretraining context length. However, the relationship between pretraining context length and downstream performance in genomics remains underexplored. This is a challenging issue because of two main factors: the biological intricacy of genomic tasks and the differing abilities of model architectures to capture long-range dependencies. In this work, we present a comprehensive empirical study to investigate the effect of context length across various genomic tasks and different architectures. Our results reveal several insightful findings into how context length interacts with model architectures and task properties. These findings enhance understanding of long-context modeling in genomics and provide critical guidance for the innovation of GFMs.

## 3. PhysDock: a physics-guided all-atom diffusion model for protein-ligand complex prediction

- Authors: Kexin Zhang, Yuanyuan Ma, Jiale Yu, Huiting Luo, J. Y. Lin, Yifan Qin, Xiangcheng Li, Qian Jiang, Fang Bai, Jiayi Dou, Jie Zheng, Jingyi Yu, Liping Sun
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-10
- DOI: https://doi.org/10.1038/s41467-026-80211-6
- Categories: Computational Drug Discovery Methods, Protein Structure and Dynamics, Protein Degradation and Inhibitors
- Relevance: 2.702051913998733
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80211-6
- PDF: Unavailable
- Local PDF: Not downloaded

Accurate prediction of protein-ligand complexes remains a central challenge in structural biology. Traditional methods are often computationally inefficient and prone to local minima, while deep learning approaches struggle to capture structural flexibility and physical plausibility. We present PhysDock, a physics-guided diffusion model that integrates (i) all-atom diffusion to model ligand flexibility and protein precision-flexibility (i.e., conformational adjustments); (ii) physical priors as diffusion conditioning, alongside two-phase physics guidance during the denoising diffusion to ensure physical plausibility. PhysDock achieves state-of-the-art performance on redocking benchmarks and outperforms leading models by 15% on more challenging cross-docking tasks. Demonstrating practical utility, PhysDock resolves cannabinoid receptor selectivity across diverse molecules, with accuracy matching experimental observations. It also distinguishes most drug candidates from weak binders in virtual screening of TrkC kinase and identifies candidates with structural insights. PhysDock offers a versatile framework for protein-ligand complex prediction, with potential to accelerate structure-based drug discovery.

## 4. Constrained diffusion as a paradigm for evolution with DiffEvol

- Authors: Daniel Lazarev, Anna Sappington, Grant Chau, Benjamin M. Neale, Ruochi Zhang, Bonnie Berger
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-11
- DOI: https://doi.org/10.1101/gr.282259.126
- Categories: Evolution and Genetic Dynamics, SARS-CoV-2 and COVID-19 Research, Genomics and Phylogenetic Studies
- Relevance: 2.648184586907449
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282259.126
- PDF: https://www.biorxiv.org/content/biorxiv/early/2026/03/11/2026.03.10.710948.full.pdf
- Local PDF: pdf/2026-12-12_04_Constrained diffusion as a paradigm for evolution with DiffEvol.pdf

A foundational question in computational biology is how to infer the forces shaping evolution from observed genomic data. Here, we view evolution as a diffusion process constrained by many biological, physical, and environmental factors that affect the viability of organisms over time. We introduce DiffEvol, a framework that models evolution as constrained diffusion over a discrete genotype space. Using only real-world genomic sequence data, DiffEvol estimates complex evolutionary constraints by inverting the diffusion dynamics to recover a constrained subspace representing the viable genotype manifold, as well as its evolution over time. Applied to SARS-CoV-2 viral sequence data from 2020-2023, DiffEvol reconstructs time-varying constraints that recapitulate known viral fitness trends, including a pronounced constraint transition that coincides with the widespread adoption of the SARS-CoV-2 vaccine. These results illustrate how the inferred constraint subspace can reveal changes in evolutionary dynamics from sequence data alone. By linking observed mutations to an evolving fitness landscape, DiffEvol provides a framework for studying evolutionary trajectories with potential applications such as forecasting of emergent pathogenic strains, reconstructing ancestral variants, and investigating the forces shaping pathogen evolution. More generally, this formulation provides a method for linking observed sequence mutations to an evolving fitness landscape. Constrained subspace diffusion offers a mathematical language for evolutionary dynamics in any system where random variation interacts with slowly-changing structural or global constraints and can be applied to more complex evolutionary phenomena such as vaccine resistance, viral escape, and protein evolution.

## 5. AI-enabled reasoning bridges the realization gap for computationally designed electrocatalysts

- Authors: Xingyu Wang, Xinyue Wang, Shijia Li, Yuanjun Chen, Ziyun Wang
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-07
- DOI: https://doi.org/10.1038/s41467-026-79906-7
- Categories: CO2 Reduction Techniques and Catalysts, Machine Learning in Materials Science, Electrocatalysts for Energy Conversion
- Relevance: 2.605564618245716
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79906-7
- PDF: https://www.nature.com/articles/s41467-026-79906-7_reference.pdf
- Local PDF: pdf/2026-12-12_05_AI-enabled reasoning bridges the realization gap for computationally designed electrocatalysts.pdf

Computational screening can now propose thousands of candidate catalysts, but converting such predictions into materials that can be made in the laboratory remains difficult, and this gap limits the experimental validation of computational catalyst design. Here we show that combining data-driven screening with rule-constrained chemical reasoning narrows this gap. We couple a graph neural network (GNN), a machine-learning model that predicts adsorption energetics directly from atomic structure, with a large language model (LLM) trained to follow physicochemical synthesis rules extracted from the electrocatalysis literature. The GNN screens 3,927 bimetallic surfaces using density functional theory-derived descriptors of carbon–carbon coupling and ethylene selectivity and prioritizes CuHf for experimental assessment; the rule-constrained model then infers a synthesis route that avoids direct co-reduction of two metals with widely different reduction potentials. The resulting CuHf catalyst reaches an ethylene Faradaic efficiency of 63% ± 2% and an energy efficiency of 21% ± 1% at 300 mA cm −2 in acidic electrolyte, competitive with previously reported acidic CO 2 reduction electrodes.

## 6. traceCB: Trans-ancestry cell-type-specific eQTLs mapping by integrating scRNA-seq and bulk data

- Authors: Wenxin Jiang, Jiashun Xiao, Mingxuan Cai
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-10
- DOI: https://doi.org/10.1038/s41467-026-79631-1
- Categories: Genetic Associations and Epidemiology, Genetic Mapping and Diversity in Plants and Animals, Genomics and Chromatin Dynamics
- Relevance: 2.544536509550224
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79631-1
- PDF: https://www.nature.com/articles/s41467-026-79631-1_reference.pdf
- Local PDF: pdf/2026-12-12_06_traceCB_ Trans-ancestry cell-type-specific eQTLs mapping by integrating scRNA-seq and bulk data.pdf

Mapping cell-type-specific expression quantitative trait loci (eQTLs) is essential for interpreting disease-associated variants, yet studies in underrepresented populations are hindered by limited statistical power. Here, we present traceCB, a statistical framework that enhances cell-type-specific eQTL mapping in target ancestries by integrating summary statistics from single-cell and bulk-tissue eQTL studies across diverse populations. By explicitly modeling trans-ancestry genetic architecture and accounting for cellular heterogeneity in bulk tissues, traceCB optimizes information borrowing from well-powered European cohorts while robustly controlling for type I error. Simulation studies demonstrate that traceCB achieves superior statistical power compared to the original cell-type-specific eQTL analyses, particularly when leveraging tissue-level data. In an application to immune cells in East Asian and African cohorts, traceCB increases the effective sample size by up to 2.9-fold and identifies approximately 40% more eGenes (genes with significant eQTL associations) than single-ancestry analyses, with a replication rate exceeding 90% in independent datasets. Furthermore, traceCB improves the colocalization of regulatory variants with signals from genome-wide association studies for blood and immune-related traits, revealing cell-type-specific mechanisms underlying complex diseases. These findings establish traceCB as a powerful and scalable tool for leveraging global genomic resources to improve regulatory variant discovery at the cellular level across diverse populations.

## 7. Single-cell multi-omic whole genome sequencing and chromatin accessibility profiling reveals genome-epigenome coevolution in colorectal cancer

- Authors: Maximilian Mossner, Chloé Colson, Qingli Guo, Ashley Wong, Frederick J.H. Whiting, Heather E. Grant, Amanda Stafford, P. Kyle, Daniella Donato‐Brown, Jamie Murphy, Andrea Sottoriva, Ann‐Marie Baker, Trevor A. Graham
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-09
- DOI: https://doi.org/10.1038/s41467-026-79469-7
- Categories: Single-cell and spatial transcriptomics, Chromatin Remodeling and Cancer, Epigenetics and DNA Methylation
- Relevance: 2.5234096459454802
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79469-7
- PDF: https://www.nature.com/articles/s41467-026-79469-7_reference.pdf
- Local PDF: pdf/2026-12-12_07_Single-cell multi-omic whole genome sequencing and chromatin accessibility profiling reveals genome-epigenome coevolutio.pdf

Epigenetic alterations co-evolve with genetic mutations to drive carcinogenesis and treatment response. Resolving genome-epigenome coevolution requires accurate multi-omic single-cell measurement. Here we develop a new technology called “double ATAC” (dATAC) for high-throughput, high-quality, concurrent whole genome sequencing and chromatin accessibility profiling of individual somatic cells. dATAC is a “one pot” method that uses two rounds of tagmentation to sequentially label open chromatin regions and then the whole genome, and produces data of the same quality as current leading single-omic methods. Using colorectal cancer as a model system, we apply dATAC to reveal convergent reorganisation of the epigenome across expanding drug-resistant clones during 5-FU chemotherapy exposure, remarkable stoichiometry of chromatin accessibility at somatic copy number alterations, and the clonal expansion of copy-number altered T cells in the stroma of metastatic disease. dATAC is a robust single-cell technology to accurately profile genome-epigenome coevolution across tissues, diseases and species.

## 8. De novo design of RNA and nucleoprotein complexes

- Authors: Andrew Favor, Riley N. Quijano, Elizaveta Chernova, Andrew Kubaney, Connor Weidle, Morgan A. Esler, Ryan McHugh, Ann Carr, Yang Hsia, David Juergens, Kenneth D. Carr, Paul T. Kim, Yuliya Politanska, Enisha Sehgal, Paul S. Kwon, Robert J. Pecoraro, Cameron J. Glasscock, Andrew J. Borst, Frank DiMaio, Barry L. Stoddard, David A. Baker
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-07
- DOI: https://doi.org/10.1038/s41592-026-03340-2
- Categories: RNA and protein synthesis mechanisms, Protein Structure and Dynamics, DNA and Nucleic Acid Chemistry
- Relevance: 2.405206529596859
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03340-2
- PDF: https://www.nature.com/articles/s41592-026-03340-2.pdf
- Local PDF: pdf/2026-12-12_08_De novo design of RNA and nucleoprotein complexes.pdf

Nucleic acids fold into sequence-dependent tertiary structures and carry out diverse biological functions, much like proteins. However, although considerable advances have been made in the de novo design of protein structure and function, the same has not yet been achieved for RNA tertiary structures of similar intricacy. Here we describe a generative diffusion framework, RoseTTAFold diffusion-polymer (RFDpoly), for generalized de novo biopolymer (RNA, DNA and protein) design and use it to create diverse and designable RNA structures. We design RNA structures with new folds and experimentally validate them using a combination of chemical footprinting (SHAPE-seq) and electron microscopy. We further use this approach to design protein-nucleic acid assemblies; the crystal structure of one such design is nearly identical to the design model. This work demonstrates that principles of structure-based de novo protein design can be extended to nucleic acids, providing a route toward the structural design of RNA architectures and protein-nucleic acid complexes.

## 9. MeCP2-dependent genome–lamina reorganization precedes long gene activation during mouse corticogenesis

- Authors: Pim M. J. Rullens, Sandra S. de Vries, Silke J. A. Lochs, Corina M. Markodimitraki, Keith M. Garner, Youri Adolfs, Nuno M. C. Martins, Micha Müller, Nikoleta Bourtouli, Hegias Mira-Bontenbal, Samy Kefalopoulou, Elisa Bugani, Ana M.M. Oliveira, Marvin E. Tanenbaum, Joost H. Gribnau, Onur Başak, Jop Kind
- Source: openalex
- Venue type: journal
- Journal: Nature Genetics
- Publication status: published
- Publication date: 2026-12-09
- DOI: https://doi.org/10.1038/s41588-026-02817-2
- Categories: Genomics and Chromatin Dynamics, Genetics and Neurodevelopmental Disorders, Nuclear Structure and Function
- Relevance: 2.2315114028002516
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41588-026-02817-2
- PDF: https://www.nature.com/articles/s41588-026-02817-2.pdf
- Local PDF: pdf/2026-12-12_09_MeCP2-dependent genome–lamina reorganization precedes long gene activation during mouse corticogenesis.pdf

During corticogenesis, gene expression is tightly coordinated by epigenetic mechanisms, yet the contribution of spatial genome organization-particularly interactions with the nuclear lamina-remains unclear. Here we combined in utero electroporation with scDam&T-seq to jointly profile genome-lamina contacts and transcriptomes in single cells of the mouse embryonic cortex. We identify widespread genome-lamina reorganization during corticogenesis that is strongly biased toward long neuronal genes (≥100 kb), which are associated with neurodevelopmental disorders including autism spectrum disorder. Detachment of these genes typically precedes transcriptional activation, indicating that lamina disengagement is an early gene-regulatory event. We identify the methyl-CpG-binding protein 2 (MeCP2)-mutated in Rett syndrome-as a mediator of this process. MeCP2 binds long neuronal genes at the nuclear lamina before their detachment. Perturbation of MeCP2 disrupts lamina repositioning of these genes, impairing both long neuronal gene activation and neurogenesis. Together, our findings reveal a mechanism linking MeCP2-dependent genome-lamina reorganization to proper spatiotemporal activation of long neuronal genes during corticogenesis.

## 10. Synergizing strength and ductility via graded interfaces in machine-learning-selected eutectic alloys

- Authors: Z. Q. Chen, X. T. Li, Shan Zhang, Hongbo Lou, S. J. Hu, Z. Li, X. D. Liu, Qiaoshi Zeng, Yue Fan, Pengfei Guan, Yong Gang Yang
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-09
- DOI: https://doi.org/10.1038/s41467-026-80769-1
- Categories: Machine Learning in Materials Science, High Entropy Alloys Studies, Intermetallics and Advanced Alloy Properties
- Relevance: 2.224596475311101
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80769-1
- PDF: https://www.nature.com/articles/s41467-026-80769-1_reference.pdf
- Local PDF: pdf/2026-12-12_10_Synergizing strength and ductility via graded interfaces in machine-learning-selected eutectic alloys.pdf

Multi-phase eutectic alloys face a strength–ductility trade-off inherent to conventional sharp interfaces. Here we overcome this by engineering graded interfaces in eutectic complex concentrated alloys (ECCAs), identified via a dual-stage generative machine learning framework. A variational autoencoder explores vast compositional spaces to propose candidates, which a neural network screens for predicted compositional segregation behavior. Applying this to a model Cr-based system yields an ECCA that, after targeted thermomechanical processing, develops architected graded interfaces enabling simultaneous strengthening and ductilization. The material achieves an exceptional room-temperature strength–ductility synergy, exceeding all reported Cr-based alloys. This dual-stage framework thus provides a composition-to-microstructure design pathway for multi-phase alloys, proving that generative exploration with segregation-aware screening can deliver compositions primed for interfacial engineering.
