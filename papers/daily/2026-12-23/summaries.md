# Paper Daily Reading - 2026-12-23

## 1. Teaching Large Language Models Spatial Intercellular Regulatory Relationships

- Authors: Xiao Xiao, Shiyang Zhang, Sizhuang He, Jiashu He, Marissa Mao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: q-bio.GN
- Relevance: 3.811926522463796
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.33516v1
- PDF: https://arxiv.org/pdf/2612.33516v1
- Local PDF: pdf/2026-12-23_01_Teaching Large Language Models Spatial Intercellular Regulatory Relationships.pdf

Cells within multicellular tissues reside in spatially organized microenvironments, where intercellular interactions shape gene expression and cellular functions. Deciphering cell state-niche relationships is therefore fundamental to understanding the regulatory networks governing tissue development, homeostasis, and disease. However, existing methods typically require dataset-specific training and are architecturally constrained in their ability to generalize to unseen cell types and genes, leaving the transferability of these relationships across gene panels, cell types, and tissues largely unexplored. Here, we introduce CS2 (Cell Sentence Spatial), a spatially post-trained large language model for learning and predicting intercellular regulatory relationships. CS2 represents a cell's niche as a collection of sentences, each encoding a neighboring cell's gene expression profile, spatial location, and cell type, and predicts whether a target gene is up- or downregulated relative to its cell-type-specific expression baseline. We assembled human imaging-based spatial transcriptomics datasets comprising 11.5 million cells across 412 tissue sections and three imaging technologies. Post-training combined 898.7 million direct question--answer pairs with 423.8 million pairwise comparisons and processed $7.6 \times 10^{10}$ tokens. Through zero-shot evaluation on held-out datasets spanning unseen organs, genes, and cell types across all three imaging technologies, we demonstrate that CS2 predicts niche-associated gene expression changes without fine-tuning. Together, CS2 establishes a generalizable framework for learning spatial intercellular regulatory relationships using LLMs and demonstrates the transferability of cell state-niche relationships across diverse human tissues and spatial transcriptomics datasets.

## 2. SPORE: Semantic-Aware Global Post-Training for Reusable Single-Cell Representations

- Authors: Zhentao He, Yanzhe Lv, Lihua Zhang, Shanfeng Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.7448540588383974
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.34783v1
- PDF: https://arxiv.org/pdf/2612.34783v1
- Local PDF: pdf/2026-12-23_02_SPORE_ Semantic-Aware Global Post-Training for Reusable Single-Cell Representations.pdf

Pretrained single-cell foundation models encode broad biological variation, yet their representations are not explicitly organized to make cell identity, biological context, and gene semantics accessible for downstream use. We introduce SPORE, a semantic-aware global post-training framework that adapts a pretrained single-cell foundation model once with heterogeneous biological supervision and yields a reusable checkpoint for deployment across studies and tasks. SPORE couples gene-semantic embedding alignment, ontology-aware cell supervision, and structured biological-context alignment to expose complementary biological semantics across scales. We evaluate the resulting checkpoint without target-specific backbone fine-tuning across complementary tests of downstream transfer, representation structure, and direct semantic inference. Across controlled evaluations, SPORE improves downstream transfer, makes biological information more accessible in frozen representations, and supports direct cell-type inference in new studies. These results support semantic-aware post-training as a means of organizing complementary biological semantics into a reusable single-cell representation.

## 3. Discretize First, Propagate Later: Revisiting Text-Free Multi-Domain Graph Foundation Models

- Authors: Xiang Chen, Zhiwen Tang, Jiahui Wang, Hao Peng, Kun Yue
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.7341528301817055
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.34730v1
- PDF: https://arxiv.org/pdf/2612.34730v1
- Local PDF: pdf/2026-12-23_03_Discretize First, Propagate Later_ Revisiting Text-Free Multi-Domain Graph Foundation Models.pdf

Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization. Previous works primarily focus on designing adaptation strategies to mitigate distribution shifts across graph domains, but overlook the sensitivity of feature transformation layers in the shared graph neural network (GNN) encoder to inconsistent coordinate semantics, as well as the generalization potential of graph propagation. To investigate these issues, we revisit the standard text-free GFM pipeline of feature alignment, graph encoding, and pre-training objectives. We find that (i) feature dimensional alignment alone cannot guarantee consistent coordinate semantics across domains; (ii) a neighboring subgraph discrimination objective can induce two-hop structural affinity without encoder-side propagation; and (iii) removing propagation layers during source pre-training improves transfer performance. Motivated by these insights, we propose DISPEL, a GFM based on the Discretize First, Propagate Later strategy. Specifically, DISPEL maps continuous multi-domain graph features into discrete tokens via vector quantization to establish a unified binary interface across diverse domains, and defers GNN propagation to downstream target-graph adaptation without explicit message passing during pre-training. Theoretical analysis shows that this asymmetric encoder design effectively controls the propagation of source graph structural perturbations, thereby tightening the target-domain risk bound. Extensive experiments demonstrate that DISPEL consistently outperforms state-of-the-art GFM baselines across diverse few-shot tasks with favorable scalability. The code is available at https://github.com/chenx-hi/DISPEL/.

## 4. Ensemble Learning Outperforms BioPathNet in Knowledge Graph-Based Gene Prediction for Progeroid Aging Models, Neurodegenerative, and Monogenic Metabolic Disorders

- Authors: Abolfazl Alipour
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: q-bio.GN, q-bio.QM
- Relevance: 3.6999355650848793
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32820v1
- PDF: https://arxiv.org/pdf/2612.32820v1
- Local PDF: pdf/2026-12-23_04_Ensemble Learning Outperforms BioPathNet in Knowledge Graph-Based Gene Prediction for Progeroid Aging Models, Neurodegen.pdf

