# Paper Daily Reading - 2026-12-22

## 1. Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts

- Authors: Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli, Alexandre Lanau, Philippe Martin, Christopher R. Myers, Itai Cohen, Joshua J. Waterfall, James P. Sethna
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG, math.DG, q-bio.GN
- Relevance: 3.266322219882966
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31348v1
- PDF: https://arxiv.org/pdf/2612.31348v1
- Local PDF: pdf/2026-12-22_01_Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Divers.pdf

Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes. To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces. However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions. We address these limitations through a process we term Structural Curvature Decomposition (SCD). SCD produces a mathematically complete decomposition of all distortions in dimensionality reduction, and selectively regularizes them to model and extrapolate the structure of not only the data, but also of the underlying physical processes that generate the data for accurate OOD prediction. To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods in predicting gene expression profiles in unseen conditions and time points, and more importantly it provides consistent latent embeddings that preserving both local and global structure, and recovers known single-gene and gene program drivers. Broadly, we anticipate that applying SCD to data-driven models will enable more robust, predictive, and generalizable models in any high-dimensional system with emergent low-dimensional behavior.

## 2. Assessing Predictive Reliability and Biological Consistency of Gene Imputation Methods in Spatial Transcriptomics

- Authors: Amit Kumar, Maninder Kaur, Sudeepta Mishra, Raghvendra Mall, Sukrit Gupta
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: q-bio.GN
- Relevance: 3.213258547562602
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30660v1
- PDF: https://arxiv.org/pdf/2612.30660v1
- Local PDF: pdf/2026-12-22_02_Assessing Predictive Reliability and Biological Consistency of Gene Imputation Methods in Spatial Transcriptomics.pdf

Spatial transcriptomics (ST) maintains tissue architecture while also allowing spatially resolved gene expression profiling. Although sequencing-based ST platforms like Visium allow transcriptome-wide profiling, targeted imaging-based platforms, for example Xenium, usually measure a predefined panel consisting of a few hundred to a few thousand genes. Numerous computational methods have been proposed to predict unmeasured genes using single-cell RNA sequencing (scRNA-seq) reference data. However, their ability to recover biologically meaningful expression remains insufficiently characterized. We benchmark eight methods (gimVI, SpaGE, Tangram, stDiff, SpaIM, SpaGene, VISTA, and CASPER) on five paired ST-scRNA-seq datasets spanning mouse brain, human lung, colitis, and breast cancer, using five-fold gene-wise cross-validation. In addition to Pearson correlation coefficient (PCC), Spearman rank correlation coefficient (SRCC), and Mean Absolute Percentage Error (MAPE), we evaluate cell clustering, highly variable gene recovery, and pathway-level gene-wise SRCC.
  No single method performs best across all datasets or evaluation metrics. SpaGE, Tangram, SpaIM and CASPER achieve the highest correlations, although absolute accuracy is modest, with the best PCC ranging from 0.173 (STARmap, Tangram) to 0.403 (breast cancer, SpaGE). SpaIM and CASPER achieve the highest PCC on seqFISH and UC1_NI, respectively. VISTA best preserves cellular organization on the colitis (UC1_NI) and breast cancer datasets (Adjusted Rand Index 0.703 and 0.672, respectively), yet its pathway-level SRCC on STARmap remains below 0.09, whereas Tangram achieves 0.156-0.195. Our findings indicate that strong aggregate reconstruction does not ensure preservation of cellular structure or pathway-level signal. Therefore, method selection should be guided by the downstream biological question.

## 3. Image2MUA: Generative Modeling of Trial-Level Macaque MUA with Area Structured Visual Expert Routing

- Authors: Yifei Jiang, Mingliang Xu, Shaocheng Ma, Guoxin Zhang, Fei He
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 3.127171852766131
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30364v1
- PDF: https://arxiv.org/pdf/2612.30364v1
- Local PDF: pdf/2026-12-22_03_Image2MUA_ Generative Modeling of Trial-Level Macaque MUA with Area Structured Visual Expert Routing.pdf

We introduce Image2MUA, a conditional rectified flow model that generates joint multi-unit activity (MUA) in macaque primary visual cortex (V1), visual area V4, and inferior temporal (IT) cortex from one response per training image. Population self-attention models coordinated trial variability, while factorized visual expert routing combines channel preferences with image-dependent adjustments to mix visual representations for each channel. Across two macaques, generated responses capture marginal trial distributions, normalized cross-channel cofluctuation patterns, and both average and image-dependent covariance; their averages outperform the evaluated deterministic encoding baselines. Compared with deterministic regression, Gaussian outputs, and diffusion on the same visual and routing backbone, Image2MUA improves mean prediction, marginal distribution fidelity, and average covariance. Channel and image routing achieves the closest match to stimulus-specific covariance among the routing settings. Strikingly, Image2MUA discovers distinct and highly reproducible visual feature preferences across V1, V4, and IT, and this organization persists after explicit cortical area embeddings are removed. Together, these results establish Image2MUA as a unified generative model of mean neural responses and structured trial-to-trial variability, while revealing systematic organization in how visual representations align with cortical areas.

## 4. One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates

- Authors: Mengqi He, Xin Shen, Xinyu Tian, Shu Zou, Jinhong Ni, Linwei Zhang, Zhaoyuan Yang, Xuesong Li, Jing Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.CV, cs.CR, cs.LG
- Relevance: 3.110775685014355
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30987v1
- PDF: https://arxiv.org/pdf/2612.30987v1
- Local PDF: pdf/2026-12-22_04_One Calibration, Many Requests_ Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates.pdf

Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests. We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under leave-one-model-out registration. A coordinate-conditioned generator then maps a fixed benign seed and a low-dimensional coordinate to a request-independent image and text carrier. For a new target, the pretrained generator is frozen and only a sparse coordinate offset is selected through an evaluator-mediated three-way decision-label interface. The selected carrier is then reused without per-request updates. Across the five coordinate-pool models, UniCal attains 89.6% mean strict success under one-time decision-label adaptation. Without any target-side calibration, the same surrogate-prepared carrier transfers to the two external unseen architectures with 80.1% strict success on Molmo and 77.9% on Phi-Vision. On closed targets, independently calibrating each dated API evaluation yields 81.7% mean strict success, retains 93.5% benign utility, and amortizes the 192-query calibration after eight reused requests against label-only Random Search.

