# Paper Daily Reading - 2026-12-27

## 1. Learning Action Manifold With Multi-View Latent Priors for Robotic Manipulation

- Authors: Junjin Xiao, Dongyang Li, Yandan Yang, Shuang Zeng, Tong Lin, Xinyuan Chang, Feng Xiong, Mu Xu, Xing Wei, Zhiheng Ma, Qing Zhang, Wei-Shi Zheng
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-24
- DOI: https://doi.org/10.1109/tpami.2026.3767665
- Categories: Robot Manipulation and Learning, Multimodal Machine Learning Applications, Reinforcement Learning in Robotics
- Relevance: 2.7269848303706508
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3767665
- PDF: https://arxiv.org/pdf/2605.11832
- Local PDF: pdf/2026-12-27_01_Learning Action Manifold With Multi-View Latent Priors for Robotic Manipulation.pdf

This paper addresses the challenges of spatial perception and manipulation in Vision-Language-Action (VLA) models within complex environments. While recent works have attempted to enhance VLA perception by injecting or distilling features from 3D foundation models, they achieve only limited improvement in spatial understanding, as their geometric predictions remain biased by the inherent depth ambiguity of monocular input. Furthermore, existing action generation methods rely on indirect paradigms that predict high-dimensional noise or velocity. Regressing these unstructured targets imposes a significant optimization burden, which intensifies as the action dimensionality increases, thereby hindering efficient learning of complex robotic policies. To address these issues, we present a VLA framework with the following two designs. First, to mitigate geometric uncertainty under monocular input, we leverage a pre-trained multi-view diffusion model to synthesize novel views in latent space, providing complementary scene context from multiple viewpoints. To effectively integrate these multi-view latent priors, we present Geometry-Guided Gated Transformer ($\rm{G}^{3}~\rm{T}$), which aligns multi-view latent features under the guidance of a monocular 3D geometric prior and selectively aggregates informative views while suppressing noise from occluded regions via an adaptive gating mechanism. Second, motivated by the structured nature of feasible robot actions, we propose Action Manifold Learning (AML), which shifts the prediction target directly to actions rather than noise or velocity. This direct action parameterization aligns the model output with executable actions, thereby achieving more efficient action prediction. Extensive evaluations on LIBERO, LIBERO-Plus, RoboTwin 2.0, and real-world robot experiments demonstrate that our method outperforms state-of-the-art baselines in both success rate and robustness. Our project page is available at https://junjxiao.github.io/Multi-view-VLA.github.io/.

## 2. BeyondFusion: Self-Aligned Latent Diffusion for Calibration-Free Infrared Super-Resolution and Infrared-Visible Fusion

- Authors: Minchong Chen, Xiaoyun Yuan, Minyu Cao, Jianing Zhang, Jun Zhang, Shuyang Liu, Xiaokang Yang
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1109/tpami.2026.3766066
- Categories: Advanced Image Fusion Techniques, Advanced Image Processing Techniques, Image Enhancement Techniques
- Relevance: 2.600773497658586
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3766066
- PDF: https://arxiv.org/pdf/2607.24110
- Local PDF: pdf/2026-12-27_02_BeyondFusion_ Self-Aligned Latent Diffusion for Calibration-Free Infrared Super-Resolution and Infrared-Visible Fusion.pdf

Mobile infrared-visible imaging typically pairs a compact infrared sensor with a high-resolution visible camera for complementary perception. However, cross-sensor misalignment caused by different optics, viewpoints, fields of view, and exposure timings hinders practical deployment. In this paper, we propose BeyondFusion, a unified latent diffusion framework for calibration-free visible-guided infrared super-resolution and infrared-visible fusion tasks. The proposed framework supports both task-specific training and joint training where two tasks are optimized and executed as two readouts of the same generative process. Instead of relying on explicit registration or geometric warping, BeyondFusion introduces a cross-modal self-aligning (CMSA) module into the denoising U-Net. CMSA reorganizes infrared and visible latent tokens into a shared attention space to learn content-adaptive cross-modal correspondence during the denoising process. Together with misalignment augmentation module, the model is facilitated to exploit visible structural and semantic cues while preserving thermal consistency, enabling high-frequency infrared reconstruction and informative fused-image generation under uncalibrated conditions. Extensive experiments on public benchmarks and a mobile infrared-visible imaging system show strong performance across aligned inputs, low-resolution infrared observations, synthetic misalignments, and real mobile captures with unsynchronized sensors. Ablation studies, unified training analysis, and downstream pedestrian detection further validate the effectiveness of BeyondFusion for calibration-free multimodal imaging.

