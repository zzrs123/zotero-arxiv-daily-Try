# Paper Daily Reading - 2026-12-14

## 1. UFST: Uncertainty-Guided View Fusion via Evidential Routing for Spatial Domain Identification

- Authors: Yunhua Jia, Jixuan Peng, Ying Cao, Weiran Cai
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: q-bio.GN, cs.LG, eess.IV
- Relevance: 3.403555693746524
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18600v1
- PDF: https://arxiv.org/pdf/2612.18600v1
- Local PDF: pdf/2026-12-14_01_UFST_ Uncertainty-Guided View Fusion via Evidential Routing for Spatial Domain Identification.pdf

Spatial domain identification is a fundamental task in spatial transcriptomics, requiring effective integration of spatial and transcriptomic information. However, the reliability of these two sources varies across spots: spatial relationships may become misleading near tissue boundaries, whereas expression information can be degraded by sparsity and noise. We propose UFST, an uncertainty-guided view fusion framework based on evidential routing, which formulates spatial--expression integration as a spot-wise reliability decision. UFST estimates Dirichlet opinions for the spatial and expression representations and uses spatial uncertainty to modulate the contribution of expression information for each spot. When neither view provides reliable evidence, we preserve the resulting uncertainty through Targeted Universum Generation (TUG), which identifies potentially ambiguous boundary neighborhoods and regularizes their intermediate representations toward an uninformative Dirichlet opinion. This yields a unified route-or-abstain mechanism: spatial uncertainty guides adaptive fusion, whereas joint uncertainty triggers low-evidence supervision for unresolved boundary ambiguity. Experiments on 13 tissue sections from four public benchmarks show that UFST consistently outperforms strong baselines, improving the average ARI over the strongest competing method by 7.76 percentage points, together with consistent gains in NMI and ACC.

## 2. Multiscale Graph-Spectral Kernel Learning for Small-Sample Multimodal Alzheimer's Disease Classification

- Authors: Aidan Chen, Chee-Ming Ting, Junn Yong Loo, Fuad Noman
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: eess.SP, cs.LG, eess.IV
- Relevance: 3.2467163079038075
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18662v1
- PDF: https://arxiv.org/pdf/2612.18662v1
- Local PDF: pdf/2026-12-14_02_Multiscale Graph-Spectral Kernel Learning for Small-Sample Multimodal Alzheimer's Disease Classification.pdf

Gray-matter (GM) and fractional-anisotropy (FA) MRI provide complementary structural information for Alzheimer's disease (AD) classification, yet identifying informative anatomical scales and cross-modal interactions remains challenging in small cohorts. Existing multimodal, graph-based, and Bayesian approaches address multiscale representation, anatomical structure, and relevance learning largely separately. We propose AG-SMKL, an Atlas-Graph Spectral Multiple Kernel Learning framework that represents regional GM and FA on a shared atlas graph, decomposes them into raw, smooth, and residual signals at multiple heat-diffusion scales, constructs unimodal and scale-matched cross-modal kernels, and learns their relevance through Gaussian-process evidence using the full training fold. On OASIS-3 (N = 244), AG-SMKL achieves 82.4% accuracy and 0.891 AUC, the highest mean performance on both metrics among the evaluated methods. Ablations show that evidence-based kernel weighting improves accuracy by approximately 5.7 percentage points over uniform kernel averaging, while the learned relevances consistently concentrate on the coarsest-scale GM residual, highlighting the importance of suppressing broad subject-level variation.

## 3. Semantic Decision Models Fused with Crystal Graphs for Materials Property Prediction

- Authors: Hiuyu Ting, Zhilong Song, Lixue Cheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-07
- DOI: Unavailable
- Categories: cond-mat.mtrl-sci, cs.AI
- Relevance: 3.2286602812580063
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.11173v1
- PDF: https://arxiv.org/pdf/2612.11173v1
- Local PDF: pdf/2026-12-14_03_Semantic Decision Models Fused with Crystal Graphs for Materials Property Prediction.pdf

Accelerating materials discovery requires fast classifiers that combine broad chemical intuition with 3D structural awareness and trustworthy uncertainty estimates. Multimodal and generative large language models (LLMs) bring transferable chemical knowledge, yet they are costly to train, slow to decode, and unreliable when class probabilities must be extracted from free text. Here, we evaluate compact (0.6B-4B) decision models, which bypass text generation to output class probabilities directly, and fuse them with 3D crystal graph neural networks (GNNs). Standalone decision models rival specialized predictors and similarly sized generative LLMs across experimental and crystal benchmarks, while scaling from 2B down to 0.6B parameters cuts median inference latency by ~38% and single-GPU fine-tuning time by 27-38%. With 3D structures, lightweight fusion of frozen language and geometric representations surpasses both standalone baselines in accuracy and area under the receiver operating characteristic curve (AUROC) across all six task-model combinations. It also improves temperature-calibrated probability quality, lowering negative log-likelihood by up to 12% and Brier score by up to 13% over text alone. Prioritizing the 80% most confident band-gap candidates cuts misclassifications by 27-28% relative to standalone models. More broadly, these findings challenge the default reliance on generative LLMs for scientific screening, establishing compact, non-generative multimodal fusion as a fast, trustworthy blueprint for resource-efficient materials discovery.

## 4. HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering

- Authors: João Viterbo Vieira, José P. Carvalho, A. Pedro Aguiar
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 3.203978877255756
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.19018v1
- PDF: https://arxiv.org/pdf/2612.19018v1
- Local PDF: pdf/2026-12-14_04_HarnessKG_ Evolving Hypergraph Memory for LLM Context Engineering.pdf

