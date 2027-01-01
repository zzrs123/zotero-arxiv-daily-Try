# Paper Daily Reading - 2027-01-01

## 1. Graph Neural Diffusion as the Prior for In-Context Node Classification

- Authors: Jeongwhan Choi, Woosung Kang, Sehun Lim, Noseong Park
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG, cs.AI
- Relevance: 3.4075559302375957
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47843v1
- PDF: https://arxiv.org/pdf/2612.47843v1
- Local PDF: pdf/2027-01-01_01_Graph Neural Diffusion as the Prior for In-Context Node Classification.pdf

Prior-fitted networks (PFNs) are pretrained on synthetic tasks sampled from a prior and make predictions on a new dataset in a single forward pass. Recently, PFN-based node classifiers have emerged as competitive models that classify the nodes of a new graph without training on it. For such models, the prior determines how the graph structure shapes the node features, and thus what the network can learn about graphs. However, the priors of existing PFN-based node classifiers either generate the features independently of the graph or only aggregate them over neighbours, and therefore produce a narrow range of the relations between features and graph structure found in real graphs. Graph neural diffusion views message passing as the integration of a diffusion equation on the graph, and subsequent work has proposed a variety of propagation schemes by adding terms such as reaction and advection. In this work, we propose GadrPFN, a PFN for node classification whose prior generates each task through graph neural diffusion. In each task, a node state on a random graph evolves under an advection-diffusion-reaction equation for a randomly drawn time, so that diffusion smooths the state along the edges and reaction sharpens it against them, and the node features are read from this state. GadrPFN is trained from scratch on about half a million synthetic tasks in about five hours on a single GPU, whereas the strongest in-context node classifiers build on tabular foundation models pretrained on far more data. On 28 benchmarks, GadrPFN achieves the best mean accuracy and average rank on both homophilous and heterophilous graphs.

## 2. SpatialStream: Internal Structure-Guided Adaptive Spatial Injection for Vision-Language Models

- Authors: Wanying Wang, Zeyu Ma, Yangchun Zhang, Mingang Chen, Yaxin Peng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 3.3463282592407015
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47836v1
- PDF: https://arxiv.org/pdf/2612.47836v1
- Local PDF: pdf/2027-01-01_02_SpatialStream_ Internal Structure-Guided Adaptive Spatial Injection for Vision-Language Models.pdf

Large Vision-Language Models (VLMs) have achieved remarkable progress in multimodal understanding, yet they still struggle with spatial reasoning. Recent efforts primarily enhance spatial capabilities by empirically integrating representations from 3D foundation models through external fusion or manually selected layer injection. However, these approaches overlook the internal structures of both VLMs and 3D foundation models, which determine where spatial information is needed and what geometric representations should be injected. Inspired by the two-stream hypothesis of human visual processing, we investigate the intrinsic differences in the internal processing of visual-semantic and spatial reasoning tasks in VLMs. Through attention analysis and representation interventions, we identify a fundamental structural deficiency: current VLMs lack a stable internal pathway for spatial processing. Motivated by this finding, we propose SpatialStream, an internal structure-guided adaptive spatial injection framework for VLMs. Specifically, we first localize spatial-demand structures within VLMs using a gradient-informed structured importance metric, and verify these structures correspond to unstable regions for spatial processing through topological consistency analysis. We then identify multi-level representations in 3D foundation models that are topologically stable and geometrically informative. Accordingly, SpatialStream performs targeted injection of the identified geometric representations into the localized spatially deficient regions within VLMs, thereby establishing an internal spatial processing pathway for enhanced spatial reasoning. Extensive experiments demonstrate that SpatialStream substantially improves the spatial reasoning capabilities of VLMs while preserving their general multimodal performance.

## 3. CausalMix: Benchmarking Hybrid Causal Discovery with Language Models

- Authors: Yuen Chen, Hari Sundaram, Han Zhao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.AI, stat.ME
- Relevance: 3.3245666813411825
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47348v1
- PDF: https://arxiv.org/pdf/2612.47348v1
- Local PDF: pdf/2027-01-01_03_CausalMix_ Benchmarking Hybrid Causal Discovery with Language Models.pdf

Classical causal discovery methods infer structure from numerical data. Large language models (LLMs) can also draw on prior knowledge about variables and causal mechanisms. Does combining these sources improve graph recovery? When variable names and samples suggest the same graph, a correct prediction alone cannot reveal which source the model used. We formalize hybrid causal discovery as graph recovery from semantic information, numerical evidence, or both. To measure the contribution of each source, we introduce CausalMix, a simulation and evaluation suite that lets us vary one source while holding the other fixed.
  We benchmark seven LLMs on 31 causal graphs. Adding samples to metadata raises GPT-6-Astra's mean directed-edge $F_1$ from 53.32% to 62.63%, above the 59.48% achieved by GIES, the strongest data-only method evaluated on every graph. On the 21 graphs where both methods use the same full sample budget, GPT-6-Astra trails GIES with metadata alone (59.18% versus 69.61%) but outperforms it with samples (74.65%). GPT-6-Astra leads on small graphs and rivals classical methods on mid-sized graphs. Its accuracy drops sharply on large graphs, where only one of 11 full-budget prompts fits its context window.
  To understand how GPT-6-Astra uses numerical evidence, we examine its predictions when labels are hidden or misleading. With anonymous labels, interventional samples help GPT-6-Astra distinguish cause from effect. When we change causal relationships but keep variable names fixed, GPT-6-Astra rejects most obsolete edges yet recovers only 52.13% of new edges. These findings motivate four open problems in building models that can reason over large datasets and recognize when numerical evidence warrants revising prior knowledge.

## 4. Benchmarking and Improving GraphRAG Methods Under Polysemous Scenarios

- Authors: Chenfeng Xu, Tao Gong, Qi Chu, Nenghai Yu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.258416637237347
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48147v1
- PDF: https://arxiv.org/pdf/2612.48147v1
- Local PDF: pdf/2027-01-01_04_Benchmarking and Improving GraphRAG Methods Under Polysemous Scenarios.pdf