## 5. A Diagnostic Radius for Knowledge-Induced Causal Effect Estimation

- Authors: Seong Woo Ahn, José Lucas De Melo Costa, Alessandro Leite, Raphaël Minato, Fabrice Popineau, Arpad Rimmel, Bich-Liên Doan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.100314664328444
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29594v1
- PDF: https://arxiv.org/pdf/2612.29594v1
- Local PDF: pdf/2026-12-22_05_A Diagnostic Radius for Knowledge-Induced Causal Effect Estimation.pdf

Observational causal discovery usually identifies an equivalence class of causal graphs rather than a unique graph. In applied settings, background or expert knowledge can further constrain uncertain edge orientations, after which sound orientation rules propagate their logical consequences. We give a query-specific certificate: the fewest closure orientations that must be contradicted before a fixed adjustment set can fail, conditional on a correct equivalence class, computed exactly by retractions without enumerating the space of knowledge states. On synthetic graphs whose generator spreads instances across radius levels by targeting the treatment's separation from the adjustment set, this breakdown radius tracks survival to corrupted knowledge at a rank correlation of 0.75 to 0.81 under three- and four-tier corruption, against at most 0.14 for structural Hamming distance to the true graph. When the query is instead drawn without targeting separation, the radius ranks survival at 0.29 and the structural proxy separation at 0.34, both well above SHD, with the radius still leading SHD by about 0.3. On published networks, with knowledge scenarios constructed by large language model elicitation, it ranks survival within fixed knowledge states, where knowledge counts are constant. We release code and benchmarks so that a breakdown radius can be reported alongside any causal estimate that relies on an adjustment set.

## 6. LARVAE: Lightweight Aligned Residual Variational Autoencoders

- Authors: Levon Papikyan, Elliot Lichtman, Awni Altabaa, John Lafferty
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.CL, stat.ML
- Relevance: 3.067483624633743
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31244v1
- PDF: https://arxiv.org/pdf/2612.31244v1
- Local PDF: pdf/2026-12-22_06_LARVAE_ Lightweight Aligned Residual Variational Autoencoders.pdf

The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder and a prefix-conditioned decoder. To disentangle specific attributes, we align the latents to external reference distributions. However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $Δh = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model. As a case study, we show how the proposed LARVAE architecture separates topical information from language information when trained on English documents, enabling zero-shot cross-lingual topic transfer when presented with four unseen languages. The aligned latent also drives the English-only decoder to write on-topic text in four languages it was never trained on, prompted only by a short cue in the target language.

## 7. Learning the Optimized Transformer Structure from Generalized Residual Constrained Training

- Authors: Jun Wu, Jie Wang, Gene Wen, Yuxing Han
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.0011747210278323
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30579v1
- PDF: https://arxiv.org/pdf/2612.30579v1
- Local PDF: pdf/2026-12-22_07_Learning the Optimized Transformer Structure from Generalized Residual Constrained Training.pdf

Large language models (LLMs) are conventionally trained with a fixed, dense architecture, forcing the entire model to be optimized throughout training despite substantial structural redundancy. Post-training pruning streamlines the model structure for deployment efficiency, but it does not mitigate the training-time costs. In this paper, we propose Generalized Residual Constrained Training (GRCT), a rate-distortion training paradigm built on residual modeling that jointly optimizes task performance and model structure. By optimizing the residual constraints, GRCT directly learns an adaptive model structure during training, reducing training costs as the structure contracts and ultimately yielding a deployable compact model without an extra pruning and recovery stage. In extensive experiments, GRCT outperforms all pruning baselines at the same or higher pruning rates. Compared with the dense model, GRCT even achieves 93.8% of layer pruning while improving accuracy by 1.50 percentage points. Moreover, GRCT speeds up training and inference by up to $1.53\times$ and $4.06\times$, with memory savings of 41.1% and 66.0% on a representative task, substantially improving time and memory efficiency of both training and inference. GRCT shifts the focus of compression research from the final model to the entire training trajectory, providing a unified path toward structure learning for modern LLMs.

## 8. ActivationSMC: Sequential Monte Carlo for Optimizing Activation Steering

- Authors: Yuhao Huang, Drake Brown, Xin Tong, Bao Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-17
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.967928363689926
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29686v1
- PDF: https://arxiv.org/pdf/2612.29686v1
- Local PDF: pdf/2026-12-22_08_ActivationSMC_ Sequential Monte Carlo for Optimizing Activation Steering.pdf

Activation steering controls pretrained language models and beyond at inference by modifying internal activations, but its effectiveness hinges on jointly deciding where and how strongly to intervene. This creates a hard optimization over a mixed discrete-continuous space with coupled layer choices and often non-differentiable rewards, poorly handled by fixed grids or greedy decoupled search. We introduce ActivationSMC, a derivative-free black-box framework based on Sequential Monte Carlo that maintains a population of full steering configurations. It guides the population toward high-reward regions via reweighting, resampling, and stochastic mutation that preserves diverse configurations, with a multi-fidelity schedule that uses small subsets for cheap early exploration and larger subsets for precise refinement. Without updating model weights, ActivationSMC configures off-the-shelf activation steering operators such as COLD-Steer, AUSteer, CAA, and Spherical Steering. Across TruthfulQA, R-Bench, AMBER, as well as text-to-image generation using Stable Diffusion, ActivationSMC consistently outperforms native tuning. It improves collapsed baselines by up to 28.9%, raises compositional text-to-image alignment by 20-30% across four steering operators, and substantially widens its lead as joint multi-layer optimization exposes the breakdown of decoupled heuristics.

