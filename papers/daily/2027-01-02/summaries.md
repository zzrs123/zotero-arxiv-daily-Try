# Paper Daily Reading - 2027-01-02

## 1. General-purpose multimodal LLMs directly tackle diverse spatiotemporal transcriptomics tasks

- Authors: Yinbo Liu, Handi Gao, Shun Chen, Xiaodi Yan, Peiting Shi, Ningfeng Que, Kun Qian, Shigui Li, Hong Wang, Wen Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: 10.13140/RG.2.2.24864.42240
- Categories: cs.AI, q-bio.QM
- Relevance: 4.004544019606499
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50643v1
- PDF: https://arxiv.org/pdf/2612.50643v1
- Local PDF: pdf/2027-01-02_01_General-purpose multimodal LLMs directly tackle diverse spatiotemporal transcriptomics tasks.pdf

A thin band of cells can tell us where a tissue section belongs within a stack. Can a general-purpose multimodal language model read clues like this as readily as it reads text? Here, we posed this question to the model across 38 single-cell, spatial, and spatiotemporal analyses. Working offline from figures and tables alone, it recognized cells with their signature genes hidden, restored shuffled brain sections to anatomical order, and reconstructed missing tissue maps. In human cortex, it selected molecular landmarks and told us how much each section needed to be rotated and moved. In living cells, it captured the earliest signs of cell division. The general large language model optimized its own prompts and provided answers directly, with no specialized tool models or open-source code allowed except for necessary statistical analysis and visualization. From molecules to anatomy, these analyses relied on the same general capabilities, without further training, a dedicated bioinformatics agent, bioinformatics pretrained large models, or hand-crafted expert prompts. This study demonstrates that general large models possess deep spatial transcriptomics understanding capabilities. We believe that, as general large model technology advances, there will no longer be any need to build or train dedicated spatial transcriptomics models in the future.

## 2. Metacell pretraining accelerates and improves representation learning from single-cell transcriptomes

- Authors: Jung, Y., Choi, I., Sung, E., Hwang, J., Song, K., Lee, I.
- Source: biorxiv
- Venue type: preprint
- Journal: biorxiv
- Publication status: preprint
- Publication date: 2027-01-01
- DOI: 10.64898/2026.12.21.775772
- Categories: bioinformatics
- Relevance: 3.655013525478117
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://www.biorxiv.org/content/10.64898/2026.12.21.775772v1.full.pdf
- PDF: https://www.biorxiv.org/content/10.64898/2026.12.21.775772v1.full.pdf
- Local PDF: Not downloaded

The scale and sparsity of single-cell transcriptomes hinder efficient biological representation learning. We introduce MetacellFormer, pretrained on metacells that aggregate transcriptionally similar cells. Aggregation reduced sparsity, sharpened cell-type marker signals and increased co-occurrence of functionally related genes within input sequences. Metacell pretraining improved functional gene and perturbation-response representations over full-corpus and size-matched single-cell pretraining, increasing mean average precision for functional perturbation retrieval by approximately 148% relative to full-corpus pretraining. The benefits of metacell pretraining generalized across T5-style Transformer and residual multilayer perceptron architectures. MetacellFormer maintained comparable cell-type and drug-response classification on individual cells while improving robustness to simulated expression noise and cross-study drug-response generalization. Over three epochs, metacell pretraining achieved a 60.8-fold speedup over full-corpus single-cell pretraining and an 11.8-fold overall speedup including metacell construction. Reusing metacells could substantially accelerate iterative model development, enabling exploration of diverse model designs and training strategies under a fixed computational budget.

## 3. SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with Graph Foundation Models

- Authors: João Pedro Rodrigues Mattos, Donald Loveland, Shubham Vij, Kyle Montemayor, Matthew Kolodner, Arlei Silva, Neil Shah, Yozen Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.IR, cs.AI
- Relevance: 3.5103895310576974
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49730v1
- PDF: https://arxiv.org/pdf/2612.49730v1
- Local PDF: pdf/2027-01-02_03_SURF_ Expressive Structural Adaptation for Billion-Scale Link Prediction with Graph Foundation Models.pdf

In real-world recommendation systems, link prediction often takes the form of retrieval: identifying relevant items or entities from massive candidate populations. Graph Foundation Models (GFMs) can share predictive knowledge across relationships, tasks, and graph domains, but must capture diverse structural linking patterns while preserving efficient indexed retrieval. We identify three bottlenecks in retrieval-compatible GFMs: neighborhood sampling can discard predictive structural evidence, standard similarity readouts restrict its use, and shared structural mechanisms can suffer negative transfer across relationships. We introduce SURF, which augments a pretrained graph-transformer backbone (HGT by default) with precomputed full-neighborhood node signatures, lightweight relation-conditioned structural operators, and score fusion. Each domain-relationship task adapts and combines structural evidence without updating the shared backbone. By restricting relation-dependent computation to the query side, SURF preserves reusable candidate representations and indexed retrieval without online graph traversal or query-candidate-specific neural computation. We show that suitable signature channels and lightweight query-side operators can express neighborhood-overlap and finite random-walk heuristics. Across 16 datasets, SURF improves MRR over its HGT backbone on 14 under sampled large-candidate retrieval, including all six held-out domains after adaptation. On three real-world production tasks, SURF achieves 73.4-183.6% relative MRR gains across three backbones, each evaluated on over one billion query-candidate pairs. These results demonstrate that structural expressivity and large-scale indexed retrieval need not be competing objectives for GFMs.

## 4. A Coupled-Graph Theory of Foundation-Model Post-Training: Composition, Self-Training, and Inference

- Authors: Tahir Qasim Syed, Behraj Khan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: stat.ML, cs.LG
- Relevance: 3.3916900950214957
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49660v1
- PDF: https://arxiv.org/pdf/2612.49660v1
- Local PDF: pdf/2027-01-02_04_A Coupled-Graph Theory of Foundation-Model Post-Training_ Composition, Self-Training, and Inference.pdf

