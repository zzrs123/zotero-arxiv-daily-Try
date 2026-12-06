# Paper Daily Reading - 2026-12-06

## 1. Identifying cross-species communication with XenoComm

- Authors: Benjamin L. Walker, Linh M. Vuong, Jessica Shiu, Patrick Boada, Hira Rizwi, Ashley N. Elsensohn, Anand K. Ganesan, Qing Hua Nie
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-04
- DOI: https://doi.org/10.1186/s13059-026-04381-8
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Bioinformatics and Genomic Networks
- Relevance: 3.1197579743327966
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04381-8
- PDF: Unavailable
- Local PDF: Not downloaded

Patient-derived xenografts (PDX) recapitulate human tumor biology within controlled mouse microenvironments, providing a powerful setting for studying tumor-stroma interactions. We present XenoComm, a method for inferring cross-species ligand-receptor-mediated signaling from PDX scRNA-seq data. XenoComm employs a probabilistic model learned via variational inference to capture dataset-specific relationships between receptor activation and downstream genes, enabling detection of cross-species signaling relative to a same-species baseline. Applied to newly generated melanoma PDX scRNA-seq data, XenoComm identified tumor-stroma signals centering on angiogenic and tumor-promoting mechanisms. Identified signaling is validated using Visium HD data from melanoma biopsies, and specificity is confirmed through computational benchmarking.

## 2. Understanding Multilingualism in Mixture-of-Experts Large Language Models

- Authors: Yuxin Chen, Zhengzhou Cai, Xiangtian Ji, Weixiang Zhao, An Zhang, Xiang Wang, Tat‐Seng Chua
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-03
- DOI: https://doi.org/10.1109/tpami.2026.3760001
- Categories: Natural Language Processing Techniques, Topic Modeling, Domain Adaptation and Few-Shot Learning
- Relevance: 2.984250014404735
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3760001
- PDF: Unavailable
- Local PDF: Not downloaded

Mixture-of-Experts (MoE) architectures have shown strong multilingual capabilities, yet the internal mechanisms underlying performance gains and cross-language differences remain insufficiently understood. In this work, we conduct a systematic analysis of MoE models, examining routing behavior and expert specialization across languages and network depth. Our analysis reveals that multilingual processing in MoE models is highly structured: routing aligns with linguistic families, expert utilization follows a clear layerwise pattern, and high-resource languages rely on shared experts while low-resource languages depend more on language-exclusive experts despite weaker performance. Layerwise interventions further show that earlylayer and late-layer experts support language-specific processing, whereas middle-layer experts serve as language-agnostic capacity hubs. Building on these insights, we propose a routing-guided steering method that adaptively guides routing behavior in middle layers toward shared experts associated with dominant languages at inference time, leading to consistent multilingual performance improvements across different benchmarks, particularly for linguistically related language pairs.

## 3. Multimodal large language models converge towards the human-like geometry of abstract emotion

- Authors: Changde Du, Yizhuo Lu, Z. Huang, Yifan Sun, Zisen Zhou, Shaozheng Qin, Huiguang He
- Source: openalex
- Venue type: journal
- Journal: Nature Machine Intelligence
- Publication status: published
- Publication date: 2026-12-04
- DOI: https://doi.org/10.1038/s42256-026-01338-1
- Categories: Emotion and Mood Recognition, Multimodal Machine Learning Applications, Psychiatry, Mental Health, Neuroscience
- Relevance: 2.9741485660430227
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42256-026-01338-1
- PDF: Unavailable
- Local PDF: Not downloaded

