# Researcher Tracking - 2026-12-11 (daily)

Total new tracked papers: 9
Highlighted papers: 9

## 1. Massively Parallel Simulation of Peptide Interactions

- Authors: Charlie B. Tan, Sebastian Pujalte Ojeda, Alex Abrudan, Saifuddin Syed, Michele Vendruscolo, Tuomas P. J. Knowles, Michael M. Bronstein, Alexander Tong
- Source hits: arxiv
- Matched researchers: Michael Bronstein
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.17267v1

Large-scale simulation datasets offer insight into the relationship between peptide sequence, conformation, and interaction. However, computational cost has largely limited existing all-atom peptide datasets to short, isolated chains. Here we introduce Replix, an implementation of replica exchange molecular dynamics that enables concurrent simulation of many distinct molecular systems on graphics processing units. Using Replix, we generate ReplixDB, a dataset of 277,886 all-atom implicit-solvent simulations of 233,179 systems, including 127,340 dimers, at an estimated 93% lower cost than equivalent simulations with OpenMM / OpenMMTools. Chains range from 1 to 20 residues in length, with dimers covering all length pairings. The dataset spans naturally occurring sequences and sparsely populated regions of sequence space, and includes 28,344 point mutants. To probe sensitivity to the choice of force field, we simulate 19% of the systems with two force fields, finding substantial differences in predicted chain compaction and intermolecular association. Replix and ReplixDB are openly available and provide a basis for developing physics-based and machine-learning methods to predict peptide conformations and interactions from sequence.

## 2. Beyond the Headers: Execution-Tested Hardware Documentation for Coding Agents

- Authors: Yakup Koray Budanaz, Shriram Chandran, Alexandru Calotoiu, Torsten Hoefler
- Source hits: arxiv
- Matched researchers: Torsten Hoefler
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16421v1

Coding agents write working kernels for mainstream GPUs but fail on emerging accelerators, where public native code is scarce and vendor manuals omit runtime contracts. Because retraining per architecture does not scale and models differ sharply in what their weights already know about a target, agents need a way to diagnose missing hardware knowledge and supply it at inference time. We present the Hardware Awareness Benchmark (HAB), 17 execution-free questions that measure a model's target knowledge before synthesis, and Alloy, a catalog of execution-tested kernel primitives delivered either appended to vendor manuals or via an interactive lookup tool that replaces them. Across 17 model-target pairs, unassisted HAB scores track matrix pass rates without target execution (Spearman rho = 0.62), and all four pairs that score at least 95% go on to pass 100% of unassisted GPU matrix tasks. On two RISC-V many-PE accelerators, raw vendor manuals answer none of the execution-only contract questions, whereas Alloy supplies the missing rules and lifts the share of Kimi K3.1's GEMM and Dual-GEMM kernels on the RISC-V research accelerator that are correct and run at least 80% as fast as the best-known implementation from 5% to 55%. Verified content drives this jump rather than the tool wrapper: appended static primitives match interactive lookup in speed, while interactive lookup cuts Kimi K3.1's weighted token cost per passing kernel by 4.9x over the appended catalog on matrix kernels and 12.1x over vendor manuals on the research accelerator's matrix and attention kernels. Hardware documentation for coding agents should therefore be organized around reusable, execution-tested primitives and delivered according to what the agent already knows.

## 3. SAFE-GAD: Camouflage-Aware Graph Anomaly Detection with Spatial-Spectral Representation Learning and Frequency-Gated Scoring

- Authors: Enguang Zuo, Lei Song, Yue Tan, Cheng Chen, Chen Chen, Yixin Liu
- Source hits: arxiv
- Matched researchers: Yixin Liu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16459v1

