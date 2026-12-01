# Paper Daily Reading - 2026-12-01

## 1. Mult-Domain Discrete Graph Generation

- Authors: Jay Revolinsky, Harry Shomer, Haoyu Han, Jiliang Tang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-27
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.5673718866113004
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38253v1
- PDF: https://arxiv.org/pdf/2611.38253v1
- Local PDF: pdf/2026-12-01_01_Mult-Domain Discrete Graph Generation.pdf

Current graph generative models are overwhelmingly trained on a single input distribution and then sampled to reproduce it. In this work, we propose extending graph generation into multiple structural domains. Under our proposed multi-domain setting, existing single-domain models, even when given a domain label, sample every domain from a single shared internal distribution. In preliminary benchmarking, we demonstrate the existing model paradigm fails, even when state-of-the-art models are trained with multi-domain awareness. To address this, we propose Discrete-interpolative Graph Generation or DiG$^{2}$, a graph flow-matching model specially-designed to internalize domain-conditioning along a bridged discrete path. Benchmarking demonstrates that DiG$^{2}$ achieves at least $85\%$ sampling accuracy across all tested domains, while current domain-conditioned models suffer mode-collapse. Additionally, of the domain-conditioned generators we test, only DiG$^{2}$'s embedding blend moves molecular properties monotonically from QM9 to ZINC at fixed size and extends past the ZINC row. This interpolation mechanism uncovers targeted molecule generation for achieving comparable performance relative to model $38$ times larger. Source Code: https://github.com/revolins/DiG2

## 2. From Synthetic Databases to Relational Representations: The Role of Curricula, DFS, and Depth in Graph-Based Relational Foundation Models

- Authors: Mohammad Sadeq Abolhasani, Viswanath Ganapathy
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.4613765761538975
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.39205v1
- PDF: https://arxiv.org/pdf/2611.39205v1
- Local PDF: pdf/2026-12-01_02_From Synthetic Databases to Relational Representations_ The Role of Curricula, DFS, and Depth in Graph-Based Relational.pdf

Prior-data fitted networks (PFNs) transfer from synthetic pretraining to unseen datasets without fine-tuning. We ask whether this recipe carries over to graph-based relational foundation models, and what governs the transfer. We pretrain the message-passing encoder Griffin on synthetic relational databases, keep it frozen, and read it out with a frozen in-context TabICL head. On 16 real-world classification tasks synthetic pretraining helps, and an ordered curriculum from schema-guided to schema-agnostic data beats every single-stage mixture of the same corpora as well as real-data pretraining alone; appending the curriculum after real-data pretraining is best of all. Frozen synthetic pretraining nevertheless turns out to be only a classification phenomenon: on the full regression suite of eight tasks no frozen encoder beats raw target-row features, and curriculum order, while it still matters, barely moves regression. Hop-bounded Deep Feature Synthesis (DFS) aggregates improve both metrics monotonically with hop depth and are the only frozen change to overtake raw features on regression. Deeper 4-hop subgraphs lie dormant when frozen; fine-tuning the encoder into the head unlocks them and yields the best classification and regression scores in the study.

## 3. Do single-cell foundation models need 512 dimensions for one number?

- Authors: Lecheng Zhang, Yuhao Yang, Stan Z. Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.448983716417681
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40040v1
- PDF: https://arxiv.org/pdf/2611.40040v1
- Local PDF: pdf/2026-12-01_03_Do single-cell foundation models need 512 dimensions for one number.pdf

Single-cell foundation models represent counts through high-dimensional value embeddings or ranked feature tokens. We asked how many dimensions counts need and what the network computes. In a controlled Transformer, a four-dimensional value track separated from a wide gene-identity backbone retains nearly all masked-prediction net gain, and an affine value encoder replaces pretrained value curves with little transfer loss. Across cohorts, clamping detected-gene values retains most gain in annotation, surface-protein prediction and perturbation-shift consistency, consistent with prevalent single-molecule counts. A two-feature encoder combining tie-free rank and within-cell standardised magnitude improves controlled retraining and preserves annotation when grafted onto pretrained scGPT. Gene offsets and three linear cell-level scalars approximate masked prediction and predict responses to count thinning. Depth leads in the controlled model; cell type leads in scGPT. Matched controls show that attribution, attention, dictionary and probe readouts can reflect depth, gene frequency, hub degree or directions that transfer little output.

## 4. PSD-GRN: Pseudotime-Enhanced Signed Directed Graph Learning for Gene Regulatory Network

- Authors: Qi Chen, Kai Wang, Hongliang Zhang, Wei Xiong, Yuan-nong Ye, Bin Zhao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: q-bio.MN
- Relevance: 3.412686181418299
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40324v1
- PDF: https://arxiv.org/pdf/2611.40324v1
- Local PDF: pdf/2026-12-01_04_PSD-GRN_ Pseudotime-Enhanced Signed Directed Graph Learning for Gene Regulatory Network.pdf

A complete characterization of a gene regulatory relationship requires determining its existence, direction, and activating or repressive effect. Existing single-cell gene regulatory network (GRN) inference methods often rely on static expression features, model direction and sign separately, and restrict candidate regulators to predefined transcription factors (TFs). Incomplete reference networks and TF catalogues may therefore exclude potential regulators. We propose PSD-GRN, a pseudotime-enhanced signed directed graph learning framework that partitions cells into consecutive pseudotime stages, extracts stage-specific expression features, and sequentially integrates gene representations. A prior graph is constructed from partially observed regulatory relationships, and magnetic Laplacian spectral convolution encodes regulatory direction and activating or repressive effects. PSD-GRN evaluates ordered gene pairs within the selected gene set and identifies potential regulatory sources beyond predefined TF lists. It supports both directed edge-existence prediction and signed directed regulatory relationship prediction. Across single-cell RNA-seq benchmarks, PSD-GRN achieves comparable or superior performance to baseline methods. In an idiopathic pulmonary fibrosis (IPF) case study, PSD-GRN identifies candidate gains, losses, and sign changes in regulatory relationships across repair- and disease-associated epithelial trajectories, with some changes reproduced in an independent cohort. These findings support its use in identifying potential regulators and trajectory-associated regulatory changes.