Biomedical knowledge graphs rank candidate disease genes, yet random edge splits can inflate performance through memorization, gene popularity, and information leakage. Such evaluations measure profile completion rather than prediction for an unseen disease. We evaluated gene ranking under disease holdout, withholding each target disease, close relatives, and related labels from training while retaining phenotype context. The primary cohort comprised segmental progeroid aging models, neurodegenerative disorders, and monogenic metabolic disorders. We compared BioPathNet, a Neural Bellman-Ford graph neural network that uses path-based reasoning, with gene degree, personalized PageRank, their equal percentile-rank consensus, and a target-label-free ensemble combining gradient boosting, matrix factorization, and phenotype-similarity voting. The ensemble outperformed BioPathNet and recovered withheld genes near the top most strongly in most disease groups, whereas BioPathNet outperformed degree and PageRank alone but performed comparably to their consensus. In seen-disease completion, BioPathNet achieved the best average ranking, although supervision counting matched its top-ten recovery and recovery of later-reported genes remained near zero for every method. Reanalysis of published splits showed diseases described as unseen remained in training supervision in most areas, and a simple disease-similarity rule beat published BioPathNet in cardiovascular drug ranking and nearly tied it in adrenal ranking. Our results suggest that the ensemble may provide a strong first-line approach for unseen diseases, under an hour on a CPU in checked runs versus about a day of GPU training for one BioPathNet seed on the primary cohort. Results support phenotype-guided transfer first for unseen diseases, graph models for completion, and disease-level holdout with simple baselines before discovery claims.

## 5. Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs

- Authors: Homaira Huda Shomee, Dong Cao, Sourav Medya
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.6768053253192963
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35501v1
- PDF: https://arxiv.org/pdf/2612.35501v1
- Local PDF: pdf/2026-12-23_05_Graph2Rule_ Learning Behavioral Rules from Transformer Computation Graphs.pdf

Large language models (LLMs) exhibit distinct internal computation patterns across different input types, yet these patterns remain difficult to characterize due to complex interactions among distributed attention heads and feed-forward neurons. Our goal is to understand whether these component interactions contain behavior-specific patterns and whether these patterns can be expressed in an interpretable form. To achieve this, we propose Graph2Rule, a framework to represent the computation of a pretrained transformer as a directed weighted graph. In this graph, nodes represent selected attention heads and feed-forward neurons, while edges represent their forward interactions. We begin by testing whether these computation graphs contain sufficient information to distinguish behavioral classes without access to the original input text. Across three datasets and multiple transformer backbones, our graph-based classifiers achieve strong performance. Importantly, the graph representation and GNN classifier enable us to analyze the structure underlying these predictions via GNN explainability techniques. Specifically, we extract sample-level explanation subgraphs, mine recurring class-discriminative motifs from these subgraphs, and convert these motifs into interpretable logical rules. Our results show that transformer component interactions contain structured behavioral information that can be represented as graphs and translated into compact and interpretable symbolic rules over Transformer components.

## 6. Atlas‐Level Single‐Cell and Spatial Transcriptomics Data Integration via PRIME

- Authors: Xinchao Wu, Xuefei Wang, Jieqiong Wang, Shibiao Wan
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-20
- DOI: https://doi.org/10.1002/advs.79097
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Bioinformatics and Genomic Networks
- Relevance: 3.604876000967586
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79097
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79097
- Local PDF: Not downloaded

Atlas-scale single-cell RNA sequencing (scRNA-seq) and spatial transcriptomics (ST) technologies now span millions of cells, but their value depends on integration that jointly corrects heterogeneous, often nested batch effects, while preserving subtle biology. Existing methods typically emphasize either batch mixing or local structure, and most cannot natively use spatial coordinates. We introduce PRIME (Projection-based Robust Integration via Manifold Embedding), an ensemble framework that combines random-projection consensus anchoring, graph-Laplacian correction, and spatial-neighborhood regularization. Across multiple projections of the expression manifold, consensus voting retains only cell pairs that match repeatedly, reducing false anchors from projection-specific distortion. For ST, PRIME couples this expression-based anchor graph with a coordinate-derived spatial neighborhood graph in a unified graph-Laplacian objective with a closed-form solution, enabling simultaneous cross-batch alignment and local spatial coherence. Across diverse benchmarks, PRIME outperforms state-of-the-art methods in batch correction and biological conservation for both scRNA-seq and ST. It preserves coherent developmental trajectories in an eight-donor human hematopoiesis atlas, maintains cortical laminar architecture in dorsolateral prefrontal cortex ST sections, and recovers known drug-target relationships in a perturbation atlas of more than one million cells while suppressing batch-associated confounders. These results establish PRIME as a scalable framework for atlas-level scRNA-seq and ST integration.

## 7. VIOLIN: Variational Perturbation Exploration with Latent Diffusion for Graph Out-of-Distribution Detection

- Authors: Chenyu Wang, Xuanting Fan, Qi Zhang, Yifan Wang, Xiao Luo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.5661750943838326
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32815v1
- PDF: https://arxiv.org/pdf/2612.32815v1
- Local PDF: pdf/2026-12-23_07_VIOLIN_ Variational Perturbation Exploration with Latent Diffusion for Graph Out-of-Distribution Detection.pdf

In this work, we study graph out-of-distribution (OOD) detection, which aims to detect test graphs that differ from the training distribution. Previous approaches typically learn graph representations via graph neural networks (GNNs) for producing OOD scores. Despite the progress, the performance of existing approaches remains unsatisfactory due to data scarcity of in-distribution (ID) graphs and information loss during compact representation learning. Towards this end, we propose a novel approach named Variational Perturbation Exploration with Latent Diffusion (VIOLIN) for graph OOD detection. The core of our VIOLIN is to jointly utilize latent diffusion and variational modeling to expand graph samples and explore their properties for more informative OOD detection. In particular, our VIOLIN first introduces a structure-aware latent diffusion model that incorporates multi-scale neighborhood information into denoising for richer data expansion. In addition, we enhance cross-scale consistency in graph representations to ensure smooth data expansion against high-frequency noise. More importantly, we introduce a variational perturbation model to characterize stochasticity of graph semantics in embedding space, semantically complementing compact representations. Combining statistics and representations then yields informative OOD scores reflecting intrinsic semantics. Extensive experiments on benchmark datasets demonstrate the effectiveness of VIOLIN against diverse baseline methods.