The order of two fine-tuning stages can change a model's predictions. When a model generates its own training data, each update also changes the distribution that drives the next one. We represent these dependencies in a graph whose interventions read and write four components of a deployed system: parameters, data, activation interventions, and inference configuration. We use this representation to analyse composition, self-training, and inference. For two short training stages, a Lie bracket determines the leading change in logits under order reversal. In the linearised squared-loss regime with a common interpolating solution, we derive the order gap at every training horizon and express forgetting through the cross-task tangent kernel. Under exact imitation, repeated filtering reweights the base distribution by successive powers of the acceptance probability. We bound how much a rare output can gain in probability and distinguish this from preservation of support. For a local quadratic model with zero within-round curvature, we derive a spectral threshold for stability under a fixed KL anchor. The threshold is invariant to a full-row-rank inner computation when the state-space Fisher information and feedback Jacobian are held fixed. For inference, we derive a selective retrieval rule, an information bound on closed-book search, and a break-even deployment volume for trading training cost against per-query compute. We classify twenty-two interventions and propose twelve testable predictions. Numerical checks illustrate selected identities. Empirical tests on foundation models are left to future work.

## 5. Generalized Edit Flows Beyond Single-Token Edits

- Authors: Zhiqi Li, Yuchen Zhu, Fred Zhangzhi Peng, Duowen Chen, Molei Tao, Bo Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.343025490639949
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49356v1
- PDF: https://arxiv.org/pdf/2612.49356v1
- Local PDF: pdf/2027-01-02_05_Generalized Edit Flows Beyond Single-Token Edits.pdf

Masked diffusion and Edit Flows operate on token sequences with single-token edits. Yet many natural units of generation, from matched parentheses to the children of a tree node, span multiple tokens. Splitting these units into separate edits complicates constraint preservation and discards their dependencies under independent parallel sampling. We introduce Generalized Edit Flows, a framework for discrete generative flows over arbitrary objects and operations. We derive closed-form conditional transition rates from shortest-path distances in the operation graph and establish exact conditional sampling at arbitrary step sizes whenever an alignment exists. Our framework recovers masked diffusion and Edit Flows as special cases. By operating directly on structured objects without serialization, edits can preserve structural constraints throughout generation. A single edit can also write multiple dependent tokens jointly, and we show that grouping decisions into a single edit reduces the minimum KL divergence to a factorized distribution over edits by exactly their total correlation. On MNIST quadtrees with four network calls, editing individual quadrants directly on the tree improves validity from 0.06% to 32.1%, and jointly expanding all four quadrants further raises it to 65.9%. On QM9 with eight network calls, adding matched parentheses, ring closures and molecular fragments to Edit Flows improves SMILES validity from 57.9% to 78.5% under the same backbone and training budget.

## 6. CellExam: Evaluating Large Language Models Across Five Single-Cell Tasks

- Authors: Zehong Wang, Xiaoguang Guo, Ziming Li, Ziyu Zeng, Weixiang Sun, Fang Wu, Zheyuan Zhang, Kyrie Zhao, Chuxu Zhang, Yanfang Ye
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.AI, cs.LG, q-bio.GN
- Relevance: 3.3329099002930285
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49864v1
- PDF: https://arxiv.org/pdf/2612.49864v1
- Local PDF: pdf/2027-01-02_06_CellExam_ Evaluating Large Language Models Across Five Single-Cell Tasks.pdf

Single-cell studies rest on five common analyses, namely cell annotation, cell-cell interaction, perturbation, microenvironment, and lineage. Large language models (LLMs) offer a new route to these analyses, because they carry the knowledge of the literature and can read a cell as a list of gene names. This knowledge, however, describes genes in general, such as the cell types they mark, whereas the answer in an analysis often depends on the measured state of the cells. It is therefore unclear whether and how well LLMs can carry out these analyses. Here we present CellExam, a benchmark of 6,803 questions in five tasks from 18 public human and mouse datasets, and we evaluate ten LLMs, two single-cell foundation models, and two linear models. We draw four takeaways. (1) The best LLMs exceed random selection in all five tasks, but a linear model is ahead of every LLM in 9 of the 13 subtasks. (2) The knowledge of an LLM is worth hundreds of labeled examples in cell annotation, cell-cell interaction, and identifying a perturbation from its response, but only about two in predicting which genes a perturbation changes. (3) LLMs answer mainly from the gene names, not from the expression values. (4) LLMs do well when textbook knowledge of the shown genes gives the answer, but poorly when the answer depends on the measured state of the cells. We release the questions, the answers of all models, and the construction pipeline as a common yardstick for future LLMs and agents.

## 7. Few-Shot Causal Effect Estimation for New Continuous Treatments via Foundation Model Embeddings

- Authors: Sophie M. Woodward, James C. Kitch, Mauricio Tec, Francesca Dominici, Claudio Battiloro
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: stat.ME, stat.ML
- Relevance: 3.194054227953421
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50951v1
- PDF: https://arxiv.org/pdf/2612.50951v1
- Local PDF: pdf/2027-01-02_07_Few-Shot Causal Effect Estimation for New Continuous Treatments via Foundation Model Embeddings.pdf

Estimating exposure-response functions (ERFs) for continuous treatments is a central problem in causal inference. Existing methods are typically developed for a fixed treatment type and do not address few-shot settings, where a new, sparsely observed treatment is of interest. In many such settings, structured but complex multimodal attributes of the new treatment, such as text descriptions of environmental exposures or graph-structured representations of chemical properties, may be available. Pretrained foundation models, including large language and vision models, can now encode these attributes as embeddings, i.e., as low-dimensional vectors in which treatments with similar properties plausibly lie close together. Here, we study ERF estimation for a new, sparsely observed continuous treatment by borrowing information from multiple datasets involving other treatments, confounders, and outcomes. Viewing each treatment type as a task, we propose a transfer framework that combines task-specific outcome models using weights based on embeddings of treatment attributes. Our method is lightweight, interpretable, and compatible with distributed or privacy-constrained settings. A theoretical analysis characterizes how task similarity, sample size, and covariate shift determine when borrowing across tasks is beneficial. Finally, experiments on synthetic and real-world data demonstrate the effectiveness of our framework for estimating ERFs of new treatments in few-shot settings.

