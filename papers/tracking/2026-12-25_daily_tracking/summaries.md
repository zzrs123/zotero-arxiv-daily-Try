# Researcher Tracking - 2026-12-25 (daily)

Total new tracked papers: 5
Highlighted papers: 5

## 1. Radiology-Pathology Fusion for Multi-Task Glioma Characterization

- Authors: Bokai Zhao, Yiyang Zhang, Zihao Yin, Ming Song, Zhenyu Zhang, Tianzi Jiang
- Source hits: arxiv
- Matched researchers: Tianzi Jiang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-23
- Article: http://arxiv.org/abs/2612.39023v1

Magnetic resonance imaging (MRI) and histopathology capture different features of gliomas. We investigated whether combining them improves prediction of molecular status and survival. We developed RPG to predict isocitrate dehydrogenase (IDH) mutation status, 1p/19q codeletion in patients with an IDH mutation, and overall survival (OS). A cross-scale adapter combines patch morphology with surrounding tissue structure. Each endpoint has a learned query that pools features from whole-slide images and four MRI sequences. We evaluated RPG in 1,848 patients using five-fold cross-validation with two random seeds in one development cohort and testing in three held-out cohorts. RPG had the highest mean score among four fusion methods for each endpoint in all four cohorts. In the External-1 cohort, the mean area under the precision-recall curve (PR-AUC) was 0.8587 for IDH and 0.7858 for 1p/19q. Harrell's C-index for OS averaged 0.6731. With paired inputs, joint training yielded higher mean scores than single-task training for all three endpoints in every cohort. Under joint training, the bimodal model achieved higher mean IDH PR-AUC than either unimodal model in all four cohorts.

## 2. $K$-matrices for Open Integrable Spin-$1/2$ Chains

- Authors: Xin Gao, Hongfei Shu, Hao Zou
- Source hits: arxiv
- Matched researchers: Xin Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-23
- Article: http://arxiv.org/abs/2612.39039v1

In this paper, we systematically study the boundary $K$-matrices solving the reflection equation for all fourteen families of integrable spin-$1/2$ chains \cite{DeLeeuw:2019gxe}, including eight XYZ-type and six non-XYZ-type models. For a given bulk $R$-matrix, we derive a homogeneous linear system from the reflection equation at $v=0$, without assuming regularity or invertibility of the $K$-matrix. We then determine the full kernel of this linear system and impose the compatibility conditions on the initial data, followed by the verification of the full reflection equation. This procedure allows us to exhaustively search for solutions of the reflection equation for a given bulk $R$-matrix, including exceptional loci of the bulk parameters.

## 3. When Should Gene Semantics Correct Graph-Based Perturbation Predictions?

- Authors: Binrui Zhang, Chunchen Wang, Li Sun, Guangyu Wang, Philip S. Yu, Chuan Shi
- Source hits: arxiv
- Matched researchers: Chuan Shi
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: framework, model, perturbation, single-cell, single-cell-computation, single-cell-perturbation
- Journal/source: arxiv
- Publication date: 2026-12-23
- Article: http://arxiv.org/abs/2612.38866v1

Single-cell perturbation assays measure gene-expression responses to genetic interventions, but their condition space precludes exhaustive measurement. Prediction can therefore prioritize unmeasured conditions. Gene dependencies are naturally represented as graphs: coexpression and functional relations let graph models transfer observed effects, yet sparse training or graph support weakens extrapolation. Pretrained representations provide complementary knowledge, but may perturb reliable graph responses in the current context. Thus, for each unmeasured condition, the model must decide whether semantic information should correct the graph prediction and by how much without observing its response. We propose Graph-grounded Semantic Routing (GSR), a framework for single-cell perturbation prediction. GSR builds a topology-aware graph response, maps frozen text-derived semantics through a zero-initialized translator to a candidate perturbation-track residual, and uses a label-free Evidence Gate for bounded condition-wise admission. To our knowledge, GSR is the first perturbation-prediction framework to make graph-semantic reliability explicit, label-free, and auditable at the condition level. Across six benchmark datasets evaluated with Systema, GSR has the highest three-seed mean 20-DE correlation, with relative gains of up to 67.5% over the strongest non-GSR baseline. Analyses show that reliability varies by condition and that unconditional semantic admission can degrade prediction.

## 4. Amplification and self-oscillation of surface acoustic waves driven by antimagnons

- Authors: Hanchen Wang, Artim L. Bassant, Sanchar Sharma, Rembert A. Duine
- Source hits: arxiv
- Matched researchers: Hanchen Wang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-23
- Article: http://arxiv.org/abs/2612.38968v1

Antimagnons are the negative-energy spin waves of a magnet that spin-orbit torque holds against its field, and the torque sustains them as an incoherent gas. We show that a surface acoustic wave (SAW) turns this gas into a wave-vector-selective and field-tunable source of acoustic gain. The SAW branch crosses the inverted antimagnon dispersion at exactly one wave vector, so the magnetoelastic coupling selects a single antimagnon and creates phonon-antimagnon pairs. For a CoFeB/Pt pad on LiNbO$_3$, closed-form theory and coupled-mode calculations predict three effects. First, the current turns the acoustic absorption of the pad into gain, which rises steeply relative to this absorption as the torque approaches the critical torque that keeps the magnetization reversed. The gain grows with the length of the pad and is largest just above the critical torque, so it needs no more current than the inversion itself. Second, without input, the gas emits narrowband acoustic noise at the frequency and wavelength of the selected antimagnon. Together with the transmission, the power of this noise measures the chemical potential of the antimagnon gas. Third, up to 1% above the critical torque, the backward group velocity of the antimagnons closes a feedback loop, and the pad emits a coherent SAW without input. These results point to tunable acoustic amplifiers and oscillators driven by spin-orbit torque and to acoustic detection of antimagnons.

## 5. Magnet: Cache-Aware Push&Pull Scheduling for Serverless Inference Services

- Authors: Valerio Besozzi, Marcin Copik, Tiancheng Chen, Patrizio Dazzi, Marco Danelutto, Torsten Hoefler
- Source hits: arxiv
- Matched researchers: Torsten Hoefler
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-23
- Article: http://arxiv.org/abs/2612.39965v1

Serverless computing offers elastic scaling and resource efficiency, making it an attractive execution model for highly variable and bursty cloud applications. However, its rigid event-driven invocation model limits its viability for modern, complex, and compute-intensive applications that benefit from state-aware scheduling. To bridge this gap, we present Magnet, a novel scheduling framework built on workload-agnostic primitives. Magnet introduces a hybrid push&pull scheduling model to maximize continuous resource utilization, alongside a pluggable cache-affinity routing abstraction that enables fine-grained, state-aware request routing. Because these primitives are workload-agnostic, they can be applied to diverse applications. We first specialize Magnet for Large Language Model (LLM) inference, a highly demanding use case that exposes the scheduling limitations and cache inefficiencies of standard Function-as-a-Service (FaaS) platforms. We further demonstrate its generality by evaluating Magnet on two additional stateful workloads. Our evaluation demonstrates that Magnet reduces time-to-first-token by up to 26.55% over a specialized LLM router, cuts end-to-end latency by 91.5% at 100 req/s over push-only invocation in a serverless coordination service, and improves cache-hit ratio by 1.6-2.7x in a social network microservice, all while preserving standard FaaS semantics.