## 8. Fractal learning resolves tumor microenvironments across spatial scales

- Authors: Song Wang, Konstantinos Tsingas, Mufan Qiu, Qi Long, Tianlong Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-19
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.5054497611994417
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32586v1
- PDF: https://arxiv.org/pdf/2612.32586v1
- Local PDF: pdf/2026-12-23_08_Fractal learning resolves tumor microenvironments across spatial scales.pdf

Multiplexed imaging captures the molecular heterogeneity of complex tissue structures across biological scales. Most computational methods depend on cell segmentation or analyze tissue at a single scale, obscuring how fine molecular patterns relate to broader spatial neighborhoods and tissue phenotypes. Here we present FractalTME, a segmentation-free, self-supervised generative model that uses fractal learning to recursively reconstruct nested image regions, linking subcellular distributions to local tissue architecture. Across four imaging mass cytometry and CODEX cohorts comprising 1,247 clinically annotated patients, FractalTME recovered withheld protein markers more accurately than state-of-the-art image encoders, while its representations enhanced the prediction of cell, spatial niche, and patient-level phenotypes. In breast cancer, FractalTME identified HER2-rich local microenvironments associated with shorter overall survival, including in clinically HER2-negative, PAM50 Luminal A tumors. FractalTME offers a multiscale framework for decoding tumor tissue landscapes directly from high-dimensional spatial proteomics data.

## 9. Bulk Transcriptomic Foundation Modeling for Predictive Transfer and Gene‐Level Interpretation

- Authors: Jong Hyun Kim, Sumin Ha, Jiwon Yoon, Sunwoo Yu, Juseung Yun, Minsoo Lee, Jongseong Jang, Janghyeon Lee
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-20
- DOI: https://doi.org/10.1002/advs.79354
- Categories: Gene expression and cancer classification, Single-cell and spatial transcriptomics, Bioinformatics and Genomic Networks
- Relevance: 3.444786740569154
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79354
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79354
- Local PDF: Not downloaded

Transcriptomic foundation models support predictive transfer, yet their sample-level representations are often difficult to interpret at the gene level. Pandora is a self-supervised foundation model for bulk RNA-seq that jointly learns transferable sample representations and a mapping from sample state to gene-expression space. Pandora was pretrained on nearly one million human transcriptomes across 59 536 genes using masked, constructive, and contrastive objectives with progressive context expansion. Across standardized frozen-encoder benchmarks for mutation and cancer-type classification, gene dependency, drug response, and survival, Pandora achieved the highest mean performance in most benchmark settings among the evaluated models. Without task-specific fitting, Pandora's gene-level readouts revealed mutation- and prognosis-associated signals, including biologically supported candidates not prioritized by conventional differential-expression analysis. Together, Pandora extends the use of pretrained representations beyond predictive transfer to gene-level biological interpretation and hypothesis generation.

## 10. TrustCut: Heterophily-Aware Trusted NCut for Attributed Graph Clustering (Full Paper)

- Authors: Longlong Lin, Xuanwei He, Zeli Wang, Tao Jia
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.385946907747237
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.33070v1
- PDF: https://arxiv.org/pdf/2612.33070v1
- Local PDF: pdf/2026-12-23_10_TrustCut_ Heterophily-Aware Trusted NCut for Attributed Graph Clustering (Full Paper).pdf

Attributed graph clustering aims to partition nodes by jointly exploiting graph topology and node attributes without label supervision. However, its effectiveness can deteriorate on heterophilic graphs, where an observed edge represents relational support but does not necessarily indicate that its endpoints belong to the same cluster. Existing methods either directly propagate over such edges or modify the observed topology to enhance homophily, mixing cross-cluster signals, discarding useful relations, or introducing unsupported ones. Moreover, learned transition reliability is typically used only for graph refinement or representation learning, without being directly incorporated into the clustering objective. To address these limitations, we propose TrustCut, a heterophily-aware attributed graph clustering framework based on the proposed Trusted NCut. Specifically, TrustCut first derives two representations from attribute and graph-filtering branches, and calibrates observed-edge transition strengths via their fused semantic agreement, yielding a reliability-calibrated transition graph without introducing unsupported edges. Then, it performs Personalized PageRank-based trust diffusion over the calibrated transition graph to derive a higher-order trusted affinity where proximity supported by consistently reliable paths receives greater weight. Finally, the resulting affinity graph is directly integrated into the proposed Trusted NCut objective to guide the learning of soft cluster assignments, while Trusted Proximity Alignment and Attribute Distribution Consistency further regularize the learned representations from structural and attribute perspectives. Extensive experiments on ten graphs show that TrustCut achieves superior performance compared with eleven baselines across both homophilic and heterophilic settings.

## 11. STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations

- Authors: Emilio Vital Brazil, Victor Y. Shirasuna, Eduardo Soares, Nathaniel Park, Dmitry Zubarev, Vidushi Sharma, Indra Priyadarsini, Renato Cerqueira
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.373686339132097
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35090v1
- PDF: https://arxiv.org/pdf/2612.35090v1
- Local PDF: pdf/2026-12-23_11_STR-Bamba_ A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations.pdf

