# Paper Daily Reading - 2026-12-18

## 1. Semantic Geometries of Data via Speciation Transitions in Diffusion Models

- Authors: Tatum Middleton, Mert Okyay, Yifan F. Zhang, Xun Gao, Guangkuo Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, cond-mat.stat-mech
- Relevance: 3.5493250413250834
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25919v1
- PDF: https://arxiv.org/pdf/2612.25919v1
- Local PDF: pdf/2026-12-18_01_Semantic Geometries of Data via Speciation Transitions in Diffusion Models.pdf

Recent studies of speciation transitions show that diffusion models commit to semantic classes within narrow noise windows. Motivated by this phenomenon, we define a "semantic geometry" among classes from pairwise forward--backward transitions, in which an image is noised and then denoised: similar classes exchange at low noise, dissimilar ones at high noise. We theoretically show that this semantic geometry is naturally connected to the spacetime Fisher--Rao metric of diffusion dynamics, a principled but costly-to-compute geometry of the denoising process. On CIFAR-10, semantic geometry yields a reproducible leading hierarchy that is not ultrametric: categories do not nest cleanly, and some classes lie close to several groups at once. This structure persists across disjoint training on data subsets, distinct model architectures and noise schedules, and even the purely memorizing empirical posterior. Our results position forward--backward transitions as an operational probe of the semantic structure of a data distribution, one that is robust against architecture choice and data scarcity.

## 2. Semantics over structure - on the importance of Grounding Concept Embeddings

- Authors: Davide Cavicchini, Yesun-Erdene Jargalsaikhan, Fausto Giunchiglia, Jacopo Staiano
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.376451901859876
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26993v1
- PDF: https://arxiv.org/pdf/2612.26993v1
- Local PDF: pdf/2026-12-18_02_Semantics over structure - on the importance of Grounding Concept Embeddings.pdf

Large Language Models (LLMs) acquire world knowledge implicitly through textual patterns, resulting in latent representations that are opaque, difficult to inspect, and challenging to edit. This work investigates whether curated Knowledge Graphs (KGs) can serve as a controlled, editable semantic layer to ground these models. Using the Universal Knowledge Core (UKC), we generate Knowledge Graph Embeddings (KGEs) and test their ability to replicate the geometric structures, such as hierarchical orthogonality, found in LLM representations. To distinguish between genuine semantic alignment and mere high-dimensional artifacts, we introduce a "scrambled" version of the UKC that preserves graph statistics while destroying semantic relations. Our results demonstrate that while KGEs can successfully recreate the geometric properties of both true and scrambled worlds, the alignment between KGEs and LLM embeddings depends on the semantic integrity of the underlying graph. These findings suggest that curated knowledge bases can act as a valid semantic layer that is, by construction, inspectable and editable; a property we argue makes it a promising direction for correcting LLM representations.

## 3. RSIGraph: A Recursively Self-Improving Planner for Scalable Graph Reasoning

- Authors: Amal Alamri, Jiaming Cui
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-09
- DOI: Unavailable
- Categories: cs.AI, cs.MA
- Relevance: 3.3621863390246753
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25152v1
- PDF: https://arxiv.org/pdf/2612.25152v1
- Local PDF: pdf/2026-12-18_03_RSIGraph_ A Recursively Self-Improving Planner for Scalable Graph Reasoning.pdf

Large language models (LLMs) have demonstrated strong capabilities in mathematical reasoning, yet graph algorithmic tasks remain challenging, particularly as graph size and topological complexity increase. A natural approach is to partition a graph into subgraphs and distribute the resulting reasoning subtasks across a multi-agent system. However, the effectiveness of this divide-and-conquer strategy depends critically on graph partitioning and task decomposition. The structural information needed for reasoning varies with both the graph topology and the query, making a single fixed decomposition strategy poorly suited to diverse tasks. To address this challenge, we propose RSIGraph, a recursively self-improving planner that refines explicit agent skills for graph partitioning through execution feedback. Specifically, the planner produces task-aware partitions, decomposes the original problem into subgraph-specific questions, and assigns these questions to specialized agents for local reasoning. A master agent then combines their outputs with inter-subgraph information to reconstruct the final solution. Through successive rounds of skill evolution, RSIGraph improves how reasoning is organized, reducing the burden on individual agents while preserving the structural relationships required for global inference. Extensive experiments show that RSIGraph consistently outperforms existing methods across diverse tasks and scales, especially on larger instances where direct end-to-end reasoning is less reliable.

## 4. Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis

- Authors: Shilong Zhang, Shoufa Chen, Yatai Ji, Hui Ding, Wei Peng, Fanny Yang, Lu Guo, Mindi Yuan, Wei Liu, Ping Luo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.MM
- Relevance: 3.208615353580504
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27231v1
- PDF: https://arxiv.org/pdf/2612.27231v1
- Local PDF: pdf/2026-12-18_04_Noisy Latent Semantics Matter_ Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis.pdf

The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean latents with pretrained representations mitigates this tension. We further argue that improving the representations of noisy latents is the key to pushing the reconstruction-diffusability frontier. Guided by this insight, we design noisy semantic learning, which uses a semantic denoiser to align noisy latents with pretrained representations. We identify and overcome four obstacles (information hacking, high-noise bias, clean-target confusion, and channel imbalance), unlocking its potential to shift the trade-off. Moreover, we establish a principle for choosing and even combining representation targets: a target that excels at an understanding task (e.g., text, motion, faces, or hands) helps improve the corresponding diffusability. With these designs, our NoLA (Noisy Latent Alignment) VAEs substantially raise the reconstruction-diffusability upper bound for both images and videos against community-released VAEs. The approach also extends naturally to other modalities such as speech.

## 5. Extending proteomic accessibility to transcriptome-only single-cell data through adaptive consensus learning

