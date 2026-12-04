# Paper Daily Reading - 2026-12-04

## 1. Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs

- Authors: Harel Mendelman, Shaked Brody, Roi Ronen, Tsachi Blau, Niv Nayman, Shai Mazor, Ronen Talmon, Shahar Tsiper, Alona Golts
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI, cs.CL, stat.ML
- Relevance: 3.5495767211421447
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06029v1
- PDF: https://arxiv.org/pdf/2612.06029v1
- Local PDF: pdf/2026-12-04_01_Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs.pdf

Masked Diffusion LLMs can accelerate language generation through parallel decoding, but unmasking incompatible token combinations can degrade quality. Recent attention-based dependency-aware samplers construct a graph where the masked positions are nodes and the edges correspond to direct attention map weights. Though achieving impressive acceleration, these consider only direct or single-hop relations in the graph, disregarding multi-hop connectivity. We introduce GRID -- Graph Resistance Independent Decoding -- a training-free sampler that replaces the direct-edge coupling score with effective resistance, a parameter-free connectivity measure that aggregates both direct and indirect routes between masked positions. To analyze how samplers perform on complex multi-hop graph structures, we introduce Dep-Bench, a controlled benchmark with five datasets spanning four graph structures and known dependencies at varying depths. On Dep-Bench, GRID's advantage over direct-edge methods grows consistently with depth. On ParallelBench, a public benchmark focused on parallel decoding, GRID achieves up to 2x decoding-step speedup over the fastest competing sampler, for a given quality threshold of 95% of the category-level top-1 score. Finally, across 16 leading model and LLM reasoning benchmark combinations, GRID achieves 3-10x speedup over top-1 decoding and 7-11% improvement over the fastest competing sampler, at comparable accuracy. The combined results validate that multi-hop connectivity is a valuable and underutilized signal for dependency-aware parallel decoding.

## 2. A Neuro-Symbolic Framework for Knowledge Graph Construction from Text

- Authors: Gandharva Naveen, Abdulsobur Oyewale, Ronit Banerjee, Aakash Thatte, Ananya Ananya, Ziwei Xu, Diego Moussallem, Yogesh Kulkarni, Tommaso Soru
- Source: arxiv
- Venue type: preprint
- Journal: 8th International Knowledge Graph and Semantic Web Conference, 2026
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.359446713349423
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04731v1
- PDF: https://arxiv.org/pdf/2612.04731v1
- Local PDF: pdf/2026-12-04_02_A Neuro-Symbolic Framework for Knowledge Graph Construction from Text.pdf

Large Language Models have recently shown to be able to generate fluent and consistent triples from text. However, the Knowledge Graph Construction task remains challenging with an underlying ontology and knowledge graph. In this paper, we present the Neural Extraction Framework (NEF), a hybrid neuro-symbolic pipeline for extracting grounded RDF triples from unstructured text. NEF decomposes the task into four stages: LLM-based triple extraction, deterministic entity linking through a surface-form index, embedding-based predicate retrieval over the ontology, and an ontology-aware disambiguation step that selects the final grounded triple from validated candidates. We evaluate NEF on the DBpedia-WebNLG task from the Text2KGBench benchmark, where it achieves a macro F1 of 0.628, outperforming the matched GPT-4o six-shot baseline as well as all the other systems considered in our comparison. By combining relevant few-shot retrieval, symbolic grounding, and bounded self-correction, our approach yields a practical and reproducible architecture for knowledge graph augmentation.

## 3. Non-negative DAG Learning from Streaming Data

- Authors: Samuel Rey, Madeline Navarro, Gonzalo Mateos, Santiago Segarra
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: eess.SP, cs.LG
- Relevance: 3.315243109913072
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05287v1
- PDF: https://arxiv.org/pdf/2612.05287v1
- Local PDF: pdf/2026-12-04_03_Non-negative DAG Learning from Streaming Data.pdf

This paper introduces an online algorithm for learning directed acyclic graphs (DAGs) from streaming observational data. DAG structure identification is central to causal discovery and machine learning, yet the acyclicity constraint is notoriously hard to enforce. While smooth acyclicity functions unlock continuous optimization-based techniques, most existing approaches are batch-oriented and assume a static DAG. Unlike prior work, we consider a streaming setting where observations arrive sequentially and the graph topology may change over time. Under the simplifying assumption of non-negative edge weights, we leverage an exact characterization of acyclicity that leads to a more favorable optimization landscape. We formulate DAG learning as a penalized optimization problem and propose an online projected-gradient descent (PGD) algorithm that performs only a few iterations whenever a new signal is observed. The method updates the adjacency matrix estimate using recursive covariance information, without storing the full history of observations. This design yields computationally efficient iterations that can adapt to distributional shifts or changes in the underlying DAG. We also show that the true DAG is the unique global minimizer of the population Lagrangian and that PGD converges locally to it. Numerical tests on synthetic datasets corroborate the effectiveness and adaptivity of the proposed online algorithm.

## 4. ContrAst: Factorized Representation Learning for Multimodal Astronomical Data

- Authors: Radha Mastandrea, Tom Hehir, Carolina Cuesta-Lazaro, Mariel Pettee
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: astro-ph.IM, astro-ph.CO, cs.LG
- Relevance: 3.27241887647687
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04532v1
- PDF: https://arxiv.org/pdf/2612.04532v1
- Local PDF: pdf/2026-12-04_04_ContrAst_ Factorized Representation Learning for Multimodal Astronomical Data.pdf