Most chemical language models are trained on a single textual molecular representation using self-supervised learning over large unlabeled corpora. Relying on one representation may lose structural or semantic information captured by other formats and may limit generalization across molecular encodings. To address this, we incorporate multiple textual representations, including SMILES, SELFIES, molecular formula, IUPAC name, InChI, serialized polymer graph (SPG), and electrolyte formulations, in a unified vocabulary to harness the strengths of each format. We introduce STR-Bamba, a large encoder-decoder chemical foundation model based on the Bamba architecture, a hybrid of Transformer and Mamba-2 layers, designed to support multi-representational inputs. The model is pre-trained BERT-style on 588 million samples, a corpus of approximately 29 billion molecular tokens. It serves as a foundation for chemical language research, supporting molecular property prediction, classification, and translation between representations. Studies of the multimodal latent space indicate cross-representation alignment and show how different textual encodings of the same molecule converge toward a unified semantic representation. This shared space may give deeper insight into molecular structure, enhance generalization, and support a broad range of downstream applications. Code for training, fine-tuning, and inference is available at https://github.com/PUC-Behring-AI/materials/tree/main/models/str_bamba and model weights at https://huggingface.co/pbai/materials.str-bamba

## 12. Double Blindness and Parsimony in Heterogeneous Molecular Ensembles under Scaffold Shift

- Authors: Yanting Li, Lei Wang, Wen-Cai Ye, Enyan Dai, Li Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG, q-bio.QM
- Relevance: 3.370388912578349
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.34657v1
- PDF: https://arxiv.org/pdf/2612.34657v1
- Local PDF: pdf/2026-12-23_12_Double Blindness and Parsimony in Heterogeneous Molecular Ensembles under Scaffold Shift.pdf

Scientific machine learning routinely combines foundation models, neural networks, and tabular learners, yet ensembling heterogeneous predictors under structured shift remains poorly understood. Drug-discovery ADMET assays exemplify this regime, with discrete Bemis-Murcko scaffold shifts, incompatible scales, and shifting paradigm dominance. We diagnose why standard heuristics fail here and establish two structural principles governing reliability and complexity. First, we uncover double blindness in ensemble uncertainty: disagreement misses errors when diverse models trained on the same library share a bias (agreement blindness), while post-stacking fold variance loses opposing shifts cancelled in the average (fold-cancellation blindness). Applying the Law of Total Variance to existing K-fold models yields an exact, parameter-free, single-query three-way ANOVA identity separating both effects, plus a Delta-Method aleatoric-epistemic boundary predicting when calibrated entropy governs binary risk versus when fold sensitivity dominates regression. Second, we establish dual parsimony: a provably dimension-free single-parameter local probe shows that dynamic routers fail not merely from high-dimensional overfitting but from scarce local signal, and linear residual fusion with fold sensitivity beats nonlinear learners. Across 22 TDC-ADMET and 45 external MoleculeNet assays, aligned convex stacking plus fold sensitivity (SCADA) ranks first among 13 ensembles, lifts blind-spot AUROC up to 0.799 externally, and cuts conformal Interval Scores by up to 19.5%.

## 13. FrontierSpatial: Holistic Evaluation of Spatial Reasoning in Large Multimodal Models

- Authors: Wahid Faisal, Azmine Toushik Wasi, Mohammed Eunus Ali, Md Rizwan Parvez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.CL, cs.LG
- Relevance: 3.3621372018645976
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.33522v1
- PDF: https://arxiv.org/pdf/2612.33522v1
- Local PDF: pdf/2026-12-23_13_FrontierSpatial_ Holistic Evaluation of Spatial Reasoning in Large Multimodal Models.pdf

Spatial reasoning is foundational to intelligent systems, yet its evaluation in multi-modal large language models (MLLMs) remains fragmented across narrow benchmarks that test isolated skills. We introduce FrontierSpatial, a unified bench- mark and evaluation framework for large-scale spatial reasoning. We consolidate 22 existing datasets into 7,838 questions paired with 11,825 images, organizedinto 7 categories, 19 sub-categories, and 65 fine-grained tasks spanning physical,geometric, knowledge-grounded, relational/causal, temporal, quantitative, and perceptual reasoning. Beyond the benchmark, we provide (1) an automated curation pipeline that distills over 60,000 source instances (50,000 admitted to the pipeline) into a balanced dataset and generalizes to other domains, (2) an automated evaluation harness for reproducible assessment of 16 state-of-the-art MLLMs, and (3) an automated error-analysis harness for fine-grained diagnosis across the task hierarchy. Our evaluation reveals large and uneven performance gaps across spatial skills (best model 45.20% vs. human 91.22%), with model rankings that shift across reasoning families, exposing systematic weaknesses that remain hidden in isolated benchmarks. FrontierSpatial provides a rigorous foundation for systematic, fine-grained evaluation and deeper understanding of multimodal spatial reasoning

## 14. ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation

- Authors: Justin Hoffman, Xing Fang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.AI, cs.IR
- Relevance: 3.262762681917162
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.33760v1
- PDF: https://arxiv.org/pdf/2612.33760v1
- Local PDF: pdf/2026-12-23_14_ThreadAtlas_ A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation.pdf

Language model constructed knowledge graphs increasingly power retrieval-augmented generation (RAG), yet fact extraction, entity merging, and summarization frequently sever claims from their supporting evidence, obstructing model and human verification. We present ThreadAtlas, a provenance-preserving graph architecture where individual documents retain ownership of their entities, narratives, and verbatim facts, with every quotation programmatically anchored in the source text. Claim-free parent nodes link coreferent entities across documents without detaching assertions from their origin. Retrieval fuses dense and keyword search across graph records and raw text, expanding via identity and structural links to pack records with their source passages into the reader context. Rendering the store as a wiki further allows users to audit any entity or claim directly against its source. At a 2,000-token budget on LongMemEval, ThreadAtlas outperforms standard RAG by 3.8 points on isolated histories and by 11.6 points (45.2% vs. 33.6%) across 24,071 pooled documents, exceeding standard RAG even at six times the context budget, while hybrid text search gives no gain and multi-hop traversal adds 0.2 points. Under public OmniMemEval and GraphRAG-Bench protocols, ThreadAtlas scores 88.90% (LoCoMo), 87.00% (LongMemEval), 64.34 (Novel), and 74.37 (Medical), demonstrating that RAG graph efficacy stems primarily from auditable evidence representation rather than traversal depth.