Large language models (LLMs) have demonstrated remarkable capabilities, but continue to exhibit structural limitations. They do not inherently learn continuously or maintain persistent memory, and their reasoning can be limited and difficult to audit. The performance of LLM-based systems depends both on model weights and on their harness, the set of mechanisms that determines what information is stored, retrieved, and presented to the model. Context engineering seeks to optimize these inputs at inference time, but harness design still depends heavily on manual decisions. We introduce HarnessKG, a method that improves an LLM's performance by evolving its external memory, structured as a knowledge hypergraph. The system uses an evolutionary loop in which memory candidates are modified, evaluated by the model itself on validation data, and selected only when there is empirical evidence that the change improves performance. In this way, the structure and content of memory themselves become objects of search and optimization. Across medical, chemical, and legal benchmarks, HarnessKG improves accuracy over prompting the frozen model without memory. It achieves the highest observed accuracy on each benchmark among the retrieval methods evaluated and the highest average accuracy among the harness optimization methods evaluated under a shared protocol. The selected knowledge hypergraphs also improve a second frozen model's average accuracy when transferred unchanged. These findings show that task knowledge acquired through experience can be inspected and reused across models.

## 5. MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation

- Authors: Xi Fang, Chaozheng Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.AI, cs.CV
- Relevance: 3.1780445410546134
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18167v1
- PDF: https://arxiv.org/pdf/2612.18167v1
- Local PDF: pdf/2026-12-14_05_MolParser-2-Evolving_ A Self-Evolving OCSR System without Human Annotation.pdf

The growing use of AI agents in scientific literature analysis increases the need for optical chemical structure recognition (OCSR) that reliably converts molecular diagrams into machine-readable representations. MolParser has enabled large-scale, low-cost, and accurate end-to-end recognition of chemical structures in real-world literature, while E-SMILES has broadened the range of representable molecules and Markush structures. Nevertheless, substantial challenges remain at the boundaries of both representation and recognition. Complex stereochemical configurations often require interpretation beyond local atom--bond extraction, and intricate Markush structures can exceed the expressive capacity of existing representations. These cases also make training data increasingly difficult to annotate because conventional chemical drawing tools impose representational constraints, and tracing a source diagram does not necessarily recover its intended stereochemistry. We present MolParser-2-Evolving (abbreviated as MolParser-2-Evo), a self-evolving OCSR system that jointly advances molecular representation, training data, and recognition without additional human annotation. The system uses large-scale inference over scientific literature to identify challenging cases, guiding the evolution of E-SMILES and the iterative refinement of training data and models. This coupled process expands the space of encodable structures while improving recognition within it. MolParser-2-Evo aims to reduce reliance on manual annotation and drawing-tool development while advancing OCSR for complex stereochemical and Markush structures. API usage is documented on https://github.com/dptech-corp/MolParser#commercial-api.

## 6. CoreEnt: Semantic Coreset Construction for Entity Summarization in Knowledge Graphs

- Authors: Sohel Aman Khan, Raghava Mutharaju, Supratim Shit
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.114619090018066
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18838v1
- PDF: https://arxiv.org/pdf/2612.18838v1
- Local PDF: pdf/2026-12-14_06_CoreEnt_ Semantic Coreset Construction for Entity Summarization in Knowledge Graphs.pdf

Knowledge graphs consist of many connected facts related to entities from the real world. It is hard to find the most appropriate facts about entities. Current approaches to the entity summarization task evaluate each possible fact independently, without taking into consideration semantic relationships between selected facts and generate fact-redundant summaries. We present CoreEnt, a novel entity summarization approach based on coreset construction techniques, which represents the summarization process as an optimization task of finding a subset of relevant facts. The method learns fact representations with respect to an entity that account for the saliency, informativeness, and complementarity of the facts. To unify the three different semantic views, we propose using Bhattacharyya Distance for fusing them into one unified space. CoreEnt employs a joint loss function based on contrastive learning and semantic fusion for training the model. Finally, CoreEnt uses a coreset construction approach for finding a compact fact summary according to the obtained semantic representations. Experimental results on benchmark datasets demonstrate that CoreEnt generates compact, informative, and semantically coherent entity summaries.

## 7. IIT Patna at "ICDAR 2026 Competition on Information Extraction from Atomic Layer Deposition/Etching (ALD/E) Scientific Figures"

- Authors: Soumyajyoti Mohanta, Shresth Kasyap, Sasmit Shashwat, Aditya Sharma, Harsh Raj, Shobhit Raj, Neha Reddy Sabbidi, Ishika Gupta, Neetish Kumar, Utsav Kumar Nareti, Saba Akram, Kumari Priya, Bibek Das, Chandranath Adak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.0576431109081046
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17751v1
- PDF: https://arxiv.org/pdf/2612.17751v1
- Local PDF: pdf/2026-12-14_07_IIT Patna at _ICDAR 2026 Competition on Information Extraction from Atomic Layer Deposition_Etching (ALD_E) Scientific F.pdf

Scientific publications in materials science rely extensively on compound figures composed of diverse sub-figure panels to communicate experimental data. Automated classification of these individual panels into a structured, domain-specific taxonomy is a foundational prerequisite for downstream scholarly document understanding tasks, including structured data extraction, knowledge graph population, and scientific visual question answering. This paper presents a unified comparative study of three vision-language methodologies for Task 1 (Classification) of the Sci-ImageMiner Competition at ICDAR 2026, focusing on Atomic Layer Deposition and Etching (ALD/E) literature. We investigate two distinct paradigms: a discriminative framework that fuses visual embeddings with figure-caption text embeddings via a learnable gating mechanism;and two generative conditional text generation frameworksthat adapt the VLMs. Within the generative paradigm, we compare a streamlined, purely visual taxonomy-prompting approach against a diagnostic-driven approach that takes panel-level caption text in the prompt. On the official evaluation test set, the discriminative framework achieves a micro F1 score of 0.72 the caption-guided generative framework achieves a micro F1 score of 0.73, and the taxonomy-prompted generative framework achieves a micro F1 score of 0.77.

## 8. Group-wise Geometric Guidance for RFdiffusion

- Authors: Xingyuan Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.031690407891225
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17854v1
- PDF: https://arxiv.org/pdf/2612.17854v1
- Local PDF: pdf/2026-12-14_08_Group-wise Geometric Guidance for RFdiffusion.pdf