## 9. From Generalization to Memorization: Training Regimes of Diffusion Models for Scientific Datasets

- Authors: Mehdi Noor, Tony Bonnaire, Aurélien Decelle, Nabila Aghanim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9512243450952766
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30415v1
- PDF: https://arxiv.org/pdf/2612.30415v1
- Local PDF: pdf/2026-12-22_09_From Generalization to Memorization_ Training Regimes of Diffusion Models for Scientific Datasets.pdf

Diffusion models achieve state-of-the-art performance on generative tasks across a wide range of disciplines. In scientific domains, however, limited training data causes models to overfit and memorize quickly, hindering them from achieving the high statistical fidelity needed for scientific analysis. We follow the training dynamics of diffusion models through four successive training regimes: distribution learning, generalization, overfitting, and memorization. Training U-Net diffusion models on four datasets, ranging from natural images to physical fields from cosmological and turbulence simulations, we find that larger models overfit and memorize earlier, whereas larger datasets delay the onset of both and improve the quality of the generated distribution. These regimes also tend to set in later for data of higher intrinsic dimension, and we find that augmenting a small dataset with basic symmetries delays their onset about as much as training on an equally large set of independent samples. In the overfitting regime, basic statistics (the probability density function and the power spectrum) of the generated distribution deviate from the target before any sample is characterized as memorized by standard metrics. We propose a simple analytical model of overfitting, based on the partial pull of a generated sample toward a training sample, that reproduces the power deficit observed in trained models. Once a large fraction of samples is memorized, the summary statistics return toward those of the training set, so that statistical fidelity alone does not indicate generalization. Losses, memorization metrics, and summary statistics must therefore be monitored together to decide when to stop training.

## 10. Do 3D Molecular Samplers Need a Neural Network Output at Every Step?

- Authors: Xudong Xu, Jiawen Zou, Jiaqi Wang, Anqi Yu, Zhongyao Wang, Dayi Song, Ri Cheng, Chenxi Ma, Weimin Tan, Bo Yan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9339376100456924
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30296v1
- PDF: https://arxiv.org/pdf/2612.30296v1
- Local PDF: pdf/2026-12-22_10_Do 3D Molecular Samplers Need a Neural Network Output at Every Step.pdf

Sampling from pretrained 3D molecular diffusion and flow-matching models typically requires a fresh neural network output at every sampling step. However, this couples relatively inexpensive state updates with costly fresh-output computations, forcing both to occur at the same frequency. Inspired by multirate integration, we investigate whether fresh-output computation and state updates can instead be scheduled at different rates. We present Fresh-or-Hold (FoH), a training-free inference method that decouples these two operations. Using trajectories generated by the unmodified sampler, FoH selects a fixed subset of sampling steps at which to compute fresh model outputs. During sampling, FoH computes a fresh model output only at the selected steps and reuses the most recent output at the remaining steps, while retaining every state update of the unmodified sampler. FoH requires neither retraining nor modifications to the model architecture or update rule. Across five molecular generators, FoH reduces fresh-output computations by 24.0-66.8% on QM9 and 22.6-60.0% on GEOM-Drugs, with a mean absolute change of 0.52 percentage points in the corresponding primary molecular-quality metrics. FoH also provides additional efficiency gains when combined with GAGA, indicating that FoH constitutes a complementary axis for accelerating 3D molecular generation.

## 11. State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions

- Authors: Arturo Fiorellini-Bernardis, Sebastien Boyer, Oliver Bent
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.9253963564821994
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31051v1
- PDF: https://arxiv.org/pdf/2612.31051v1
- Local PDF: pdf/2026-12-22_11_State-Space, Attention or Hybrid_ PRIMA_ A Family of Foundation Models for Protein-Protein Interactions.pdf

Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ask which architectures are best suited to model PPIs, whether the sequence mixer matters, and at what scale it begins to. We present PRIMA, a family of PPI foundation models that differ only in their sequence mixer: bidirectional state-space layers (PRIMA-M), full FlashAttention (PRIMA-A), and a hybrid state-space/attention stack (PRIMA-H). Each is trained at 8M and 150M parameters in two phases: pre-trained on single sequences and post-trained on PPI pairs; PRIMA-H is scaled up to 650M. We evaluate against ESM2, LC-PLM 740M and the PPI specialist MINT 813M, and we build SKEMPI-R to expose homology leakage and recall. At 8M the benchmarks barely separate the mixers. At 150M they separate, and PRIMA-H matches or outperforms models several times larger. On SKEMPI-R it reaches Pearson 0.451, level with LC-PLM (0.453) and ahead of ESM2 650M (0.382) and MINT (0.401). On Gold Standard PPI it matches MINT and PRIMA-M, surpassed only by PRIMA-H 650M. Scaling PRIMA-H to 650M buys a better language model but yields diminishing returns as an interaction model: our analysis points to the extra capacity going mostly into representing each chain rather than the interaction. We believe a different approach is necessary. PRIMA-H needs no positional encoding, proved only for causal models. At 16,384 tokens PRIMA-H 150M encodes a complex in 74ms and 0.8GB against 10.5s and 78GB for MINT, and runs 65,536-token inputs on which MINT runs out of memory on an 80GB GPU; below $\sim$2,000 tokens the state-space stacks hold no speed advantage. PRIMA shows that a mixed state-space/attention stack produces specialist-level PPI representations at a fraction of the size and training budget.

## 12. Pl@ntDINO: Learning from Crowdsourced Plant Images at Global Scale