- Authors: Bo Li, Chen-Yang Li, Yong-Jia Hong, Xiao-Fei Zhang
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1101/gr.281694.125
- Categories: Single-cell and spatial transcriptomics, Advanced Proteomics Techniques and Applications, Bioinformatics and Genomic Networks
- Relevance: 3.143772927927695
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.281694.125
- PDF: Unavailable
- Local PDF: Not downloaded

Proteins are central to cellular function and key markers of immune and developmental states. However, protein-resolved single-cell datasets remain scarce due to the high cost and technical complexity of assays. Consequently, millions of transcriptomes lack proteomic accessibility, and RNA-protein prediction remains a major bottleneck owing to the inconsistent performance of existing computational approaches. Here, we present AdaPro, an adaptive consensus learning framework that reformulates RNA-protein prediction as an optimization problem rather than a static ensemble task. AdaPro first normalizes heterogeneous predictions from diverse base methods and then employs an iterative reweighting procedure that progressively refines consensus profiles and method-specific weights. This strategy amplifies base predictors with mutually consistent predictions and suppresses those that diverge. Across benchmarks involving limited references, dropout noise, batch variation, and biological heterogeneity, AdaPro consistently outperforms the evaluated baselines. In real scRNA-seq applications, it recovers biologically coherent marker patterns, preserves inter-cell-type structure, and resolves intra-cell-type diversity. Collectively, AdaPro provides an optimization-based, adaptive, and interpretable consensus framework for robust RNA-protein prediction.

## 6. Residual-Space Programming: Bringing LLMs into Statistical Model Revision

- Authors: Lingyou Pang, Lei Huang, Jianyu Lin, Tianyu Wang, Carey E. Priebe
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: stat.ML, cs.LG
- Relevance: 3.1026385332097117
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25608v1
- PDF: https://arxiv.org/pdf/2612.25608v1
- Local PDF: pdf/2026-12-18_06_Residual-Space Programming_ Bringing LLMs into Statistical Model Revision.pdf

How can a large language model strengthen white-box statistical modeling without acting as a black-box predictor or surrendering formal error control? We introduce residual-space programming (RSP), which keeps every distributional model as an explicit probabilistic expression graph. One reverse-mode sweep returns the score residuals at all nodes. We use them to rank structural edits and locate latent effects before joint refitting. The deterministic search (RSP-Base) requires no language-model calls. Two blind calls in RSP-LLM enlarge the model class by proposing new features, leaving estimation and testing unchanged. Domain constraints in RSP-Rules restrict the same class. We use the node scores to estimate the gain from relaxing a constraint. A graphical test controls familywise error in model selection. To assess which edits contribute to the final fit, RSP-Certify undoes selected rewrites and refits the reduced models. Over the resulting dictionary, we give simultaneous finite-sample lower bounds on the weight an optimal predictive mixture assigns to models retaining a given structure. For each LLM studied, we identify tasks on which these bounds certify that every optimal mixture must retain LLM-proposed features.

## 7. AlignDiag: Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training Migration

- Authors: Tianyi Zhou, Zhixin Wang, Junwei Chen, Siyuan Feng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-14
- DOI: Unavailable
- Categories: cs.DC, cs.LG
- Relevance: 3.023982247987375
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25179v1
- PDF: https://arxiv.org/pdf/2612.25179v1
- Local PDF: pdf/2026-12-18_07_AlignDiag_ Stage-Aware Multi-Source Diagnosis for Cross-Hardware Training Migration.pdf

Large language model training increasingly spans accelerator generations and vendors as model development outpaces datacenter renewal. Common frameworks make such migration practical, yet backend-specific implementations can introduce legitimate numerical differences under finite-precision arithmetic. Meanwhile, similar losses may conceal internal faults whose effects propagate through subsequent computations. Reliable diagnosis must distinguish permissible drift from material errors and separate their sources from downstream effects. We introduce AlignDiag, the first staged multi-source diagnostic framework for training migration. It builds a contract-grounded evidence library that distinguishes noise, permitted drift, and controlled faults while preserving their provenance and lineage. Building on this structured evidence, a semi-automated procedure selects role-aware rules without using evaluated metrics to define labels. With these rules fixed, AlignDiag automatically detects material divergence, localizes multiple error sources through iterative intervention, and uses targeted replay to verify their effects on downstream computations. Across our experiments, we organize 5,861 comparison pairs into 844 controlled groups covering expected variation and injected faults. Overall, AlignDiag achieves 98.61% accuracy distinguishing drift from faults. In prospective evaluations across GPU and NPU platforms, AlignDiag recovers injected source sets and validates endpoint recovery through joint interventions and individual withdrawals. When all sources are initially visible, multi-source localization reduces scans by 36.0% over a one-at-a-time strategy while preserving complete source recovery.

## 8. Joint Image and Segmentation Mask Generation via Layout-Conditioned Diffusion Transformers for Low-Data Segmentation Dataset Augmentation

- Authors: Alex Senden, Robert H. Gulden, Christopher J. Henry
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.001884189460431
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26806v1
- PDF: https://arxiv.org/pdf/2612.26806v1
- Local PDF: pdf/2026-12-18_08_Joint Image and Segmentation Mask Generation via Layout-Conditioned Diffusion Transformers for Low-Data Segmentation Dat.pdf

Training state-of-the-art semantic segmentation models generally requires large quantities of annotated training data. Manually producing segmentation annotations is time-intensive, and the human labor is particularly costly in domains requiring expert knowledge, such as agriculture or manufacturing. To reduce this annotation burden, we propose a novel deep generative augmentation framework that uses spatial layout conditioning to jointly generate synthetic images and their corresponding segmentation masks. Our approach introduces a parameter-efficient extension to a pretrained multimodal diffusion transformer architecture through the addition of distinct token processing streams for the segmentation mask and layout condition modalities. We evaluate the proposed approach in low-data scenarios using datasets from agriculture, manufacturing, and generic perception domains. Across all experiments, downstream segmentation models trained using our proposed augmentation method achieve greater mIoU scores than unaugmented baseline models and models trained with two existing deep generative augmentation methods. On the agricultural and manufacturing datasets, models trained with our augmentation match or exceed unaugmented models trained with two to 3.4 times as many annotations.