## 5. Spatiotemporal Graph Contrastive Learning with Dual-Graph Regularized Sparse Canonical Correlation Analysis for Longitudinal Imaging-Multi-Omics Integration in Early Mild Cognitive Impairment

- Authors: Jin Deng, Tao Xu, Yinning Luo, Mulian Wang, Ying Li, Nizhuan Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-26
- DOI: Unavailable
- Categories: q-bio.QM
- Relevance: 3.356928325077648
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38058v1
- PDF: https://arxiv.org/pdf/2611.38058v1
- Local PDF: pdf/2026-12-01_05_Spatiotemporal Graph Contrastive Learning with Dual-Graph Regularized Sparse Canonical Correlation Analysis for Longitud.pdf

Early mild cognitive impairment (EMCI) is a critical neurobiological window for blocking the conversion from Alzheimer's disease (AD) to dementia. However, longitudinal brain imaging is affected by measurement noise and nonlinear atrophy, and existing association algorithms are limited by single-time-point slices, linear temporal assumptions, and lack of epigenetics and molecular intrinsic topology modeling. To address this, we propose a two-stage framework: deep spatiotemporal purification followed by topology-cooperative target hunting. The front end builds a spatiotemporal graph contrastive learning feature purification engine (ST-GCL) using graph convolution and dynamic temporal self-attention to purify multi-time-point longitudinal imaging sequences, unsupervised, into a robust individual-level spatiotemporal representation. The back end builds a dual-graph regularized multi-task SCCA (DG-MTSCCA) model that, with molecular topology priors, enables dual-omics cooperative target hunting between dynamic imaging trajectories and underlying SNPs and DNA methylation. Simulation tests and ADNI longitudinal cohort experiments show that this framework outperforms advanced longitudinal and multimodal models in association mapping accuracy, feature detection under high noise and small samples, and downstream EMCI early classification and diagnostic performance. Longitudinal association consistency analysis identifies established AD risk genes and vulnerable cortical networks and highlights a set of exploratory candidate biomarkers consistently associated with longitudinal brain structural trajectories. This study bridges the scale gap between brain spatiotemporal phenotypes and omics association analysis and provides a computational system for in-depth analysis of early AD conversion mechanisms. The source code for the STGSCCA framework is available at https://github.com/XT2024-OO/STGSCCA.

## 6. Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution

- Authors: Huanlin Gao, Yantao Li, Shuting Liu, Xueqiang Guo, Xinpei Su, Fang Zhao, Kai Wang, Shiguo Lian
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.3550047683342257
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40667v1
- PDF: https://arxiv.org/pdf/2611.40667v1
- Local PDF: pdf/2026-12-01_06_Accelerating Inference in Diffusion and Flow-Matching Models_ A Cross-Task Survey from Sampling to System Execution.pdf

Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly. Fewer model evaluations or sparser attention often yield smaller end-to-end gains than their computational savings suggest, and methods that work well in one task may transfer poorly to another. This survey reviews over 300 methods and organizes acceleration for continuous models into five categories: sampling and trajectory optimization, efficient attention and sparsity, caching and computation reuse, model compression and low-precision computation, and system optimization and parallel execution. We examine how these methods reduce model evaluations, per-step computation, memory traffic, communication, and scheduling overhead, and assess their adaptation requirements and trade-offs among quality, latency, and memory. We extend the analysis to diffusion language models (dLLMs), where bidirectional attention allows committed token representations to evolve across rounds, and review parallel commitment, selective state reuse, speculative verification, and specialized serving. Across tasks, structural dependencies determine which approximations preserve properties such as temporal coherence in video and geometric fidelity in 3D. The pipeline's critical path, including decoding and communication, determines realized speedups. Reliable evaluation therefore requires explicit baselines, matched workloads, clear timing boundaries, and task-specific quality criteria. We also examine how errors interact when optimizations are combined and identify open challenges in joint computation allocation, cross-task transfer, hardware-aware serving, and reliable parallel progress for long-horizon, real-time, and multimodal generation.

## 7. Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings

- Authors: Feijiang Li, Zizheng Jiu, Yuhua Qian, Jieting Wang, Liang Du
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.34027546427001
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.41055v1
- PDF: https://arxiv.org/pdf/2611.41055v1
- Local PDF: pdf/2026-12-01_07_Clustering-Friendly Image Representations via Fusion of Global Semantic and Local Relational Embeddings.pdf

Image-text models such as CLIP provide powerful pre-trained visual features that enable strong zero-shot transfer and have been widely adopted in unsupervised learning. However, for image clustering on specific datasets, representations extracted from foundation models are not always well-suited to the target data distribution, thereby limiting their effectiveness. To address this issue, we propose FSRC, a deep clustering framework that introduces a new paradigm of adapting pretrained representations to unlabeled data structures before optimizing cluster assignments. Specifically, FSRC introduces a Local Relation Encoder (CNN+GAT) to capture relational cues among image patches and generate local relational embeddings, which complement the global semantic embeddings extracted from foundation visual models. These two types of embeddings are integrated through a mutual distillation mechanism that jointly optimizes the global and local clustering heads using distillation, alignment, and entropy losses, promoting consistency and enhancing representational separability. Based on the fused representations, a lightweight clustering classifier is trained with cross-entropy and entropy losses to generate and iteratively refine pseudo-labels, yielding the final clustering assignments. Extensive experiments on 18 benchmark datasets demonstrate that modeling local relational information significantly improves representation separability, as measured by triplet accuracy. FSRC achieves state-of-the-art clustering performance with strong stability across 7 different visual models. Project page: https://zizhjiu.github.io/FSRCPage/

## 8. Probabilistic Output-Space Multimodal Alignment for Biological Foundation Models

- Authors: Aurelien Pelissier
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.LG, q-bio.QM
- Relevance: 3.325257899250335
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40569v1
- PDF: https://arxiv.org/pdf/2611.40569v1
- Local PDF: pdf/2026-12-01_08_Probabilistic Output-Space Multimodal Alignment for Biological Foundation Models.pdf

