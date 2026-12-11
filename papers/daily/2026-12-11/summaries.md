# Paper Daily Reading - 2026-12-11

## 1. TGSA: Topology-Guided Semantic Adaptation for Zero-Shot Node Classification on Text-Attributed Graphs with LLMs

- Authors: Wenxuan Sun, Yongqi Huang, Jitao Zhao, Dongxiao He, Weixiong Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.6073354231912207
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16821v1
- PDF: https://arxiv.org/pdf/2612.16821v1
- Local PDF: pdf/2026-12-11_01_TGSA_ Topology-Guided Semantic Adaptation for Zero-Shot Node Classification on Text-Attributed Graphs with LLMs.pdf

Text-Attributed Graphs (TAGs) incorporate rich text as attributes into graph structures, effectively modeling both node semantics and structural relationships. Traditional TAG learning methods typically require labels from a target graph, limiting their applicability to unseen graphs. With powerful language understanding and zero-shot inference capabilities, Large Language Models (LLMs) offer promising solutions for learning on unseen TAGs without target labels. However, existing zero-shot TAG learning methods struggle to adequately characterize the label semantics of the target graph. First, they typically rely on manually designed label descriptions, which provide only coarse semantics and fail to capture diverse node characteristics within the same class. Second, these methods often overlook graph topologies, although interactions among nodes provide valuable contextual information for discovering label semantics. To address these issues, we propose a topology-guided method, called TGSA (Topology-Guided Semantic Adaptation), for discovering and adapting label semantics in target TAGs for zero-shot node classification. Specifically, we generate multiple prototypes through clustering within each pseudo-labeled class to capture diverse node characteristics and then refine them with topology-guided adaptation. The refined prototypes are further used to estimate task relevance among nodes and guide task-aware information propagation. Extensive experiments on 11 TAG benchmarks show that our new method consistently outperforms existing baselines.

## 2. A Lightweight Decoder-Guided Coupled Attention U-Net for Curvilinear Structure Segmentation

- Authors: Sidi Mohamed Sid'El Moctar, Hélène Bouvrais
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CV, q-bio.QM
- Relevance: 3.378391807109451
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16246v1
- PDF: https://arxiv.org/pdf/2612.16246v1
- Local PDF: pdf/2026-12-11_02_A Lightweight Decoder-Guided Coupled Attention U-Net for Curvilinear Structure Segmentation.pdf

Curvilinear structures such as vessels, nerves and cytoskeletal filaments are challenging to segment due to their thin, elongated shapes and substantial variations in scale and appearance. This challenge is complicated by image noise and the limited availability of annotated data. Recent convolutional, Transformer-based, diffusion, and foundation-model approaches have improved segmentation performance, but often rely on larger models or computationally demanding inference procedures. Besides, most models are specialized for specific structures (e.g., blood vessels) limiting their generalization. We present DGCA-UNet, a lightweight encoder-decoder generalist network for 2D curvilinear structure segmentation. The model combines compact residual blocks with a decoder-guided coupled attention (DGCA) module on the skip connections. DGCA leverages decoder information to estimate spatial saliency, reuses this saliency to compute channel statistics, and employs an identity-preserving gate that leaves the skip pathway unchanged at initialization. This architecture preserves multi-scale spatial information and filters relevant information, while introducing only a small parameter overhead. We evaluate DGCA-UNet on retinal blood vessel, nerve fiber, coronary artery, and microtubule images, including noisy or low-contrast fluorescence microscopy images with limited data. Across these heterogeneous datasets, DGCA-UNet achieves competitive or leading segmentation performance with only 0.245 million parameters, requiring substantially fewer parameters and less computation than larger models. Our results demonstrate that a compact attention mechanism, which is decoder-guided and couples spatial and channel attention, can effectively improve skip-feature selection across different structures and imaging conditions, providing an efficient alternative for resource-constrained biomedical image segmentation.

## 3. A Systematic Evaluation of Fine-Tuning Strategies for Selected Graph Foundation Models in Molecular Property Prediction

- Authors: Linda Ungerboeck, Arindam Chowdhury, Massimiliano Lupo Pasini, Prasanna Balaprakash
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: physics.chem-ph, cs.LG
- Relevance: 3.3764177164756735
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15846v1
- PDF: https://arxiv.org/pdf/2612.15846v1
- Local PDF: pdf/2026-12-11_03_A Systematic Evaluation of Fine-Tuning Strategies for Selected Graph Foundation Models in Molecular Property Prediction.pdf

We present a systematic analysis of fine-tuning strategies for selected graph foundation models (GFMs) in molecular property prediction. Using HydraGNN GFM2024 as the primary controlled model, we compare four adaptation strategies--full fine-tuning, training from scratch, and two frozen-parameter variants--across diverse molecular domains and data regimes. We further conduct targeted validation experiments using the PaiNN-based HydraGNN GFM2026 and MACE-MP-0, including fresh-head adaptation, pretrained-decoder reuse, full fine-tuning, and LoRA. Our experiments reveal that transfer effectiveness depends strongly on the alignment between pretraining and downstream data distributions, as well as the downstream property, model architecture, adaptation strategy, and available training data. Within GFM2024, full fine-tuning generally provides the strongest performance and data-efficiency gains in well-aligned regimes, including optimized molecular structures and molecular-dynamics configurations, while providing more limited benefits for transition-state structures. However, the cross-model results show that these trends are not universal. GFM2024 performs best on the selected QM9 properties and atomization energy, whereas GFM2026 and MACE-MP-0 perform substantially better on MD17, and MACE-MP-0 performs best on Transition1x. These findings provide task-dependent guidance for selecting pretrained models and fine-tuning strategies for molecular property prediction.

## 4. A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing

- Authors: Christian Efraín Maldonado-Sifuentes, Olga Kolesnikova, Grigori Sidorov, Alexander Gelbukh, Ildar Batyrshin
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.IR
- Relevance: 3.3435357386615805
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16054v1
- PDF: https://arxiv.org/pdf/2612.16054v1
- Local PDF: pdf/2026-12-11_04_A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation_ Integrating Syntactic n-.pdf

Retrieval-Augmented Generation (RAG) with local language models faces a structural trade-off: flat lexical chunking preserves surface wording on single-document lookup but loses n-ary clinical co-occurrence and cross-study synthesis, whereas pairwise knowledge graphs fragment multi-argument mechanisms and conflate opposite polarities. We present a Four-Layer Neurosymbolic Hyperontology Architecture (auto-hyperontology v0.5.0) governed by a formal Orthogonality Invariant partitioning four symbolic representational tiers (not neural network layers): (i) Layer 1, dependency-based syntactic n-grams (sn-grams) serialized via bifurcated bracket-and-comma metalanguage and scored with a Positive Semi-Definite (PSD) Soft Cosine Measure; (ii) Layer 2, canonicalization via 65 Simple Standard Meaning-Text Theory (MTT) Lexical Functions (LFs) with bilingual support-verb promotion, polarity tagging, and symbolic-domain bypass; (iii) Layer 3, attributed n-ary hyperedges with polarity-preserving canonical merging; and (iv) Layer 4, lossless Chinese Remainder Theorem (CRT) congruence keys over coprime moduli (997, 97, 31, 13), prime-jump traversal, normalized scoring R_lambda, and token-budgeted attribute pruning. We evaluate on PubMedQA across two teacher compilers (qwen38flash and medgemma2:26b) and run a five-system ablation across standard PubMedQA, multi-hop synthesis, and adversarial refusal using independent model families (Teacher: medgemma2:26b, Student: intuyt:macro, Blind Judge: qwen3:30b-a3b). On standard PubMedQA, the full four-layer model achieves ~94% Faithfulness, ~96% Correctness, and 100% Decision Accuracy, outperforming BM25 (~82%/82%/83%) and v0.4.0 (~76%/77%/100%) while collapsing 95% bootstrap CIs from +/-25% to +/-3%, reaching 91.7% multi-hop correctness (+10.0 pts over BM25) and Pareto-dominating v0.4.0 and the cosine-only (S=I) ablation at ~96% composite quality.

## 5. Unsupervised Compositional Generalization with Linear Additive Energy Models

- Authors: Julia Kostin, Sébastien Lachapelle, Fanny Yang, Ioannis Mitliagkas, Divyat Mahajan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.2370936878151078
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15750v1
- PDF: https://arxiv.org/pdf/2612.15750v1
- Local PDF: pdf/2026-12-11_05_Unsupervised Compositional Generalization with Linear Additive Energy Models.pdf

Can a model learn to recombine k latent binary attributes when neither their labels nor all $2^k$ of their combinations are observed? Motivated by recent work using additive energy distributions (AEDs) to represent and compose visual concepts, we provide novel theoretical results for when such compositional structure is identifiable from unlabeled data. Specifically, we study AEDs with latent binary attributes and energies linear in the observations. Assuming that the energy difference vectors are linearly independent, we show that, when all combinations of attributes are observed, exact fitting of the unlabeled data marginal p(x) identifies the attributes up to permutation and independent bit flips. Next, we consider a harder task of compositional generalization, in which a mixture of an unknown subset of all groups is observed. We characterize the geometry of such partial supports which enable disentanglement of attributes, and thus Cartesian-product extrapolation. We further show existence of small good supports that satisfy this geometry, as well as bad supports of size $Θ(2^k)$ on which disentanglement still fails. When the partial support is formed from $O(k)$ uniformly drawn groups, we show that both disentanglement and Cartesian-product extrapolation hold with high probability.

## 6. No One-Size-Fits-All: Context-Shaped Neuronal Differentiation for Fully Spike-Driven LLM Conversion

- Authors: Sihang Guo, Chenlin Zhou, Jiaqi Wang, Qingyan Meng, Zhengyu Ma
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.NE, cs.CL, cs.LG
- Relevance: 3.1451621201226354
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16361v1
- PDF: https://arxiv.org/pdf/2612.16361v1
- Local PDF: pdf/2026-12-11_06_No One-Size-Fits-All_ Context-Shaped Neuronal Differentiation for Fully Spike-Driven LLM Conversion.pdf

Converting pretrained large language models (LLMs) into spiking neural networks (SNNs) offers a path toward event-driven inference. Existing fully spike-driven conversion methods, however, typically share an interval partition and temporal code across instances of a nonlinear primitive. We call this a phenotype-context mismatch when instances across layers and module sites differ in afferent distribution and downstream sensitivity to matched local approximation errors. We introduce Context-Shaped Neuronal Differentiation (CSND), an offline conversion framework that specializes spiking phenotypes while preserving fixed population routing. CSND first groups compatible primitive instances by afferent distribution and downstream sensitivity. It then uses a Context-Aware Gated Neuron (CAGN) to allocate a fixed branch budget according to input frequency, local best-affine complexity, and downstream sensitivity. A BitWeave Neuron decodes bounded-order spike co-occurrences without increasing the simulation horizon, while Circuit-Aware Joint Refinement calibrates interacting populations within Softmax and normalization modules. Population assignments, routing rules, interval boundaries, and parameters are fixed before inference. Across four Qwen3.5 model scales and ten zero-shot tasks, CSND at $T=8$ improves mean accuracy by 0.98 percentage points and lowers perplexity on all 12 model-corpus pairs compared with Global-FS at $T=16$, while remaining within 0.12 percentage points of the artificial neural network (ANN) mean. On Qwen3.5-27B, CSND reaches 70.17% mean accuracy, 0.24 percentage points above the ANN.

## 7. UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming

- Authors: Ashutosh Ranjan, Vivek Srivastava, Shirish Karande, Murari Mandal
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.069043465762741
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16657v1
- PDF: https://arxiv.org/pdf/2612.16657v1
- Local PDF: pdf/2026-12-11_07_UnWSP_ Discovering Concept Unlearning Interventions through Weight-Space Programming.pdf

Concept unlearning in text-to-image diffusion models requires identifying where to intervene and how to modify the model while preserving non-target capabilities. Existing approaches encode these decisions in human-designed editing algorithms. We investigate whether large language models (LLMs) can autonomously discover such interventions through weight-space programming. We introduce UnWSP, a gradient-free framework in which an Editor constructs executable weight-editing programs and a Tester provides behavioral feedback from generated images. Across object, artistic-style, and NSFW concept unlearning on Stable Diffusion v1.4, feedback-guided exploration improves the harmonic mean of erasure and retention over a no-feedback variant, from 27.5 to 81.8 for objects and from 20.0 to 79.1 for NSFW concepts. Analysis reveals recurring interventions in token embeddings and cross-attention projections, lexical suppression shortcuts, and a negative association between edit size and retention. These findings suggest that autonomous programming can discover effective interventions, but that empirical feedback, semantic evaluation, and exploration of alternative hypotheses are important for reliable concept unlearning.

## 8. CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis

- Authors: Jingfeng Pan, Manuel Schürch, Guoye Guan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: q-bio.QM, cs.LG
- Relevance: 3.061424234086866
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15808v1
- PDF: https://arxiv.org/pdf/2612.15808v1
- Local PDF: pdf/2026-12-11_08_CellDev-LLM_ A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans.pdf

Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a short window of a cell's history (cell size, age and reporter-based gene expression assigned by cell identity) as text, optionally adds an image of the cell, extracts frozen embeddings from Gemma 3 4B and trains lightweight predictors on them. Using cell-resolved time-lapse data from one wild-type embryo and five cell-level train-test splits, we evaluated prediction of terminal fate, time to division and future measurements. Given the same measurements, CellDev-LLM performed comparably to the best conventional baselines: averaged over the five splits, its seven-class fate accuracy was 73.9% (baseline, 73.0%) and its mean absolute error for time to division was 5.50 time points (baseline, 5.55). Adding a segmented image raised fate accuracy to 79.3%. For both tasks, adding cell size and age to gene expression and lengthening the input window improved performance. Together, these tasks and matched baselines provide a benchmark for cell-level developmental prediction with multimodal large language models, in which text and images enter through a single input interface.

## 9. Inter-domain Inference for Gaussian Process Variational Autoencoders

- Authors: Xinxing Shi, Xiaoyu Jiang, Mauricio Álvarez
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.0453539365337727
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15755v1
- PDF: https://arxiv.org/pdf/2612.15755v1
- Local PDF: pdf/2026-12-11_09_Inter-domain Inference for Gaussian Process Variational Autoencoders.pdf

Gaussian Process Variational Autoencoders (GPVAEs) effectively model sample dependencies via latent GP priors, but their inference remains computationally prohibitive at scale. Existing methods typically rely on inducing points, which are restricted to evaluations in the input domain and provide limited control over inductive bias. We introduce a scalable inference framework for GPVAEs that uses inducing variables defined as general linear functionals of the latent GPs, rather than point evaluations. Our formulation recovers the standard inducing-point GPVAE inference as a special case and yields a simplified reconstruction-minus-KL training objective that makes this connection explicit. More broadly, it provides a principled interface for incorporating operator-dependent representations and computational structures via the choice of inducing features. In particular, we instantiate this framework using Fourier features to capture global spectral correlations and B-spline features to induce efficient banded covariances. Across multiple tasks in representation learning, imputation, and conditional generation, our method offers a competitive accuracy--efficiency trade-off to existing approaches.

## 10. Multimodal Continual Learning With MLLMs From Multi-Scenario Perspectives

- Authors: Kai Jiang, Siqi Huang, Xiangyu Chen, Jiawei Shao, Hongyuan Zhang, Ping Luo, Xuelong Li
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-09
- DOI: https://doi.org/10.1109/tpami.2026.3761391
- Categories: Domain Adaptation and Few-Shot Learning, Multimodal Machine Learning Applications, Advanced Neural Network Applications
- Relevance: 2.940323225216365
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3761391
- PDF: https://arxiv.org/pdf/2511.18507
- Local PDF: pdf/2026-12-11_10_Multimodal Continual Learning With MLLMs From Multi-Scenario Perspectives.pdf

Multimodal large language models (MLLMs) deployed on devices face a visual continual learning problem where visual evidence shifts with scenarios and viewpoints, yet old visual skills must remain reliable without storing previous images. To study this problem beyond language-centric continual learning, we construct Multi-Scenario Visual Question Answering (MSVQA), a benchmark spanning high-altitude remote sensing, underwater scenes, low-altitude drone views, and first-person indoor environments. MSVQA couples ordinary VQA with fine-grained visual grounding, making visual representation drift directly measurable under realistic scenario streams. We further propose Unifier (mUltimodal coNtInual learning with MLLMs From multi-scenarIo pERspectives), whose key insight is an expanded yet unified design: Vision Representation Expansion (VRE) allocates scenario-aware visual branches to prevent overwriting, while Vision Consistency Constraint (VCC) softly aligns their global behavior in a shared visual space so that isolated capacities become reusable knowledge. This two-stage design avoids routing-dependent multi-branch inference and preserves plasticity for unseen scenarios. Across 5-, 10-, and 20-step streams, Unifier consistently outperforms rehearsal-free, rehearsal-based, and question-replay baselines, improving the last-step VQA scores by 1.92-5.55 points and the last-step F1 scores by 3.40-5.50 points over the corresponding runner-up continual-learning baseline for each scenario in the 20-step setting. Additional analyses on scenario alteration, foundation-model transfer, learning order, and inference cost demonstrate the effectiveness and efficiency of coupling scenario-specific expansion with soft unification.

