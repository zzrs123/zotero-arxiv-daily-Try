# Paper Daily Reading - 2026-12-26

## 1. Towards Image-Oriented Supervision via Gene Expression Deconvolution

- Authors: Emanuele Carelli, Kazuya Nishimura, Hajime Nagahara
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.CV, q-bio.GN, q-bio.TO
- Relevance: 3.6069983184769256
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40632v1
- PDF: https://arxiv.org/pdf/2612.40632v1
- Local PDF: pdf/2026-12-26_01_Towards Image-Oriented Supervision via Gene Expression Deconvolution.pdf

Analyzing cellular composition in H&E-stained whole-slide images typically requires laborious cell-level annotations. To achieve annotation-free estimation, we use spatial transcriptomics with single cell RNA sequencing deconvolution as weak supervision to predict cell-type proportions directly from H\&E patches. However, the discrepancy between molecular identity and visual appearance introduces substantial label noise. We address this with two key components: 1) a gene-to-image category mapping that aggregates morphologically indistinguishable types into visually coherent categories, and 2) a robust training scheme featuring a consistency regularizer and a proportion-aware ensemble. Experiments on three public datasets show that our method outperforms adapted state-of-the-art baselines, and ablations measure the contribution of both components under weak, continuous, and imbalanced supervision.

## 2. GRAM: Graph-Aware Relation-Conditioned Multimodal Retrieval for Knowledge Graph-Augmented Generation

- Authors: Haji Gul, Debayan Banerjee, Ricardo Usbeck
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 3.483683040223161
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39857v1
- PDF: https://arxiv.org/pdf/2612.39857v1
- Local PDF: pdf/2026-12-26_02_GRAM_ Graph-Aware Relation-Conditioned Multimodal Retrieval for Knowledge Graph-Augmented Generation.pdf

Prevailing dense retrievers for multimodal knowledge graphs apply fixed additive fusion to isolated triplets, ignoring two graph-specific signals: the candidate's relation, which dictates evidence modality, and its local topology, which disambiguates generic candidates. We present Graph-Aware Relation-Conditioned Multimodal Retrieval (GRAM), a training-free, parameter-free framework that injects these signals purely through score composition over frozen CLIP encoders. GRAM defines a modular design space in which retrieval can be enriched via Structural Context Verbalization (jointly encoding one-hop neighborhoods), arbitrated via Relation-Conditioned Cross-Modal Alignment (a query-relation affinity gate), and refined via Graph-Constrained Reranking (neighborhood consistency). A validation-selection protocol identifies the operative subset of these mechanisms for each graph. The design provably recovers static late fusion as a special case and degrades gracefully under missing modalities. On two benchmarks, the selected configuration improves NDCG@5 over the strongest baseline by up to 9.3% relative on MKG-RAG-Bench-G and 3.2% on a 310k-triplet FB15k-237-IMG evaluation, while exactly preserving text-only performance. Per-query analysis shows that GRAM uniquely recovers up to 3.2 times as many queries as it loses. With a frozen multimodal generator and identical prompts, Exact Match improves by up to 15.6% relative to fusion. On queries uniquely retrieved by GRAM, the generator achieves up to 87.9% Exact Match versus 1.7% for fusion, indicating that answer quality is driven by retrieval correctness, not generator variance.

## 3. A Scalable Deep Graph Generative Framework for Digital Twin Networks

- Authors: Resul Tugay, Elif Ak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: 10.1109/TNSE.2026.3768557
- Categories: cs.NI, cs.LG, cs.SI
- Relevance: 3.42742152516382
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40400v1
- PDF: https://arxiv.org/pdf/2612.40400v1
- Local PDF: pdf/2026-12-26_03_A Scalable Deep Graph Generative Framework for Digital Twin Networks.pdf

Digital twin driven network management relies on diverse and realistic data to enable learning based prediction, decision making, and what if analysis. While generative artificial intelligence is increasingly adopted for synthetic data generation, existing approaches primarily focus on tabular, time series, or visual data, providing limited support for topology aware modeling for communication networks. In this paper, we introduce DigiGen, a deep graph generative framework for generating realistic communication network topologies at scale. DigiGen first learns topology aware node embeddings through graph representation learning, then models their distribution using maximum likelihood estimation, and finally reconstructs network connectivity via a geometric KDTree based mechanism. This design enables efficient generation of large scale graphs and supports controllable upscaling and downscaling of network size. We evaluate DigiGen on standard graph benchmarks and limited real world communication network datasets, including backbone and ad hoc topologies. Experimental results show that DigiGen preserves key structural properties of input graphs, including degree distributions, clustering behavior, spectral characteristics, and motif and orbit statistics more accurately than existing graph generative models, while scaling to network sizes where several baselines fail. In addition, augmenting training data with DigiGen generated graphs improves the performance of downstream graph neural network classification tasks.

## 4. Endogenous negative controls resolve missing-control bias in human atlases

- Authors: Kai Guo
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: q-bio.QM
- Relevance: 3.285629039765216
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40173v1
- PDF: https://arxiv.org/pdf/2612.40173v1
- Local PDF: pdf/2026-12-26_04_Endogenous negative controls resolve missing-control bias in human atlases.pdf