Masked language modeling (MLM) has transformed biological sequence modeling by learning conditional token distributions. However, continuous biological measurements are often modeled through pointwise regression or numerical tokenization, limiting structured probabilistic inference. We introduce Probabilistic Output-Space Multimodal Alignment (POMA), a framework that unifies categorical MLM and mean squared error as special cases of a generalized masked likelihood objective over native observation spaces. By retaining predictive distributions, POMA connects heterogeneous pretrained foundation models through unit-invariant, reference-centered likelihood ratios. The statistical structure of these distributions naturally enables correlation-aware scoring, analytical conditioning, and Bayesian evidence propagation across biological candidates, supporting concurrent prediction, experimental acquisition, and property-conditioned generation. Extensive evaluations across molecules, spectroscopy, protein engineering, antibody design, single-cell multi-omics, and regulatory genomics demonstrate the versatility of this framework. POMA thus establishes native predictive distributions as a reusable interface for multimodal probabilistic reasoning and uncertainty-aware biological discovery.

## 9. Representation-Augmented Diffusions

- Authors: Farrin Marouf Sofian, Kushagra Pandey, Stephan Mandt
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-28
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.LG, stat.ML
- Relevance: 3.293492300780617
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38485v1
- PDF: https://arxiv.org/pdf/2611.38485v1
- Local PDF: pdf/2026-12-01_09_Representation-Augmented Diffusions.pdf

Diffusion models achieve state-of-the-art sample quality but lack an inherent mechanism to learn explicit semantic representations of the data. We propose Representation-Augmented Diffusions (RAD), a new class of diffusion models that augments the denoising process with semantic representations as latent variables. We derive a variational lower bound for this model that recovers existing representation alignment methods as special cases and motivates a practical training objective. Our framework reveals a simple design choice that existing representation alignment methods leave unused: feeding the aligned representation back into the denoiser. This idea leads to order-of-magnitude reductions in the training iterations and sampling steps needed to reach a given sample quality, along with improved data efficiency, over standard diffusion. For instance, on class-conditional ImageNet 256x256 without classifier-free guidance, RAD matches the FID of SiT (trained for 7M iterations) with 70x fewer training iterations while preserving discriminative properties, demonstrating that strong representations can be learned without compromising sample quality. Across model scales, RAD outperforms or performs comparably to state-of-the-art representation alignment methods. RAD is also particularly effective with few sampling steps, and transfers to text-conditioned image generation. Overall, RAD is a strong alternative for efficient diffusion model training. Our code and models are available at https://github.com/mandt-lab/RAD

## 10. Euclidean Drifting is a Strong Topological Baseline

- Authors: Luke Thompson, Xiaoyu Li, Dai Shi, Andi Han, Junbin Gao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-28
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.2303463338256218
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38938v1
- PDF: https://arxiv.org/pdf/2611.38938v1
- Local PDF: pdf/2026-12-01_10_Euclidean Drifting is a Strong Topological Baseline.pdf

Topological flow matching and Schrödinger bridge models build the Hodge Laplacian into continuous-time dynamics for signals on graphs and simplicial complexes. We ask whether it helps Drifting Models, which generate a sample in one network evaluation. We add topology in two separable places: the loss, through a Hodge-Sobolev metric with heat-kernel smoothing, and the predictor, through graph propagation. With affinities fixed, the Hodge loss only rescales each spectral component of the Euclidean update by a positive factor. In seven matched comparisons on five benchmarks, the Hodge loss never improves significantly, and sweeping its two hyperparameters finds no setting that helps consistently. Replacing the predictor's Laplacian with a randomly permuted copy does not change $W_1$. On brain data, Euclidean Drifting with a graph predictor beats our I-TFM reproduction with one network evaluation instead of 1,000.

## 11. GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models

- Authors: Vidhi Agrawal, Konstantinos Stefanidis, Alexandros Iosifidis
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG, cs.RO
- Relevance: 3.1947104099492267
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40869v1
- PDF: https://arxiv.org/pdf/2611.40869v1
- Local PDF: pdf/2026-12-01_11_GRAF-VLA_ Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models.pdf

Vision-language-action (VLA) models increasingly combine pretrained vision-language backbones with diffusion- or flow-matching-based action decoders, whose cross-attention is rectangular and repeatedly evaluated across denoising steps. However, existing post-hoc explainability methods do not explicitly account for this structure. We introduce GRAF-VLA, which aggregates rectangular cross-attention relevance across steps, heads, and layers, combining it with self-attention relevance and Grad x Input state attribution to produce relevance maps over visual, language, and state inputs in a single backward pass. We evaluate the resulting explanations through causal interventions, using per-step action-distance measurements and adaptive closed-loop rollouts on Meta-World MT50 and LIBERO, with Evo-1 as the evaluation model. Comparisons with attention-based baselines (AGVP) and random-region controls demonstrate that GRAF-VLA identifies task-relevant input regions, consistently outperforming random controls and achieving competitive performance against AGVP across both environments. Its results further highlight the benefits of explicitly accounting for different structures of diffusion-based VLA policies. Overall, we contribute an attribution method tailored to diffusion-based VLA policies and a causal evaluation methodology for assessing their explanations.

## 12. Towards Robust Adaptation of Graph Foundation Models under Label Noise

- Authors: Rui Zhao, Bin Shi, Bo Dong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: 10.1109/TKDE.2026.3759196
- Categories: cs.LG, cs.SI
- Relevance: 3.156915215754737
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.39660v1
- PDF: https://arxiv.org/pdf/2611.39660v1
- Local PDF: pdf/2026-12-01_12_Towards Robust Adaptation of Graph Foundation Models under Label Noise.pdf