## 15. RADEO: A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities

- Authors: Anant Mehta, Vicente Balmaseda, Xiyuan Wei, Ryan King, Varsha Goalla, Girish Bathla, Sadeer G. Al-Kindi, Kyle J. Myers, Tianbao Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.244596490714117
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32389v1
- PDF: https://arxiv.org/pdf/2612.32389v1
- Local PDF: pdf/2026-12-23_15_RADEO_ A Unified Self-supervised Foundation Model Across Diverse Medical Imaging Modalities.pdf

We introduce RADEO, a unified self-supervised foundation model designed to learn generalizable representations across diverse medical imaging modalities. RADEO is pretrained on a curated dataset of about 60 million 2D medical images spanning 14 imaging categories organized into 10 broad imaging families, without using any form of external supervision. To advance toward general-purpose medical imaging intelligence, we develop a unified architecture with two key components: (1) a shared network backbone that learns representations across all imaging modalities, and (2) a modality-aware conditioning pathway that accommodates heterogeneity. We comprehensively evaluate RADEO across 46 downstream tasks using 20 public datasets and 3 private datasets for external evaluation. With only 98 million total parameters, RADEO achieves strong and consistent performance across diverse tasks, attaining the best average rank among competing vision-only and vision-language foundation models. These results demonstrate the potential of unified self-supervised learning to develop generalizable foundation models across heterogeneous medical imaging modalities.

## 16. One-Step Generalization in Continuous Flows for Categorical Data

- Authors: Manan Agarwal, Jinwoo Kim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-19
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 3.229550055234088
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31842v1
- PDF: https://arxiv.org/pdf/2612.31842v1
- Local PDF: pdf/2026-12-23_16_One-Step Generalization in Continuous Flows for Categorical Data.pdf

Flow matching regresses a velocity field onto a finite training set, and the minimizer of that objective transports noise exactly onto the training points. Trained models nonetheless generalize, and prior work has attributed this gap to three sources: the stochastic training target, the sampling dynamics, and the model. These explanations were developed on images, which lie near a low-dimensional, locally connected manifold. Flow matching has only recently been shown to be effective on categorical data such as text and protein sequences, which under a one-hot embedding lies on a finite set of isolated points, and it is unclear whether and why it generalizes there. We study this question on discrete supports such as permutations and bracket languages, analyzing flow matching along several key axes. We derive the optimal denoiser in closed form and show that the flow map it induces is a lookup table, sending every noise sample to one of the training points. A network regressed onto this optimal flow map still produces novel, valid samples in a single step, without integrating an ODE, so neither the stochastic target nor the sampler accounts for its generalization. Finally, at matched architecture and compute, we show that flow matching stops memorizing at up to 10x less data than masked diffusion and 100x less than autoregression.

## 17. PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models

- Authors: Tien Dang, Truong-Son Hy
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.2118203525093336
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32705v1
- PDF: https://arxiv.org/pdf/2612.32705v1
- Local PDF: pdf/2026-12-23_17_PathMambaVLM_ Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models.pdf

Whole-slide images (WSIs) in computational pathology contain tens of thousands of tissue patches, far exceeding what contemporary multimodal large language models (MLLMs) can process within a practical memory and compute budget. Existing slide-level vision-language models pass a variable number of visual tokens proportional to the input patch count into the language model, directly coupling the inference cost to slide size. We propose PathMambaVLM, a Mamba-based encoder that compresses an arbitrary number of WSI patch embeddings into a fixed-length visual prefix, fully decoupling the LLM inference cost from slide size. The model is trained in two stages, vision-language alignment followed by LoRA-based instruction tuning, and supports an optional memory extension. On SlideBench-VQA (TCGA), PathMambaVLM achieves 78.05% overall accuracy with over 4x lower LLM-side inference FLOPs than existing slide-level VLMs. The model achieves an unweighted average 55.86% in seven sub-tasks on the out-of-domain SlideBench-VQA (BCNB) without any in-domain training data. Our experiments demonstrate that a fixed-length visual prefix achieves competitive accuracy with substantially lower compute, offering a scalable path toward deploying slide-level vision-language models in resource-constrained clinical settings. Our source code is publicly available at https://github.com/HySonLab/pathmamba-vlm

## 18. Interpretable classifiers teach a small language model to predict context-dependent perturbation response

- Authors: Barbara Bodinier, Gaetan Dissez, Lucile Ter-Minassian, Denis Fouchard, Nitesh Kamlashankar Pandey, Roberta Codato, Almudena Espin-Perez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.LG, cs.AI, q-bio.QM
- Relevance: 3.2116752636776393
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.33432v1
- PDF: https://arxiv.org/pdf/2612.33432v1
- Local PDF: pdf/2026-12-23_18_Interpretable classifiers teach a small language model to predict context-dependent perturbation response.pdf

Predicting from baseline transcriptomics which cancer models are sensitive to a perturbation underpins drug discovery. Perturbation-specific classifiers require screening data per perturbation and provide no biological rationale. Large language models (LLMs) perform at chance, preventing their direct use as teachers for post-training. Here, we curate a question-answer benchmark of 26,624 context-dependent responses, spanning 111 perturbations across 1,385 cancer cell lines and organoids, and combine machine learning with LLM post-training. Mechanism reports with predictive genes from regularized regressions serve as privileged information for the teacher. We introduce relative accuracy with cited genes, quantifying the predictive signal recovered and rewarding it during reinforcement learning. Post-training a 4-billion-parameter model raises balanced accuracy from 51% to 67% and relative accuracy from 60% to 86%, approaching perturbation-specific classifiers and outperforming larger commercial models. While accuracy on unseen perturbations remains modest, cited genes are predictive and scaling trends suggest potential for better generalisation.