A binder designed for one receptor can clash with a close homolog. We introduce group-wise geometric guidance, an inference-time method that lets several receptors steer a single RFdiffusion trajectory without retraining. One parent receptor conditions the network, and a smooth maximum over aligned receptors directs backbone updates toward the least compatible surfaces. Adding a receptor requires no additional denoiser call. In a shifted-target control, the smooth maximum lowered auxiliary loss in all four matched seeds, compared with one of four for averaging. In a matched run with BIN1, BIN2 and BIN3, worst auxiliary loss fell by 26.1% while parent loss rose by 0.18621. We then evaluated one shared sequence in each of nine groups of BAR-domain homologs. AlphaFold3 predictions met all three confidence criteria for 34 of 37 target states (91.9%). In seven groups, a single sequence met the criteria across every homolog tested.

## 9. RAGNMP: Leveraging Elimination Tree to Accelerate RAG with Near-Memory Processing

- Authors: Dan Chen, Huize Li, Zhaoying Li, Huiying Lan, Xiang Liu, Zerui Li, Dan Wu, Bin Gao, Tulika Mitra
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-09-14
- DOI: Unavailable
- Categories: cs.DB, cs.AI
- Relevance: 3.0073050887454906
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17376v1
- PDF: https://arxiv.org/pdf/2612.17376v1
- Local PDF: pdf/2026-12-14_09_RAGNMP_ Leveraging Elimination Tree to Accelerate RAG with Near-Memory Processing.pdf

Retrieval-Augmented Generation (RAG) enhances Large Language Models (LLMs) by integrating information retrieval from knowledge databases, significantly improving the generated results' accuracy, relevance, and contextual richness. An in-depth analysis of RAG reveals that its diverse operations are primarily constrained by memory bottlenecks. The diversity and continual evolution of RAG algorithms further increase system design complexity. In this paper, we introduce RAGNMP, a general-purpose Near-Memory Processing (NMP) accelerator designed for RAG. Specifically, we first propose an enhanced and quantified elimination tree variant that simultaneously explores data placement, task parallelism, and pipelining to better support RAG workloads on NMP architectures. It also remains adaptable to algorithm changes in RAG. We further propose a general-purpose NMP architecture with a flexible processing unit that efficiently supports diverse memory-bound operations in RAG. Experimental results show that RAGNMP outperforms the state-of-the-art RAG system and accelerator.

## 10. ProtoQPM: General, Backbone-Aligned Prototypes for Globally Interpretable Image Classification

- Authors: Robert Zimmermann, Thomas Norrenbrock, Bodo Rosenhahn
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.LG
- Relevance: 2.967286607543007
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18322v1
- PDF: https://arxiv.org/pdf/2612.18322v1
- Local PDF: pdf/2026-12-14_10_ProtoQPM_ General, Backbone-Aligned Prototypes for Globally Interpretable Image Classification.pdf

Vision foundation models, such as the DINO family, are strong feature extractors, yet simple classifiers built on top of them remain hard to interpret. Prototype-based classifiers offer a path to interpretability, but they often lack general prototypes, needing an impractically large number to reach state-of-the-art performance. We present ProtoQPM, a globally interpretable image classifier with general prototypes built on top of strictly frozen backbones. ProtoQPM (i) grounds every prototype in a real training patch; (ii) learns few broadly shared prototypes, enabling global interpretability via contrastive class representations; and (iii) keeps the interpretable adapter aligned with the frozen backbone through similarity conservation. Applied across a variety of vision foundation models on four fine-grained benchmarks and large-scale ImageNet-1k, ProtoQPM reaches accuracy competitive with prior interpretable prototype classifiers while using far fewer, general, fully grounded prototypes that enable global interpretability via class comparison, the first model to unite global interpretability with reasoning by prototype similarity. Relative to the prototype-free sparse decision layer adapter it builds on, ProtoQPM adds real-patch grounding and achieves backbone alignment markedly stronger than that adapter's and than that of the competing prototype classifiers that adapt the representation.

## 11. Language Models Demand New Computer Science

- Authors: Chang Yang, Xinrun Wang, Shuxin Li, Qinggang Zhang, Huachi Zhou, Zhuoyi Lin, Bo Li, Xiao Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-27
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.9431598484230994
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17472v1
- PDF: https://arxiv.org/pdf/2612.17472v1
- Local PDF: pdf/2026-12-14_11_Language Models Demand New Computer Science.pdf

The emergence of large language models (LMs) as versatile problem-solving systems marks a paradigm shift comparable to the advent of digital computers. Traditional computer science provides theoretical foundations for understanding computational processes through complexity theory, algorithms, and formal methods, this position paper argues that language models require their own distinct theoretical framework, termed as Computer Science of Language Models (CSLM). We identify seven fundamental differences between traditional computing and language model: 1) the propose-solve-verify triad versus the solving-verifying dichotomy, 2) token-based rather than operation-based computation, 3) probabilistic reliability with hallucinations rather than deterministic correctness, 4) native multimodal understanding beyond pixel-level processing, 5) general-purpose capabilities versus problem-specific algorithms, 6) essential two-stage training-inference processes, and 7) inherent knowledge. We argue these differences necessitate new theoretical frameworks, complexity measures, and evaluation methodologies. Then, we define the token complexity as the core concept in CSLM, treating the tokenizer as part of the system, and discuss connections to existing research in scaling laws, memory systems, tool use, and fine-tuning, while identifying critical open questions about LM-complete problems, reliability bounds, emergence phenomena, and multimodal complexity. Drawing parallels to complexity theory's 50-year development, we present a 5-year research roadmap (2026-2030) to build the CSLM for transforming LM development from empirical scaling to principled engineering with rigorous theory and our understanding about the problems, LMs and their relationships.

## 12. Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures

- Authors: Alex Souza Carvalho, Alessandro S. Nascimento
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.LG, q-bio.BM
- Relevance: 2.9334922585871714
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17576v1
- PDF: https://arxiv.org/pdf/2612.17576v1
- Local PDF: pdf/2026-12-14_12_Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures.pdf

