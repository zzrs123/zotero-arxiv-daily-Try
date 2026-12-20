# Paper Daily Reading - 2026-12-20

## 1. Machine learning-guided spatial omics for tissue-scale discovery of cell-type-specific architectures

- Authors: Yumin Lian, Diane-Yayra A Adjavon, Takashi Kawase, Jun Kim, Greg M. Fleishman, Stephan Preibisch, Jan Funke, Zhe J. Liu
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1038/s41467-026-81144-w
- Categories: Single-cell and spatial transcriptomics, Cell Image Analysis Techniques, Advanced Fluorescence Microscopy Techniques
- Relevance: 3.7356655091018616
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-81144-w
- PDF: Unavailable
- Local PDF: Not downloaded

Multiplexed protein imaging enables spatially resolved analysis of molecular organization in tissue, but existing platforms are limited in scalability, throughput, and integration with RNA measurements and interpretable computational analysis. Here, we present an integrated spatial omics framework that combines multiplexed protein and RNA imaging with explainable machine learning to map cell-type-specific molecular and structural architectures at tissue scale. Using this platform, we profile up to 46 proteins and 79 RNA species across ~370,000 cells in male mouse brain at diffraction-limited subcellular resolution ( ~ 260 nm). We develop a scalable, open-source pipeline for large-scale image analysis and demonstrate that nuclear protein and chromatin features alone enable accurate brain cell-type classification and mapping of spatial organization. Explainable deep learning identifies interpretable, cell-type-specific subnuclear structural features, which we independently validate through quantitative analysis. This framework enables tissue-scale cell-type classification and structural feature discovery, providing a broadly applicable platform for mechanistic studies, high-content screening, and translational applications.

## 2. Cumulative agentic skill creation through autonomous development and evolution

- Authors: Xu Huang, Junwu Chen, Yuxing Fei, Zhuohan Li, Philippe Schwaller, Ceder Gerbrand
- Source: openalex
- Venue type: journal
- Journal: Nature Machine Intelligence
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s42256-026-01350-5
- Categories: Machine Learning in Materials Science, Artificial Intelligence Applications, AI-based Problem Solving and Planning
- Relevance: 2.75920161332488
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42256-026-01350-5
- PDF: https://www.nature.com/articles/s42256-026-01350-5.pdf
- Local PDF: pdf/2026-12-20_02_Cumulative agentic skill creation through autonomous development and evolution.pdf

Modern scientific research demands fluency across a rapidly expanding ecosystem of specialized tools, from databases, simulation software and machine learning models to autonomous experimental platforms. Large language model (LLM) agents offer a promising route to such fluency, yet under the prevailing ‘LLM + tool use’ paradigm they rely on predefined tools or early-stage tool generation, limiting their adaptability and scalability to complex scientific tasks. Here we introduce CASCADE, a self-evolving agentic framework representing an early instantiation of the transition from ‘LLM + tool use’ to ‘LLM + skill acquisition’. CASCADE enables agents to master complex external tools and codify knowledge through two meta-skills: continuous learning via web search, code extraction and memory utilization; self-reflection via introspection, knowledge graph exploration and others. On SciSkillBench, a benchmark of 116 materials science and chemistry research tasks, CASCADE, even without memory, achieves a 94.5% success rate with GPT-5, versus 85.3% for Codex and 82.8% for OpenClaw at the same LLM backbone. With memory enabled, skills accumulate across runs and can be reused across models for repeated or related tasks: the success rate of GPT-4.1-mini retrieving from the memory GPT-5 built increases from 72.8% to 96.6%. We demonstrate real-world applications in computational analysis, autonomous laboratory experiments and reproduction of published results. Along with human–agent collaboration, CASCADE accumulates executable skills that can be shared across agents and scientists, moving towards scalable AI-assisted scientific research.

## 3. History-aware text representations for polymer property prediction from literature-derived records

- Authors: H Huang, Haifan Zhou, Cheng Zeng, Tayirjan Taylor Isimjan, Hanyu Gao, Bangban Zhu, XJ Huang, Wen-Jun Wang, Bo-Geng Li, Pingwei Liu
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1038/s41467-026-81103-5
- Categories: Machine Learning in Materials Science, Machine Learning in Healthcare, Computational Drug Discovery Methods
- Relevance: 2.7500468067257122
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-81103-5
- PDF: Unavailable
- Local PDF: Not downloaded

Macroscopic polymer properties are shaped not only by repeat-unit chemistry but also by how polymers are synthesized, processed and formulated. Yet most polymer machine-learning pipelines rely on structure-only encoders that reduce each material to a repeat-unit representation. We introduce Holistic History-aware Text (HHT), which represents polymer composition, synthesis routes and processing conditions as natural-language descriptions. A frozen pretrained large language model embeds these descriptions, and a lightweight regression head predicts properties. HHT distinguishes samples that share monomer chemistry but differ in synthesis or processing history and accommodates complex formulations for which a canonical repeat-unit representation is unavailable. Using this representation, we curate 8,831 records from 1,277 papers covering glass transition temperature, melting temperature, Young’s modulus, ultimate tensile strength, dielectric constant and refractive index. Evaluation on these datasets shows that HHT improves predictive performance on average across the six properties, extending structure–processing–property learning to heterogeneous literature-derived records.