## 11. From Monolithic Optimization to Deterministic Governance: The Main Driver and Trust Guarantee for Stably Exceeding Experts in Agentic GraphRAG

- Authors: Jianfeng Ye
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.922800245334598
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16401v1
- PDF: https://arxiv.org/pdf/2612.16401v1
- Local PDF: pdf/2026-12-11_11_From Monolithic Optimization to Deterministic Governance_ The Main Driver and Trust Guarantee for Stably Exceeding Exper.pdf

The non-determinism of large language models is the fundamental obstacle to deploying them in high-precision domains such as finance, law, medicine, and education, and no sampling parameter can remove it from inside a monolithic model. What these domains need is not a probably correct answer but a deterministic one that is deliverable, auditable, and accountable. On a tax-regulation knowledge graph, this paper builds a light tier with a single agent and a heavy tier that separates generation from verification, and evaluates both with a two-stage framework to quantify "stably exceeding experts". The two tiers reach 95% and 96% accuracy respectively, at SOTA level on difficult tax-domain Q&A. The key is where this accuracy comes from and what remains beyond it. First, deterministic governance is the main driver of quality. Externalizing domain retrieval experience into objective rules in notes.md is an empirical demonstration of hyperparameter tuning in semantic programming, and it stably lifts the pilot conclusion-layer accuracy from 90.9%, with run-to-run non-determinism, to 100%. Second, independent verification is a backstop for determinism and a trust guarantee, not more accuracy. Once the baseline is raised, the heavy tier no longer significantly changes accuracy, yet it delivers independently verified answers, which is the source of confidence and trust. This paper complements the published Multi-engine Joint State Data Analysis (arXiv:2611.00807), which precisely computes structured data, whereas this paper precisely retrieves and applies business knowledge. Sharing the same M+S operating mechanism, it lets a deterministic computation engine verify a probabilistic retrieval engine in reverse: Cypher recomputation checks GraphRAG's retrieval and answers, clearing the twin bottlenecks of computation and retrieval for high-precision AI deployment.

## 12. CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation

- Authors: Jinglun Yu, Yihao Ouyang, Yichen Li, Zixuan Yuan, Zihao Wu, Yuanquan Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9122697666342323
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16596v1
- PDF: https://arxiv.org/pdf/2612.16596v1
- Local PDF: pdf/2026-12-11_12_CS-LoRA_ Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation.pdf

Low-rank adaptation (LoRA) is widely used for parameter-efficient fine-tuning of foundation models. Existing variants primarily improve efficiency through factor freezing, parameter sharing, or rank-level allocation, yet still rely on dense, unstructured input projections and output mappings. We observe two phenomena: input channels with similar update patterns exhibit stable relationships, whereas input-output dependency energy is concentrated in a small subset of output interactions. Motivated by these phenomena, we propose Channel-Structured Interaction LoRA (CS-LoRA), a structured adaptation framework that reorganizes low-rank updates through input aggregation and output selection. Using a calibration set, CS-LoRA extracts task-gradient signatures for input channels and groups channels with similar update patterns into shared rank slots. To mitigate the representational constraint imposed by mutually exclusive assignment, it further introduces overlapping channel assignment, which allows each input channel to connect to multiple rank slots through normalized weights. Row-energy normalization is subsequently applied to balance the activation scales across slots. On the output side, CS-LoRA estimates the importance of individual output-mapping parameters during a dense warm-up phase and selectively removes low-contribution entries. Across 42 experiments spanning GLUE-based language understanding, mathematical and commonsense reasoning, and ViT-based image classification, CS-LoRA reduces the number of trainable parameters by 74.7%-83.3% relative to standard LoRA while consistently outperforming it, achieving average-score improvements of 0.16-0.67 percentage points across the evaluated language, reasoning, mathematical, and vision benchmarks. The code is available at https://github.com/yu13424174161-dotcom/CS-LoRA.

## 13. Context-Aware Intrinsic Reward for LLM Exploration

- Authors: Ruiqi Shi, Sinno Jialin Pan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.8979405491694314
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16560v1
- PDF: https://arxiv.org/pdf/2612.16560v1
- Local PDF: pdf/2026-12-11_13_Context-Aware Intrinsic Reward for LLM Exploration.pdf

Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

## 14. Adaptive Transfer Learning for Generalized Latent Factor Models

- Authors: Yuqi Gu, Zhongyuan Lyu, Kaizheng Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: stat.ME, math.ST, stat.ML
- Relevance: 2.8867556772507026
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16136v1
- PDF: https://arxiv.org/pdf/2612.16136v1
- Local PDF: pdf/2026-12-11_14_Adaptive Transfer Learning for Generalized Latent Factor Models.pdf

Auxiliary measurements on the same units can substantially improve latent factor estimation, but their usefulness depends on the unknown degree of similarity between the underlying latent structures. Complete pooling can introduce substantial bias when the latent factors differ, whereas separate estimation may sacrifice valuable information. We develop an adaptive transfer learning framework for generalized latent factor models, allowing the target and source views to differ in observation dimensions, loading structures, distribution families, and signal strengths. A row-wise fusion penalty on paired latent factors induces a regularization path from target-only estimation to complete pooling. We develop a bootstrap-calibrated Goldenshluger-Lepski procedure to select the pooling strength by balancing transfer bias against variance reduction, including a score bootstrap based on local quadratic approximations for non-Gaussian likelihoods. We establish nonasymptotic oracle inequalities that explicitly account for loading estimation error and characterize the interplay between factor discrepancy and relative signal strengths. Under suitable conditions, the adaptive estimator attains the complete-pooling rate when the latent factors coincide, even when the source dimension far exceeds the target dimension, while preserving the target-only convergence rate under factor discrepancy. Simulation studies and applications to large language model ability estimation and macroeconomic data imputation demonstrate the benefits of adaptive information borrowing.