Diffusion models have emerged as central pillars in structural biology and computational chemistry, underpinning state-of-the-art pipelines for \emph{de novo} 3D molecular design and structure-based generative modeling. While many generative systems rely on $SE(3)$-equivariant graph neural networks for molecular generation, recent Latent Diffusion Model (LDM) architectures have demonstrated that unconstrained, Transformer-based networks operating over continuous latent spaces can achieve competitive generative performance. Such two-stage frameworks typically pair a high-capacity Variational Autoencoder (VAE) with an accompanying Diffusion Transformer (DiT). Drawing inspiration from the paradigm of Small Language Models (SLMs), rooted in targeted parameter reduction to yield competitive representational capability at lower computational cost, we investigate the parameter and dimensional ablation of the open LDM molecular generator All-atom Diffusion Transformer (ADiT). We construct a controlled hierarchy of ablated VAE configurations, reducing model depth, hidden dimensions, and continuous latent channel bottlenecks down to compact variants of 6.5M and 1.65M parameters. When evaluated on QM9 small molecules and MP20 crystals, our results reveal that an $8\times$ parameter reduction in the VAE backbone (6.5M parameters) preserves near-perfect reconstruction and achieves downstream crystal generation validity virtually identical to that of the 51M-parameter baseline. In conclusion, we show that even shallow transformer-based VAE models are highly efficient at three-dimensional molecular representation, enabling fast and lightweight molecular generative pipelines.

## 13. LedgerSVG: Requirement-Ledger Evaluation for Broad-Coverage SVG Generation and Stateful Editing

- Authors: Minrui Huang, Miuyi Chan, Jiaxin Li, Zhimeng Zhang, Haiyang Sun, Wenyou Yi, Hao Chen, Zhou Zhao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.AI, cs.CV
- Relevance: 2.9221483126908354
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18432v1
- PDF: https://arxiv.org/pdf/2612.18432v1
- Local PDF: pdf/2026-12-14_13_LedgerSVG_ Requirement-Ledger Evaluation for Broad-Coverage SVG Generation and Stateful Editing.pdf

Multimodal large language models can generate Scalable Vector Graphics (SVG) from text or images and edit existing designs. In real design work, however, each new instruction must be applied without breaking the existing design or the requests made before it. Current SVG benchmarks focus on icons and single-turn tasks, and their similarity metrics and holistic scores can obscure unmet requirements. It therefore remains unclear whether models can satisfy new requests while preserving earlier ones. To fill this gap, we present LedgerSVG, a benchmark of 168 source designs from six families and 600 test tasks with 2,840 atomic goals over five task cells, including sequential editing on the model's own outputs. Scoring follows a requirement ledger that accepts a submission only when it meets every current goal and keeps every previously met requirement still in force. For affordable evaluation, we distill our human-validated teacher judge into a 4B student for single-request tasks. Across 20 methods, we find that even the strongest frontier models fail a large share of requests, open-weight models up to 31B parameters lag far behind, and few sequential-editing trajectories pass every step. Moreover, self-revision often breaks already accepted drafts. As a proof of concept, we use the student as the reward for reinforcement learning under teacher audits, which yields a small gain on Qwen3.8-27B. By constructing this requirement-grounded benchmark, we provide a testbed for evaluating and improving how SVG models follow instructions while preserving existing designs. Code, data, and the 4B student judge will be released upon acceptance.

## 14. Who Said What? Decomposing Modality Information in Multimodal Chain of Thought

- Authors: Chao Gao, Chaohui Guo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-09-26
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 2.917301576024194
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17452v1
- PDF: https://arxiv.org/pdf/2612.17452v1
- Local PDF: pdf/2026-12-14_14_Who Said What_ Decomposing Modality Information in Multimodal Chain of Thought.pdf

Multimodal large language models (MLLMs) exhibit strong reasoning capabilities, yet the relationship between their internal reasoning processes and explicit chains of thought remains unclear. In particular, it is difficult to determine whether a model's verbalized reasoning about a modality reflects genuine dependence on information from that modality. To address this gap, we introduce a Partial Information Decomposition (PID) framework for characterizing the reasoning information spectrum of MLLMs. At each reasoning step, we decompose multimodal information into redundant, unique, and synergistic components, enabling a quantitative assessment of the faithfulness between explicit reasoning and actual information dependence. This yields an architecture-agnostic, step-wise analysis of multimodal information dynamics. Our framework investigates (i) whether explicit chains of thought faithfully reflect dynamic modality dependence, and (ii) how unique, redundant, and synergistic information evolve to drive subsequent reasoning. By extending PID from final predictions to step-wise generation, we provide a dynamic view of how multimodal information is used, transformed, and integrated throughout reasoning.

## 15. FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels

- Authors: Hongyang He, Xinyuan Song, Daizong Liu, Victor Sanchez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.9148685763864335
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18687v1
- PDF: https://arxiv.org/pdf/2612.18687v1
- Local PDF: pdf/2026-12-14_15_FluxLoRA_ Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels.pdf

Pseudo-label errors can affect both the values and the subspaces of low-rank updates of vision foundation models in semi-supervised learning. To alleviate this, we propose FluxLoRA, which treats per-sample gradients as a matrix-valued field in the compact adaptation core. A feature graph and labeled gradient anchors guide nonlinear diffusion, while a separate reliability gate attenuates the residual directions that change the adaptation subspaces. The resulting update is evolved on a low-rank matrix manifold. We establish conditional properties of the diffusion solution and instantaneous residual control, without assuming recovery of clean gradients. We evaluate FluxLoRA on six VTAB tasks with two label budgets each, as well as CIFAR-10 and CIFAR-100 under limited-label settings. On VTAB, the reported V-PET integrations reach average accuracies of 67.1\% with CLIP and 69.4\% with DINOv3, exceeding the strongest baseline averages in our comparison by 6.1 and 4.8 percentage points, respectively. FluxLoRA also improves accuracy on standard image classification benchmarks, including CIFAR-10 and CIFAR-100.

## 16. Linking Biological Spatial Progression to Time to Dementia in Alzheimer's Disease

- Authors: David Calhas, Sara Calhas, Petroula Proitsi, Aleksander Sadikov
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG, q-bio.QM
- Relevance: 2.9092095674607616
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18360v1
- PDF: https://arxiv.org/pdf/2612.18360v1
- Local PDF: pdf/2026-12-14_16_Linking Biological Spatial Progression to Time to Dementia in Alzheimer's Disease.pdf