Translating human single-cell atlases into clinical medicine faces a pervasive paradox: most patient biopsies lack matched local healthy controls. Ethical barriers to biopsy, post-mortem biobank divergence and field cancerization in tumour-adjacent normal tissue force reliance on external atlases or foundation models that confound disease biology with cohort and processing shifts. Across six organs (>2,000 donors), external referencing produces up to 64.6% biological-null false discoveries, reverses up to 39.1% of microglial disease directions across reference swaps and leaves 100-million-cell foundation models 1.92-2.46-fold more sensitive to cohort shifts than to Alzheimer's biology. Here we introduce Evidence-Constrained Neural Reference Learning (ENRL), using co-sampled non-target cell types per biopsy as internal negative controls to remove cohort shifts under four operating rules with calibrated 95% confidence bounds. Across five organs, ENRL cuts null false positives 3.8-4.4-fold and narrows confidence bounds 43.7%, reduces spurious cross-disorder convergence across 1,228 brain donors with proteomic confirmation (odds ratio 3.01), flags cross-organ single-cell versus single-nucleus capture artefacts without retraining (11.4-fold enrichment) and exposes macrophage-enriched immune-checkpoint inversion in lung cancer. By recasting co-sampled bystander cell types as endogenous negative controls, this work shifts reference-based genomics from heuristic batch correction to principled inference.

## 5. CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data

- Authors: Yuyang Sun, Tianjie Ju, Xiaotian Wang, Hao Fei
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: q-bio.GN, cs.MA
- Relevance: 3.268940251719019
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39806v1
- PDF: https://arxiv.org/pdf/2612.39806v1
- Local PDF: pdf/2026-12-26_05_CellScientist_ Grounding Autonomous Scientific Discovery in Biological Knowledge and Data.pdf

In single-cell and spatial omics, changes in cell composition can obscure shifts in gene expression within cell types. Distinguishing these effects requires comparisons that the available data and sampling design can support. We introduce CellScientist, an autonomous research agent that combines two mechanisms. Scientific Semantic Alignment checks whether the data, unit of inference, statistical estimand, and analysis plan match the research question. Comprehensive Biological Prior Injection draws on ontologies, established workflows, retrieved literature, and tool constraints to guide hypothesis generation and study design. Given a topic brief and a dataset, CellScientist formulates hypotheses, runs analyses with resampling and sensitivity checks, and links manuscript claims to recorded results. A single automated reviewer blinded to system identity rated 300 manuscripts across 20 topics on seven dimensions. For manuscripts generated with the same GPT backbone, CellScientist had a higher mean composite score than OpenScientist on 19 of 20 topics. The mean difference across topics was 0.81 points on a 1-10 scale. The largest differences favored CellScientist in data-conclusion traceability (7.75 vs. 5.73) and reproducibility (6.05 vs. 4.42).

## 6. Do LLMs Transfer Structural Knowledge? Probing Structural Inference as a Cognitive Capability in LLMs

- Authors: Minsung Hwang, Heehyeon Kim, Kyeongryul Lee, Joyce Jiyoung Whang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 3.183916830642588
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40670v1
- PDF: https://arxiv.org/pdf/2612.40670v1
- Local PDF: pdf/2026-12-26_06_Do LLMs Transfer Structural Knowledge_ Probing Structural Inference as a Cognitive Capability in LLMs.pdf

Structural knowledge refers to relational patterns that capture an underlying organization beyond the specific entities and contexts in which those relations occur. While recent studies have examined cognitive biases and reasoning behaviors in large language models (LLMs), whether LLMs can infer such structures from natural language and transfer them across contexts remains unclear. We introduce INSTILL, a framework for INvestigating the STructural Inference in LLMs through tasks that require transferring structural knowledge. Each task presents a reference context and four candidate contexts, only one of which preserves the underlying relational structure of the reference. Drawing on five representative structure families motivated by cognitive science, INSTILL constructs diverse structural patterns and contextualizes them as cognitive scenarios grounded in nine domains spanning spatial, social, comparative, and temporal relations. These tasks require models to infer the latent structure from natural language and generalize it across contexts with different entities, relationships, or domains. INSTILL enables controlled analysis of how structural inference varies across structure families, domain congruency, and increasing structure sizes. Our results show that several recent models maintain stable structural inference across domain shifts and increasing structure sizes, whereas smaller variants of the same model families exhibit larger performance drops and greater sensitivity to domain congruency and local relational patterns.

## 7. UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs

- Authors: Zihao He, Songhua Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.1402246112029686
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40750v1
- PDF: https://arxiv.org/pdf/2612.40750v1
- Local PDF: pdf/2026-12-26_07_UniLatent_ Scalable Latent Alignment Across Heterogeneous Image and Video VAEs.pdf

Visual generative models rely on incompatible VAEs, trapping decoders, super-resolvers, editors, and diffusion transformers in single-tokenizer silos. We present UniLatent, a canonical-space $O(N)$ latent hub enabling pixel-free interoperability across 13 2D and 3D VAEs without non-anchor pairs. Unseen tokenizers onboard to one canonical space $\mathcal{U}$ from anchor tuples via analytic phase cores, symmetric grafting, and offline spectral pullback. Folding per-codec LoRA into one frozen backbone cuts backbone storage $3.14\times$ (and nearly halves small standalone copies at compact rank) at zero merged overhead. Two-hop routing matches full-budget pairwise bridges on unseen video and leads editing by $+7.59$ dB. It speeds video up to $4.12\times$ on NPU (and across all 3D routes on A800) with native compositing.

## 8. Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs

- Authors: Guilong Li, Qionghua Liao, Junlin He, Hanyu Sun, Zihan Wan, Wei Ma
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.0861162128670476
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41272v1
- PDF: https://arxiv.org/pdf/2612.41272v1
- Local PDF: pdf/2026-12-26_08_Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference_ Leveraging LLM-Augmented Knowle.pdf

Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods tied to spatial proximity, SDML constructs a Large Language Model (LLM)-augmented Knowledge Graph (KG) to model traffic nodes as semantic entities within the heterogeneous contexts shaping urban traffic dynamics. It synergizes structured KG representation with the powerful semantic reasoning of LLMs, yielding semantic embeddings as node priors through KG embedding techniques. Building upon these priors, SDML develops a dynamic metric learning model that characterizes traffic state similarities between nodes within a latent metric space. To capture time-varying traffic state correlations among nodes, this model extends conventional metric learning by conditioning learned metrics on temporal contexts, enabling dynamic similarity quantification. The similarity-based formulation inherits the strong generalization capability of metric learning, while achieving remarkable superiority in computational complexity, inference efficiency and model interpretability. Validation on real-world traffic flow and parking datasets demonstrates that SDML outperforms state-of-the-art baselines, including LLM-based approaches. Furthermore, its lightweight design enables millisecond-level inference at low computational cost, especially compared with methods that require LLMs at inference time.