## 9. Federated Learning Beyond Training: From Keeping Data Local to Keeping Decisions Private

- Authors: Yan Sun, Dacheng Tao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, cs.DC
- Relevance: 2.9631195254293408
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26614v1
- PDF: https://arxiv.org/pdf/2612.26614v1
- Local PDF: pdf/2026-12-18_09_Federated Learning Beyond Training_ From Keeping Data Local to Keeping Decisions Private.pdf

Federated learning began with a practical question. How much can participants learn together when they cannot pool their examples? We review how this constraint shaped optimization, communication, generalization, and privacy in federated training. Foundation models bring two further questions into focus. When data owners and compute providers differ, a scheduler can change which sources contribute to training. When a deployed model serves a user, its responses can elicit private information even if its parameters remain frozen. We argue that federated systems should specify whose data contribute to training and who can observe the final decision at inference. For training, we formulate a time-to-quality objective subject to data placement and source coverage constraints. For inference, we distinguish the information revealed by the decision from the additional information revealed by the interaction. In a binary selection task, a provider that observes an accurate decision must learn something about the private choice. Returning both alternatives allows exact local selection without this disclosure under explicit conditions. A separate random-access example shows how the cost of a common response can grow with the number of independent alternatives.

## 10. CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers

- Authors: Kerry Yi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9380723419790797
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25814v1
- PDF: https://arxiv.org/pdf/2612.25814v1
- Local PDF: pdf/2026-12-18_10_CubeSA_ Token-Level Sparse Attention for Multimodal Diffusion Transformers.pdf

Diffusion Transformers (DiTs) with full spatiotemporal attention achieve high-fidelity video and audiovisual generation, yet quadratic cost overlong token sequences dominates inference latency. Because attention weights concentrate on a small fraction of critical tokens, sparse attentionaccelerates generation by skipping negligible query-key pairs. Existing video DiT methods primarily select coarse token blocks; because criticaltokens are scattered across space and time, block selection wastes computation on irrelevant neighbors, misses isolated details, or requires costlyonline permutation. Conversely, selecting individual tokens independently per query yields low arithmetic intensity on GPUs because ungroupedqueries cannot share key-value memory loads, and incurs high per-query scoring cost. We propose CubeSA, a token-level sparse attention frameworkfor pretrained DiTs. CubeSA groups local spatiotemporal queries into cubes sharing a dynamically selected list of individual keys, amortizingkey-value memory traffic and scoring across the cube while evaluating distinct weights per query. Keys are selected online by a low-rank indexercalibrated via layerwise self-distillation without backbone backpropagation. Across joint audiovisual generation, image- and reference-conditionedtasks, and few-step schedules, CubeSA achieves $1.40\text{--}1.63\times$ measured DiT speedups and $+2.7\text{--}5.7$ dB audiovisual PSNR overdynamic BF16 block sparsity, winning 119 of 128 held-out audiovisual clips ($+2.91$ dB, 95% CI $[2.50, 3.31]$).

## 11. Geometry-Conditioned Post-Training: Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems

- Authors: Xin Zhao, Nico Scherf, Robert Trampel, Kerrin J. Pine, Nikolaus Weiskopf
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-15
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.9184431986718513
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25473v1
- PDF: https://arxiv.org/pdf/2612.25473v1
- Local PDF: pdf/2026-12-18_11_Geometry-Conditioned Post-Training_ Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems.pdf

Pretrained diffusion models provide powerful image priors for inverse problems, but training-free methods often require expensive sampling for each new observation. Exact Posterior Score (EPS) offers an alternative: it reformulates linear inverse problems with Gaussian measurement noise as a denoising task with an exact training target, enabling a pretrained diffusion model to be post-trained and reused across operators. However, an exact learning objective alone does not guarantee efficient adaptation. A pretrained denoiser must still learn to exploit the constraints imposed by each operator, particularly under limited post-training and sampling budgets. We propose geometry-conditioned post-training, which uses known measurement geometry to guide both network computation and the allocation of prediction and supervision. A lightweight residual branch applies the full normalized EPS covariance to backbone features, while a dedicated head learns to recover image content along selected modes under direct supervision. An orthogonal output decomposition assigns the selected modes to the head and preserves the backbone prediction elsewhere. The resulting restoration model serves 5 operator families without operator-specific fine-tuning. On FFHQ and ImageNet, our 5-step model achieves higher PSNR than matched-exposure EPS fine-tuning and 6 training-free solvers at their evaluated inference budgets, with lower online latency than the latter. After seeing only 1 million training images, its 5-step PSNR already exceeds that of EPS fine-tuning trained for 3 million images and evaluated at 20 steps on both datasets. Code and trained models are available at https://github.com/TtoastXin/geometry-conditioned-post-training.

## 12. RingMo-Embedding: Structured Spatiotemporal Representation Learning for Earth Observation

- Authors: Di Jiang, Chang Ge, Wanxuan Lu, Yang Tan, Yingyan Hou, Hongfeng Yu, Wen Hong, Xian Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.898091916332323
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25836v1
- PDF: https://arxiv.org/pdf/2612.25836v1
- Local PDF: pdf/2026-12-18_12_RingMo-Embedding_ Structured Spatiotemporal Representation Learning for Earth Observation.pdf