Amyloid (A$β$) and misfolded tau (Tau) proteins spread through the brain's anatomical connections and drive the atrophy and clinical decline of Alzheimer's disease. Recently developed network models reproduce this spreading, but do not predict when a patient will progress to dementia. We jointly model regional A$β$ and Tau dynamics, MRI-derived brain atrophy, and time to dementia using a graph-based ordinary differential equation framework initialised from baseline PET measurements. The model matches regional Cox baselines in ADNI and transfers to NACC without refitting, and its hazard recovers a Braak-like Tau and default-mode A$β$ topography. The anatomical graph is marginally better than random edge swaps, and patient-specific rates are equivalent to the population model. Overall, these results suggest that the risk of dementia is already encoded in the spatial pattern of pathology at the first scan, and that simulating its biology makes this risk interpretable, specifically identifying regional trajectories and risk maps, at no cost in predictive accuracy. Code is available at github.com/DCalhas/survival_graph_diffusion.

## 17. Deep Learning and Causal Inference in Preclinical Drug Discovery: From Prediction to Causal Evidence

- Authors: Siddhesh Kulkarni, Carter Allen, Miles Xi, Leon Shi, Yushi Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: stat.ME, cs.AI, cs.LG, math.ST, stat.ML
- Relevance: 2.9075116285749014
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17861v1
- PDF: https://arxiv.org/pdf/2612.17861v1
- Local PDF: pdf/2026-12-14_17_Deep Learning and Causal Inference in Preclinical Drug Discovery_ From Prediction to Causal Evidence.pdf

Introduction: Deep learning is increasingly used in preclinical research, yet predicting a phenotype, forecasting a perturbation response, estimating an intervention effect, and identifying a biological mechanism are distinct scientific tasks.
  Areas covered: This critical narrative review introduces causal inference concepts and examines deep learning, causal representations, single-cell perturbation experiments, dose-response modeling, and biological knowledge graphs. An illustrative purposive assessment of eight studies and methodological benchmarks informs an estimand-first framework linking scientific questions, experimental design, identification assumptions, model comparisons, and validation. The evidence sample is not a systematic literature search or a validated scoring instrument.
  Expert opinion: Deep learning can support nonlinear modeling and prediction across biological contexts, but predictive performance does not establish causal identification. Model choice should depend on the intended experimental decision, credible alternatives, and evidence appropriate to the claim. Independent biological validation, uncertainty assessment, and prospective comparisons of model-guided interventions are priorities for translating predictive advances into reliable preclinical decisions.

## 18. Two-Stage Manifold Condensation and Re-Expansion: A Geometric Account of Emergence in Pre-Training

- Authors: Mingming Hu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9061453135494695
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17911v1
- PDF: https://arxiv.org/pdf/2612.17911v1
- Local PDF: pdf/2026-12-14_18_Two-Stage Manifold Condensation and Re-Expansion_ A Geometric Account of Emergence in Pre-Training.pdf

Pre-training loss in large language models improves smoothly with parameter count and data according to empirical scaling laws. However, downstream capabilities such as in-context learning often exhibit sharp scale thresholds, fueling debate over whether emergence reflects genuine internal restructuring or merely metric nonlinearity. We track representation geometry across six pure non-deduped Pythia models spanning a 100-fold parameter range from 70M to 6.9B and replicate our analysis on an independent pre-training family, AI2 OLMo-1B trained to 3.05 trillion Dolma tokens. We show that pre-training unfolds through two universal geometric stages: a top-down early condensation wave in which all scales collapse into a shared low-dimensional floor, followed by a scale-gated late-layer re-expansion. Small models remain frozen at the condensation floor and never acquire 3-shot in-context learning, whereas larger models re-expand in tight linear correspondence with emergent in-context learning ($R^2 = 0.984$) and standard HellaSwag accuracy ($R^2 = 0.974$). Fixed-width depth controls, matched-loss comparisons, effective-rank cross-checks, and OLMo-1B replication on HellaSwag and ARC-Easy confirm that two-stage manifold geometry underlies emergent scaling.

## 19. DADR: Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models

- Authors: Yixia Yu, Qingyue Zhu, Shengjie Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.9014539662245893
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18366v1
- PDF: https://arxiv.org/pdf/2612.18366v1
- Local PDF: pdf/2026-12-14_19_DADR_ Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models.pdf

Masked diffusion language models write in parallel: each forward pass predicts every masked position, and the decoder chooses which predictions to commit. Positions committed in the same pass are sampled independently, so this choice controls how much of the model's joint distribution is lost. Most published decoders commit the most confident positions and were developed for greedy reasoning. When tokens are sampled for open-ended text on LLaDA-8B without semi-autoregressive blocks, top-k and threshold confidence decoders fall into repetition loops in 92-96% of outputs. We propose DADR, a training-free decoder with two stages. A dependence-aware draft (DAD) builds each pass's commit set greedily under a pairwise cost model in which dependence falls with distance and grows with the entropy of both positions; the model is fitted once to counterfactual measurements on a small masked diffusion model and reused unchanged. Spaced revision then redraws every 12th token from a single forward pass, approximating a sweep of single-site Gibbs sampling with 12 passes instead of 768. Because MAUVE does not separate the strongest decoders in this setting, our primary measure is a blind pairwise LLM judge, with each comparison and its decision criterion recorded before decoding. On LLaDA-8B-Base continuation with 96 forward passes, the judge prefers DADR to each of seven baselines that avoid the collapse in 83-92% of pairs (120 pairs per comparison; the preference holds on each of three seeds), at matched wall-clock time. Human text and a same-size autoregressive model are still preferred to DADR, and on greedy math reasoning confidence-based decoders remain far better.

## 20. Inferring cell-cell signaling interaction by integrating spatiotemporal dynamics of gene expression and cell morphology

