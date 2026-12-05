# Paper Daily Reading - 2026-12-05

## 1. VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training

- Authors: Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh, Manh Quan Tran, Hoang Hung Nguyen, Xuan Duy Ta, Quang Huy Phung, Hoang Hiep Lai, Minh Duc Truong, Ngoc Mai Thieu, Ha Dinh, Duy Tung Doan, Xuan Tuyen Dinh, Tien Dung Vu, Evan Acharya, Van Le, Rakesh Paul, Quan Tran Minh, Que Nguyen, Vu Tong, Thanh Do, Utkarsh Vaidya, Ha Nguyen, Raunak Kalani, Thuc Vu, Ngoc Hoang Nguyen, Viet Hoang Nguyen, Huyen Do, Shyamala Prayaga, Khac-Hoai Nam Bui
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.738111553791632
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05507v1
- PDF: https://arxiv.org/pdf/2612.05507v1
- Local PDF: pdf/2026-12-05_01_VAI-1.3_ Sovereign Vietnamese LLMs through Frontier-Scale Post-Training.pdf

Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM built from the pretrained Nemotron 3 Super 120B-A12B Base model. Rather than adapting an already aligned model, VAI-1.3 rebuilds an end-to-end adaptation and post-training pipeline: continual pretraining (CPT), two-stage supervised fine-tuning (SFT-8K and SFT-128K), multi-environment reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD) with GRPO-based alignment, drawing on a Vietnamese data ecosystem providing more than 80B Vietnamese token exposures across the training stages. CPT builds Vietnamese knowledge while limiting catastrophic forgetting; SFT develops instruction following, long-context, and tool-use skills; RLVR improves reasoning and task completion; and OPD transfers behaviors from stronger teachers while aligning the model to Vietnamese deployment. We subsequently recalibrate the multi-token prediction head to speed up speculative decoding. Compared with the Nemotron 3 Super instruction-tuned model, VAI-1.3 improves VMLU from 76.56 to 85.47 and Vi-Safety from 81.54 to 97.99 while retaining strong general performance, including 93.33 on AIME and 78.00 on Tau2-Airline. On our Vietnamese Legal Harness Benchmark, the final checkpoint reaches 88.78 document recall, beating the larger DeepSeek-V4-Flash (87.19) and the RLVR checkpoint (80.15), while the RLVR checkpoint achieves the best Combined F1 (66.25). These results show a practical path to frontier-scale sovereign LLMs through capability-preserving language adaptation.

## 2. Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development

- Authors: Philipp Stark, Alexandros Sopasakis, Ola Hall, Markus Grillitsch
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.LG, econ.GN
- Relevance: 2.719556491477042
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06239v1
- PDF: https://arxiv.org/pdf/2612.06239v1
- Local PDF: pdf/2026-12-05_02_Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development.pdf

Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the economic relationships among its activities. Heterogeneous data sources on mobility, production, and firm ownership provide complementary evidence about this underlying industrial structure. We therefore develop a multi-view representation-learning framework for industries that integrates these different sources into a shared latent representation. By using graph diffusion, the framework captures both direct and indirect connections between industries. Applied to Swedish industries over three decades and three classification versions, the learned representation places industries from different classification periods within a common latent space. To evaluate this operationalization of opportunity, we construct an opportunity-density measure by combining latent similarity with local industry size. Higher opportunity density is consistently associated with industry entry and startup formation and with lower industry exit. Across classification periods, a one-standard-deviation increase in opportunity density is associated with 5.3-6.2 percentage-point higher industry-entry probabilities (117-136% of baseline rates), 8.9-13.7 percentage-point lower industry-exit probabilities (145-208%), and 1.1-1.7 percentage-point higher startup-formation probabilities (131-187%). Opportunity density remains associated with these outcomes in 41 of 42 models after accounting for information contained in the individual data sources. Our machine-learning framework shows how heterogeneous data can be integrated into a common latent structure and used to operationalize regional opportunity spaces, providing a new approach to studying industrial path development.

## 3. A Token Rendering Perspective on Large Language Model Unlearning

- Authors: Hui Zhang, Wenxing Chen, Xiaojing Chen, Ming Jin, Aming Wu, Wan Jiang, Richang Hong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.718007822876478
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04837v1
- PDF: https://arxiv.org/pdf/2612.04837v1
- Local PDF: pdf/2026-12-05_03_A Token Rendering Perspective on Large Language Model Unlearning.pdf

LLM unlearning seeks to remove targeted knowledge without disrupting retained capabilities. We argue that many existing output-based methods control which predictions to suppress without explicitly parameterizing the contextual relations involved in producing them. We therefore introduce a token rendering perspective, which views autoregressive generation as a hierarchical rendering process in which contextual information is transmitted through attention-mediated token relations and progressively rendered into next-token probabilities.
  This perspective provides a common first-order characterization of several representative unlearning objectives as forms of target-token renderability control, highlighting that these objectives do not explicitly parameterize the underlying token relations.
  Based on this view, we propose \textbf{$T^3$-Unlearning}, which freezes the base LLM and explicitly tunes the renderability of token-token relations. We estimate the sensitivity of semantic relations to forget and retain rendering, attenuate forget-sensitive relations, and constrain changes to retain-sensitive ones. Specifically, we parameterize relation transmittance over semantic token clusters and share the relation-depth matrix across attention layers and heads.
  Experiments on TOFU and WMDP across multiple LLMs and forgetting ratios demonstrate that $T^3$-Unlearning achieves competitive forgetting--utility trade-offs under the evaluated settings. Code will be released upon acceptance.