## 9. What Language Model Agents Can Infer from the Weights of DNA and Protein Models

- Authors: Charalampos Koilakos, Alexandros Tzanakakis, Ilias Georgakopoulos-Soares
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AI, q-bio.QM
- Relevance: 3.0572119219555316
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39780v1
- PDF: https://arxiv.org/pdf/2612.39780v1
- Local PDF: pdf/2026-12-26_09_What Language Model Agents Can Infer from the Weights of DNA and Protein Models.pdf

Recent work reports that language-model agents can infer properties of neural networks directly from their weights. For biological sequence models, we are often interested in what a model learned from its training data, including which organisms contributed sequences, which task it learned and which motifs it recognises. We tested five large language models (LLMs), two frontier and three open-weight, in a Python sandbox that prohibited forward passes and Internet access. We scrambled each target's weights without changing its function and varied the information available to the agent. From weights alone, Opus 5.5 correctly ordered checkpoints in all 54 attempts and identified the type of edit in 69 of 72. Given eight unlabelled references, Opus 5.5 and Fable 5.2 always found both DNA models from the target's training clade but named the clade correctly in only 13 of 36 and 7 of 12 attempts, respectively. Across the five LLMs, clade accuracy rose from 6-50% with transformer blocks alone to 92-100% with one labelled reference per clade. Fable 5.2 recovered the sequence period of all ten models trained with period 5 or 7, and when provided with attention measurements, Fable 5.2 and Opus 5.5 answered correctly on every attempt under both prompts. Across four ESM-2 model sizes, Opus 5.5 recovered 99.6% of the scrambled amino-acid assignments and identified 85% of the top attention heads for residue contacts in the largest model. In this study, we show how to disentangle the contributions of model weights, reference labels and prior knowledge to an agent's interpretation. By linking features such as residue contacts to individual components of biological foundation models, we can turn observations about what these models have learned into measurable hypotheses about how they make predictions.

## 10. Structure-Aware Evolution for Controllable Scientific Hypothesis Generation

- Authors: Pengfei Qian, Xiaoying Le, Huanxi Liu, Xiaoling Li, Qian Liu, Dawei Feng, Bo Ding, Yuanzhao Zhai
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-12
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.0406211682553907
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40631v1
- PDF: https://arxiv.org/pdf/2612.40631v1
- Local PDF: pdf/2026-12-26_10_Structure-Aware Evolution for Controllable Scientific Hypothesis Generation.pdf

Large language models have shown promise in scientific hypothesis generation, yet most methods generate hypotheses as free-form text, limiting controllability and interpretability. We propose Structure-Aware Hypothesis Evolution, a framework that organizes source-paper reasoning into Target, Strategy, Method, Result, and Heuristic components, and uses heuristic guidance to evolve structured Target-Strategy-Method-Result hypotheses. We further introduce HSRC-5000, a full-document materials-science corpus with reasoning-component annotations, and construct the Hierarchical Scientific Reasoning Graph to support structured hypothesis evolution in materials discovery. Experiments show that our method outperforms retrieval-based, graph-retrieval, evaluation-only, chemistry-domain, and AI-scientist baselines under both multi-LLM and human evaluation. The results demonstrate that explicit reasoning structures enable more controllable, interpretable, and scientifically grounded hypothesis generation for materials-science discovery.

## 11. FOCAL: Decoupling Conflicting Objectives in LLM Domain Adaptation via Temporal Orthogonalization

- Authors: Nitin Vetcha, Ashwin K M, Kai Wang, Dianbo Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-11-13
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.0369298257919723
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40641v1
- PDF: https://arxiv.org/pdf/2612.40641v1
- Local PDF: pdf/2026-12-26_11_FOCAL_ Decoupling Conflicting Objectives in LLM Domain Adaptation via Temporal Orthogonalization.pdf

Adapting large language models (LLMs) to specialized domains remains challenging because existing methods, particularly bi-level meta-learning, couple generalization and adaptation objectives into a single nested optimization. We identify that this coupling induces severe gradient interference under heterogeneous task distributions, forcing models into "compromise" solutions that fail to specialize. To resolve this structural bottleneck, we propose FOCAL (Foundation-Oriented Cognitive Adaptation Learning), a paradigm that algorithmically unrolls the optimization loop into three temporally independent stages. Rather than optimizing conflicting objectives simultaneously, FOCAL imposes a strict hierarchy: (1) Foundation Consolidation first stabilizes cross-task knowledge using a hyper-convolutional generator; (2) Knowledge-Task Alignment explicitly maps this foundation to target semantics via a variational bottleneck; and (3) Refinement performs lightweight specialization. This temporal unrolling eliminates the "tug-of-war" between conflicting task gradients observed in standard meta-learning. Empirical results on language models show that FOCAL outperforms bi-level baselines (e.g. MAML-en-LLM) on in-domain tasks and achieves strong out-of-domain generalization. Crucially, analysis reveals that FOCAL generates 6.5x sparser, highly distinct adaptation signatures for different domains, validating that unrolling the optimization loop is a necessary condition for robust, task-specific adaptation.

## 12. TailNLG: A Multilingual Benchmark Addressing Verbalization of Long-Tail Entities