Graph Anomaly Detection (GAD) plays an important role in various domains, such as e-commerce, social media security, and financial fraud detection. However, existing GAD methods are often misled by the camouflage behavior whereby anomalous nodes establish connections with similar benign entities to blend into normal communities. Such behavior can bias representation learning by smoothing anomalous nodes toward normal ones, making anomaly scoring less discriminative and unreliable. To address this issue, we propose a Spatial-spectral And Frequency-gated lEarning framework for camouflage-aware Graph Anomaly Detection (SAFE-GAD) to learn camouflage-resistant node representations and derive reliable anomaly scores. Specifically, to learn camouflage-resistant node representations, SAFE-GAD introduces a spatial-spectral debiased representation learning module to capture both community semantics and local heterogeneity, together with well-crafted loss functions to provide fine-grained supervision. Furthermore, to increase the reliability of anomaly scoring, a discrepancy-aware frequency-gated scoring module is developed to adaptively fuse low- and high-frequency signals. Experiments on multiple datasets show the superior performance of SAFE-GAD in terms of effectiveness, efficiency, and robustness.

## 4. GRAND: Reframing and Mitigating Domain Shift from a Role-and-Normality Perspective for Generalist Graph Anomaly Detection

- Authors: Haoran Dan, Junjun Pan, Yue Tan, Min Li, Enguang Zuo, Yixin Liu
- Source hits: arxiv
- Matched researchers: Yixin Liu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16458v1

Generalist Graph Anomaly Detection (GAD) aims to train a single one-for-all detector that can be directly deployed on diverse unseen graphs without dataset-specific retraining or fine-tuning. To improve cross-domain generalizability, existing methods primarily characterize domain-level shifts in attributes and structure, while overlooking entity-level shifts that more directly govern anomaly detection. To address this limitation, we reframe cross-domain shift from a role-and-normality perspective through two entity-level dimensions: entity role shift and normality manifold shift, which respectively govern the contextual priors and normality references underlying anomaly detection. Guided by this perspective, we propose Generalist GAD with Role-Prior And Normality-Reference Debiasing (GRAND), a backbone-agnostic framework that unifies source-domain debiasing and target-domain calibration. To improve cross-domain generalization, GRAND introduces Entity Role-Invariant Learning and Normality Manifold-Invariant Learning to mitigate role-prior and normality-reference biases in pretrained anomaly knowledge, respectively. Furthermore, when a few labeled normal nodes are available, Few-Shot Domain Shift Calibration estimates the target-domain normality shift and calibrates the prototype manifold without updating the pretrained model parameters. Extensive experiments on eight real-world datasets demonstrate that GRAND not only significantly outperforms competing methods, but also consistently improves the cross-domain generalizability of existing generalist GAD backbones when integrated with them.

## 5. Caerus: Data-Plane Localized Failure Recovery for LEO Satellite Traffic Engineering

- Authors: Kun Zhang, Jingyi Qian, Lin Shang, Jin Zhao, Yue Gao, Kun Qiu
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: APAC 2026
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16766v1

The rapid deployment of low Earth orbit (LEO) satellite constellations has established high-throughput space-based networking as a core objective of 6G evolution. However, frequent inter-satellite link (ISL) disruptions pose significant challenges for traffic engineering (TE): link failures invalidate pre-configured path allocations and demand fast recovery to prevent performance degradation. Existing approaches lack dedicated failure-handling mechanisms and typically rely on end-to-end path reallocation, which incurs substantial control overhead and secondary congestion. To address these limitations, we propose Caerus, a TE framework featuring a localized fast failure recovery mechanism based on pre-computed local backup paths. Caerus leverages the regular structure of satellite topologies to enable autonomous data-plane rerouting without controller intervention, preserving path continuity and allowing learning-based TE models to be reused without retraining. Experimental results demonstrate that Caerus achieves demand satisfaction rates comparable to linear programming while maintaining low computational overhead. Compared to state-of-the-art centralized TE algorithms, Caerus reduces failure-induced congestion by 34.8% to 53.7% across medium to large-scale constellations. In a mega-constellation of 1,584 satellites, our localized rerouting satisfies 8.9% to 41.0% more traffic demand than traditional end-to-end rerouting under failure rates of 3% to 10%.

## 6. Aqua: A Linear-Time Fast Reroute Framework for Satellite Networks

- Authors: Chiyi Lin, Jifeng Jin, Cheng Zou, Wenhao Liu, Jin Zhao, Yue Gao, Kun Qiu
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: IEEE Satellite 2026
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16756v1