Geospatial embeddings provide reusable representations for Earth observation (EO), but features effective for surface recognition may be insufficient for predicting surface evolution or reconstructing fine spatial structures. Temporal aggregation may entangle persistent properties with gradual, recurring, and rapid changes, while spatial compression can weaken boundary and geometric information. Irregular sampling, missing modalities, and variable observation quality complicate the integration of historical evidence. We present RingMo-Embedding, a unified Earth-state representation learning framework with structured temporal learning and spatial detail preservation. Historical observations are organized into four complementary states: static, trend, periodic, and fast. Distinct temporal inductive biases, quality-aware updates, and future-observation supervision guide state learning from irregular and incomplete multimodal observations. A spatial detail preservation module combines multiscale local features with temporal states through gated fusion and detail-guided upsampling. Together, these mechanisms yield a dense 128-dimensional embedding at 10 m resolution that preserves semantic, spatial, and temporal information. Compared with 13 visual and EO foundation models, RingMo-Embedding achieves the best results on 8 of 15 metrics across classification, segmentation, and forecasting. It also outperforms OlmoEarth v1.3 on 11 of these metrics. Masked-region peak signal-to-noise ratio (PSNR) improves by 4.832 dB over AlphaEarth for 10 m reconstruction and by 6.304 dB over OlmoEarth for 0.75 m reconstruction. Component ablations and state-specific analyses further characterize the complementary roles of temporal states and local spatial information. These results support compact geospatial embeddings as shared representations for discriminative, predictive, and generative EO tasks.

## 13. Tabular Foundation Models Across Data Regimes: A Multi-Dimensional Comparison with Traditional Learners

- Authors: Srivarsha Inkollu, I. Sreedhar, A. Arjuna Rao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.8940627357600657
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25964v1
- PDF: https://arxiv.org/pdf/2612.25964v1
- Local PDF: pdf/2026-12-18_13_Tabular Foundation Models Across Data Regimes_ A Multi-Dimensional Comparison with Traditional Learners.pdf

Tabular foundation models (TFMs) leverage patterns acquired during pretraining to make predictions from small labelled contexts, but their relative value may change as task-specific training data accumulate. This study examines that relationship through a two-stage benchmark and a multi-dimensional assessment of predictive performance, calibration, memory use, and inference latency. The results show that TabPFN-v2 has its clearest predictive advantage when labelled data are scarce. Although it achieves the highest aggregate ROC-AUC across the evaluated training sizes, its advantage over the best-performing conventional baseline contracts overall as training-set size increases, with the aggregate performance gap narrowing by approximately 75% from the smallest to the full-data setting. The multi-dimensional results also expose trade-offs that a single predictive metric cannot capture: TabPFN-v2 has higher memory requirements and inference latency than conventional learners, while calibration rankings vary across training sizes. A label-permutation control reduces predictive performance to near chance, supporting the role of informative feature-label associations in the supplied context. To address the limitations of single-score comparisons and fragmented evaluation across data efficiency, reliability, and deployment cost, we introduce Tabular-Gauge-Benchmark, an open-source evaluation suite that unifies controlled learning-curve and stability analysis with calibration and memory/inference profiling. This workflow helps modellers and practitioners identify where each model adds value and whether its operational trade-offs fit a deployment setting.

## 14. Auxiliary Tasks for Mitigating Shortcut Learning in Autoregressive and Diffusion Language Models

- Authors: Demian Pavlyshenko, Bohdan Pavlyshenko
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.LG
- Relevance: 2.892225936898835
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26432v1
- PDF: https://arxiv.org/pdf/2612.26432v1
- Local PDF: pdf/2026-12-18_14_Auxiliary Tasks for Mitigating Shortcut Learning in Autoregressive and Diffusion Language Models.pdf

We use auxiliary tasks to reduce shortcut learning when small transformer language models are trained from scratch. We compare a GPT model with a masked diffusion model (LLaDA) on the first task of the bAbI dataset. A rule that copies the last location mentioned in the context is correct for close to 50\% of the test questions, and models that stop near this level mostly follow it. Without auxiliary tasks, GPT models with 0.36--2.14 million parameters stayed at 45--49\% accuracy. LLaDA models with 0.66 and 1.05 million parameters reached 99.7\%, whereas a smaller LLaDA model (0.45 million parameters) stayed at about 52\%. In our runs, LLaDA already solved the task without shortcut learning at a model size similar to or even smaller than those of the GPT models that still failed. The auxiliary tasks are an intermediate graph representation of the context that keeps only the latest location of each person, and the prediction of the answer from this graph. They raised GPT accuracy up to 100\%, and that of LLaDA with 0.45 million parameters from 51.6\% to 91.4\%. The results are obtained on one simple synthetic task and should be read as evidence for hypotheses, not as general laws. In our experiments, LLaDA already solved the task without shortcut learning at the same and even a smaller model size than that of the GPT models that still failed.

## 15. Frozen RNA Foundation Models Already Generalize: On-Policy Iterative Refinement with Vizsla

- Authors: Qunbo Zhou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, q-bio.BM
- Relevance: 2.8841848756402055
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25654v1
- PDF: https://arxiv.org/pdf/2612.25654v1
- Local PDF: pdf/2026-12-18_15_Frozen RNA Foundation Models Already Generalize_ On-Policy Iterative Refinement with Vizsla.pdf

RNA foundation models predict secondary structure accurately within familiar families but often generalize poorly to new ones. Here, we show that a decoder can recover transferable folding patterns from these models without updating their weights. Our method, Vizsla, combines intermediate layers of frozen RNA foundation models with thermodynamic pairing probabilities to predict a two-dimensional map of base pairs. Vizsla encodes the sequence once, then revises the map by preserving confident stems and reconsidering competing pairs. Training on incomplete reference structures teaches the decoder to add missing pairs but gives it no examples of incorrect pairs to remove. We therefore train it for one additional epoch on its own partial predictions, with three teachers providing feedback on each candidate pair. On 18,718 RNAs from held-out families in CHANRG, increasing refinement from one to eight rounds lowers F1 under supervised training alone but raises it after on-policy distillation in all three variants. On RNAs of at least 280 nucleotides, replacing the baseline decoder on frozen RiboLoop with Vizsla reduces the false positive rate for pseudoknots by a factor of 28. Combining three open-weight encoders with 1.66 million trainable parameters, Vizsla-Open improves equal-stratum F1 by 17.2 points over RiNALMo-651M and 7.4 over structRFM. In leave-one-family-out tests on ArchiveII, Vizsla outperforms Loop-148M on all nine matched families without distillation, gaining 13.3 macro F1 points.

