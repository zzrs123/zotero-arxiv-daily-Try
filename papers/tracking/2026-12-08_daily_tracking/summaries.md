# Researcher Tracking - 2026-12-08 (daily)

Total new tracked papers: 2
Highlighted papers: 2

## 1. Data Curation and Stage-wise Policies for RoboSynChallenge 2026

- Authors: Jiong Liu, Kaifeng Pei, Xiuwei Zhang, Xiaoyu Zhang, Jiawei Jin, Shihua Li, Hu Cao
- Source hits: arxiv
- Matched researchers: Xiuwei Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-07
- Article: http://arxiv.org/abs/2612.10786v1

Team Hajimi uses $π_{0.5}$ (PI05) and SLA policies for the ten bimanual tasks in RoboSynChallenge 2026. The base training pool contains 29,002 trajectories from official simulation, self-collected simulation, and official real demonstrations. After filtering and conversion to a shared joint-space format, we perform multi-task pretraining and adapt checkpoints to individual tasks and pipette stages. Public-simulation evaluations of 100 trials per task achieve 91% success on bell ringing, 87% on mixer operation, and 75% on pipette manipulation. A separate study tests 25 execution-window settings with a fixed pipette checkpoint. Partial or ineffective pressing dominates failures. Longer windows more often recover partial presses than failures with no effective press, but do not yield a consistent overall gain.

## 2. Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning

- Authors: Vignesh Kothapalli, Vid Kocijan, Abdullah Alchihabi, Aaron Zolnai-Lucas, Rishabh Ranjan, Myunghwan Kim, Matthias Fey, Jure Leskovec
- Source hits: arxiv
- Matched researchers: Jure Leskovec
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-07
- Article: http://arxiv.org/abs/2612.11190v1

Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimodal model that combines the statistical understanding from native tabular data with reasoning over external textual information. TLP uses a tabular encoder to generate query row embeddings, projects them into the LLM input space, and conditions them on external textual information for making predictions. We develop a synthetic alignment recipe for end-end training of TLP by pairing synthetic tables with textual descriptions and labeling rules. In an evaluation on 31 classification tasks, TLP consistently reduces error relative to both its tabular encoder and language/decision model components, outperforming them on context sizes ranging from 2 to 8,192 rows. At binary classification with smaller context sizes (under 32 context rows) TLP offers a 10-20% relative AUROC lift compared to the LLM- or TFM-based approach, with individual tasks seeing over 50% lift. Finally, we demonstrate a collection of novel model capabilities that existing TFMs do not exhibit, such as prediction on unseen classes and utilizing query-specific textual information. Overall, this work points to an exciting path forward for tabular prediction by combining statistical patterns in structured data with semantic understanding, world knowledge, and domain-specific information.
