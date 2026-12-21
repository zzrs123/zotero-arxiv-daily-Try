# Paper Daily Reading - 2026-12-21

## 1. RAP++: High-Resolution Image Perception Meets Visual Retrieval-Augmented Generation

- Authors: Yong Luo, Wenbin Wang, Yongcheng Jing, Liang Ding, Yingjie Wang, Bo Du, Dongjing Shan, Dacheng Tao
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-18
- DOI: https://doi.org/10.1109/tpami.2026.3765071
- Categories: Multimodal Machine Learning Applications, Advanced Neural Network Applications, Advanced Image and Video Retrieval Techniques
- Relevance: 3.0097142657318177
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3765071
- PDF: Unavailable
- Local PDF: Not downloaded

High-resolution (HR) image perception remains a critical challenge for multimodal large language models (MLLMs). To overcome the limitations of existing heuristic-driven approaches, we revisit the fundamental principle of HR perception and propose to enhance the long-context capability of MLLMs, by leveraging recent advances in long-context techniques such as retrieval-augmented generation (RAG) tailored for general LLMs. To this end, this work presents the first comprehensive study on exploiting RAG to address HR perception challenges and introduce Retrieval-Augmented Perception (RAP), a training-free framework that retrieves and fuses relevant image crops while preserving spatial structure through the proposed Spatial-Awareness Layout. To support diverse tasks, we further design Retrieved-Exploration Search (RE-Search), which dynamically determines the optimal number of image crops based on model confidence and retrieval scores. Building upon RAP, we further propose RAP++, which integrates Ensemble Majority Overlap (EMO) to aggregate results from different crop-overlap ratios and introduces a resolution-aware sampling strategy that significantly improves the efficiency of RE-Search, achieving a Pareto optimum in both performance and efficiency. Extensive experiments on HR benchmarks demonstrate the effectiveness of our approach. In particular, RAP enables LLaVA-v1.5-13B to achieve a 43% performance gain on $V^*$ Bench and 19% on HR-Bench, while RAP++ delivers up to 4.1% additional accuracy improvement on HR-Bench, establishing a new state of the art in HR image perception.