- Authors: Lia Draetta, Michael Oliverio, Virginia Ramón-Ferrer, Pier Felice Balestrucci, Flaviana Corallo, Carlos Badenes-Olmedo, Alessandro Mazzei, Marco Antonio Stranisci, Rossana Damiano
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.0257965745602133
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40836v1
- PDF: https://arxiv.org/pdf/2612.40836v1
- Local PDF: pdf/2026-12-26_12_TailNLG_ A Multilingual Benchmark Addressing Verbalization of Long-Tail Entities.pdf

Automatic verbalization of structured knowledge is a key task for making knowledge graphs accessible to non-expert users and supporting Retrieval-Augmented Generation systems. Although recent advances in Data-to-Text generation have improved multilingual coverage, little attention has been paid to potential biases in the verbalization of rare entities, frequently known as long-tail entities. In this work, we present the first systematic study of long-tail entities in Data-to-Text generation. We introduce TailNLG, a new multilingual benchmark in English, Italian, and Spanish, built from Wikidata and covering entities with varying levels of popularity. We evaluated three different families of large language models in zero-shot and few-shot settings and compared their performance on rare versus common entities. Our results show that large language models (LLMs) tend to produce lower-quality verbalizations for data units containing long-tail entities, highlighting the need for benchmarks that cover entities across a diverse range of popularity levels.

## 13. SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model

- Authors: Yuqi Chen, Sixuan Li, Qinglin He, Xueai Li, Henry Hengyuan Zhao, Arden Sun, Sijie Hu, Zhan Lin, Yunfeng Cai, Bin Zhu, Zhiwu Chen, Ying Li
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.CL, cs.AI, cs.SI
- Relevance: 3.0060891861912715
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41259v1
- PDF: https://arxiv.org/pdf/2612.41259v1
- Local PDF: pdf/2026-12-26_13_SocietyFold_ Adaptive Multi-Scale Simulation with a Social World Model.pdf

Must a large language model (LLM) reason about every individual to simulate a society accurately? We find that learning to predict individual actions can improve collective forecasts, yet accurate social simulation does not require reasoning about every individual. We introduce SocietyFold, which preserves individual interactions while adapting the scale of prediction. We train a unified social world model using Cross-Scale Social Reasoning (CSSR), a bottom-up approach that aggregates individual actions into group and population counts. During top-down inference, collective forecasts guide selective reasoning about who acts. We build TRACE-TREE from public social media records, linking 10,000 information cascades to a network of 22.1 million accounts. Joint fine-tuning outperforms single-scale training at all three scales. Under individual inference, our trained model, SocietyFold-4B, reduces mean absolute error (MAE) in next-generation share counts by 29.4% relative to the best zero-shot result among nine general-purpose LLMs. Across all 11 topics and five language groups, SocietyFold achieves lower prediction error than two efficient simulation baselines using the same model. By switching from individual to adaptive inference, we reduce MAE in final cascade size by 61% and token consumption by 93.4%.

## 14. When Multi-Institutional Dataset Aggregation Masks Shortcut-like Behavior in Foundation Models for Medical Imaging

- Authors: Elodie Germani, Fatima Zeineddine, Charbel Mourad, Shadi Albarqounia
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI, cs.CV
- Relevance: 2.9357763036658087
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40841v1
- PDF: https://arxiv.org/pdf/2612.40841v1
- Local PDF: pdf/2026-12-26_14_When Multi-Institutional Dataset Aggregation Masks Shortcut-like Behavior in Foundation Models for Medical Imaging.pdf

Foundation Models are increasingly used in medical imaging, yet their behavior under severe domain heterogeneity remains poorly understood. We study pretrained image encoders as feature extractors for mammography classification across ten datasets spanning diverse acquisition pipelines, populations, and geographic regions. Classifiers trained on aggregated heterogeneous data exhibit dataset-dependent failure modes, with substantial disparities in error rates, confidence, and calibration across datasets. At the representation level, dataset identity is readily recoverable from Foundation Model embeddings, whereas clinical labels are less separable, indicating a low task-to-dataset signal ratio. These findings are consistent with shortcut-like behavior, where dataset-associated structure is more accessible to downstream classifiers than transferable clinical signal. Sequential vector decomposition further shows that much of the linearly recoverable task signal lies in dataset-aligned subspaces, limiting the task information that remains after suppressing dataset-related directions. An exploratory metadata-guided analysis identifies age-associated, label-dependent shifts in predicted probabilities, suggesting cohort-level candidate mediators of dataset-dependent behavior. Dataset-adversarial training, worst-group optimization, and balanced fine-tuning reduce some dataset-level disparities, but robustness gains often come at the expense of aggregate performance. Together, our results show that classifiers trained on Foundation Model features from aggregated datasets can exhibit shortcut-like behavior, highlighting the need for evaluation protocols and representation-learning objectives that explicitly assess and reduce entanglement between spurious and clinical signals.

## 15. Taming Topological Hallucinations in Text-to-SQL via Structural Risk Preference Optimization

- Authors: Tianyu Cheng, Qun Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.9240919670961754
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40621v1
- PDF: https://arxiv.org/pdf/2612.40621v1
- Local PDF: pdf/2026-12-26_15_Taming Topological Hallucinations in Text-to-SQL via Structural Risk Preference Optimization.pdf