- Authors: Yixuan Chen, Hongli Wang, Guoye Guan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: q-bio.QM, q-bio.CB, q-bio.GN
- Relevance: 2.8877366510780442
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18157v1
- PDF: https://arxiv.org/pdf/2612.18157v1
- Local PDF: pdf/2026-12-14_20_Inferring cell-cell signaling interaction by integrating spatiotemporal dynamics of gene expression and cell morphology.pdf

Intercellular signal transduction, where ligands bind to receptors to trigger cellular responses, is a crucial regulatory mechanism for a wide range of physiological processes. However, constrained by the molecular complexity and technological difficulties, it remains challenging to systematically resolve ligand-receptor cell pairs and link them to downstream physiological events. Here, we developed a data-driven computational framework integrating single-cell gene expression profiles, spatial constraints, and three-dimensional cell morphology to systematically infer cell-cell signaling events. Illustrated with Wnt signaling during Caenorhabditis elegans embryogenesis, 126 putative signaling pairs involving 29 candidate receptor cells are identified. Fluorescent reporter profiles covering 412 genes and a single-cell transcriptomic dataset covering over 20,000 genes provide complementary evidence of daughter-cell expression divergence. Candidate signaling pairs were associated with several developmental processes, including bilateral symmetry among embryonic progenitors of larval Wnt-responsive cells, apoptotic fate divergence with putative engulfment by sister or cousin cells, and successive signaling events during coelomocyte specification. By integrating molecular profiling, lineage tracing, and spatial morphodynamics, this framework not only provides testable targets for the experimental verification of signal sources, but also offers an extensive approach for systematically inferring signaling networks in other multicellular systems.

## 21. Stein-Bregman Transport: A Unified Theory of Diffusion, Inductive Moment Matching and Drifting

- Authors: Rui Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 2.8745637181029475
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18959v1
- PDF: https://arxiv.org/pdf/2612.18959v1
- Local PDF: pdf/2026-12-14_21_Stein-Bregman Transport_ A Unified Theory of Diffusion, Inductive Moment Matching and Drifting.pdf

Diffusion models, inductive moment matching (IMM), and drifting models train generators that take many steps, a few steps, or one step. We formulate a Stein-Bregman transport family with three coordinates: the inductive horizon $γ$, the density-power exponent $α\in[0,1]$ spanning maximum mean discrepancy ($α=0$) to smoothed Kullback-Leibler divergence ($α=1$), and the field evaluation law. Forward and reverse Stein identities show that raw-sample evaluation folds an order-$k^\ast$ hidden mismatch into a degree-at-most-one field of size $σ^{-2\lfloor k^\ast/2\rfloor}$, whereas noise injection yields exact Wasserstein gradient flows for every $α$. Exact Gaussian and asymptotic Laplacian weight-collapse laws impose a $d^{-\lfloor k^\ast/2\rfloor}$ fixed-state local-SNR barrier across exponents, horizons, subspaces, and multi-step averages, while aligned encoders can reduce this order via Hermite projection. The squared Wasserstein error $W_2^2$ of coupled regression scales between $γ^4$ and $γ^2$, and restart sampling stabilizes errors when step gains contract. These results motivate Wiener Bregman-Stein (WBS) transport. Matched neural benchmarks across all five paradigms (2D, high-dimensional hidden structure, and $16\times16$ digits) verify horizon, encoder-collapse, and restart predictions. On CIFAR-10, the calibrated feature-space update reaches one-step FID 18.3 at $α=1$, compared with 28.9 for legacy drifting in a separate campaign; a matched control shows a precision-recall trade-off when the exponent is lowered to $α=0.5$.

## 22. Evaluating Parallelism Strategies in LLM Inference via Performance Modeling and Benchmarking

- Authors: Prajwal Singhania, Emir Gencer, Abhinav Bhatele
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.DC, cs.AI
- Relevance: 2.856819472422215
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17570v1
- PDF: https://arxiv.org/pdf/2612.17570v1
- Local PDF: pdf/2026-12-14_22_Evaluating Parallelism Strategies in LLM Inference via Performance Modeling and Benchmarking.pdf

Large language models (LLMs) are increasingly important for agentic and scientific computing workflows. With large open-weight models exceeding the aggregate HBM capacity of a single GPU-based node, inference deployments often span multiple nodes over heterogeneous interconnects. Choosing the appropriate parallelization strategy is crucial for efficient hardware utilization and optimal performance. However, this is challenging because the configuration space grows combinatorially and the compute, memory, and communication bottlenecks vary across inference phases, workloads, and model architectures. Consequently, multi-node inference performance remains poorly characterized on current-generation HPC systems. Our work addresses this gap by conducting a large-scale empirical study of multi-node LLM inference on two TOP500 supercomputers. Using vLLM, we evaluate combinations of tensor, pipeline, data, and expert parallelism for dense and mixture-of-experts models across a range of workloads. We develop a performance model based on KV-cache capacity and communication costs to explain the empirical trends. The results reveal the key throughput and latency bottlenecks, which we distill into observations that guide HPC and ML researchers deploying LLM inference.

## 23. Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles

- Authors: Tristan Melfi, Irina Espejo Morales, Alan Chen, Alisha N. Jones
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8460842306903333
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17689v1
- PDF: https://arxiv.org/pdf/2612.17689v1
- Local PDF: pdf/2026-12-14_23_Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles.pdf

Accurate 3D RNA structural models are vital for understanding biological function and designing RNA-targeting therapeutics. However, traditional biophysical approaches such as X-ray crystallography, NMR, and cryo-EM remain technically challenging and time-consuming, leaving the Protein Data Bank (PDB) with ~2,000 RNA structures compared to nearly 200,000 proteins. This severe data scarcity renders direct, end-to-end deep learning models (such as AlphaFold) ineffective for RNA. While high-throughput 2D chemical probing experiments offer an accessible alternative by measuring local nucleotide flexibility, their use has traditionally been restricted to informing 2D secondary structure prediction. Given the hierarchical nature of RNA, with primary sequence determining 2D structure and 2D structure governing 3D folds, it seems plausible that RNA 3D structures could be modeled from 2D chemical probing data. Here, we demonstrate that an autonomous AI agent, powered by a frozen Large Language Model (LLM), can bridge this gap by directly translating 2D chemical reactivity profiles into 3D distance restraints for tertiary structure reconstruction. Equipped with domain-specific tools for quantifying base flexibility, deriving distance restraints, and iteratively validating structures, our agent autonomously orchestrates the multi-step reasoning required to fold an RNA in 3D space. On a dataset of 148 RNAs, the agent generated structures as close as 3.18Å to a target PDB structure by heavy-atom RMSD, validating 2D probing as a robust proxy for 3D modeling while compressing nearly three years of manual heuristic engineering into three months of autonomous development. These results establish a novel paradigm for RNA structure determination and demonstrate that reframing biophysical modeling as an LLM-guided constrained search can unlock entirely new methods from accessible experimental data.