## 8. GeneScholar: an LLM-driven gene summarization tool for biomedical research

- Authors: Wuchao Liu, Jihong Guan, Shuigeng Zhou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.CL, q-bio.GN
- Relevance: 3.182838086120258
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49539v1
- PDF: https://arxiv.org/pdf/2612.49539v1
- Local PDF: pdf/2027-01-02_08_GeneScholar_ an LLM-driven gene summarization tool for biomedical research.pdf

Biomedical research increasingly depends on synthesizing gene knowledge scattered across rapidly expanding biomedical literature. Expert-curated resources provide valuable gene summaries, but manual curation struggles to keep pace with new data. Existing AI-based methods have limitations: ontology-based approaches are constrained by incomplete annotations, sequence-based models lack explicit literature references, and task-specific models are difficult to update and trace. We present GeneScholar, an LLM-driven tool that synthesizes gene knowledge from publicly available literature for biomedical research. GeneScholar prioritizes gene-relevant articles and uses three instances of the same general-purpose LLM to extract, verify, and aggregate gene knowledge without task-specific fine-tuning. It produces coherent summaries in which each statement is linked to supporting sources, and these summaries can be embedded for diverse gene-related research tasks. Applied to 19,323 human genes, GeneScholar built a large-scale gene knowledge resource. Compared with expert-curated gene summaries from the authoritative databases NCBI Gene and UniProt, GeneScholar-generated summaries received higher overall-quality scores evaluated by LLMs. The embeddings of GeneScholar-generated summaries consistently outperformed those derived from expert-curated database summaries across a range of downstream tasks, including gene-gene and protein-protein interaction prediction on four datasets, survival prediction in four disease cohorts, and a series of cell-type and cell-state analyses across two single-cell datasets. Together, these results establish GeneScholar as an effective, efficient, and traceable automated tool for biomedical research. GeneScholar and all generated summaries are freely available at https://genescholar.pages.dev/.

## 9. MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting

- Authors: Taekyun Lee, Chanyeong Jeong, Younho Jin, Hyo-Sung Ahn
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.160122287564653
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50197v1
- PDF: https://arxiv.org/pdf/2612.50197v1
- Local PDF: pdf/2027-01-02_09_MAGE_ Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting.pdf

Limited transparency in large language model (LLM) development motivates provenance analysis to distinguish independently developed models from derivatives. We introduce Matrix-weighted Attention Graph Energies (MAGE), a framework for extracting attention metrics that can be used as model fingerprints. MAGE represents self-attention as a matrix-weighted graph, with tokens as nodes and attention-weighted value-output projection matrices as edge weights. Inspired by this representation and the Laplacian quadratic energy form, we define three attention energy metrics. Each metric's layerwise profiles show high within-model Pearson correlations across the evaluated prompts. This consistency despite input-dependent attention supports their use as model fingerprints. To evaluate the utility of these profiles, we construct a model family classifier that compares the three metrics' z-score-normalized layerwise profiles using Dynamic Time Warping (DTW). With a fixed bank of 23 reference models from six families, the classifier achieves 25/30 accuracy on models outside the bank. Separately, predictions for three of four DeepSeek distilled models match their documented Qwen or Llama base lineages rather than their DeepSeek product identity. We also evaluate robustness under LoRA-based supervised fine-tuning: the fixed classifier retains correct family predictions for all 32 post-training checkpoints from 8 source models. These results suggest that MAGE captures consistent attention characteristics across prompts useful for model family identification and base-lineage analysis. Our code will be available at: https://github.com/piberius0421/mage_llm_fingerprint after acceptance.

## 10. SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents

- Authors: Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, Yu Feng, Luu Anh Tuan
- Source: arxiv
- Venue type: preprint
- Journal: ICLR 2027
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.1224160559988725
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.51000v1
- PDF: https://arxiv.org/pdf/2612.51000v1
- Local PDF: pdf/2027-01-02_10_SuperMem_ Omni-Native Super-Hypergraph Memory for LLM Agents.pdf

Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the modality gap in recall, and repetition and revision in update. To address them, we propose SuperMem, an omni-native super-hypergraph memory that binds each unit's text and native media in one first-level hyperedge and nests units into second-level episode hyperedges, with no extra LLM call. Its joint cross-modal recall credits each modality only above its own per-query median and delivers whole units with raw media, while conservative consolidation merges repeats and supersedes revisions without deleting any unit. On nine text, multimodal and omni-modal benchmarks, SuperMem has the best average against 13 memory baselines on each of three frozen backbones, with a mean margin of 9.5 points over the strongest. Our software and data are publicly available at https://github.com/LHRLAB/SuperMem.

## 11. Neural Space Programming: Compiling Natural Language into Biological Neural System

- Authors: Yuxiang Wei, Zundong Wu, Weiyu Sun, Qizhen Lan, Yanteng Zhang, Vince D. Calhoun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, cs.NE
- Relevance: 3.110183729082845
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50985v1
- PDF: https://arxiv.org/pdf/2612.50985v1
- Local PDF: pdf/2027-01-02_11_Neural Space Programming_ Compiling Natural Language into Biological Neural System.pdf