Even though large language models have significantly improved the accuracy of Text-to-SQL, complex real-world schemas still pose daunting challenges. Generated SQLs may contain topological hallucinations, e.g. fabricated schema entities and attributes, and disconnected join paths. The existing approaches that target these errors usually require the gold SQL of every training question, and may even need to execute candidate SQL queries for hallucination detection. Unfortunately, in real applications, frequently executing SQLs would undesirably consume a lot of computational resources, and it is usually inconvenient for users to provide gold SQLs for model training. To fill this void, this paper proposes RM-DPO (Risk-Margin DPO), a preference fine-tuning method that can effectively tame topological hallucinations without the need for gold SQLs or SQL execution. Specifically, RM-DPO scores sampled queries with an inherent schema risk, which can be computed based on the schema alone, and builds preference pairs between candidates for the same question, including minimally edited pairs that differ only in one topological hallucination, e.g. a single join. Each pair is then trained via a reference-free preference objective with a dynamically calibrated ratio margin that adapts to both the severity and certainty of structural hallucinations. We have empirically validated the efficacy of RM-DPO on the open benchmarks, BIRD, Spider and three Spider variants, based on various backbones. Our extensive experiments show that RM-DPO can effectively reduce structural hallucinations of the well fine-tuned Text2SQL models, thus improving their execution accuracy. It even outperforms the existing DPO approaches requiring gold SQLs.

## 16. InstructCD: A Unified Instruction-Following Frameworkfor Remote Sensing Change Detection

- Authors: Haoran Wang, Xu Yang, Jing Yao, Yang Zhang, Zhengchao Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.923362956444439
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40454v1
- PDF: https://arxiv.org/pdf/2612.40454v1
- Local PDF: pdf/2026-12-26_16_InstructCD_ A Unified Instruction-Following Frameworkfor Remote Sensing Change Detection.pdf

Remote-sensing change detection has diverged into four paradigms: binary, semantic, referring, and reasoning, each addressed by specialized models and increasingly driven by natural-language instructions. Existing unified models cover only part of this spectrum, merging binary and semantic detection or coupling detection with question answering, yet none handles all four paradigms in one model. We present InstructCD, an instruction-following framework that recasts every paradigm as one interface and extends referring change detection to simultaneous multi-category queries. A language query produces a set of <change> tokens, and each token decodes to a mask, so the number and meaning of the outputs follow the instruction. A multimodal large language model generates the queries, a Temporal Scale Adapter encodes pre-change, post-change, and difference evidence, and a Flexible Mask Decoder outputs a variable number of masks. To evaluate these tasks, we build directional semantic queries, the multi-category referring set SECOND-Ref, and InstructCD-29K, a four-level reasoning benchmark whose supervision is recomputed deterministically from ground truth. Under a protocol where every baseline uses the same or a larger image encoder, InstructCD achieves the best primary metric on all four paradigms, and one jointly trained model rivals per-task specialists. Per-target evaluation and shuffled queries confirm each mask matches its category.

## 17. CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps

- Authors: Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.870944434360317
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41338v1
- PDF: https://arxiv.org/pdf/2612.41338v1
- Local PDF: pdf/2026-12-26_17_CDLM-Solver_ Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps.pdf

Continuous diffusion language models (CDLMs) offer a promising approach to parallel text generation through iterative denoising. At inference time, a sampler turns the model's predictions into text, typically by simulating a probability-flow ODE. However, even accurate integration can produce incompatible combinations of individually plausible tokens when the model underestimates their dependence. We introduce CDLM-Solver, a training-free sampler that produces significantly better text from the same pretrained models with far fewer function evaluations (NFEs). By extrapolating changes in the model's predictions, CDLM-Solver strengthens feedback between positions. In a simple two-token model, we show how this feedback exploits learned dependencies. When the model is still undecided, feedback can strengthen a preference for a compatible pair while weakening one for a mismatched pair. By measuring how strongly positions influence one another, we identify a narrow range of noise levels in which to concentrate network evaluations for few-step generation. On LangFlow-OpenWebText, CDLM-Solver generates 1024-token passages in just 16 NFEs, running 45 times faster than 1024-step native sampling while more than halving generative perplexity at higher within-sample entropy. Blind LLM evaluations also favor CDLM-Solver over native sampling on both OpenWebText and LM1B. CDLM-Solver further transfers to FLM and two additional in-house CDLMs.

## 18. Mixing Beats Cross-Fitting: Multiview Ensembles for Multimodal Tabular Learning

- Authors: Renat Sergazinov, Georgii Bulgakov, Artem Babenko
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG, cs.AI, cs.CV
- Relevance: 2.864616988647439
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40043v1
- PDF: https://arxiv.org/pdf/2612.40043v1
- Local PDF: pdf/2026-12-26_18_Mixing Beats Cross-Fitting_ Multiview Ensembles for Multimodal Tabular Learning.pdf

In multimodal tabular learning, image and text columns are encoded with pretrained encoders, and the embeddings are then passed to a tabular head. Recent work has shown that fine-tuning the encoders on the target often improves performance. However, fine-tuning the encoder on the same set as the downstream tabular head introduces a distribution shift: the encoder overfits the training labels, so the head is fit on embeddings that are more predictive than the ones it sees at test time. Out-of-fold cross-fitting, which is the standard remedy for such leakage, does not carry over to embeddings, because separately tuned encoders embed rows into different spaces. We propose MMView for ensemble-based tabular heads such as tabular foundation models. Each member of the ensemble receives its embeddings either from a layer of the frozen encoder or from one of several LoRA adapters fine-tuned jointly in a single run. On the recent MulTaBench benchmark of image-text-table datasets, our method sets a new state-of-the-art and expands the cost-accuracy frontier.

## 19. Interpreting a multi-device brain foundation model with the Jacobian lens

- Authors: Sabrina Henry, Matthew J. Brookes, Jonathan Leach
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.8351648582249807
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39959v1
- PDF: https://arxiv.org/pdf/2612.39959v1
- Local PDF: pdf/2026-12-26_19_Interpreting a multi-device brain foundation model with the Jacobian lens.pdf