## 15. Instrumental-Variable Causal Representation Learning with Correlated Disturbances

- Authors: Yang Ni
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: stat.ML, cs.LG, stat.ME
- Relevance: 2.884431836608772
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16087v1
- PDF: https://arxiv.org/pdf/2612.16087v1
- Local PDF: pdf/2026-12-11_15_Instrumental-Variable Causal Representation Learning with Correlated Disturbances.pdf

We study how instrumental variables (IVs) identify a causal graph from linear mixtures of latent variables. Each IV directly affects one unknown latent variable, and every latent variable has at least one IV. Proportional effects across measurements identify IVs that share a target. If every mixture of two or more loading columns has more nonzero entries than each contributing column, sparsity identifies the loadings and acyclicity matches them to their targets. The graph is identifiable even under unmeasured confounding. We establish graph selection consistency under additional conditions. With probability tending to one, our estimator, IV-CRL, ranks every true edge above every absent edge and recovers the exact directed graph by thresholding. In simulations calibrated to gene expression data, this ordering often survived modest departures from exact sparsity. In Gaussian chain simulations, IV-CRL recovered the correct skeleton more often than FOFC/MIMBuild and RLCD, which used measurements alone. In a separate benchmark, IV-CRL recovered the directed graph more often than TMLearn when the latent disturbances were correlated.

## 16. CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping

- Authors: Jiaojiao Han, Zhenjie Wan, Xiujin Liu, Jinman Zhao, Minghao Guo, Mengru Wang, Julian McAuley, Xin Xu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.LG
- Relevance: 2.8736289583509023
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17119v1
- PDF: https://arxiv.org/pdf/2612.17119v1
- Local PDF: pdf/2026-12-11_16_CAFE_ Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping.pdf

Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based tests. However, refinement can continue even when additional tests yield only marginal improvements, resulting in substantial token consumption. To address this inefficiency, we propose CAFE (Cost-efficient Agentic Feature Explanation), which introduces a stagnation-aware handoff rule to terminate unproductive refinement and uses TokenChange as complementary output-side evidence for terminal verification. CAFE, this automated SAE feature explanation framework, is evaluated on SAEs from different model families with multiple runs. The extensive experiments show that CAFE can substantially reduce token consumption for iterative explanation workflows while maintaining competitive explanation quality, compared to the existing iterative agentic baselines. Further ablations show that stagnation-aware handoff reduces token consumption relative to longer fixed iteration budgets, while additional TokenChange evidence mostly benefits explanation quality. Overall, CAFE achieves a favorable trade-off between explanation quality and token consumption.

## 17. Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding

- Authors: Jingfeng Gou, Zhengyuan Cao, Chengrui Lu, Jisheng Dang, Bimei Wang, Hong Peng, Jingwen Zhao, Bin Hu, Qi Tian, Tat-Seng Chua
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.866055605104573
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16148v1
- PDF: https://arxiv.org/pdf/2612.16148v1
- Local PDF: pdf/2026-12-11_17_Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding.pdf

Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related historical visual cues. The limitation is aggravated under difficult conditions such as appearance shifts, occlusion, rapid motion and distracting objects. To mitigate this issue, we present an adaptive memory-augmented multimodal large model for video segmentation and understanding. We store previous observations in an object-centric memory bank and adopt a task-conditioned sparse retrieval scheme, which selectively fetches the most pertinent object-level historical features guided by current instructions and segmentation goals, eliminating costly dense attention over full history. Further, an adaptive gated fusion module dynamically adjusts the weight of retrieved historical information to filter out irrelevant content and prevent noise buildup. For better performance without hurting base-model robustness, we generalize query-driven temporal evidence usage for diverse tasks: object-centric memory retrieval for segmentation and adaptive visual resource allocation for video understanding. This plug-and-play memory component can be seamlessly embedded into general multimodal video systems. Comprehensive evaluations yield steady improvements over competitive baselines on various video segmentation and understanding benchmarks, with prominent boosts for hard cases suffering from occlusion, appearance variation and severe distractors. Our code is available at https://github.com/18180000/AMaSa2VA.

## 18. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search

- Authors: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel, Lunbo Xu, Xiaohui Tao, Zhe Gan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.IR
- Relevance: 2.857484330675671
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17347v1
- PDF: https://arxiv.org/pdf/2612.17347v1
- Local PDF: pdf/2026-12-11_18_MI-MMSearch_ Multi-Image Vision Centric Benchmark for Multimodal Agentic Search.pdf

Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.

## 19. The Knowledge-Context Protocol for Chemistry

- Authors: Matthew Hart, Théo A. Neukomm, Philippe Schwaller
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.855926697951587
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16751v1
- PDF: https://arxiv.org/pdf/2612.16751v1
- Local PDF: pdf/2026-12-11_19_The Knowledge-Context Protocol for Chemistry.pdf

Large language models are increasingly applied to diverse scientific tasks, but their performance degrades on knowledge outside their training data, and they rarely provide verifiable proof for their assertions. While retrieval-augmented generation supplies missing knowledge, it often returns disconnected text and offers little guarantee that a retrieved fact was actually used. We present the Knowledge- Context Protocol (KCP), a Model Context Protocol-based format that packages an ontology as a callable cartridge paired with search, query, and reasoning tools. This framework allows for assertions to be tracked and verified at inference time. We further pair KCP with automated natural language benchmark construction from the information in the ontologies. We evaluate nine open-weight and frontier models on 440 chemistry questions on acid base conjugation and reaction clas- sification. When evaluated on QA accuracy, access to the KCP cartridge shows clear improvement over the tested baselines. Tool use analysis shows that correct answers are predominantly those reaching the required ontological entities. While the KCP is only applied to chemistry in this case, we position it as a route to grounded, locally-deployable domain expertise for large language models.

