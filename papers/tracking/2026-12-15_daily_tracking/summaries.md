# Researcher Tracking - 2026-12-15 (daily)

Total new tracked papers: 2
Highlighted papers: 2

## 1. Vidi3: Toward Fine-grained Perception for Video Understanding and Creation

- Authors: Vidi Team, Dawei Du, Duoyun Zhou, Essen Hu, Ethan Yu, Fan Chen, Fangyi Chen, Feng Gao, Guang Chen, Haojun Zhao, Hexin Bai, Jiankang Wang, Jin Liu, Joseph Lu, Ke An, Kuan Lu, Lexin Tang, Liquan Pei, Longyin Wen, Lu Guo, Lu Xu, Lusha Li, Neng Li, Peng Chen, Ruinan Ma, Ruiqi Yang, Shaobo Fang, Shelly Zhu, Shu Zhang, Sijie Zhu, Xiao Lin, Xiaohui Shen, Xin Gu, Xintong Liu, Yajin Zhang, Yankai Chen, Yaojie Shen, Ye Yuan, Yexiang Liu, Yicheng He, Yijie Huang, Yiming Cui, Yuan-Hong Liao, Yulei Niu, Yunfei Lu, Yuxing Wei, Yuxuan Xia, Zhenfang Chen
- Source hits: arxiv
- Matched researchers: Dawei Du
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-14
- Article: http://arxiv.org/abs/2612.21337v1

Recent frontier models can plan, use tools, and execute complex workflows, but their fine-grained spatio-temporal perception of video remains limited. We introduce Vidi3 for video understanding and creation, centered on video parsing (VP): converting raw video into structured audiovisual representations, including identity-consistent tracklets for person and non-person objects, shot boundaries and summaries, and speaker-attributed, time-aligned transcripts produced through diarization and automatic speech recognition. Together, these outputs describe who and what appears, where and when they appear, and who says what, providing reusable perceptual evidence for frontier agents. We introduce VUE-VP to evaluate the accuracy of tracklets, identity consistency, shot structure, and speaker-attributed transcription. Vidi3 outperforms Gemini 4 Argon and GPT-6 Astra across all five visual parsing metrics. For temporal retrieval (TR) and spatio-temporal grounding (STG) proposed in previous Vidi releases, Vidi3 achieves 54.19 IoU AUC on VUE-TR-V2 and 46.23 vIoU on VUE-STG, exceeding both frontier baselines and improving over the published Vidi2.5 results by 4.57 and 7.59 points, respectively. We further adapt Vidi3 to short-drama understanding through supervised fine-tuning and reinforcement learning for reasoning about characters, dialogue, and narrative events. We also integrate its perception capabilities into an agentic video-editing system, where a frontier agent coordinates Vidi3 and editing tools to complete complex user requests. These contributions connect fine-grained audiovisual perception, narrative reasoning, and tool use for video understanding and creation.

## 2. Benchmarking large language models for antibody binding prediction with BaGround

- Authors: Yang Tan, Gangyu Sun, Fan Jiang, Dongxin Ye, Jiajun Yu, Jin Su, Juncheng Qian, Yukun Zhang, Zhixing Zhang, Bozitao Zhong, Qijia Tian, Zijie Huang, Fang Wu, Lei Bai, Weiran Huang, Tianfan Fu, Yu Kang, Tianlei Ying, Stan Z. Li, Liang Hong, Nanqing Dong, Yuanxi Yu
- Source hits: arxiv
- Matched researchers: Stan Z. Li
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model
- Journal/source: arxiv
- Publication date: 2026-12-14
- Article: http://arxiv.org/abs/2612.21346v1

Antibody discovery outpaces lab testing, making computational screening essential. To test whether general-purpose large language models (LLMs) can predict antibody-antigen binding from sequence alone, BaGround benchmarks 12 frontier LLMs against protein folding models (PFMs) across 136 targets spanning patents, literature retests, and blinded screens. On patent tasks, 11 LLMs performed near chance or abstained, while Claude Fable 5.2 outperformed all six PFMs in binder-decoy pairs (91.9% versus 69.8% for IntelliFold v2) and 1-in-50 selection (42.1% versus 29.5% for Protenix-v2). Affinity ranking across 496 measured KD pairs was weak for both classes (top Spearman's rho = 0.078 for LLMs; 0.057 for PFMs). However, Fable 5.2 named all 45 antigens across prompts and still favored patent antibodies on wrong antigens; its epitope hit rate barely beat random (60.0% versus 54.8%), and masking predicted contacts retained 90.6% of its original-antigen advantage. Lab retests confirmed only 46 of 123 published single-domain designs: default-positive LLMs matched up to 86.2% of published claims but fell to 32.0% on retest, whereas conservative models scored higher mainly by rejecting nonbinders. In blinded screens of 221 IL-7Ralpha candidates (nine binders), every PFM outperformed all LLMs in precision-recall area under the curve, while the best LLM yielded at most 0.54 expected binders in ten picks; on 105 PD-L1 nonbinders, majority LLM voting called an average of 71.7 positive. Thus, recognizing familiar sequences did not translate into interface localization or prospective binder recovery. Turning LLMs into reliable screening tools will require coupling them with structural models or training on 3D interface contacts, negative-inclusive binding data, and wrong-antigen contrastive tasks.