We introduce Neural Space Programming (NSP), in which frontier large language models (LLMs) translate written behavioral descriptions into standalone simulated biological neural systems. The LLM writes compact wiring code for neurons and synapses, compiled once into a static network that acts independently in simulation. Without gradient training, frontier GPT and Gemini models synthesize complete neural systems across odor learning, 2D navigation, and six-legged walking, averaging 87.2% and 75.7% task accuracy. Under the same biological constraints, gradient and reinforcement learning average only 17.8% despite orders of magnitude more simulation. NSP produces sparse circuits that can be audited before simulation: from raw compiled weights alone, an independent LLM pinpoints which neurons and synapses drive specific memories and behaviors in 92.0% of passing networks, identifying causal targets without running the system. Because each behavior maps to an identifiable subcircuit, these compiled networks work like modular hardware: direct edits in weight space alter a single behavior, add a new one without rebuilding, or transplant modules across independent systems without retraining. NSP extends weight-space programming to continuous-time, closed-loop systems, turning plain-language specifications into inspectable, reusable neural circuits.

## 12. Adapt, Then Certify: Stage-Decoupled Selective Prediction with Knowledge Graph Foundation Models on Unseen Graphs

- Authors: Xiaoli Yu, Chunlei Yu, Mao Wang, Jiamiao Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.095968935062183
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50418v1
- PDF: https://arxiv.org/pdf/2612.50418v1
- Local PDF: pdf/2027-01-02_12_Adapt, Then Certify_ Stage-Decoupled Selective Prediction with Knowledge Graph Foundation Models on Unseen Graphs.pdf

Knowledge graph foundation models answer link-prediction queries on unseen graphs but do not indicate which answers are correct. A finite-sample certificate returns a subset of answers with a bounded error rate. Existing certified selection methods hold the model fixed, certifying few answers when top-ranked predictions are often wrong, whereas tuning on labeled queries consumes labels needed for certification. We propose \method{}, a stage-decoupled framework combining label-free adaptation with certified selection. \method{} first adapts the model to the target graph's known facts with its pretraining objective. It then spends part of the label budget to check that the adapted model's most confident answers are accurate, abstaining otherwise, and to fit a linear gate that ranks queries. Finally, conformal selection calibrated on uniformly sampled labels unread by earlier stages decides which answers to return. The model and gate can therefore change while the guarantee holds: with probability at least 0.9, at most 20\% of returned answers are wrong. In two prospective ULTRA evaluations at equal budgets of 800 and 1{,}300 labels, \method{} raised the family-averaged certified answer rate over the better of two baseline gates on the unmodified model by 1.49 and 1.66 percentage points on new graphs from twelve families used in development and 6.05 and 6.30 points on twelve new families, two of which contributed about three quarters of the gain. With no confidence check and identical label splits, adaptation raised this rate for ULTRA, TRIX and Flock on all five graph sets from these families at both budgets.

## 13. Cryomni: Cryo-EM Foundation Model Using Self-Supervised Learning

- Authors: Yi Yang, Yuanyuan Zhang, Peng Sun, Guojun Qi, Xiao Wang, Tianfan Fu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.042205123751449
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49778v1
- PDF: https://arxiv.org/pdf/2612.49778v1
- Local PDF: pdf/2027-01-02_13_Cryomni_ Cryo-EM Foundation Model Using Self-Supervised Learning.pdf

Cryo-electron microscopy (cryo-EM) density maps provide a common source of three-dimensional structural information for structure detection and automated model building, but most deep learning methods are developed for a specific downstream task or modeling workflow. How well representations learned from experimental density maps transfer across these tasks remains unclear. Here we present Cryomni, a cryo-EM foundation model that learns transferable representations of molecular structure directly from experimental density maps. Cryomni was pretrained using self-supervised 3D masked autoencoding on approximately 22,000 experimental cryo-EM maps with reported resolutions of 1-10 angstroms. The pretrained model captures local density patterns and their broader structural context, supporting a range of downstream tasks through task-specific fine-tuning. First, Cryomni improved the detection of atoms, amino acids, protein secondary structures and DNA/RNA density. Second, integrating Cryomni into established de novo modeling workflows improved the accuracy of protein backbone tracing and the precision of base assignments in DNA and RNA. Finally, Cryomni enabled more accurate placement of individual subunits during template-based assembly of protein complexes. Together, these findings demonstrate how self-supervised learning can harness the growing archive of experimental cryo-EM maps to advance automated structure determination across molecular scales.

## 14. Bridging Theory and Practice through LLM-Driven Knowledge Graph Construction

- Authors: Agnik Saha, Valerie L. Shalin, Lane Peterson Fronczek, Yaman Kumar Singla, Esra Akbas, Ugur Kursuncu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.0174748799528563
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49363v1
- PDF: https://arxiv.org/pdf/2612.49363v1
- Local PDF: pdf/2027-01-02_14_Bridging Theory and Practice through LLM-Driven Knowledge Graph Construction.pdf

Scholarly research and professional practice often describe related phenomena using different vocabularies, limiting knowledge transfer between the two communities. We introduce AlignKG, an ontology-guided framework for constructing and integrating scholarly and practitioner knowledge graphs (KGs). Using marketing as a testbed, AlignKG combines ontology-guided extraction, relation canonicalization, entity alignment, knowledge graph completion, and importance-weighted expert validation. Expert assessment of the evaluated ontology hierarchy yields 94.7% correctness. Ontology-guided filtering improves triple precision by 4.0-6.8 percentage points across three baselines, while AlignKG achieves 63.7% precision, outperforming the strongest ontology-filtered baseline by 3.9 percentage points. In bidirectional cross-source correspondence recovery, DistMult achieves Hits@10 of 57.2% and 48.9% for practice-to-theory and theory-to-practice retrieval, respectively, on the validation split. Expert assessment of scholarly and practitioner triples reveals discrepancies between automated and human judgments, highlighting the importance of domain-specific validation. These findings demonstrate the value of shared semantic constraints for knowledge integration while highlighting the need for independent validation of newly inferred cross-source relations.

## 15. COVE: Concept Vocabulary Evolution for Streaming Continual Visual Instruction Tuning