- Authors: Ilyass Moummad, Hervé Goëau, Jean-Christophe Lombardo, Pierre Bonnet, Alexis Joly
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.9198622231080855
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30777v1
- PDF: https://arxiv.org/pdf/2612.30777v1
- Local PDF: pdf/2026-12-22_12_Pl@ntDINO_ Learning from Crowdsourced Plant Images at Global Scale.pdf

Plant monitoring increasingly relies on images collected by citizens, scientists, and farmers, but annotating them requires botanical expertise that does not scale. Self-supervised learning (SSL) can exploit such images without labels, yet general-purpose SSL models trained on web images capture only part of the fine-grained cues distinguishing plant species, varieties, and disease symptoms. We introduce Pl@ntDINO, a ViT-L foundation model for plant images, obtained by continuing DINOv3 SSL on 289 million images from the Pl@ntNet platform: 19 million community-validated observations and 270 million unvalidated identification queries. We find that prolonged training on this collection improves recognition but degrades dense features. The complete DINOv3 recipe, with plant-adapted augmentations, Gram anchoring to patch similarities from a shorter run, and high-resolution adaptation, restores them. We evaluate frozen features on 17 datasets covering species, disease, and variety identification, segmentation, detection, and counting. Without labels, Pl@ntDINO achieves the best average performance across these tasks. On species identification, it outperforms both the label-supervised BioCLIP-2 and Pl@ntNet's supervised production model, despite the latter being trained on species labels from the same validated images. Compared with DINOv3, it improves species retrieval by 25 mAP points, one-shot species recognition by 17 points, and multi-species recognition in vegetation plots by 8 F1 points, while reducing plant counting mean absolute error by 17%. Our experiments further show that pretraining image domain is decisive for recognition and that unvalidated identification queries provide valuable training data. We release Pl@ntDINO as a general-purpose backbone for plant identification, biodiversity monitoring, and agriculture.

## 13. Beyond Observational Pretraining: Predicting Single-Cell Genetic Perturbations Across Contexts, Unseen Genes, and Combinations with Theorema-Cell-1

- Authors: Filip Dousek, Hynek Walner, Viliam Elischer, Giulia Veluscek
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: q-bio.GN, cs.LG, q-bio.QM
- Relevance: 2.9109788183383745
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29454v1
- PDF: https://arxiv.org/pdf/2612.29454v1
- Local PDF: pdf/2026-12-22_13_Beyond Observational Pretraining_ Predicting Single-Cell Genetic Perturbations Across Contexts, Unseen Genes, and Combin.pdf

Can transcriptional responses to genetic perturbations be predicted without large-scale observational pretraining? We introduce Theorema-Cell-1, a CPU-based framework that combines measured perturbation responses with curated molecular annotations to predict responses across partially screened cell lines, unseen target genes, multigene combinations, and entirely unscreened cellular contexts. Across four partially screened human cell lines, Theorema-Cell-1 predicts 1,657 held-out perturbation responses with a mean Pearson Delta of 0.546 versus 0.377 for rescored Arc Institute State, winning 88 of 92 Holm-corrected metric-by-line comparisons with four inconclusive results and zero significant losses. All four cross-context predictors fit in 33.2 s total on two CPU threads (162.6 s including strictly nested 5-fold reliability calibration). When only unperturbed controls are available from the target cell line, Theorema-Cell-1 outperforms State SE-600M across all four held-out cell lines (0.395 vs. 0.355 on matched targets). On unseen target genes, perturbation-centered correlations exceed published Zo-1 results across all four Systema screens, including when Gene Ontology annotations are restricted to records dated prior to 2019. For two-gene perturbations, the gain over single-gene addition is largest when one partner is unseen (0.764 vs. 0.728) and small when both responses are measured (0.916 vs. 0.914). These results demonstrate that measured perturbation responses and curated biological knowledge support competitive generalization across four prediction regimes without large-scale observational pretraining.

## 14. Profile, Adapt, Lock: Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation

- Authors: Choo Sin Wai, Dake Zhong, Jingye Zhang, Zirong Ding, Kangjie Chen, Dongbin Zhang, Zhifang Liu, Boyang Wang, Haoqian Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8798974359618414
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30389v1
- PDF: https://arxiv.org/pdf/2612.30389v1
- Local PDF: pdf/2026-12-22_14_Profile, Adapt, Lock_ Row-Sparse Fine-Tuning for Continual and Test-Time Adaptation.pdf

Continual fine-tuning of foundation models must preserve both newly learned tasks and pretrained capabilities. We introduce Profile, Adapt, Lock (PAL), an in-place fine-tuning method that requires neither replay nor changes to the inference graph. In one forward pass over U-PROBE, PAL profiles row activity in the upper gated feed-forward layers across ten text and multimodal capabilities. An $L_p$ envelope highlights rows that specialize in a single skill. PAL adapts rows that respond strongly to the new task and weakly to prior skills. Once a row is committed, PAL locks its weights and releases its optimizer state. The row remains active in the forward pass. On continual sequences spanning mathematics, logic puzzles and video reasoning, two-stage PAL beats all four supervised baselines in final average accuracy on three of four checkpoints, including both vision-language models, and yields the least off-domain forgetting after logic training alone. On these three models, only PAL exceeds the frozen model while preserving code generation and instruction following, via two-stage commit on Gemma-3-12B and Qwen3-8B and idle-based locking on Qwen3.5-4B and Qwen3-8B. In closed-loop online self-distillation across five reasoning models, PAL uniquely sustains the chain-of-thought consensus needed to generate reliable training targets.

## 15. Emergent structure of the action landscape learned from data