ContrAst is a self-supervised framework for multimodal astronomical survey data that uses information-theoretic principles and astronomy-aware augmentations to factorize the latent space into shared and non-shared components with respect to the input modalities. We demonstrate the potential advantages of the factorized ContrAst embeddings compared to those from the multimodal astrophysics foundation model AION-1 on several downstream tasks using galaxy images & spectra. For morphology classification, using ContrAst private image embeddings and shared spectrum embeddings improve k-NN accuracy over AION-1, while linear probe and MLP performance is comparable. For redshift estimation, using ContrAst shared image embeddings improves k-NN and MLP performance while matching linear probe performance, and the spectrum embeddings match the near-saturated AION-1 baseline. These results suggest that shaping how information is organized across different modalities can make task-relevant information more accessible. More work is needed to understand when using the ContrAst factorized embeddings leads to the greatest performance gains.

## 5. PTMO: Enable Neural Network for Elastic Matryoshka Inference at Low-Cost

- Authors: Tianyi Chen, Christina Huang, Jiachen Sun, Anil Ramakrishna, Daqi Sun, Kevin Huang, Zhou Fang, Baekjin Kim, Mingfu Liang, Feng Qi, Zaiwei Zhang, Yanhui Guo, Dian Yu, Yufei Li, Yavuz Yetim, Gaoxiang Liu, Jean-Pascal Billaud, Sandeep Pandey, Frank Shyu, Xi Liu, Luke Simon
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.2714052525268063
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05351v1
- PDF: https://arxiv.org/pdf/2612.05351v1
- Local PDF: pdf/2026-12-04_05_PTMO_ Enable Neural Network for Elastic Matryoshka Inference at Low-Cost.pdf

Elastic Matryoshka inference allows a single deep neural network to activate subnetworks of different widths in a nested manner to accommodate varying serving budgets. However, constructing such nested networks typically requires costly specialized training. We introduce Post-Training Matryoshka Optimization (PTMO), a framework that reparameterizes pretrained neural networks into Matryoshka-friendly representations without additional training. PTMO comprises three dedicated algorithmic components: (i) identifying and partitioning the network variables into groups that admit function-preserving permutations or orthogonal transformations (MPIGs); (ii) applying composed importance-based transformation to MPIGs; and (iii) allocating heterogeneous widths across MPIGs via budget orchestration to construct nested subnetworks for multiple serving budgets. PTMO supports two complementary use cases. When the resulting subnetworks have meet the desired quality targets, they can be used directly for nested-width inference. When further adaptation is needed, PTMO provides a favorable initialization to accelerate the convergence of Matryoshka-aware training (MAT). Evaluations of convolutional networks, vision-language models, large language models, and diffusion language models across diverse applications, including generative recommendation, image classification, and common-sense reasoning, demonstrate the generality and efficacy of PTMO.

## 6. SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models

- Authors: Shuquan Man, Kai Tong, Xiang Tan, Kaixuan Chen, Huiping Zhuang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.1882631688424903
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05200v1
- PDF: https://arxiv.org/pdf/2612.05200v1
- Local PDF: pdf/2026-12-04_06_SLED-LoRA_ Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models.pdf

Large language models deployed in changing environments must continually adapt to data from evolving domains and semantic regions. Multi-LoRA systems provide a modular solution by assigning different data regions to specialized adapters. Existing approaches typically assume predefined task partitions, expert libraries, or supervised routing signals, which are unavailable when continual streams lack task and class metadata. Conventional continual-learning protocols often impose explicit task boundaries and abrupt task switches, making them poorly suited to mixed metadata-free streams. To enable controlled evaluation, we introduce Block-Transition Dirichlet Without-Replacement (BTD-WR), which reorganizes examples from static benchmarks into phase-ordered streams whose semantic composition evolves through gradual block transitions, stochastic within-phase mixtures, and without-replacement sampling. We propose SLED-LoRA, a streaming LoRA expert framework centered on Residual-MDL Expert Discovery (R-MED). R-MED reuses experts whose coverage regions contain incoming representations and opens a new expert only when a residual group satisfies the minimum-size and MDL-based opening criteria. Each sample has one primary expert that updates expert geometry; ambiguous boundary samples also train neighboring adapters without updating their centers or radii. The same geometry is reused for non-parametric routing. Experiments show that SLED-LoRA achieves the highest metadata-free accuracy under gradual mixed streams across three backbones and all four Qwen3 scales, and outperforms the strongest baselines in both class-incremental and joint settings without using class metadata. Code is available at https://github.com/ManFenn/SLED-LoRA.

## 7. Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization

- Authors: Zifan Wang, Amir Mohammad Karimi Mamaghan, Riccardo De Santi, Ya-Ping Hsieh, Stefan Bauer, Michael M. Zavlanos, Andreas Krause, Karl H. Johansson
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.1812231415244048
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06059v1
- PDF: https://arxiv.org/pdf/2612.06059v1
- Local PDF: pdf/2026-12-04_07_Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization.pdf

Fine-tuning pretrained diffusion models to optimize downstream utilities is central to their real-world deployment. Existing fine-tuning methods typically optimize average performance under the training distribution but can be vulnerable to test-time distribution shifts. We study shifts in group proportions, such as changes in the relative frequencies of text-prompt categories or protein-backbone classes. To address these shifts, we propose Group Distributionally Robust Generative Optimization (GDRGO), which maximizes worst-case expected reward over a prescribed uncertainty set of group mixtures. Unlike prior approaches that alternate between group-weight estimation and model update, we derive an exact reformulation that decomposes GDRGO into a lightweight group-weight optimization followed by a single fine-tuning run with a specific reward. This decomposition allows to bypass repeated model evaluation to update adversarial group weights during fine-tuning, substantially improving computational efficiency. Experiments on 2D illustrative settings, text-to-image generation with continuous diffusion models, and protein inverse folding with discrete diffusion models demonstrate the practical effectiveness of GDRGO.

## 8. Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit

- Authors: Azanzi Jiomekong, Sören Auer
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: cs.AI, cs.DL
- Relevance: 3.174613478591573
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04593v1
- PDF: https://arxiv.org/pdf/2612.04593v1
- Local PDF: pdf/2026-12-04_08_Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit.pdf

This position paper argues that: "scholarly communication should transition from static PDFs to Scientific World Models (SWMs)." Recent advances in foundation models have significantly improved the ability of machine learning (ML) systems to process and generate scientific text, enabling new paradigms in artificial intelligence (AI) for science, literature understanding, and retrieval-augmented reasoning. In parallel, knowledge graphs (KGs) and ontologies reflect a growing demand for structured and machine-interpretable representations of scientific knowledge. However, current approaches still treat scientific literature primarily as static PDFs or embeddings, thereby failing to represent its underlying epistemic structure-namely, scientific claims, causal dependencies, uncertainty, and provenance. We argue that this limitation is fundamental: scientific knowledge is not a collection of independent documents, but a dynamically evolving system of interacting claims and evidence that should be modeled as a world model (WM). To address this, we propose that scholarly communication should transition from static PDF artifacts to Scientific World Models (SWMs), structured as modular neuro-symbolic (NeSy) systems operating through three layers: a perception layer for knowledge extraction, a working memory layer that provides a transient reasoning space, and a long-term memory layer that organizes this information into a persistent, machine-readable, structured representation. We argue that SWMs provide a unified substrate for key scientific tasks, including automated literature reasoning, structured peer review, claim verification, hypothesis generation, and plagiarism detection. By bridging latent predictive modeling and explicit epistemic structures, SWMs offer a foundation for transforming scientific communication into a machine-interpretable, dynamically updatable knowledge system.

## 9. MINDI: The Missing Instance Dimension in Visual Foundation Models

- Authors: Florent Chiaroni, Ola Ahmad
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.0850261612330314
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06304v1
- PDF: https://arxiv.org/pdf/2612.06304v1
- Local PDF: pdf/2026-12-04_09_MINDI_ The Missing Instance Dimension in Visual Foundation Models.pdf

Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders.
  We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone.
  Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. Crucially, the resulting frozen features support effective instance segmentation through a non-parametric procedure, without a learned downstream decoder or gradient-based adaptation. This direct usability underscores the value of learning instance-discriminative structure within the backbone itself. Code will be made publicly available.

## 10. Generalized Residual Closure: A Unified Theory of Continual Learning and Recursive Self-Improvement

- Authors: DongXu Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.050559248017265
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04596v1
- PDF: https://arxiv.org/pdf/2612.04596v1
- Local PDF: pdf/2026-12-04_10_Generalized Residual Closure_ A Unified Theory of Continual Learning and Recursive Self-Improvement.pdf

Continual learning becomes a single mathematical problem when a learning system is treated as a causal process that must keep its future-relevant relations usable while incorporating new interaction. We introduce Generalized Residual Closure (GRC), whose primitive is a contract-relative residual between a predicted joint continuation and the continuation returned by the world. A recursive semi-closed system maintains a callable relation kernel, an active expansion ring, a compressed closure memory, a recurrent state, and a representation language. Its memory stores closure-continuation kernels that preserve outputs, effects, successors, feedback, and the next update. The update is one minimal lawful closure operation. It transforms an existing relation, carries the system to a finer representation, or performs both. Task boundaries are optional metadata, and training, inference, memory, control, and architecture change are instances of one process. We give GRC-Continual, an implementation that wraps gradient, replay, retrieval, Bayesian, energy, diffusion, reinforcement-learning, and control solvers inside the same residual-routing and authorization loop. Existing methods arise as restricted coordinate, scale, or memory sectors of this kernel. The resulting theory supplies a direct contract-relative foundation for persistent learning, certified causal transport, and recursive self-improvement across model classes and system scales.

## 11. VAETracer: mutation-guided lineage reconstruction and generational state inference from scRNA-seq

- Authors: Linnuo Pan, Kaiyu Wang, Luonan Chen
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-03
- DOI: https://doi.org/10.1038/s41467-026-78962-3
- Categories: Single-cell and spatial transcriptomics, Cancer Genomics and Diagnostics, Genomics and Phylogenetic Studies
- Relevance: 3.029047844054449
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-78962-3
- PDF: https://www.nature.com/articles/s41467-026-78962-3_reference.pdf
- Local PDF: pdf/2026-12-04_11_VAETracer_ mutation-guided lineage reconstruction and generational state inference from scRNA-seq.pdf

As somatic mutations accumulate with each cell division, they serve as a natural record of cellular lineage, providing insights into tumor evolution. While single-cell RNA sequencing can capture somatic mutations near the 3′-end of transcripts, these data are noisy and sparse. To address this limitation, we propose VAETracer, a deep learning framework that reconstructs cellular lineages by extracting cellular generation index, a latent variable representing the number of mitotic divisions a cell has undergone, from mutation profiles derived from widely used 3′-end enriched single-cell RNA sequencing data. Instead of relying on error-prone tree topologies, VAETracer models mutation accumulation through a probabilistic cumulative mutation model, enabling accurate lineage/clone inference even under high noise. By integrating generational information with transcriptomic dynamics, VAETracer further predicts ancestral and future cellular states. Validation on simulated and real tumor datasets demonstrates accurate reconstruction of clonal relationships, tumor progression, and unmeasured cellular states.

## 12. Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows

- Authors: Azmi Haider, Hussen Abu Hamad, Dan Rosenbaum
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: 10.1088/2632-2153/aec9c0
- Categories: cs.LG
- Relevance: 3.0216581952664656
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05828v1
- PDF: https://arxiv.org/pdf/2612.05828v1
- Local PDF: pdf/2026-12-04_12_Flow Neural Processes_ Efficient Probabilistic Inference via Amortized Probability Flows.pdf