Graph Retrieval-Augmented Generation (GraphRAG) has shown advantages in complex question answering tasks such as multihop reasoning, since it can organize external knowledge into knowledge graphs constructed by large language models. However, to preserve graph connectivity, existing GraphRAG methods often merge entity nodes with the same or similar surface names, potentially mixing knowledge about distinct concepts within a single node and introducing irrelevant information. To study this underexplored problem, we construct PolysemyQA, a question answering benchmark designed for polysemous scenarios, and evaluate multiple existing GraphRAG methods on it. Our findings reveal that polysemy leads to a clear drop in the answer accuracy of existing GraphRAG methods. We propose DeNoM, a plug-in method for reducing same-name entity noise. DeNoM decouples mixed entity knowledge into independently selectable nodes and filters irrelevant knowledge based on context, achieving finer-grained noise filtering. Experimental results show that DeNoM consistently improves the performance of multiple existing GraphRAG methods in polysemous scenarios while also boosting their performance on general question answering benchmarks such as HotpotQA, 2WikiMultihopQA, and MuSiQue.

## 5. Kill Matching: learning to generate structured data with killed Markov chains

- Authors: Kacper Wyrwal, İsmail İlkan Ceylan, Krzysztof Choromanski
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.1876197538709103
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48278v1
- PDF: https://arxiv.org/pdf/2612.48278v1
- Local PDF: pdf/2027-01-01_05_Kill Matching_ learning to generate structured data with killed Markov chains.pdf

Many structured objects can be built one step at a time, e.g. a molecule by adding atoms and bonds. New objects can be generated by a random walk that takes these steps until it is killed, returning its final state. We introduce Kill Matching, a scalable, simulation-free framework for learning such a walk. We derive it from first principles: the learning objective is determined by natural requirements, while the model class, killed Markov chains, is the smallest that can always reproduce the data distribution. Observed construction sequences provide a natural training signal, but Kill Matching also applies when only the final states are observed. In this case, we design the sequences conditional on their endpoint: as short as possible, which minimises the number of network calls, and otherwise of maximum entropy. On constrained graph generation, molecule generation and maximum independent set search, Kill Matching matches or outperforms discrete diffusion and flow models in sample quality, with fewer calls and 100% validity by construction.

## 6. Visualizing the Evolution of High-Dimensional Data with Temporal UMAP

- Authors: Maximilian Noichl
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 3.124350781755635
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48599v1
- PDF: https://arxiv.org/pdf/2612.48599v1
- Local PDF: pdf/2027-01-01_06_Visualizing the Evolution of High-Dimensional Data with Temporal UMAP.pdf

Nonlinear dimensionality reduction is a crucial tool for exploring complex, high-dimensional datasets across the sciences. Such data often represent an evolution over time, in which groups shift, split, diverge, or recombine. Yet few methods display such data in a way that is faithful both to the structure of the dataset and to its temporal organization, such that the evolution of its structure becomes apparent at a glance. We introduce Temporal UMAP, a small and cheap modification of the UMAP dimensionality reduction algorithm that adds a loss for temporal reconstruction, allowing high-dimensional data to be visualized in two dimensions such that one dimension serves as an interpretable time axis. We demonstrate the method on a wide range of datasets drawn from culture, the scientific literature, single-cell genomics, and interpretability research, as well as on simulated data, show that it recovers structure better than existing solutions to this problem, and give indications for best practices.

## 7. CellCodex: An LLM-Based Virtual Cell for Genetic and Pharmacological Perturbations

- Authors: Mutian Hong
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: q-bio.GN
- Relevance: 3.112467504053524
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48313v1
- PDF: https://arxiv.org/pdf/2612.48313v1
- Local PDF: pdf/2027-01-01_07_CellCodex_ An LLM-Based Virtual Cell for Genetic and Pharmacological Perturbations.pdf

Predicting how genetic knockdowns and small-molecule drugs remodel cellular transcription is a central challenge for virtual cell modeling. Existing expression-space models rely on measured baseline profiles ($μ_0$) for each query cell line, limiting use on unprofiled lineages and often blurring gene-level specificity on unseen targets. Frontier large language models (LLMs) carry extensive biological knowledge for perturbation reasoning, yet direct prompting still yields low whole-transcriptome differential expression accuracy. Here we present CellCodex, a training-free virtual cell built on a frozen LLM that predicts directional differential expression for genetic and chemical perturbations without task-specific training or baseline profiles for unseen cell lines. Offline, CellCodex organizes training screens into a quantitative experimental database and compiles a hierarchical reference handbook via iterative prediction-error reflection followed by full-corpus synthesis across pathways, assay platforms, and training cell lines. At inference time, frozen GPT-6.3-Astra queries both resources over up to three rounds of tool use and outputs ranked upregulated and downregulated gene lists. Across 960 held-out perturbations spanning 560 CRISPRi knockdowns and 400 Tahoe-100M drug treatments, CellCodex raises directional F1 2.45-fold over direct prompting on genetics (16.53 vs. 6.76) and 17.6-fold on drugs (27.53 vs. 1.57). It ranks first on all twelve genetic metrics against nine task-specific baselines, achieves the highest within-cell-line discrimination on held-out compounds (0.610) while outperforming all neural and bio-embedding baselines in directional F1 on seven of eight training cancer lines, and autonomously selects biologically homologous training cell lines for unprofiled lineages.

## 8. LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction

- Authors: Yuefei Chen, Tao Jiang, Eric Chen, Bryan Tor, Xiaodong Lin, Ruixiang Tang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 3.099392641303961
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47326v1
- PDF: https://arxiv.org/pdf/2612.47326v1
- Local PDF: pdf/2027-01-01_08_LLM Extractor Errors Are Not Random_ Protagonist Bias in Knowledge Graph Extraction.pdf

Large language models have become the prevalent tool for building knowledge graphs from scientific literature. It turns unstructured text into entity-relation graphs which enhance literature-based discovery, biomedical question answering, and drug repurposing. However, the resulting graphs remain far from complete and accurate, and common remedies such as sampling and voting implicitly treat extraction errors as independent noise. Through cross-corpus error analyses, counterfactual experiments, and mechanistic analyses, we show that these errors are structured: relations between a document's supporting entities are extracted systematically worse than those involving its most-mentioned entity, its protagonist. We trace this to the entity's document role, which includes its title identity, mention frequency and context. This role, not just the sentence that states the relation, shapes whether the model opens a relation with it and inflates the model's confidence, so frequency- or confidence-based selection reinforces the bias. We therefore separate proposing relations from selecting them: an evidence-anchored extractor re-reads each document sentence by sentence to propose candidates, and a selector keeps only those supported by local evidence. On BioRED, this improves Qwen3.5-27B by 0.07 F1 over standard fine-tuning and raises supporting-entity precision from 0.54 to 0.68. Because these errors follow each entity's document role rather than chance, they can be predicted and targeted. Our findings call for treating extraction errors as a predictable product of document structure rather than as noise to be averaged away.