## 4. CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory

- Authors: Mingchen Gao, Tianyou Bai, Zixiang Zhang, Cheng-Lin Liu, Yan-Ming Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.7135234935336188
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05197v1
- PDF: https://arxiv.org/pdf/2612.05197v1
- Local PDF: pdf/2026-12-05_04_CoPlan_ Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory.pdf

Floorplan design involves repeated discussions between users and designers as they clarify requirements and revise layouts together. We refer to this process as interactive floorplan co-design. Each revision must satisfy the latest request, preserve compatible earlier requirements, and coordinate changes to room geometry and openings. Existing methods perform well on generation and reconstruction but struggle to follow evolving instructions. To address this gap, we introduce CoPlan, a training-free large language model (LLM) workflow. Its Geometry-Semantics-Feedback Representation (GSFR) links instances, relations, and intentions to geometric checks and localized feedback, supporting relational reasoning and instance-level revisions. To reconcile evolving requirements and reuse applicable experience, Adaptive Spatial Memory (ASM) maintains active requirements, records unresolved conflicts for clarification, and consolidates validation-backed experience into conditional lessons. For floorplan evaluation, previous studies use IoU and FID to assess overlap and visual similarity, and graph edit distance (GED) to compare connectivity. These metrics do not directly evaluate requirement satisfaction or geometric validity, and connectivity agreement alone does not establish functional usability. We therefore introduce the Interactive Floorplan Co-Design (IFCD) benchmark and a reference-free evaluation framework covering these dimensions. On RPLAN and CubiCasa5K, CoPlan improves requested-edit satisfaction, retention, and functional usability over the evaluated LLM baselines. CoPlan also achieves the highest generation IoU among the evaluated LLM methods.

## 5. From Quantity to Quality: Cross-Domain Spatial-Temporal Imputation for Water Quality Data with Missing Values

- Authors: Kexin Zhang, Ruiyao Xu, Noah Rudko, Ting Liu, Chen Ma, Rebecca L. Muenich, K. Selcuk Candan, Kaize Ding
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.7086073290780326
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04786v1
- PDF: https://arxiv.org/pdf/2612.04786v1
- Local PDF: pdf/2026-12-05_05_From Quantity to Quality_ Cross-Domain Spatial-Temporal Imputation for Water Quality Data with Missing Values.pdf

Hydrological systems routinely monitor both water quantity data (e.g., daily discharge) and water quality data (e.g., nutrient concentrations) at the same set of stations. These indicators share a common spatial topology but differ in temporal dynamics and data completeness: quantity data are densely recorded, whereas quality data are sparse due to measurement difficulties or costs. This raises a key research problem: imputing sparsely observed water quality indicators (i.e., target domain) by transferring knowledge from abundant water quantity indicators (i.e., source domain). Existing spatial-temporal imputation methods are typically trained independently for each indicator, failing to explicitly leverage the shared spatial topology or adapt to target-specific temporal dynamics. We propose a cross-domain diffusion model for spatial-temporal imputation. It integrates a shared spatial graph neural network to capture spatially invariant dependencies across domains, together with domain-specific temporal transformers that model distinct temporal patterns. Knowledge transfer is further enhanced by dual-level alignment: (i) spatial structural alignment that encourages similarity between the correlation matrices of spatial nodes across domains, and (ii) frequency-domain temporal alignment that transfers shared low-frequency trends to mitigate distribution discrepancy. Experiments on three water quality indicators from one hydrological monitoring network, under both point-wise and block-wise missingness, show that our method achieves the best accuracy in most settings, with the clearest gains under block-wise missingness. Code implementation is available https://github.com/kexin-kxzhang/CAPRI.

## 6. LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors

- Authors: Ziqi Zhu, Guanghui Wang, Zhihao Lin, Hao Huang, Bing Zhu, Ziyuan Li, Yingli Liu, Zhendong Bei, Peiyang He
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.LG, cs.AI, stat.ML
- Relevance: 2.7081564645130998
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05082v1
- PDF: https://arxiv.org/pdf/2612.05082v1
- Local PDF: pdf/2026-12-05_06_LLMDP-U_ Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors.pdf

Large language models (LLMs) can adapt anomaly detection to heterogeneous time series, but recent LLM-based detectors keep the model in the scoring loop, coupling score production to repeated context construction and model inference. We introduce LLMDP-U, which uses an LLM as a detector compiler: from a statistical profile of a reference prefix and a numerical interface, it generates and validates a series-specific Python program that emits multiple continuous anomaly scores. The retained program then executes without further LLM calls, and a fixed label-free rank fusion produces the final score. Evaluated offline and transductively on TSB-AD-U Eval-350, Opus-compiled programs achieve 0.5498 Average VUS-PR, a +0.0500 gain over a no-LLM Canonical Program and the third-highest result on the leaderboard. Performance increases from Haiku to Sonnet to Opus under a shared protocol, while a matched-size exhaustive primitive bank does not reproduce the Opus gain. An audit of 1,194 programs reveals recurring profile-conditioned activity, persistence, and value-support mechanisms. Together, these results establish detector programming as a third design point between fixed numerical detectors and recurring foundation-model inference: adaptation is compiled into a persistent, inspectable artifact, while score execution remains numerical.