Neural Processes (NPs) provide a flexible framework for learning distributions over functions from sparse observations. Existing approaches often face a tradeoff between expressive uncertainty modeling and efficient inference. We address this challenge with a unified flow-based framework for Neural Processes. First, we introduce Flow Neural Processes (FlowNP), which formulates conditional function generation through flow matching and learns conditional probability flows over arbitrary context and target sets. FlowNP enables coherent posterior sampling and likelihood estimation while achieving state-of-the-art performance across standard NP benchmarks. However, sample generation requires iterative ODE integration, resulting in increased inference costs. To address this limitation, we introduce Direct Flow Neural Processes (D-FlowNP), a step-amortized extension that learns large integration steps through self-consistency objectives, enabling accurate posterior sampling with substantially fewer function evaluations. We evaluate the proposed framework on synthetic Gaussian processes, image completion, weather forecasting, Navier-Stokes simulations, and black hole imaging. Across domains, FlowNP improves predictive performance and uncertainty modeling, while D-FlowNP preserves sample quality under aggressive reductions in inference cost, enabling efficient one-step and few-step generation. Together, these results establish flow matching as an effective foundation for Neural Processes and demonstrate that inference-step amortization substantially improves their practical applicability.

## 13. UniLION: Towards Unified Autonomous Driving Model With Linear Group RNNs

- Authors: Jefferson Zhe Liu, Jinghua Hou, Xiaoqing Ye, Jingdong Wang, Hengshuang Zhao, Xiang Bai
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1109/tpami.2026.3758891
- Categories: Autonomous Vehicle Technology and Safety, Advanced Neural Network Applications, Advanced Vision and Imaging
- Relevance: 3.0145038489619886
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3758891
- PDF: https://arxiv.org/pdf/2511.01768
- Local PDF: pdf/2026-12-04_13_UniLION_ Towards Unified Autonomous Driving Model With Linear Group RNNs.pdf

Although transformers have demonstrated remarkable capabilities across various domains, their quadratic attention mechanisms introduce significant computational overhead when processing long-sequence data. In this paper, we present a unified autonomous driving model, UniLION, which efficiently handles large-scale LiDAR point clouds, high-resolution multi-view images, and even temporal sequences based on the linear group RNN operator (i.e., performs linear RNN for grouped features). Remarkably, UniLION serves as a single versatile architecture that can seamlessly support multiple specialized variants (i.e., LiDAR-only, temporal LiDAR, multi-modal, and multi-modal temporal fusion configurations) without requiring explicit temporal or multi-modal fusion modules. Moreover, UniLION consistently delivers competitive and even state-of-the-art performance across a wide range of core tasks, including 3D perception (e.g., 3D object detection, 3D object tracking, 3D occupancy prediction, BEV map segmentation), prediction (e.g., motion prediction), and planning (e.g., end-to-end planning). This unified paradigm naturally simplifies the design of multi-modal and multi-task autonomous driving systems while maintaining superior performance. Ultimately, we hope UniLION offers a fresh perspective on the development of 3D foundation models in autonomous driving.

## 14. Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction: A Proof of Concept in Histopathology

- Authors: Linus Schilpp, Angelo Jovin Yamachui Sitcheu, Thomas Lautenschlager, Leonard Saur, Nils Friederich, Ralf Mikut, Stephan Allgeier
- Source: arxiv
- Venue type: preprint
- Journal: Proc. 36. Workshop Computational Intelligence, Berlin (2026) 51-77
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: 10.5445/IR/1000198476
- Categories: cs.CV, cs.LG
- Relevance: 2.99561171809323
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05651v1
- PDF: https://arxiv.org/pdf/2612.05651v1
- Local PDF: pdf/2026-12-04_14_Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction_ A Proof of Concept in Histopatho.pdf

Self-supervised foundation models for biomedical imaging are typically trained with non-sequential objectives that encourage invariance between augmented crops or predict missing content within a limited spatial resolution or range. This paradigm can be limiting for biomedical images, where diagnostically relevant structure often depends on relationships across widely different spatial extents and resolutions. We investigate sequential, action-conditioned prediction as an alternative self-supervised pretraining objective for biomedical imaging. As a proof of concept, we adapt seq-JEPA, originally developed for natural images, to 256x256 px histopathology images by extending its action space with zoom, and introduce seq-JEPA-dense, which predicts the next representation for every step in the sequence. Under the same per-crop augmentation distribution and with one run per method, seq-JEPA-dense improved tissue classification accuracy in the aggregated linear-probe evaluation from 88.3% to 91.9%, narrowing the gap to SimCLR, which achieved 93.3%. Both sequential variants recover a held-out crop from the preceding crops and the relative action leading to it at roughly twice the chance rate within the same image, indicating that the prediction depends on the action; whether position, zoom, or both drive this remains to be isolated. These results provide proof-of-concept evidence that sequential, action-conditioned self-supervision can be adapted to histopathology by extending its action space with zoom, yielding representations that approach a contrastive baseline, a first step toward its investigation as a self-supervised approach for extended biomedical images such as whole-slide images.

## 15. A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier

- Authors: Haotian Gao, Feng Zhang, Changya Li, Guanghua Yu, Yutong Tian, Xiaotong Zhang, Hong Yu, Han Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: stat.ML, cs.LG
- Relevance: 2.972540236821775
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04985v1
- PDF: https://arxiv.org/pdf/2612.04985v1
- Local PDF: pdf/2026-12-04_15_A Survey of Large Language Model Quantization_ Representation, Optimization, System, Evaluation, Application and Frontie.pdf

Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks. Their increasing model sizes and computational demands of inference make efficient deployment more challenging. Quantization enables efficient deployment by representing model weights and activations at lower numerical precision, but may degrade model quality. Effective quantization therefore requires balancing model quality and resource efficiency for the target hardware and workload. In this survey, we introduce a unified, design-oriented framework that characterizes the LLM quantization design space from three complementary perspectives: representation, optimization, and system. The representation perspective examines what is quantized and how tensors are transformed, partitioned, and encoded into low-bit formats. The optimization perspective investigates how quantization designs are selected or learned, encompassing calibration data, optimization objectives, adjustable variables and solution strategies. The system perspective examines how low-bit representations achieve practical execution efficiency through deployment integration, operator optimization, kernel implementation, and hardware support. By describing each method across all three perspectives, the framework provides a common design law for comparing design choices and assessing their implications for model quality and deployment efficiency. We then review evaluation metrics and benchmarks, discuss practical applications, and highlight challenges and future directions. We hope this survey serves as both a reference for existing quantization methods and a foundation for developing capable, efficient and deployable low-bit LLMs through joint algorithm and system design. The survey repository is available at https://github.com/DUT-General-AI-Lab/Awesome-LLM-Quantization.

## 16. RAPID: How to distill models in-domain (fast)

- Authors: Felix B. Mueller, Jan F. Meier, Alexander Ecker, Timo Lüddecke
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.9254740713858682
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06138v1
- PDF: https://arxiv.org/pdf/2612.06138v1
- Local PDF: pdf/2026-12-04_16_RAPID_ How to distill models in-domain (fast).pdf

Vision foundation models provide strong general-purpose features, but their size and compute requirements make them impractical for many real-world deployments. At the same time, typical application domains often require only a fraction of the foundation model's capabilities. This mismatch makes in-domain distillation attractive: rather than preserving generality, a foundation model is compressed into a compact specialist for the target domain. Existing distillation methods, however, are compute-intensive and utilize large generic datasets, making distillation prohibitive for data- and compute-constrained practitioners. We present a simple recipe for fast distillation on small data that combines progressive resolution scaling, token dropping, and multi-layer feature distillation. Our approach outperforms state-of-the-art models on ImageNet distillation with 5x less compute. We show in-domain distillation of a ViT-S from scratch on 7k to 197k samples to work surprisingly well. It outperforms DINOv2-S and almost matches its DINOv2-B teacher performance on eight in-domain evaluations. Our recipe RAPID retains high performance at low compute budgets, generalizes across diverse foundation models (CLIP, C-RADIOv3, DINOv3), and benefits from larger teachers in narrow domains. Code and models will be released at https://github.com/ecker-lab/rapid/.

## 17. Emergent Symbols or Reasoning Shortcuts?

- Authors: Xin Zhang, Victor S. Sheng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.9140697486553124
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06114v1
- PDF: https://arxiv.org/pdf/2612.06114v1
- Local PDF: pdf/2026-12-04_17_Emergent Symbols or Reasoning Shortcuts.pdf

Can large language models truly form symbolic representations on their own during reasoning? Recent research provides a positive answer on a simple task. A model continues "cat dog cat sun moon" with "sun" and "cat dog dog sun moon" with "moon". Internally, a variable recording whether each token is A or B in an ABA or ABB pattern is considered an emergent symbol. It is unclear whether the network reads the role from the pattern or from the token itself, the latter being a known reasoning shortcut in neuro-symbolic learning. We prove when the training data cannot distinguish between these two approaches, for example, when "cat" and "sun" always appear as A, and "dog" and "moon" always appear as B. Even the common test of swapping all token roles can be fooled by a false solution. Semantic loss, fixed symbolic programs, and training with swapped internal states cannot completely eliminate these solutions, but adding training prompts with various role swaps or using an architecture that only considers which tokens are equal can eliminate them. In experiments with fixed roles and a large vocabulary, a 6-layer transformer trained from scratch initially reads the pattern, then, while maintaining training accuracy, switches to remembering the role of each token. This demonstrates the known transience of in-context learning, while standard interventions on this variable remain successful. With the same training amount, 12-layer transformers mostly keep reading the pattern. Pre-trained Gemma 2 and Llama 3.1 still read the pattern after fine-tuning with fixed roles.

## 18. When Text Lies, Patches Don't: Jacobian Lenses for Object Hallucination Detection in Multimodal LLMs

- Authors: Davide Bucciarelli, Chongzhe Zhang, Driton Salihu, Marcella Cornia, Lorenzo Baraldi, Feng Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.8996677067910315
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04517v1
- PDF: https://arxiv.org/pdf/2612.04517v1
- Local PDF: pdf/2026-12-04_18_When Text Lies, Patches Don't_ Jacobian Lenses for Object Hallucination Detection in Multimodal LLMs.pdf

While Multimodal Large Language Models (MLLMs) exhibit remarkable capabilities, they remain prone to hallucinating nonexistent objects when describing visual scenes. A natural approach to detect such hallucinations is to inspect intermediate hidden states via representation lenses to verify whether a generated object is genuinely supported by visual evidence. However, existing approaches fail when applied to visual tokens, which are typically masked from the language-modeling loss during training and follow a distribution misaligned with that of textual tokens. In this work, we decode intermediate visual representations by introducing a closed-form Jacobian lens that maps visual tokens to the vocabulary space by computing the sensitivity of supervised textual outputs with respect to intermediate visual states. Across semantic segmentation evaluations, our lens decodes object content with substantially higher accuracy than existing representation lenses throughout the network. We then show that multi-layer visual evidence extracted via our lens, paired with a text-side decoding state, provides strong complementary signals for object hallucination detection. Combining both sources with a lightweight linear classifier, our detector, JAMES (JAcobian MEntion Scorer), achieves state-of-the-art performance on COCO (up to 95.6 AUROC) and generalizes zero-shot to Objects365 and Pascal VOC, outperforming 14 recent competitors across six different MLLM backbones.