## 9. SHIFT: Variance-aware Flow Transport in Gene Space for Single-Cell Perturbation Response Prediction

- Authors: Yucheng Guo, Haotian Zhang, Jun Wang, Bozhen Hu, Chonghang Ye, Yujie Yang, Qirong Yang, Xiaoming Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-23
- DOI: Unavailable
- Categories: q-bio.QM, cs.LG
- Relevance: 3.082468563110136
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47357v1
- PDF: https://arxiv.org/pdf/2612.47357v1
- Local PDF: pdf/2027-01-01_09_SHIFT_ Variance-aware Flow Transport in Gene Space for Single-Cell Perturbation Response Prediction.pdf

Predicting how a cell's transcriptome responds to a perturbation, such as a gene knockdown, a drug, or a cytokine, is a central task for virtual cell models. Most recent methods treat it as distribution matching: they move a population of control cells toward the perturbed population and train with a population-level loss such as maximum mean discrepancy (MMD). Such losses constrain the population as a whole but say little about the response of each gene, so a model can satisfy them while predicting nearly the same response for every perturbation. Single-cell data are also zero-inflated: about half of all expression values are exactly zero, and a continuous generative model cannot produce them. We present SHIFT (Set-level High-dimensional In-silico Flow Transport), a flow-matching model that transports observed control cells to perturbed cells directly in gene expression space. SHIFT conditions the flow on perturbation priors from biological networks and protein language models, fused either by summation or by a learned attention query. Fold-change losses keep the predicted responses from collapsing toward an average, and a separately trained hurdle decoder restores exact zeros and per-gene variance. We evaluate SHIFT on genetic, small-molecule, and cytokine screens. In few-shot cell-line transfer on the Replogle screen, SHIFT scores best on most of the selected metrics, including the VCC 2026 score. On the Tahoe and IREA screens, which test unseen cell lines and unseen cytokines, it recovers the true differentially expressed (DE) genes better than the baselines. Our analysis also brings out two failure modes that aggregate metrics hide: response collapse, in which distinct perturbations receive nearly identical predictions, and poor modeling of the exact zeros that account for much of the variance in single-cell data.

## 10. When Do Spatial Relations Become Predictable in Diffusion Models?

- Authors: Song Yan, Wei Zhai, Zixun Fang, Yawen Shao, Chenfeng Wang, Tao Zhang, Min Li, Zheng-Jun Zha
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 3.0199132004980895
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47597v1
- PDF: https://arxiv.org/pdf/2612.47597v1
- Local PDF: pdf/2027-01-01_10_When Do Spatial Relations Become Predictable in Diffusion Models.pdf

Understanding how visual information emerges and evolves during generation is essential to explaining how diffusion models work and reducing inference costs. Researchers often track this process by predicting final outcomes from intermediate representations. Prediction accuracy, however, depends on both the representation and how it is read out. We study spatial relations using a framework that separates these two factors. Transferring fixed predictors across denoising steps shows that early gains in spatial predictability largely arise as the evolving representations become easier to read. The signal distinguishing final layouts is stronger in the text stream of SD3.5-Medium and the image stream of FLUX.1-dev. Late in FLUX.1-dev, two readouts of identical activations follow markedly different trajectories, ending 19.55 percentage points apart in accuracy. These findings show how denoising stage, modality, and readout choice jointly shape our ability to track spatial representations and anticipate generation outcomes.

## 11. FidOpt: A frictionless research exchange for biomedical imaging

- Authors: Valentin Boussot, Matthew McCormick
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.990725133783563
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48856v1
- PDF: https://arxiv.org/pdf/2612.48856v1
- Local PDF: pdf/2027-01-01_11_FidOpt_ A frictionless research exchange for biomedical imaging.pdf

To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper does this again, and a little differently: of the 111 papers on image registration and synthesis at MICCAI 2024 and 2025, we found only eight that use even one dataset with the same split as another paper on the same task. Results produce more doubt than trust. Progress built from previous results is severely impaired. While code and data are now commonly shared, reproducibility is elusive in practice. Recent developments in empirical machine learning owe their pace to the opposite, which Donoho calls a frictionless research exchange: shared data, code that re-executes, and challenges with a public leaderboard. We present FidOpt, an AI agent-enabled dynamic benchmark built to be that exchange for biomedical image analysis. FidOpt puts the three practices in one place: a corpus built once from public datasets, every method is an application at a pinned version that anyone can run again, and challenges that do not close, with one scorer and public leaderboards. It takes the whole evaluation off a researcher's hands, or an agent's, and keeps scoring the same for everyone. An exchange that a field optimizes against has to be trusted: AI systems learn a task as easily as it can be verified, the verifier's law, and a measure made a target is exploited wherever it is wrong, Goodhart's law. FidOpt therefore holds ten rules, under which trust rests on execution, not on secrecy, and the measure can be improved as well as the methods. At release it holds 355 public datasets with 6,786 test cases, and 74 methods and published variants. This paper sets out the vision and the rules. Website: https://fidopt.io

## 12. Per-Relation Reliability of LLM-Based Knowledge Graph Extraction: A Verification-First Study on Scientific Abstracts

- Authors: Shandong He, Kenji Ono
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.AI, cs.CL
- Relevance: 2.9904289597534337
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48295v1
- PDF: https://arxiv.org/pdf/2612.48295v1
- Local PDF: pdf/2027-01-01_12_Per-Relation Reliability of LLM-Based Knowledge Graph Extraction_ A Verification-First Study on Scientific Abstracts.pdf