- Authors: Zixin Tong, Zhiqiang Gao, Yang Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.CV, cs.LG, eess.IV
- Relevance: 2.9949981301831095
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50699v1
- PDF: https://arxiv.org/pdf/2612.50699v1
- Local PDF: pdf/2027-01-02_15_COVE_ Concept Vocabulary Evolution for Streaming Continual Visual Instruction Tuning.pdf

Continual Visual Instruction Tuning (CVIT) aims to enable multimodal large language models to continuously acquire new vision-language knowledge while retaining previously learned knowledge. Recent studies move toward more realistic streaming settings, where heterogeneous data arrive as interleaved and dynamically evolving distributions. In such streams, both the reuse of accumulated knowledge and the demand for additional adaptation capacity vary over time, making existing network expansion strategies difficult to match to varying adaptation demands. To address this challenge, we propose Concept Vocabulary Evolution (COVE), which organizes continual adaptation as an evolving vocabulary to accommodate varying adaptation demands. Specifically, COVE decomposes each incoming sample over the accumulated vocabulary, selectively refining reusable historical units when they sufficiently represent the sample, while reconstruction residuals drive the discovery of additional units when existing capacity becomes insufficient. Extensive experiments demonstrate that COVE improves continual performance and substantially reduces catastrophic forgetting, while further analyses show that the learned vocabulary dynamically evolves with the changing demands of the stream.

## 16. CytoMemOmics: A Memory-Augmented Virtual Cell Agent for Multi-Omics Cytokine Perturbation Response Prediction

- Authors: Yuanpeng Gao, Chengpeng Hu, Calvin Yu-Chian Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9816262080145717
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50396v1
- PDF: https://arxiv.org/pdf/2612.50396v1
- Local PDF: pdf/2027-01-02_16_CytoMemOmics_ A Memory-Augmented Virtual Cell Agent for Multi-Omics Cytokine Perturbation Response Prediction.pdf

Virtual cell models aim to predict how cells respond to perturbations. Cytokine perturbations activate receptor-mediated signaling pathways that regulate gene expression and downstream protein changes, which are important to immune responses and intercellular communication. Despite recent advances in predicting transcriptional responses, modeling how cytokine signals propagate and induce changes across modalities remains challenging. Here, we introduce CytoMemOmics, a memory-augmented virtual cell agent for multi-omics cytokine perturbation response prediction. Mechanism Memory captures shared signaling mechanisms from biological priors and adapts signal propagation to the cellular context. Experiment Memory retrieves and aggregates historical experimental responses across donors and perturbation conditions to guide response prediction. Building on a multimodal Transformer, CytoMemOmics jointly predicts perturbation responses in the transcriptome, surface proteome, and secretome. The agent selectively revises predictions using experimental evidence and can revisit Mechanism Memory based on feedback. Across seven datasets spanning three modalities, CytoMemOmics achieves competitive or superior performance. On Parse10M, CytoMemOmics achieves a Pearson delta correlation of 0.862, outperforming all evaluated baselines. Ablation studies further demonstrate the complementary contributions of the two memory modules.

## 17. Structure-Guided Generative Diffusion: A Dyson Brownian Motion Approach

- Authors: Ali Mohades, Hossein Mohades, Radmehr Karimian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, math.PR
- Relevance: 2.97326927338375
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50269v1
- PDF: https://arxiv.org/pdf/2612.50269v1
- Local PDF: pdf/2027-01-02_17_Structure-Guided Generative Diffusion_ A Dyson Brownian Motion Approach.pdf

Generative diffusion models typically learn the underlying structure of a target distribution from data, even when substantial prior knowledge about that structure is available. Encoding this knowledge directly in the dynamics can constrain the states a sampler visits, even when the learned score is inaccurate. We investigate this principle for covariance spectrum generation, where ordering, positivity, spectral bounds, and eigenvalue interactions provide natural structural information.
  We introduce Truncated Dyson Brownian Motion (T-DBM), a structure-guided generative diffusion framework that builds Coulomb repulsion and logarithmic barriers directly into the stochastic dynamics. By separating analytically specified structural forces from a learned residual score, our approach preserves spectral feasibility while allowing data-driven adaptation to the target distribution. We establish global strong well-posedness, boundary non-attainment, and exponential convergence to an explicit Gibbs equilibrium. Each exact implicit reverse step preserves feasibility, and we establish one-step robustness bounds for errors in the learned score.
  Experiments on synthetic kernels, image patches and protein spectra illustrate the trade-offs between numerical stability, distributional accuracy and computational cost. Relative accuracy varies with the dataset and training-set size.

## 18. Toward knowledge-informed dynamics inference: Incorporating lineage knowledge into single-cell dynamics modeling via coupled optimal transport

- Authors: Junda Ying, Zhiwei Zeng, Siyi Song, Muxin Hu, Peijie Zhou, Lei Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, math.OC, q-bio.QM
- Relevance: 2.9483999037217523
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49772v1
- PDF: https://arxiv.org/pdf/2612.49772v1
- Local PDF: pdf/2027-01-02_18_Toward knowledge-informed dynamics inference_ Incorporating lineage knowledge into single-cell dynamics modeling via cou.pdf

Dynamic optimal transport (OT) provides a principled framework for reconstructing continuous time cellular dynamics from snapshots observed at discrete time points. However, most existing dynamic OT methods are designed for fully unpaired data and do not readily incorporate prior correspondences knowledge provided by lineage barcodes. Conversely, OT-based methods that exploit such knowledge are largely static, leaving principled continuous time reconstruction underexplored. To bridge this gap, we introduce Coupled OT Flow Matching (COT-FM), a framework that encodes partial correspondence knowledge through a shared deformation field to guide both transport couplings and continuous time dynamics. Theoretically, we develop a dynamic formulation of COT and establish its static-dynamic equivalence. Algorithmically, we derive an efficient, simulation-free flow matching method for learning dynamic COT flows. Experiments demonstrate that COT-FM effectively incorporates lineage knowledge into dynamics inference and generalizes to unseen clonal lineages.