## 20. PerturbScope: A Teacher-Audited Multi-Agent System for Single-Cell Perturbation Prediction

- Authors: Haojie Yang, Ran Su
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-09-10
- DOI: Unavailable
- Categories: q-bio.BM, cs.AI
- Relevance: 2.8404985590099185
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15571v1
- PDF: https://arxiv.org/pdf/2612.15571v1
- Local PDF: pdf/2026-12-11_20_PerturbScope_ A Teacher-Audited Multi-Agent System for Single-Cell Perturbation Prediction.pdf

Single-cell perturbation screens measure how compounds reshape transcription, yet profiling every drug across doses and contexts is impractical. Models must therefore predict responses to compounds absent from training, for which molecular fingerprints do not encode pharmacological meaning. PerturbScope is a teacher-audited multi-agent system that separates drug-knowledge construction from numerical prediction. Chemist, Pharmacologist, and Cartographer agents built on Qwen3.5-9B compile each compound into a structured Drug Knowledge Capsule, and a GPT-5.5 teacher audits every capsule against a fixed schema, returning field-level revisions. No language model receives treated expression, response labels, fold predictions, or evaluation metrics. A prior-plus-residual predictor combines the audited capsule with molecular fingerprints, matched-control expression, dose, and duration to estimate a 3,000-gene perturbation delta. On three held-out benchmarks, PerturbScope reaches delta Pearson correlations of 0.3544, 0.3972 and 0.8444 over differentially expressed genes, exceeding the strongest evaluated baselines. Response direction, pathway signs, and dose ordering are recovered more reliably than amplitude, and an external drug-sensitivity comparison marks the calibration boundary. Every pharmacological claim remains inspectable before it shapes a prediction.

## 21. DataGEMS - Next Generation Intelligent Dataset Search

- Authors: Sihem Amer Yahia, Beatriz Flamia Azevedo, Beatrice Amico, Bianca Benelli, Antonis Bezes, Sarab Boussouar, Zoé Chevallier, Carlo Combi, Jonathan Fürst, Thora Hagen, Paweł Kamocki, George Katsogiannis-Meimarakis, Vassiliki Kotroni, Georgia Koutrika, Eleni Petra, Gabriel A. Leite, Matteo Lissandrini, Silviu Maniu, Niccolò Marastoni, Krzysztof Natalicz, Farhad Nooralahzadeh, Themis Palpanas, Giorgos Papanikos, Lucas Peirone, Ana I. Pereira, Elisa Quintarelli, Yanlin Qi, Fabio Scherrer, Friedemann Schwenkreis, Sophia Sideri, Tania Silva, Mike Xydas, Kurt Stockinger
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.DB, cs.AI
- Relevance: 2.8338597710272566
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16945v1
- PDF: https://arxiv.org/pdf/2612.16945v1
- Local PDF: pdf/2026-12-11_21_DataGEMS - Next Generation Intelligent Dataset Search.pdf

Data is an asset that spurs innovation, drives decision making, improves operations and impacts science, environment, health, energy, education, industry, and society in general. Nevertheless, the expanding sea of data remains mostly unexplored and underutilized. The EU-funded DataGEMS project aims to change that by offering a next-generation dataset discovery and management ecosystem that will provide algorithms to make datasets discoverable, combinable and explorable. We introduce the main architecture of DataGEMS with the goal to develop state-of-the-art data management, natural language processing and machine learning technology to discover and analyze datasets of different data modalities such as tabular data, text documents, knowledge graphs, and images. We explain how we implemented the DataGEMS platform to handle challenging use cases from mathematics, language processing, and meteorology.

## 22. A Replicate-and-Quantize Strategy for Plug-and-Play Load Balancing of Sparse Mixture-of-Experts LLMs

- Authors: Zijie Liu, Jie Peng, Jinhao Duan, Zirui Liu, Kaixiong Zhou, Mingfu Liang, Luke Simon, Xi Liu, Zhaozhuo Xu, Tianlong Chen
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-09
- DOI: https://doi.org/10.1109/tpami.2026.3761303
- Categories: Advanced Neural Network Applications, Topic Modeling, Parallel Computing and Optimization Techniques
- Relevance: 2.8156194050448424
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3761303
- PDF: https://arxiv.org/pdf/2602.19938
- Local PDF: pdf/2026-12-11_22_A Replicate-and-Quantize Strategy for Plug-and-Play Load Balancing of Sparse Mixture-of-Experts LLMs.pdf

Sparse Mixture-of-Experts (SMoE) architectures scale large language models efficiently, but often suffer from severe expert load imbalance: a small subset of experts receives most routed tokens while many others remain underutilized. Prior work mainly addresses this issue during training through routing regularization or auxiliary losses, leaving deployment-time inference behavior relatively underexplored. We systematically analyze expert routing during inference and find that (i) load imbalance persists and worsens with larger batch sizes, (ii) expert selection frequency does not reliably reflect expert importance, and (iii) expert workload and importance can be estimated from a small calibration set. Motivated by these observations, we propose Replicate-and-Quantize (R&Q), a training-free deployment-time reconfiguration strategy that replicates heavy-hitter experts and more aggressively quantizes less-important experts to stay within the original memory budget. We further introduce a per-layer Load-Imbalance Score (LIS) to quantify routing skew. Across representative SMoE architectures and benchmarks, R&Q reduces load imbalance by up to 1.4× while maintaining accuracy within ±0.6% providing a practical approach to more efficient and predictable SMoE inference.

## 23. RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems

- Authors: Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen, Qiange Wang, Yanfeng Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.792983918464647
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17124v1
- PDF: https://arxiv.org/pdf/2612.17124v1
- Local PDF: pdf/2026-12-11_23_RoMem_ Role-Owned Memory with Collaboration Traces for Multi-Agent Systems.pdf

LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, feedback, and dependencies. We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views and scoped insights for role-aware memory augmentation. Experiments on MARBLE/MultiAgentBench and G-Memory show that RoMem achieves the highest overall average score of 67.94, outperforming the strongest baseline by 5.69 points. Across nine framework-task settings under AutoGen, DyLAN, and MacNet, RoMem obtains the best result in eight cases while maintaining favorable runtime-token trade-offs. These results suggest that MAS memory should preserve record ownership, collaboration structure, and evidence-grounded reusable experience.

## 24. OmniPathBench: A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks

- Authors: Xinheng Lyu, Wenting Chen, Junjie Zhou, Meidan Ding, Le Lu, Sen Yang, Xiangjian He, Linlin Shen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.765793672712895
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16976v1
- PDF: https://arxiv.org/pdf/2612.16976v1
- Local PDF: pdf/2026-12-11_24_OmniPathBench_ A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks.pdf

Despite rapid progress in multimodal large language models (MLLMs), their capabilities across the diverse visual examinations and clinical tasks encountered in pathology remain insufficiently characterized. Existing pathology benchmarks often emphasize H&E or report pooled results that obscure modality- and task-specific capabilities. We introduce OmniPathBench, a comprehensive multimodal pathology benchmark comprising 5,662 images and 8,386 open- and closed-ended image-grounded questions. It covers 11 pathology modalities organized into four visual-evidence groups and 15 tasks spanning Perception, Diagnosis, and Clinical Decision Support. To enable scalable construction with continuous quality control, we develop PathVQALoop, a feedback-driven agentic framework that automatically incorporates audit feedback to iteratively improve QA construction. Evaluation of 11 MLLMs and three medical agents shows that Gemini-3.1-Pro achieves the highest overall score of 58.20%. Model rankings vary substantially across modalities and tasks, while all evaluated systems perform better on Perception than on Diagnosis. These findings demonstrate that H&E-centered evaluation and pooled scores alone cannot adequately characterize the pathology capabilities of MLLMs.

## 25. Stand Alone, Improve Together: Distributed Error-Aware Collaborative Inference for Edge Large Language Models

- Authors: Feiye Ye, Ningning Ding
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7613801558350133
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16026v1
- PDF: https://arxiv.org/pdf/2612.16026v1
- Local PDF: pdf/2026-12-11_25_Stand Alone, Improve Together_ Distributed Error-Aware Collaborative Inference for Edge Large Language Models.pdf

Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets. However, aggressive quantization degrades accuracy, and recovering this loss often places extra compensation computation back on the same constrained device. Collaborative inference with external devices offers a promising auxiliary path, but existing methods typically split the critical forward path or keep quantization-error recovery on the constrained device. To address such blocking and overhead limitations, we propose Distributed Error-Aware Collaborative Inference (DEAC), a collaborative inference framework that derives asynchronous auxiliary compensation from quantization errors to recover accuracy. The main device runs the quantized model without waiting, while auxiliary devices compute correction signals for later-layer injection. Concretely, DEAC builds first-order MLP corrections from quantization errors, selects layers with large error impact under auxiliary resource budgets, and learns cross-layer mappings that adapt asynchronous corrections to later injection points. Experiments on low-bit quantized language models show that DEAC reduces perplexity by 33.9% on WikiText-2 and 34.6% on C4, and improves average zero-shot accuracy by 6.49% over raw quantized models.

## 26. Towards Membership Inference on the Pretraining Data of Diffusion Language Models

- Authors: Yuanhong Huang, Huili Wang, Yufeng Ma, Yi Luo, Tao Qi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.7604401903748905
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16080v1
- PDF: https://arxiv.org/pdf/2612.16080v1
- Local PDF: pdf/2026-12-11_26_Towards Membership Inference on the Pretraining Data of Diffusion Language Models.pdf

Diffusion language models (DLMs) generate text through iterative masked-token denoising and have emerged as a promising alternative to autoregressive language models (ARLMs). Like ARLMs, DLMs may memorize sensitive or copyrighted training data, creating an urgent need for practical auditing methods. However, to the best of our knowledge, no prior work has investigated pretraining membership inference for DLMs. To address this gap, we present DL-MIA, the first systematic framework for pretraining membership inference in DLMs. Our key insight is that DLM pretraining jointly shapes token preferences across sequence positions and denoising steps, yielding discriminative spatiotemporal membership signals. DL-MIA first selects salient tokens that capture distinctive, memorization-relevant content and then models the temporal evolution of their preferences relative to syntactically compatible alternatives. Moreover, we instantiate DL-MIA under both gray- and black-box settings by extracting observable positional and temporal signals for practical membership inference. Experiments across three DLMs and two datasets show that DL-MIA consistently achieves the highest AUC and reveals memorization behaviors unique to DLMs. Code, data and appendix are available at https://github.com/wanghl21/DL-MIA

## 27. Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks

- Authors: Zeshen Li, Fangming Zhao, Zihan Chen, Yanli Yuan, Chao Xu, Jihong Park, Tony Q. S. Quek, Howard H. Yang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7485482369200382
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.16402v1
- PDF: https://arxiv.org/pdf/2612.16402v1
- Local PDF: pdf/2026-12-11_27_Joint KV Cache Scheduling and Resource Allocation for Collaborative LLM Inference in Wireless Edge Networks.pdf

Key-value (KV) cache sharing enables on-device large language models (LLMs) to improve inference accuracy by reusing latent representations from a more capable LLM at a base station. However, serving diverse request from multiple clients incurs heterogeneous communication and computation costs with different accuracy gains, while purely efficiency-oriented scheduling may repeatedly overlook disadvantaged clients. This paper investigates multi-client KV-cache-based collaborative inference over wireless edge networks. We formulate a QoS-aware optimization problem that jointly determines collaboration decisions, transmission powers, bandwidths, and computing rates, balancing accuracy improvement, service-age coverage, latency, and energy consumption. We then develop a QoS-aware greedy alternating optimization (QGAO) algorithm that greedily admits clients according to their estimated net utilities and alternately optimizes the continuous resources. Experimental results show that QGAO enables efficient and QoS-aware KV-cache-based collaborative inference, consistently outperforming low-complexity baselines and matching exhaustive enumeration with substantially lower computational cost.

