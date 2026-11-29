# Paper Daily Reading - 2026-11-29

## 1. Generating proteins with computationally predicted functions and multiple states via multimodal diffusion

- Authors: Bowen Jing, Anna Sappington, Mihir Bafna, Ravi Shah, Adrina Tang, Rohith Krishna, Adam R. Klivans, Daniel Jesus Diaz, Bonnie Berger
- Source: openalex
- Venue type: journal
- Journal: Nature Machine Intelligence
- Publication status: published
- Publication date: 2026-11-27
- DOI: https://doi.org/10.1038/s42256-026-01329-2
- Categories: Protein Structure and Dynamics, Machine Learning in Bioinformatics, Computational Drug Discovery Methods
- Relevance: 2.9891450775410977
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42256-026-01329-2
- PDF: https://www.nature.com/articles/s42256-026-01329-2.pdf
- Local PDF: pdf/2026-11-29_01_Generating proteins with computationally predicted functions and multiple states via multimodal diffusion.pdf

Generating proteins with the full diversity and complexity of functions found in nature is a grand challenge in protein design. Here we present protein diffusion transformer (ProDiT), a multimodal diffusion model that unifies sequence and structure modelling paradigms to enable the generation of proteins with computationally predicted functions at scale. Trained on sequences, three-dimensional structures and annotations for 128 million proteins across the evolutionary landscape, ProDiT generates diverse, novel proteins that are computationally predicted to preserve known active- and binding-site motifs and can be conditioned on a wide range of molecular functions, spanning 463 Gene Ontology terms. We introduce a diffusion sampling protocol to design proteins with multiple functional states, and illustrate this protocol by computationally scaffolding enzymatic active sites from carbonic anhydrase and lysozyme such that they are predicted to be deactivated by a calcium effector. Our results showcase the capacity of ProDiT to satisfy design specifications inaccessible to existing generative models, thereby expanding the protein design toolkit.

## 2. A long-context generative foundation model for versatile RNA design

- Authors: Yanjie Huang, Guangye Lv, Ziheng Gao, Anyue Cheng, Wei Xie, Mengyan Chen, Zining Wang, Junxi Wang, Xinyi Ma, Yijun Huang, Yunpeng Xia, Weijin Liu, Yueyang Tang, Qingya Shi, Jiahao Wang, Lu Zhao, Yifang Cai, Jack Chen, Yi Yang, Shuangjia Zheng
- Source: openalex
- Venue type: journal
- Journal: Nature Machine Intelligence
- Publication status: published
- Publication date: 2026-11-27
- DOI: https://doi.org/10.1038/s42256-026-01321-w
- Categories: RNA and protein synthesis mechanisms, RNA regulation and disease, Genomics and Phylogenetic Studies
- Relevance: 2.7926602900447506
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42256-026-01321-w
- PDF: Unavailable
- Local PDF: Not downloaded

Programmable design of RNA sequences with defined functions remains a central challenge in biology. Despite recent advances, existing RNA generative models lack robust controllable design capabilities and are constrained by short context windows, limiting their capacity to model the complex evolutionary manifold of full-length transcripts. Here, we introduce EVA (Evolutionary Versatile Architect), a long-context generative RNA foundation model trained on over 114 million full-length RNA sequences spanning the full breadth of evolutionary diversity. By integrating a Mixture-of-Experts architecture with an 8,192-token context window, EVA learns a unified, evolution-consistent representation of RNA sequence space that captures both global transcript structure and fine-grained functional elements. EVA establishes a unified framework for a broad spectrum of RNA design tasks within a single architecture, ranging from mutational fitness prediction to context-aware sequence engineering. We demonstrate EVA's versatility through the de novo design and targeted optimization of diverse RNA classes, including tRNAs, aptamers, and CRISPR guide RNAs, as well as mRNA and circular RNA therapeutics. In systematic evaluations, EVA achieves state-of-the-art performance across seven of nine established benchmarks, improving structural modeling accuracy by up to an order of magnitude compared to existing approaches. EVA is fully open-source at: https://github.com/GENTEL-lab/EVA