## 3. Generative Diffusion Modeling for Phase Recognition and Prediction in Endoscopic Submucosal Dissection

- Authors: X. Zhang, Jinnan Chen, Junyu Lu, Yaqi Wang, Kai Jin, Qian Liang, Xinyuan Wang, Tang Cao, Jinneng Wang, Chunjiang Gu, Weili Shi, Pengfei Wang, Haihui Zhang, Xiaolu Lin, Wei Li, Yiming Song, Zeyu Li, Liuyi Yang, Yang Ding, Bing Wang, Huiyu Zhou, Qingwei Zhang, Xiaobo Li, Dahong Qian
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-20
- DOI: https://doi.org/10.1002/advs.79377
- Categories: Surgical Simulation and Training, Multimodal Machine Learning Applications, AI in cancer detection
- Relevance: 2.580456341655579
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79377
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79377
- Local PDF: Not downloaded

While endoscopic submucosal dissection (ESD) is the standard treatment for early gastrointestinal neoplasms, its steep learning curve and technical complexity increase the risk of intraoperative complications. Current intelligent endoscopic systems mainly focus on surgical phase recognition (SPR), which recognizes the present procedural state but provides limited forward-looking support. To address this gap, we present ESDFusion, a unified diffusion framework for simultaneous SPR and long-horizon surgical phase prediction (SPP) in ESD. By coupling current-phase supervision with a diffusion-based temporal masking mechanism, ESDFusion effectively captures the inherent stochasticity and complex multi-step dynamics of fine-grained ESD workflows. We trained and extensively validated the model on a large-scale, multicenter cohort of 1413 surgical videos across diverse imaging systems. ESDFusion achieved 88.37% recognition accuracy and maintained a Mean over Classes (MoC) of 51.52% at the longest evaluated prediction horizon. Exploratory analyses showed preliminary cross-procedure transfer under a shared label taxonomy and numerically competitive long-horizon forecasting versus participating clinicians, with no statistically significant difference detected. Prospective online evaluation across five ESD procedures further confirmed real-time feasibility. Ablation studies verified the individual contributions of recognition supervision, temporal masking, and diffusion decoding. These results demonstrate that ESDFusion provides a robust computational foundation for future cognitive endoscopic systems.

## 4. Attraction Basin‐Based Consistency Generative Model Redefines Chemical Space Exploration in Target‐Specific Drug Discovery

- Authors: Mingyang Wang, Xinyang Li, Jike Wang, Odin Zhang, Shuai Li, Xiaorui Wang, Zhenxing Wu, Xujun Zhang, Chao Shen, Yu Kang, Peichen Pan, Chang‐Yu Hsieh, Xuli Meng, Tingjun Hou
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-25
- DOI: https://doi.org/10.1002/advs.79466
- Categories: Computational Drug Discovery Methods, Machine Learning in Materials Science, Synthesis and Characterization of Heterocyclic Compounds
- Relevance: 2.5101211682557483
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79466
- PDF: Unavailable
- Local PDF: Not downloaded

Generative AI has shown great promise in drug design, yet most current models follow path‐dependent, stepwise generation trajectories that do not reflect the leap‐like logic of medicinal chemists, who often transform diverse intermediates directly into active molecules. To bridge this gap, we developed ABCD (Attraction basin Consistency Design), a novel framework that reformulates molecular generation as a many‐to‐one consistency mapping from chemically meaningful intermediate states to optimized ligands under protein pocket constraints. ABCD constructs an attraction basin comprising local analogs, scaffold variants, pharmacophore‐retained structures, reaction‐derived precursors, and geometry‐perturbed conformations, then learns a conditional consistency operator to map these states toward target‐active compounds. Extensive evaluations illustrate that ABCD generates molecules with superior drug‐likeness, synthetic accessibility, ligand efficiency, and computational efficiency compared to autoregressive, diffusion, flow, and walk‐jump baselines. It also achieves broader chemical space coverage, higher virtual screening retention rates, and better target generalization across diverse protein families. In a real‐world application to PAK4 inhibitor design, ABCD‐guided synthesis and biological validation identified CP22, a potent benzimidazole‐based PAK4 inhibitor (IC 50 = 17.32 n m) with confirmed target engagement and antitumor efficacy in endometrial cancer models. ABCD offers a chemically interpretable, experimentally viable paradigm that aligns generative modeling with practical medicinal chemistry workflows.