## 7. Large Language Models for Computational Social Science

- Authors: Fengli Xu, Chenyang Shao, Lin Chen, Qingbin Zeng, Zhilong Chen, Nicholas Sukiennik, Jingyi Wang, Chen Gao, Huandong Wang, Jianxun Lian, Qingguo Meng, Xing Xie, Yong Li, James Evans
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CY, cs.AI, cs.CL
- Relevance: 2.7074154616285795
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05848v1
- PDF: https://arxiv.org/pdf/2612.05848v1
- Local PDF: pdf/2026-12-05_07_Large Language Models for Computational Social Science.pdf

Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that audit and improve research quality. We analyze recent advances across sociology, political science, psychology, anthropology, economics, and related fields, revealing how LLMs accelerate discovery while creating new methodological paradigms. This transformation arrives as society itself becomes saturated with AI agents--making LLMs both our research tools and authentic research subjects. Yet fundamental challenges persist. LLMs struggle with causal inference, raise urgent ethical concerns about privacy and misinformation, and their ability to reproduce social complexity remains uneven and unproven. We identify critical research directions for harnessing LLMs' potential while addressing their limitations. As AI reshapes human society, understanding this transformation requires the very tools driving it--a recursive challenge that will define the future of social science.

## 8. Qure-VL: Long-Tail Automated Radiology Report Generation

- Authors: Sahil Sahil, Janhavi Prabhu, Manoj Tadepalli
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.7066569166522205
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04873v1
- PDF: https://arxiv.org/pdf/2612.04873v1
- Local PDF: pdf/2026-12-05_08_Qure-VL_ Long-Tail Automated Radiology Report Generation.pdf

Automated chest radiograph reporting requires broad finding coverage and control over missed and unsupported abnormalities. We present Qure-VL, a compact vision-language model built on Qwen3.5-2B, for reporting across more than 100 finding concepts with explicit finding-level decision control. A three-stage curriculum beginning with 10.62 million training conversations integrates full-ontology JSON, RadThought long-form reasoning, hierarchical knowledge graphs, spatial grounding, and report synthesis. A fused 132-label ML-Decoder head shares visual features with the language decoder, enabling per-finding thresholds, calibration, and optional prediction context. Positive presence-token weighting adjusts the decoder's decision objective. On a retrospective 31,000-film cohort enriched for rare findings, the final head achieved macro AUROC 0.887 over 32 findings. Between Stage 2 and an intermediate Stage 3 checkpoint, decoder sensitivity increased from 0.233 to 0.533 and Youden's J from 0.220 to 0.447 over 45 ontology keys. Classification-first reporting achieved CheXbert micro-F1 0.539 (95% CI: 0.536-0.543), exceeding five open medical VLMs and four closed-source models under the evaluated protocols, with a report returned for every film. The paired gain over the strongest closed-source model was 0.011 (95% CI: 0.007-0.014). Head-derived context provided no detectable additional gain once an explicit classification turn was present. Qure-VL combines broad reporting, structured reasoning, grounding, and adjustable finding decisions within a 2.73-billion-parameter model, offering a compact foundation for potential deployment in resource-constrained environments.

## 9. Sphere Encoders for One-Step Text-to-Image Generation

- Authors: Ruchit Rawal, Menglin Jia, Kaiyu Yue, Tom Goldstein
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.7012204469045575
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06311v1
- PDF: https://arxiv.org/pdf/2612.06311v1
- Local PDF: pdf/2026-12-05_09_Sphere Encoders for One-Step Text-to-Image Generation.pdf

One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual encoder. To achieve strong single-pass performance, we introduce a new self-compression loss that trains the one-step prediction to match the model's current few-step generation from the same starting point, resulting in single-pass images that match the quality of a more expensive multi-step pipeline. Trained from scratch, our model achieves 0.82 on GenEval in a single forward pass without guidance. Operating on dense visual latents, the model also performs zero-shot edits on images by deleting, moving, rescaling a subject's tokens, remapping tokens to follow a painted layout, or shifting their latents along attribute directions--each in one forward pass without inversion. Interpolating captions or latents on the sphere produces coherent intermediate images. With brief fine-tuning, the same model handles one-step inpainting, outpainting, spatial control, and instruction-based editing in a single forward pass.

## 10. GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents

- Authors: Tao Yu, Deliang Wen, Ke Sun, Yu Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.6955117793307517
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05422v1
- PDF: https://arxiv.org/pdf/2612.05422v1
- Local PDF: pdf/2026-12-05_10_GAPMem_ Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents.pdf

Personalized large language model (LLM) agents must decide which user preferences to retain and when those preferences apply. GAPMem is a boundary-first, graph-constrained framework for preference memory formation and retrieval. It distinguishes explicit preferences extracted from dialogue from implicit preferences consolidated from existing memories, links preferences to source evidence and observed context, and encodes applicability, exclusions, conflicts, and updates through typed graph relations. Boundary constraints filter preferences before activation and ranking. We report an exploratory retrieval study on three CUPID cases, comparing a full-history LLM with raw-memory, raw-plus-scenario, evidence-based preference, and scenario-aware preference retrieval. Scenario-aware preference retrieval achieved an F1 of 0.8235. Evidence-based retrieval achieved strict checklist coverage of 1.0000 across three cases and an F1 of 0.6667 on two scored cases. Adding scenario-aware retrieval to raw memory increased F1 from 0.3333 to 0.4667. These descriptive results are limited to a small case set with model-based judgments and incomplete reproducibility records. They do not independently validate graph constraints, boundary-first admission, or end-to-end personalization.