## 19. UniRL: A Unified Framework for Generative Reinforcement Learning

- Authors: UniRL Team
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.176111540323015
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35213v1
- PDF: https://arxiv.org/pdf/2612.35213v1
- Local PDF: pdf/2026-12-23_19_UniRL_ A Unified Framework for Generative Reinforcement Learning.pdf

We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows. UniRL organizes trajectories into stage layers that record decoded outputs, conditioning inputs, rewards, and modality-specific replay states, while tracking parent--child lineage across stages for reward propagation and group-relative credit assignment; explicit stage contracts decouple model adapters from RL algorithms and training stacks for reuse across compatible architectures. Evaluating UniRL across language reasoning, image generation and editing, audio--video diffusion, and composed autoregressive-to-diffusion pipelines demonstrates three unified capabilities. First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a single FlowGRPO stack across high-resolution image and joint audio--video models. Second, in composed prompt-rewrite-to-image RL behind a frozen rewriter, lineage-based root and rewrite credit groupings both substantially improve original-prompt preference over the base model and reproduce the group advantages of an explicit ID join without manual table joins. Finally, in distributed execution, reference transport eliminates coordinator payload serialization and colocated memory duplication with millisecond-scale overhead, while microbatched scoring accelerates image-editing rollouts with remote vision--language judges. On native colocated diffusion benchmarks, UniRL further achieves $1.71\times$ the throughput of VeRL-Omni.

## 20. ADAPRE infers causal gene regulatory networks from Perturb-seq via adaptive instrumental variable modeling

- Authors: Zhongxuan Sun, Hyunseung Kang, Sündüz Keleş
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1101/gr.282235.126
- Categories: Gene Regulatory Network Analysis, Single-cell and spatial transcriptomics, Bioinformatics and Genomic Networks
- Relevance: 3.171705416749089
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282235.126
- PDF: Unavailable
- Local PDF: Not downloaded

Inferring causal gene regulatory networks (GRNs) from observational single-cell data is challenging due to confounding. While Perturb-seq provides causal leverage, existing methods are often biased by heterogeneous CRISPRi knockdown strengths and restrictive assumptions like acyclicity. We present ADAPRE, a framework that treats CRISPR interventions as instrumental variables within a Poisson-lognormal model. By adaptively accounting for variable knockdown strength, ADAPRE recovers potentially cyclic structures and outperforms existing methods. Applied to a K562 Perturb-seq dataset, it reconstructs networks enriched for known biological interactions and identifies coherent, K562-relevant subnetworks, establishing a computationally tractable approach for causal GRN inference.

## 21. Sharp Resolution Limits for Recovering Metric Graph Topology from Diffusion Scores

- Authors: Ziqi Zhao, Run Xu, Yu Chen, Chuanzheng Shi, Qingjian Ni
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 3.166123386481292
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.34206v1
- PDF: https://arxiv.org/pdf/2612.34206v1
- Local PDF: pdf/2026-12-23_21_Sharp Resolution Limits for Recovering Metric Graph Topology from Diffusion Scores.pdf

A diffusion score can achieve low average denoising error yet miss a short connector that holds a graph together. How accurately must a score be learned to preserve global topology? For regular embedded metric graphs, we characterize the critical population excess risk below which the score uniquely determines topology. Under a normalized power-law noise schedule with exponent $a \ge 0$, this threshold scales as $C_a ρ^{a+1}$ with dimension-independent constants. At feature scale $ρ$, this rate combines the feature's probability mass with the schedule weight assigned near $ρ$. We derive matching bounds from a single weighted Jensen-Shannon heat-flow identity. Moment-matched graphs show when distinct topologies can share a score, while Gaussian probes with clipped denoising residuals recover the graph despite arbitrarily large local score errors. Analytic and learned-score experiments illustrate this resolution law and its impact on topology recovery.

## 22. Laminar Latent Diffusion

- Authors: Ivan Oseledets
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.159685066948825
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.34917v1
- PDF: https://arxiv.org/pdf/2612.34917v1
- Local PDF: pdf/2026-12-23_22_Laminar Latent Diffusion.pdf

Mapping discrete sequences and sensory inputs into a smooth, learnable continuous latent space remains challenging: over-regularized embeddings collapse to noise, whereas unconstrained Gaussian-channel autoencoders exhibit cryptographic Gaussianity---matching a Gaussian marginal while hiding structure in high-frequency codes invisible to any denoiser. We introduce Laminar Latent Diffusion (LLD), a parameter-free variational framework grounded in an exact identity linking mutual information, denoising error, and stochastic change of measure. Jointly training an encoder-decoder with a continuous predictor cancels the channel capacity term identically and penalizes only what the predictor fails to denoise. With zero $β$-KL weights or anti-collapse heuristics, this single objective eliminates collapse and cryptographic encoding, straightening trajectories into smooth, laminar flows over a well-conditioned, linearly steerable manifold. Starting diffusion at a small positive log-SNR $s_{\min} > 0$ further yields variational power control: without normalization layers or hard power constraints, the encoder learns zero-mean latents whose power adapts to each task's entropy. At web scale on OpenWebText, few-step distilled LLD achieves strong perplexity and diversity at $25\times$ higher single-GPU throughput than autoregressive models and $5.7\times$ higher than full-sequence discrete diffusion; its frozen autoencoder also transfers zero-shot to an unseen web corpus. Across block size $B$ and modalities, the same exact ELBO unifies continuous-state autoregressive reasoning ($B=1$), block-causal diffusion ($1 < B < L$), bidirectional diffusion ($B=L$), joint text-image generation, and a preliminary AFHQ-128 experiment ($4.4\times$ lower FID than an equal-budget pixel DiT from scratch).