## 16. Raster or Random? Let the Data Decide

- Authors: Lianghe Shi, GuangChen Li, Huijie Zhang, Yixuan Jia, Qing Qu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.8725803057239405
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26031v1
- PDF: https://arxiv.org/pdf/2612.26031v1
- Local PDF: pdf/2026-12-18_16_Raster or Random_ Let the Data Decide.pdf

The choice between autoregressive (AR) and masked diffusion models is one of the most consequential design decisions in generative modeling, and at its core is a difference in generation order: AR models generate tokens in a fixed sequential order, masked diffusion models in random order. Yet this choice is still made by convention and trial and error, because what determines the best order remains unclear. In this work, we show that the answer lies in the dependency structure of the data. We introduce a unified framework that makes order the only variable: a shared causal-attention architecture takes the token order as an explicit input, holds everything else fixed, and decouples the training order from the inference order. This enables a controlled comparison that most prior work, which varies the attention pattern, training objective, and decoding schedule simultaneously, does not make. We complement real data with linear dynamical systems (LDS) and their shuffled counterparts, controlled proxies whose dependencies are aligned or misaligned with the token order. Across modalities, the AR order wins on language and ordinary LDS, whereas random order wins on images and shuffled LDS: the best order is the one matched to the dependency structure of the data. Decoupling training from inference further reveals two distinct mechanisms: during training, order diversity acts as data augmentation on image-like data but not on language; during inference, scattered orders prevent the accumulation of distribution shift along the generation trajectory. An information-theoretic analysis on LDS explains how the augmentation benefit depends on the dependency structure. Together, these results explain why AR models dominate language while diffusion-style models excel on images, and they turn the choice of generation order from an empirical heuristic into a principled design decision for new modalities.

## 17. Mitigating Representational Bias in Text-to-Image Diffusion Models through Deterministic Taxonomy-Guided Reprompting

- Authors: Sergio Levy Nobre dos Santos, Hygor Piaget Monteiro Melo, Carlos Caminha
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.CY, cs.LG
- Relevance: 2.8724379675258604
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25664v1
- PDF: https://arxiv.org/pdf/2612.25664v1
- Local PDF: pdf/2026-12-18_17_Mitigating Representational Bias in Text-to-Image Diffusion Models through Deterministic Taxonomy-Guided Reprompting.pdf

Text-to-image diffusion models reproduce demographic stereotypes: asked for a nurse, they draw a woman nearly every time, and two thirds of the faces they produce are white. We show that a deterministic draw in code can mitigate this bias at the model's input, with no access to weights, no retraining and no hardware beyond the generator's own. TaxonomicReprompt is a prompt-enhancement layer placed in front of the generator. It keeps what the prompt specifies and fills the traits it leaves open (race, gender, age and body type) with a seeded draw from a statistical taxonomy kept in an editable file. On 38,400 images from eight architectures, read by an open face-analysis pipeline and checked by an independent vision-language model, the draw brings race from 0.60 to 0.15 in Jensen-Shannon distance to the target, improves all 56 race cells over the unmodified prompt under both readers, and beats the diversity instruction used in commercial system prompts in 96 to 98% of them. Whether the draw follows quotas or rolls weighted dice makes no measurable difference. Where it runs does: when we delegate it to a language model, the same draw is 0.59 from its target before any image exists, and the images follow its requests, so the layer installs the rewriter's own biases. Our evaluation keeps the layer from grading itself, shows that compliance alone ranks the two designs backwards, and confirms on eight current architectures that the primary reader carries part of the bias it measures.

## 18. Multiscale and multimodal connectomes of the mouse brain

- Authors: Nuno Maçarico da Costa, Xiaoyin Chen, Forrest Collman, Staci A. Sorensen, Hongkui Zeng
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1126/sciadv.aej6508
- Categories: Functional Brain Connectivity Studies, Advanced Neuroimaging Techniques and Applications, Neuroscience and Neuropharmacology Research
- Relevance: 2.8686401832457546
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aej6508
- PDF: Unavailable
- Local PDF: Not downloaded

The mammalian brain is a biological computing system whose functional repertoire emerges from an underlying structural architecture of immense complexity. Efforts to map this architecture, termed the connectome, have evolved from regional descriptions of axonal pathways to high-resolution, multimodal frameworks integrating spatial patterns, hierarchical networks, molecular identities, and synaptic-level connections. This review synthesizes the current state of brain connectomics in the mouse, the most studied model organism, across four scales: the macroscale organization of interareal connectivity, the mesoscale interconnections of neuronal types, the microscale reconstruction of single-neuron morphology and projection, and the nanoscale resolution of individual synapses. We highlight insights gained at cell-type, single-cell, and synaptic levels through advances in highly scalable technologies including whole-neuron morphology reconstruction, barcoded connectomics, and electron microscopy. We discuss future directions toward a full-scale mouse brain connectome, comparative connectomics in primate brains, and elucidating connectomic variations across individuals, life span, and diseases, which will provide a rigorous framework for a circuit-level understanding of brain functions and disorders.

## 19. Progress and prospects in human connectomics

- Authors: Alex Fornito, Michael J Breakspear, Martijn P. van den Heuvel
- Source: openalex
- Venue type: journal
- Journal: Science Advances
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1126/sciadv.aei8980
- Categories: Functional Brain Connectivity Studies, Advanced Neuroimaging Techniques and Applications, Complex Network Analysis Techniques
- Relevance: 2.8530596754047464
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1126/sciadv.aei8980
- PDF: Unavailable
- Local PDF: Not downloaded