## 11. TraceMetis: Towards Agent Comprehensibility

- Authors: Zhao Zhang, Chao Peng, Peijie Dong, Laiheng Song, Guoqing Wang, Hande Dong, Qiang Lin, Yingfei Xiong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI, cs.HC, cs.SE
- Relevance: 2.695209979428675
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05953v1
- PDF: https://arxiv.org/pdf/2612.05953v1
- Local PDF: pdf/2026-12-05_11_TraceMetis_ Towards Agent Comprehensibility.pdf

Large language model (LLM) agents now carry out tasks that span hundreds of steps over hours or days, and people increasingly review such runs only at milestones or after they finish. To trust a run, a reviewer must tell which subgoals the agent pursued, which attempts failed, why it changed approach, and what caveats qualify its result; we call this property agent comprehensibility. The trace of a run records every action, yet it answers none of these questions directly: it interleaves actions from different goals, scatters actions serving the same goal across the log, and provides no grouping between a single action and the whole run. Following evidence that people understand purposeful activity as a hierarchy of goals, we reorganize the trace into a goal tree, which attaches each action to the goal it served and each goal to the larger goal it served, up to the user's task, and states for every goal what it set out to do and what it produced. We present TraceMetis, which reconstructs goal trees from unmodified logs of agents such as WorkBuddy, Claude Code, Codex, Cursor, Pi, and Antigravity, and updates them while the agent runs. Because the purpose of an action often becomes clear only from later actions, TraceMetis revises the tree with an LLM as each batch arrives and checks every revision with code. A web viewer draws child goals inside their parents, marks only exceptions such as failures, and links every statement to the raw actions behind it. In a blind pairwise study, 14 agent users compared trees built by six LLMs on 142 of their own sessions. They judged 78.7% of the trees helpful for understanding the run, rising to 86.8% for sessions longer than 450 actions. Trees from GPT-6.1 Sol, Gemini 4 Carbon, and Claude Opus 5.5 were preferred in about 73% of comparisons against the other three LLMs, and preferred trees tended to have more goals and levels.

## 12. GeXCo: Geometry-Aware World Model Conditioning for Biplanar X-ray-to-CT Reconstruction

- Authors: Daniele Molino, Camillo Maria Caruso, Filippo Ruffini, Valerio Guarrasi, Paolo Soda
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.685499412994048
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05724v1
- PDF: https://arxiv.org/pdf/2612.05724v1
- Local PDF: pdf/2026-12-05_12_GeXCo_ Geometry-Aware World Model Conditioning for Biplanar X-ray-to-CT Reconstruction.pdf

Reconstructing a three-dimensional computed tomography from a pair of two-dimensional chest radiographs could bring volumetric information to low-cost, point-of-care settings. However, the problem is severely ill-posed, and existing methods trained under pixel-fidelity objectives tend to yield blurry, anatomically generic volumes. We present GeXCo, a latent diffusion framework whose conditioning encoder is a self-supervised world model pretrained with a joint-embedding predictive objective: a view-predictor learns to transform the representation of an anchor radiograph to that of the same patient at different target angles, producing features that encode both viewing geometry and patient identity. A geometry-aware fusion module lifts the two orthogonal encoded views into a three-dimensional latent grid along the known projection rays, and a rectified-flow denoiser, conditioned on this volume, synthesizes the reconstruction. On paired chest imaging from CT-RATE (in-distribution) and from LIDC-IDRI and RadChestCT (out-of-distribution), the method remains within 0.5 dB of the best competitor in volumetric PSNR while outperforming all compared methods on realism, anatomy and pathology metrics. On CT-RATE, it improves Frechet Radiomic Distance by 16%, anatomical segmentation Dice by 12.5%, and mean Average Precision by 8% over the strongest competitor, with consistent gains on both out-of-distribution datasets. A controlled, matched-capacity ablation identifies world-model pretraining and geometry-aware lifting as complementary contributors to these gains.

## 13. Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights

- Authors: Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen, Daniel Dias-da-Costa
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI, cs.CV, cs.LG
- Relevance: 2.681201876072512
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05434v1
- PDF: https://arxiv.org/pdf/2612.05434v1
- Local PDF: pdf/2026-12-05_13_Weights2Fix_ Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights.pdf

Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on five tasks across eleven infrastructure, disaster and land-cover datasets. The agent restored 73% of 131 damaged networks, against 14% for a rule-based repair, retained more accuracy than training-free quantisation and pruning in most cases and, given normalisation recalibration as a tool, was the best adaptation method in 19 of 30 cases, using a small set of labelled images of the new condition. It outperformed an equal-budget random search in 181 of 225 cases, but barely improved healthy, well-trained networks.

## 14. SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design

- Authors: Wangcheng Tao, Zhanglu Yan, Kaiwen Tang, Weng-Fai Wong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.673417075121425
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05516v1
- PDF: https://arxiv.org/pdf/2612.05516v1
- Local PDF: pdf/2026-12-05_14_SpikeRSI_ Recursive Self-Improvement for Spiking Neural Network Design.pdf