Brain activity can be measured with a range of recording devices, e.g.~electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). Although these can provide complementary views of the same underlying neural processes, analysis methods have largely been developed for each device in isolation. Recent foundation models trained on recordings from several devices offer a unified alternative, yet it remains unclear whether they learn representations common to these devices or encode each one separately. Here, we examine this question in the Universal Brain Model (UBM), which was pretrained on all five devices, with each training example coming from a single device. We adapt the Jacobian lens, a method developed to interpret language models, so that each layer of the UBM can be read in terms of the recorded brain signal. The lens closely predicts the signal decoded from the model's output at every layer, with a correlation of 0.93--0.99, and identifies a small set of directions on which this signal depends. We find that these directions are partly shared between EEG and both MEG and iEEG, with no evidence of this for fNIRS, and that matched directions tend to represent activity in the same frequency band. This sharing largely disappears when the weights of the model are randomised, but extends to EEG from other datasets, indicating that it is learned during training and does not require the devices to be recorded together. These results show that a foundation model can learn structure common to different devices without being trained to match simultaneous recordings, and demonstrate how the Jacobian lens can be adapted to examine what such models learn.

## 20. ERA-Rail: Training-Free Rail-Surface Defect Segmentation with Independent Region Decoding and Conservative Selection

- Authors: Yu Fang, Pan Tao, Tianrui Li, Fan Min, Xin Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.835010588273933
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40333v1
- PDF: https://arxiv.org/pdf/2612.40333v1
- Local PDF: pdf/2026-12-26_20_ERA-Rail_ Training-Free Rail-Surface Defect Segmentation with Independent Region Decoding and Conservative Selection.pdf

Pixel-level segmentation delineates rail-surface defects after frame-level screening to estimate damage extent and monitor deterioration. Supervised models excel under matched conditions, yet adapting them to new defect definitions or imaging setups requires fresh annotation and retraining. Frozen foundation models avoid task-specific training, though their masks remain sensitive to prompt placement, reflections, and image geometry. Local crops magnify small defects but risk clipping targets or admitting clutter, making candidate selection central. We present ERA-Rail, a training-free evidence-aware region assessment framework combining independent multi-scale region decoding with source-aware conservative selection. Frozen contrastive language-image pretraining retrieval and three-tier vision-language reasoning configure query analysis and log each decision. Query saliency and evidence contrast then propose geometry-adaptive regions, which the frozen Segment Anything Model 2 decodes separately. A deterministic selector replaces the whole-image anchor only when a local candidate group clears source-specific structural checks and an agreement margin. Across five pixel-annotated test sets (222 queries, with 47 box-only queries evaluated separately), ERA-Rail reaches 0.4460 Dice and 0.6106 precision, improving by +0.0241 Dice and +0.0646 precision over its anchor, outperforming advanced training-free methods, and exceeding Matcher by +0.1448 precision at comparable Dice. Controlled replays confirm that anchor-centred refinement drives most gains, while evidence contrast provides auxiliary recoveries.

## 21. CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training

- Authors: Peng Mi, Zhaoqing Wang, Enneng Yang, Li Shen, Tongliang Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 2.811825750976393
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40958v1
- PDF: https://arxiv.org/pdf/2612.40958v1
- Local PDF: pdf/2026-12-26_21_CoLES_ A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training.pdf

Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex capabilities poorly understood. To bridge this gap, we introduce \textbf{CoLES}, a continual learning evaluation suite spanning six heterogeneous tasks with 520K curated training examples. Building on CoLES, we investigate forgetting and plasticity across four LLMs, evaluating both classical continual learning methods and modern post-training paradigms. Our experiments yield four main findings: (i) shared LoRA learns less and forgets more than full fine-tuning; (ii) sequential full fine-tuning can yield positive backward transfer and outperform joint training by 1.31 points on Qwen3-4B; (iii) \emph{format hijacking} can mask retained capabilities, causing apparent forgetting without knowledge loss; and (iv) our proposed update-free, length-normalized gradient-based metric for task-specific plasticity exhibits an overall negative correlation with task performance.

## 22. Experimental design and scoring shape model rankings across biological AI benchmarks

- Authors: Tian Cai, Gangxuan Zhou, Zhong-Qi Fan, Alfred Wei Chieh Kow, Guo-Yue Lv
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.7855494158732217
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40659v1
- PDF: https://arxiv.org/pdf/2612.40659v1
- Local PDF: pdf/2026-12-26_22_Experimental design and scoring shape model rankings across biological AI benchmarks.pdf

Leaderboards guide the choice of AI models in biology, yet the reliability of their rankings has not been examined across the field. We treat biological benchmarks as experimental designs, whose tasks are few, related and different in kind, and analyze 16 configurations of six benchmarks spanning protein fitness and structure, single-cell analysis, genomics, pathology and drug discovery, with about 530 entrants and 840 tasks. No single best model could be identified in 12 of the 16 configurations, and rankings were less reliable for new kinds of task than for new experiments of the kinds already included. To compare sources of uncertainty in one unit, we rebuilt each leaderboard under alternative samples of experiments and scoring choices. Experimental design and scoring protocol reordered the leading models by similar amounts, and together changed a median of 16% of leading pairs. These changes fell mainly on differences that the benchmark had not resolved: resolved pairs were reversed in 4% of rebuilds on average, against 32% for unresolved pairs, and the new leader came from the original confidence set in a median of 99% of rebuilds. The same analysis shows which experiments are worth adding: in ProteinGym, assigning 50 new proteins to the least represented function types is projected to narrow the resolution by 27%, against 10% if present proportions are kept. Leaderboards should report sets of candidate best models and resolved differences, not only a single ranked list.

## 23. Chain-of-Thought Helps Multimodal LLMs See Through Degraded Images

- Authors: Chaerin Kong, Nojun Kwak
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.782716301781104
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40152v1
- PDF: https://arxiv.org/pdf/2612.40152v1
- Local PDF: pdf/2026-12-26_23_Chain-of-Thought Helps Multimodal LLMs See Through Degraded Images.pdf

