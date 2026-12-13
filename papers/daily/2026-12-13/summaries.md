# Paper Daily Reading - 2026-12-13

## 1. GigaHeart: a cardiac-specific CT foundation model for heart sizing

- Authors: Hanwen Xu, Addie Woicik, Sanaz Asadian, Junbo Shen, Zhengyan Zhang, Ali Nabipoor, J. Peter Musi, Jeffrey E. Keenan, Maziar Khorsandi, Bassel Suffian Al-Alao, Ioannis Dimarakis, Hamid Chalian, Yiing Lin, Daniel Fishbein, Jay D. Pal, Sheng Wang, Shin Lin
- Source: openalex
- Venue type: journal
- Journal: Nature Communications
- Publication status: published
- Publication date: 2026-12-12
- DOI: https://doi.org/10.1038/s41467-026-79583-6
- Categories: Medical Image Segmentation Techniques, Artificial Intelligence in Healthcare and Education, Cardiac Imaging and Diagnostics
- Relevance: 2.187730216092879
- Tracking confidence: N/A
- Source hits: N/A
- Matched researchers: N/A
- Matched groups: N/A
- Article: https://doi.org/10.1038/s41467-026-79583-6
- PDF: https://www.nature.com/articles/s41467-026-79583-6_reference.pdf
- Local PDF: pdf/2026-12-13_01_GigaHeart_ a cardiac-specific CT foundation model for heart sizing.pdf

Heart size matching is critical for heart transplantation. Current approaches rely on predicted heart mass (PHM) equations derived from demographic variables like height, weight, sex and age and can be improved upon by personalized information from chest computed tomography images. Here, we develop GigaHeart, a cardiac-specific foundation model pretrained on 180,897 chest CT volumes from 56,607 patients using a self-supervised learning strategy that directs representation learning toward cardiac features. GigaHeart is fine-tuned for cardiac volume segmentation and normal heart-volume prediction. Compared with predicted heart mass, CT-derived total cardiac volumes achieves a 33.3% improvement in explained variance over PHM (R 2 = 0.36 versus R 2 = 0.27). The model reduces mean squared error by 57% compared with PHM (1.6 x 10 4 versus 3.7 x 10 4 respectively, p = 1.2 x 10 −6 ) in predicting normal cardiac volumes. Across eight cardiac classification tasks and multiple cross-device and cross-cohort evaluations, GigaHeart outperforms existing CT foundation models, demonstrating the value of organ-specific foundation models for cardiac imaging and transplantation.