## 3. Distilling Video Diffusion Model to Generate 3D Scenes in One Step

- Authors: Hanyang Wang, Fangfu Liu, Yiyang Liu, Jiawei Chi, Jiwen Lu, Jie Zhou, Yueqi Duan
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-26
- DOI: https://doi.org/10.1109/tpami.2026.3757675
- Categories: Generative Adversarial Networks and Image Synthesis, 3D Shape Modeling and Analysis, Computer Graphics and Visualization Techniques
- Relevance: 2.607593809049336
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3757675
- PDF: Unavailable
- Local PDF: Not downloaded

Recovering 3D scenes from sparse views is a challenging task due to its inherent ill-posed problem. Recent video generative models provide a powerful prior by synthesizing 3D-consistent videos from sparse views, but remain slow and lack explicit 3D constraints, causing inefficiency and geometryinconsistent artifacts. In this paper, we propose VideoScene to distill the video diffusion model to generate 3D scenes in one step, aiming to build an efficient and effective tool to bridge the gap from video to 3D. Based on rendered videos from coarse reconstruction, we design a 3D-aware leap flow distillation with random-noise injection to leap over time-consuming redundant information and train a dynamic denoising policy network to adaptively determine the optimal leap timestep during inference. However, VideoScene still struggles to maintain spatial consistency as 3D reconstruction requires strict geometric correspondence across views, yet the highly unstructured random noise disrupts the formation of such correspondences during diffusion. To address this, we propose VideoScene++, which aims to formulate cross-view point-wise matching as an intrinsic consistency during the entire noising and denoising diffusion process. Specifically, we introduce a Noise-from-Motion (NfM) mechanism that derives data-adaptive structured noise from multi-view images based on geometric correspondences, regularizing the noise sampling within a coherent 3D space. We further present NfM-Diffusion, which predicts such geometry-aware noise during denoising to maintain consistency along the diffusion trajectory. Experiments demonstrate that our VideoScene achieves fast and high-quality 3D scene generation, while VideoScene++ further improves 3D geometric consistency, highlighting its potential as an efficient tool for future video-to-3D applications.

## 4. Whole-plant visualization of endogenous RNA with an RNA-sensing fluorescence reporter toward single-molecule imaging

- Authors: Jiuyuan Bai, Jiayu Zhang, Hongpei Ren, Shan Pan, Yiran Tao, Miaomiao Lei, Mengyue Dong, Sha Liu, Jia Yi, Fang Chen, Yucheng Shen, Yazhou Chen, Jiang Li, Chunhai Fan, Yun Fu Zhao
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-11-27
- DOI: https://doi.org/10.1126/sciadv.aeh1555
- Categories: Advanced Fluorescence Microscopy Techniques, Plant Molecular Biology Research, RNA Research and Splicing
- Relevance: 2.2772792698610167
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aeh1555
- PDF: Unavailable
- Local PDF: Not downloaded

Spatiotemporal mapping of endogenous RNA expression and trafficking in living plants remains challenging. Here, we introduce the plant endogenous RNA reporting system (PERS), an RNA-sensing fluorescent platform for in vivo visualization of unmodified native transcripts. PERS integrates an engineered target-binding allosteric RNA switch that sterically shields a miniature degron on a modular green fluorescent protein reporter, coupled with a SunTag-based signal amplification module. This design enables noninvasive, single molecule–sensitive imaging of plant endogenous RNAs with substantially improved signal-to-background performance, without detectable perturbation to plant growth or tested target-gene expression. Using PERS, we resolved subcellular localization and trafficking of individual RNAs and quantitatively tracked gene expression dynamics from single cells to whole plants across multiple contexts, including constitutive housekeeping genes, tissue-specific expression patterns, circadian rhythm oscillations, and acute stress-responsive programs. By enabling programmable, high-specificity detection of endogenous RNAs across scales, PERS provides a platform to map RNA localization and trafficking in vivo, opening avenues to dissect and engineer systemic signaling networks in plant biology.