Graph foundation models (GFMs) have shown promising transferability across tasks, but adapting them to downstream settings still relies heavily on fine-tuning. Under label noise, however, adaptation becomes particularly challenging: GFMs cannot reliably detect corrupted labels before adaptation, yet direct supervised fine-tuning on noisy data may distort the useful priors learned during pre-training. To address this issue, we propose Prototype-calibrated Adaptation with Collaborative Tuning (PACT), a teacher-student distillation framework in which a robust teacher distills guidance to the student, aided by prototypes derived from pre-trained GFM priors. Specifically, PACT first employs a parameter-efficient LoRA teacher, which is less prone to memorizing noisy labels, to provide stable supervision for a high-capacity student and thus prevent pre-trained GFM representations from being rapidly distorted during full fine-tuning. With these representations preserved, PACT further introduces a graph-aware prototype calibration module that constructs class prototypes from frozen representations for reliable sample selection and label correction. Extensive experiments on multiple benchmark datasets across diverse noise settings demonstrate the effectiveness and robustness of PACT.

## 13. Evaluating Neural Data Tokenizers: A Framework for Assessing Learned Representations of Spiking Activity

- Authors: Federico D'Agostino, Alex Gilbert, Susanne Keller, Jaivardhan Kapoor, Nicolas Reategui, Vedang Lad, Matthias Kuemmerer, Jai Bhagat, Emin Orhan, Hasan A. Bedel, Nikos Karantzas, Fabian H. Sinz, Surya Ganguli, Jakob H. Macke, Alexander S. Ecker, Katrin Franke, Sophia Sanborn, Matthias Bethge, Andreas S. Tolias, Konstantin F. Willeke
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-28
- DOI: Unavailable
- Categories: q-bio.NC, cs.AI
- Relevance: 3.1334723271330844
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38540v1
- PDF: https://arxiv.org/pdf/2611.38540v1
- Local PDF: pdf/2026-12-01_13_Evaluating Neural Data Tokenizers_ A Framework for Assessing Learned Representations of Spiking Activity.pdf

Foundation models of brain activity aim to learn representations from large-scale neural recordings that generalize across sessions, subjects, species, and downstream tasks. Transformer-based models have emerged as a promising architecture for this goal and all begin with the same first step - tokenization: transforming sparse neuronal data into vector representations that downstream networks can consume. In other areas of machine learning, tokenization is its own design problem, distinct from the downstream foundation model. Several mostly implicit tokenization approaches dominate the literature, but their impact on downstream performance has not been systematically evaluated. Here, we propose four explicit desiderata for a neural tokenizer - reconstruction fidelity, downstream utility, cross-instance generalization, and compression - and a framework of metrics spanning seven dimensions, including firing statistics, encoding and decoding, and latent structure and robustness. We assemble a benchmark of ten public datasets spanning diverse species, brain areas, recording technologies, and behavioral paradigms, and evaluate a representative set of discrete and continuous tokenizers, both single-neuron and population variants. Across the strategies evaluated, we show how tokenizers trained only on reconstruction can support downstream tasks. Yet reconstruction alone is misleading: reconstruction quality and downstream utility can be sharply dissociated. Our multi-axis framework is a response to this failure mode. These findings highlight tokenization as a critical and underexplored design axis in brain foundation models, and suggest that further progress will require continued systematic study of tokenization strategies. We release the data preparation code, training pipeline, evaluation suite, and trained tokenizers as a community resource.

## 14. Nonlinear Representation Learning in Deep Generative Models for Out-of-distribution Generation

- Authors: Bryon Aragam, Yida Lyu, Ruiyi Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: stat.ML, cs.LG, math.ST
- Relevance: 3.112998844765875
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.41411v1
- PDF: https://arxiv.org/pdf/2611.41411v1
- Local PDF: pdf/2026-12-01_14_Nonlinear Representation Learning in Deep Generative Models for Out-of-distribution Generation.pdf

We show how commonly used deep generative models, when trained on sufficiently diverse data from multiple environments, are capable of out-of-distribution generation. The model we study uses ReLU architectures, does not impose similarity conditions between training and testing environments, and does not require any samples from the test distribution. This is a strong form of zero-shot OOD generation that is enabled by learning structured nonlinear representations that disentangle the differences between training environments. We discuss two applications to concept alignment and compositional generalization. As a matter of independent interest, the proof involves a quantitative stability result for nonlinear decoders defined through ReLU networks. These results establish the provable benefits of representation learning on finite samples for downstream applications.

## 15. Do You CARE to Generalize? Extracting Robust Concept Directions in LLMs

- Authors: Sweta Karlekar, Claudia Shi, Aahlad Manas-Puli, Carolina Zheng, John Bowlan, Michal Kucer, Maggie Makar, David Blei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.1086031512642824
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40128v1
- PDF: https://arxiv.org/pdf/2611.40128v1
- Local PDF: pdf/2026-12-01_15_Do You CARE to Generalize_ Extracting Robust Concept Directions in LLMs.pdf

Transformer-based large language models (LLMs) encode many high-level concepts as linear directions in activation space. Such concept directions support measurement, quantifying a concept's presence, and intervention, steering the model's behavior. In practice, a direction learned in one context often fails in another, such as a new prompt style, source dataset, or target group. We treat these contexts as environments and cast concept-direction extraction as a multi-environment out-of-distribution (OOD) generalization problem. This framing exposes two reasons a direction can fail to transfer: it may pick up features that merely correlate with the concept in the training environments, or the concept may genuinely be encoded differently across environments. Invariance methods from the OOD literature address the first problem but not the second, since forcing a single invariant direction discards context-specific structure that can carry the concept. We introduce Context-Aided Representation Extraction (CARE), which addresses both. CARE decomposes each concept direction into a shared direction, common to all environments and optionally regularized for invariance, plus an orthogonal environment-specific residual. We evaluate CARE on subject-verb agreement, refusal of harmful prompts, and toxicity across four LLMs. Under shifts in the environment-label relationship, CARE measures concepts more accurately than standard and OOD baselines while remaining effective for intervention. The shared direction transfers to environments and datasets never seen in training, and the residuals can improve intervention when the environment is known. In a semi-synthetic study with known concept structure, CARE's decomposition recovers the shared and context-specific components of the concept. Code is available at https://github.com/blei-lab/care.