## 19. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours

- Authors: Jerry Xiong, Ying Shen, Ismini Lourentzou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.8853146850219997
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06312v1
- PDF: https://arxiv.org/pdf/2612.06312v1
- Local PDF: pdf/2026-12-04_19_Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours.pdf

Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry

## 20. ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning

- Authors: Ziwei Yan, Yunkai Dang, Tianyu Ding, Qi Fan, Wenbin Li, Yang Gao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.883618029485025
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05939v1
- PDF: https://arxiv.org/pdf/2612.05939v1
- Local PDF: pdf/2026-12-04_20_ESTA-Mem_ Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning.pdf

Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approached human visual reasoning ability, but processing high-resolution images remains challenging. Existing agent methods enhance the visual perception ability of MLLMs, and multi-agent systems further improve complex reasoning by splitting tasks and assigning them to specialized roles. However, as multi-agent interactions increase, the shared history grows longer without clear links between visual findings and reasoning conclusions. Inspired by cognitive science, we propose ESTA-Mem, an Event-Sourced, Typed, and Auditable Memory system that integrates interaction history into an evolving task state. Linked structures explicitly bind candidate answers to corresponding observations and verification records, while a memory agent proposes updates. Each agent receives these relations through a view tailored to its role, avoiding repeated reconstruction from mixed histories. This clarifies the current task state and next steps for each agent, making memory an active driver of multi-agent visual reasoning. We test our method on five high-resolution benchmarks. ESTA-Mem improves the baseline by 2.6 and 4.2 percentage points on V$^\star$ and TreeBench, respectively, and outperforms the compared memory methods. Results show that memory organization itself matters, improving visual reasoning without stronger models or longer reasoning.

## 21. CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion

- Authors: Houze Zhu, Yuan Zhang, Tao Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.8543070614248522
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05037v1
- PDF: https://arxiv.org/pdf/2612.05037v1
- Local PDF: pdf/2026-12-04_21_CoLE_ Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion.pdf

Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive policy learning with trajectory-level program evolution. First, we design a shared, state-conditioned base controller trained on matched counterfactual trajectories to capture sample and phase preferences. Because combinatorial rollout costs force supervision to isolate mechanisms against fixed plans and miss joint cross-mechanism trade-offs, CoLE freezes this learned base and uses an offline LLM agent to evolve a coordinating conditional rule program. From execution feedback, the agent proposes joint edits, evaluates candidates with downstream decisions recomputed on complete trajectories, and adapts search guidance, while deployment incurs zero LLM overhead. On Wan2.1-T2V-1.3B, CoLE achieves 5.91$\times$ and 6.59$\times$ end-to-end speedups over Native Wan on VBench and EvalCrafter with under a 0.2-point VBench drop and a 1-point EvalCrafter gain, cutting latency by nearly 30% beyond our fully learned variant and transferring to CogVideoX-2B and Wan2.2-TI2V-5B. Project page: https://atsusawa.github.io/CoLE.

## 22. Chat-Edit-3D ++: Interactive 3D and 4D Scene Editing via Large Language Models

- Authors: Shuangkang Fang, Yufeng Wang, Yi-Hsuan Tsai, Wenrui Ding, Yi Yang, Shuchang Zhou, Ming–Hsuan Yang
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-02
- DOI: https://doi.org/10.1109/tpami.2026.3758822
- Categories: 3D Shape Modeling and Analysis, Generative Adversarial Networks and Image Synthesis, Computer Graphics and Visualization Techniques
- Relevance: 2.847800913964708
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3758822
- PDF: https://arxiv.org/pdf/2608.29137
- Local PDF: pdf/2026-12-04_22_Chat-Edit-3D ++_ Interactive 3D and 4D Scene Editing via Large Language Models.pdf

Recent work on image content manipulation based on vision-language pre-training models has been effectively extended to text-driven 3D scene editing. However, existing schemes for 3D scene editing still have certain shortcomings, hindering their further development as interactive design tools. Such schemes typically adhere to fixed input patterns, limiting flexibility in text input. Furthermore, their editing capabilities are constrained by a single or a few 2D visual models and require intricate pipeline design to integrate these models into 3D reconstruction processes. To address the aforementioned issues, we propose the Hash-Atlas network, which reformulates 3D scene editing as operations on 2D atlas images, thereby achieving a workflow decoupling of the 2D editing and 3D reconstruction processes. Building on this foundation, we introduce a dialogue-based 3D scene editing approach, termed CE3D++, which is centered on a large language model (LLM) that allows arbitrary textual input from users and interprets their intentions, subsequently facilitating the autonomous invocation of the corresponding visual models. Additionally, we extend CE3D++ to monocular 4D scenes by imposing motion constraints on moving objects and further fine-tuning the LLM by creating a trajectory dataset related to editing tasks, which enables the smaller LLM to schedule up to 30 different visual tools accurately. Experimental results demonstrate that CE3D++ effectively integrates multiple visual models to achieve diverse visual editing effects, possessing strong scene comprehension and multiround dialog capabilities.

## 23. KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference

- Authors: Heshen Zhan, Ziwei Zhu, Jiahao Li, Size Zheng, Jialun Cao, Haorui Guo, Youhan Huang, Yufan Song, Hanshi Sun, Ruoyu Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8327564872689983
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05286v1
- PDF: https://arxiv.org/pdf/2612.05286v1
- Local PDF: pdf/2026-12-04_23_KACoBench_ Kernel-Algorithm Co-Optimization for Neural Network Inference.pdf