## 5. Developmentally Informed Cell‐State Heterogeneity Reveals Targetable Cell‐State Plasticity in Multiple Myeloma

- Authors: Haoguang Chen, Shunnan Yao, Chunting Zhu, Fei Cheng, Zhenfeng Dai, Liqin Cao, Enfan Zhang, Jinna Zhang, Yifan Hou, Qiqi Shen, Xing Guo, Wen Cao, Jianwei Qu, Xi Huang, Qingxiao Chen, Huiyao Gu, Yunlu Jia, Jingsong He, Shanshan Pei, Zhen Cai
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-11-22
- DOI: https://doi.org/10.1002/advs.78396
- Categories: Multiple Myeloma Research and Treatments, Acute Myeloid Leukemia Research, Chronic Lymphocytic Leukemia Research
- Relevance: 2.1877751626796993
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.78396
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.78396
- Local PDF: Not downloaded

Understanding the ontogeny of cancer in reference to parallel normal developmental processes has offered crucial insights into the biology and therapeutic discovery of many malignancies. However, this framework is significantly lacking for multiple myeloma (MM). Here, we constructed a malignant plasma cell (mPC) cell-state model for MM informed by normal plasma cell (nPC) development and demonstrated its clinical relevance. Applying this model, we identified developmentally primitive mPC cell states marked by LILRB4 expression, characterized by incomplete immunoglobulin production and enriched for stemness and therapeutic resistance. Single-cell colony assays revealed the unique capacity of LILRB4+ MM cells to give rise to LILRB4- descendants. Xenograft assays confirmed the heightened disease-initiating capacity of LILRB4+ MM cells. Integrative drug screening and molecular interrogation identified the EP300/TBX2 axis as a selective epigenetic vulnerability of the LILRB4+ cell state that can be targeted by EP300 inhibitors. Collectively, our study systematically delineates previously underappreciated developmental heterogeneity in MM, suggesting that intratumoral heterogeneity may reflect a structured developmental process rather than a purely random phenomenon. This framework further enables the discovery of cell-state-specific vulnerabilities.

## 6. A Single‐Cell Aging Phenotypic Index From Nanosensor Chemical Cytometry Associated With Therapeutic Potency

- Authors: Youngho Song, Jiyu Hyun, Jiseon An, Eun-Cheol Lee, Hyun Su Park, Changyu Tian, Seongcheol Park, Changi Baek, Seunguk Lee, Seunghyuk Jung, Hyun‐Ji Park, Suk Ho Bhang, Soo‐Yeon Cho
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-11-22
- DOI: https://doi.org/10.1002/advs.78850
- Categories: Advanced Fluorescence Microscopy Techniques, Telomeres, Telomerase, and Senescence, Single-cell and spatial transcriptomics
- Relevance: 2.1659809408708557
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.78850
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.78850
- Local PDF: Not downloaded

Cell expansion and manufacturing processes inevitably induce cellular aging across multiple biological facets that compromise therapeutic potency. However, existing monitoring methods are destructive and reduce readouts to a population-averaged value, obscuring the multiple biological facets of aging that differentially affect potency. Moreover, conventional molecular aging markers yield readouts on disparate scales, hindering their integration into a unified and interpretable quantitative metric. Here, an Aging Phenotypic Index (API) is introduced, a label-free, single-coordinate aging metric derived from machine learning integration of nanosensor chemical cytometry (NCC)-based single-cell phenotypes. NCC uses near-infrared (nIR) fluorescent single-walled carbon nanotube sensors to enable label-free quantification of cell size, eccentricity, effective refractive index, and H2O2 efflux from the same individual cell, using cell-induced lensing to extract morphological and molecular features simultaneously. Machine learning integrates these multiplex phenotypes into a continuous API that quantitatively represents a passage-associated phenotypic aging state, and the API, together with molecular aging markers, defines a quantitative aging axis. Across human adipose-derived stromal cells, higher API values are associated with reduced population-level angiogenic and secretory potency. This nanosensor-enabled framework provides non-destructive, population-level potency-linked aging assessment, offering a scalable strategy for quality control and standardization in cell therapy manufacturing.