## 24. SROT: Semi-Relaxed Optimal Transport for Targeted Instruction Data Selection

- Authors: Chengshuo Du, Meizhi Yu, Wenxuan Zhong, Ping Ma, Cheng Meng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8337688786126796
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18543v1
- PDF: https://arxiv.org/pdf/2612.18543v1
- Local PDF: pdf/2026-12-14_24_SROT_ Semi-Relaxed Optimal Transport for Targeted Instruction Data Selection.pdf

Instruction tuning is essential for adapting Large Language Models (LLMs), yet large heterogeneous instruction pools often contain irrelevant and redundant samples for a given target task. Existing influence-based selection methods score each source example independently, which can over-select redundant high-similarity samples, while recent optimal transport (OT) approaches use distribution matching but still construct subsets through greedy selection and nearest-neighbor approximations. In this paper, we propose Semi-Relaxed Optimal Transport (SROT) for targeted instruction data selection. SROT is an asymmetric OT formulation that enforces full coverage of the target distribution while relaxing the source marginal through an upper-bound constraint. The resulting coupling induces source selection weights through global competition among samples, providing an interaction-aware alternative to additive scoring and local greedy construction. We instantiate an efficient Bregman proximal solver and provide theoretical guarantees covering algorithmic convergence, a regret bound for Top-$k$ rounding, and the effect of SROT matching on target-gradient descent. Experiments show that SROT selects subsets with substantially lower redundancy and higher coverage than strong baselines while achieving improved downstream performance across diverse tasks and backbones.

## 25. Localized Uncertainty in LLM-Generated Code: Hidden-State Signals for Hallucination Detection

- Authors: Yuzhe Ou, Yifan Zhang, Tianhao Wang, Leyang Zeng, Ryan Juramongkol, Haipeng Cai, Feng Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.SE, cs.AI
- Relevance: 2.82271219132559
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17685v1
- PDF: https://arxiv.org/pdf/2612.17685v1
- Local PDF: pdf/2026-12-14_25_Localized Uncertainty in LLM-Generated Code_ Hidden-State Signals for Hallucination Detection.pdf

Response-level uncertainty can flag unreliable code generated by foundation models, but assessing code quality also requires locating faulty regions. We study block-level hallucination detection by assessing aligned description--code blocks in step-wise solutions. CodeLUP trains lightweight supervised probes on hidden states from frozen large language models (LLMs) and compares them with training-free baselines. Our primary evidence comes from target-domain transfer: configurations selected by area under the precision--recall curve (AUPR) on the source-domain in-distribution (ID) test partition are applied unchanged to each target, without using target labels for selection. Across three reported Python cross-dataset directions, CodeLUP achieves the highest target AUPR among the methods compared in 12 of 16 cases (75.0%). On non-reasoning backbones, it does so in 11 of 12 cases (91.7%), with a median relative improvement of 34.7% over the best baseline; results on reasoning-oriented backbones are mixed. It also achieves the highest average AUPR in both reported Python-to-C++ directions. The same ID test partition is used for configuration selection and reporting; on this partition, the selected probes lead in 27 of 28 backbone--dataset settings (96.4%), with a median relative improvement of 59.7% over the best baseline, but these ID results may be optimistic. Exploratory analyses most often favor LightGBM with code-span pooling at mid-to-late layers. Reusing hidden states from one generation pass requires much less scoring time than sampling-based alternatives. The anonymous artifact record is available at https://figshare.com/s/db38769f4e50c8324ca9.

## 26. Beyond Multiple Proxies: Bivariate Latent Causal Discovery from Mixed Data

- Authors: Yan Zeng, Zhiqiang Lai, Keli Zhou, Furan Liu, Feng Xie
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.8014102811146477
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18746v1
- PDF: https://arxiv.org/pdf/2612.18746v1
- Local PDF: pdf/2026-12-14_26_Beyond Multiple Proxies_ Bivariate Latent Causal Discovery from Mixed Data.pdf

Identifying the causal direction between continuous latent variables from purely observational data is a fundamental challenge, particularly in the regime of bivariate mixed data where conventional multi-proxy identifiability conditions collapse. In this paper, we theoretically establish that under non-injective causal mechanisms, the directional asymmetry of the latent generative process leaves a persistent, identifiable footprint in the observed joint distribution, despite the information loss caused by ordinal discrete mappings. In particular, we first propose a bivariate CAusal Latent Mixed Model (CALM). Grounded in the principles of directional dependence, we then develop a novel, nonparametric causal discovery framework. With the derived observable rank representations alongside interval-based error corrections, our CALM approach robustly quantifies and bounds the directional asymmetry without relying on intractable latent density estimation. Extensive experiments on synthetic datasets and real-world benchmarks demonstrate that our method recovers underlying latent causal structures with high accuracy, significantly outperforming SOTA baselines.

## 27. Detecting memorization in jet generative models with neural scaling laws

- Authors: Gregor Kasieczka, Ian Pang, Agni Purani, David Shih
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: hep-ph, cs.LG, hep-ex, physics.data-an
- Relevance: 2.758125732741984
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17524v1
- PDF: https://arxiv.org/pdf/2612.17524v1
- Local PDF: pdf/2026-12-14_27_Detecting memorization in jet generative models with neural scaling laws.pdf