Large-scale low Earth orbit (LEO) satellite networks require fast rerouting to maintain reliable communication under inter-satellite link (ISL) failures. Efficient recovery path computation remains challenging, as conventional shortest path algorithms incur high query latency and backup path methods require expensive initialization. We propose Aqua, a fast reroute framework that uses the Phase-Based Fast Rerouting (PB-FRR) algorithm to compute recovery paths in O(N) time. PB-FRR exploits satellite phase information to precompute routing costs and reconstruct recovery paths using stored predecessors. Experiments across seven constellations under different failure ratios show a mean relative error (MRE) averaging 4.89% relative to Dijkstra's shortest paths. The mean precomputation and query times for each constellation remain below 15 ms and 2.31 ms, respectively. Compared with Dijkstra, Aqua reduces the average query time by a factor of 79.30.

## 7. OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation

- Authors: Keqi Zhu, Zhengyao Wang, Zixuan Li, Chenhan Xiong, Haoyang Li, Liyun Yan, Yizhi Chen, Zhanxiang Cao, Yue Gao
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16075v1

Whole-body controllers keep humanoids balanced, but adapting them to precision manipulation typically requires retraining. Retraining lower bodies or learning task-specific residuals is costly and range-limited, whereas directly overriding arm joints alters encoder feedback to the base policy and triggers arm-body conflict. We present OnCue, a deployment-time method that reuses a fixed whole-body policy alongside an independent arm controller and optional torso support. OnCue predicts the command-induced joint motion with a causal joint-response model and subtracts it from measured joint positions and velocities, leaving physical IMU feedback untouched. To catch unstable response times before deployment, we also introduce a local stability screen. Without retraining the base policy, OnCue enables a physical humanoid to pocket 18 of 24 long cut shots using only onboard sensing; across three additional simulated tasks, it completes every trial reliably where naive overriding routinely fails and matches lower-body retraining on drawing. These results enable practical policy reuse for precision tasks.

## 8. Hölder estimates for complex Monge--Ampère equations with $L^p$ densities on Kähler manifolds

- Authors: Yuxuan Hu, Bin Zhou
- Source hits: arxiv
- Matched researchers: Yuxuan Hu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.17031v1

We show that $\frac{2}{np^*}$ is the supremum of the exponents for which a uniform global Hölder estimate holds for solutions of the complex Monge--Ampère equation with $L^p$ density on compact Kähler manifolds of complex dimension $n\geq 2$, where $p>1$ and $p^*=\frac{p}{p-1}$. To prove the estimate, we approximate the potential by the twisted Kähler--Ricci flow and combine a short-time trace estimate with spatial interpolation.

## 9. ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience

- Authors: Heng Lu, Gang Liu, Hengtao Wu, Yuxuan Hu, Guoli Ye, Bo Ren, Xie Chen, Jian Xue, Huaming Wang, Jinyu Li
- Source hits: arxiv
- Matched researchers: Yuxuan Hu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-10
- Article: http://arxiv.org/abs/2612.16090v1

Language agents are expected to adapt to local procedures by reusing recorded experience instead of being retrained. When such an agent errs, end-to-end scores cannot tell whether it lacked the right experience or failed to use it. We study the second case: given relevant experience, does a model take the action it implies? Experience often records cases rather than rules, so the model must infer the rule and judge whether it applies. ExperienceReaderBench (ERB) contains 384 pairs of situations from 128 fictional teams that differ in one detail, such as who sent a request, and need different actions under a local rule; without memory, no run solves more than 4.2% of pairs. Giving the same rules as cases, explicit rules, principles or summaries to fourteen models, we find that following a rule does not imply inferring it: GPT-5.2 solves 78.9% of pairs given the rule but 34.6% given the cases (32.3% at its highest reasoning effort), and models that follow rules equally well differ by up to 38 points with facts and principles. With the relevant cases selected the best models solve over 90%, but none exceeds 82.6% with team-wide principles or 65.6% with a team summary, and labeling a rule as verified policy rather than experience changes accuracy by up to 20 points.
