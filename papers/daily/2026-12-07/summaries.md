# Paper Daily Reading - 2026-12-07

## 1. Sam-ELO: Stable Annotator Modeling ELO for Arena-Based LLM Evaluation

- Authors: Zirui Liu, Daoyu Wang, Qi Liu, Yan Zhuang, Xianquan Wang, Jiatong Li, Junqiang Chen, Mingyue Cheng, Enhong Chen
- Source: openalex
- Venue type: journal
- Journal: IEEE Transactions on Pattern Analysis and Machine Intelligence
- Publication status: published
- Publication date: 2026-12-04
- DOI: https://doi.org/10.1109/tpami.2026.3760691
- Categories: Topic Modeling, Natural Language Processing Techniques, Machine Learning and Data Classification
- Relevance: 2.7352348948860077
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1109/tpami.2026.3760691
- PDF: Unavailable
- Local PDF: Not downloaded

With the rapid progress of large language models (LLMs), reliable and human-aligned evaluation has become a central challenge. Recently, arena-based LLM evaluation has emerged as an effective alternative, where models are compared through pairwise human judgments and ranked using ELO-style rating systems. However, existing arena-based evaluation frameworks rely on a simplifying assumption that all annotators are homogeneous. In practice, human annotators exhibit substantial heterogeneity in expertise, judgment criteria, and preference patterns. Ignoring such variability can lead to biased rankings and unstable evaluation outcomes. In this work, we propose Sam-ELO, an annotator-aware extension of the ELO framework with a stable estimation method. Specifically, we build on annotator modeling ELO (am-ELO), which models each individual annotator's preference and substantially improves the expressiveness of the ELO-based rating system. This additional flexibility makes joint estimation non-convex and sensitive to initialization. To obtain stable estimates, we propose two techniques: Stable Optimization (SO) and Stable Initialization (SI), which together form the Sam-ELO framework. These techniques make am-ELO more reliable for estimating model capability. Our theoretical analysis shows that, under the stated graph, interiority, and annotator consistency conditions, at least one SI-initialized SO trajectory converges to an empirical global minimizer. Experiments on both real-world datasets and synthetic datasets demonstrate that our proposed Sam-ELO can produce not only effective annotator discriminativity, but also stable model rankings that better align with human consensus. Our findings establish a solid theoretical foundation for annotator-aware Arena-based evaluation, enabling more faithful and robust human-aligned assessment of LLMs.