## 23. Plato's Key: The Shared Geometry of Language Models

- Authors: Vivien Cheng, Jerry Liu, Stuart H. Sul, Yasa Baig, Morris Yau, Christopher Ré
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL
- Relevance: 3.115970049552298
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.33762v1
- PDF: https://arxiv.org/pdf/2612.33762v1
- Local PDF: pdf/2026-12-23_23_Plato's Key_ The Shared Geometry of Language Models.pdf

The Platonic Representation Hypothesis posits that independently trained neural networks converge toward a shared representation of reality. If so, can a simple affine map enable one frozen large language model (LLM) to use another's hidden state as its own during inference? We introduce Plato's Key, a closed-form affine map between a donor and a recipient LLM consisting only of centering, orthogonal alignment, and uniform scaling. Across 12 base LLMs spanning eight families and 1.5B-27B parameters, Plato's Key transfers representations of held-out facts, retaining a median 72.5% of within-model transfer accuracy and performing on par with more expressive maps such as ridge regression and multilayer perceptrons. Plato's Key also composes transitively across model triples $A \to B \to C$ at 97.9% of direct $A \to C$ accuracy without running $B$, and recovers stored facts a recipient fails to recall on a zero-shot prompt, which we call dark memories. These results provide functional evidence for a shared factual geometry across LLMs, pointing toward direct model-to-model communication in latent space.

## 24. CAMP enables coreset-accelerated metacell partitioning for atlas-scale single-cell transcriptomics

- Authors: Danrong Li, Young Kun Ko, Stefan Canzar
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1101/gr.282335.126
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Genomics and Phylogenetic Studies
- Relevance: 3.113131137418436
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282335.126
- PDF: Unavailable
- Local PDF: Not downloaded

Single-cell atlases require metacell methods that preserve local biological structure while remaining computationally efficient at scale. We introduce Coreset-Accelerated Metacell Partitioning (CAMP), a metacell construction framework that replaces iterative optimization on the full dataset with representative cell sampling and assignment. CAMP selects a lightweight coreset of cells that serve as metacell anchors and assigns cells based on Euclidean distance or kernel-based similarity of gene expression. Across peripheral blood mononuclear cell (PBMC) and human fetal atlas datasets, CAMP produces compact, well separated, and biologically coherent metacells with strong robustness to preprocessing choices, while substantially reducing runtime compared to existing methods. On a 504,028-cell fetal atlas, CAMP completes in under 8 minutes, whereas several competing methods exceed a 48-hour runtime limit or fail due to memory exhaustion. CAMP also retains biological information relevant to downstream analyses, supporting accurate cell type annotation, biologically meaningful gene coexpression analysis, and preservation of differential expression patterns, while retaining rare cell populations in most settings. Together, these results establish coreset-based anchoring as an accurate and scalable foundation for metacell construction in atlas-scale single-cell transcriptomics.

## 25. Mechanistic interpretability of a Gray--Scott emulator with sparse autoencoders

- Authors: Simone Ciarella, Federica Riti
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: physics.comp-ph, cs.AI
- Relevance: 3.1101340125240013
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.34948v1
- PDF: https://arxiv.org/pdf/2612.34948v1
- Local PDF: pdf/2026-12-23_25_Mechanistic interpretability of a Gray--Scott emulator with sparse autoencoders.pdf

Neural networks can reproduce complex physical dynamics, but how they represent these dynamics internally is usually unknown. Sparse autoencoders (SAEs) address this by rewriting the activations of a network as a sum of a few features, each of which can be interpreted and tested on its own. We apply this approach to a convolutional emulator of the Gray--Scott reaction--diffusion model, which predicts the state of the system 100 simulation steps ahead. An SAE trained on the last layer of the emulator, without access to the equations or to any physical quantity, yields features that follow the local concentrations, their spatial derivatives and the shape of the spots, and some of them mark spots that are about to split. We decompose each prediction exactly into the contributions of these features, and we test them by changing them while the emulator runs. Amplifying or reversing one feature moves the spots to the right or to the left, as its location on the spots predicts. Removing the clearest marker of splitting has almost no effect, while removing a group of seven features prevents a third of the splits. In a second emulator trained on two regimes, a feature that separates elongated from compact spots in one regime does not do so in the other, but switching it on there still creates elongated spots, faster than a comparable change of the field itself. Our results show that the features of an SAE can be linked to physical quantities and tested directly inside the emulator. They also show that a feature can accompany an event without causing it, and that the meaning of a feature can depend on the regime in which it was found.

## 26. OMEN: An Order-Modular Approach to Meta-Learned Bayesian Causal Discovery

- Authors: Shrenik Zinage, Rosen Ting-Ying Yu, Faez Ahmed
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-19
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.1066549175693865
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31767v1
- PDF: https://arxiv.org/pdf/2612.31767v1
- Local PDF: pdf/2026-12-23_26_OMEN_ An Order-Modular Approach to Meta-Learned Bayesian Causal Discovery.pdf