- Authors: Jinyang Li, Yang-yang Tan, Guoqing Zhang, Satoshi Iso, Lingxiao Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: hep-th, cs.LG
- Relevance: 2.879506455766046
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30226v1
- PDF: https://arxiv.org/pdf/2612.30226v1
- Local PDF: pdf/2026-12-22_15_Emergent structure of the action landscape learned from data.pdf

Energy-based diffusion models probe the collective structure of complex data through a learned action functional. We investigate this functional across two-dimensional Ising configurations, human faces, and geographic map patches to determine how symmetry, geometry, and topology emerge in these energy landscapes. Deformations of the energy distribution under dataset transformations quantify symmetry breaking, recovering $\mathbb{Z}_2$ spin-inversion invariance and its field-induced breaking in the Ising model while separating approximate reflection and translation symmetries from broken ones in images. Locally, constrained energy minimization restores sparsely perturbed pixels, confirming that data configurations reside near local minima, while diagonal Hessian maps reveal interconnected spatial structures whose loop-dominated topology we characterize with Euler-characteristic filtrations. Finally, regression onto a local derivative expansion shows that terms through second order explain about two thirds of the face energy variance (saturating near $85\%$), whereas irreducible residuals and off-manifold flows point to nonlocal correlations. Together, these results establish an effective field-theoretic perspective on how diffusion models organize high-dimensional data.

## 16. Linear Token Unlearning: A Zero-Dependency Framework for Multimodal LLM Unlearning

- Authors: Hong kyu Lee, Ruixuan Liu, Li Xiong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-04
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.CR
- Relevance: 2.8690893904412738
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30720v1
- PDF: https://arxiv.org/pdf/2612.30720v1
- Local PDF: pdf/2026-12-22_16_Linear Token Unlearning_ A Zero-Dependency Framework for Multimodal LLM Unlearning.pdf

Machine unlearning aims to eliminate the influence of designated training data from a model to preserve user privacy or remove unsafe content. For multi-modal large language models (MLLMs), this requires removing cross-modal and uni-modal knowledge; however, most existing MLLM unlearning frameworks only address the cross-modal case. Furthermore, these methods rely on external resources such as retain sets, auxiliary models, or human annotations to guide the unlearning process, significantly limiting their practical applicability. To address these shortcomings, we propose Linear Token Unlearning (LTU), a fast, resource-free token-level optimization framework capable of removing both cross-modal and uni-modal knowledge. LTU employs a first-order linear approximation to identify the tokens causally linked to the memorization of a given sequence in an efficient single-backward pass while avoiding the perturbation bias of prior brute-force scoring; it performs targeted token-level optimization on these tokens to remove the cross-modal and uni-modal knowledge. Experimental results demonstrate that LTU achieves up to a 7$\times$ improvement in forget quality over existing MLLM unlearning baselines while maintaining comparable model utility. To the best of our knowledge, LTU is the first MLLM unlearning framework that removes both cross-modal and uni-modal knowledge without reliance on any auxiliary resources.

## 17. Easy Scaling with Batched Transformers

- Authors: Yuhang Zhou, Jianyu Wang, Xiangjun Fan, Chong Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.862818834384757
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31170v1
- PDF: https://arxiv.org/pdf/2612.31170v1
- Local PDF: pdf/2026-12-22_17_Easy Scaling with Batched Transformers.pdf

Large language models are usually de-risked by training a ladder of smaller models and extrapolating a scaling law, which is computationally costly and not always reliable. In this paper, we present batched transformers, which run several narrow transformer lanes with separate weights and mix their residual streams after every sublayer with a learned doubly stochastic matrix. Lane count adds a second scaling axis: reducing lanes produces a computationally inexpensive slice with the target's lane shape, measuring loss at the target lane size so only a cross-lane ratio is extrapolated. We show that loss is predictable along both axes, that learning rates transfer across lane counts, and that slices can forecast and monitor a large training run. In a pre-registered test at 4.5B non-embedding parameters, a two-lane slice forecasts the final loss within 1.3 milli-nats (68% band) using 2.4% of target training compute after 14% reusable calibration. At matched non-embedding parameters and tokens, 16-lane models match or beat dense baselines across 76M--4.5B.

## 18. Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining

- Authors: Honglin Li, Ang Li, Haifeng Liu, Longjie Ran, Zhenyu Wang, Honglin Hu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8597823678331213
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31108v1
- PDF: https://arxiv.org/pdf/2612.31108v1
- Local PDF: pdf/2026-12-22_18_Learning EEG Structure in Its Native Coordinates_ Operator-Preconditioned Multi-View Pretraining.pdf

EEG foundation models aim to learn general-purpose latent representations from raw recordings, yet different physiological structures are not equally easy to discover in a single signal space. We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space. Although a deterministic change of feature space adds no information, it can make target structures more accessible to a finite learner. Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space. Without any learning, our parameter-free operators already perform better than most released pretrained models, underscoring the role of the feature space prior to representation learning. We instantiate this principle as OpView, a modular multi-view EEG foundation model comprising independently pretrained waveform, spectral, cross-spectral, spatial-topographic, and dynamical views whose operators can be extended or replaced to match the invariances of different task families. By separating the contributions of the operator, the architecture, and learning for every view, we show that most of the performance comes from the operator-defined feature spaces, and OpView achieves strong results across multiple EEG paradigms. For EEG foundation models, the feature space is a design choice in its own right, and new operators can direct pretraining toward further structures that decoders use.

## 19. SparseDFlash: Dynamic Context Retrieval for Long-Video Speculative Decoding

- Authors: Won Young Jhoo, Youngjae Cho, Jongsuk Kim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.839489534571528
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30324v1
- PDF: https://arxiv.org/pdf/2612.30324v1
- Local PDF: pdf/2026-12-22_19_SparseDFlash_ Dynamic Context Retrieval for Long-Video Speculative Decoding.pdf