The vast network of axonal fibers linking different parts of the human brain—the connectome—provides the anatomical substrate for coordinated brain dynamics and behavior. Maps and models of this intricate array of fibers have become a central focus of neuroscience, with noninvasive imaging and other techniques being deployed over the past two decades to shed light on the key organizational principles of human brain connectivity. In this review, we focus our attention on three key questions that will be important for shaping the field in coming years. These questions relate to how connectome structure and function should be optimally represented, how we can identify connectomic drivers of our distinctive human cognitive capacities, and how we can move beyond correlational analyses toward translation and causal inference in human research. For each question, we examine progress to date, potential solutions, and remaining challenges.

## 20. Property-Aware Molecular Representation Learning for Inverse Molecular Design via Conditional Diffusion Prior VAEs

- Authors: Daiki Koge
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, stat.ML
- Relevance: 2.8525864629626065
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25694v1
- PDF: https://arxiv.org/pdf/2612.25694v1
- Local PDF: pdf/2026-12-18_20_Property-Aware Molecular Representation Learning for Inverse Molecular Design via Conditional Diffusion Prior VAEs.pdf

Inverse molecular design using molecular generative models aims to generate molecular structures with desired molecular properties. Although existing molecular generative models through latent representation incorporate target property information into conditional generation, the effectiveness of incorporating the target property into latent representation learning remains largely unexplored. Here, we investigate the effectiveness of property-aware molecular latent representation learning for inverse molecular design by introducing a Conditional Diffusion Prior Variational Autoencoder (CDP-VAE). CDP-VAE replaces the conventional Gaussian prior with a property-conditioned diffusion prior and jointly optimizes the encoder, decoder, and conditional prior, thereby encouraging the latent representations to capture property-relevant information about molecular structures. Through comparisons with conventional conditional generative models and ablation models across six physicochemical and bioactivity-related properties, we demonstrate that CDP-VAE improves both conditional generation accuracy and distributional similarity to the test set. Furthermore, probing analyses using Gaussian process regression show that the target property varies more smoothly across the latent space learned by CDP-VAE than across those learned without target property information. These findings highlight the importance of explicitly incorporating target property information into latent representation learning and provide insights into the design of molecular representations for conditional molecular generation.

## 21. CHORD: A State-Space EEG Foundation Model with Low-Rank Cross-Channel Coupling

- Authors: Ah-Yeong Jeong, Heung-Il Suk
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8475119925967167
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26484v1
- PDF: https://arxiv.org/pdf/2612.26484v1
- Local PDF: pdf/2026-12-18_21_CHORD_ A State-Space EEG Foundation Model with Low-Rank Cross-Channel Coupling.pdf

Electroencephalography (EEG) non-invasively records brain activity with millisecond-scale temporal resolution, and advances in deep learning have broadened its use across clinical and brain-computer interface (BCI) applications. Recent EEG foundation models have shown that self-supervised pretraining on large unlabeled corpora yields representations that transfer across diverse downstream tasks. However, most use Transformer backbones, whose computational cost scales quadratically with sequence length. In response, approaches based on structured state-space models (SSMs) have emerged as an efficient alternative for long EEG recordings; however, such approaches either operate on a fixed channel subset or flatten channels into an arbitrary sequence, limiting their ability to explicitly model spatial organization and dynamic interactions across channels. To address these limitations, we introduce CHORD, an EEG foundation model that jointly captures channel-specific temporal dynamics and cross-channel interactions. Its Cross-Channel Low-Rank Coupling (CLC) coordinates recurrent channel states through a dynamically weighted shared core, inducing a diagonal-plus-low-rank transition Jacobian. This structure keeps the resulting recurrence tractable within a Newton-linearized scan, preserving time-parallel computation and supporting scalable pretraining. We pretrain CHORD on a large and heterogeneous EEG corpus and evaluate it on 13 downstream tasks across 17 public datasets. Against a broad range of task-specific methods and EEG foundation models, CHORD achieves state-of-the-art performance on most datasets, demonstrating strong transfer across clinical and BCI settings.

## 22. Wikis That Disagree: Pluralism as a Representation Primitive for Deliberative Knowledge Systems

- Authors: Yousef Attia, Jarosław A. Chudziak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-10-21
- DOI: Unavailable
- Categories: cs.IR, cs.AI, cs.CL, cs.MA
- Relevance: 2.8313135347219784
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25242v1
- PDF: https://arxiv.org/pdf/2612.25242v1
- Local PDF: pdf/2026-12-18_22_Wikis That Disagree_ Pluralism as a Representation Primitive for Deliberative Knowledge Systems.pdf

Cooperative information systems increasingly rely on LLM-curated shared knowledge bases: schema-constrained archives that accumulate structured evidence across queries rather than re-deriving it from scratch on every call. In pluralistic domains, where stakeholders share the same evidence but reach materially different conclusions, such systems face a structural problem: consolidating per-stakeholder positions into a single shared record destroys the attribution that distinguishes one position from another, and no retrieval or reasoning layer can reconstruct attribution that was discarded at curation time. The question is whether encoding pluralism as a schema constraint on every record in the shared knowledge base changes what a system can faithfully report, compared to encoding it as routing logic that handles only anticipated query types. We present Mushawara and instantiate the design in Islamic jurisprudence, a domain with four living Sunni schools of law and a millennium of catalogued, attributed disagreements, whose LLM-curated wiki mandates parallel per-school tracks on every page, populated by a four-stage ingest pipeline and queried by a five-agent deliberative multi-agent system. On a 30-item attribution-faithfulness probe, Mushawara produces cited, school-attributed answers for 73.3% of queries (95% CI [54%-88%]) versus 0% for both a raw-LLM and a RAG baseline drawing on the same underlying evidence. Where the wiki holds a relevant page, every answer is correct and attributed; where it does not, the system falls to chance, cleanly isolating corpus coverage as the binding constraint. Any cooperative information system in a domain where stakeholders share evidence but draw materially different conclusions benefits from per-stakeholder tracks in the shared knowledge base rather than routing logic constrained to anticipated query types.