Understanding whether artificial intelligence (AI) systems represent abstract concepts in a human-like manner is pivotal for developing trustworthy AI. While recent work has aligned model representations with human concrete visual object concepts, it remains unclear whether such alignment extends to the subjective and context-dependent domain of emotion. Here, we investigate the emergent affective geometry in large language models (LLMs) and multimodal LLMs (MLLMs) through a large-scale, unsupervised ``machine-behavioral'' paradigm. By deriving 30-dimensional embeddings from over 12 million triplet odd-one-out judgments on 2,180 emotionally evocative videos, we reveal a sophisticated ``hybrid'' geometry. This structure synthesizes categorical clusters with continuous dimensions, showing strong selective correlations with human ratings across 34 emotion categories and 14 affective dimensions, effectively reconciling the long-standing category-versus-dimension debate in affective science. To demonstrate the operational utility of these representations, we introduce a generative editing framework, showing that manipulating specific affective components actively steers generated video content in a predictable, human-interpretable manner. Crucially, at the neural level, the MLLM-derived affective space predicts human fMRI activity in high-level social-emotional regions (e.g., temporoparietal junction) with accuracy matching or exceeding traditional human self-report ratings. These findings demonstrate that MLLMs converge on a biologically plausible, brain-aligned representational scheme for abstract emotion, distinguishing them from models of pure visual perception and establishing a framework for artificial social intelligence.

## 4. MRI Radiomics–Deep Learning Associates Post‐Resection Survival with a Proliferative, Immune‐Attenuated Phenotype in Non‐Small Cell Lung Cancer Brain Metastases

- Authors: Hongliang Mao, Fengchun Mu, Xinyu Wang, Chen Yang, Lin Cheng, Wenxi Huang, Jinghai Wan, Shuang Zhang, Ming Shan, Ming Yang
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-03
- DOI: https://doi.org/10.1002/advs.79063
- Categories: Radiomics and Machine Learning in Medical Imaging, Brain Metastases and Treatment, Cancer Immunotherapy and Biomarkers
- Relevance: 2.3644238173115713
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79063
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79063
- Local PDF: Not downloaded

Postoperative survival after resection of non-small cell lung cancer brain metastases (NSCLC-BM) remains heterogeneous, while existing clinical scores incompletely capture imaging heterogeneity and its biological basis. We developed a multicenter MRI radiomics-deep learning (RadDL) model using 196 patients with 426 lesions, divided into training and internal validation cohorts and a relatively small external test cohort (n = 54). Lesion-level predictions were volume-weighted to generate patient-level risk scores. The resulting RadDL-based risk stratification system (RadDL-RS) achieved C-indexes of 0.94, 0.81, and 0.74 across the three cohorts and consistently separated overall survival (OS). RadDL-RS remained independently prognostic after adjustment for clinicopathological factors, and its integration into a clinical nomogram improved postoperative risk estimation. Transcriptomic and proteomic analyses linked the high-risk phenotype to enhanced cell-cycle and G2M activity and attenuated interferon (IFN), cytotoxic, chemokine, and antigen-presentation programs. Co-expression analysis identified RadDL-associated immune-related modules. Multiplex immunofluorescence (mIF) confirmed increased tumor proliferation, reduced CD8+ T-cell density, and greater tumor-T-cell separation in high-risk tumors, while spatial transcriptomics (n = 3) provided exploratory tissue-level context. These findings establish RadDL-RS as a biologically interpretable marker of early postoperative vulnerability and generate mechanism-informed therapeutic hypotheses targeting the proliferative and immune components of the high-risk state.

## 5. Axonal biomechanics regulates interstitial fluid and solute transport in brain white matter

- Authors: Yuan Tian, Nicolò Pecco, Wenbo Zhan, Valentina Pieri, Stefano Galvan, Riccardo Secoli, Marco Riva, Lorenzo Bello, Andrea Falini, Ferdinando Rodriguez y Baena, Antonella Castellano, Daniele Dini
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-05
- DOI: https://doi.org/10.1038/s41467-026-78737-w
- Categories: Advanced Neuroimaging Techniques and Applications, Cerebrospinal fluid and hydrocephalus, Barrier Structure and Function Studies
- Relevance: 2.2113865466360325
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-78737-w
- PDF: Unavailable
- Local PDF: Not downloaded

Impaired interstitial fluid transport is increasingly implicated in neurodegenerative disease and therapeutic failure, yet its mechanistic basis remains poorly understood. Here, we present a multiscale framework that enables in vivo prediction of interstitial transport in ovine brain white matter by integrating high-resolution cytoarchitectural imaging, fluid-neuron interaction modelling, brain biomechanics, and MRI-based validation in a gyrencephalic large-animal model. We demonstrate that axonal deformability and microstructural alignment regulate convective transport pathways in white matter, and that carefully considering these factors enables accurate prediction of the spatial and temporal distribution of infused MRI tracers in ovine brains in vivo. This study establishes a mechanistic link between axonal mechanics and interstitial solute movement, highlighting how neuronal-scale mechanics shape transport in white matter and providing biomechanical insights into the ongoing debate over convection- versus diffusion-dominated transport in the brain. The framework also provides a quantitative foundation for optimising convection-enhanced drug delivery in white matter and establishes a mechanistic basis for future investigations into how tissue mechanics and microstructure may contribute to impaired interstitial transport in neurological disorders.