In recursive self-improvement (RSI), AI systems design better AI systems and improve how they design them. Spiking neural networks (SNNs) are ideal targets for RSI, because they respond quickly, serve diverse scenarios, offer a large design space, and train at low cost. Architecture, neuron dynamics, and temporal processing jointly define a spiking model, which is judged by both accuracy and synaptic operations (SynOps). Current neural architecture search for SNNs explores a predefined space, and program search with large language models (LLMs) uses an LLM as a variation operator inside a fixed evolutionary procedure. We present SpikeRSI, which brings RSI to SNN design. An agent improves complete spiking models together with the procedure that produces them. In a sighted search, the agent derives each change from spike-level reasoning about the trained models, for instance about the input spike rate and SynOps of each layer. The procedure includes screening runs, design rules, and plans, and later iterations inherit and refine it. Resource-aware objectives weigh accuracy against SynOps. A soft constraint trades one against the other, and a hard constraint caps SynOps. With the same initial model, LLM, and budget of 100 trained candidates, SpikeRSI outperforms EoH, FunSearch, and OpenArchEvo on four datasets under both constraints. Under the hard constraint, it improves the accuracy of the initial model by 6.5 to 19.7 points. Under the soft constraint, its selected models need 6% to 13% of the SynOps of the initial model. On CIFAR10-DVS, SpikeRSI also improves larger initial models with residual and transformer architectures.

## 15. Reading Point Tracks from Frozen Video Diffusion Transformers

- Authors: Luca Scharr, Paolo Favaro
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.665996120687051
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05472v1
- PDF: https://arxiv.org/pdf/2612.05472v1
- Local PDF: pdf/2026-12-05_15_Reading Point Tracks from Frozen Video Diffusion Transformers.pdf

We show that readout design substantially improves point tracking from frozen video diffusion transformers, without training a tracking network. Our readout combines confidence-weighted attention heads, bilinear source sampling, local position decoding and visibility estimation from one transformer block. All settings are selected on 20 labelled synthetic clips and transferred unchanged to real videos. CogVideoX-2B reaches 45.21 average Jaccard (AJ) on TAP-Vid DAVIS and 44.00 on Kinetics. Evaluating released HeFT on the same videos, queries and checkpoints with the official TAP-Vid first-query metric establishes gains on both benchmarks for CogVideoX and Wan, including +18.62 and +12.77 AJ on Kinetics. Controlled ablations on both backbones show why localisation improves: bilinear source sampling and local decoding reinforce each other, and most of the local-decoding gain comes from predicting positions between token centres. On CogVideoX, confidence weighting further improves head aggregation, whereas tested block combinations give no clear gain on the synthetic selection set. Across six checkpoints from three generator families, larger models do not consistently improve tracking under this readout. Our readout improves zero-shot correspondence estimation while keeping the video generator frozen.

## 16. When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT

- Authors: Aniello Raffaele Patrone
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.LG, cs.RO
- Relevance: 2.6650439268222934
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05650v1
- PDF: https://arxiv.org/pdf/2612.05650v1
- Local PDF: pdf/2026-12-05_16_When Does a Small VLA Pay Off_ A Controlled Study of SmolVLA and Diffusion Policy on PushT.pdf

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal training steps SmolVLA wins clearly (42% vs. 10% success) and needs fewer demonstrations. Its default recipe, however, keeps the vision encoder frozen: it collapses under pixel noise and without its training instruction, and at equal training compute Diffusion Policy matches it. Adapting only the vision encoder makes SmolVLA the most accurate and most robust policy in our study (68% success, 54-61% under perturbations) and at least as good as Diffusion Policy at equal compute. Conversely, Diffusion Policy's apparent inference cost disappears with a 10-step DDIM sampler (212 ms per action chunk on a laptop GPU). We release code, configurations and per-episode results.

## 17. A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement

- Authors: Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- Source: arxiv
- Venue type: preprint
- Journal: IEEE Transactions on Software Engineering, vol. 52, no. 11, pp. 3406-3426, 2026
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: 10.1109/TSE.2026.3717765
- Categories: cs.AI, cs.CL, cs.LG
- Relevance: 2.664241148632213
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05702v1
- PDF: https://arxiv.org/pdf/2612.05702v1
- Local PDF: pdf/2026-12-05_17_A Survey for LLM Agent Trajectory Analysis_ From Failure Attribution to Enhancement.pdf

Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary taxonomic perspectives, four methodological paradigms for attribution, and three families of enhancement strategies. Our assessment of existing benchmarks highlights a shift toward full observability and annotation of unrecoverable failures. We outline how fault localization, program repair, and empirical methods from software engineering can help diagnose failures and improve LLM agents. We maintain a regularly updated collection of papers on LLM agent trajectory analysis at https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis.

## 18. Self-Reinforcing Creativity in Diffusion Generative Models

- Authors: Maya Vishnevsky, Shelly Golan, Guy Ohayon, Daniel Cohen-Or, Or Patashnik
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.GR, cs.LG
- Relevance: 2.6634855582464945
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06302v1
- PDF: https://arxiv.org/pdf/2612.06302v1
- Local PDF: pdf/2026-12-05_18_Self-Reinforcing Creativity in Diffusion Generative Models.pdf

Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a diffusion model to generate highly creative image samples that extend beyond its initial output distribution. This is achieved by rewarding the model for generating images that are perceptually distant from its original outputs, using a distance function derived from the model itself. At the same time, we keep its distribution close to the pre-trained one through a KL penalty. Despite using no external supervision or reward functions, our model preserves the pre-trained model's image quality while producing highly novel samples. We further show that existing reinforcement-learning methods for diffusion-model post-training can fine-tune such models directly, as they optimize KL-regularized reward objectives of the same form. These off-the-shelf methods can therefore use the model's own novelty signal to amplify its creative capacity, making the process self-reinforcing. We demonstrate our method across settings ranging from a simple two-dimensional distribution and unconditional MNIST generation to a large-scale text-to-image model. Across these domains, the fine-tuned models produce outputs that depart from the typical generations of their pretrained counterparts while preserving coherent structure. The resulting models generate such outputs through standard sampling, eliminating the need for per-sample optimization or specialized inference-time steering.