LLMs can extract triples for knowledge graphs, but some relation types may be less reliable than others. We extracted six relation types from 200 arXiv computer-science abstracts. One annotator checked 360 triples from 155 abstracts against the source text. Precision ranged from .45 to .75 across relations (cluster-adjusted $p=.012$). IMPROVES_OVER reached .75, while ADDRESSES_TASK reached only .45. In 60% of the errors, both entities appeared in the text, but the relation between them was not supported. Two LLM judges accepted 86-90% of triples, compared with 65% for the human annotator. Using the same labeled sample, we found that checking the three least reliable relation types covered 62% of errors while checking half the triples. These results may help prioritize human review. They are limited to one corpus and one annotator.

## 13. Prune in Token Space, Recover in Logit Space: Residual Visual Compression for Efficient Diffusion VLMs

- Authors: Xiang Xia, Donglai Li, Cheng Yan, Wuyang Zhang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.AI, cs.LG
- Relevance: 2.9588895239111213
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48193v1
- PDF: https://arxiv.org/pdf/2612.48193v1
- Local PDF: pdf/2027-01-01_13_Prune in Token Space, Recover in Logit Space_ Residual Visual Compression for Efficient Diffusion VLMs.pdf

Diffusion vision-language models (dVLMs) repeatedly process numerous visual tokens during denoising, incurring substantial inference cost. Visual token compression reduces this cost, but aggressive pruning can discard fine details and merging can blur spatial distinctions. In parallel masked diffusion, one full-resolution step predicts logits for all answer positions simultaneously. Exploiting this property, we keep Step~1 uncompressed, formulate compressed decoding as residual logit estimation, and propose Residual Visual Compression (ReVC), a training-free framework built on \emph{dual-space decoupling} between token-space compression and logit-space recovery. ReVC measures the Step~1 logit residual via one compressed reference forward and reuses it across steps while compressed tokens track contextual updates. Theoretically, at shared states, residual reuse cancels reference bias to isolate visual--context interaction drift, which governs KL divergence and competitor margins. Across four dVLMs and nine benchmarks, ReVC improves accuracy by $17.7\%$ relative to RedVTP at $90\%$ nominal compression, retaining $97.5\%$ of full-resolution accuracy at $2.71\times$ speedup. On long-sequence generation, ReVC reaches the lowest hallucination and highest recall among compared compressors with $94.5\%$ final-answer retention at $1.96\times$--$2.02\times$ speedup.

## 14. TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents

- Authors: Qiutong Chen, Tingjie Wu, Xinrui Yang, Jianing Geng, Zheli Liu, Carl Yang, Qingkai Zeng
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CL, cs.AI
- Relevance: 2.9551381732098547
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48189v1
- PDF: https://arxiv.org/pdf/2612.48189v1
- Local PDF: pdf/2027-01-01_14_TraCo_ Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents.pdf

Despite efforts to satisfy the information needs of large language model (LLM) agents, search itself can give rise to new needs that go unrecognized. Our analysis shows that dependencies across search steps can reveal these needs before agents actively pursue them. Many approaches rely on LLMs to infer these dependencies from interaction histories, but LLMs often struggle to integrate evidence scattered across long contexts. A similar challenge arises in incremental program analysis, where compilers trace dependencies after a local edit to identify and recheck affected code elsewhere. Drawing on this principle, we propose TraCo, which organizes search trajectories around cross-step dependencies to recognize emerging information needs. Structural analysis links new findings to earlier ones that may warrant reexamination, while semantic analysis reassesses them together to determine what to verify and why. Across three benchmarks and two LLMs, TraCo consistently outperforms the strongest baseline on the primary task metrics by up to 10.45 percentage points. Further analysis shows that TraCo can recognize new reasons for revisiting the same question.

## 15. DrTab: Adapting Tabular Foundation Models for General, Industrial, and Scientific Applications via Diagnosis, Revision, and Re-reading

- Authors: Boxiao Wang, Yutang Ge, Shuo Ma, Yuchuan Chen, Yu Zeng, Si'an Chen, Hanzheng Li, Yaning Cui, Zheng Zhang, Ping Zhang, Yuanwang Zhang, Changhao Nai, Xueqing Chen, Jiarun Liu, Xiaohong Ji, Shangqian Chen, Peng Jin, Jiankun Wang, Tianci Yangfeng, Hongshuai Wang, Kai Li, Linfeng Zhang, Weinan E, Guojiang Zhao, Zhifeng Gao
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.950961964844918
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47794v1
- PDF: https://arxiv.org/pdf/2612.47794v1
- Local PDF: pdf/2027-01-01_15_DrTab_ Adapting Tabular Foundation Models for General, Industrial, and Scientific Applications via Diagnosis, Revision,.pdf

Across science and industry, research teams often have limited experimental data and lack the resources to develop a predictive model for each new task. A single tabular foundation model (TFM) can combine domain representations with these observations through in-context learning. Can the model determine from the training table alone whether and how far to adapt? Each label serves as a prediction target for its own row and as context for other rows. Label noise can affect gradients in opposite directions through these two roles, biasing estimates of adaptation gains. Excluding validation rows at inference reduces the available context. We introduce DrTab, a method for task-time adaptation with a frozen backbone. Blinded diagnosis evaluates each update on rows that did not guide it and produces an evidence score. Evidence-paced revision uses this score to select a stopping point or retain the frozen model. Consensus re-reading combines predictions from the selected low-rank adapters using the full training table as context. Under regularity and context-stability assumptions, we derive a lower bound on the gain from full-context deployment and establish near-optimality of step selection among the evaluated candidates. We evaluate DrTab on 94 general tabular benchmarks across five TFM backbones. DrTab improves both Elo and rank on all four TabArena-v0.1 leaderboards for every backbone and outperforms matched fine-tuning baselines on average. Across 145 splits, the Spearman correlation between the evidence score and test gains is 0.65 for TabICLv2 and 0.71 for TabSwift. We further evaluate DrTab with domain representations on 39 tasks across six industrial and scientific domains. Among methods with complete task coverage, DrTab achieves the best mean rank in both closed-loop reaction optimization and MoleculeNet.

## 16. Object-side Representation Engineering: Social Representations and their Function in Large Language Models

- Authors: Jiaxing Wu, Wenqi Zhang, Yucheng Wang, Rui Lin, Guancheng Zhou, Junping Zhang, Min Zhang, Xipeng Qiu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: cs.CL, cs.CY, cs.GT, cs.LG, cs.MA
- Relevance: 2.911521122847854
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.27167v2
- PDF: https://arxiv.org/pdf/2612.27167v2
- Local PDF: pdf/2027-01-01_16_Object-side Representation Engineering_ Social Representations and their Function in Large Language Models.pdf