## 19. Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts

- Authors: Haozheng Du, Emily Lu, Hangfeng He
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9213333631542433
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.51092v1
- PDF: https://arxiv.org/pdf/2612.51092v1
- Local PDF: pdf/2027-01-02_19_Same Procedure, Different Rules_ Continuous Error-Driven Adaptation Across Contexts.pdf

Agents deployed across organizations face a structured stability-plasticity problem. They must reuse common procedures while keeping policy exceptions local, since a repair that works in one organization can violate the rules of another. We introduce the Scoped Error Repair Graph (SERG), a correction layer that uses two knowledge graphs to adapt an agent without updating its model weights. A workflow graph represents executable steps, transitions, and policy rules. An error-fix graph records typed failures, validated repairs, and their contexts so the agent can assess whether a repair applies to a new task. We also introduce OrgWorld, two enterprise benchmarks (OrgWorld-AdOps and OrgWorld-Ledger) in which synthetic organizations execute common workflows under distinct policies. On both OrgWorld benchmarks, SERG outperforms the stronger of the plain and few-shot baselines by 4.2-15.0 percentage points across three LLM backbones. When local rules override standard procedures on OrgWorld-Ledger, SERG improves compliance over few-shot prompting. SERG also generalizes well to external benchmarks, improving task success on AppWorld Test-Challenge and full-task pass rates on SpreadsheetBench 2. As correction experience accumulates, SERG improves held-out performance across both OrgWorld benchmarks without updating model weights, providing evidence of continual learning.

## 20. Awakening Verbalizer Forensics: Training-Free Readout Alignment for AI-Generated Image Detection in MLLMs

- Authors: Changshuo Wang, Jiangming Wang, Ke-Yue Zhang, Mingyi Zhu, Taiping Yao, Shouhong Ding, Ran Yi, Lizhuang Ma
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.9157567485087132
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49913v1
- PDF: https://arxiv.org/pdf/2612.49913v1
- Local PDF: pdf/2027-01-02_20_Awakening Verbalizer Forensics_ Training-Free Readout Alignment for AI-Generated Image Detection in MLLMs.pdf

Multimodal large language models (MLLMs) show promise for AI-generated image detection, but existing approaches mainly fine-tune them with binary real/fake supervision that, even with explanatory objectives, easily overfits to training fake patterns and fails to generalize. We find that frozen MLLM representations already contain transferable forensic information that the pretrained verbalizer, \textit{i.e.}, vocabulary projection, does not fully exploit. We introduce Forensic Readout Alignment (FRA), which estimates a forensic direction with a boundary offset using real images and single generator's fake images, and encodes them into the vocabulary projection weights of the real/fake answer tokens, without updating the backbone or any gradient-based training. FRA preserves the original distance and midpoint between the two answer rows, keeping the fitted boundary calibrated against the rest of the vocabulary. Using the same training data as the evaluated methods, FRA achieves the best overall cross-generator detection performance, outperforming LoRA-based adaptations, and remains effective across different training generators, training-set sizes, and MLLM backbones. Overall, FRA provides a lightweight way to effectively awaken pretrained forensic capabilities, while preserving the backbone's general language and visual understanding capabilities.

## 21. Scaling Predictive Coding to Large Language Models

- Authors: Matteo Forasassi, Chang Qi, Tommaso Salvatori
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.912813450042826
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49276v1
- PDF: https://arxiv.org/pdf/2612.49276v1
- Local PDF: pdf/2027-01-02_21_Scaling Predictive Coding to Large Language Models.pdf

Predictive coding (PC) is a brain-inspired learning algorithm that approximates gradients by letting the activities of a neural network settle to a minimum of an energy, using only local computations. In deep models, however, this relaxation does not converge in practical time, making predictive coding-based transformers limited to two-layer toy models. We address this by noting that (i) the prediction error of every layer can be weighted by any positive factor without changing the update at convergence, allowing us to set these factors from how much the network amplifies the signal up to each layer, computed with local information; and (ii) heavy-ball momentum allows settling to converge with a number of steps that grows at most linearly with depth, making convergence feasible. However, in single precision, the small changes reaching early layers are still lost to rounding. To this end, we show that (iii) storing the response of each layer to the nudge separately from its activity avoids this, either by solving the linearized problem directly (TanPC) or online, without a frozen copy of the forward pass ($Δ$PC). Both allow the use of PC to pretrain a Qwen3-0.6B language model on 1B tokens to the perplexity of backpropagation, and to train a vision transformer on ImageNet to the same accuracy: by far the largest transformer models trained with PC to date. We also study the performance under hardware non-idealities, and show that this settling also tolerates asynchronous updates, device mismatch, saturation and 3-bit weights.

## 22. Understanding Generalization and Memorization in Diffusion Models through Feature Learning

- Authors: Lyumin Wu, Yuan Cao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 2.9049310771004944
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49947v1
- PDF: https://arxiv.org/pdf/2612.49947v1
- Local PDF: pdf/2027-01-02_22_Understanding Generalization and Memorization in Diffusion Models through Feature Learning.pdf

Understanding the interplay between generalization and memorization is a central problem in diffusion models. Recent studies have investigated the transition from generalization to memorization during training, but existing analyses have largely focused on fixed-feature or effectively linearized settings. How diffusion models learn features that shape generalization and memorization remains poorly understood. In this work, we address this gap by analyzing the training dynamics of a softmax network trained by denoising score matching on samples from a nonzero-mean Gaussian distribution. We show that training undergoes a generalization-to-memorization transition characterized by two qualitatively distinct stages of feature learning. In the first stage, gradient descent induces ``feature condensation'': all trainable feature vectors concentrate around a single direction aligned with the Gaussian mean, enabling the network to recover the population score function and achieve good generalization. As training progresses, gradient descent drives ``feature specialization'': features separate to fit individual training samples, collectively approximating the empirical score. This yields vanishing training loss but non-vanishing excess test loss, marking the transition to memorization. Our results provide theoretical insight into how learned features govern the transition between generalization and memorization in diffusion models.