## 23. Refining ARUQULA vs. Rebuilding It from Scratch at Text2SPARQL 2026: When Less Is Not (Yet) More

- Authors: Felix Brei, Lars-Peter Meyer, Johannes Frey
- Source: arxiv
- Venue type: preprint
- Journal: Text2SPARQL'26 Proceedings (2026) 8-15
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.816712133747582
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26198v1
- PDF: https://arxiv.org/pdf/2612.26198v1
- Local PDF: pdf/2026-12-18_23_Refining ARUQULA vs. Rebuilding It from Scratch at Text2SPARQL 2026_ When Less Is Not (Yet) More.pdf

RDF Knowledge Graphs get more and more important, but querying them with SPARQL can get quite difficult. Thus the second Text2Sparql challenge evaluates systems to translate natural language questions into valid SPARQL queries for a given RDF Knowledge Graph. We submitted and discuss here two LLM agents with some tools for this challenge: an updated ARUQULA and a clean rewrite based on LangGraph and tool calls. The goal of this paper is not to provide a deep architectural analysis, but an honest engineering post-mortem.

## 24. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation

- Authors: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.8103647653309274
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27215v1
- PDF: https://arxiv.org/pdf/2612.27215v1
- Local PDF: pdf/2026-12-18_24_Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation.pdf

Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher on self-rollouts, they rely on additional distillation stages and trade sample diversity for quality. To tackle these, we introduce Causal Parallel Decoding Distillation (Causal PDD), a single-stage distillation framework that achieves superior quality and diversity by matching the chunk-wise trajectory of a causal teacher and the window-wise distribution of a bidirectional teacher. To bound the attention cost over long horizons while preserving distant details, we introduce a learnable KV compressor and selector that compress older frames and retrieve relevant history. Across text-to-video, camera-controlled image-to-video with viewpoint revisits, and depth-conditioned video-to-video generation, our method achieves state-of-the-art performance and long-horizon consistency in real time. Project Page: https://research.nvidia.com/labs/genair/causal-pdd

## 25. VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation

- Authors: Seohyun Lee, Dohwan Ko, Jihwan Park, Jinyoung Park, Sihyeon Kim, Joonmyung Choi, Jaewon Chu, Heera Kim, Noo-ri Kim, Minho Kim, Hyunwoo J. Kim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.8037331140335437
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26190v1
- PDF: https://arxiv.org/pdf/2612.26190v1
- Local PDF: pdf/2026-12-18_25_VideoFoundry_ A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation.pdf

Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate video annotation using LLM-based agents, but typically rely on pre-collected video pools and fixed annotation policies for quality control rather than feedback from the target VideoLLM. To address these limitations, we propose VideoFoundry, a self-evolving agentic data engine that jointly automates video collection and annotation to construct domain-relevant training data for a target benchmark with minimal human intervention. VideoFoundry comprises a video collector that retrieves videos from YouTube using benchmark descriptions and a video annotator that generates annotations for the collected videos. The collector iteratively refines search queries based on verifier feedback, while the annotator refines annotation policies based on verifier assessments of the target VideoLLM's performance. Experiments with two backbone VideoLLMs on six benchmarks covering diverse domains, including robotics, medical applications, and video anomaly detection, demonstrate that VideoFoundry substantially improves target VideoLLM performance over agentic pipelines that rely on fixed annotation policies or pre-collected videos. Moreover, VideoFoundry outperforms human annotation by 10.9% while being 10.3x cheaper and 6.9x faster. Our code is available at https://mlv.kaist.ac.kr/VideoFoundry/.

## 26. An evidence-traceable knowledge graph of dengue research cases

- Authors: Xueying Zhang, Yunyi Su, Shuyan Cai, Na Wei, Bing Han, Hanyou Liu, Chunyang Chen, Peng Ye, Jiayi Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.7994726569240678
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.25748v1
- PDF: https://arxiv.org/pdf/2612.25748v1
- Local PDF: pdf/2026-12-18_26_An evidence-traceable knowledge graph of dengue research cases.pdf

Transmission assessments of infectious diseases often rely on fragmented epidemiological, laboratory, and vector surveillance evidence with varying certainty. Existing knowledge graphs rarely represent case-level evidence, transmission assessments, and their uncertainties together. We present DRC-KG, a bilingual, evidence-traceable dataset built from 261 dengue research-case articles (138 Chinese from CNKI, 123 English from Web of Science). Using research cases as the organizing unit, we annotated knowledge units from narrative text and 348 tables, mapping them to a domain ontology aligned with BFO, GeoSPARQL, and IDO/IDODEN. We explicitly model transmission relations as identifiable instances retaining reported source-target associations, supporting evidence, and certainty qualifiers from the original studies where available, distinguishing inferred associations from confirmed pathways. DRC-KG contains 213,851 annotation records and 5,082,372 RDF triples, covering 45 countries and regions (1963-2025). Validation yielded 93.91% fact recall, 90.16% fact-level precision, Cohen's $κ$ of 0.823, and 96.17% cross-language mapping accuracy. Competency-question tests yielded a 92.5% pass rate using the evidence-aware representation versus 40.0% using simplified SPO. DRC-KG enables evidence-aware retrieval and cross-case comparison.

## 27. Optimizing RAG Performance through Regime-Dependent Causal Modeling

- Authors: Wioletta Stobieniecka, Łukasz Wolański, Zmnako Awrahman, Bartosz Wieciech, Marcin Czelej, Victor Hugo Jaramillo Velasquez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7853540015393454
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.26285v1
- PDF: https://arxiv.org/pdf/2612.26285v1
- Local PDF: pdf/2026-12-18_27_Optimizing RAG Performance through Regime-Dependent Causal Modeling.pdf