## 5. SimMOF: AI agent for automated MOF simulations

- Authors: Jaewoong Lee, Taeun Bae, Jihan Kim
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1038/s41467-026-80768-2
- Categories: Metal-Organic Frameworks: Synthesis and Applications, Machine Learning in Materials Science, Scientific Computing and Data Management
- Relevance: 2.4511119279020854
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80768-2
- PDF: https://www.nature.com/articles/s41467-026-80768-2_reference.pdf
- Local PDF: Not downloaded

Metal-organic frameworks (MOFs) offer a vast design space, and as such, computational simulations play a critical role in predicting their structural and physicochemical properties. However, MOF simulations remain difficult to access because reliable analyses require expert decisions for workflow construction, parameter selection, tool interoperability, and the preparation of computation-ready structures. Here, we introduce SimMOF, a large language model-based multi-agent framework that automates end-to-end MOF simulation workflows from natural-language queries. SimMOF translates user requests into dependency-aware plans, generates runnable inputs, orchestrates multiple agents to execute simulations, and summarizes results with analysis aligned to the user query. Through representative case studies, we show that SimMOF enables adaptive and cognitively autonomous workflows that reflect the iterative and decision-driven behavior of human researchers and as such provides a scalable foundation for data-driven MOF research.

## 6. Fast-CogNav: Efficient Cognitive Process Modeling for Object Goal Navigation with LLMs

- Authors: Yihan Cao, Jiazhao Zhang, Zhinan Yu, Wengang Fan, Renjiao Yi, Chenyang Zhu, Kai Xu
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1109/tpami.2026.3766260
- Categories: Reinforcement Learning in Robotics, Spatial Cognition and Navigation, Robot Manipulation and Learning
- Relevance: 2.272241316560507
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3766260
- PDF: https://arxiv.org/pdf/2612.38771
- Local PDF: pdf/2026-12-27_06_Fast-CogNav_ Efficient Cognitive Process Modeling for Object Goal Navigation with LLMs.pdf

Object goal navigation (ObjectNav) is a fundamental task in embodied AI, requiring an agent to locate a target object in previously unseen environments. This task is particularly challenging because it requires both perceptual and cognitive processes, including object recognition and decision-making. While substantial advancements in perception have been driven by the rapid development of visual foundation models, progress on the cognitive aspect remains constrained, primarily limited to either implicit learning through simulator rollouts or explicit reliance on predefined heuristic rules. Furthermore, in addition to navigational accuracy, efficiency is of paramount importance in real-world scenarios. The prevailing emphasis on success rates in existing algorithms often comes at the expense of real-time per formance, leaving computational latency unaddressed. Inspired by neuroscientific findings demonstrating that humans maintain and dynamically update fine-grained cognitive states during object search tasks in novel environments, we present Fast CogNav, an efficiency-oriented extension of CogNav that retains its five-state cognitive formulation while improving perception, graph construction, and planning. First, BoxDet combines the geometric box generation and multi-view fusion pipeline of BoxFusion with Set-of-Box prompting and asynchronous local vision-language recognition. Second, residual cognitive planning organizes decision context around scene changes and recent navigation history, while confidence-driven landmark selection avoids additional LLM queries for unambiguous decisions. Third, geometry-grounded relation reasoning reuses fused object se mantics and 3D geometry to reduce repeated visual inference, and reduced-frequency scene-graph updating further lowers processing cost. Fast-CogNav achieves 77.3% SR and 38.9% SPL on HM3D, with competitive results on MP3D and RoboTHOR. Under our evaluation setup, it reduces the average processing time from 3.03 s to 0.81 s per navigation step relative to CogNav, corresponding to a 3.74× speedup. Experiments on two physical robots further demonstrate its practical applicability.