## 23. How Transformers Represent Hierarchies: A Local-to-Global Mechanism

- Authors: Zhiling Zhou, Tianhao Wang, Zhuoran Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.8693957739562306
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49786v1
- PDF: https://arxiv.org/pdf/2612.49786v1
- Local PDF: pdf/2027-01-02_23_How Transformers Represent Hierarchies_ A Local-to-Global Mechanism.pdf

Large language models built on autoregressive Transformers excel at next-token prediction, but it is unclear how their internal computations capture the latent hierarchical dependencies that often underlie language. We study this question in a controlled formal-language setting based on probabilistic context-free grammars (PCFGs), where sequences are generated by a latent hierarchical process. Empirically, standard autoregressive Transformers can be trained to accurately match the grammar-induced next-token distribution. Using probing analyses, we find that Transformer hidden states contain information used by classical parsing algorithms. Moreover, this information emerges through a layer-wise progression, revealing a local-to-global mechanism: early layers accumulate local patterns, while later layers aggregate them into a compact summary for next-token prediction. Complementing these empirical findings, we provide an explicit construction of Transformers that can parse binary PCFGs with depth logarithmic in the grammar's sequence length. Surprisingly, trained Transformers in this setting exhibit prediction behavior and internal representations that closely mirror our construction. Together, our results offer a mechanistic account of how Transformers integrate hierarchical parsing with autoregressive generation, enabling them to closely approximate the grammar-induced next-token distribution.

## 24. Agreement Is Not Enough: Model-Refined Segmentation Benchmarks Can Favor the Refiner's Family

- Authors: Lian Duan, Shuchen Dong, Jingwei Duan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.836865273375434
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50800v1
- PDF: https://arxiv.org/pdf/2612.50800v1
- Local PDF: pdf/2027-01-02_24_Agreement Is Not Enough_ Model-Refined Segmentation Benchmarks Can Favor the Refiner's Family.pdf

Foundation models increasingly refine the labels of vision benchmarks. Because the refined labels agree better with careful human annotation, changes in model rankings are interpreted as corrections. We show that this inference can fail: a benchmark can move closer to careful annotation and still favor the family of the model that refined it. COCO has been repaired twice, by annotators (Sama-COCO) and with SAM (COCO-ReM), and both repairs bring its masks closer to the independently drawn masks of LVIS. Only the human repair also brings the model rankings closer. The repair with SAM eliminates all 12 ranking reversals of the original labels relative to LVIS but introduces 13 others, all in favor of SAM's relatives. With identical predictions, these models trail COCO-trained detectors by 2.8 AP on average under LVIS but lead by 1.7 AP under COCO-ReM. Pixels that the refined masks leave out, mostly in holes, at occluders and along object outlines, account for 92% of this shift. When another model refines the same labels, its own relatives gain the most. Networks without SAM weights acquire the advantage by training on SAM-refined masks, and less than half of their gain under COCO-ReM remains under LVIS. A benchmark rewards models that share its annotation convention, and refining its labels with a model can transfer this advantage from one family to another rather than remove it. Refined benchmarks should therefore name their tool, and comparisons that involve its relatives should be confirmed on independent labels.

## 25. Comprehensive evaluation of single-cell data integration benchmarking

- Authors: Niu, J., Yao, S., Gulati, C., Ding, J.
- Source: biorxiv
- Venue type: preprint
- Journal: biorxiv
- Publication status: preprint
- Publication date: 2027-01-01
- DOI: 10.64898/2026.12.21.764948
- Categories: bioinformatics
- Relevance: 2.8315476400284734
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://www.biorxiv.org/content/10.64898/2026.12.21.764948v1.full.pdf
- PDF: https://www.biorxiv.org/content/10.64898/2026.12.21.764948v1.full.pdf
- Local PDF: Not downloaded

The accessibility of single-cell technologies has led to large datasets comprising numerous samples across different technologies, conditions, and experiments. Data integration, the removal of technical (batch) effects between cells arising from differences in technologies, protocols, or experiments, has become a critical task for preventing biological structure from being obscured. Evaluation of data integration methods has been inconsistent, with benchmarks applying different metrics and datasets. Here, we comprehensively evaluate single-cell data integration benchmarking, surveying the metrics, datasets, and integration methods used for benchmarking. We analyze 72 metrics based on their performance on the integration results of 39 integration methods across 27 datasets, identifying limitations in metrics while confirming their robustness to metric parameters, resulting in eight distinct, robust metrics for rigorously assessing data integration quality. By examining dataset characteristics on benchmarking, we identify specific data integration scenarios that should be considered in benchmarking studies. We show that optimizing integration method hyperparameters can significantly improve performance. We conclude with an up-to-date and rigorous benchmark of the 39 integration methods across 16 additional datasets. These results provide practical guidance for both practitioners selecting integration methods and method developers seeking to accurately assess the performance of newly developed methods.

## 26. Tikhonov Adapters: Backpropagation-Free Adaptation of Large Language Models via Self-Distillation

- Authors: Yuan Peiwen, Zhu Changsheng, Wang Yuyi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 2.8127121093748175
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49813v1
- PDF: https://arxiv.org/pdf/2612.49813v1
- Local PDF: pdf/2027-01-02_26_Tikhonov Adapters_ Backpropagation-Free Adaptation of Large Language Models via Self-Distillation.pdf

Backpropagation makes language model adaptation far costlier than inference in memory and data. Yet many tasks admit self-distillation, where two forward passes of a frozen model yield hidden-state supervision. We propose Tikhonov adapters, lightweight layer-wise residual branches solved in closed form from forward passes alone. Without backpropagation, a single solver applies to any adaptation task expressed as hidden-state differences and keeps memory close to inference. Test performance tracks the spectral coverage of student states rather than raw token count. In context internalization, our adapters run fastest, cut peak memory by up to 63\%, and outperform gradient-based baselines on most benchmarks. In speculative decoding, Tikhonov adapters bridge training-free probes and trained drafters. Our drafter outperforms training-free baselines, uses up to $3.4\times$ less memory and $5.6\times$ less time than gradient descent.