## 16. Weaving 3D Physics and Property Models on a Self-Improving Molecular Loom

- Authors: Shangqian Chen, Guojiang Zhao, Zeng Yu, Jiankun Wang, Hongshuai Wang, Zhifeng Gao, Linfeng Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-27
- DOI: Unavailable
- Categories: cs.AI, q-bio.BM
- Relevance: 3.084933955302901
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38107v1
- PDF: https://arxiv.org/pdf/2611.38107v1
- Local PDF: pdf/2026-12-01_16_Weaving 3D Physics and Property Models on a Self-Improving Molecular Loom.pdf

Foundation models for 3D molecular generation, property prediction, and interatomic potentials have matured rapidly as standalone artifacts. Yet translating them into industrial discovery pipelines remains difficult: teams rely on black-box predictors that cannot be retrained per campaign, out-of-distribution surrogate errors trigger reward hacking in reinforcement learning, and point-cloud generators suffer cross-scale gradient interference and charge artifacts. Here we introduce Loom, a composable framework weaving reusable property predictors, hot-swappable interatomic potentials, and 3D generators into a physics-grounded recursive self-improvement loop without modifying external predictor weights. First, a unified asset protocol and declarative critic bus mount differentiable 3D networks, QSAR ensembles, chemistry rules, and force fields behind applicability-domain and mechanical strain gates. Second, a heteroscedastic Gaussian-process atlas separates generator dispersion from epistemic uncertainty, confining inner reinforcement learning to trusted regimes while routing blindspot scaffolds to quantum calibration via zero-retrain Bayesian residual wrappers. Third, scale-decoupled topological policy optimization and zero-displacement valence grounding ensure low-strain, closed-shell 3D structures across octree autoregressive and flow-matching backbones. Across scaffold-disjoint OE62 benchmarks, Loom restores unit calibration slope, eliminates spurious zwitterions, cuts cross-foundation hacking gaps by $4.6\times$ under synthesis constraints, and delivers $4.4\times$ to $9.65\times$ blind hit growth over offline and live PBE0/def2-TZVP self-improvement rounds, while sparse octree weaving surpasses $21.6\times$ costlier flow matching in unbiased PBE0 hit yield.

## 17. Tracing the Roots: Leveraging Temporal Dynamics in Diffusion Trajectories for Origin Attribution

- Authors: Andreas Floros, Seyed-Mohsen Moosavi-Dezfooli, Pier Luigi Dragotti
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2024-11-12
- DOI: Unavailable
- Categories: cs.CV, cs.CR, cs.LG
- Relevance: 3.0774726526077067
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2411.07449v3
- PDF: https://arxiv.org/pdf/2411.07449v3
- Local PDF: pdf/2026-12-01_17_Tracing the Roots_ Leveraging Temporal Dynamics in Diffusion Trajectories for Origin Attribution.pdf

Diffusion models have transformed image synthesis through iterative denoising, by defining trajectories from noise to coherent data. While their capabilities are widely celebrated, a critical challenge remains unaddressed: ensuring responsible use by verifying whether an image originates from a model's training set, its novel generations or external sources. We introduce a framework that analyzes diffusion trajectories for this purpose. Specifically, we demonstrate that temporal dynamics across the entire trajectory allow for more robust classification and challenge the widely-adopted "Goldilocks zone" conjecture, which posits that membership inference is effective only within narrow denoising stages. More fundamentally, we expose critical flaws in current membership inference practices by showing that representative methods fail under distribution shifts or when model-generated data is present. For model attribution, we demonstrate a first white-box approach directly applicable to diffusion. Ultimately, we propose the unification of data provenance into a single, cohesive framework tailored to modern generative systems.

## 18. Do MLLMs Have Human-Like Spatial Commonsense?

- Authors: Xiaofan Lin, Shiwei Zhang, Peng Zhang, Yanhao Wu, Shaokun Wang, Dongyang Zhang, Xinyu Zhou, Guiduo Duan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.0751716279325976
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40964v1
- PDF: https://arxiv.org/pdf/2611.40964v1
- Local PDF: pdf/2026-12-01_18_Do MLLMs Have Human-Like Spatial Commonsense.pdf

Spatial commonsense is an innate human ability that enables people to understand scene layouts and infer unseen content. Despite rapid advances in multimodal large language models (MLLMs), whether they possess human-like spatial commonsense remains an open question. To this end, we introduce SCRO-Bench (Spatial Commonsense Reasoning using Occlusion), a benchmark that uses occlusion to evaluate whether MLLMs possess spatial commonsense and the ability to leverage it in reasoning. The benchmark introduces occlusion into images of object clusters drawn from counting datasets, requiring models to apply spatial commonsense cues (e.g., cluster boundaries and layout completeness) to determine whether a specified occluded region covers at least one instance of the queried category. SCRO-Bench comprises 1,672 natural images, covering 120 object categories, along with two controlled synthetic test sets. We evaluate eight MLLMs and establish a human baseline, finding that the evaluated models perform substantially worse than humans and exhibit higher false positive rates than false negative rates overall. Further diagnostic and commonsense guidance experiments suggest that models possess some spatial commonsense but have yet to attain human-like competence, while explicit commonsense guidance can improve their performance. SCRO-Bench provides a foundation for evaluating and improving the capabilities of MLLMs that utilize spatial commonsense in reasoning. Project page: https://wuxianjingong123.github.io/scro-bench/

## 19. Dynamic Hybrid Sparse Pruning via Fine-grained Sensitivity Allocation for Large Language Models

- Authors: Dinghao Li, Junhao Liu, Yao Zhou
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.063530840310349
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.39240v1
- PDF: https://arxiv.org/pdf/2611.39240v1
- Local PDF: pdf/2026-12-01_19_Dynamic Hybrid Sparse Pruning via Fine-grained Sensitivity Allocation for Large Language Models.pdf