## 7. The REFLEX system enables in vivo identification of perivascular angiogenic monocytes/macrophages in the heart

- Authors: Tatsuyuki Sato, Takayuki Isagawa, Toshinaru Kawakami, Sosuke Hosokawa, Masamichi T. Ito, Satoshi Kodera, Daigo Sawaki, Shigeru Sato, Yu Nakagama, Kazutoshi Ono, Ariunbold Chuluun-Erdene, Thuc Toan Pham, Ryohei Tanaka, Atsumasa Kurozumi, Hiroaki Semba, Masaki Wake, Shun Minatsuki, Yasutomi Higashikuni, Norio Suzuki, Masataka Asagiri, Hiroshi Harada, Christian Stockmann, Yasushi Hirota, Yasutoshi Kido, Yoshiaki Kubota, Takahide Kohro, Takahiro Kuchimaru, Ichiro Manabe, Issei Komuro, Norihiko Takeda
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1038/s41467-026-79975-8
- Categories: Angiogenesis and VEGF in Cancer, Cardiac Fibrosis and Remodeling, Single-cell and spatial transcriptomics
- Relevance: 2.1441216936076795
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79975-8
- PDF: https://www.nature.com/articles/s41467-026-79975-8.pdf
- Local PDF: Not downloaded

Direct identification of physically interacting cells in vivo remains challenging because conventional interactome analyses infer signaling partners from transcriptomes without revealing direct cellular contacts. In pressure-overload-induced cardiac remodeling, VEGF-A is essential for the maintenance of vascular integrity and cardiac function. However, the cellular sources and mechanisms of its delivery to endothelial cells remain unclear. Here, we developed a genetically encoded platform combining REFLEX mice with HUNTERuni-seq to identify and transcriptionally profile cells physically interacting with vascular endothelial cells. This approach identified Vegfa-positive monocytes/macrophages, which we named perivascular angiogenic monocytes/macrophages (PVAMs). Despite their small contribution to cardiac VEGF-A, loss of PVAM-derived VEGF-A impaired angiogenesis and systolic function during pressure overload. Direct contact between PVAMs and endothelial cells was critical for VEGF-A delivery to the latter. Conventional interactome analysis predicted that cardiomyocytes were the dominant sources of VEGF-A, but cardiomyocyte Vegfa deletion did not affect capillary density or systolic function in a model of heart failure. These results suggest that VEGF-A signaling relies not simply on free diffusion but on cellular proximity and physical contact between PVAMs and endothelial cells. REFLEX and HUNTERuni-seq provide a versatile platform for uncovering biologically critical cell-to-cell interactions and gaining insight into intercellular communication in pathological contexts.

## 8. A human fetal female reproductive tract atlas reveals central roles of mesenchymal signaling during organogenesis

- Authors: Wenqi Lv, Ya Ping Zhang, Han Xie, Jiaqi Dong, Xuan Chen, Xiaoying He, Qingjing Sheng, Yi Liu, Xiao‐Ou Zhang, Yuanhui Jia, Hao Ying
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1038/s41467-026-80306-0
- Categories: Single-cell and spatial transcriptomics, Developmental Biology and Gene Regulation, Reproductive Biology and Fertility
- Relevance: 2.102641322923505
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80306-0
- PDF: https://www.nature.com/articles/s41467-026-80306-0_reference.pdf
- Local PDF: Not downloaded

The human female reproductive tract (FRT) develops from the Müllerian ducts, which emerge around 5 post-conception weeks (PCW), and completes initial morphogenesis within months. Here, we establish a single-cell and spatial transcriptomic atlas of the human fetal FRT spanning 8–21 PCW. Mesenchymal stromal cells (MSCs) serve as structural scaffolds and signaling hubs during organogenesis. We resolve MSCs into distinct subpopulations, including proliferative populations with progenitor-like features. Trajectory inference reveals a transcriptional continuum consistent with progressive differentiation toward mesenchymal and smooth muscle states. Integrated analyses identify signaling niches and tissue zone-specific candidate interactions involving NRG1/3, WNT4, BMP4 and NCAM1 across epithelial–mesenchymal and smooth muscle–mesenchymal neighborhoods. These signaling patterns may contribute to ductal morphogenesis, luminal patterning and muscularization. Together, our atlas maps spatiotemporal gene expression and putative cell–cell interactions during fetal FRT development, providing a resource for understanding reproductive tract organogenesis and the developmental context of reproductive disorders.

