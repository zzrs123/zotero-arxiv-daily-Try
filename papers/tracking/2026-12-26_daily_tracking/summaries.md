# Researcher Tracking - 2026-12-26 (daily)

Total new tracked papers: 1
Highlighted papers: 1

## 1. A Differentiable Stabilization Layer for Blind Quadruped Stair Locomotion

- Authors: Yuanzhuo Zhang, Tan Kai Noel Quah, Yuanshuo Zhang, Han Boon Siew, Li King Ho Holden
- Source hits: arxiv
- Matched researchers: Kai Tan
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-24
- Article: http://arxiv.org/abs/2612.40524v1

Blind quadruped locomotion has achieved strong robustness through reinforcement learning, but many existing policies rely on implicit latent representations whose physical meaning is difficult to inspect. During stair ascent, this makes it difficult to distinguish how the controller uses current foot contacts and anticipated changes in support. We present a differentiable structured stabilization framework that decomposes proprioceptive adaptation into temporal history encoding, interpretable contact-state abstraction, short-horizon stability prediction, and a latent-conditioned optimization layer. At deployment, the policy uses only proprioceptive observations, including body inertial measurements, joint states, velocity commands, and previous actions. During training, auxiliary losses supervise future contact and stability quantities, while the predicted latent parameterizes a constrained residual stabilization problem. Experiments in Isaac Lab and on a Unitree Go1 robot evaluate ascent of a single indoor staircase. The full controller achieves a success rate of 93.7\% and a contact prediction F1 score of 0.91. Adding the stabilization layer to the predictive controller increases success by 3.2 percentage points and reduces recovery time by 18.2\%.
