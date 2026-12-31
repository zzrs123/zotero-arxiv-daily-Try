# Researcher Tracking - 2026-12-31 (daily)

Total new tracked papers: 3
Highlighted papers: 3

## 1. Physical-Prior-Guided Camera-Sonar Fusion for Underwater Metric Depth Estimation

- Authors: Hang Xu, Chen Long, Bing Wang, Zhen Dong
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-30
- Article: http://arxiv.org/abs/2612.48226v1

Cameras and forward-looking sonars provide complementary information for underwater 3D perception, with cameras capturing rich visual structure and sonars providing accurate range measurements. However, the inherent elevation ambiguity of forward-looking sonar makes it challenging to integrate acoustic range measurements with visual structure for accurate scene geometry recovery. To address this issue, we propose the Slope Prior Adjustment (SPA) framework. Unlike existing data-driven approaches, SPA achieves accurate cross-modal fusion by constructing physical priors. Our key observation is that acoustic echo intensity carries information about local surface structure. On this basis, we first derive the Slope prior from the sonar imaging model to recover coarse scene geometry. Subsequently, we design a vision-guided refinement network that utilizes the structural information provided by images to adaptively refine the 3D scene geometry. Experimental results on the benchmark dataset demonstrate that SPA reduces depth RMSE by 40.9 percent compared with the existing baseline, while recovering 3D surfaces with higher geometric fidelity. Further evaluations on unseen scenes and different sensor configurations demonstrate the ability of SPA to generalize, with an 85.4 percent reduction in median absolute range error in a real-world zero-shot test. The code will be made publicly available at https://github.com/WHU-USI3DV/SPA.

## 2. Self-Localization and Relative Obstacle Pose Estimation During Underwater Supermaneuvers

- Authors: Chuanjing Hu, Hang Xu, Likang Song, Song Xia, Dixia Fan
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-30
- Article: http://arxiv.org/abs/2612.48138v1

During underwater supermaneuvers, rapid turns can carry mapped landmarks out of view as similar obstacles overlap. An identity switch can then mimic camera motion. Our stereo-inertial system estimates the robot's pose in the map and the body-relative poses of unmarked rings of unknown size and location. Turn-Aware Localization (TAL) predicts gaps in feature coverage, refines the camera projection model online, and uses visual-inertial tilt at exposure to constrain map alignment when landmarks reappear. We train two recurrent policies by reinforcement learning. In Ring Association and Invariance-based Size Estimation (RAISE), the first policy assigns stereo observations to rings or defers ambiguous matches. Self-supervised regression uses each ring's constant diameter to correct view-dependent fitting bias. Consistency-Aware Motion Sharing (CAMS) jointly estimates camera motion from stationary rings over two time windows. Between stereo fits, the second policy selects a motion estimate using observation quality and inter-ring consistency. Across 113 underwater towing trials, TAL reduced median position root-mean-square error from 9.17 cm with initially aligned OpenVINS to 6.04 cm. RAISE correctly resolved all 792 decisions with known identities (691 matches and 101 waits). On 50 separately evaluated sequences, RAISE reduced mean absolute opening-diameter error from 1.972 cm with contour fitting to 0.648 cm. In dual-ring replay, CAMS reduced the 99th percentile of ring-center error by 44.1 percent relative to independent compensation. Compared with holding the last stereo fit, full compensation reduced the 95th percentile by 76.1 percent.

## 3. Bio-MATR: Rhythm-Aware Spectral Encoding and Sensitivity-Guided Reconstruction for EEG Representation Learning

- Authors: Xinyuan Hu, Liang Zhang, Han Zhang, Bingxue Du, Bei Zhu, Xuehao Gao, Tao Wei, Shijie Zhao, Junwei Han
- Source hits: arxiv
- Matched researchers: Junwei Han
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-29
- Article: http://arxiv.org/abs/2612.46472v1

Electroencephalography abnormalities can manifest as transient waveform changes or sustained rhythmic alterations, requiring representations that capture both temporal morphology and spectral structure. Auxiliary reconstruction can help preserve this information, but pointwise errors do not distinguish perturbations according to their effects on temporal and spectral statistics. We propose Bio-MATR, a Bio-rhythmic Masked Attention and Temporal Reconstruction framework that uses an asymmetric architecture to couple rhythm-aware spectral encoding with auxiliary temporal reconstruction. Rhythmic Spectral Attention models channel dependencies within neurophysiological frequency bands, while multi-scale residual pathways and Temporal Convolutional Attention preserve and reconstruct waveform details. We introduce a Time--Frequency Consistency objective that combines spectral reconstruction with sensitivity-guided error penalization. The gradients of temporal and spectral dispersion define a subspace in which reconstruction errors receive additional penalties. A local analysis characterizes the resulting control over changes in the time--frequency uncertainty product. On binary epileptiform-event classification with TUEV and classification of Alzheimer's disease and related dementias with APAVA and ADFTD, Bio-MATR achieves macro-F1 scores of 92.51%, 84.27%, and 50.91%, exceeding the strongest evaluated baselines by 1.11, 2.34, and 1.75 percentage points, respectively. These results support sensitivity-guided auxiliary reconstruction for EEG classification across heterogeneous abnormality patterns.