## 9. Single-cell transcriptomics reveals distinct corticosterone-induced changes in cortical glia and excitatory neurons in mice

- Authors: Sofia Onorato, Xiaowen Wang, Masaki Nagao, Kalliopi Koutroutsiou, Ilayda Dilara Pusat, Xian Xin, Marko Rosenholm, Pia Weikop, Maiken Nedergaard, Albin Sandelin, Konstantin V. Khodosevich, Hajime Hirase
- Source: openalex
- Venue type: journal
- Journal: Communications Biology
- Publication status: published
- Publication date: 2026-12-21
- DOI: https://doi.org/10.1038/s42003-026-11666-y
- Categories: Stress Responses and Cortisol, Single-cell and spatial transcriptomics, Treatment of Major Depression
- Relevance: 2.0386160393131725
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s42003-026-11666-y
- PDF: https://www.nature.com/articles/s42003-026-11666-y_reference.pdf
- Local PDF: Not downloaded

Major depressive disorder (MDD) is associated with widespread metabolic and circuit abnormalities, including altered excitability and connectivity in the cortex. Chronic corticosterone (CORT) administration in rodents is a widely used stress-based model that exhibits behaviors associated with key aspects of depressive phenotypes. Perceptual information processing has been associated with neuronal oscillatory activity at the gamma frequency range (30–100 Hz) in the visual cortex, while gamma oscillations are disrupted in MDD. Prolonged sensory stimulation within the same range (40 Hz), termed GENUS (Gamma Entrainment Using Sensory stimulation) has been postulated to activate brain and have mitigating effects in brain diseases. Here, we performed single-nucleus RNA sequencing to characterize transcriptional alterations induced by chronic CORT exposure in the mouse visual cortex. We identified substantial cell-type–specific changes, with excitatory neurons, oligodendrocytes, microglia, and oligodendrocyte precursor cells (OPCs) showing profound generic and cell-type-dependent transcriptional responses, but only modest changes in GABAergic neurons. We additionally assessed whether chronic visual GENUS treatment, which robustly entrains visual cortical activity, modulates these CORT-induced changes. Our findings reveal distinct cellular targets of chronic stress, whereas the transcriptomic effects of GENUS were marginal under the specific stimulation conditions tested here with the CORT model.

## 10. Reconciling safety and utility in scientific question answering with large language models

- Authors: Yiyi Zhang, Xingyu Chen, Kexin Chen, Yuyang Du, Xilin Dang, Pheng‐Ann Heng
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1038/s41467-026-80200-9
- Categories: Ethics and Social Impacts of AI, Topic Modeling, Adversarial Robustness in Machine Learning
- Relevance: 2.025946246478543
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-80200-9
- PDF: https://www.nature.com/articles/s41467-026-80200-9_reference.pdf
- Local PDF: Not downloaded

Recent advances in large language models (LLMs) have enabled them to answer increasingly specialized scientific questions, but the same capabilities may also facilitate harmful applications and raise ethical concerns. The responsible deployment of LLMs therefore requires mitigating foreseeable risks while preserving scientific utility. However, the trade-off between safety and utility for LLMs remains largely underexplored. Here, using chemistry as a high-stakes test case, we show that these objectives can be jointly addressed through our alignment framework, LibraAlign. Specifically, we develop LibraChemQA, a chemistry question-answering resource containing both innocuous and risk-sensitive requests, and use it to align an LLM to provide useful answers when appropriate while declining risky requests. The aligned model achieves a stronger balance between safety and scientific utility than several leading LLMs. We further find that final-answer evaluation alone may overlook safety risks: a model can ultimately refuse a risky request while revealing actionable procedural information in its reasoning. These findings highlight the need to assess both final responses and intermediate reasoning when developing safe and useful scientific LLMs.