## 19. Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems

- Authors: Meriem Mastouri, Emna Ksontini, Amine Barrak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.SE, cs.AI
- Relevance: 2.6549816338292054
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05071v1
- PDF: https://arxiv.org/pdf/2612.05071v1
- Local PDF: pdf/2026-12-05_19_Are They Really Multi-Agent_ Architectures, Claims, and Containers in LangGraph Systems.pdf

Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with repository claims, and investigate how logical agents map to container deployments. Our findings reveal substantial gaps between claims and implementations. We find that 67.3% of systems are fixed workflows or single-agent applications, while 40.7% of systems making architectural claims overstate their agent multiplicity. Two-thirds of fixed-roster multi-agent systems hide agents beyond the outer graph, and only three systems assign an agent role its own container. Moreover, multi-agent systems are substantially more likely to execute model-generated code, often without isolation. These findings help researchers develop more representative benchmarks and datasets, practitioners assess agent architectures beyond advertised claims, and tool and platform developers design analysis and deployment solutions that better reflect real-world agentic systems.

## 20. Agentic Geometric Perception

- Authors: Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.6539266970894593
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06322v1
- PDF: https://arxiv.org/pdf/2612.06322v1
- Local PDF: pdf/2026-12-05_20_Agentic Geometric Perception.pdf

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

## 21. Chance-Constrained Flow Optimization

- Authors: Zifan Wang, Riccardo De Santi, Michael M. Zavlanos, Andreas Krause, Karl H. Johansson
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI, math.OC
- Relevance: 2.6520224656801505
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05770v1
- PDF: https://arxiv.org/pdf/2612.05770v1
- Local PDF: pdf/2026-12-05_21_Chance-Constrained Flow Optimization.pdf

Adapting pre-trained diffusion and flow models to optimize downstream utilities is central to their real-world deployment. Existing steering methods typically optimize average rewards or impose constraints on average properties. However, downstream requirements often concern the probability of generating samples that meet particular criteria, which cannot be represented by average rewards or constraints. To address this gap, we propose Chance-Constrained Flow Optimization (CCFO), a distributional steering framework that maximizes expected reward while explicitly controlling the probability of constraint satisfaction. For such a constrained optimization problem, we theoretically derive a closed-form expression for the optimal dual variable, which allows to directly characterize the optimal distribution. This characterization decomposes CCFO into a scalable two-stage procedure: a lightweight dual variable estimation and a single entropy-regularized fine-tuning step via a specific pseudo-reward. By decoupling dual estimation from model fine-tuning, CCFO achieves a computational cost comparable to that of standard expected-reward fine-tuning methods. Experiments on 2D illustrative examples, high-dimensional text-to-image generation, and protein sequence design establish that CCFO achieves better reward feasibility tradeoffs than state-of-the-art baseline methods.

## 22. EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning

- Authors: Ruiyi Yang, Du Yin, Lihuan Li, Hao Xue, Flora D. Salim
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI, cs.MA
- Relevance: 2.6514607481849333
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05065v1
- PDF: https://arxiv.org/pdf/2612.05065v1
- Local PDF: pdf/2026-12-05_22_EDGAR_ Experience- and Graph-Guided Recovery for Agentic Reasoning.pdf

LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. Recovering requires deciding what to revise, what to retain, and how to continue within the remaining budget. We present EDGAR (Experience- and Graph-guided Agent Recovery), a framework for adaptive recovery with a frozen language model. Successful and failed training episodes guide a verifier in diagnosing the current trajectory and provide reusable approaches for continuation. An execution dependency graph supplies revision candidates and relevant history, while a persistent fact ledger preserves gathered knowledge across recovery attempts. A learned controller combines the diagnosis, remaining budget, and previous recovery outcomes to select guided continuation, rollback, restart, or reflective restart. Alternative recovery branches executed from a common training prefix provide both supervision for scope selection and reusable episode experience. Across six benchmarks with matched per-episode budgets, EDGAR achieves the highest average success among the evaluated methods. Its memories and controller transfer across model backbones, and measured runtime places it on the evaluated accuracy--latency frontier.

## 23. LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration

- Authors: Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang, Cheng-Kuan Lin, Yu-Chee Tseng, Yu-Lun Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.6434302541041568
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06318v1
- PDF: https://arxiv.org/pdf/2612.06318v1
- Local PDF: pdf/2026-12-05_23_LiteCa_ Memory-Efficient Feature Caching for Diffusion Acceleration.pdf

Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: https://samynhn.github.io/LiteCa/

## 24. Extending GPU Databases with Semantic Queries over Multimodal Data

- Authors: Rathijit Sen, Matteo Interlandi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.DB, cs.AI
- Relevance: 2.638622389516126
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05153v1
- PDF: https://arxiv.org/pdf/2612.05153v1
- Local PDF: pdf/2026-12-05_24_Extending GPU Databases with Semantic Queries over Multimodal Data.pdf