## 27. Generative Energy-Based Models via Attractor Modeling

- Authors: William Gao, Yilun Du
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8115179980910456
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.50291v1
- PDF: https://arxiv.org/pdf/2612.50291v1
- Local PDF: pdf/2027-01-02_27_Generative Energy-Based Models via Attractor Modeling.pdf

Modern image generators using diffusion or flow matching learn a transport map from noise to data. Energy-based models (EBMs) directly learn a scalar energy function that defines a probability density. However, standard contrastive training of EBMs requires expensive equilibrium sampling and can be unstable. We propose Attractor Modeling (AM), a new formulation to train EBMs through distribution matching. At each iteration, AM samples from the model and uses a distributional objective to reshape the energy along its sampling trajectories. By matching distributions across multiple sampling horizons, AM develops fast sampling at short horizons while forming attractor basins at longer horizons. This yields a simple objective for learning a single energy landscape for image generation from noise. Our approach achieves state-of-the-art generation for EBMs with 1.59 FID on ImageNet 256x256 and supports compositional generation and sample scoring. We further demonstrate strong parameter and data efficiency, with our 8M- and 33M-parameter EBMs achieving 3.54 and 2.81 FID respectively, outperforming generative models an order of magnitude larger.

## 28. Verified and Learned State Writing for Few-Step Flow-Map Language Models

- Authors: Zhiqi Li, Yuchen Zhu, Fred Zhangzhi Peng, Duowen Chen, Molei Tao, Bo Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.8087006788441204
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49495v1
- PDF: https://arxiv.org/pdf/2612.49495v1
- Local PDF: pdf/2027-01-02_28_Verified and Learned State Writing for Few-Step Flow-Map Language Models.pdf

Continuous diffusion language models, and the flow-map models distilled from them, compute all positions of a block of tokens jointly in a continuous state. The positions are coupled in the computation of the distributions, but the endpoint of a call of the network factorizes into one distribution per position, so the token chosen at one position leaves the distribution at every other unchanged. Distilled flow-map models are used as drafters in speculative decoding of autoregressive models and as few-step generators, and both uses are limited by this endpoint: in speculative decoding, all branches of the verification tree are therefore given the same children; in reward training, the policy remains a product over positions. We introduce state writing, an approach for conditioning the calls of a flow-map model on chosen tokens. It feeds chosen tokens back into the state and resets the remaining positions to noise, and the next call conditions on them: we prove that the optimal denoiser returns the exact conditional at every position, and a released flow-map model never trained on written tokens already exhibits this conditioning. In speculative decoding, a second call that writes no token adds no accepted tokens, whereas writing the prefixes of the verification tree achieves the highest speed-up, 6.5x on Qwen3-8B, with no training and no change to the output, and 7.0x with a fine-tuned 32-token drafter. In generation, the task's reward trains which positions to write, and four-call accuracy on hard Sudoku rises from 71.8% with the tuned sampler to 82.2%, against 68.8% when the same reward trains the endpoint.

## 29. LDIS: Efficient Long-Context Training Data Synthesis via Interleaved Study

- Authors: Miao Lu, Zhiding Yu, Jose Blanchet, Oreste Villa, Yaosheng Fu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-31
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL
- Relevance: 2.806151361071895
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49969v1
- PDF: https://arxiv.org/pdf/2612.49969v1
- Local PDF: pdf/2027-01-02_29_LDIS_ Efficient Long-Context Training Data Synthesis via Interleaved Study.pdf

Long-context modeling enables large language models to process complete documents, code repositories, and extended interaction histories. However, natural text provides sparse supervision for long-range dependencies, while recent hybrid models further face additional constraints from finite memory capacity. We propose Long-context training Data synthesis via Interleaved Study (LDIS): A teacher generates question--answer (QA) pairs from growing document prefixes, which we then interleave with source text at the corresponding positions. This adds answer targets across the sequence that depend on earlier content, encouraging the recurrent layers to retain and use earlier information. We normalize document and answer losses separately to prevent document tokens from diluting answer supervision. Under matched student training token budgets, LDIS improves long-context performance across model sizes and teacher sources on two tasks: (i) adapting full attention to sliding-window attention, (ii) long context extension, while it largely maintains general capability. Ablations support interleaving and the loss design. We also demonstrate a self-improvement loop without external teacher, using a model trained on unaugmented text to supervise a new student initialized from the same base checkpoint.

## 30. Physics Shaped by Loss: Learning and Using Physical Representations under Flow Matching and Noise Prediction

- Authors: Aaron Shah, Asad Khan, Rohan Kanti, Anoop Rehman, Arpan Bhattacharya, Mahbod Sabbaghi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.7925365275807867
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.49493v1
- PDF: https://arxiv.org/pdf/2612.49493v1
- Local PDF: pdf/2027-01-02_30_Physics Shaped by Loss_ Learning and Using Physical Representations under Flow Matching and Noise Prediction.pdf

Video generators learn internal representations of the physical world without explicit supervision on physical quantities, yet how training signals influence the acquisition and downstream use of this physical knowledge remains poorly understood. We present, to our knowledge, the first controlled interpretability study comparing how noise-prediction diffusion and linear flow matching shape physical scene representations and their use in video generation. Across tested settings and readouts, flow matching learns more faithful scene history, supporting more accurate position and motion estimates. We identify the prediction target and its interaction with loss weighting as causes of this advantage. Flow matching generates more accurate trajectories and improves more consistently with training by learning better scene representations and using them more effectively. Under linear flow matching, causal interventions show that transformers benefit more from better scene representations and U-Nets from learning to use them more effectively.
