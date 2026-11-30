# Paper Daily Reading - 2026-11-30

## 1. Graph Stochastic Jump-Diffusion Equation for Uncertainty Estimation on Dynamic Graphs

- Authors: Xixun Lin, Zhiheng Zhou, Yanan Cao, Chuan Zhou, Sun Nan, Ge Zhang, Xiangyu Zhao, Peng Zhang, Peilin Zhao, Shirui Pan, Philip S. Yu
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-27
- DOI: https://doi.org/10.1109/tpami.2026.3758207
- Categories: Advanced Graph Neural Networks, Gaussian Processes and Bayesian Inference, Adversarial Robustness in Machine Learning
- Relevance: 3.0923531727254883
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3758207
- PDF: Unavailable
- Local PDF: Not downloaded

Dynamic graph neural networks (DGNNs) have emerged as a powerful model architecture for capturing complicated spatio-temporal interaction patterns in dynamic graphs. In recent years, a diverse range of DGNNs has been proposed, achieving remarkable success across various graph-related tasks. However, DGNNs fall short in providing reliable uncertainty estimation, which significantly hinders their practical deployment, particularly in safety-critical applications where trustworthiness is essential. Existing uncertainty estimation methods face three key challenges: capturing the temporal evolution of uncertainty, maintaining high computational efficiency, and enabling flexible modeling without strong prior assumptions. In this paper, we pro pose the Graph Stochastic Jump-Diffusion Equation (GSJDE), a fundamental framework for uncertainty estimation inspired by stochastic partial differential equations (SPDEs). By introducing a stochastic forcing term, GSJDE naturally models both aleatoric and epistemic uncertainties while avoiding expensive inference procedures. We also establish rigorous theoretical guarantees for GSJDE, including the existence and uniqueness of its solutions, as well as the convergence of its numerical approximation. Building upon this foundation, we further introduce the Graph Neural Stochastic Jump-Diffusion (GNSJD), a GNN implementation of GSJDE that comprises three modules: drift, stochastic forcing, and jump networks, designed to model the propagation and evolution of predictive uncertainty among nodes over both time and space simultaneously. Extensive experiments and analyses demonstrate that GNSJD effectively tackles the aforementioned challenges and surpasses strong existing baselines in a series of tasks where uncertainty plays a crucial role.

## 2. EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture

- Authors: Seunghee Han, Yeonghun Kang, Taeun Bae, Junho Kim, Younghun Kim, Varinia Bernales, Alán Aspuru‐Guzik, Jihan Kim
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-11-28
- DOI: https://doi.org/10.1038/s41467-026-79640-0
- Categories: Machine Learning in Materials Science, Metal-Organic Frameworks: Synthesis and Applications, Computational Drug Discovery Methods
- Relevance: 2.8975335579942274
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79640-0
- PDF: Unavailable
- Local PDF: Not downloaded

Designing materials with targeted properties remains challenging due to the vast chemical space and scarce property-labeled data. While generative models offer a promising approach to inverse design, most approaches require large datasets and retraining for each target property. Here, we introduce EGMOF, a hybrid diffusion-transformer framework based on a modular, descriptor-mediated workflow. EGMOF decomposes inverse design into two steps: (1) a one-dimensional diffusion model (Prop2Desc) that maps desired properties to chemically meaningful descriptors, followed by (2) a transformer model (Desc2MOF) that generates structures from them. This modular design reduces retraining and maintains high accuracy under small-data conditions. On a hydrogen uptake dataset, EGMOF achieved over 94% structure validity and 90% hit rate, while remaining effective with only 1,000 training samples. EGMOF further performed conditional generation across 29 diverse property datasets, including CoREMOF, QMOF, and text-mined experimental datasets. This work presents a data-efficient approach and highlights the potential for broader materials discovery.

## 3. OmniCOCO-LC: Multi-scale Colorfulness Controllable Language-based Colorization