Discovering a unique causal structure from observational data is challenging due to both identifiability limits and the effects of finite data. Consequently, posteriors over directed acyclic graphs (DAGs) are often needed to represent uncertainty. Most existing Bayesian methods approximate this posterior for each new dataset, whereas meta-learning approaches train a network on simulated datasets to generate approximate posterior samples for a new dataset without refitting. Current amortized approaches that guarantee acyclic posterior samples, however, sample a variable ordering using a relaxation with no tractable density and choose edges independently of that ordering, so their samples cannot be assigned exact probabilities. The simulators used for training already draw a variable ordering before the graph, and, given the ordering, the posterior under an order-modular prior and a likelihood that decomposes over nodes factorizes over node placements. We build on this observation with OMEN (order-modular exact-likelihood network), a meta-learned posterior that places one node at a time and selects its parents from among the nodes already placed, assigning every sampled DAG, together with its ordering, an exact log-probability. Since the simulator's ordering comes at no cost, OMEN is trained on the exact joint likelihood of ordering and graph. On a benchmark whose posterior can be computed exactly, the samples of OMEN are the closest to it, with a total variation distance of 0.336 against 0.568 for BCNP and 0.606 for AVICI trained on the same datasets. On nonlinear data with 25 variables, OMEN attains the lowest mean Brier score of eight methods at every sample size, while sampling more than 15 times faster than the methods that approximate the posterior for each new dataset.

## 27. Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation

- Authors: Oroel Ipas, Guillermo Gomez-Trenado, Rocío Romero-Zaliz, Isaac Triguero
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.0974588817486866
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35368v1
- PDF: https://arxiv.org/pdf/2612.35368v1
- Local PDF: pdf/2026-12-23_27_Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation.pdf

Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the original feature space. We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples. PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed labels. PICS builds a single global context in the original feature space that can be reused unchanged across compatible models. At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. This trend holds across models, with transferred contexts retaining an average of 90.1% of the target models' full-context AUC over nine source-target pairs. Our runtime analysis shows that reusing a context for batched inference can offset its construction cost relative to sequential query-specific nearest-neighbor retrieval. Code, configurations, and results are available at https://github.com/oroelipas/PICS.

## 28. Structure-aware Compression Diffusion Models

- Authors: Bohui An, Sinno Jialin Pan, Zhongqi Lu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.0958886537606967
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32987v1
- PDF: https://arxiv.org/pdf/2612.32987v1
- Local PDF: pdf/2026-12-23_28_Structure-aware Compression Diffusion Models.pdf

The conventional reverse diffusion process focuses on the log-likelihoods based denoising, which may neglect the intrinsic laws in the natural world. In this work, we propose the Structure-aware Compression Diffusion Models (SCDM), with a novel reverse diffusion process that enforces the lifting and compression operation towards learning the low-dimensional structures of the original data. Our SCDM outperforms the conventional diffusion models on both physical datasets and image datasets. Besides, the experiments demonstrate that the low-dimensional structures learned by SCDM align well with scientific theories in several physical data generation tasks.

## 29. What Does the Latent Space of a Weight-Space Foundation Model Support?

- Authors: Quan Mai
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-20
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.0867486043756602
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.32780v1
- PDF: https://arxiv.org/pdf/2612.32780v1
- Local PDF: pdf/2026-12-23_29_What Does the Latent Space of a Weight-Space Foundation Model Support.pdf

Weight-space foundation models encode trained networks into a learned latent space in which, their authors suggest, models can be compared, refined, optimized and perhaps sampled. We study Theta, which its authors describe as the first foundation model of neural networks: a transformer variational autoencoder over weights, pretrained on 50,000 Hugging Face models. We ask whether operations in its latent space, including merging and auditing, which its authors do not claim, are easier than on weights, using the released 200M, 1B and 3B checkpoints on held-out vision models and a small GPT-2-style model. Theta reconstructs held-out networks, improves with scale, interpolates nearly losslessly within a close lineage, and, as a positive control confirms, trains a CNN from its latents in 2.8x fewer steps than Adam on weights at its published rate (Theta-200M; 1.9-2.2x at 1B and 3B). Beyond that, its latent space follows weight geometry. (i)It does not canonicalize permutations: a model's fingerprint rarely retrieves its permuted copy (0 of 20 on a ViT, against 6 of 20 for raw weights), while a cheap permutation-invariant fingerprint retrieves every copy. (ii)~Where weight interpolation works, the decoder adds a barrier of its own: on CNN pairs that share early training, weights lose none of the endpoints' above-chance accuracy at the midpoint while latents lose 22-47%, and along language-model training runs weights lose at most 2% while exact-endpoint latent paths lose up to 59%, more with larger Theta. (iii)Fitted latent priors and text-to-classifier generators at best match their weight-space twins. A preliminary auditing study finds cheap spectral statistics matching Theta at 160x lower cost. We conjecture that these limits stem from Theta's per-row, windowed reconstruction design rather than its scale, and we identify evaluation pitfalls that can reverse such conclusions.

## 30. Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task

- Authors: Daniel Palamarchuk, Zhongzheng Xu, Sarah Wiegreffe
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-21
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 3.0777492657985817
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.35319v1
- PDF: https://arxiv.org/pdf/2612.35319v1
- Local PDF: pdf/2026-12-23_30_Revisiting and Expanding Circuit Overlap Metrics via a Compositional Penguins Task.pdf

Understanding whether large language models (LLMs) reuse circuit components/mechanisms across tasks is a central question in mechanistic interpretability. However, circuit overlap does not always predict the ability for one task to perform another, known as cross-task faithfulness (CTF), and comparisons across disparate tasks obscure whether this discrepancy reflects differences between task families, between tasks within a family, or variants of the same task. We introduce a novel penguin tracking benchmark spanning two task families, four tasks, and 144 minimum-difference variants to study circuit reuse under controlled task variation. We extend overlap metrics to include importance-weighted and unweighted intersection-over-union (IoU), recall, and Graph Edit Distance (GED). Directed and weighted metrics correlate more with CTF when comparing task variants, while IoU and GED are indistinguishable. Localized comparisons reveal components responsible for cross-task performance that whole-circuit overlap and CTF hide. Task-level differences, such as output format and entity tracking direction, alter early and late-layer overlap, with cross-circuit stitching identifying which layer-specific components causally impact cross-task performance. Together, these findings highlight the value of controlled task variation and localized, importance-aware circuit comparisons for understanding cross-task mechanism reuse.