The parameter scale of large language models (LLMs) makes compression a prerequisite for deployment. Semi-structured pruning is a practical route, but existing methods decide sparsity at a coarse layer or matrix granularity, ignoring strong intra-matrix sensitivity variation and forcing sub-blocks of different importance into the same hardware pattern. This paper proposes a dynamic hybrid sparse pruning method featuring sensitivity-guided hybrid sparsity (SGHS). Semi-structured pruning is formulated as a sensitivity redistribution problem under a global sparsity constraint. A weight-level sparsity budgeting mechanism estimates matrix-level pruning tolerance from curvature statistics and converts the global target into matrix-specific budgets, and a sub-block pattern selection strategy scores sub-blocks from local saliency and mask-coverage evidence to assign heterogeneous N:M patterns within each matrix. Denser patterns are thus preserved where the model is sensitive without changing the compression target. Experiments on multiple LLMs and benchmarks show consistently lower perplexity degradation and higher zero-shot accuracy than competing post-training pruning approaches.

## 20. A Unified View of Distribution Shift in Machine Learning: From Classical Foundations to Foundation Models

- Authors: Behraj Khan, Tahir Qasim Syed
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.049412458661034
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40336v1
- PDF: https://arxiv.org/pdf/2611.40336v1
- Local PDF: pdf/2026-12-01_20_A Unified View of Distribution Shift in Machine Learning_ From Classical Foundations to Foundation Models.pdf

Distribution shift occurs when the data distribution changes between training and deployment. This survey unifies the terminology used to study distribution shift across classical machine learning, federated learning, foundation models, and world models. We connect a taxonomy of changes in the joint distribution of inputs and labels to causal assumptions that determine which shifts can be identified. We review methods for shift detection, correction, and performance estimation without target labels, and organize adaptation methods by what target information is available and when. We synthesize evidence that changes in the label distribution conditional on inputs dominate on the tabular benchmarks reviewed, and connect the taxonomy to anomaly, open-set, and out-of-distribution detection. For foundation models, we examine effective robustness, robust fine-tuning, and test-time adaptation. For world models, where an agent's actions shape the data it encounters, we bound model-based decision error in terms of a policy-induced density ratio and a horizon-dependent model error, and identify conditions under which interaction reveals dynamics shifts on the visited support. We summarize benchmarks and metrics, compare the scope of 27 existing surveys, and outline open research problems.

## 21. Redefining the Pareto Frontier with AWX, a Swarm-Native Agent Orchestration with Cost-Aware Multi-Tier Intelligence

- Authors: Akash Gupta, Srinivas Billa, Xavi Amatriain
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-09-07
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL, cs.MA
- Relevance: 3.0244314481477943
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.37962v1
- PDF: https://arxiv.org/pdf/2611.37962v1
- Local PDF: pdf/2026-12-01_21_Redefining the Pareto Frontier with AWX, a Swarm-Native Agent Orchestration with Cost-Aware Multi-Tier Intelligence.pdf

Production deployments of large language models face a cost-quality dilemma: frontier models are expensive at scale, while cheaper models fail unpredictably. We present Agent Weaver eXtreme (AWX), a domain-agnostic framework that coordinates heterogeneous LLMs through swarm-intelligence-inspired stigmergic signals. AWX attains accuracy comparable to state-of-the-art frontier LLMs at a fraction of their cost, redefining the Pareto frontier for multi-model systems.

## 22. LoopVGGT: Training-Free Looped Vision Geometry Transformers

- Authors: Yifei Liu, Jiahui Sun, Huaxi Huang, Hongjie Zhang, Xiao Sun, Zhihang Zhong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-27
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.022022504535804
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38227v1
- PDF: https://arxiv.org/pdf/2611.38227v1
- Local PDF: pdf/2026-12-01_22_LoopVGGT_ Training-Free Looped Vision Geometry Transformers.pdf

Can the geometric predictions of pretrained feed-forward models be improved without retraining or fine-tuning? We investigate training-free looped inference across five geometric foundation models: VGGT, Pi3, Depth Anything~3, MapAnything, and VGGT-$Ω$. We introduce LoopVGGT, an architecture-aware framework that replays a contiguous block window with damped updates while preserving each backbone's native computation graph, including paired within-view and cross-view attention, specialized or scale tokens, and dense head interfaces. For VGGT, we further incorporate a dual-stream cache update so looping extends to windows containing intermediate DPT readout layers. Across nine static and dynamic benchmarks with one fixed configuration per model, looped inference yields broad aggregate improvements and substantial dataset-level gains, raising VGGT's HiRoom reconstruction F1 from 53.79 to 60.43 and improving all reported reconstruction metrics for MapAnything. We further characterize task-dependent trade-offs, task-specialist alternatives, and retrospective single-source transfer across multiple backbones. Diagnostic analyses on HiRoom show that higher intra-window feature similarity correlates with larger reconstruction gains in VGGT and Pi3, downstream feature-direction deviation separates beneficial from harmful VGGT windows, and consistent cache updates enable effective looping even across internal DPT readout layers. Our code is publicly available at https://github.com/Visionary-Laboratory/LoopVGGT.

## 23. EnLA: Enriching Linear Attention for Diffusion Transformers

- Authors: Soumya Banerjee, Vinay Kumar Verma, Xiang Cheng, Ricardo Henao, Lawrence Carin
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.0175635197107917
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40678v1
- PDF: https://arxiv.org/pdf/2611.40678v1
- Local PDF: pdf/2026-12-01_23_EnLA_ Enriching Linear Attention for Diffusion Transformers.pdf

Diffusion transformers generate high-quality images, but the quadratic cost of softmax attention makes long token sequences expensive. Linear attention removes this cost by summing the key-value outer products of all tokens into one shared state per head, which every query then reads; this uniform aggregation, however, degrades generation quality. We propose EnLA, which enriches the keys and values before they are aggregated. A lightweight spatial mixer network (SMN), built from pointwise and depthwise convolutions, mixes features across attention heads and across neighboring spatial positions, and outputs signed residual corrections to the kernel-transformed keys and to the values. Queries and the key-based normalization are left unchanged, so the operator remains linear in the number of tokens. On ImageNet-1K class-conditional generation, EnLA improves FID over vanilla linear attention, LiT, and softmax attention at every DiT scale from S/2 to XL/2 (e.g., 18.40 vs. 22.03 and 19.68 for linear and softmax attention on DiT-XL/2 without guidance). EnLA also improves FID when finetuning a pretrained SANA text-to-image model on three datasets, and improves ImageNet-1K classification accuracy on DeiT backbones. An analysis of the trained model shows that the key corrections account for most of the change in the attention readout.

