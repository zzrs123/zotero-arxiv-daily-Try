# Researcher Tracking - 2026-12-16 (daily)

Total new tracked papers: 3
Highlighted papers: 3

## 1. Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors

- Authors: Carmen Wang, Xin Gao
- Source hits: arxiv
- Matched researchers: Xin Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-15
- Article: http://arxiv.org/abs/2612.24874v1

Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled. Recovering one factor per coordinate therefore requires both the right subspace and basis. To fix the basis without adding parameters or raising linear predictive risk, we introduce a closed-form anisotropic predictor (AP-JEPA). Its loss provably splits into a rotation-invariant dense-predictor term that selects the subspace and a cross-talk term that aligns coordinates with factors of distinct timescales. However, nonlinear encoders can still fill this subspace with spurious features, such as squares of slow factors. We characterize when whitening and SIGReg prevent this and propose PairSIGReg to jointly regularize consecutive embeddings, recovering the factor subspace for any distinct timescale spectrum. Across six dynamical and image benchmarks, AP-JEPA with PairSIGReg raises average mean correlation coefficient (MCC) from $.636$ to $.778$ while achieving the highest linear readout ($R^2=.902$). Because cross-talk decouples from the subspace, minimizing it in closed form on frozen I-JEPA and V-JEPA preserves linear readout and lifts single-coordinate $R^2$ from~$.10$ to~$.81$. Finally, adding these terms to the LeWM world model improves both its native MCC and its goal-image planning success.

## 2. CoRE: An Agentic Framework for Relational Schema Evolution

- Authors: Runze Li, Hanchen Wang, Ying Zhang, Wenjie Zhang
- Source hits: arxiv
- Matched researchers: Hanchen Wang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-15
- Article: http://arxiv.org/abs/2612.23517v1

When a new table arrives at a relational database (RDB), the system must determine whether to insert its rows into an existing relation, extend that relation with new attributes, or create a new relation. Schema correspondences can suggest related columns, but do not determine the role of the incoming rows or the structural changes needed to accommodate them. We formulate this task as incoming-table-driven RDB evolution and present CoRE, a hybrid agentic framework combining semantic profiling and relational candidate selection with joint database-level evolution reasoning. CoRE compiles the inferred transformation into an explicit proposal and assesses a before-and-after preview through deterministic structural checks and large language model (LLM)-based semantic plausibility assessment. Across 1,100 controlled cases spanning four database benchmarks, CoRE achieves the highest decision macro-F1, target-table accuracy, and proposal F1 among the evaluated methods, exceeding a single-shot LLM baseline by up to 27.9 percentage points in decision macro-F1. The source code and accompanying artifacts are available at https://github.com/RazeenLI/CoRE.git.

## 3. PanoTVP: Panorama-Aware Text-Visual Prompt Collaboration for Open Panoramic Segmentation

- Authors: Yitao Zhu, Hang Xu, Xinyuan Liu, Tingyu Wang, Feng Dai, Chenggang Yan, Shaowei Jiang
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-15
- Article: http://arxiv.org/abs/2612.24028v1

Open panoramic segmentation (OPS) trains models on labeled pinhole images and evaluates them on panoramic scenes under an open target vocabulary. Existing methods mainly adapt visual features to latitude-dependent equirectangular projection (ERP) distortion, while their mask classifiers continue to rely primarily on category-name text prompts, leaving localized source-region appearance cues underexploited. Directly transferring pinhole-derived visual prompts is ineffective because they do not capture ERP distortion and may introduce source-category bias when source and target vocabularies differ. We propose PanoTVP, a source-only framework for panorama-aware text-visual prompt collaboration. Its core Text-Visual Prompt Collaboration (TVPC) module uses frozen target-class text embeddings to retrieve source-region visual evidence and incorporates it into mask-classification logits through a compatibility-gated bounded residual, preserving text-based open-vocabulary recognition. Multi-Latitude Panoramic Distortion Synthesis (ML-PDS) generates matched panorama-like views for segmentation training and prompt-bank construction, while Distortion-Consistent Prompt Adaptation (DCPA) enforces structural, prompt-level, and semantic consistency across original and distorted views. To our knowledge, PanoTVP is the first framework to incorporate text-visual prompt collaboration into OPS. Experiments on Stanford2D3D, DensePASS, and Matterport3D demonstrate an average mIoU improvement of 2.40 points over OOOPS and an average Open mIoU of 48.65.