Given the rapid adoption of generative models across many areas of high energy physics, developing an understanding of their properties and shortcomings, especially in high-dimensional spaces, is of paramount importance. Building on work on scaling laws for neural networks, we introduce a test that identifies memorization of training events by a generative model. This kink test relies on a telltale deviation in the scaling of an additional classifier model when training on synthetic data (over)sampled from a generative model. Applying this test to generative models for jets at the LHC, we find evidence for memorization in models based on the autoregressive GPT architecture, but not models based on conditional flow matching. This confirms previous evidence for memorization and overfitting from earlier studies of the performance gap between state-of-the-art classifiers and the Neyman-Pearson optimal classification score. Our results further underscore how subtle and difficult to detect memorization can be in high-dimensional generative models, and the importance of carefully validating their performance.

## 28. GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion

- Authors: Yaqi Yang, Ziqi Xu, Yongli Ren, Xin Zheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG, cs.DB
- Relevance: 2.7562190600724352
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18850v1
- PDF: https://arxiv.org/pdf/2612.18850v1
- Local PDF: pdf/2026-12-14_28_GReDI_ Relational Database Imputation via Conditional Heterogeneous Graph Diffusion.pdf

Relational databases (RDBs) have attracted increasing attention for representing structured tabular data through multiple tables connected by primary-foreign key relations. Despite recent advances in predictive learning, RDB missing value imputation remains largely unexplored. Unlike single-table imputation, RDB imputation faces several unique challenges, including cross-table dependency capture, complex relational topology learning, and the trade-off between distribution alignment and imputation quality. To address these challenges, we propose the first generative and conditional heterogeneous graph learning framework for relational database imputation, namely conditional heterogeneous Graph diffusion based Relational Database Imputation, dubbed GReDI. Specifically, our proposed GReDI contains three core submodules, including (1) dynamic observation-aware diffusion, (2) intra-table attribute dependency modeling, and (3) distribution-imputation representation consistency, enabling effective and accurate imputation of missing values in RDBs. We further introduce a comprehensive evaluation scheme covering four real-world RDB datasets with four missingness ratios, eleven baseline methods, and three evaluation metrics. Across more than 700 experimental cases, GReDI consistently demonstrates its superior performance for RDB imputation.

## 29. Dual-Stream Text-Guided Generation for Paired Radiographs and Segmentation Masks in Low-Data Settings

- Authors: Xingyue Fu, Euijoon Ahn, Michael Fulham, Jinman Kim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.7530545339865387
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17833v1
- PDF: https://arxiv.org/pdf/2612.17833v1
- Local PDF: pdf/2026-12-14_29_Dual-Stream Text-Guided Generation for Paired Radiographs and Segmentation Masks in Low-Data Settings.pdf

Multimodal learning has advanced medical image segmentation by leveraging textual descriptions to provide semantic context beyond image appearance. Vision-language segmentation models typically require aligned text-image-mask triplets with costly pixel-level annotations, creating an opportunity for text-guided paired generation from limited data. Existing text-guided generative models synthesize aligned text-image pairs but not aligned pixel-level masks, while text-to-image generators remain difficult to adapt when aligned triplets are scarce. Moreover, existing approaches are not designed to directly construct such triplets for vision-language segmentation. Hence, we propose mmVAR, a multimodal visual autoregressive framework that generates aligned radiograph-mask pairs from text prompts in low-data settings. mmVAR introduces bidirectional dual-stream cross-attention (BDCA), enabling information exchange between image and mask streams during coarse-to-fine autoregressive decoding, promoting consistency between radiographic appearance and mask geometry. mmVAR also employs domain-adaptive continued pretraining (DACP) on large-scale text-image pairs followed by task-adaptive paired fine-tuning (TAFT) on limited triplets. We used MIMIC-CXR for DACP to build radiographic text-to-image priors, followed by TAFT on QaTa-COV19 and the Tufts Dental Database for chest X-ray (CXR) and dental panoramic X-ray (PX) paired generation. We evaluated downstream utility for CXR infection segmentation and foundation model adaptation for PX abnormality segmentation. mmVAR improved generation fidelity, text-image alignment, and downstream segmentation utility over state-of-the-art baselines. These findings establish text-guided paired generation as an effective framework for constructing aligned text-image-mask supervision and advancing vision-language segmentation under limited annotation.

## 30. Config2Weights: Generating LLM Initializations from Architecture Configurations

- Authors: Bedionita Soro, Aoxuan Silvia Zhang, Bruno Andreis, Boris Knyazev, Song Chong, Sung Ju Hwang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-11
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.738979575205476
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.18451v1
- PDF: https://arxiv.org/pdf/2612.18451v1
- Local PDF: pdf/2026-12-14_30_Config2Weights_ Generating LLM Initializations from Architecture Configurations.pdf

Training large language models (LLMs) from scratch remains prohibitively expensive, motivating growing interest in weight-space generative modeling as a route to direct parameter synthesis. Existing generative approaches, however, are largely confined to small vision models or model-specific, task-conditioned low-rank adapters, while heuristic model expansion methods rely on rigid, architecture-specific transformations. We propose Config2Weights, a generative initialization framework that learns from a collection of pretrained LLM weights to initialize new architectures conditioned on their architectural configuration, together with a task embedding when task information is available. Config2Weights comprises two complementary variants: a direct configuration-to-weight mapping, and a conditional latent flow that operates in the latent space of a pretrained conditional variational autoencoder over model weights. We evaluate Config2Weights on LoRA adapters and full-model weights in both in-distribution and out-of-distribution settings, including unseen architectures and configurations. On held-out Llama models, adapters generated by Config2Weights improve final HellaSwag accuracy over random initialization by up to 12.35 points. On full models, Config2Weights improves early pre-training over random initialization and remains competitive with existing weight-expansion methods. Against learned weight generators, it reaches 115.8--131.0 GPT-2 test perplexity versus 454.3--552.2 for LoGAH in our settings, generates functional policies for eight unseen robotic-policy architectures without fine-tuning, and exceeds Drag-and-Drop LLMs on held-out ARC-Challenge by more than 9 points with a single shared generator.