## 24. Decentralized Predictor--Corrector Sampling for Offline Edge Optimization

- Authors: Zai Shi, Bincheng Zhu, Kaikai Chi, Saiqin Long
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.006192593392212
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.39648v1
- PDF: https://arxiv.org/pdf/2611.39648v1
- Local PDF: pdf/2026-12-01_24_Decentralized Predictor--Corrector Sampling for Offline Edge Optimization.pdf

Decentralized offline optimization seeks high-utility configurations from heterogeneous historical data across edge nodes through local learning and neighbor exchanges, while keeping raw data and model parameters local. In this paper, we focus on communication cost at matched generation quality and common-support satisfaction. To this end, we propose calibrated product diffusion score tracking (CPDST), a decentralized predictor--corrector sampler combining local noise-conditioned diffusion models trained by reward-weighted score matching. Its predictor calibrates transport between noise levels using local moment estimates, while score-tracked Langevin correction addresses residual mismatch through peer-to-peer exchanges. For bounded design domains, we establish nonasymptotic Wasserstein bounds for non-log-concave targets, separating model, network, and discretization errors and linking sampling accuracy to communication budgets for offline-optimality guarantees under a coverage condition. Beyond fixed-target guarantees, we derive correction-cost lower bounds for heterogeneous bounded local factors. At prescribed levelwise accuracies, these bounds show when sharing calibration across candidate chains reduces total communication. Experiments across multiple applications demonstrate improved solution quality and common-support satisfaction over baselines under communication constraints. Further experiments quantify calibration gains across candidate counts and dimensions at equal communication cost.

## 25. Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?

- Authors: Dimitrios Andreakis, Robert E. Blackwell, Anthony G. Cohn, Manolis Koubarakis
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-30
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.005729612076096
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.41807v1
- PDF: https://arxiv.org/pdf/2611.41807v1
- Local PDF: pdf/2026-12-01_25_Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions.pdf