Large language models now interact extensively with humans and each other, raising concerns for multi-agent safety. However, little is known about how models internally represent their social counterparts or how those representations affect their behavior. We study social representations: a model's internal social impressions of other entities. We introduce object-side representation engineering (ORepE), which extracts linear directions in activation space that encode how models perceive a given object. Using ORepE, we recover social representations of 170 traits such as helpfulness and competence in three open models up to 70B parameters. These representations agree with human impressions of specific characters and follow a human-like structure organized around valence and dominance. They are also entity-bound: intervening on one entity changes how the model perceives it while barely affecting other entities in the context. Our key finding is that these representations causally affect behavior. Steering them changes whom a model turns to for help, biases an LLM auditor's code reviews, and can sustain or break tacit collusion in strategic games. LLMs thus maintain structured, manipulable social representations, with direct implications for multi-agent safety. We illustrate the potential of ORepE as a general new lever for AI transparency.

## 17. S$^2$-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models

- Authors: Zeqiang Zhang, Zhao Yang, Julian Zeitler, Fabian Wurzberger, Maximilian Otte, Xinrui Zu, Jacob Eeuwe Kooi, Lincen Yang, Shujian Yu, Daniel Alexander Braun
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.LG
- Relevance: 2.903489601103866
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48468v1
- PDF: https://arxiv.org/pdf/2612.48468v1
- Local PDF: pdf/2027-01-01_17_S$^2$-JEPA_ Self-Indexed Slots for Reconstruction-Free Structured World Models.pdf

Joint-embedding predictive architectures (JEPAs) enable effective model-predictive control in latent space without decoders, rewards, or pixel reconstruction. However, standard single-vector embeddings compress visual scenes into monolithic representations, exposing no internal spatial structure or object-level correspondence. Existing structured alternatives address this limitation by relying on pixel decoders, explicit temporal trackers, or heavy pretrained foundation models. In this work, we demonstrate that persistent slot identity can emerge purely from an ordered slot architecture coupled with a non-contrastive predictive objective, where slot index $n$ binds to the same physical entity across independently encoded frames without requiring any auxiliary machinery. We introduce S$^2$-JEPA, an end-to-end, reconstruction-free world model that represents each frame as an ordered set of keypoint slots. Trained strictly from scratch without decoders or pretrained features, S$^2$-JEPA matches its single-vector baseline (LeWM) across standard benchmarks with fewer parameters and faster planning speed. Furthermore, this keypoint formulation resolves single-vector failure modes on multi-object environments and achieves remarkable visual robustness under out-of-distribution goal recoloring, offering an efficient and structurally interpretable path for latent-space planning.

## 18. DecoDLM: Decoupled Representations and Minimax Scheduling for Continuous Diffusion Language Models

- Authors: Jiawei Jiang, Zhaoxiang Zang, Zhengtao Yu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.9001614534240328
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47820v1
- PDF: https://arxiv.org/pdf/2612.47820v1
- Local PDF: pdf/2027-01-01_18_DecoDLM_ Decoupled Representations and Minimax Scheduling for Continuous Diffusion Language Models.pdf

Continuous diffusion language models must simultaneously evolve a continuous latent state and predict discrete tokens from bidirectional context. We introduce DecoDLM, a continuous diffusion language model that decouples the representations for these two roles and coordinates joint supervision across noise levels. DecoDLM maintains a low-dimensional channel embedding table defining the Gaussian diffusion space and a high-dimensional output embedding table parameterizing the contextual token classifier. Under the same predicted token distribution, DecoDLM computes the expected channel and output embeddings and concatenates them as a dual-table self-conditioning input. A variational objective trains both the channel table and the predictor, whereas auxiliary cross-entropy updates only the predictor, preserving channel geometry while enriching output embeddings. Because both objectives share noisy observations, DecoDLM learns the noise endpoints via the variational bound and adapts the interior sampling density via a minimax objective that minimizes the larger of the relative second moments of the diffusion loss and the joint token-classifier gradient, using uniform time quantiles of this learned density to form the generation grid. On LM1B under the aligned LangFlow protocol, our 113.3M-parameter DecoDLM achieves a continuous-time variational perplexity bound of 37.34 compared with 44.2 for LangFlow, and lowers GPT-2 Large generative perplexity to 78.26 with deterministic ODE sampling and 55.28 with DDPM ancestral sampling, compared with 92.3 and 59.4 for LangFlow. Diagnostic analyses further indicate that the learned schedule simultaneously lowers and balances both relative second moments relative to uniform sampling, and that the output table acquires markedly stronger lexical structure than the channel table.

## 19. General-purpose LLMs outperform protein foundation models in designing protein circular permutation

- Authors: Yikun Zhang, Kaiyi Jiang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.AI
- Relevance: 2.882464097962279
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48402v1
- PDF: https://arxiv.org/pdf/2612.48402v1
- Local PDF: pdf/2027-01-01_19_General-purpose LLMs outperform protein foundation models in designing protein circular permutation.pdf

General-purpose large language models (LLMs) have shown emerging capabilities in protein design, yet their utility remains unclear for tasks where specialized protein models already excel. Here, we ask whether general-purpose LLMs can outperform specialized models on a protein design task that remains challenging for existing approaches. We examined a protein circular permutation task, which requires identifying positions at which new termini can be introduced while preserving protein function. Across 527 experimentally characterized sites in nine proteins, we systematically evaluate SplitSeek-Pro, a state-of-the-art customized predictor of circular permutation sites, alongside AlphaFold 3, ESMFold2 and predictors trained on protein language model embeddings. Structure prediction models frequently recover native-like structures for nonfunctional variants, while specialized predictors show substantial variation in performance across proteins and evaluation metrics. We then benchmark 21 configurations of general-purpose LLMs from the Claude, GPT and Gemini families across nine evaluation settings. Among 210 benchmark entries, GPT-6.3-astra achieves the best average rank across four evaluation metrics, outperforming all specialized predictors in the overall ranking. These findings suggest that general-purpose LLMs may offer advantages in protein design tasks that remain challenging for specialized biological models.

## 20. An AI framework for virtual spatial multi-omics and population-scale cancer discovery