Neural network inference can be accelerated through kernel--algorithm co-optimization. Algorithms determine what to compute, while kernel implementations determine how efficiently the computation runs. Evaluating LLM agents on this task requires specifying what they can optimize, what information they can use, and what quality their implementations must achieve. We introduce \textbf{KACoBench}, a benchmark for evaluating kernel--algorithm co-optimization under these conditions. KACoBench comprises 203 cases at three levels: models, modules, and local operations. Each case provides a problem definition and inputs that preserve numerical and structural properties. Agents can inspect these properties to guide algorithm and kernel design. Model-level cases primarily require comparable downstream task performance, while module and local-operation cases limit numerical error relative to reference outputs. We evaluate agents powered by five frontier LLMs, obtaining overall benchmark scores ranging from $2.42$ to $5.43$. Our case studies illustrate the benefits of kernel--algorithm co-optimization. In a Stable Diffusion submission from Seed-Evolving, co-optimization achieves greater speedup than changing either the algorithm or the kernel implementation alone. Project Page: https://kacobench.github.io/

## 24. Diffusion Representation Learning for Semi-Supervised Nonparametric Estimation and Inference

- Authors: Hao Cheng, Lican Kang, Cheng Yuan, Chen Zhong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: stat.ML, cs.LG
- Relevance: 2.8293034808866806
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05571v1
- PDF: https://arxiv.org/pdf/2612.05571v1
- Local PDF: pdf/2026-12-04_24_Diffusion Representation Learning for Semi-Supervised Nonparametric Estimation and Inference.pdf

In this work, we study low dimensional representation learning from abundant high dimensional covariates for statistical estimation and inference with limited labeled data. We propose a diffusion semi-supervised framework that separates representation learning from conditional response modeling. It learns a representation from unlabeled covariates through a diffusion model, then fits a conditional response diffusion model to labeled data. The fitted model supports conditional mean estimation and, for scalar responses, distribution and quantile estimation and prediction interval construction. Under the stated conditions, we establish nonasymptotic bounds for the expected joint excess loss and the expected squared encoder error after orthogonal alignment, both of order $\widetilde{\mathcal{O}}(N^{-β_I/(d_W+β_I)})$. We propagate this encoding error through the fitted conditional response law to obtain expected squared error bounds of order $\widetilde{\mathcal{O}}(N^{-β_I/(d_W+β_I)}+n^{-2β_{II}/(2β_{II}+d_Y+r)})$, where $N$ and $n$ are the unlabeled and labeled sample sizes, $d_W$ and $d_Y$ are the covariate and response dimensions, $r<d_W$ is the representation dimension, and $β_I,β_{II}>0$ are the respective smoothness indices. With sufficiently many unlabeled observations, the downstream rate is governed by the low dimensional representation rather than the original conditioning dimension. We also establish prediction interval error bounds, finite sample marginal coverage guarantees for calibrated intervals, and bounds for the additional Monte Carlo error from generated responses. Experiments on simulated and real data show improved point prediction in most comparisons and illustrate how prediction interval coverage varies with the learned representation.

## 25. Amortized Mesh Adaptation on Surfaces using Graph Neural Diffusion

- Authors: Erik Jansson, James Rowbottom, Chris Budd, Carola-Bibiane Schönlieb, Georg Maierhofer
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.LG, math.NA
- Relevance: 2.7854013707570635
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05316v1
- PDF: https://arxiv.org/pdf/2612.05316v1
- Local PDF: pdf/2026-12-04_25_Amortized Mesh Adaptation on Surfaces using Graph Neural Diffusion.pdf

Many important challenges in modern scientific computing involve simulations on surfaces, including atmospheric fluid dynamics on a sphere in weather forecasting and membrane simulations in computational biology. Surface finite element methods (SFEM) are widely used to solve partial differential equations in these settings. However, balancing computational cost and accuracy remains challenging, with the choice of computational mesh playing a central role in this trade-off. Classical surface mesh relocation methods are restricted by their cost and by the surfaces they apply to. We provide an amortized mesh relocation algorithm for level set surfaces that adapts the computational mesh based on a graph neural network moving the nodes via attention-weighted diffusion, combined with a projection-retraction scheme to guarantee that the nodes remain on the surface. It is trained on the FEM error itself via adjoint calculations. The network is trained on simple constructed elliptic problems only. We supplement our methodology with a condition that guarantees that a diffusion step cannot tangle the mesh, and numerical experiments demonstrating performance, including transfer and generalisation across mesh sizes, geometries, topologies, and problem types, including learned surfaces and time-evolving surfaces.

## 26. Diffusion-Based View Synthesis Revisited

- Authors: Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.GR, cs.LG, cs.RO
- Relevance: 2.7848666690527555
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06207v1
- PDF: https://arxiv.org/pdf/2612.06207v1
- Local PDF: pdf/2026-12-04_26_Diffusion-Based View Synthesis Revisited.pdf

Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.

## 27. Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling

- Authors: Jiaquan Zhang, Yunbo Long, Pengze Li, Zihang Zeng, Xi Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.7563638456811166
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05460v1
- PDF: https://arxiv.org/pdf/2612.05460v1
- Local PDF: pdf/2026-12-04_27_Solving One Problem with Another_ Linear-Cost Diffusion for Long-Context Language Modeling.pdf