Cohn and Blackwell (2024, 2025) found that small language models achieve substantially lower accuracy than large language models on cardinal direction reasoning tasks. This capability gap poses a substantial barrier to deploying spatially-aware autonomous agents on resource-constrained edge devices (e.g., real-time embodied robotics and local navigation agents). In this paper, we investigate whether small language models can be fine-tuned to reliably perform cardinal direction reasoning. Through a controlled, 11-part diagnostic ablation study on the benchmark of Cohn and Blackwell (2024) (hereafter referred to as the COSIT-CD benchmark), we evaluate a 1-billion-parameter model (gemma-3-1b-it) to reverse-engineer its spatial learning mechanics. We discover that text-based small language models do not possess an inherent capacity for cardinal direction reasoning; rather, their spatial deduction relies heavily on discrete syntactic pattern matching. We demonstrate that while In-Context Learning and generic spatial datasets (StepGame) fail to bridge this reasoning gap, targeted weight updates can teach the model to correctly apply conflicting spatial rules and ignore irrelevant vocabulary. Ultimately, we define the "Minimum Viable Dataset", a rigorously curated framework designed to isolate the exact syntactic thresholds required for cardinal direction reasoning. By explicitly mapping these syntactic structures, our model trained on this dataset achieves 100.00% accuracy on the COSIT-CD benchmark, demonstrating that reliable, domain-specific spatial logic can be embedded directly into highly constrained architectures. All scripts, datasets, and experimental results are publicly available at our GitHub repository (https://github.com/EncodedMind/Can-Small-Language-Models-reason-about-cardinal-directions).

## 26. From Frozen Features to Gaussian Token Spaces: Gradient-Free Kernel Prediction for Earth Observation

- Authors: Dominik J. Mühlematter, Philip Janz, Xue Xia, Konrad Schindler, Helge Aasen, Mehmet Ozgur Turkoglu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-28
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.973168282700487
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38700v1
- PDF: https://arxiv.org/pdf/2611.38700v1
- Local PDF: pdf/2026-12-01_26_From Frozen Features to Gaussian Token Spaces_ Gradient-Free Kernel Prediction for Earth Observation.pdf

To make use of Earth observation (EO) foundation models, users must train a task-specific decoder, and often also fine-tune the foundational encoder for their task. This adds computational cost and can lead to overfitting when labeled examples are scarce. We propose an alternative way to employ pretrained foundation models: we show that one can, without any gradient-based optimization, reorganize the geometry of the pretrained feature space such that it becomes decodable with elementary predictors. Using ideas from self-supervised feature learning, we warp the feature space to give it an isotropic Gaussian distribution, and show that in this transformed space accurate predictions can be made with simple kernel-based prediction. The principle generalizes across different EO foundation models and makes it easy to integrate additional features such as DINOv3 as well as classical handcrafted spectral descriptors. Our approach is computationally very cheap and takes only a few minutes to set up. Across multiple EO benchmarks, its performance is comparable to the state of the art (sometimes even better). Moreover, it remains effective in data-scarce and few-shot settings.

## 27. Lost in the Slots: Revisiting Object-Centric Representations in the era of Foundation Models

- Authors: Priyam Dey, Aditya Sahdev, Omkar Mahesh Kashyap, R. Venkatesh Babu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-28
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 2.969045487895909
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38775v1
- PDF: https://arxiv.org/pdf/2611.38775v1
- Local PDF: pdf/2026-12-01_27_Lost in the Slots_ Revisiting Object-Centric Representations in the era of Foundation Models.pdf

Object-centric representation learning (OCL) has long been proposed as a principled solution to the binding problem, promising improved compositional reasoning and robustness. Yet its effectiveness in the era of foundation models remains unclear. We systematically evaluate whether explicit object-centric (OC) representations improve binding by pairing slot-based representations with pretrained foundation LLMs and evaluating them on diverse open-ended VQA, grounding, and hallucination benchmarks. Contrary to common assumptions, we find that slot-based OC representations consistently underperform dense patch-based features across all settings. To understand these failures, we analyze slot representations through the lens of the core components of binding: scene segregation and object representation, and identify three key limitations: (i) inferior scene segregation compared to the implicit grouping already present in pretrained visual backbones, (ii) inherent information loss introduced during slot encoding that degrades downstream reasoning, and (iii) weak attribute encoding of fine-grained object properties such as category, color, and spatial position. Extending our analysis beyond slot representations, we find that although dense visual representations exhibit stronger binding, they are themselves imperfect, with additional binding failures arising in the LLM. Overall, our findings challenge the practical utility of existing OCL methods in foundation models and suggest that future approaches should preserve rich visual information while introducing object-centric mechanisms that enable more reliable multimodal binding.

## 28. Emergent Abilities of Tabular Foundation Models: From Tables, to Text, Images, and Robotics

- Authors: Marcos V. Conde, Laura Fink, Olivier Grellier, Sri Ambati
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-28
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9473968266287898
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.38843v1
- PDF: https://arxiv.org/pdf/2611.38843v1
- Local PDF: pdf/2026-12-01_28_Emergent Abilities of Tabular Foundation Models_ From Tables, to Text, Images, and Robotics.pdf

Tabular foundation models (TFMs) now rival or outperform tuned gradient-boosted trees on standard tabular benchmarks, performing in-context inference in one forward pass after pretraining on millions of synthetic tables. Yet nearly all TFM research remains confined to tables. We explore new capabilities and applications of TFMs across four domains absent from pretraining: natural language, images, motion forecasting, and sensor-driven control. Because a deployed TFM standardises each column and averages over column permutations, it operates on numerical row geometry with no trained multimodal projector. Writing sentence embeddings, flattened pixels, motion histories, or LiDAR scans as columns lets one frozen checkpoint (TabH2O) reach 93.3% on IMDb and 100-shot MNIST, add +24 balanced-accuracy points on mixed text-and-tabular fraud detection, beat matched linear, tree, and neural baselines on motion forecasting and robot cloning, and steer a car from LiDAR. We also measure where transfer breaks down: scarce context, near-linear targets, and distribution shift.

## 29. TableLoop: Tabularizing Multimodal Data via Rubric Evolution

- Authors: Yutong Bi, Carson Dudley, Ege Onur Taga, Xiaofeng Liu, Samet Oymak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.945490384346383
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.40072v1
- PDF: https://arxiv.org/pdf/2611.40072v1
- Local PDF: pdf/2026-12-01_29_TableLoop_ Tabularizing Multimodal Data via Rubric Evolution.pdf

Many prediction tasks depend on information distributed across text, images, and structured measurements. We introduce TableLoop, a flexible framework that connects language and vision-language models with tabular predictors through learned natural-language rubrics, closing the loop between what a model measures and how useful those measurements are for downstream prediction. A frozen scoring model applies each rubric to produce numeric features, while a tabular predictor's validation performance and errors guide iterative revisions to the rubric's criteria and scoring instructions. The resulting interpretable features are combined with structured measurements for prediction. TableLoop requires no language-model tuning and supports interchangeable scoring models, tabular predictors, and evolution methods. Across nine tasks across clinical risk, persuasion outcomes, essay quality, peer-review, skin-lesion malignancy, and fungal species identity, TableLoop outperforms both structured-data-only prediction and calibrated zero-shot prediction by a larger language or vision-language model in 26 of 27 configurations. TableLoop also outperforms frozen-embedding baselines on 6 of 7 tasks and prompt-optimized direct predictors on all tested tasks. Ablations further demonstrate the value of iterative rubric refinement for downstream tabular prediction. Notably, TableLoop using a smaller open-weight scorer can outperform direct prediction with a frontier model, showing that a smaller model can support stronger predictions when used to extract task-specific features rather than predict the target directly. Beyond prediction, TableLoop produces reusable, interpretable feature tables grounded in real observations, offering a potential source of training and adaptation data for tabular foundation models and an inspectable interface for multimodal-to-table learning.

## 30. Semantic Communications for 6G: From Deep Joint Source-Channel Coding to Foundation Models and Agentic AI

- Authors: Yiheng Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-29
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9431746811054014
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2611.39522v1
- PDF: https://arxiv.org/pdf/2611.39522v1
- Local PDF: pdf/2026-12-01_30_Semantic Communications for 6G_ From Deep Joint Source-Channel Coding to Foundation Models and Agentic AI.pdf

Semantic communication (SemCom) shifts the design objective of a communication system from the faithful reproduction of bits to the faithful delivery of meaning, task-relevant information, or actionable intent. Driven by the demands of sixth-generation (6G) networks (immersive extended reality, autonomous machines, digital twins, and massive machine-type intelligence), the field has grown from a handful of deep joint source-channel coding (DeepJSCC) prototypes in 2019 into a broad research area spanning semantic information theory, multimodal coding, knowledge-aware reasoning, generative receivers, large AI models, multi-user networking, security, and standardization. This survey provides a structured and critical account of that evolution. We first formalize a unified three-level system model that maps the three levels of communication identified by Weaver (technical, semantic, and effectiveness) onto modern learning-based architectures, and we organize the literature along six cross-cutting dimensions. We then trace the development lineage from 2019 to 2026, review semantic coding and modality-specific systems, and examine the two most transformative recent threads: knowledge/reasoning-enabled SemCom and generative/foundation-model-empowered SemCom. Network-level design, security and privacy, evaluation, and standardization are treated as first-class topics rather than appendices. The survey is built on 169 bibliographic records whose titles, authors, and dates were individually verified; 142 of them (84.0%) date from 2023 or later, including 74 records from 2025-2026. We conclude with open problems in semantic information theory, trustworthy generative reconstruction, knowledge-base synchronization, coexistence with legacy bit-oriented infrastructure, and measurable standardization.