- Authors: Wenhui Lei, Yan Cui, Yinuo Xu, Peixian Liang, Aaron T. Mayer, Alexandro E. Trevino, Dana Pueschl, Susan M. Domchek, Anupma Nayak, Andrew K. Godwin, Phuong L. Mai, Rohit Bhargava, kConFab Investigators, Paul A. James, Antonis C. Antoniou, Georgia Chenevix-Trench, Yanxiang Deng, Mingyao Li, Shunsuke Koga, Maria V. Rossi, Wei Du, Selemon M. Walle, Anna Davidian, Daniel Akuma, Niaz Z. Khan, Katherine L. Nathanson, MacLean P. Nasrallah, Zhi Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-16
- DOI: Unavailable
- Categories: q-bio.QM
- Relevance: 2.8769400715360884
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47331v1
- PDF: https://arxiv.org/pdf/2612.47331v1
- Local PDF: pdf/2027-01-01_20_An AI framework for virtual spatial multi-omics and population-scale cancer discovery.pdf

Spatial and multi-omic profiles are informative for cancer prognosis and treatment response, but their cost limits their use in clinical cohorts, where routine hematoxylin-and-eosin (H&E) slides are widely available. We present Paladin, an artificial intelligence model that infers spatially aligned genomic, epigenomic, RNA and protein profiles from H&E slides, trained on 38.9 million histology patches paired with bulk and spatial multi-omic measurements. Paladin outperformed existing methods in spatial and bulk benchmarks, with up to 71% higher accuracy for spatial protein prediction and up to 2.9-fold higher accuracy for bulk molecular prediction. Pooled across ten independent clinical cohorts (1,643 patients), survival risk learned from Paladin profiles across cancers improved prediction, whereas risk learned from histology features did not ($P=0.017$). In these cohorts, low-risk patients had higher immune activity and high-risk patients more aneuploidy, and inferred RNA programs had the same survival associations as measured RNA. Paladin profiles also improved classification of ten molecular states, including microsatellite instability and tumor mutational burden (pooled AUROC, 0.817 versus 0.744), and, in preliminary analyses, response models transferred to external anti-HER2 and checkpoint-blockade cohorts. Spatial analysis identified niches associated with grade, survival and copy-number burden. In summary, Paladin shifts spatial multi-omic research from experimentally profiled cohorts to population-scale clinical investigations, opening new opportunities to discover and evaluate molecular determinants of cancer outcomes using routinely collected histology.

## 21. TraceVista: Understanding Agent Trajectories through Hierarchical Cognitive Compression

- Authors: Wanqi Yang, Xia Chen, Mei Xie, Yutao Bai, Qilong Huang, Junqi Chen, André Borrmann, Shiwei Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.AI, cs.LG
- Relevance: 2.8513561294447247
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47526v1
- PDF: https://arxiv.org/pdf/2612.47526v1
- Local PDF: pdf/2027-01-01_21_TraceVista_ Understanding Agent Trajectories through Hierarchical Cognitive Compression.pdf

As language agents take on increasingly complex tasks, human work shifts from execution to understanding, reviewing, and guiding how agents carry them out. Yet linear logs of reasoning, tool calls, and outputs make it difficult to reconstruct how agents reached their decisions. Under delivery pressure, gaps in understanding can accumulate as cognitive debt. We therefore introduce hierarchical cognitive compression, a method that reduces the amount of information presented at a given level of inspection while preserving access to the original evidence. The method organizes lengthy execution records into interconnected conceptual representations that users can progressively expand. We implement this method in TraceVista, an interactive visualization system that supports hierarchical exploration and evidence-grounded dialogue. It organizes heterogeneous logs into interconnected hierarchical summaries linked to the original records. Users can explore four levels of granularity through a zoomable visualization, switching between execution-order and version-tree views. They can also ask a large language model about any node or the entire trajectory and follow citations back to the original evidence. TraceVista helps users decide whether to trust an agent run and which steps to check without reading the whole log. Hierarchical cognitive compression thus offers a practical way to support human oversight as agent trajectories grow longer.

## 22. Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers

- Authors: Seungwon Ha, Mujeen Sung, Donghee Choi
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.IR, cs.AI, cs.CL
- Relevance: 2.821096878679467
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47634v1
- PDF: https://arxiv.org/pdf/2612.47634v1
- Local PDF: pdf/2027-01-01_22_Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers.pdf

Query expansion helps retrieval by adding external knowledge to the query. Knowledge graphs (KGs) offer such knowledge as individual facts. However, expansion knowledge is often appended to the query. The appended text can dilute the original query and cause query drift, a shift away from the original intent. Gains are therefore unstable, and performance degrades on many queries. Existing KG-based query expansion methods share this problem: they condense the retrieved facts into a single passage that is appended to the query or interpolated with its embedding, and they either disturb the query or bring only small gains. We propose KG-Steer, a novel training-free method that uses activation steering to add KG knowledge to the query inside the retriever instead of in its input. For each query, KG-Steer groups retrieved triples into knowledge units and asks a large language model to score how useful each unit is for retrieval. KG-Steer then builds one steering vector per unit and adds the score-weighted sum of the vectors to the retriever's hidden representation of the query. On four benchmarks with four dense retrievers, KG-Steer achieves the best retrieval score in 12 of 16 settings and the best robustness index, which compares the numbers of improved and degraded queries, in 12. Appending the same knowledge as text is less effective in most settings, which shows that how the knowledge is added matters, not only what is added.

## 23. Causal Discovery from Batched Marginal Tables: Information loss, sharp thresholds and finite-sample recovery

- Authors: Wenrui Liu, Fei Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.IT, cs.LG, stat.ML
- Relevance: 2.818883077639799
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47709v1
- PDF: https://arxiv.org/pdf/2612.47709v1
- Local PDF: pdf/2027-01-01_23_Causal Discovery from Batched Marginal Tables_ Information loss, sharp thresholds and finite-sample recovery.pdf

