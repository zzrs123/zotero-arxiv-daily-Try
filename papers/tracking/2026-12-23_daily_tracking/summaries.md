# Researcher Tracking - 2026-12-23 (daily)

Total new tracked papers: 5
Highlighted papers: 5

## 1. Programmable quantum alternating minimization circuits for multiple learning objectives

- Authors: Jiaye Li, Hang Xu, Jinjing Shi, Shichao Zhang
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-22
- Article: http://arxiv.org/abs/2612.36330v1

Optimization algorithms underpin the efficiency and scalability of machine learning by translating learning objectives into parameter updates. However, quantum optimization across objectives requires programmable selection, reusable updates and coherent training. Here we introduce programmable dual-block quantum alternating minimization, using an objective register to select losses and regularizers and numerical descriptors to drive shared conditional updates across compatible objectives. Reversible finite-precision updates and uncomputation enable coherent prediction without intermediate measurements or classical feedback. Circuit simulations show that adding a ninth rating loss within fixed descriptor slots requires 36 additional native logical gates for both one and four update rounds. For eight losses and four rounds on an $8 \times 8$ matrix, circuit sharing reduces gate counts by 83.7% relative to independent objective branches. Simulated interference confirms correct phase marking and workspace cleanup. For the considered rational penalty family, nine binary fractional bits suffice to preserve exact conditional updates, while circuit simulations characterize resource requirements across numerical precisions and objective capacities.

## 2. Hydrodynamics-Aware Sim-to-Real Direct-Thruster Control for Underwater Robots under Coupled Motion and Flow Disturbances

- Authors: Jining Yang, Likang Song, Haodong Lu, Hang Xu, Yanhe Tang, Dixia Fan
- Source hits: arxiv
- Matched researchers: Hang Xu
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-22
- Article: http://arxiv.org/abs/2612.36147v1

Direct-thruster policies map feedback directly to actuator commands, making physical deployment sensitive to hydrodynamic mismatch, actuator dynamics, and partially observed flow disturbances. We present a sim-to-real direct-thruster policy for six-degree-of-freedom (6-DoF) underwater trajectory tracking. The policy conditions on recent state--action history and is trained with a computational-fluid-dynamics-informed relative-flow model, measured actuator dynamics, progressive dynamics randomization, and temporal command regularization. We evaluate the policy on a physical eight-thruster vehicle in eight held-out conditions comprising two trajectories, two reference speeds, and two flow settings. Across these conditions, the policy reduced position root-mean-square error by 24.1--57.4\% relative to a tuned fixed-gain proportional--integral--derivative (PID) baseline. Every trajectory--flow pair showed a larger absolute reduction at 0.25m/s than at 0.10m/s. In the recorded physical ablations, removing temporal history or dynamics randomization reduced completion in high-demand conditions, whereas removing command regularization increased temporal command variation. These results demonstrate direct-thruster sim-to-real tracking across coupled motion and spatially nonuniform flow using a single learned policy.

## 3. Distributed Clearing of Electric Aircraft Charging Under PLL Synchronization Constraints

- Authors: Ziqi Zhang
- Source hits: arxiv
- Matched researchers: Ziqi Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-22
- Article: http://arxiv.org/abs/2612.36269v1

Flight schedules determine where electric aircraft can charge and which chargers can supply reactive power. On a weak feeder, these decisions also affect the ability of grid-following converters to synchronize. We formulate joint fleet and feeder scheduling as a second-order cone program with a sufficient stability condition for a reduced model of phase-locked loops (PLLs) with common proportional and integral gains. The condition bounds each pairwise interaction over a continuous interval of voltage angle differences. A scaled diagonally dominant decomposition then couples these bounds to the squared voltages and power flows used in dispatch. A two-block alternating direction method of multipliers separates the fleet and network decisions. On a public 33-bus feeder with four synthetic airports, imposing the synchronization condition raises system cost by 0.22%. At the selected stiffness requirement, disabling reactive support makes the constrained problem infeasible even with vehicle-to-grid discharge available. The distributed method meets both stopping tolerances in 71 iterations. Independent AC power-flow recovery confirms steady-state feasibility for the reported feasible policies. The stability guarantee applies at the scheduled voltage magnitudes and uniformly over the prescribed angle intervals of the reduced model.

## 4. Flight-Aware Pricing for Voltage Stability Margin Support in Low-Altitude Aircraft Charging Networks

- Authors: Ziqi Zhang
- Source hits: arxiv
- Matched researchers: Ziqi Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: N/A
- Journal/source: arxiv
- Publication date: 2026-12-22
- Article: http://arxiv.org/abs/2612.36236v1

An electric aircraft can sometimes recharge at several vertiports after a flight. An inexpensive charging site may also be electrically weak, so the choice of site can reduce the loadability margin of a distribution feeder. We study how a distribution system operator can price this effect while leaving charging decisions to the fleet operator. The grid operator estimates the sensitivity of the loading margin to charging and reactive power at each site. The fleet operator schedules replenishment subject to flight windows, route alternatives, and inverter limits. In a four-vertiport benchmark, pricing active power, reactive support, and reserved inverter capacity raises the minimum estimated margin from 0.9146 to 1.1577, above the target of 1.08, while meeting all task energy requirements. On a 33-bus feeder, the fleet moves about 58\% of its charging demand to stronger sites under an active-power price signal. The resulting margin is 0.7381, compared with 0.6488 for fixed sites under the same price. Across 39 selected stress cases, the one-cut and adaptive two-cut pricing procedures meet the margin target in 9 and 29 cases, respectively.

## 5. Emergent Communication Topologies from Local Reasoning Refinements in Multi-Agent Systems

- Authors: Yuqi Cheng, Boshuai Zhang, Yijin Li, Chandra Sekhar Reddy Edula, Xiuwei Zhang
- Source hits: arxiv
- Matched researchers: Xiuwei Zhang
- Matched groups: N/A
- Confidence: medium (author_alias)
- Topic keywords: large language model, multi-agent system
- Journal/source: arxiv
- Publication date: 2026-12-21
- Article: http://arxiv.org/abs/2612.34994v1

Effective collaboration in Large Language Model (LLM)-based multi-agent systems (MAS) requires communication that adapts to how agents can improve one another's evolving reasoning. However, existing approaches based on task or query information or overall agent assessments do not directly identify which reasoning states can provide useful corrections to a particular peer. We introduce refinement-specific communication and instantiate it in LoRIT, a training-free framework that organizes communication around directional, recipient-specific opportunities for reasoning improvement. Agents assess how their current reasoning states can correct or complete one another, and these local relations induce a global communication structure that accommodates mutual refinement and evolves with reasoning. This couples reasoning updates with topology self-adaptation without imposing a global agent ranking or optimizing a separate graph-level objective. Experiments across diverse reasoning and coding tasks demonstrate broad improvements over single-agent and multi-agent baselines with both weak and strong LLM backbones. With stronger refinement assessment, LoRIT enables groups of smaller models to achieve collective performance comparable to or exceeding that of larger single-agent models. These results highlight the potential of refinement-specific communication to turn complementary information in imperfect individual solutions into stronger collective reasoning.