Block-diffusion drafters accelerate speculative decoding through parallel token prediction, but repeatedly attending to long video contexts can make drafting a bottleneck to overall speedup. Existing approaches reduce this overhead by restricting the draft context through sliding-window attention or visual token pruning. However, permanently discarding context can remove evidence needed for subsequent predictions. This limitation is particularly relevant to long videos, where successive predictions may depend on different, temporally distant events. We introduce SparseDFlash, an attention framework for efficient long-video speculative decoding that reuses the drafter's existing attention parameters without introducing additional learnable parameters. The framework preserves the complete context while dynamically restricting attention to evidence relevant to each drafting step. This allows the drafter to revisit distant evidence as generation progresses without repeatedly attending to the entire context. We further address a limitation of naive raster-order block construction, which can separate spatiotemporally adjacent visual tokens across retrieval blocks. Locality-aware ordering based on a three-dimensional Hilbert curve organizes these blocks according to the video's spatial and temporal structure. The framework preserves the target model's output distribution through standard speculative verification. Experiments on long-video description tasks using videos from four video understanding benchmarks show that SparseDFlash achieves state-of-the-art performance across all four benchmarks with both Qwen3-VL-8B and Qwen3.5-9B, while consistently outperforming the full-attention drafter using the same checkpoint.

## 20. DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models

- Authors: Peng Xu, Jingwei Zhang, Jiacheng Sun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.8335479857826424
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30417v1
- PDF: https://arxiv.org/pdf/2612.30417v1
- Local PDF: pdf/2026-12-22_20_DiffAR_ Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models.pdf

Masked diffusion language models parallelize generation across positions, yet they trail autoregressive (AR) models at equal training compute and degrade when each step emits multiple tokens. Both costs stem from known properties: masked-diffusion training averages the AR loss over all decoding orders, and parallel emission errs by at least its conditional multi-information. We introduce DiffAR to separate these two roles within an AR architecture. A bidirectional encoder represents each masked block in parallel, and a causal decoder emits tokens sequentially under a dual-stream objective pairing denoising with exact next-token supervision. At 1B, DiffAR matches GPT-1B on a six-task average while decoding 1.97x faster under block refresh, and refreshing the encoder per token on the same weights outperforms GPT-1B. Scaling to 16B at equal training tokens transfers this token-refresh lead across pretraining and midtraining, while midtraining closes the MMLU gap and brings block refresh to six-task parity with AR. Separating parallel block encoding from exact autoregressive emission lets one model trade test-time compute for accuracy.

## 21. Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence

- Authors: Yihong Tang, Guilong Li, Chunwei Yang, Fengjie Liang, Junlin He, Ao Qu, Weipeng Deng, Dingyi Zhuang, Zihan Wang, Chuanyang Jin, Haolun Wu, Tong Nie, Sicong Jiang, Yu Tang, Bang Liu, Lijun Sun, Issam H. Laradji, Spandana Gella
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.AI, cs.MA
- Relevance: 2.824197118474292
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30761v1
- PDF: https://arxiv.org/pdf/2612.30761v1
- Local PDF: pdf/2026-12-22_21_Polyphonic Agents_ Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence.pdf

Many LLM agent frameworks for automated discovery have emerged recently. They usually bundle single-agent search and multi-agent orchestration designs into one system. Which component drives their gains remains underexplored. To study this, we build Agent Stave, an extensible and composable infrastructure that fairly evaluates these methods. It faithfully ingests task environments, single-agent search, and multi-agent orchestration methods from their source code, and then composes these designs and evaluates them under identical settings. We find that existing multi-agent methods do not consistently outperform their single-agent counterparts. Agents sharing progress without maintaining distinct search directions tend to converge early, while pruning agents by score can discard promising solutions that these agents are still developing. We propose Polyphonic Agents, where a hierarchy of orchestrators coordinates parallel agent tracks in separate workspaces. Each track has its own orchestrator and searches in isolation along an assigned direction (directive divergence). At scheduled migrations, each track's orchestrator decides whether to ignore, combine, or adopt promising candidates from other tracks (selective convergence). Polyphonic Agents achieve 906 cycles on Anthropic's kernel task and 99.1% density on polyomino packing, the best reported results to date, and outperform existing methods on eight diverse FrontierCS and FrontierOR tasks. Our analysis shows that agents combine strengths from migrated candidates while following their assigned directions, and a small-budget run can further indicate whether a task benefits from additional agent tracks. These insights provide practical value for real-world automated discovery within constrained budgets.

## 22. IWCAE: Importance-Weighted Conditional Autoencoders for Domain-Adaptive Generative Modeling

- Authors: Xiaoyi Wen, Fei Jiang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 2.8115834857323563
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31306v1
- PDF: https://arxiv.org/pdf/2612.31306v1
- Local PDF: pdf/2026-12-22_22_IWCAE_ Importance-Weighted Conditional Autoencoders for Domain-Adaptive Generative Modeling.pdf

Generative models characterize full data distributions and support a broad range of downstream tasks, but their performance may deteriorate when the training and testing distributions differ. Existing domain adaptation methods are often developed under covariate shift or label shift assumptions, which may be restrictive under substantial domain shift. We instead consider a more flexible setting in which there exists a representation under which the conditional response distribution is invariant across domains. We propose an importance-weighted conditional variational autoencoder, termed IWCAE, for transferable conditional distribution learning. IWCAE learns the full conditional response distribution through an importance-weighted conditional likelihood objective while using a maximum mean discrepancy penalty to align the marginal representation distributions across the training and testing domains. This design seeks to preserve predictive information while suppressing domain-specific variation. We further develop a sampling-importance-resampling procedure for approximate predictive sampling when direct sampling from the conditional latent prior is difficult. Theoretically, we establish the asymptotic validity of the proposed sampling procedure. Experiments on three medical datasets demonstrate the effectiveness of IWCAE in improving cross-domain predictive performance and quantifying predictive uncertainty under distribution shift.