Each batch of independent observations is released as several marginal tables. They share the same rows, but the row identifiers are lost. We prove a uniform two-sided comparison between the Bhattacharyya distance of two such releases and a weighted sum of squared marginal differences. In a batch of size $m$, a marginal requiring $r$ tables to cover its variables receives weight $m^{2-r}$. The comparison holds for arbitrary overlaps on fixed finite alphabets with row masses bounded below. It yields cellwise minimax rates and a sharp recovery threshold for faithful, causally sufficient directed acyclic graphs of maximum indegree $k$. A single estimator recovers the Markov equivalence class at every fixed law exactly when the accumulated weight diverges for every set of $k+1$ variables. We give a finite-sample guarantee in terms of a graph score gap, a streaming estimator and a penalized search. Averaging redundant covers substantially improves two-table reconstructions in some experiments. With only singleton tables, exact recovery can remain rare even after all negative probabilities have been removed.

## 24. Segment-Level Reward Optimization for Temporally Grounded and Fine-Grained Video Descriptions

- Authors: Awais Rauf, Ahmed Hasssan, Gabriel Weisz, Gregory Slabaugh
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CV, cs.AI
- Relevance: 2.7859672194495557
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48287v1
- PDF: https://arxiv.org/pdf/2612.48287v1
- Local PDF: pdf/2027-01-01_24_Segment-Level Reward Optimization for Temporally Grounded and Fine-Grained Video Descriptions.pdf

As large language models (LLMs) based agents increasingly serve as interfaces for retrieving and reasoning over multimodal information, structured video descriptions offer an efficient textual representation of video content. Existing approaches to dense video captioning primarily rely on supervised fine-tuning (SFT) with curated instruction-response data, which is costly to scale and can limit generalization by optimizing against fixed annotations. Reinforcement learning (RL) offers an alternative through reward-based optimization, but recent advances in video understanding have largely focused on query-specific objectives. Unlike query-specific tasks, generating open-ended descriptions requires identifying distinct events amid complex spatiotemporal dynamics, preserving fine-grained visual details from redundant video content, and avoiding repetition and degeneration during long-form generation. To address these challenges, we propose SegDetail, a decoupled reinforcement learning framework that combines sparse temporal supervision with segment-level visual feedback to improve the generation of event-driven video descriptions. To this end, we introduce three complementary rewards for evaluating generated descriptions: a temporal localization reward that leverages sparse grounding annotations to encourage accurate event boundaries, a teacher-based segment-level reward that uses privileged visual information and token-constrained scoring to assess fine-grained details, and a binary degeneration reward that penalizes repetition and structural violations. Extensive experiments across five temporal grounding benchmarks demonstrate that our method generates more informative and temporally grounded descriptions, improving description-based localization performance over the base model by 17.6, 9.1, and 4.7 percentage points in R1@0.3 on QVHighlights, Charades-STA, and TVGBench, respectively.

## 25. Win the Whole, Not Every Individual: Efficient Compression of a Multi-Agent System

- Authors: Wenxi Gan, Fan Gao, Cong Cao, Fenglei Fan
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-27
- DOI: Unavailable
- Categories: cs.MA, cs.AI
- Relevance: 2.764923045586346
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47318v1
- PDF: https://arxiv.org/pdf/2612.47318v1
- Local PDF: pdf/2027-01-01_25_Win the Whole, Not Every Individual_ Efficient Compression of a Multi-Agent System.pdf

Multi-agent systems are a powerful paradigm for tackling complex tasks by coordinating specialized large language model (LLM) agents that reason independently toward shared goals. Compared to a single model, hosting multiple foundation models simultaneously imposes severer GPU memory bottlenecks, especially at the edge. However, existing compression techniques mainly consider isolated models, ignoring the interplay among different models within the system. We first study why multi-agent compression should be optimized jointly at the system level. We then formulate system-level multi-agent compression as a constrained discrete resource allocation problem, abstracting compression choices into plug-and-play, model-agnostic candidate pools that maximize end-to-end task performance under a shared memory budget. To solve this combinatorial black-box search, we propose CAMP, a Constraint-Aware Multi-Agent ComPression framework combining offline resource lookup for zero-cost infeasibility screening, a preference-ranking surrogate sampler to focus search on promising feasible regions, and fresh-seed reevaluation with memory-aware selection to reduce selection bias. On a ten-agent workflow, CAMP discovers a mixed-precision configuration achieving 63.4\% accuracy on mathematics tasks---outperforming both the all-BF16 (\(58.4\%\)) and all-INT4 (\(50.4\%\)) baselines---while reducing observed GPU memory under shared deployment from 108.9~GiB to 57.0~GiB. We release our code and benchmark at https://github.com/WenxiGan/CAMP for readers' free evaluation and use.

## 26. Don't Forget Where to Unmask: Continual Learning for Diffusion Language Models via Corrective Selector Imitation

- Authors: Minh Le, Yong Liu, Yingyan Celine Lin
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-29
- DOI: Unavailable
- Categories: cs.LG, cs.CL
- Relevance: 2.76121649208662
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47477v1
- PDF: https://arxiv.org/pdf/2612.47477v1
- Local PDF: pdf/2027-01-01_26_Don't Forget Where to Unmask_ Continual Learning for Diffusion Language Models via Corrective Selector Imitation.pdf

Continual learning aims to enable models to acquire new capabilities while retaining previously learned ones. Although continual learning has been extensively studied for autoregressive language models, it remains relatively underexplored for masked diffusion language models. Unlike autoregressive decoding, masked diffusion decoding involves both token prediction and position selection, yet the widely used masked denoising objective does not explicitly supervise the latter. We show theoretically that standard experience replay based on this objective cannot guarantee preservation of decoding behavior, as changes in position selection alone can lead to different responses. This result motivates us to investigate whether preserving position selection can complement existing approaches to mitigating forgetting. Our empirical analysis reveals that a substantial fraction of the performance lost during continual learning can be recovered by restoring historical selection while keeping the current predictor fixed. Building on these findings, we propose CoSi, a continual learning framework that preserves beneficial historical selection behavior through explicit confidence supervision along corrective decoding trajectories. Extensive experiments demonstrate that CoSi improves continual learning performance, highlighting the benefits of preserving position selection alongside token prediction.

## 27. ENCORE: Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction

- Authors: Jinwoo Jung, DongHoon Lim, Joon-Hyuk Chang, Defang Chen
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG, cs.CV
- Relevance: 2.737817827685843
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47778v1
- PDF: https://arxiv.org/pdf/2612.47778v1
- Local PDF: pdf/2027-01-01_27_ENCORE_ Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction.pdf