- Authors: Yifan Li, Shuai Yang, Jiaying Liu
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-27
- DOI: https://doi.org/10.1109/tpami.2026.3757988
- Categories: Generative Adversarial Networks and Image Synthesis, Image Enhancement Techniques, Advanced Image Processing Techniques
- Relevance: 2.59184323246058
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3757988
- PDF: Unavailable
- Local PDF: Not downloaded

Language-based image colorization seeks to convert grayscale images into color ones under text descriptions, with a wide range of applications in historical photo restoration and film industry. Current approaches predominantly rely on large language models and diffusion models to integrate language guidance into the colorization pipeline. Nevertheless, achieving precise correspondence between grayscale images and color prompts remains a formidable challenge, leading to color mismatches, overflow, and under-saturation. Moreover, existing methods pay no attention to the control of other color attributes beyond hues, including color styles, tones and saturation. In this work, we present a novel coarse-to-fine framework to achieve Omnidirectional COlorfulness COntrollable Language-based Colorization (OmniCOCO-LC), which enables flexible and comprehensive control over versatile color characteristics, such as color diversity, warm or cool tones, and vibrant or plain saturations. We incorporate a coarse-to-fine framework with a welldefined coarse-level colorization model, which robustly strengthens image-text correspondence and mitigates color overflows. Besides, we propose a multi-level conditioning architecture that integrates both low-level and high-level features, enabling accurate semantic-aware colorization while mitigating color overflow. For fine-grained details preservation, we introduce a specific degraded data synthesis pipeline and a color details correction module (CDC) based on deformable convolution. Most importantly, OmniCOCO-LC incorporates a hierarchical colorfulness control mechanism, catering diverse aesthetic requirements holistically. Extensive experiments demonstrate that our method surpasses state-of-the-art image colorization methods in terms of accuracy, realism, and comprehensive controllability.

## 4. DEEMO-R1: De-identity Multimodal Emotion Recognition and Reasoning with Reinforcement Learning

- Authors: Deng Li, Bohao Xing, Xin Liu, Xiaolan Fu, Xiang Su, Guoying Zhao, Heikki K¨alvi¨ainen
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-11-27
- DOI: https://doi.org/10.1109/tpami.2026.3758221
- Categories: Emotion and Mood Recognition, Multimodal Machine Learning Applications, Sentiment Analysis and Opinion Mining
- Relevance: 2.553064166415673
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3758221
- PDF: Unavailable
- Local PDF: Not downloaded

Privacy-preserving affective computing requires models to recognize and explain human emotions from de identified visual, acoustic, and textual inputs. Our prior work introduced De-identity Multimodal Emotion Recognition and Reasoning (D-MERR) and the DEEMO dataset. In this pa per, we show that Supervised Fine-Tuning (SFT) is insufficient for D-MERR: the predictions and reasoning of SFT trained Multimodal Large Language Models (MLLMs) remain weakly grounded in identity-free evidence, such as Non-Facial Body Language (NFBL). Reinforcement Learning with Verifiable Rewards (RLVR) can optimize beyond imitation, but existing reward designs remain inadequate: 1) vanilla accuracy rewards supervise only the final emotion label and can cause answer reasoning inconsistency; 2) category-level alignment rewards provide only coarse evidence supervision and can overlook event level NFBL mismatches. Therefore, we propose DEEMO-R1, a two-stage reward-driven framework that applies Group Relative Policy Optimization (GRPO) with two new verifiable rewards after an SFT cold start: 1) an answer-reasoning consistency reward that couples the polarity stated in the reasoning with the final prediction; and 2) an event-level NFBL alignment reward that matches the body-language cues cited in the reasoning to annotated NFBL events in class, count, and order. For reward driven training, we construct DEEMO-RL, a subset of 2,956 new clips annotated with emotion labels and NFBL events, extending DEEMO into DEEMO+. On DEEMO+, DEEMO-R1 improves recognition accuracy from 76.43% to 87.50% and average Clue Overlap from 6.02/10 to 6.64/10 over the SFT baseline, and reduces the answer-reasoning decoupling rate from 30.41% under a vanilla accuracy reward to 2.39%. The code and dataset will be publicly released.