## 23. Personalized Federated Diffusion for Client-Specific Distribution Estimation

- Authors: Shuyuan Wu, Jian Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: stat.ME, cs.LG
- Relevance: 2.8100779949850816
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30119v1
- PDF: https://arxiv.org/pdf/2612.30119v1
- Local PDF: pdf/2026-12-22_23_Personalized Federated Diffusion for Client-Specific Distribution Estimation.pdf

Federated training allows clients to fit a shared diffusion model while keeping raw data local. However, such a model targets the pooled population distribution, which is inadequate for client-specific generation when client distributions differ. To address this, we study personalized federated diffusion, which formulates client-specific distribution estimation as a conditional diffusion problem using location identity as a pseudo label. A sample-weighted denoising criterion jointly trains a shared backbone and local embeddings. We establish a client-specific oracle inequality that separates target compatibility, pooled estimation, local adaptation and optimization errors, accounting for joint fitting on the same data. For a structured nonparametric model with an unknown shared density, we derive a score bound whose shared term uses the total sample size and whose private term uses the local sample size. Comparison with local-only fitting identifies conditions under which joint training attains a faster rate for each client's total error despite persistent client differences. Under reverse-process assumptions, score bounds yield total variation guarantees with separate initialization, early stopping and sampler errors. Unconditional simulations show lower average discrepancies than local-only diffusion in almost all comparisons. An electrocardiogram study shows lower maximum mean discrepancy and sliced Wasserstein distance in feature space at all five clients.

## 24. Quotients Beyond Explicit Group Actions: Learning Variable Equivalence with Local Geometry

- Authors: Tai Hyoung Rhee, Chaehyeon Song, Maani Ghaffari, Ayoung Kim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG, cs.CV, cs.RO
- Relevance: 2.806048888959776
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30001v1
- PDF: https://arxiv.org/pdf/2612.30001v1
- Local PDF: pdf/2026-12-22_24_Quotients Beyond Explicit Group Actions_ Learning Variable Equivalence with Local Geometry.pdf

Learning equivalence classes removes redundancy by identifying different realizations that represent the same input. Existing group-based equivalence methods accommodate redundant variation through a shared transformation structure, using explicit group actions to define both the equivalence classes and their quotient geometry. This restricts the resulting equivalence to classes generated by that action, limiting task-, context-, and realization-dependent or non-geometric equivalence. We propose a novel approach to representation learning that learns a quotient map directly from observed outcomes, without requiring an explicit group action to characterize equivalence, by assigning shared coordinates to equivalent realizations. In continuous domains, the learned quotient map realizes equivalence classes as smooth level sets, with its differential and the Riemannian metric defining the tangent spaces and orthogonal decomposition, yielding a local quotient geometry. We use this geometry with flow matching to generate preferred realizations within fixed equivalence classes and to define consistent motion across changing classes. Experiments show that the learned quotient captures equivalence across both image and language domains, while articulated system experiments demonstrate generation and dynamics on the learned quotient geometry.

## 25. Training-Free Speedup for Retrieval-Augmented Generation with Staged Parallel Speculation

- Authors: Songwei Dong, Zihan Chen, Peng Wang, Cong Shen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.805178526289618
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30830v1
- PDF: https://arxiv.org/pdf/2612.30830v1
- Local PDF: pdf/2026-12-22_25_Training-Free Speedup for Retrieval-Augmented Generation with Staged Parallel Speculation.pdf

Retrieval-augmented generation (RAG) leverages external knowledge bases to enhance the quality of answers produced by large language models (LLMs). However, retrieving relevant documents from large-scale databases can be time-consuming, and existing RAG methods primarily focus on improving accuracy while often overlooking latency. In this paper, we introduce Staged Parallel Speculation (SPS), a training-free RAG framework that achieves substantial latency reduction without sacrificing answer quality. Unlike many prior approaches that rely on task-specific training or model modifications, SPS is a plug-and-play method that requires no changes to the underlying models. Our framework enables the inference and retrieval systems to run in parallel during staged retrieval, thereby eliminating frequent pauses in the inference process and significantly accelerating generation. Furthermore, at each retrieval-generation stage, SPS first uses a model to generate multiple candidate answer chunks in parallel and then selects the most reliable output based on self-consistency among the candidates, thereby further improving answer quality. Extensive experiments across multiple benchmark datasets show that SPS improves performance by 54% over Standard RAG while maintaining comparable latency and consistently surpasses training-free RAG baselines by achieving higher accuracy with at most 57% lower mean latency, while still reaching 96% of the performance of finetuning-based methods, making it a practical choice for deployment in latency-sensitive applications such as agentic systems, enterprise knowledge management, or healthcare support.

## 26. iPFN: Prior-Fitted Networks for Individualized and Average Causal Effect Estimation under Network Interference

- Authors: Chengdong Xu, Zhiyi Huang, Suo Li, Jiayi Xiang, Fang Kong, Yiyan Huang, Chengchun Shi, Zhiheng Zhang, Ting Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.7947819783490804
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30997v1
- PDF: https://arxiv.org/pdf/2612.30997v1
- Local PDF: pdf/2026-12-22_26_iPFN_ Prior-Fitted Networks for Individualized and Average Causal Effect Estimation under Network Interference.pdf

Accurate estimates of individual treatment effects help decision makers identify who benefits from an intervention and allocate limited resources. Under network interference, however, an individual's outcome can depend on treatments assigned to others. Modeling these dependencies and individual responses often requires substantial domain knowledge and statistical expertise. We introduce iPFN, a prior-fitted network for estimating individual and average causal effects under network interference. Combining Bayesian causal inference with pretraining on simulated network experiments, iPFN learns to map experimental data directly to causal effects. A single posterior update estimates direct, spillover and total effects for every individual and their corresponding population averages, without retraining or tuning on the target network. We analyze prediction risk and characterize when individual predictions improve on a common estimate. Extensive experiments show that iPFN accurately estimates individual causal effects across diverse network structures and interference mechanisms, demonstrating the ability of prior-fitted networks to generalize across complex network experiments.