Retrieval-Augmented Generation (RAG) systems combine information retrieval with large language models to improve grounding, factual consistency, and domain adaptation. In practice, RAG performance depends on a heterogeneous set of interacting design choices, including chunking strategy, embedding models, retrieval methods, reranking, and generator selection, making configuration optimization costly and difficult to interpret.
  We propose a regime-dependent causal modeling framework for analyzing how RAG configurations affect downstream performance. The framework represents the RAG pipeline as a Structural Causal Model, in which discrete architectural choices define operational regimes and continuous hyperparameters act conditionally within those regimes. To estimate the performance mechanism, we employ an interaction-aware generalized additive model that captures nonlinear and regime-dependent effects while supporting interventional and counterfactual reasoning over structurally valid configuration changes.
  Using 315 experimentally generated RAG configurations evaluated on the COVID-QA benchmark, we demonstrate that estimated performance effects are highly configuration-dependent. Counterfactual analysis of the top-7 retained alternatives per configuration identifies language model selection, chunking strategy, and retrieval strategy as the main sources of estimated improvement potential. Language model modifications exhibit the largest average counterfactual gains, while chunking modifications provide broadly applicable improvement opportunities. Retrieval strategy exhibits substantial effect heterogeneity, whereas retrieval depth offers more moderate improvements and reranker selection shows comparatively limited benefits. These findings demonstrate how regime-aware causal modeling can identify promising configuration changes and support configuration-specific RAG optimization.

## 28. Coordinated microenvironmental state changes are linked to an increase in aggressiveness in lung carcinomas

- Authors: Vignesh Venkat, Xiaoju Hu, Antara Biswas, Ahan Shankwalkar, Ankit Saxena, Jyoti Dhar Malhotra, Gregory Riedlinger, Subhajyoti De
- Source: openalex
- Venue type: journal
- Journal: Communications Biology
- Publication status: published
- Publication date: 2026-12-16
- DOI: https://doi.org/10.1038/s42003-026-11499-9
- Categories: Single-cell and spatial transcriptomics, Cancer Cells and Metastasis, Gene expression and cancer classification
- Relevance: 2.7813988139068218
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42003-026-11499-9
- PDF: https://www.nature.com/articles/s42003-026-11499-9_reference.pdf
- Local PDF: pdf/2026-12-18_28_Coordinated microenvironmental state changes are linked to an increase in aggressiveness in lung carcinomas.pdf

Carcinogenesis is driven by malignant cell proliferation, disruption of tissue homeostasis, dysregulation of cellular processes, and malfunctioning intercellular interactions. To model these complex, dynamic changes at single-cell resolution, we developed OncoTerrain, a deep-learning framework trained on large-scale transcriptomic atlases. Analyzing the transcriptomes of benign pulmonary dysplasia, carcinoma in situ, and invasive lung carcinomas at single-cell resolution, OncoTerrain successfully captured composite molecular signatures reflecting the progressive perturbation of the tumor microenvironment (TME) across disease stages. These alterations were synergistic with the accumulation of cancer hallmarks. We found that integrated changes in the transcriptional states, cellular processes, and intercellular interactions of non-tumor cells preceded tumor initiation. As malignancy advanced, the TME transitioned to support increased cell mobility, immune evasion, and extensive extracellular matrix remodeling. Context-dependent transcriptome-level changes in fibroblasts and macrophages occurred early, while T-cell activation was seen only late in the disease’s progression. In select in situ carcinomas, OncoTerrain found subpopulations of tumor and non-tumor cells that collectively manifest an aggressive phenotype, corroborated by histopathology. OncoTerrain serves as a robust tool for capturing the systematic microenvironmental state changes in distinct stages of carcinogenesis.

## 29. Are we aligned yet?

- Authors: Shiyun Dong, Minh Vu Pham, Jie Mei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.AI, cs.CL, q-bio.NC
- Relevance: 2.7686568829083056
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27075v1
- PDF: https://arxiv.org/pdf/2612.27075v1
- Local PDF: pdf/2026-12-18_29_Are we aligned yet.pdf

Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels of increasing strength, ranging from linear predictivity to LLMs as theories of cognition, and show that the stronger claims rest on weak methodological grounds. Reported alignment can be inflated by various confounds and is highly dependent on the choice of similarity measure. In addition, claims of a shared mechanism tend to fail under targeted, controlled testing. Finally, we present design principles that alignment studies must meet before drawing conclusions about human cognition based on observations from LLMs.

## 30. NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex

- Authors: Gabriel D{í}az Ramos, Debshila Basu Mallick, Lorenzo Luzi, Richard G. Baraniuk
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.7678127274870645
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27110v1
- PDF: https://arxiv.org/pdf/2612.27110v1
- Local PDF: pdf/2026-12-18_30_NIFTSy_ Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex.pdf

Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational and monetary cost. Privacy risks often restrict sharing or analysis of such data. Existing large language model (LLM)-based approaches do not resolve these risks, exposing sensitive records during training or inference, and are themselves suboptimal for structured-data generation. We introduce Neighborhood-Informed Free-text Tabular Synthesis (NIFTSy), a privacy-aware, training-free, modular framework that separates structured synthesis from free-text generation. A differentially private non-parametric Gaussian copula generates structured columns independently, while an LLM module synthesizes free text using retrieved examples that serve as few-shot context, shaping length, vocabulary, style, and content without fine-tuning on each data set or accessing sensitive records. NIFTSy supports the generation of diverse free-text column types with the use of local or hosted LLMs. Across nine data sets, NIFTSy generally achieves higher structured fidelity than the evaluated fine-tuned LLM baseline. Retrieved examples outperform random and no examples in distribution and consistency with the structured attributes. Our evaluation reveals trade-offs across metrics and substantial variation among LLM judges, highlighting the need for complementary measures and multiple judges to assess synthetic-data quality.