## 4. Self-organized neural integrators in noisy spiking networks

- Authors: Bolu Feng, Runbo Gao, Nuo Li, Harel Z. Shouval
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-17
- DOI: https://doi.org/10.1038/s41467-026-79857-z
- Categories: Neural dynamics and brain function, Memory and Neural Mechanisms, stochastic dynamics and bifurcation
- Relevance: 2.6554908102953245
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79857-z
- PDF: https://www.nature.com/articles/s41467-026-79857-z_reference.pdf
- Local PDF: pdf/2026-12-20_04_Self-organized neural integrators in noisy spiking networks.pdf

Neural integrators convert brief inputs into persistent activity and underlie functions such as working memory, evidence accumulation, and gaze holding. Classical integrator models typically rely on finely tuned recurrent connectivity. Here we identify a biologically plausible route by which randomly connected noisy spiking networks can approximate integration. Mean-field theory (MFT) reveals surprisingly simple dynamics in such networks, governed by the mean recurrent weight and mean feedforward weight, and shows that linear integration critically depends on noise. We further show that such integrator networks can be learned through a local, reward-modulated two-trace plasticity rule. Comparing the model with experimental results from a delay-switching tactile decision-making task, we find that it reproduces key features of learning-related changes in cortical ramping activity. It also qualitatively captures oculomotor persistent activity and offers a biological mechanism for the drift–diffusion description of evidence accumulation.

## 5. DynaST-seq enables transcriptome-wide profiling of spatiotemporal dynamics of gene expression in tissues

- Authors: Kun Yin, Yafei Qin, Rui Cheng, Wenyao Zhang, Shanshan Zhang, Pei Liu, Manyu Li, Yiling Xu, Jiao Cao, Meijuan Zhao, Lingling Wu, Liu Shuan Yang, Jia Tao Song, Shichao Lin, Chaoyong James Yang
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1126/sciadv.aek0631
- Categories: Single-cell and spatial transcriptomics, RNA Research and Splicing, Biotin and Related Studies
- Relevance: 2.6335998298196763
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aek0631
- PDF: Unavailable
- Local PDF: Not downloaded

Tissue function is tightly regulated by the dynamic control of spatiotemporal gene expression. However, spatial transcriptomics only provides a snapshot of spatial gene expression in tissues and lacks temporal resolution. Herein, we developed DynaST-seq, a method that combines in vivo metabolic RNA labeling, in-tissue chemical nucleoside conversion, and sequencing-based spatial transcriptomics, enabling transcriptome-wide profiling of spatiotemporal gene expression dynamics in tissues. Simultaneous profiling nascent and preexisting RNA unveils unexplored spatial heterogeneity of RNA kinetics, RNA turnover, transcription factor regulation, and cell-cell interaction in tissues. In the dynamic process of acute kidney injury (AKI), DynaST-seq reveals spatiotemporal response heterogeneity in key pathological processes and identifies space- and time-dependent transcription factors that regulate AKI progression. DynaST-seq also discovers that regions with elevated RNA metabolic activity exhibit enhanced intercellular communication for tissue repair after injury. Therefore, DynaST-seq will offer transformative insights into the dynamic molecular landscape of tissues in basic and biomedical research.

## 6. Multidimensional single-cell transcriptomic profiling of uterine leiomyosarcomas reveals distinct tumor states with inferred therapeutic vulnerabilities

- Authors: Maria Moozhiyil Korah, James Paul Agolia, Biren Reddy, Renceh A. B. Flojo, Amanda Gonçalves, Lilin Wang, Rishik Bethi, Wesley Bobst, Brooke Liang, Kaylin A. Yip, Angela D Tabora, Chia‐Hsin Hsu, Rosyli F. Reveron‐Thornton, Chuner Guo, Robert F. Gruener, Andrea E. Delitto, Peter Yuxin Xie, Antonio Tomasso, Beatrice J. Sun, Sara K. Daniel, Babak Litkouhi, Oliver Dorigo, Nam Q. Bui, Minggui Pan, Everett James Moding, Anusha K. Kalbasi, Amanda Kirane, George A. Poultsides, Jeffrey Allen Norton, Aaron M. Newman, Gregory W. Charville, Kristen Nooshin Ganjoo, Deshka S. Foster, R. Stephanie Huang, Byrne Lee, Michael Thornton Longaker, Daniel Delitto
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s41467-026-80475-y
- Categories: Single-cell and spatial transcriptomics, Uterine Myomas and Treatments, Sarcoma Diagnosis and Treatment
- Relevance: 2.4987961074499805
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80475-y
- PDF: https://www.nature.com/articles/s41467-026-80475-y_reference.pdf
- Local PDF: pdf/2026-12-20_06_Multidimensional single-cell transcriptomic profiling of uterine leiomyosarcomas reveals distinct tumor states with infe.pdf