## 28. Ranking candidate tumor phylogenies using single-cell DNA sequencing with Arborist

- Authors: Leah L. Weber, Chi Yin Ching, Christopher P. Ly, Yidan Pan, Yixiao Cheng, Chunxu Gao, Peter Van Loo
- Source: openalex
- Venue type: journal
- Journal: Genome Research
- Publication status: published
- Publication date: 2026-12-10
- DOI: https://doi.org/10.1101/gr.282378.126
- Categories: Cancer Genomics and Diagnostics, Single-cell and spatial transcriptomics, Genomics and Phylogenetic Studies
- Relevance: 2.7464438967538163
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1101/gr.282378.126
- PDF: Unavailable
- Local PDF: Not downloaded

Cancer arises from an evolutionary process that can be reconstructed from DNA sequencing and modeled by tumor phylogenies. High coverage bulk DNA sequencing (bulk DNA-seq) is widely available, but tumor phylogeny inference requires deconvolution, often resulting in nonuniqueness in the solution space. Single-cell DNA sequencing (scDNA-seq) holds potential to yield higher resolution tumor phylogenies, but the sparsity of emerging low-pass sequencing technologies poses challenges for the study of single-nucleotide variants. Increasing availability of data sequenced with both modalities provides an opportunity to capitalize on the advantages of these technologies. While inference methods exist for bulk DNA-seq and for low-pass scDNA-seq, no joint inference methods currently exist. As a first step, we propose a method named Arborist that prioritizes tumor phylogenies inferred via bulk DNA-seq using low-pass scDNA-seq data. Arborist takes as input a candidate set of trees with corresponding SNV clustering, along with variant and total read count data from scDNA-seq and uses variational inference to approximate a lower bound on the marginal likelihood of each tree in the candidate set. On simulated data matching the characteristics of current scDNA-seq data, Arborist outperforms both bulk and low-pass single-cell reconstruction methods. On a biological dataset, Arborist conclusively resolves the evolutionary relationship between different SNV clusters in a malignant peripheral nerve sheath tumor, which is supported by orthogonal validation via a proxy for copy number. Arborist provides a principled framework for integrating bulk DNA-seq and low-pass scDNA-seq data, improving confidence in tumor phylogeny reconstruction.

## 29. Bridging Imaging and Spectroscopy: A Probabilistic Multi-Modal Framework for Galaxy Property Inference

- Authors: Kirill A. Grishin, Cecile Roucelle, Eric Aubourg, Alexandre Boucaud, Cyrille Rosset, Michel Aguena, Biswajit Biswas, the LSST Dark Energy Science Collaboration
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-09
- DOI: Unavailable
- Categories: astro-ph.IM, astro-ph.GA, cs.LG
- Relevance: 2.743537704755543
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.15637v1
- PDF: https://arxiv.org/pdf/2612.15637v1
- Local PDF: pdf/2026-12-11_29_Bridging Imaging and Spectroscopy_ A Probabilistic Multi-Modal Framework for Galaxy Property Inference.pdf

Recent advances in wide-area astronomical imaging surveys, such as DES, HSC-SSP, KiDS, and the current LSST, have enabled systematic cosmological studies based on large samples of galaxies and their observed properties. At the same time, ongoing and planned spectroscopic surveys, including DESI, 4MOST, and MOONS, are providing extensive redshift measurements. These datasets, when used alone, already allow detailed studies of the large-scale matter distribution in the Universe and improve constraints on cosmological parameters. Combining photometric and spectroscopic information has the potential to significantly strengthen cosmological analyses, but remains methodologically challenging due to the heterogeneous nature and differing statistical properties of the data. In this work, we present a multi-modal framework for the joint analysis of spectroscopic and photometric datasets. Our approach maps both data types into a shared latent space that can be used to infer galaxy properties. Specifically, we use variational autoencoders to construct a latent space based on spectral templates corresponding to different star-formation histories, and design encoders and decoders to transform photometric observations into this space and extract constraints on stellar population parameters. After the training on mock data only, we validated our method using photometric data from the HSC-SSP survey combined with spectroscopic redshift measurements from the DESI survey. Our results demonstrate that a latent space informed by spectroscopy enables precise analysis of photometric data, even with smaller neural networks, highlighting the crucial role of the spectroscopic modality in the construction of the latent space.

## 30. Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models

- Authors: Jawad Chemaou, Le-Tuyet-Nhi Pham, Giovanni Conforti, Eric Moulines, Yazid Janati, Alain Durmus
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-10
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7430911371166817
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.17203v1
- PDF: https://arxiv.org/pdf/2612.17203v1
- Local PDF: pdf/2026-12-11_30_Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models.pdf

Discrete diffusion models have demonstrated considerable success across generative tasks ranging from natural language to biological sequences. However, fine-tuning these models on fine-grained black-box rewards, such as binding affinity or molecular property scores, remains challenging. We propose a novel algorithm for discrete diffusion models that requires only black-box reward evaluations and iteratively alternates between learning a soft-value function from samples of the current model and updating the generative model using the resulting value estimates. This iterative procedure progressively steers the model toward higher-reward distributions without requiring reward gradients or a pre-collected reward-labeled dataset. We validate our method on DNA sequence design, protein inverse folding, and sentiment-controlled text generation, where it achieves competitive results using only black-box reward evaluations. Using a simple two-dimensional example, we further illustrate the benefit of successive rounds of value estimation and model optimization over a single optimization round.