Long-context generation must integrate distant evidence while controlling the cost of repeated token prediction. We present LaLanD (Linear Attention Language Diffusion), which combines absorbing-mask diffusion with bidirectional RWKV-7 recurrence. Each round predicts unresolved tokens from the observed context and previously revealed answer tokens. Independently parameterized forward and reverse RWKV-7 streams are combined by a token- and feature-dependent gate. Noise-level modulation conditions the fused representation on the denoising stage. This design integrates visible evidence from both directions within each pass, while the evolving answer canvas supplies updated conditioning across rounds. LaLanD 1.3B, trained from scratch on 120B DCLM tokens, achieves lower masked-diffusion perplexity estimates on five of seven test corpora than published full-attention MDLM and DiffuMamba results at the same DCLM token budget. Its six-task zero-shot accuracy reaches 40.11%, competitive with the 7.2B RWKV-pretrained B$^3$D-RWKV and above DiffuMamba. LaLanD also leads DiffuMamba on 14 of 16 LongBench-derived tasks, including all seven reading tasks, and preserves a 64K-to-1K relative perplexity of 0.901 versus 21.720. With fixed-size recurrent states, its $K$ full-canvas denoising rounds require $O(K(H+N))$ sequence-mixing operations.

## 28. Multimodal Data Integration Stratifies Gastric Cancer and Highlights MERTK + Macrophages as a Potential Therapeutic Target

- Authors: Shiyu Chen, Yiwen Lu, Yujun Liu, Zheyi Chen, Bingqian Zhou, Shuna Wang, Yue Xi, Wenjing Diao, Lin Deng, Yiren Huang, Qiu Pan, Weinan Zhu, Chenyu Ma, Ruyi Yi, Pinting Pu, Yang Liao, Weisong Cao, Shihong Chen, Ju Qiu, Henry H. Y. Tong, Lisong Shen, Xin Zou, Jie Hao, Yingxia Zheng
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-03
- DOI: https://doi.org/10.1002/advs.79130
- Categories: Gastric Cancer Management and Outcomes, Single-cell and spatial transcriptomics, Cancer Immunotherapy and Biomarkers
- Relevance: 2.7545336455574807
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79130
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79130
- Local PDF: Not downloaded

Gastric cancer (GC) exhibits high heterogeneity that complicates patient stratification and treatment strategy. In this study, we developed POST (Precision Oncology guided by Single-cell Techniques), a multimodal framework integrating single-cell RNA-seq, bulk RNA-seq, spatial transcriptomics, and H&E pathological image to link patient stratification with therapeutic target prioritization. Leveraging the diagnostic counterpart of POST, patients are stratified into low-risk (LR) and high-risk (HR) subgroups by gene expression profiles, with distinct survival outcomes. The HR group has low sensitivity to chemotherapy/immunotherapy, with its tumor microenvironment displaying immunosuppressive features. MERTK+ macrophages were found enriched in HR tumors. Spatial analyses showed their proximity to dendritic cells (DCs), and consistent with reduced expression of antigen presentation-related molecules in dendritic cells in vitro. In patient-derived organoids retaining immune components, MERTK inhibition reduced cell viability both alone and in combination with chemotherapy or PD-1 blockade. An H&E-based deep learning classifier inferred transcriptome-defined POST subtypes, providing a potential route to pathology-based stratification. Together, POST extends established MERTK immunobiology to GC by connecting multimodal stratification, organoid combination-treatment evidence, and digital pathology. Our study demonstrates the potential utility of POST as a precision therapy tool for patient stratification and highlights MERTK+ macrophage as a potential therapeutic target in GC.

## 29. Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies

- Authors: Xujin Chris Liu, Connor Lane, Hassan Muhammad, Tanishq Abraham, Paul Scotti
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-05
- DOI: Unavailable
- Categories: cs.LG, eess.IV
- Relevance: 2.748329248660646
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04367v1
- PDF: https://arxiv.org/pdf/2612.04367v1
- Local PDF: pdf/2026-12-04_29_Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies.pdf

Preparing fMRI for foundation model training usually involves computationally expensive data cleaning and alignment steps, including nonlinear deformation of brains to a shared anatomical template. We test a minimalist approach that preserves brains' native shape and greatly simplifies the preprocessing pipeline, placing more burden on the foundation model. Our pipeline prepares the median participant's data in less than 16 minutes on one CPU core, enabling us to train the first fMRI foundation model on most of OpenNeuro's eligible data: 22,373 recording hours from 837 studies and approximately 30,000 participants. We evaluate the resulting model on seven classification tasks from the Brainmarks benchmark suite. We hypothesized that native-space pretraining would trail template-space pretraining at matched data scale and that scaling to more data would close the gap. Surprisingly, the two perform roughly on par, and at a fixed training budget, more data gives modest gains. Our work is an initial step toward large-scale native-space pretraining. We release our code, training-ready data shards, and pretrained weights. Code and data: https://github.com/SophontAI/native-fmri-pretraining. Weights: https://huggingface.co/medarc/native-fmri-pretraining.

## 30. SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits

- Authors: Shuquan Man, Huiping Zhuang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.746158680775138
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05225v1
- PDF: https://arxiv.org/pdf/2612.05225v1
- Local PDF: pdf/2026-12-04_30_SHARK_ A Sequential Head for Agentic Roadmaps over Evolving ToolKits.pdf

Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to execute. Toolkits also evolve after deployment, but planner updates often require retraining, replay, or growing textual memory. We introduce SHARK, an executor-grounded planner that shares the target model's frozen backbone. During training, SHARK retains teacher-proposed routes with positive target-executor outcomes and fits them with a compact sequential head. During inference, the head provides a non-binding roadmap before execution. The native LM head still generates arguments and revises actions from tool observations. This shared-backbone design removes the need for a separate planner LM. Recursive sufficient-statistic updates incorporate new tools without storing previous tasks. Across three executor families and two tool-use benchmarks, SHARK leads five of six settings and outperforms the strongest baseline by up to 6.64 percentage points. On a continual BFCL stream, SHARK improves AULC by 7.74 points over the strongest baseline without replay. Crossed planner-executor analysis confirms that useful planning depends on whether the executor can realize the roadmap. SHARK therefore provides executor-compatible global guidance and replay-free adaptation for evolving multi-tool agents.