Chain-of-thought (CoT) reasoning has advanced the problem-solving capabilities of large language models, yet its benefits for multimodal models remain mixed, particularly in visual spatial reasoning. In this work, we show that image quality is a key factor in understanding this discrepancy. Across five benchmarks, nine image degradation types, three severity levels and seven multimodal large language models, CoT better preserves accuracy than direct responses under image degradation, with gains that grow with severity. A paired-image analysis further shows that CoT increasingly preserves sensitivity to answer-changing visual differences under stronger degradation, supporting improved utilization of visual evidence. Further analysis of Gemma 3, Llama 3.2 and InternVL3 reveals differences in their reliance on reasoning traces and in the relationship between visual observation support and final answer correctness. We test this behavioral diagnosis through Observe-Align, a minimal intervention targeting unsupported observations and reasoning-answer inconsistencies. Our analysis shows that the intervention increases supported observations and reduces misalignment between reasoning and the final answer. Our findings clarify when explicit reasoning helps with imperfect visual evidence and how its behavioral bottlenecks can be addressed.

## 24. Astra-Attn: Adaptive Sparsity Through Routing and Allocation for Video Diffusion Transformers

- Authors: Wenqi Zeng, Haotian Ma, YuAng Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.7763362656776325
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40216v1
- PDF: https://arxiv.org/pdf/2612.40216v1
- Local PDF: pdf/2026-12-26_24_Astra-Attn_ Adaptive Sparsity Through Routing and Allocation for Video Diffusion Transformers.pdf

Sparse attention accelerates video diffusion by computing selected blocks exactly and approximating the rest. The same fraction of exact blocks can produce very different errors across heads and across generation requests. We introduce \textbf{Astra-Attn} (Adaptive Sparsity Through Routing and Allocation), a training-free method that uses the final dense warm-up step to estimate how each head's projected error changes with its allocation of exact blocks. Astra-Attn allocates a budget using these measurements and ranks blocks within each query row by pooled attention mass and key variation along the query direction. The allocation is fitted on the current request without an offline head table. At matched reference sparsities near 85\,\%, Astra-Attn improves PSNR to the dense output by 0.30--2.48\,dB over Sol-Attn across Wan2.1-14B, HunyuanVideo-13B and LTX-2.3-22B. It also yields the lowest LPIPS among the evaluated methods at these operating points. The fidelity gain also allows Astra-Attn to use higher sparsity at selected operating points, reducing generation latency while remaining closer to the dense reference than Sol-Attn. Code is available at \url{https://github.com/yuang-chen/Astra-Attn}.

## 25. Scalable Decentralized Training on Heterogeneous GPU Clusters

- Authors: Mohammad Abdul Basit, Adeem Jassani, Steve Reinhardt, Tharun Aditya Srikrishnan, Gerald Penn, Gabriel Weisz
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.DC, cs.AI
- Relevance: 2.7686284199032207
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.39911v1
- PDF: https://arxiv.org/pdf/2612.39911v1
- Local PDF: pdf/2026-12-26_25_Scalable Decentralized Training on Heterogeneous GPU Clusters.pdf

Large language models are typically trained on tightly interconnected, homogeneous GPU clusters, which requires large numbers of co-located accelerators and expensive, power-intensive networking. This makes it difficult to use compute that is spread across heterogeneous or geographically distributed environments. Distributed Low-Communication training (DiLoCo) offers an alternative: workers perform many local optimization steps before synchronizing, which enables training across decentralized, bandwidth-constrained clusters. Existing DiLoCo implementations, however, assume that every cluster has the same number of GPUs. In this work we extend DiLoCo to clusters of unequal size and heterogeneous hardware. We port the open-source Prime framework to AMD GPUs, show that cross-vendor training across AMD Instinct MI250 and NVIDIA V100 clusters matches a homogeneous run, and modify its device mesh so that clusters can contain different numbers of GPUs. To address the convergence problems caused by unequal compute throughput, we study throughput-based gradient weighting, learning-rate scaling, and a momentum look-ahead outer update. On Llama~2 models with 40M and 150M parameters across 8:1, 8:2 and 8:4 cluster configurations, these techniques train stably, and in the 8:1 setting every variant reaches a lower perplexity than an equal-sized synchronous DiLoCo baseline at the same global batch size. We also report two negative results: an asynchronous DiLoCo variant plateaus well above its synchronous counterpart, and a FedProx proximal term does not reduce local divergence enough to help convergence.

## 26. TorchSpec: A Framework for Disaggregated Speculative Decode Training

- Authors: Yubo Wang, Yinghui Liu, Qingyang Wu, Doğaç Eldenk, Yineng Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.DC, cs.LG
- Relevance: 2.7682908792057215
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40677v1
- PDF: https://arxiv.org/pdf/2612.40677v1
- Local PDF: pdf/2026-12-26_26_TorchSpec_ A Framework for Disaggregated Speculative Decode Training.pdf

Speculative decoding is a standard technique for accelerating inference of frontier large language models. Popular draft training algorithms, such as EAGLE-3 and DFlash, require target hidden states for every token and therefore a forward pass through a model with billions to trillions of parameters. For a frontier target such as Kimi-K3, a common data recipe contains about 300K samples of up to 64K tokens. Offline generation writes tens of terabytes of hidden states before draft training can begin. Changing the target checkpoint or the captured layers can require regenerating the entire set. In our Kimi-K3 configuration at 64K context, the target weights and the draft's training state under forward KL loss together exceed the available memory per GPU. Colocation also fixes the ratio of inference to training capacity, even though the bottleneck shifts across workloads. We present TorchSpec, a training framework for speculative decoding that disaggregates target inference and draft training into independently sized GPU pools connected by a store that streams target states through bounded memory. We also designed an offline replay mode for draft training algorithms that benefit from multiple epochs over the same data, such as DSpark and DFlash. We used TorchSpec to train the released Kimi-K3 drafts (EAGLE-3, DFlash2 and DSpark) at context lengths of up to 64K without writing hidden states to storage. A single DSpark training run processed about 2.18B input tokens in 1.1K GPU-hours. The DFlash2 draft improves serving throughput over non-speculative decoding by 2.1$\times$ at concurrency 1 and 1.16$\times$ at concurrency 32. TorchSpec's design also lays the foundation for online draft training where samples are collected from a running inference service.