Data analysts increasingly want to run SQL over unstructured, multimodal data (text, images, audio) with AI operators that filter, classify, extract, score, and join rows using large language models. GPU databases accelerate relational queries by running scans, joins, and aggregations on the GPU. Although there is a natural synergy between the two, surprisingly, these capabilities remain separate: semantic query engines run the relational layer on CPUs, while GPU databases lack first-class support for semantic operators.
  We present GSQ, the first engine to address this gap. GSQ runs the relational operators of a semantic query on the GPU together with its AI operators in-process on the same GPU with cheaper, task-specialized, non-generative proxy models wherever possible. Across text, image, and audio workloads, GSQ runs semantic queries up to two orders of magnitude faster than served multimodal LLMs (MLLMs). GSQ broadens the applicability of GPU databases to GPU-native execution of semantic queries.

## 25. Detecting Student Misalignment through the Analysis of Interactions with an Educational Chatbot

- Authors: Maria-Teresa Segarra, Gr{é}gory Smits
- Source: arxiv
- Venue type: preprint
- Journal: The 38th IEEE International Conference on Tools with Artificial Intelligence (ICTAI), Nov 2026, Boca Raton FL, United States
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.636974453146162
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05532v1
- PDF: https://arxiv.org/pdf/2612.05532v1
- Local PDF: pdf/2026-12-05_25_Detecting Student Misalignment through the Analysis of Interactions with an Educational Chatbot.pdf

As students increasingly rely on AI chatbots to support their learning, teachers lose visibility over classroom activities and struggle to detect when a student's questions drift from the ongoing activity. This paper proposes a transparent method to detect such misalignment between the topics of students' question and the current learning activity. A Knowledge Graph (KG) models the learning materials, their objectives as linked Knowledge Components (KCs), and prerequisite relations; misalignment is then identified by extracting the KCs of a student query and comparing them to those expected by the current activity. While LLM-based methods have become the de facto standard for analyzing educational text, our experiments show that a formal KG-based approach reaches comparable accuracy at significantly lower computational cost, while providing explainable insight into the nature and origin of each misalignment. Acting as a structured bridge between student understanding and instructional intent, the KG supports teacher-in-the-loop supervision and targeted interventions, helping educators retain agency in AI-augmented classrooms.

## 26. On the use and limitations of large language models in historical scholarship

- Authors: Holle Meding, Aurel Daugs
- Source: arxiv
- Venue type: preprint
- Journal: Transcript 2026
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: 10.14361/9783839447529-071
- Categories: cs.CL, cs.AI
- Relevance: 2.636674036266222
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06215v1
- PDF: https://arxiv.org/pdf/2612.06215v1
- Local PDF: pdf/2026-12-05_26_On the use and limitations of large language models in historical scholarship.pdf

The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) informational presentism and Anglocentrism, (4) human alignment and content moderation, and (5) opacity. Against this backdrop, we demonstrate the potential of LLMs for Named Entity Recognition (NER) through a case study of GDR memory discourse and advocate a critical, use-specific engagement with LLMs.

## 27. StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery

- Authors: Jingyang Lu, Jingwei Zhang, Jialin Yu, Ting Liu, Huang Xia, Ke Huang, Paul Zhou, Shawn Yang, Yang Chen, Huayi Li, Yulong Zhang, Zhixian Yan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.6357663709493977
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.06134v1
- PDF: https://arxiv.org/pdf/2612.06134v1
- Local PDF: pdf/2026-12-05_27_StageGate-RSI_ Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability.pdf

Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43.12%); and (iii) high-variance stochastic optimization, where a 14%-15% per-sample trajectory flip rate causes naive reflective evolution to overfit validation noise or trade recall for specificity. We introduce StageGate-RSI, a framework for evaluating and recursively self-improving such agents. First, we construct two zero-leakage paired benchmarks (PairVuln-Multi, 203 commit pairs; PairVuln-Single, 1,241 commit pairs) via a five-stage automated curation pipeline. Second, we decouple Stage-1 hypothesis generation from Stage-2 agentic verification using Teacher-Forced Hypothesis Cards. Third, we design a seven-slot RSI outer loop featuring four-quadrant contrastive pair reflection and a pre-registered multi-gate statistical defense protocol. Stage-decoupled attribution reveals that 56.9% of end-to-end post-fix false positives on PairVuln-Single stem from Stage-1 post-fix topic shift; pre-fix hypothesis forcing lifts post-fix specificity by 32.36 percentage points to 75.48% and paired accuracy by 14.25 points to 73.23%. Under location-only cards, about 70% of Stage-2 post-fix false alarms pivot to unrelated secondary code smells. Finally, our gated RSI outer loop neutralizes the Winner's Curse and threshold shifts, achieving a confirmed 2.26 percentage point search gain and a 1.83 point held-out validation gain (6.67 points specificity) via section-bounded base rubric evolution.

## 28. The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization

- Authors: Lining Hu, Ting Liu, Yuzhuo Fu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-03
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.633174168455073
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.05476v1
- PDF: https://arxiv.org/pdf/2612.05476v1
- Local PDF: pdf/2026-12-05_28_The Price of a Vocabulary_ Finite-Sample Laws for Time-Series Tokenization.pdf