Diffusion models achieve state-of-the-art quality in visual and audio generation, but sampling requires many evaluations of an expensive denoising network, and fewer steps severely degrade sample quality. Existing approaches either design fast ODE solvers or rely on auxiliary trained networks for post-hoc refinement. We show that even with optimized ODE solvers, few-step generation deviates systematically from many-step runs in two distributional ways: (i) a loss of power across frequency bands and (ii) a mean shift in a feature space. Because both are distribution-level properties, they cannot be precisely measured or corrected along a single sampling trajectory: the large per-sample variance masks the overall mean shift and distorts frequency measurements. To address this issue, we propose ENCORE, a training-free, post-hoc correction that reuses the differences between denoising outputs at consecutive steps, which the sampler otherwise discards, and thus requires no additional network evaluation. In a spectral-then-mean (S2M) pipeline, ENCORE first compensates for the per-band power loss via magnitude scaling and then realigns the sample centroid in a pre-trained feature space by ridge regression over these differences. Because it operates after sampling, ENCORE is plug-and-play and yields further gains on top of sampler-level optimizations. Evaluations across pixel-space, image latent, and audio latent diffusion models demonstrate that ENCORE improves sample quality with negligible overhead. Code is available at https://github.com/jinwoo0302/ENCORE.

## 28. From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency

- Authors: Zida Liang, Shuhang Chen, Wencai Ye, Chaoyi Wang, Wenbin Luo, Wenjin Wu, Peng Jiang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.IR, cs.AI, cs.CL
- Relevance: 2.7292984073554827
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.48404v1
- PDF: https://arxiv.org/pdf/2612.48404v1
- Local PDF: pdf/2027-01-01_28_From Pretrained LLMs to Industrial Generative Retrieval_ Adaptation, Personalization, and Efficiency.pdf

Pretrained large language models (LLMs) offer new opportunities for industrial generative retrieval by generating semantic identifiers (SIDs) directly from user context. However, adapting them to production systems presents three challenges: acquiring domain knowledge and recommendation capabilities while preserving general-purpose abilities, effectively leveraging long textual user profiles under limited input budgets, and supporting high-throughput candidate generation.
  To address these challenges, we propose KAD, a unified LLM-based framework for industrial generative retrieval. First, WideTuning expands pretrained feed-forward networks with trainable channels to provide additional adaptation capacity. Combined with multi-task continued pretraining and retrieval supervised fine-tuning, it supports SID grounding, domain knowledge acquisition, and personalized retrieval while aiming to limit degradation of pretrained capabilities. Second, we compress long global user profiles into a small set of soft tokens and introduce InterGate, a lightweight interaction-driven gating mechanism that dynamically weights each soft token through intermediate-layer residual fusion. Third, GRBeam enables efficient wide-beam SID generation for hybrid-attention LLMs by exploiting stateless suffix replay to reduce decoding-state memory overhead.
  An online A/B test on Kuaishou shows that KAD increases revenue by 2.23% in e-commerce advertising scenarios. KAD is now deployed across these scenarios on the Kuaishou App, serving over 400 million users daily. Project page: https://github.com/Greek-Guardian/KADllm.

## 29. HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models

- Authors: Yan Jiang, Yanran Tang, Ruihong Qiu, Zi Huang
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.CL, cs.LG
- Relevance: 2.713868888506398
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47860v1
- PDF: https://arxiv.org/pdf/2612.47860v1
- Local PDF: pdf/2027-01-01_29_HiBlock_ Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models.pdf

Recent advances in diffusion large language models (dLLMs) enable efficient block-based generation in single-domain settings, where blocks have fixed sizes and tokens within each block are denoised jointly. However, directly extending fixed-size block decoding to multi-domain scenarios is challenging because different domains naturally favour different block size strategies and no single size performs best across all domains. Recent adaptive block-size methods attempt to address this by adding heuristic rules that extend block boundaries to certain predefined tokens or newline characters. However, these methods rely on external rules and prompt-specific cues, thereby not enabling dLLMs to explicitly learn adaptive block-size selection ability for cross-domain generalisation. To address this, we propose HiBlock, a Hierarchical Block-size policy learning framework via Group Relative Policy Optimization (GRPO). HiBlock comprises a high-level policy that selects a block-size action and a low-level policy that generates the response under the selected block size, transforming block size from a predefined hyperparameter into a learnable action. During post-training, HiBlock explores diverse block-size actions across GRPO rollouts, while during inference, the learnt policy selects a block size for each input task before response generation. Experiments on 13 benchmarks show its effectiveness in dLLM cross-domain generalisation.

## 30. More Models or More Samples? Budget-Aware Selection for Correlated LLM Ensembles

- Authors: Ye Su, Shixin Ye, Kaishuo Ren, Zhijun Chen, Qianren Mao, Bing Li, Deyu Zhou, Yong Liu
- Source: arxiv
- Venue type: preprint
- Journal: Unknown
- Publication status: preprint
- Publication date: 2026-12-30
- DOI: Unavailable
- Categories: cs.LG
- Relevance: 2.6981229445206143
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: http://arxiv.org/abs/2612.47784v1
- PDF: https://arxiv.org/pdf/2612.47784v1
- Local PDF: pdf/2027-01-01_30_More Models or More Samples_ Budget-Aware Selection for Correlated LLM Ensembles.pdf

Under a fixed call budget, should a large language model (LLM) ensemble query a new model or resample one already selected? When models share errors, individual accuracy alone cannot determine which call provides more information. We introduce Depth-or-Diversity Greedy ($D^2G$), which learns a fixed allocation from labeled calibration data. At each step, it selects the call with the highest estimated information gain about the correct answer given previously selected responses. For finite answer sets, we establish an approximation guarantee for information utility under joint exchangeability and uniformly accurate gain estimates. The bound separates residual response dependence from estimation error. Even with exact gains, $D^2G$ can spend its entire budget on one model and capture an arbitrarily small fraction of the information other models provide jointly. Our counterexamples also show that the dependence coefficient is sharp. Across eight benchmarks and two model pools, $D^2G$ achieves higher mean accuracy than repeatedly sampling the model with the highest calibration accuracy when both use four calls and plurality voting. A lightweight residual aggregator further improves accuracy without extra LLM calls, primarily by resolving ties.