Uterine leiomyosarcoma (ULMS) is an orphan disease that frequently recurs and metastasizes, with patients undergoing multiple lines of chemotherapy due to lack of effective therapeutic targets. To address this gap, we use single-cell RNA sequencing and spatial transcriptomic analysis to comprehensively profile ULMS. We uncover multiple states of tumor cells, including tumor cells with mesenchyme-like features, ischemic tumor cells defined by a MYC program, inflammatory tumor cells with active interferon signaling, and stem cell-like hormone receptor-positive cells. The inferred spatial correlates of these tumor cell states demonstrate distinctive localization patterns. By correlating these signatures to bulk RNA sequencing data, we demonstrate the relevance of these findings to clinical outcomes. Finally, using the single-cell integration and drug response prediction algorithm (scIDUC), we propose drug predictions that may target specific tumor states. Our findings suggest avenues for further exploration of individualized and multifaceted therapeutic strategies to treat ULMS.

## 7. Toward a unified theory of vault function

- Authors: Leonard H. Rome
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1038/s41467-026-81176-2
- Categories: Caveolin-1 and cellular processes, Nuclear Structure and Function, Extracellular vesicles in disease
- Relevance: 2.4347160330953477
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-81176-2
- PDF: https://www.nature.com/articles/s41467-026-81176-2_reference.pdf
- Local PDF: pdf/2026-12-20_07_Toward a unified theory of vault function.pdf

Vaults are among the most abundant and evolutionarily conserved ribonucleoprotein particles in eukaryotic cells, yet their biological function remains one of the enduring puzzles of cell biology. A remarkably broad body of literature has implicated vaults in innate immunity, signal transduction, autophagy, hypoxia, intracellular transport, and intercellular communication, yet no unifying model has emerged that explains these diverse observations or the evolutionary conservation, abundance, and architecture of the particle itself. In this Comment, I propose that vaults function as metabolically responsive mesoscale organizers that tune cellular signaling networks rather than acting as dedicated components of individual pathways. Vaults are large, hollow, barrel-shaped ribonucleoprotein particles present in eukaryotic cells. Here, the author provides an overview of current literature on the topic and puts forward a hypothesis abouts vault’s cellular function.

## 8. Single-cell multiomics reveals key nodes and cis-regulatory elements specifying zebrafish eye domains

- Authors: Javier Macho Rendón, Rocío Polvillo, Álvaro González-Cid, Elena Sánchez-Escabias, Jorge Corbacho, Silvia Naranjo, Sofia Manzo, Ana Sousa‐Ortega, Ana Fernández‐Miñán, Juan J. Tena, Juan Ramón Martínez‐Morales
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-14
- DOI: https://doi.org/10.1038/s41467-026-80101-x
- Categories: Developmental Biology and Gene Regulation, Retinal Development and Disorders, Single-cell and spatial transcriptomics
- Relevance: 2.408513293338384
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80101-x
- PDF: https://www.nature.com/articles/s41467-026-80101-x.pdf
- Local PDF: pdf/2026-12-20_08_Single-cell multiomics reveals key nodes and cis-regulatory elements specifying zebrafish eye domains.pdf

Congenital eye malformations result from disruptions in the early developmental programs that specify and regionalize the eye primordium. Human genetics and developmental studies in animal models have identified critical regulatory nodes within the gene regulatory networks (GRNs) patterning the distinct eye domains. However, the fundamental cis-regulatory connectivity of these networks, and their dynamic behavior, remain poorly understood. To address these gaps, here, we perform a comprehensive analysis of transcriptome dynamics and chromatin accessibility at single-cell resolution in the developing zebrafish forebrain. Our single-cell multiomic approach enables us to characterize the regulatory landscape of the main eye derivatives: neural retina, optic stalk, pigmented epithelium and lens; alongside adjacent diencephalic and telencephalic regions. We identify and functionally validate tissue-specific cis-regulatory modules, and predict highly connected nodes within each domain. Notably, we uncover the role of foxp1b as a conserved central node within the neural retina network, highlighting the predictive power of our analysis in reconstructing the architecture of the GRNs that specify the vertebrate eye.

## 9. Multimodal analysis of IBD patients coupled with machine learning identifies novel immunometabolism therapeutic targets

- Authors: Nadine Biesemann, Lu Zhang, Nima Nouri, Samuel Lessard, Richard Xu, Pavel Terentiev, Ekaterina A. Zezina, Verawan Boonsanay-Michel, Özen Sercan Alp, Dieter Schmoll, Zhaohui Du, Thomas Kreutzberg, Michael Tsabar, Giorgio Gaglia, Andre Kurlovs, Yingnan Han, David M. Habiel, Terry K. Means, Clément Chatelain, Heming Xing, Virginia Savova, Corneliu Alexandru Bodea, Frank Oliver Nestle, Matthias Herrmann, Emanuele de Rinaldis
- Source: openalex
- Venue type: journal
- Journal: Genome biology
- Publication status: published
- Publication date: 2026-12-17
- DOI: https://doi.org/10.1186/s13059-026-04389-0
- Categories: Inflammatory Bowel Disease, Gut microbiota and health, Computational Drug Discovery Methods
- Relevance: 2.386545435882951
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13059-026-04389-0
- PDF: Unavailable
- Local PDF: Not downloaded

