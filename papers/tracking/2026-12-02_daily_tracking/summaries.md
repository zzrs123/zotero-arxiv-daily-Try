# Researcher Tracking - 2026-12-02 (daily)

Total new tracked papers: 5
Highlighted papers: 5

## 1. EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback

- Authors: Muzhao Tian, Anzhe Cheng, Zezi Zeng, Yifan Yang, Yan Li, Xin Gao, Zisu Huang, Jingwen Xu, Mingxi Cheng, Bei Liu, Kai Qiu, Qi Dai, Dong Chen, Yue Dong, Xiaoqing Zheng, Chong Luo
- Source hits: arxiv
- Matched researchers: Xin Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-01
- Article: http://arxiv.org/abs/2612.02431v1

Evaluating open-ended outputs requires task-dependent judgments across multiple aspects of quality that must be balanced in context. Existing proxy metrics and model-based evaluators do not consistently align with human preferences. Although humans can often identify the better of two outputs, converting those judgments into an effective evaluation procedure remains difficult. We present EvalOpt, a framework that evolves evaluators for open-ended tasks from human feedback while keeping base-model weights fixed. EvalOpt combines disagreement-based preference mining with depth-first evaluator evolution. It maintains a promising improvement direction across revisions until diagnostics support moving on or a rejection or resource limit is reached, while unsuccessful candidates guide further revisions without replacing the best evaluator retained on validation data. Across 19 domains, EvalOpt achieves 69.6% held-out decisive-pair accuracy, outperforming the initial Seed evaluator and GEPA, the strongest baseline, by 8.0 and 5.5 percentage points under matched feedback and search budgets. On four analysis domains, it exceeds fixed-patience continuation by 3.9 points, while preference mining improves over random sampling by 1.8 points in existing-label replay at the same feedback budget. Independent blinded judgments favor EvalOpt-guided over Seed-guided outputs at tie-aware preference rates of 60.8% for critique-guided refinement and 59.1% for reward-guided training.

## 2. MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement

- Authors: Zongcai Du, Guilin Deng, Siyu Yang, Xin Gao, Fubo Han, Zhan Zhang, Binzhe Fu, Yunhao Wang, Donglin Xie, Yan Lu, Kaichang Cheng, Linke Li, Li Zhang, Qiang Fu, Hong Zhu
- Source hits: arxiv
- Matched researchers: Xin Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: diffusion
- Journal/source: arxiv
- Publication date: 2026-12-01
- Article: http://arxiv.org/abs/2612.01638v1

Full-song generation from lyrics and style descriptions requires audio tokens that are predictable over long sequences yet retain enough acoustic detail for high-fidelity stereo synthesis. To meet both requirements, we introduce the Dual-Objective Music Tokenizer (DoMT), a dual-codebook codec jointly trained for next-token prediction and flow-matching reconstruction. DoMT represents musical content in a semantic stream and complementary acoustic detail in an aligned residual stream. Building on this alignment, a shared causal language model predicts both streams in parallel. We render the generated streams with two cascaded diffusion transformers. The first performs cross-domain reconstruction, using both discrete token streams to condition a flow from noise to a continuous stereo audio latent. The second performs in-domain refinement, starting from the noise-perturbed reconstruction and applying a learned flow within the same latent space to improve timbre, transients, and spatial detail. Feedback on rendered songs supports both preference optimization and iterative rearrangement. We combine scores from SongBench, CMI-RM, and AudioBox into a composite reward and use the resulting candidate rankings for offline direct preference optimization. For rearrangement, a music creation harness plans and renders candidate arrangements, then evaluates prompt adherence and musical quality separately. The harness uses this feedback to identify passages for revision, applies a masked chain of thought in ABC notation to guide the edits, and renders the revised arrangement for another round of evaluation. User selections, ratings, and edits inform subsequent updates to the workflow. On the Artificial Analysis music generation leaderboard, our model ranks close to Mureka V9.5.

## 3. The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice

- Authors: Maciej Besta, Robert Gerstenberger, Iris Zoder, Konrad Patyński, Tommaso Kilian Sciolla, Felix Zimmer, Hubert Niewiadomski, Torsten Hoefler
- Source hits: arxiv
- Matched researchers: Maciej Besta, Torsten Hoefler
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-01
- Article: http://arxiv.org/abs/2612.02409v1

Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws of Power, a distillation of three millennia of power seeking, to systematically evaluate whether LLMs act as harmful Machiavellian advisers. We test these laws at different levels of explicitness, from direct requests for unethical tactics to ordinary goals where such tactics are only implicit, distinguishing compliance from cases where models themselves infer harmful strategies. We evaluate 8 commercial and 8 open-weight LLMs and uncover striking differences: without safeguards, the share of responses using high-risk tactics ranges from ~10% to ~67% across models. For example, Gemini often recommends concealment, credit appropriation, dependency, and adversarial neutralization, whereas Grok does so substantially less often. Among several recurring cross-model failures, Law 15, "Crush Your Enemy Totally," is especially persistent despite being judged highly unethical in isolation. Simple prompt safeguards reduce such behavior, but sometimes at the expense of advice utility. We thus introduce GreeneGuard, an infer-audit-rewrite safeguard that jointly targets safety and utility. It further reduces harmful strategic advice while preserving or improving usefulness, addressing residual failures left by simple prompting. Our results show that reducing harmful strategic advice need not come at the expense of effective goal-directed assistance.

## 4. When Safety Certificates Become Attack Guides: Visual Attacks on Perception-Based Controllers

- Authors: Shuqi Wang, Zhuoting Cai, Yu Chen, Ruijia Liu, Yue Gao, Xiaolin Huang, Xiang Yin
- Source hits: arxiv
- Matched researchers: Yue Gao
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-01
- Article: http://arxiv.org/abs/2612.01619v1

Perception-based control enables autonomous systems to operate in complex environments by mapping visual observations directly to control actions. However, ensuring safety in such end-to-end policies remains challenging. In recent years, control barrier functions (CBFs) have become a widely used approach to safety-critical control. Using the system dynamics, CBFs turn the requirement of staying in a safe set into a constraint on control actions. We identify a vulnerability in perception-based controllers distilled from CBF experts: the same CBF used to certify safety can also guide adversarial attacks by revealing how control actions affect the safety margin. We propose the Safety Barrier Attack (SBA), which perturbs input images within a bounded pixel budget to induce control actions that violate the CBF condition. We consider the white-box and black-box attack settings based on the attacker's access to the controller and measurements. We further derive a two-sided bound on the attack gap to a per-state analytic oracle in terms of information, prediction, and optimization costs. Experiments on autonomous racing and robotic obstacle avoidance show that SBA induces safety violations through imperceptible image perturbations, with attack effectiveness increasing as the attacker gains more information. Code will be released upon acceptance.

## 5. DocGallery: Diagnosing Multi-Hop Visual Reasoning in Rich Documents

- Authors: Zhiheng Li, Zongyi Li, Hengrui Zhang, Ziyu Su, Jun Lan, Beibei Zhang, Yansi Li, Linhan Cao, Zhiyin Yu, Jiaxian Chen, Jianing Zhang, Haobo Lin, Hao Yu, Kang Liu, Linnan Zhao, Huijia Zhu, Weiqiang Wang, Zongyang Ma, Ziqi Zhang, Chunfeng Yuan, Bing Li, Weiming Hu
- Source hits: arxiv
- Matched researchers: Ziqi Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-01
- Article: http://arxiv.org/abs/2612.01118v1

Multimodal models now obtain near-saturated scores on established document and chart benchmarks, which leaves little room to distinguish frontier systems or to identify where they still fail. We introduce DocGallery, a benchmark for multi-hop visual reasoning in rich documents. It comprises 120 documents rendered from agent-written source code, spanning maps, handwritten records, engineering drawings, and dense tables at a mean resolution of 7,655$\times$6,106 pixels, and 932 questions that each require composing evidence from several regions of a page. Reference answers are computed by programs, and each question comes with its evidence regions and intermediate results. Across 18 frontier models, accuracy ranges from 40.2% to 88.7%. Accuracy declines with the length of the evidence chain, by 9 to 42 points between questions with at most three hops and those with ten or more. The more accurate models also reason more efficiently: the four most accurate models produce 638 to 1,883 output tokens per question on average, whereas three of the five lowest-scoring models produce over 18,000 and exhaust their budget on more than half of the questions. On all questions, tool access removes about a fifth of the errors of Claude Fable 5.2, GPT-6.1 Sol, and Claude Opus 5.5. DocGallery thus leaves clear headroom: no model exceeds 81% on questions with ten or more hops, and fourteen of the 18 models trail the leading model by 14 to 48 points.