Tokenized time-series foundation models quantize continuous values into a finite vocabulary before sequence modeling. We develop a finite-sample theory of how large that vocabulary should be, separating input resolution (how finely history is read) from output resolution (how finely forecasts are stated). The central difficulty is that the vocabulary also partitions the training sample across discrete contexts: a worst-case analysis charges for every representable context, yet real series occupy only a small, nonuniform fraction. Our Wasserstein risk bound charges instead for occupancy -- how often each context actually occurs -- with rate-matching lower bounds, and balancing estimation against distortion yields, for fixed-range scalar grids, the vocabulary scaling law $B^* \asymp n^{1/(d+2)}$, where $d$ is the occupancy dimension of the context stream. A second theorem prices the output side: estimators that reserve a fixed prior mass on every output cell regardless of the data admit a finite optimal output vocabulary growing as the square root of the label count. Whether trained softmax heads obey the output-side law is a hypothesis we test, not a consequence of the theorems. Occupancy-based selection recovers the oracle vocabulary in 30 of 30 synthetic runs where nominal context counting incurs up to 72% median regret. Across eight datasets and two architectures trained from scratch, coarse input vocabularies match or improve CRPS on seven of eight datasets (by up to 21%), the finest output vocabulary is best on only one, and nine pretrained forecasters tolerate inputs discretized to 512-1024 bins. Supervising every position rather than only the last lowers the fine-output penalty on six of eight datasets by point estimate (three nominally significant, one significantly reversed) and moves the best tested output vocabulary up on three datasets and down on none.

## 29. Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation

- Authors: Lorenzo Borghi, Federico Bolelli
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.HC
- Relevance: 2.633066695628488
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04626v1
- PDF: https://arxiv.org/pdf/2612.04626v1
- Local PDF: pdf/2026-12-05_29_Is an AI Agent a Medical Reader_ A Controlled Human-Agent Annotation Study for Medical Image Segmentation.pdf

General-purpose AI agents can now operate interactive segmentation models: they inspect rendered views, place prompts, and refine the segmentation. Whether an agent can replace a human annotator remains unclear: agents have only been scored against reference masks, on a few dozen targets, without comparison to experts performing the same task. We present Yggdrasil, an open-source annotation platform that registers AI agents alongside human annotators, and use it for a controlled reader study: eight agents and 4 expert annotators segment the same scans with the same interactive model, guidelines, tools and instrumentation. The agents read 360 scans and 30 video clips, 947 targets in CT, cone-beam CT, MRI, and laparoscopic video. Four findings follow. (i) The best agent, GPT-6.1 Sol, comes closest to the human readers on the scans they annotated from scratch (0.669 vs. 0.716 Dice; its agreement with them is 89% of their agreement with each other), and on 4 of 12 structures it is as accurate as the readers and agrees with them as closely as they agree with each other. (ii) Agents differ mainly in finding structures: the first prompt an agent places lands on the target for 37-78% of targets, and on the targets every agent finds, the best three agents reach 0.87 Dice and the others 0.79-0.85. (iii) Agent confidence predicts segmentation accuracy (Spearman's $ρ$ between confidence and Dice up to 0.72); masks rated 4-5 of 5 are as accurate as the readers', and if humans redo only the remaining targets, the labels reach human accuracy with 30% less human time. (iv) Agent labels are useful: correcting them takes 0.63 of the time needed to annotate from scratch, and on easy and medium structures a network trained on them alone outperforms one trained on expert labels for a quarter of the scans. A mask costs 0.18 dollars. We release the platform at https://github.com/AImageLab-zip/yggdrasil4.

## 30. PixelProof: Visual Question Generation through Forward-Inverse Agreement

- Authors: Mohammad Reza Taesiri, Brandon Collins, Logan Bolton, JP Lewis, Anh Totti Nguyen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-02
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.627530150830834
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.04657v1
- PDF: https://arxiv.org/pdf/2612.04657v1
- Local PDF: pdf/2026-12-05_30_PixelProof_ Visual Question Generation through Forward-Inverse Agreement.pdf

From pre-training on human-written tokens to reinforcement learning on verifiable rewards (RLVR), obtaining cheaply verifiable data is the fuel for current large language models. RLVR often works in mathematics and similar domains because the labels are verifiable by construction and establish a strong self-supervision loop that bootstraps model capabilities. Constructing this loop outside math domains, especially in vision, is an interesting open challenge. We introduce PixelProof, a method that takes human-input prompts and automatically synthesizes novel visual-question images via Python where labels are verifiable by the generation loop itself (without human supervision). That is, PixelProof parameterizes a set of questions by 3 Python programs: (1) a Forward program that translates scene specifications into an expected answer; (2) a Renderer that renders an image from a specification; and (3) an Inverse program that progressively transforms the input image using image processing tools to derive its own verification answer independently. Comparing the answers between the Forward (what is designed) vs. Inverse programs (what is observed) self-supervises the generation. Generation can be steered toward (a) a human-defined topic, e.g., music; (b) where in the image the answer's evidence lies; and (c) harder questions. As an initial demonstration of PixelProof, five coding agents working across nine visual reasoning directions produced over 2,400 verified question worlds (over 850,000 image--question pairs). Fine-tuning three open-weight models on the newly generated questions improves their performance on held-out questions by an average of +10.7 points, and by +1.3 points on average across 15 external benchmarks. PixelProof is a promising paradigm for automatically synthesizing visual questions for evaluating and training vision--language models.