Background Inflammatory bowel disease (IBD) is a chronic immune disease with an increasing global burden. Current therapeutic options have limited efficacy, making novel therapeutic strategies a compelling need. IBD etiology entails complex interactions between genetic predisposition and environmental determinants, affecting multiple cellular processes. Emerging research suggests immunometabolism and cellular adaptation to the microenvironment may contribute to disease onset and progression, representing a promising therapeutic area. Results We analyze ~ 3,000 metabolic genes from Metabolic Atlas to assess metabolic alterations in IBD, integrating multi-modal data across 36 cohorts: GWAS data from 28,396 cases, bulk transcriptomes from 288 patients, and single-cell transcriptomes from 43 patients (250,808 cells), capturing metabolic reprogramming at genetic, tissue, and cellular scales. To translate these metabolic insights into therapeutic opportunities, we develop Metabolic Target Engine (MetTarget), an analytical framework employing twelve bioinformatic algorithms and machine learning to identify immunometabolic targets in ulcerative colitis (UC) and Crohn’s disease (CD). MetTarget prioritizes 100 top targets in UC and CD, with lipid metabolism genes comprising the largest functional category. Fibroblasts and macrophages exhibit the most pronounced metabolic gene dysregulation in UC and CD respectively. Among the top targets, we identify SPHK1, a sphingosine kinase in the clinically validated sphingolipid pathway, as a novel therapeutic target for UC and CD. Computational and experimental validation demonstrate SPHK1 inhibition targets disease-driving cell types – particularly fibroblasts – not effectively addressed by current S1PR agonist therapies. Conclusions This work provides an analytical framework for identifying immunometabolic targets in IBD and strengthens the role of immunometabolism in disease etiology.

## 10. Spatiotemporal multi-omic atlas of pig testis defines molecular basis of mammalian spermatogenesis and male fertility

- Authors: Siwen Wu, Pinli Hu, Zhili Li, Di Zhu, QianXi Liang, Qing Lin, Xing Yang, Xiaoxian Xu, Chaobin Qin, Junchao Wang, Meiqin Cai, Renqiang Yuan, Xuehua Li, Zilu Zhang, Dongze Li, Panjie Xia, Mingqiong Li, Lin Zhu, Hong Lan, Xiaolong Lu, Jing Liu, Jiuju Luo, Zhanwei Zhuang, Fumei Chen, Zhe Zhang, Wansheng Liu, Longqi Liu, Shuhong Zhao, Haiyong Zhou, Qingyou Liu, Haojing Shao, Lingzhao Fang, Yunxiang Zhao
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-17
- DOI: https://doi.org/10.1038/s41467-026-80485-w
- Categories: Sperm and Testicular Function, Single-cell and spatial transcriptomics, Animal Genetics and Reproduction
- Relevance: 2.3725280197280014
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80485-w
- PDF: https://www.nature.com/articles/s41467-026-80485-w_reference.pdf
- Local PDF: pdf/2026-12-20_10_Spatiotemporal multi-omic atlas of pig testis defines molecular basis of mammalian spermatogenesis and male fertility.pdf

