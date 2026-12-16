# Paper Daily Reading - 2026-12-16

## 1. Seamless integration of multi-conditioned spatial omics data into unified biomedical maps via soGCL

- Authors: Fangkun Yang, Ning Zhang, Pengpeng Su, Jiaye Yu, Tian Xu, Zhuang Zhuang, Jian Wang, Xiang Zhou, Jie Pan, Zhipeng Li, Siguo Wang, Zhen Cui, Qinhu Zhang, Yan-Bin Wang, Hai-Cheng Yi, Yu-An Huang, Zhu-Hong You, Qunlun Shen, Zhen-Hao Guo
- Source: openalex
- Venue type: journal
- Journal: Genome Medicine
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1186/s13073-026-01843-3
- Categories: Single-cell and spatial transcriptomics, Gene expression and cancer classification, Bioinformatics and Genomic Networks
- Relevance: 4.350326503798004
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1186/s13073-026-01843-3
- PDF: Unavailable
- Local PDF: Not downloaded

Spatial transcriptomics (ST) integration across heterogeneous conditions is important yet challenging. We present soGCL, a scalable spatial graph contrastive learning framework that constructs localized neighbor graphs and learns a unified latent space via a shared graph attention encoder. Gene expression and graph topology reconstruction provide auxiliary constraints. Across replicates, cross-organ, cross-platform, 3D, and interspecies comparisons, soGCL is comparable to the best baselines on several datasets in batch-effect removal, alignment, and biological specificity preservation. Embedding similarity provides exploratory developmental and aging insights. Furthermore, we validated the effectiveness of soGCL in a multi-slice colorectal cancer cohort. Code is available (https://github.com/CocoGzh/soGCL).

## 2. NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks

- Authors: Borun Shi, Alfred Clemedtson
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.983366047507151
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25112v1
- PDF: https://arxiv.org/pdf/2612.25112v1
- Local PDF: pdf/2026-12-16_02_NeoGFM_ A Prior-Fitted Graph Foundation Model for Node and Link Tasks.pdf

Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

## 3. Large Language Models as Graph Computational Solvers via Topology-aware Residual Attention

- Authors: Wei Zhuo, Siqiang Luo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-13
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.6044072696420635
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23088v1
- PDF: https://arxiv.org/pdf/2612.23088v1
- Local PDF: pdf/2026-12-16_03_Large Language Models as Graph Computational Solvers via Topology-aware Residual Attention.pdf

Large language models (LLMs) increasingly serve as general-purpose reasoning engines, yet they remain unreliable on graph computation tasks whose inputs are discrete, permutation-equivalent, and algorithmic. We propose TRACER, a post-training framework that turns LLMs into native graph computational solvers. Our central thesis is that graph computation failures arise from mismatches within the Transformer computation itself: token order obscures graph symmetries, self-attention is biased toward textual proximity instead of graph topology, and autoregressive decoding weakly constrains algorithmic traces. TRACER addresses these challenges at three coupled levels. At the input level, we introduce permutation-invariant graph encoding, which encourages the LLM to map different serialization variants of a graph to a shared internal graph representation, thereby preserving graph symmetries. At the representation level, we enhance self-attention with the Topology-aware Residual Attention mechanism to inject graph topological signals into the attention kernel. At the reasoning level, we employ process-reward RL to encourage faithful execution of graph algorithmic traces. Across linear-time, polynomial-time, and NP-complete graph tasks, TRACER delivers substantial gains over baselines. These results suggest that equipping LLMs with graph-aware internal computation offers a practical path toward reliable neural solvers for structured algorithmic reasoning.

## 4. Theta: A Foundation Model of Neural Networks

- Authors: Boris Knyazev, Urban Lutz, Damian Falk, David Jin, Aron Asefaw, Léo Meynent, Moritz Grävinghoff, Tobias Ettling, Konstantinos Tzevelekakis, Rico Städeli, Damian Borth
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL, cs.CV, cs.NE
- Relevance: 3.2777772854021983
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25075v1
- PDF: https://arxiv.org/pdf/2612.25075v1
- Local PDF: pdf/2026-12-16_04_Theta_ A Foundation Model of Neural Networks.pdf

Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, differentiable latent space and decodes latents back into functional weights. Although Theta is only pretrained with a reconstruction objective, it shows several capabilities out of the box: (i) Embedding, (ii) Reconstruction and refinement, and (iii) Latent optimization. Larger Theta models are better on most tasks, and at equal compute a larger model helps more than more training tokens.

## 5. On Data-Regularized Entropic Optimal Transport and Exponentially-Tilted Joint Diffusion Models

- Authors: Marco Bertolini, Tuan Le, Djork-Arné Clevert
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, math.ST
- Relevance: 3.274855743127519
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24153v1
- PDF: https://arxiv.org/pdf/2612.24153v1
- Local PDF: pdf/2026-12-16_05_On Data-Regularized Entropic Optimal Transport and Exponentially-Tilted Joint Diffusion Models.pdf

We show that any exponentially-tilted diffusion model trained on a joint distribution solves an entropy-regularized optimal transport (OT) problem with the data coupling as reference, which we denote ``data-regularized'' entropic OT problem. We show that our proposed solution is optimal with respect to shifted marginals and we derive its exact relation to the classical entropic OT plan through a mutual information identity. Thanks to the flexibility in choosing data couplings and cost functions, our framework readily applies across diverse domains in chemistry and biology that typically require computationally intensive OT or Schrödinger Bridge algorithms. Crucially, by training a single joint diffusion model with standard score matching, our approach avoids complex iterative training schemes while achieving near state-of-the-art performance on several challenging tasks: molecular detoxification (mapping toxic molecules to inactive counterparts), single-cell perturbation response prediction, and transition path sampling in molecular dynamics.

## 6. Synthetic Relational Priors (SRP) for Enhancing Relational Foundation Model Pretraining

- Authors: Xuanming Hu, Kyaw Hpone Myint, Pragya Srivastava, Alexandre G. R. Day, Pranab Mohanty, Giri Iyengar
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-07
- DOI: Unavailable
- Categories: cs.DB, cs.AI, cs.LG
- Relevance: 3.2053838277208646
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23023v1
- PDF: https://arxiv.org/pdf/2612.23023v1
- Local PDF: pdf/2026-12-16_06_Synthetic Relational Priors (SRP) for Enhancing Relational Foundation Model Pretraining.pdf

Privacy restrictions make large-scale access to real-world relational databases difficult, creating a critical data bottleneck for pretraining Relational Foundation Models (RFMs). While synthetic generators like PLUREL offer a workaround by creating databases from scratch, their simplified treatment of foreign-key connectivity, temporal dynamics, and missing values fails to capture the complex structural and distributional patterns of real datasets. To address this, we propose Synthetic Relational Priors (SRP), a novel framework for synthesizing relational databases that jointly models graph geometry and data distributions. SRP captures heterogeneous foreign-key connectivity using degree-corrected popularity parameters, models irregular temporal dynamics through continuous event-time sampling, and generates informative missingness using mixed mechanisms. Our results confirm that SRP successfully replicates real-world heavy-tailed topological structures, bursty temporal patterns, and diverse missingness behaviors. Quantitatively, SRP reduces an adversarial discriminator's detection AUROC by 4\% compared to the baseline, indicating that the synthesized relational structures and temporal patterns are significantly harder to differentiate from real-world data. Finally, when used to pretrain Relational Transformers, SRP consistently improves downstream zero-shot classification and regression performance, demonstrating its superior utility for scalable representation learning.

## 7. Reasoning Language Models: A Blueprint

- Authors: Maciej Besta, Julia Barth, Eric Schreiber, Ales Kubicek, Afonso Claudino Catarino, Robert Gerstenberger, Piotr Nyczyk, Patrick Iff, Yueling Li, Sam Houliston, Tomasz Sternal, Marcin Copik, Grzegorz Kwaśniewski, Jürgen Müller, Łukasz Flis, Hannes Eberhard, Zixuan Chen, H. Niewiadomski, Torsten Hoefler
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-14
- DOI: https://doi.org/10.1109/tpami.2026.3763604
- Categories: Topic Modeling, Natural Language Processing Techniques, AI-based Problem Solving and Planning
- Relevance: 3.067776026477783
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3763604
- PDF: https://arxiv.org/pdf/2501.11223
- Local PDF: pdf/2026-12-16_07_Reasoning Language Models_ A Blueprint.pdf

Reasoning language models (RLMs), also known as Large Reasoning Models (LRMs), such as OpenAI's o1 and o3, DeepSeek-R1, and Alibaba's QwQ, have redefined AI's problem-solving capabilities by extending large language models (LLMs) with advanced reasoning mechanisms. Yet, their high costs, proprietary nature, and complex architectures-uniquely combining reinforcement learning (RL), search heuristics, and LLMs-present accessibility and scalability challenges. To address these, we propose a comprehensive blueprint that organizes RLM components into a modular framework, based on a survey and analysis of all RLMworks. This blueprint incorporates diverse reasoning structures (chains, trees, graphs, and nested forms), reasoning strategies (e.g., Monte Carlo Tree Search, Beam Search), RL concepts (policy, value models and others), supervision schemes (Outcome-Based and Process-Based Supervision), and other related concepts (e.g., Test-Time Compute, Retrieval-Augmented Generation, agent tools). We also provide detailed mathematical formulations and algorithmic specifications to simplify RLM implementation. By showing how schemes like LLaMA-Berry, QwQ, Journey Learning, and Graph of Thoughts fit as special cases, we demonstrate the blueprint's versatility and unifying potential. To illustrate its utility, we introduce x1, a modular implementation for rapid RLM prototyping and experimentation. Using x1 and a literature review, we provide key insights, such as when multi-stage policy/value training is stable, and the importance of familiar training distributions. Finally, we discuss scalable RLM cloud deployments and we outline how RLMs can integrate with a broader LLM ecosystem. Our work demystifies RLM construction, democratizes advanced reasoning capabilities, and fosters innovation, aiming to mitigate the gap between "rich AI" and "poor AI" by lowering barriers to RLM design and experimentation.

## 8. BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget

- Authors: Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo, Gertjan J. Burghouts, Cees G. M. Snoek
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.0600024314497083
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25139v1
- PDF: https://arxiv.org/pdf/2612.25139v1
- Local PDF: pdf/2026-12-16_08_BanDiT_ Pruning Frozen Diffusion Transformers Once for Any Budget.pdf

Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.

## 9. Modular Representation Steering for Multi-Attribute LLM Alignment

- Authors: Chaojian Shi, Renhong Huang, Xulan Qiu, Jiawei Zhou, Yunsong Zhou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.004332620963408
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24285v1
- PDF: https://arxiv.org/pdf/2612.24285v1
- Local PDF: pdf/2026-12-16_09_Modular Representation Steering for Multi-Attribute LLM Alignment.pdf

Aligning large language models (LLMs) with multiple behavioral objectives from a certain corpus remains challenging, as joint optimization of attributes often leads to interference and trade-offs. While recent representation steering methods enable lightweight control over individual behaviors through hidden-state interventions, their composability for multi-attribute alignment remains underexplored. We present POLAR (Poly-attribute Alignment via modular Representation steering), a modular framework that composes independently trained alignment interventions within a frozen LLM. To mitigate conflicts between steering modules, we introduce calibrated and compatibility-aware intervention composition in hidden-state space. Experiments across heterogeneous alignment attributes show that POLAR achieves the best overall trade-off, with a 37.4% improvement in average rank over the strongest multi-attribute baseline while preserving response quality and controllability. The code and data will be publicly available.

## 10. Generative semantic multiplexing (SemaPlex) for accessible and scalable multiplexed fluorescence imaging

- Authors: Ihuan Gunawan, Moumitha Dey, Daniel Neumann, Felix V Kohane, Ying He, Erik H. W. Meijering, John George Lock
- Source: openalex
- Venue type: journal
- Journal: Nature Methods
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1038/s41592-026-03343-z
- Categories: Cell Image Analysis Techniques, Single-cell and spatial transcriptomics, Advanced Fluorescence Microscopy Techniques
- Relevance: 2.9885552418902437
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41592-026-03343-z
- PDF: https://www.nature.com/articles/s41592-026-03343-z.pdf
- Local PDF: pdf/2026-12-16_10_Generative semantic multiplexing (SemaPlex) for accessible and scalable multiplexed fluorescence imaging.pdf

Multiplexed fluorescence imaging enhances spatially resolved interrogation of complex, multimolecular cell processes that are insufficiently sampled using standard four- to five-plex imaging. Here we demonstrate generative ‘semantic multiplexing’ (SemaPlex), which is a simple experimental and deep learning strategy for amplifying marker plexity severalfold by semantically unmixing multiple markers combined per imaging channel, to improve accessibility and scalability for multiplexed imaging. We first characterize key determinants of SemaPlex performance, achieving precise computational multiplexing of two to eight markers synthetically mixed in one channel, facilitating enhanced cell phenotype classification. We then demonstrate practical SemaPlex application, acquiring ten markers over four channels (3 × 3-plex + 1) to efficiently emulate real multiplexed labeling. This permitted accurate reconstruction of quantitative single-cell phenotypic manifolds delineating cell cycle and mitotic dynamics, with internally validated error detection. Finally, we exemplify use of ‘semantic guides’—additional input channels that substantially enhance multiplexing fidelity. SemaPlex makes multiple-fold increases in fluorescence imaging plexity accessible, scalable and customizable, facilitating multiplexed imaging-based interrogation of complex cell biology.

## 11. Albus: Network-Aware Expert Localization and Dynamic Balancing with Unified Scheduling for MoE Serving

- Authors: Xuhao Lu, Kaidi Fu, Jianchao Tan, You Wu, Pingwei Sun, Yuchen Xie, Xunliang Cai
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-08
- DOI: Unavailable
- Categories: cs.DC, cs.AI
- Relevance: 2.9875930385319243
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23026v1
- PDF: https://arxiv.org/pdf/2612.23026v1
- Local PDF: pdf/2026-12-16_11_Albus_ Network-Aware Expert Localization and Dynamic Balancing with Unified Scheduling for MoE Serving.pdf

Mixture-of-experts (MoE) models expand the capacity of large language models by increasing the number of expert parameters while activating only a small subset for each token. This sparse activation allows model capacity to grow without a proportional increase in per-token computation. The resulting growth in model size increasingly requires serving systems to distribute experts across multiple nodes, where fast intra-node links and slower inter-node connections form a hierarchical network. Compared with single-node serving, this deployment amplifies cross-node communication costs and GPU load imbalance, limiting the inference efficiency of large MoE models. Existing load-balancing methods alleviate imbalance through redundant expert placement but do not sufficiently integrate hierarchical network topology into their load-balancing optimization. We present Albus, a system that jointly optimizes communication and load balancing for MoE inference on hierarchical networks. Albus introduces expert-locality enhancement and communication-aware load balancing to optimize routing and redundant expert placement. It combines these innovations with predictive scheduling and expert-replica prefetching adapted to hierarchical networks, forming a complete execution pipeline for MoE serving. Evaluations on GLM-4.7 and DeepSeek-R1 show that Albus maintains comparable accuracy to native inference across six benchmarks covering knowledge, reasoning, language understanding, and truthfulness. Compared with native SGLang inference, Albus achieves a 1.71x prefill speedup and 1.56x decode throughput.

## 12. Comparing tangible retinal image characteristics with deep learning features reveals their complementarity for gene association and disease prediction

- Authors: Michael J. Beyeler, Olga Trofimova, Dennis Bontempi, Jose Vargas Quiros, Ilenia Meloni, Bart J. Liefers, Adham Elwakil, Sacha Bors, Ian Quintas, Leah Böttger, Ilaria Iuliani, Sofía Ortín Vela, Federica Maria Conedera, Mattia Tomasoni, Ciara Bergin, Reinier O. Schlingemann, Caroline C. W. Klaver, Michael J. Beyeler, Ciara Bergin, Sven Bergmann, Dennis Bontempi, Sacha Bors, Leah Böttger, Bogdan Draganski, Adham Elwakil, Györgyi V. Hamvas, Janna Hastings, Ilaria Iuliani, Caroline C. W. Klaver, Ihor Kuras, Bart J. Liefers, Ilenia Meloni, Sofía Ortín Vela, David M. Presby, Ian Quintas, Jose Vargas Quiros, Marc Schindewolf, Reinier O. Schlingemann, Mattia Tomasoni, Olga Trofimova, David M. Presby, Sven Bergmann
- Source: openalex
- Venue type: journal
- Journal: Nature Genetics
- Publication status: published
- Publication date: 2026-12-15
- DOI: https://doi.org/10.1038/s41588-026-02837-y
- Categories: Retinal Imaging and Analysis, Retinal Diseases and Treatments, Retinal Development and Disorders
- Relevance: 2.9796343124686997
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41588-026-02837-y
- PDF: https://www.nature.com/articles/s41588-026-02837-y.pdf
- Local PDF: pdf/2026-12-16_12_Comparing tangible retinal image characteristics with deep learning features reveals their complementarity for gene asso.pdf

Deep learning is transforming medical image analysis, but the limited interpretability of model outputs and latent representations impedes clinical trust and biological insight. Here we show that RETFound, a recently developed retinal foundation model, complements clinically interpretable tangible image features (TIFs). Fine-tuned RETFound accurately predicted simpler TIFs, including vessel density (R 2 = 0.91–0.93), but performed worse for complex features, including vessel tortuosity (R 2 = 0.24–0.43), indicating limitations in characterization of retinal vasculature. Genome-wide association studies were conducted for RETFound latent variables, deep learning-predicted TIFs and measured TIFs. The latent variables showed numerous genetic associations, particularly with pigmentation pathways, but these associations showed little overlap with measured or predicted TIF associations. Models predicting blood pressure and body mass index performed best when all three feature sets were combined, suggesting that they provide complementary information. Overall, these findings indicate that integration of deep learning with interpretable retinal features could advance our understanding of retinal biology and inform diagnostic and prognostic tools.

## 13. SEA: Stateful Execution Environment for Conversational Big Data Analytics

- Authors: Rohit Kumar, Ajay Anil Kumar
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 2.9639952825154374
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24641v1
- PDF: https://arxiv.org/pdf/2612.24641v1
- Local PDF: pdf/2026-12-16_13_SEA_ Stateful Execution Environment for Conversational Big Data Analytics.pdf

Large language model (LLM) agents are increasingly applied to data analytics, but existing systems often treat each user request independently, leading to inefficiency and fragmented multi-turn interactions. We argue that effective agents must operate within environments that encode the inherent structure of the domain. In the case of conversational big data analytics, this structure follows a predictable workflow - from data discovery to subsetting, analysis, and presentation. This reframes the agent's role from complex, open-ended planning to a more tractable task: strategically selecting where to resume a structured process to maximize state reuse. To this end, we introduce the Stateful Execution Environment (SEA), a framework that models this workflow as a directed acyclic graph and separates high-latency data subsetting from low-latency insight generation. A dual-representation state model enables the LLM-based planner to reason over lightweight symbolic summaries while execution operates over full computational artifacts. On the new GloboMart benchmark for conversational analytics, SEA achieves over 95% planner accuracy, 84% end-to-end correctness, and a 36% reduction in latency for follow-up queries. Our results highlight a general design principle: structuring environments with workflow priors can make LLM agents more efficient, reliable, and transparent. Code: https://github.com/ajayanilkumar/SEA-Stateful-Execution-Environment-for-Conversational-Big-Data-Analytics . Data: https://huggingface.co/datasets/ajay-anil-kumar/Globo-Mart

## 14. RNAGenesis: a generative foundation model for functional RNA therapeutics

- Authors: Zaixi Zhang, Ruofan Jin, Linlin Chao, Guangxue Xu, Youjuan Wang, Yikun Zhang, Guowei Zhou, Di Yin, Yingqing Guo, Yaqi Fu, Yukang Yang, Kaixuan Huang, Xiaotong Wang, Junze Zhang, Yujie Yang, Qirong Yang, Ziyao Xu, E Weinan, Ruhong Zhou, Xiaomin Zhang, Mengdi Wang, Le Cong
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-14
- DOI: https://doi.org/10.1038/s41467-026-80093-8
- Categories: RNA and protein synthesis mechanisms, RNA regulation and disease, RNA Interference and Gene Delivery
- Relevance: 2.959026182436666
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80093-8
- PDF: https://www.nature.com/articles/s41467-026-80093-8_reference.pdf
- Local PDF: pdf/2026-12-16_14_RNAGenesis_ a generative foundation model for functional RNA therapeutics.pdf

Understanding RNA sequence-structure-function relationships is essential for therapeutic design. Here we introduce RNAGenesis, a generative RNA foundation model integrating sequence representation, structure prediction, and functional design. Trained on diverse non-coding RNAs, RNAGenesis combines a sequence encoder, query-based latent compression, and diffusion with inference-time alignment. It achieves state-of-the-art performance on 10 of 13 BEACON tasks and strong performance in RNA tertiary structure prediction. We introduce RNATx-Bench, comprising over 100,000 experimentally validated sequences, and demonstrate strong predictive performance across antisense oligonucleotides, siRNAs, shRNAs, circular RNAs, aptamers, and untranslated region variants. Experimental validation identifies an IGFBP3-binding aptamer with a dissociation constant of 4.02 nM and guide RNA scaffolds that improve CRISPR-Cas9, base editing, and prime editing, with up to 2.5-fold improvement in cytosine base editing. RNAGenesis provides a unified framework for RNA understanding and functional design.

## 15. Extracting Task-Specific Submodels from Large Language Models at the Neuron Level

- Authors: Jorge García-Carrasco, Alejandro Maté, Juan Trujillo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9586899479108637
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24055v1
- PDF: https://arxiv.org/pdf/2612.24055v1
- Local PDF: pdf/2026-12-16_15_Extracting Task-Specific Submodels from Large Language Models at the Neuron Level.pdf

Large language models (LLMs) handle many tasks, but serving a full model in a single-task pipeline wastes compute. Existing circuit-extraction methods build standalone submodels by removing entire attention heads or multilayer perceptron (MLP) blocks, a granularity too coarse for practical deployment budgets. We move extraction to individual MLP neurons, scoring channels with a task-margin objective and a Fisher-diagonal saliency, ranking them globally to set each layer's width, and removing them over 32 iterative steps. We evaluate indirect object identification, multiple-choice arithmetic addition, color copying, and science question answering across Llama-3.1-8B, Qwen3-4B, and Mistral-7B-v0.3, alongside a 27B-parameter scaling test on Qwen3.8-27B. On Llama-3.1-8B, deleting 16 of 32 MLP blocks saves 34.85% of floating-point operations (FLOPs) but drops accuracy to between 0.048 and 0.523; at the same 34.85% FLOPs reduction, our neuron submodel maintains 0.836 to 1.000, and the smallest submodel retaining 95% of parent accuracy saves 27.9% to 55.8% of FLOPs. Task specificity, measured as accuracy under own-task versus wrong-task calibration, is strong for arithmetic addition but unstable for color copying. Under white-box adversarial suffixes, attack success rates relative to the parent change by -11.6, +2.4, and +3.2 percentage points on Llama-3.1-8B and +1.4 to +3.7 on Mistral-7B-v0.3, whereas Qwen3-4B drops by 41.9 to 53.8 points ($p < 0.001$), an ordering clean decision margins do not explain. These findings establish neuron-level extraction as a practical way to build standalone single-task LLMs, while showing that clean accuracy alone guarantees neither behavioral isolation nor predictable adversarial robustness.

## 16. Where Does More Computation Help? Investigating Spatial Heterogeneity in Geospatial Forecasting with Looped Transformers

- Authors: Kaiqi Chen, Min Deng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9461483286062427
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23966v1
- PDF: https://arxiv.org/pdf/2612.23966v1
- Local PDF: pdf/2026-12-16_16_Where Does More Computation Help_ Investigating Spatial Heterogeneity in Geospatial Forecasting with Looped Transformers.pdf

Geospatial forecasting models increasingly account for spatial heterogeneity through location-specific representations, spatial dependencies, and model parameters, yet typically apply the same computational depth to all locations. Do different geographical locations benefit from different amounts of computation? Inspired by recent advances in large language models, we develop two looped Transformer architectures for geospatial forecasting, Mid-Loop and Tail-Loop, which repeatedly execute the middle and final spatial blocks, respectively. We evaluate both architectures under training from scratch and loop conversion on eight datasets. First, computational gains saturate rapidly, with 25 of 32 configurations reaching near-optimal overall forecasting accuracy by depth two at their primary horizons. The near-optimal band allows 0.2% of depth-one mean absolute error (MAE) above the minimum. Second, the benefits of additional computation exhibit spatial heterogeneity, spatial clustering, and non-monotonic variations with forecast horizon. In New York taxi forecasting, the proportion of locations reaching computational saturation at depth four rises from 2.3% at 30 minutes to 55.5% at three hours and then falls to 3.8% at six hours. Third, fixed location-specific depths improve MAE by at most 0.324% across Native Tail-Loop models, but spatially adaptive depth allocation offers substantial potential for computational savings. At the same overall accuracy requirement, spatially adaptive depth allocation could reduce theoretical recurrent node updates relative to uniform depth in 15 of 32 configurations, including nearly 50% in New York taxi forecasting at the 0.2% error tolerance. These findings reveal a computational dimension of spatial heterogeneity and provide empirical guidance for developing spatially adaptive geospatial forecasting models.

## 17. LLMs can discover symbolic features by looking at the weights of trained neural networks

- Authors: Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.SC
- Relevance: 2.939745351426559
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24624v1
- PDF: https://arxiv.org/pdf/2612.24624v1
- Local PDF: pdf/2026-12-16_17_LLMs can discover symbolic features by looking at the weights of trained neural networks.pdf

Artificial neural networks can learn meaningful scientific concepts when trained on scientific data. However, these concepts are encoded in millions of weights that are unreadable through the eyes of humans. In this work, we investigate whether large language models (LLMs) can retrieve such concepts from the weights of trained networks in the form of human-understandable symbolic features. We use GPT~6.1 sol ultra to examine the weights of eight supervised classifiers and twelve unsupervised scalar embedding models, and compare its interpretations with those obtained by human symbolic-gradient analyses. Given only the weights and activation functions between hidden layers, the LLM reconstructs the networks and recovers quantities including classifier decision boundaries, symmetry invariants and conserved quantities. The LLM struggles in cases where the network is trained on data with ambiguous ground truths and when multiple features interplay within the trained neural networks. Our results demonstrate that a language model equipped with numerical tools can recover symbolic features from trained neural network weights, while also highlighting the limits of such an interpretation.

## 18. Scraping with Jev: hybrid web extraction with structured decisions

- Authors: Harshee Jignesh Shah, Vaibhav Mishra, Jiya Jignesh Shah
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-10
- DOI: Unavailable
- Categories: cs.IR, cs.AI, cs.CL
- Relevance: 2.912462802368576
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23053v1
- PDF: https://arxiv.org/pdf/2612.23053v1
- Local PDF: pdf/2026-12-16_18_Scraping with Jev_ hybrid web extraction with structured decisions.pdf

A growing fraction of production data pipelines, retrieval systems, and language-model agents depend on structured information extracted from the public web. The dominant implementation calls a large language model (LLM) once per page to produce typed records. This substitutes inference workload for parsing workload: cost scales with traffic, outputs vary across runs, and the model occasionally emits values absent from the source page. We revisit classical supervised wrapper induction and pair it with a structured decision model (Jev) whose typed quality flag is used not just as a signal but as a dispatcher: pages Jev marks "healthy" are returned by the deterministic extractor; the rest are re-extracted with an LLM. On 8,000 held-out pages across all eight SWDE verticals, the dispatched hybrid achieves mean per-page F1 of 0.709, versus 0.591 for the deterministic extractor alone and 0.556 for zero-shot gpt-4o-mini alone through the same API gateway. A hierarchical bootstrap over sites and pages gives 95% CIs on the F1 difference of [+0.054, +0.191] against the deterministic baseline and [+0.106, +0.205] against the LLM baseline; both are strictly positive. Dispatch achieves this at $0.88 per 1,000 pages, roughly 2.3x cheaper than always calling the LLM. The ordering of per-page F1 by Jev's flag is monotonic in every vertical. We release the code and a Model Context Protocol tool.

## 19. RuleZero: Rule-First Self-Play for Visual Reasoning

- Authors: Yuan Zhang, Junwen Pan, Qizhe Zhang, Tao Huang, Jinchang Xu, Kuan Cheng, Wen Zhou, Shanghang Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.904458312779123
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23921v1
- PDF: https://arxiv.org/pdf/2612.23921v1
- Local PDF: pdf/2026-12-16_19_RuleZero_ Rule-First Self-Play for Visual Reasoning.pdf

Self-play has emerged as a key paradigm for large language models to achieve recursive self-improvement through self-generated reasoning tasks. However, existing self-play methods for vision-language models rely on external image collections or pseudo-labels. The reliance on pre-collected images inherently constrains the scope of generated tasks, while majority-voted pseudo-labels restrict the model's learning to collective consensus, ultimately bottlenecking its improvement potential. In this work, we present RuleZero, a Rule-first Self-Improvement framework that enables VLMs to boost their reasoning capabilities via verified labels, requiring zero pre-collected visual data or human intervention. Specifically, RuleZero employs three co-evolving roles initialized from a single base VLM: a Proposer that plans task rules, a Synthesizer that programmatically renders rule-governed visual tasks (e.g., grid transformations) with code-verified golden labels, and a Solver that resolves challenges through multimodal reasoning. Furthermore, the rule-first formulation enables Modality Mirror Views: information-equivalent textual and visual encodings of the same task. Based on these views, we introduce a Visual Bridging Reward that prioritizes instances solvable through textual descriptions but challenging when presented visually, reducing reliance on modality-specific shortcuts. Finally, the three roles are trained using Group Relative Policy Optimization, with visual bridging rewards for the Proposer and Synthesizer and correctness rewards for the Solver. Experiments show that RuleZero achieves substantial gains in spatial intelligence, mathematics, and code with absolute zero data, demonstrating generalization beyond its self-generated visual reasoning tasks.

## 20. Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding

- Authors: Rui Guo, Xiandong Zhao, Tiantian Han, Lu Tian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.882353849226172
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23699v1
- PDF: https://arxiv.org/pdf/2612.23699v1
- Local PDF: pdf/2026-12-16_20_Feeding Draft Models Richer Target Features_ Sparse Feature Fusion and Slot Mixing for Speculative Decoding.pdf

Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution. Despite the computational benefits of eliminating sequential drafting, the resulting one-pass design creates two structural challenges: the drafter must gather rich target context at once without excessive capture and aggregation overhead, and differentiate all mask slots without iterative feedback. In response, we present DFusion, a plug-and-play architecture that co-designs training and serving to address both bottlenecks. SSM (Sparsity-driven Source Mixing) enriches target-feature conditioning and learns sparse source mixtures, which are accumulated directly in the target forward pass to reduce serving overhead. SlotMix introduces signed per-channel slot operators at residual boundaries, enabling efficient differentiation of draft slots. In addition, DFusion can be smoothly integrated into mainstream block-parallel drafter architectures, including DFLASH2, DSpark, and Domino, in a plug-and-play manner. Through a prototype implementation on SGLang and comprehensive experiments with Qwen3-4B on six benchmarks, DFusion improves acceptance length by up to 5.9% and output TPS by up to 13.8% compared with state-of-the-art block-parallel drafters.

## 21. DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding

- Authors: Steven Lee, Xudong Yang, Yurun Miao, Gang Kou, Jiang Zhu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.871516921374324
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23924v1
- PDF: https://arxiv.org/pdf/2612.23924v1
- Local PDF: pdf/2026-12-16_21_DraftBridge_ Bridging Neural Drafts and Context Reuse for Speculative Decoding.pdf

Speculative decoding reduces large language model (LLM) inference latency by drafting tokens that a target model verifies in parallel. In code editing, program repair, and multi-turn dialogue, outputs often copy long passages from the request's context, but a few newly generated tokens can break the prefix match that retrieval-based drafting needs. We introduce DraftBridge, a drafter-agnostic retrieval extension that attaches to an existing neural drafter (the host). DraftBridge uses prefixes of the host's draft as exact-match queries into the prompt and committed output, merges the retrieved continuations with the host's candidates into one shared-prefix tree under a common verification budget, and skips the host draft when a retrieved continuation is available and the host's measured drafting cost is high. One fixed rule serves every host. We attach DraftBridge to five hosts from four drafter families (independent draft model, EAGLE-3, SWIFT, DFlash, and CaDDTree) on two 8B targets. On CanItEdit and HumanEvalFix, it speeds up all 20 host-model-dataset settings by 1.05-3.83x over the unmodified host, reaching 8.73x over autoregressive decoding on Llama-3.1-8B. On the general-purpose Spec-Bench suite, DraftBridge accelerates seven of ten host-model settings by up to 1.15x (and up to 1.17x on multi-turn and input-grounded subtasks) while preserving baseline throughput on the remaining block-diffusion hosts. With EAGLE-3, DFlash, and CaDDTree, the augmented host is faster than all five retrieval methods we run standalone.

## 22. CAPE-MoE: Context-Adaptive Pooling of Experts for On-Device Language Models

- Authors: Dongsheng Xu, Boheng Chen, Shuai Cao, Yu You, Hanyu Hu, Libin Cen, Erdeji Sun, Yixuan Liao, Xiaoxin Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.852712830278264
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24005v1
- PDF: https://arxiv.org/pdf/2612.24005v1
- Local PDF: pdf/2026-12-16_22_CAPE-MoE_ Context-Adaptive Pooling of Experts for On-Device Language Models.pdf

On-device models still lag behind frontier large language models, particularly on smartphones constrained by DRAM capacity, bandwidth, computation, and power. Coarse-grained subnetwork selection and dynamic expert loading enable larger models under tight memory budgets, but fixed subnetworks can compromise quality by limiting token-level routing, while dynamic loading incurs weight-transfer overhead during prefill and decoding. We propose CAPE-MoE (Context-Adaptive Pooling of Experts), which constructs a shared expert pool for each segment. The router retains the anchor token's top-ranked experts and selects the remaining candidates by combining the anchor's scores with the preceding segment's mean routing probabilities. Each token then selects its own subset of experts from the pool. At the SwiftKV boundary, a second routing stage uses representations updated by preceding MoE layers to select experts for subsequent layers. SwiftKV constructs their KV caches from the same boundary representations, reducing prefill computation while retaining full-depth decoding. At matched expert-weight traffic per generated token, CAPE-MoE outperforms Static S-MoE (S=16) on six of seven benchmarks after 300B-token pretraining and all six after instruction tuning, with comparable theoretical decoding throughput.

## 23. IG-FM: Imputation-Guided Flow Matching for Multivariate Time-Series Generation

- Authors: Ling Cheng, Kexin Wei, Viktor Schlegel, Qian Shao, Anna Bird, Wei Wei, Nick Oliver, Anil Anthony Bharath
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8340496991605892
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23917v1
- PDF: https://arxiv.org/pdf/2612.23917v1
- Local PDF: pdf/2026-12-16_23_IG-FM_ Imputation-Guided Flow Matching for Multivariate Time-Series Generation.pdf

High-fidelity multivariate time-series generation requires preserving not only per-channel marginals and temporal dynamics, but also cross-channel dependencies and latent factor structure. We propose IG-FM (Imputation-Guided Flow Matching), a generative flow-matching framework that uses imputation as an auxiliary task. Under the flow matching framework, at each step, a shared flow velocity predictor (analogous to the noise predictor in Denoising Diffusion Probabilistic Models-DDPM) is trained with both an unconditional generation loss and a masked conditional velocity loss. The auxiliary branch randomly masks observed cells across variables and time, conditions on the remaining cells, and predicts the clean-data velocity on the hidden targets, while a detached clean-sample estimate from the unconditional branch is reused as a soft prior. We further introduce bottleneck decorrelation and cross-correlation-map regularization to encourage non-redundant, correlation-aware latent factors. On four public multivariate time-series benchmarks, IG-FM achieves the best result in 14 of 16 headline comparisons, outperforming the strongest baseline with an average reduction of 45.4% in Context-FID, while obtaining the best predictive score on all four datasets and the best correlation score on three of four datasets. Long-horizon, ablation, and feature- and population-level analyses further indicate that the gains are mainly driven by the imputation-guided co-task and extend to temporal, marginal, and cross-channel dependency statistics.

## 24. SIEVE: Scalable Interpretability & EValuation Engine

- Authors: Jonathan F. Jao, Victoria R. Li, Yuxin Xie, Edward Sun, Nattaput Namchittai, Andrew Kyle Lampinen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-14
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.DC
- Relevance: 2.8200696839103454
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24307v1
- PDF: https://arxiv.org/pdf/2612.24307v1
- Local PDF: pdf/2026-12-16_24_SIEVE_ Scalable Interpretability & EValuation Engine.pdf

Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don't have to. SIEVE's scheduler launches jobs by scaling them across a CPU plane, and a GPU plane serves activations from leased GPU pools behind one API. Jobs that need activations are admitted only while their model has ready GPU replicas. Datasets are frozen and content-addressed, so training jobs that fit interpretability models can be traced back to their source data. Over 84 days, our deployment of SIEVE ran over three thousand red-teaming audits and two thousand data-generation runs, training more than eight thousand model probes on 11 base models. One sweep of 1,076 audits, 437 run-hours (18 days run back to back), finished within 42.5 hours of launch. SIEVE has more than 10 active deployments, supporting an agent MCP server and a user-tested front-end web portal. Third-party researchers already use our software to accelerate LLM auditing, internal understanding, and catalog experiments.

## 25. HistGroup: Decomposing Ranking Gains in Temporal Knowledge Graph Forecasting

- Authors: Kaiyuan Hou, Jiahao Zhong, Hongdan Zheng, Hang Qi, Pei Yin
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: stat.AP, cs.LG
- Relevance: 2.8122248420001785
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23951v1
- PDF: https://arxiv.org/pdf/2612.23951v1
- Local PDF: pdf/2026-12-16_25_HistGroup_ Decomposing Ranking Gains in Temporal Knowledge Graph Forecasting.pdf

In temporal knowledge graph forecasting, even random tie breaking can improve mean reciprocal rank (MRR) under average-rank evaluation. Gains over historical baselines therefore do not establish whether a forecaster can distinguish among candidates that history leaves tied. We introduce HistGroup, a model-agnostic framework for evaluating within-group discrimination via conditional score reassignment. History determines which candidates can exchange scores, while the forecaster determines which global ranks they can occupy. For each filtered query, HistGroup uniformly reassigns scores among candidates with equal historical support, such as pair or directed triple presence or count, preserving each group's potentially nonconsecutive global ranks. Averaging global reciprocal ranks across the answer's group yields its expected reciprocal rank in $O(n\log n)$ time per query, handling ties without retraining or Monte Carlo sampling. This expectation decomposes MRR gain into the assignment gap (observed minus expected MRR) and the gain retained under reassignment. Residual fusion, adding two predictors' weighted score difference to pair memory, outperforms pair memory on ICEWS14, ICEWS18 and YAGO despite negative assignment gaps under pair presence. Switching to directed triple presence reverses the gap in every ICEWS fit without changing predictions. Among queries with peers under all four references, familiar partners lacking the queried triple account for 95.3% and 93.7% of this shift on ICEWS14 and ICEWS18. At fixed component scores and weight, removing subtraction improves MRR and filtered Hits@1 in every ICEWS14 and YAGO fit, with within-group assignment providing over 99.5% of the MRR gain.

## 26. Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets

- Authors: Vitalii Bondar, Vira Babenko
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7969186440982483
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24199v1
- PDF: https://arxiv.org/pdf/2612.24199v1
- Local PDF: pdf/2026-12-16_26_Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets.pdf

Flow-matching image generators sample by integrating an ordinary differential equation, and every integration step costs one network function evaluation (NFE). The study evaluates velocity-profile rescheduling of pretrained models at small step budgets and determines how the best profile depends on the model and the budget. Unlike nonuniform grids designed for diffusion models, the grid of a pretrained flow-matching text-to-image model is set here by a polynomial velocity profile composed with the model's native time shift; this allowed nonlinear profiles to be used with Stable Diffusion 3.5 without retraining. Six profiles were tested on Stable Diffusion 3.5 Medium with the Parti and DrawBench prompts at 2-100 NFE and on a pretrained CIFAR-10 model. With 4 NFE, the ease-in-out profile raised CLIPScore on Parti and DrawBench by 1.52 and 0.94 points over the linear profile and by 3.95 and 2.87 points over the native schedule; with 6 NFE it matched the native schedule run with 8. At 16-24 NFE its images were visibly more complete and detailed, and it matched the linear profile's peak signal-to-noise ratio to the 100-NFE image with about half the steps. Braking profiles were the worst choice for Stable Diffusion 3.5 up to 24 NFE, although on CIFAR-10 a braking profile gave the best Fréchet Inception Distance from 24 NFE on. The practical significance is a saving of network evaluations at no training cost.

## 27. Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering

- Authors: Songjie Wu, Jingru Tan, Dongxing Mao, Alex Jinpeng Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.790511158388405
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24132v1
- PDF: https://arxiv.org/pdf/2612.24132v1
- Local PDF: pdf/2026-12-16_27_Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering.pdf

Autoregressive (AR) models have emerged as a unified framework for vision-language understanding and generation, demonstrating strong semantic planning and instruction-following capabilities. However, AR models remain less reliable than diffusion models in text rendering. Discrete visual tokenizers discard local details during vector quantization (VQ), while prior work mainly addresses this issue by designing stronger tokenizers, which typically requires retraining or adapting the AR backbone when the tokenizer interface changes. We take a fundamentally different route: mapping internal VQ-domain features into a continuous VAE latent space for more faithful reconstruction. Specifically, we propose Discrete-to-Continuous Latent Mapping (D2CM), a plug-and-play latent mapping framework that alleviates the tokenizer-side reconstruction bottleneck without modifying the pretrained AR model or tokenizer. D2CM injects complementary VQ-domain features into a frozen diffusion backbone through a ControlNet-style residual pathway, leveraging its latent generative prior without finetuning the backbone. Since only the post-hoc mapping branch is trained, D2CM substantially reduces the training cost compared with AR retraining or training a new tokenizer. Experiments across Janus Pro, TAR-7B, and Lumina-mGPT with LlamaGenVQ and ChameleonVQ show that D2CM consistently improves OCR-oriented text fidelity while preserving reconstruction quality. For example, D2CM improves OCR accuracy from 56.62% to 80.10% on StyledTextVisionBlend with fine-tuned Janus Pro at 512 resolution, and from 35.72% to 50.06% on StyledTextSynth with fine-tuned Lumina-mGPT at 1024 resolution.

## 28. MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series

- Authors: Gatien Chenu, Yohann Perron, Ibrahim Fayad, Philippe Ciais, Loic Landrieu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.78614332402884
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24898v1
- PDF: https://arxiv.org/pdf/2612.24898v1
- Local PDF: pdf/2026-12-16_28_MOSS_ Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series.pdf

Satellite image time series (SITS) provide rich temporal information, but their spatial resolution is often insufficient to map fine-scale structures such as buildings, roads, and field boundaries. We investigate super-resolved semantic segmentation (SRSS) from SITS, leveraging temporal observations to recover fine-scale spatial information and generative modeling to produce realistic structures where observations remain ambiguous. We introduce MOSS (Multi-tempOral Super-resolved Segmentation), a family of two models: MOSS-LITE, a lightweight baseline model providing accurate predictions at low computational cost, and MOSS-FLOW, a conditional discrete flow matching model generating sharp, spatially realistic semantic maps. We establish a comprehensive benchmark for SRSS by extending existing datasets with new temporal observations and high-resolution annotations, covering six datasets across diverse segmentation tasks and target resolutions. Our experiments demonstrate the critical role of temporal information for segmentation accuracy and show that generative modeling substantially improves distributional realism and boundary localization while maintaining competitive semantic accuracy. Datasets, code, and models checkpoints are available.

## 29. How Far Can Associative Learning Take a Pretrained Language Model?

- Authors: Maxwell Fung, Arman Omidvar
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.779253917925214
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.23547v1
- PDF: https://arxiv.org/pdf/2612.23547v1
- Local PDF: pdf/2026-12-16_29_How Far Can Associative Learning Take a Pretrained Language Model.pdf

Recent in-place inference-time training methods on Large Language Models (LLMs) have demonstrated improved long-context reading comprehension and basic fact recall. These inference-time training methods update the MLP's incoming weights as soon as its activations are computed, learning by strengthening associations between concepts in the text, rather than through prediction error. This raises the question: how far can associative learning take an LLM? In this work, we introduce the Hebbian Update, and investigate the extent of new capabilities LLMs can acquire by learning through it. We ran 3 experiments on Qwen2.5-1.5B to investigate this. 1) We invented 512 facts. Qwen performed associative updates as it read each complete fact. Compared to the frozen Qwen accuracy of 0%, the updated model recalled 98.4% of newly assigned facts (504 of 512), storing 32 facts at a time. But can it teach LLMs more complex, generalized behaviors beyond fact memorization? 2) We test this by inventing new math operators, then we attempt to teach it to the LLM. Across nine rule-symbol combinations, accuracy on held-out expressions rose from 3.0% to 66.5% after training on solved examples and to 81.0% after rule-guided training. This shows that LLMs are capable of learning complex, generalized concepts, using inference-time associative updates. 3) Lastly we investigate whether LLMs can recall large bodies of text through only associative learning. Compared to the baseline frozen model which only recalled 1.1% of tokens across the stories, the updated model could perfectly recite 100% of stories starting from their titles. These experiments extend prior work by showing that associative updates can support learning beyond factual recall, achieving performance comparable to AdamW at substantially lower update costs.

## 30. Tangram-DGU: Benchmarking Design Generation and Understanding in Multimodal Large Language Models

- Authors: Zeping Li, Martin Bell, Fang Chen, Richard Cartwright, Catarina Moreira, Aninda Saha
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.CL
- Relevance: 2.7792356315898097
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.24433v1
- PDF: https://arxiv.org/pdf/2612.24433v1
- Local PDF: pdf/2026-12-16_30_Tangram-DGU_ Benchmarking Design Generation and Understanding in Multimodal Large Language Models.pdf

Real-world design requires arranging elements in appropriate spatial configurations so that the resulting composition is both geometrically coherent and semantically expressive. Human observers naturally group spatially proximate elements into perceptual wholes, allowing meaning to emerge from their composition. Multimodal Large Language Models (MLLMs) are rapidly reshaping design workflows, yet their ability to generate and understand such compositional designs has not been systematically evaluated. We introduce Tangram-DGU, a benchmark for design generation and understanding using abstract tangram designs. Tangram-DGU comprises two task families and six complementary tasks. Design Generation includes Open-Ended Design, Partial Completion, and Misplacement Repair, assessing whether models can construct and revise geometrically valid and semantically meaningful designs. Design Understanding includes Piece Naming, Partition Naming, and Piece Assignment, examining semantic grounding and part-whole reasoning at different levels of abstraction. We evaluate six open-source models spanning multiple scales and two proprietary models. Our results show that performance does not scale monotonically with model size. Multimodal input generally benefits design understanding, whereas its effect on design generation varies substantially across models. Moreover, even the strongest models exhibit considerable differences from the human reference levels in both design generation and understanding.