## 27. ASPECT: Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows

- Authors: Yuanjun Li, Dapeng Li, Lingming Zeng, Shengtao Zhang, Rong Shen, Mingchao Zhang, Lin Cheng, Yiqun Chen, Xin Xin, Bin Zhang, Zhiwei Xu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.MA, cs.AI
- Relevance: 2.7879554730958267
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.30585v1
- PDF: https://arxiv.org/pdf/2612.30585v1
- Local PDF: pdf/2026-12-22_27_ASPECT_ Agent-Specific Parameter-Efficient Core Tuning for Multi-Agent LLM Workflows.pdf

Large language model multi-agent workflows increasingly use reinforcement learning to optimize specialized agents toward a shared system-level objective. This raises a fundamental question of what should be shared across agents and what should remain agent-specific. Existing parameter-sharing strategies either force multiple agents to update the same adaptation parameters or separate their adaptations entirely, creating a tension between parameter reuse and individual adaptation. To this end, we propose Agent-Specific Parameter-Efficient Core Tuning (ASPECT), which separates shared task-aligned adaptation structure from agent-specific parameter updates. ASPECT constructs a shared adaptation space from task calibration data and assigns each agent a compact private core within this space. This design allows agents to reuse common task structure while retaining distinct parameter adaptations and workflow-level coordination. Extensive experiments on Math and Code tasks demonstrate that ASPECT achieves a stronger performance--parameter efficiency trade-off than representative parameter-sharing baselines, with over 90% fewer trainable parameters. Our code is available at https://github.com/MaoMaoLYJ/ASPECT.

## 28. A Black-box Test for Assessing Concept Learning in LLMs

- Authors: Oliver Niggemann
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-03
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.LG
- Relevance: 2.774562308900177
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31278v1
- PDF: https://arxiv.org/pdf/2612.31278v1
- Local PDF: pdf/2026-12-22_28_A Black-box Test for Assessing Concept Learning in LLMs.pdf

A key to understanding and trusting large language models (LLMs) is whether they have learned reusable concepts. Are concepts expressed consistently across different prompts, or do apparent regularities depend on particular words and formulations? White-box approaches such as probing investigate internal representations. They require internal access, and large-scale analyses can be computationally demanding. This paper presents a new black-box approach based on model answers. It introduces a test algorithm for assessing evidence of consistent concept expression across prompts. Such evidence can contribute to assessing concept learning. While it does not establish how concepts were acquired during training or how they are stored internally, it leverages human trust in learned models. We examined this approach in two large experimental campaigns involving Llama models with 3 and 8 billion parameters: 100 propositions concerning northern Germany and 100 European food concepts.

## 29. Evidence-Guided Scientific Agents for Molecular Photophysics

- Authors: Kuo-cheng Wu, Zexin Wei, Zijie Qiu, Tan Lee, Shuquan Ye, Zhihui Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.AI, cs.CL, physics.chem-ph
- Relevance: 2.7623609913696505
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.31142v1
- PDF: https://arxiv.org/pdf/2612.31142v1
- Local PDF: pdf/2026-12-22_29_Evidence-Guided Scientific Agents for Molecular Photophysics.pdf

LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. Mechanism recovery is scored against source-reported annotations, evidence support with mechanism-specific criteria (MechRubric), and both jointly with ES-nDCG@3. Neither chemistry-specialized models nor tool-augmented LLMs reliably outperform direct reasoning. We propose MechCAL, a planner-centered multi-agent loop that targets evidence gaps, collects structural and computational evidence, and audits each claim. Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning.

## 30. Orchelio: Priority-Aware, Prompt-Blind Routing across Local and Commercial LLMs

- Authors: Fumiaki Kan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-18
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CL, cs.DC
- Relevance: 2.749727496394758
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.29874v1
- PDF: https://arxiv.org/pdf/2612.29874v1
- Local PDF: pdf/2026-12-22_30_Orchelio_ Priority-Aware, Prompt-Blind Routing across Local and Commercial LLMs.pdf

Large language models (LLMs) vary widely in capability, cost, and latency, spanning local open-weight models and commercial APIs whose prices differ by two orders of magnitude. Frontier models earn their price on hard requests, but not every request is hard, so routing each request to a suitable model saves cost and time at little loss of accuracy. But existing routers optimise one trade-off, go stale as models change, split local from commercial models, or read the prompt. We present Orchelio, a router that matches each request to a model or combination of models across local and commercial LLMs under a user-set priority over quality, cost, and speed. Software on the user's machine classifies each request into a small set of categories and sends only a short feature record to a cloud service, which holds a centrally measured performance table and returns an execution plan to run locally with the user's own keys. Prompts and responses never reach the cloud. We test 30 open-weight and 10 commercial models on four benchmark families. Against always calling the most expensive commercial model, a balanced priority retains 95-98% of the accuracy at 2-20% of the cost on all four families, a saving of 80-98%; a priority on quality retains 99-102% of the accuracy at 71-83% of the cost on three of the four; and a priority on speed cuts response time to 42-56% on three families at 98-101% of the accuracy. On a 24 GB GPU, the balanced priority over the open-weight pool cut the measured GPU energy by 68% and the time by half against the best single model, at 87-97% of its accuracy. Such a coarse category loses little routing accuracy, and routing decisions hold across languages. Models change fast: two table rebuilds in a month each changed the best open-weight model in every category. Orchelio absorbs this by updating the table, not by retraining a router.