Male fertility relies on the precise orchestration of molecular, metabolic, and cellular programs within the testis, yet the spatiotemporal mechanisms regulating these processes across a lifetime remain poorly defined. Here, we present a high-resolution spatiotemporal multi-omic single cell atlas of the pig testis, integrating 172,844 single-cell transcriptomes with 6.64 million spatially resolved cells across 13 developmental stages from fetal day 60 to reproductive decline stage (50 months). This resource defines a hierarchical framework of testicular cell populations and introduces a quantitative, spatially informed classification of seminiferous epithelial cycle stages. We delineate dynamic cell transitions and intercellular signaling networks that coordinate spermatogenesis, and uncover testicular microenvironmental regulatory circuits linking spermatid gene expression with localized metabolic domains. Furthermore, we demonstrate the utility of this spatiotemporal cell atlas in dissecting the genetic, molecular, and developmental architecture underlying semen quality traits in pigs and human male infertility. Altogether, we provide an invaluable resource ( https://ptsa.farmgtex.org ) for understanding spermatogenic regulation and its relevance to mammalian reproductive traits.

## 11. Bayesian Calibration of Condition‐Aware Enzyme Kinetic Priors Yields Patient‐Specific Effective Tumor Kinetics

- Authors: Xuechen Mu, Yi Yang, Qingyu Wang, Zimin Chen, Bizhe Luo, Zhenyu Huang, Xinyi Lin, Long Xu, Xuan Li, Yinwei Qu, Jun Xiao, Zhihang Wang, Bocheng Shi, Qi Ou, Jing Yan, Yangmu Zhuang, Yangmu Zhuang, Rui Shi, Ying Xu
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1002/advs.79273
- Categories: Microbial Metabolic Engineering and Bioproduction, Gene Regulatory Network Analysis, Bioinformatics and Genomic Networks
- Relevance: 2.3664372641969256
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79273
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79273
- Local PDF: Not downloaded

Metabolic flux cannot be inferred from transcript abundance alone because reaction rates also depend on enzyme kinetics, isoform usage, and reaction conditions. Here we introduce the EnzCast-IsoKin framework: KinBench provides a leakage-controlled benchmark for four kinetic parameters. EnzCast generates condition-aware kinetic priors, and IsoKin calibrates them using single-cell transcriptomics under a soft flux-balance model. Weighting shared isoform kinetics by their expression fractions yields effective reaction-level parameters for each tumor context. On the 359,652-record KinBench benchmark, EnzCast achieved R2 values of 0.416, 0.459, 0.220 and 0.113 for Km, Ki, kcat and kcat/Km, respectively. Calibrated 95% predictive intervals covered 94.3%-95.5% of supported test measurements. In a 20-patient colorectal cancer cohort, IsoKin identified shifts in effective catalytic parameters associated with altered isoform composition. These patterns showed cross-cohort consistency, and the derived functional predictions correlated with independent enzyme-activity, isotope-tracing, and imaging measurements. Condition scans predicted responses to pH and temperature. Colorectal and thyroid tumors both showed lower effective phosphofructokinase efficiency. To our knowledge, EnzCast-IsoKin is the first framework to estimate relative differences in effective tumor kinetics from in vitro-trained priors and single-cell transcriptomes.

## 12. Second language proficiency modulates layer and region-dependent alignment between brain activity and large language models

- Authors: Rieko Kubo, Shinji Nishimoto, Tomoya Nakai
- Source: openalex
- Venue type: journal
- Journal: Communications Biology
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1038/s42003-026-11645-3
- Categories: Neurobiology of Language and Bilingualism, Reading and Literacy Development, Neuroscience and Music Perception
- Relevance: 2.362494071645347
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42003-026-11645-3
- PDF: https://www.nature.com/articles/s42003-026-11645-3_reference.pdf
- Local PDF: pdf/2026-12-20_12_Second language proficiency modulates layer and region-dependent alignment between brain activity and large language mod.pdf

Brain activity during language comprehension can be predicted from the internal representations of large language models, yet what this alignment reflects about neural computation remains debated. Here we use individual variability in second-language proficiency, measured with a standardized test based on the Common European Framework of Reference for Languages and defined independently of any language model, as a criterion of comprehension success. In functional magnetic resonance imaging data from 54 native Japanese speakers listening to naturalistic English conversations, we show that proficiency does not modulate alignment uniformly. Proficiency-dependent alignment peaks at intermediate layers (layers 7–9 of GPT-2), whereas overall alignment is highest in the shallowest layers, and the superior temporal sulcus is identified as proficiency-sensitive across all three language models tested. These findings suggest that brain–model alignment, when anchored to an independent measure of comprehension success, indexes neural computations supporting successful comprehension and provides empirical constraints on its interpretation.

## 13. Large-scale single-cell long-read genomics enables high-resolution microbiome profiling

- Authors: Mengzhen Li, Shiyan Li, Hengxin Liu, Xuanpei Zhai, Jie Li, Yanan Du, Xiaolu Li, Jiawei Tong, Jian Zhang, Rong Zhang, Zhangyue Song, Quanjiang Ji, Yuan Luo, Ting Zhang, Wei Wu, Yifan Liu
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s41592-026-03360-y
- Categories: Genomics and Phylogenetic Studies, Single-cell and spatial transcriptomics, Gut microbiota and health
- Relevance: 2.3605858812693405
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03360-y
- PDF: https://www.researchsquare.com/article/rs-7858644/latest.pdf
- Local PDF: pdf/2026-12-20_13_Large-scale single-cell long-read genomics enables high-resolution microbiome profiling.pdf

Microbial communities are extraordinarily diverse and play crucial roles in health and disease, yet current methods lack the resolution and scalability needed to dissect their genomic and ecological complexity at the single-cell level. Here, we present CAP-seq, a high-throughput single-microbe genomics platform that combines hydrogel-based semi-permeable encapsulation with moderate microfluidics to recover thousands of single-amplified genomes (SAGs) with long reads and high completeness at moderate sequencing depth. We benchmarked CAP-seq using defined microbial communities, demonstrating strain-level resolution, accurate detection of rare taxa, and genome recovery exceeding 50% at ~10× coverage. Applying CAP-seq to pediatric Clostridioides difficile infection microbiomes, we generated a high-resolution single-cell atlas comprising tens of thousands of SAGs across hundreds of species. Host-resolved profiling of the cryptic plasmid pBI143 revealed previously hidden low-abundance host associations, four new plasmid versions, and their coexistence within individuals, indicating complex plasmid evolution in situ. Longitudinal analysis during fecal microbiota transplantation and vancomycin treatment uncovered dynamic remodeling of microbial hosts, antimicrobial resistance genes, and plasmid-microbial interactions at single-cell resolution. CAP-seq enables scalable, high-performance single-cell genomics and provides a practical, widely accessible platform for microbiome analysis, paving the way for large-scale exploration of microbial dark matter, host–microbe interactions, and plasmid-microbe dynamics across diverse ecosystems.

## 14. EVOKE: a guiding tool for the selection of methods to prepare extracellular vesicles from human biofluids

- Authors: Cláudio Pinheiro, Jasper Anckaert, Ger J. A. Arkesteijn, Eva Blondeel, Robin Boiy, Mickaël Couty, Sándor Dedeyne, Hannelore G Denys, Bert Dhondt, Samir EL Andaloussi, Edward Geeurickx, Kris Gevaert, Bernd Giebel, André Görgens, Jyrki Heino, Marije Kleinjan, Scott Kuersten, Lien Lippens, Estefanía Lozano−Andrés, Nicolaas Lumen, Antonin Marquant, Pieter Mestdagh, Ilkka Miinalainen, Esther N. M. Nolte‐‘t Hoen, Pekka Rappu, Gary P. Schroth, Joeri Tulkens, Jan Van Deun, Guillaume van Niel, Jo Vandesompele, Glenn Vergauwen, Kimberly Verniers, Marca H. M. Wauben, Miriam Zentgraf, Wenyi Zheng, Olivier De Wever, An Hendrix
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s41592-026-03300-w
- Categories: Extracellular vesicles in disease, Nanoparticle-Based Drug Delivery, Molecular Communication and Nanonetworks
- Relevance: 2.3166511968550187
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03300-w
- PDF: https://www.nature.com/articles/s41592-026-03300-w.pdf
- Local PDF: pdf/2026-12-20_14_EVOKE_ a guiding tool for the selection of methods to prepare extracellular vesicles from human biofluids.pdf

Extracellular vesicles (EVs) are key mediators of intercellular communication and hold strong potential as disease biomarkers and therapeutic vehicles. However, navigating the range of methods available to prepare EVs from complex biofluids remains a key obstacle toward informed, reproducible and translational EV research. Here we developed the Extracellular Vesicle Online Knowledge Explorer (EVOKE) to address this-a resource designed to assist researchers in evaluating and comparing EV preparation methods. To establish EVOKE, we compared widely used EV preparation methods across diverse biofluids (cell culture supernatant, urine and blood plasma) for key performance metrics using trackable reference materials and complementary characterization methods. EVOKE is the first freely accessible resource ( www.evoke-tool.org ) that guides researchers in selecting optimal EV preparation methods for specific study goals, currently powered by more than 3 million data points and expandable to future developments. It offers crucial insights into method-dependent efficiency, specificity, repeatability, biomolecular variations and activity, ultimately steering informed method selection and reproducibility.

## 15. REFLEX: massively scalable single-cell immune repertoire and multiomic profiling

- Authors: Matthew R. Hart, Zachary Thomson, N Kaul, Saskia Ilcisin, Matthieu Landreau, Tyanna J. Stuckey, Peter J. Wittig, Michael Daniel Keller, Chase D. McCann, Troy R. Torgerson, Peter J. Skene
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1038/s41592-026-03326-0
- Categories: Single-cell and spatial transcriptomics, T-cell and B-cell Immunology, Monoclonal and Polyclonal Antibodies Research
- Relevance: 2.3007853017149564
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03326-0
- PDF: https://www.nature.com/articles/s41592-026-03326-0.pdf
- Local PDF: pdf/2026-12-20_15_REFLEX_ massively scalable single-cell immune repertoire and multiomic profiling.pdf

Single-cell profiling of T cell state and repertoire is critical for understanding adaptive immunity; however, existing technologies struggle with sufficient throughput. Here we present reverse-transcription-enabled FLEX (REFLEX), a cost-efficient method enabling scalable, multiomic, single-cell profiling with paired-chain T cell receptors (TCRs). Benchmarked against gold standard 10x 5', REFLEX maintains TCR accuracy while greatly expanding throughput. We demonstrate method extensibility with targeted detection of cancer cell line mutations and showcase REFLEX/TCR by profiling >2 million peptide-expanded T cells, identifying >13,000 putative novel cytomegalovirus-reactive clonotypes.

## 16. Addendum: IL1R1+ cancer-associated fibroblasts drive tumor development and immunosuppression in colorectal cancer

- Authors: Eric Koncina, Martin Nurmik, Vitaly Igorevich Pozdeev, Cedric Gilson, M. Tsenkova, Rubens Begaj, Simone Stang, Anthoula Gaigneaux, Claudia Weindorfer, F. Rodriguez, M. Schmoetten, Eliane Klein, J. Karta, Velina S. Atanasova, Kamil Grzyb, P. Ullmann, Rashi Halder, M. Hengstschläger, J. Graas, V. Augendre, Y. E. Karapetyan, L. Kerger, Nikolaus Zuegel, Alexander Skupin, Serge Haan, Johannes Meiser, Helmut Dolznig, Elisabeth Letellier
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1038/s41467-026-79138-9
- Categories: Single-cell and spatial transcriptomics, Immune cells in cancer, Cancer Immunotherapy and Biomarkers
- Relevance: 2.253362122658472
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79138-9
- PDF: https://www.nature.com/articles/s41467-026-79138-9.pdf
- Local PDF: pdf/2026-12-20_16_Addendum_ IL1R1+ cancer-associated fibroblasts drive tumor development and immunosuppression in colorectal cancer.pdf

In the original version of this manuscript, we identified a pro-tumorigenic IL1R1 + , IL-1-high-signaling subtype of cancer associated fibroblasts (CAFs), using multiple colorectal cancer (CRC) patient single cell sequencing (scRNA‑seq) datasets. In detail, we reported results derived from three datasets that were considered independent: CLZ (an integration based on our in-house dataset, n = 24 patients, 42 samples and 11,998 cells); Lee et al. 1 (comprising the KUL3 cohort, n = 6 patients, 12 samples and 15,326 cells, and the SMC cohort, n = 23 patients, 33 samples and 55,558 cells); and Qian et al. 2 ( n = 7 patients, 14 samples and 24,442 cells). These numbers correspond to the patients, samples and quality-controlled cells included in our analytical workflow after preprocessing and filtering. Following publication of our study, we became aware that the CRC cohort used by Qian et al. 2 corresponds to the Belgian KUL3 cohort included in the dataset reported by Lee et al. 1 , resulting in duplication of n = 5 patients, 10 samples and 16 406 cells included in our original study (out of 107,324 total cells analyzed in total).

## 17. Sex-dimorphic fine-mapping with summary statistics in genome-wide association studies

- Authors: L L Liu, Zhongshang Yuan, Xiang Zhou
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s41467-026-79257-3
- Categories: Genetic Associations and Epidemiology, Genetic Mapping and Diversity in Plants and Animals, Bioinformatics and Genomic Networks
- Relevance: 2.246787503685631
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79257-3
- PDF: https://www.nature.com/articles/s41467-026-79257-3_reference.pdf
- Local PDF: pdf/2026-12-20_17_Sex-dimorphic fine-mapping with summary statistics in genome-wide association studies.pdf

Sexual dimorphism in complex traits and diseases arises from differences in genetic effects between males and females, yet fine-mapping of causal variants with sex-dimorphic effects remains underexplored. Here, we present sdSuSiE, a Bayesian method that explicitly models sex differences in genetic effects while accounting for correlations induced by linkage disequilibrium and unequal sex-specific genetic variances. Using sex-stratified GWAS summary statistics, sdSuSiE identifies potentially causal sex-dimorphic SNPs with well-calibrated credible set coverage and high statistical power, while maintaining controlled false discovery rates. When applied to 626 UK Biobank traits, sdSuSiE refined putative causal signals, resulting in an 17.43% to 96.07% reduction in the number of putative causal variants compared to other methods. The sexual dimorphic SNPs identified by sdSuSiE are enriched in exonic regions and their associated genes are overrepresented in sex hormone-related motifs and pathways. Notably, 7.53% of sex dimorphic SNPs exhibit sex-dimorphic effects on gene expression, particularly in the liver, highlighting the importance of transcriptome regulation in sex-dimorphic SNP-trait associations.

## 18. Mitochondrial DNA transfer as a driver of tumor plasticity and heterogeneity

- Authors: Berney Peng, Vahan Martirosian, Eaint Honey Aung Win, Christy Lee, Thang L. Nguyen, Amy K. Yu, Kristin J. Pischel, Natalia Garcia Dutton, Weihong Yan, Paul T. Spellman, Caleb A. Lareau, Jingyi Jessica Li, Michael A. Teitell
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s41467-026-80237-w
- Categories: Mitochondrial Function and Pathology, Cancer, Hypoxia, and Metabolism, Cancer Cells and Metastasis
- Relevance: 2.203673029809051
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80237-w
- PDF: https://www.nature.com/articles/s41467-026-80237-w_reference.pdf
- Local PDF: pdf/2026-12-20_18_Mitochondrial DNA transfer as a driver of tumor plasticity and heterogeneity.pdf

Tumor heterogeneity limits treatment efficacy and drives therapy resistance. Although mitochondrial genome (mtDNA) mutations occur in ~60% of solid tumors, their contribution to heterogeneity is unexplored. Here we deploy established melanoma and breast cancer mouse models marked by phenotypic plasticity and high mtDNA mutation loads to evaluate mtDNA mutations in tumor progression. We engineer isogenic tumor cells with unique mtDNA sequences used as tracking barcodes and apply single cell mtDNA genotyping to map horizontal mtDNA exchange within tumors in vivo. Respiration-deficient mtDNA mutant tumor cells selectively and stably acquire host mtDNA, paralleling accelerated tumor growth. Tumor-derived mtDNA is detected in immune and stromal cells, supporting bidirectional transfer. In melanoma, tumor cell dedifferentiation and epigenetic remodeling associate with mtDNA uptake, producing softer, invasive cells. Our data identify cell extrinsic mtDNA transfer as a mechanism that can generate epigenetic and transcriptional changes underlying tumor cell state transitions, aggressiveness, heterogeneity, and potential therapy resistance.

## 19. Developmental programming of asynchronous replication timing orchestrates autosomal monoallelic choices

- Authors: Lamia Halaseh, Rachel Rapoport, Fernando Moises Castellani, Hagit Masika, David Gomes, Ellice Wang, Alon Goren, Itamar Simon, Howard Cedar, Yehudit Bergman
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1126/sciadv.aei4247
- Categories: Genomics and Chromatin Dynamics, Epigenetics and DNA Methylation, Genetic Syndromes and Imprinting
- Relevance: 2.0824311185459483
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aei4247
- PDF: Unavailable
- Local PDF: Not downloaded

Many sensory systems use allelic exclusion to maximize diversity. We proposed that allele choice is predetermined by replication timing, with the early-replicating allele preferentially chosen. In this model, asynchronous replication timing (ASRT) domains are established early in development, with either the maternal or paternal allele replicating early, and a switching mechanism each cell cycle converts maternal early to paternal early and vice versa, generating two fixed cell types. Using pair-wise ASRT–fluorescence in situ hybridization, we show that each locus is fixed in either a parallel or antiparallel orientation, and uniparental chromosomes demonstrate that this process is allele autonomous. Transgenic mice selecting one immunoglobulin κ allele show that other parallel, but not antiparallel, loci share expression and accessible chromatin from the same parental allele. Last, single-cell ATAC sequencing and Hi-C reveal two enantiomorphic cell populations with mirror-image ASRT patterns. Together, these findings establish that allelic choice is set early in development by autonomous, heritable marks, defining a new organizational principle.

## 20. Single-cell transcriptomics reveals maladaptive immunovascular remodeling in response to metabolic stress in adipose tissue

- Authors: Yi Hu, Anurag Jamaiyar, Jingshu Chen, Mark William Feinberg
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1126/sciadv.aei8903
- Categories: Adipokines, Inflammation, and Metabolic Diseases, Adipose Tissue and Metabolism, Cardiovascular Disease and Adiposity
- Relevance: 2.0385092168298744
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aei8903
- PDF: Unavailable
- Local PDF: Not downloaded

Visceral adipose tissue dysfunction drives metabolic syndrome and insulin resistance, yet how diet-induced stress coordinately remodels its cellular architecture remains poorly understood. We constructed a single-cell RNA sequencing atlas of epididymal white adipose tissue (eWAT) from Ldlr −/− mice fed chow or high-fat, sucrose-containing (HFSC) diet for 24 weeks to dissect cell-type-specific transcriptional reprogramming under metabolic stress. HFSC-associated remodeling involved attenuation of stem-like programs in adipose stromal and progenitor cells, selective inflammatory activation of endothelial states, and macrophage remodeling characterized by reduced perivascular and increased lipid- and matrix-associated programs. CellChat analysis further implicated complement-associated inflammatory communication and enhanced TGF-β-associated profibrotic communication, with mesothelial cells emerging as major predicted senders and macrophages as prominent predicted receivers. These findings define an integrated cellular framework linking metabolic stress to inflammation, impaired progenitor homeostasis, and fibrotic remodeling within the eWAT immunovascular niche.

## 21. Screening hospital discharge letters with scalable natural language processing flags potentially inappropriate discharge antibiotic prescriptions for review

- Authors: Alex Howard, Alessandro Gerada, Charlotte Brookfield, Christopher Darlow, Nada Reza, Katharine Stott, Blessing Opawole, Quirien RM Hover, Yinzheng Zhong, Peter L. Green, William W. Hope
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-17
- DOI: https://doi.org/10.1038/s41467-026-80019-4
- Categories: Antibiotic Use and Resistance, Machine Learning in Healthcare, Artificial Intelligence in Healthcare and Education
- Relevance: 2.035798306483981
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80019-4
- PDF: https://www.nature.com/articles/s41467-026-80019-4.pdf
- Local PDF: pdf/2026-12-20_21_Screening hospital discharge letters with scalable natural language processing flags potentially inappropriate discharge.pdf

Inappropriate antibiotic use exacerbates antimicrobial resistance and drug-related harm. Most healthcare organisations lack the human resource to identify and prevent inappropriate antibiotic prescriptions at scale. Large language models could screen patient notes for inappropriate prescriptions, but they are resource-intensive, expensive, and difficult to deploy. Here, we use a small and efficient, encoder-only open-source natural language processing model to flag potentially inappropriate antibiotic use at scale by reviewing patient discharge letters. We show that clinicians agree with the model's assessment of decisions to prescribe antibiotics (kappa 0.58, 95% confidence interval 0.44-0.72) but not its assessment of drug choice (kappa 0.11, 95% confidence interval 0.02-0.21). We reveal that it uses similar processes to clinicians to identify inappropriate discharge antibiotic use from language. Using clinician calibration, fairness assessment and time sensitivity evaluation, we demonstrate how the approach could be used efficiently by antimicrobial stewardship teams to minimise antimicrobial resistance and antimicrobial-related harm.

## 22. Loss of Paneth cell contact starts a WNT differentiation timer in intestinal crypts

- Authors: Rutger N.U. Kok, Xuan Zheng, Willem Kasper Spoelstra, Susanna Eli, Jasper J. C. Zweistra, Tinka V M Clement, Yorick Bernardus Cornelis van de Grift, Hans C. Clevers, Renée van Amerongen, Sander J. Tans, Jeroen Sebastiaan van Zon
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1038/s41467-026-80220-5
- Categories: Wnt/β-catenin signaling in development and cancer, Digestive system and related health, Developmental Biology and Gene Regulation
- Relevance: 2.014941402105009
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80220-5
- PDF: Unavailable
- Local PDF: Not downloaded

WNT signaling is pivotal to the renewal of many organs including the intestine. WNT gradients are thought to provide a spatial differentiation cue, and hence control the required spatial patterning of cell types. Testing this mechanism is difficult, however, as current methods are static while the underlying processes are highly dynamic. Here, we show that a ‘timer’ mechanism rather than spatial cues controls the WNT signaling decreases that drive intestinal cell differentiation. Using live-cell imaging and single-cell tracking of intestinal organoids, we find that WNT signaling in stem cells decreases immediately after loss of contact with WNT-producing Paneth cells. This WNT signaling decrease does not depend on cell growth and division, and precedes differentiation. Cells frequently regain Paneth cell contact, which in turn increases WNT signaling again, showing that differentiation is repeatedly reset. Our WNT timer mechanism overturns existing spatial gradient models, explains differentiation within the intestinal crypt, and may be more broadly relevant to WNT-mediated tissue renewal.