## 11. Sodium Alginate/Oxidized Bacterial Cellulose Hydrogel‐Enabled Delivery of ICI‐Responsive IRF8 + ADGRG1 + CD8 + T Cells Enhances Antitumor Immunity

- Authors: Lin Gao, Jiazheng Li, Xiuwen Guo, Yaping Xu, Ningning Zhu, Lin Shi, Tao Li, Bin Jin
- Source: openalex
- Venue type: journal
- Journal: Advanced Science
- Publication status: published
- Publication date: 2026-12-20
- DOI: https://doi.org/10.1002/advs.79376
- Categories: Cancer Immunotherapy and Biomarkers, Immunotherapy and Immune Responses, CAR-T cell therapy research
- Relevance: 2.0217210362258276
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1002/advs.79376
- PDF: https://onlinelibrary.wiley.com/doi/pdfdirect/10.1002/advs.79376
- Local PDF: Not downloaded

Immune checkpoint inhibitors (ICIs) are limited by immunosuppressive tumor microenvironments and insufficient persistence of functional T cells. This study identifies IRF8+ ADGRG1+ CD8+ T cells as a potent ICIs-responsive antitumor subset. Single-cell RNA sequencing of mouse tumor models revealed selective expansion of this subset after ICIs treatment, which was validated in patients across multiple cancer types receiving ICIs therapy. Adoptive transfer significantly inhibited tumor growth and metastasis compared to conventional CD8+ T cells. Mechanistically, 4-1BB was identified as a key driver of this subset, and combined 4-1BB agonism with programmed death-ligand 1 (PD-L1) blockade produced enhanced antitumor effects. To facilitate translational application, we engineered an injectable sodium alginate/oxidized bacterial cellulose (SA/OBC) composite hydrogel platform for the sustained local delivery of these cells. SA/OBC hydrogel-mediated delivery improved tumor cell killing, increased intratumoral immune infiltration, prolonged survival, and supported durable tumor-protective responses upon rechallenge, while showing favorable biodegradability and biosafety. Collectively, this work integrates immune subset discovery, costimulatory programming, and SA/OBC hydrogel-based delivery to provide a precise and effective strategy for cancer immunotherapy.

## 12. Morphological, molecular, and behavioral characterization of a ganglion-like oral nerve ring in the sea anemone Nematostella vectensis

- Authors: Ruohan Zhong, Chris W. Seidel, Anna M. L. Klompen, Matthew C. Gibson
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-22
- DOI: https://doi.org/10.1038/s41467-026-79343-6
- Categories: Marine Invertebrate Physiology and Ecology, Neuroscience and Neuropharmacology Research, Developmental Biology and Gene Regulation
- Relevance: 2.004835018747824
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79343-6
- PDF: https://www.nature.com/articles/s41467-026-79343-6.pdf
- Local PDF: Not downloaded

The emergence of centralized nervous systems reflects a major inflection point in evolution, enabling animals to integrate diverse inputs and coordinate complex behaviors. While neural centralization is typically associated with Bilateria, the sister taxon Cnidaria (jellyfish, sea anemones, and corals) possesses nerve nets that can nevertheless harbor localized neural specializations. Despite growing recognition of these specializations, an integrated understanding of their anatomical organization, molecular identity, and behavioral roles remains limited. Here, we show that the sea anemone Nematostella vectensis possesses an oral nerve ring (ONR) marked by soma-level neuronal condensations near tentacle junctions and circumferential neurites. This organization emerges during the larval-to-polyp transition and becomes more pronounced during subsequent development. Single-cell analysis reveals that ONR-associated neurons express diverse neurotransmitter receptors yet few sensory or ciliary signatures, defining a receptor-rich molecular profile with potential for input integration. Genetic disruption of an ONR-enriched GABA receptor-like subunit selectively delays swallowing initiation in a standardized feeding paradigm, supporting a role for GABA signaling in modulating swallowing onset after prey capture. Together, these findings provide anatomical, molecular, and behavioral evidence for a localized neural specialization in an anthozoan nerve net and position Nematostella as a tractable system for investigating the evolutionary origins of neural centralization.