## 27. GLUQuant: Leveraging Expert Activation Geometry for 2-Bit Diffusion MoEs

- Authors: Honjar Xing
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.7644691894656006
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40315v1
- PDF: https://arxiv.org/pdf/2612.40315v1
- Local PDF: pdf/2026-12-26_27_GLUQuant_ Leveraging Expert Activation Geometry for 2-Bit Diffusion MoEs.pdf

Diffusion language models denoise a whole canvas of positions at once, and the largest open ones are mixture-of-experts, which puts almost all of their weight in the expert tensors. In DiffusionGemma-26B-A4B they hold 90.4% of the text parameters and 45.7 of its 50.5 GB, so the experts are the memory bottleneck and thus quantising them is critical for model compression. That compression pays off up to a certain point. A roofline over the positions a denoising step presents bounds the width worth quantising to, since below it smaller tensors give no further speedup. For this model the bound is 2.07 bits, 26x higher than for an autoregressive decode, so what a diffusion MoE needs is a good two-bit quantiser. Our main finding is that those two bits should not be allocated evenly, because the two matrices of a GLU expert read opposite activation geometry. gate_up reads a subspace shared by every expert in its layer, while down_proj reads one private to each expert, overlapping no more than unrelated random subspaces do. The GLU causes this and not the router, and the same split appears in an autoregressive MoE. Shared structure is stored once per layer and private structure once per expert, so a private direction takes three times the bits of a shared one. We thus propose GLUQuant, which gives each matrix the basis its own geometry calls for and codes the residual with an E8 nested lattice that carries no side information at all. At 2.02 bits and without fine-tuning it compresses the experts 7.91x, brings the model to 10.6 GB, and runs the expert path 1.76x faster than bf16. It beats 2-bit GPTQ and expert-level mixed precision on all 8 tasks we score and a distillation-free QuIP# on 6, at fewer bits than any of them. On GSM8K it stays within 0.9% of dense. The format stores no calibrated state, so swapping the calibration corpus moves it 0.15 points where GPTQ moves 11.15.

## 28. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- Authors: Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 2.7597498634800646
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41334v1
- PDF: https://arxiv.org/pdf/2612.41334v1
- Local PDF: pdf/2026-12-26_28_NumericBridge_ Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale.pdf

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework for diagnosing and mitigating numerical discrepancies across inference, supervised fine-tuning, and reinforcement learning. Given a single natural-language request, an agent can autonomously adapt both environments, run experiments, identify the cause, implement and verify a fix, and draft an upstream pull request. We also establish an open community where developers extend shared cases with new measurements, tests, and fixes that agents can reuse in later investigations. By December 2026, the NumericBridge community had documented 1,109 cases, 677 issues, and 279 validated repairs. Contributors had also submitted 45 pull and merge requests to 21 upstream projects, with three already merged.

## 29. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- Authors: Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-24
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.7593851000096996
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.41368v1
- PDF: https://arxiv.org/pdf/2612.41368v1
- Local PDF: pdf/2026-12-26_29_RSI-Galaxy_ Evolve, Scale and Internalize Harness for General Agents.pdf

Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - Prompt, Plan, Tool, Memory, and Compact - per task via a bounded Generate $\to$ Analyze $\to$ Evolve loop. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy. Third, Internalize performs train-time harness distillation, converting diverse, high-efficiency passing traces - including hard cases unreachable by static retries - into one general agent via supervised fine-tuning. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. +4.48 pp), concentrated on non-Easy tasks. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs. 47.8% for static harness pass@4; 65.4% on 0/4 hard cases), cutting median turns 1.67$\times$ (40 $\to$ 24) and SFT length (155.9k $\to$ 126.6k). Internalized into Qwen3.6-27B, task-by-harness scaling beats Static Pass@4 across all three benchmarks - MCPMark 79.53 (vs. 73.23), AutomationBench 52.33 (vs. 47.17), and SkillsBench 62.92 (vs. 49.26; avg. 64.93 vs. 56.55) - under native harnesses.

## 30. The additive illusion of artificial intelligence in scientific discovery

- Authors: Chuling Wen, Weijie Liang, Annan Xiong, Jian Lu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: cs.AI, cs.CY, cs.LG
- Relevance: 2.7453289320781167
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.40334v1
- PDF: https://arxiv.org/pdf/2612.40334v1
- Local PDF: pdf/2026-12-26_30_The additive illusion of artificial intelligence in scientific discovery.pdf

Artificial intelligence now predicts experimental outcomes with high overall accuracy across many fields. However, high overall scores do not mean a model understands how factors interact; they can arise from predicting each factor alone. Here we audit five experimental domains spanning behavioural, catalytic, oncology, protein and single-cell benchmarks. We find an additive illusion: models predict single-factor effects accurately, yet setting their predicted interactions to zero lowers overall error beyond local training neighbourhoods or canonical priors. Neither scaling nor test-time reasoning closes this gap. Two factors obscure this limit: bounded scales such as 0-100% yields, and rival models sharing correlated errors where independent humans do not. In closed-loop experiments, selecting high-scoring combinations raises short-term output but focuses tests on strong single factors and misses top synergies. Effective discovery therefore requires separating single-factor optimisation from combinatorial exploration by retaining independent human judgment, complete controls and cross-model disagreement.