## 6. SRGN Regulates Microglial Autophagy and Proinflammatory Activation Through CD44‐Mediated Pathways to Drive the Progression of Neuropathic Pain

- Authors: Xin Chen, Xiaomin Ren, Xinxin Yang, Wenjie Shen, Yi Li, Y L Yang, Danyang Li, Shouwei Yue, Sen Yin
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-03
- DOI: https://doi.org/10.1002/advs.79115
- Categories: Pain Mechanisms and Treatments, Neuroinflammation and Neurodegeneration Mechanisms, Proteoglycans and glycosaminoglycans research
- Relevance: 2.1782348661449555
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79115
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79115
- Local PDF: Not downloaded

Neuropathic pain (NP) is a highly prevalent chronic pain syndrome worldwide, with no currently available treatment capable of reversing disease progression. A core barrier to therapeutic development is the incomplete elucidation of cell-type-specific molecular mechanisms that mediate the sustained progression of central sensitization. We integrated single-cell RNA sequencing (scRNA-seq) and spatial transcriptomics (ST) to map the cellular heterogeneity and spatial architecture of the mouse spinal cord in a chronic constriction injury (CCI)-induced NP model. We demonstrate that serglycin (SRGN), a secreted proteoglycan, is significantly upregulated in microglia of the spinal dorsal horn (SDH) and correlates with the persistent progression of NP. Functionally, SRGN directly binds to the microglial membrane receptor CD44 to activate the AKT/mTOR signaling pathway. This activation inhibits autophagy initiation and autophagosome formation, thereby blocking autophagic flux, driving proinflammatory activation of microglia, and triggering a cascade of neuroinflammatory responses. Mechanistically, the inflammatory microenvironment induces O-linked β-N-acetylglucosamine glycosylation (O-GlcNAcylation) of CD44 at Ser47, Ser218, and Ser717 residues, which markedly enhances the SRGN-CD44 interaction and amplifies downstream pathogenic effects. Targeted intervention of the SRGN-CD44 axis and site-specific O-GlcNAcylation of CD44 restores autophagic homeostasis in microglia, alleviates neuroinflammation, and significantly attenuates hyperalgesia in mice. Our study identifies the SRGN-CD44 axis as a key pathogenic module in NP and uncovers its regulatory mechanism via post-translational modification, thus providing a novel potential target for the precision treatment of NP.

## 7. A spectra-based framework for fingerprinting grain boundaries

- Authors: Jacob P. Tavenner, Garritt J. Tucker
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-12-04
- DOI: https://doi.org/10.1126/sciadv.aeh5862
- Categories: Microstructure and mechanical properties, Machine Learning in Materials Science, Fusion materials and technologies
- Relevance: 2.172062308382648
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aeh5862
- PDF: Unavailable
- Local PDF: Not downloaded

Despite the importance of grain boundary (GB) structure in governing deformation, diffusion, and damage in crystalline materials, existing classification schemes relying on discrete crystallographic descriptors fall short of describing the atomic-scale heterogeneities of GBs. Here, we introduce a spectra-based framework for fingerprinting the GB structure using continuous statistical distributions of local atomic environment descriptors. This approach enables a quantitative comparison between varied equilibrium and nonequilibrium GBs within a unified representation. Using this distribution-based distance metric approach, we show that GBs occupy continuous regions of descriptor space rather than discrete structural states. This demonstrates that general GB structures are distinct from idealized coincidence-site lattice configurations, and nonequilibrium GB evolution occurs through the redistribution of atomic-environment populations rather than discrete transitions between configurations. This framework for fingerprinting the GB structure establishes the groundwork for developing more robust linkages between the interfacial atomic structure and defect-mediated mechanisms under deformation, irradiation, and other nonequilibrium conditions.
