# SMART: Scalable Multi-agent Real-time Motion Generation via Next-token Prediction

**Authors:** Wei Wu, Xiaoxin Feng, Ziyan Gao, Yuheng Kan
**Venue:** NeurIPS 2024
**arXiv:** [2405.15677](https://arxiv.org/abs/2405.15677)
**Code:** [github.com/rainmaker22/SMART](https://github.com/rainmaker22/SMART)

---

## Goal / Problem

Realistic multi-agent traffic simulation is a core need for scalable autonomous driving development, yet existing simulation models either struggle to capture the joint distribution of interactions between many agents simultaneously, are computationally too slow for real-time use, or lack generalization across different map domains. Prior approaches (e.g., marginal predictors, regression-based models) do not naturally scale with data, fail to model agent-agent and agent-map interactions in a unified way, and are often restricted to the dataset they were trained on. SMART addresses these gaps by reframing multi-agent motion generation as a language modeling problem — using discrete tokenization of both map geometry and agent trajectories, followed by a decoder-only transformer trained via next-token prediction — enabling scalability, real-time inference, and zero-shot cross-dataset generalization.

---

## Main Methods

SMART recasts traffic simulation as autoregressive sequence modeling. Map polylines and agent trajectories are both tokenized into discrete tokens and arranged as a single sequence, which a GPT-style decoder-only transformer processes via next-token prediction. This unification allows the model to learn motion distributions jointly over all agents and road structure from massive amounts of driving data.

### 1. Motion Tokenization

Agent trajectories are discretized into a vocabulary of motion tokens. At every 0.5-second interval, a nearest-neighbor search is conducted within a token vocabulary to find the best-matching token for the observed displacement. A **rolling matching** approach is used across the full continuous motion sequence to prevent error accumulation during the tokenization step. The result is a compact, discrete representation of each agent's temporal motion sequence:

$$\tau_i = [a_i^1, a_i^2, \dots, a_i^T], \quad a_i^t \in \mathcal{V}_{\text{motion}}$$

where $\mathcal{V}_{\text{motion}}$ is the learned motion token vocabulary and $T$ is the prediction horizon.

### 2. Map Tokenization and Next Road Token Prediction

Map polylines (lane segments, crosswalks, road edges) are similarly encoded into discrete map tokens. To improve the model's spatial comprehension of road structure, SMART introduces an auxiliary pretraining task: **next road token prediction**, where the model autoregressively predicts the sequence of road tokens along a lane path. This encourages the model to internalize road topology and connectivity.

### 3. Decoder-only Transformer with Multi-type Attention

The sequence of map tokens and agent motion tokens is processed by a decoder-only transformer. The **MotionNet Decoder** factors agent motion prediction into three complementary attention mechanisms:

- **Temporal attention:** Captures each agent's own motion history across time steps.
- **Agent-agent attention:** Models pairwise interactions between all simulated agents.
- **Agent-map attention:** Grounds agent motion in the road structure by attending to relevant map tokens.

This factored attention design allows efficient and expressive modeling of the full scene context:

$$P(\tau_{1:N} \mid \mathcal{M}) = \prod_{t=1}^{T} \prod_{i=1}^{N} P(a_i^t \mid a_{<t}, \mathcal{M})$$

where $N$ is the number of agents and $\mathcal{M}$ represents the map token sequence.

### 4. Large-scale Pretraining and Scalability

SMART is pretrained on over **1 billion motion tokens** collected from multiple driving datasets, demonstrating that the model scales with data volume in the manner of language models. This data scaling yields improved realism and generalization across different scenarios and geographies.

### Additional Innovations

- **Unified sequence format:** Map and trajectory tokens share the same sequence space, enabling the transformer to model map-motion dependencies without specialized cross-attention heads.
- **Zero-shot cross-dataset generalization:** SMART trained on nuPlan (US cities) achieves a realism meta metric of **0.72** when evaluated on WOMD (diverse global locations) without any fine-tuning, demonstrating geographic generalization.
- **Real-time inference:** The discrete token-based autoregressive decoding is fast enough for real-time simulation of many agents simultaneously.

---

## Datasets & Simulation Environments

### Waymo Open Motion Dataset (WOMD)
Large-scale real-world motion dataset from Waymo, covering diverse geographic regions. Contains 8-second scenario clips at 10 Hz with trajectories for vehicles, pedestrians, and cyclists along with HD map data. Used as the primary evaluation benchmark via the **Waymo Open Sim Agents Challenge (WOSAC)**. SMART is also trained on WOMD for the supervised setting.

### nuPlan
Large-scale real-world driving dataset collected by Motional across multiple US cities (Boston, Pittsburgh, Las Vegas, Singapore). Contains over 1,300 hours of driving with ego and agent trajectories plus HD maps. Used by SMART as a **training-only** dataset in cross-domain generalization experiments — the model trained on nuPlan alone is evaluated on WOMD without additional fine-tuning.

### Multi-dataset Pretraining Corpus
SMART aggregates motion data from multiple sources to reach over **1 billion motion tokens**, enabling large-scale pretraining and demonstrating data scaling laws for traffic simulation. Specific dataset breakdown beyond nuPlan and WOMD is not fully enumerated in the paper.

---

## Metrics & Benchmarks

**Benchmark:** Waymo Open Sim Agents Challenge (WOSAC) — evaluates closed-loop simulation realism by comparing generated agent behaviors to held-out real trajectories across three sub-categories.

| Metric | Description | SMART (supervised) | SMART (zero-shot, nuPlan→WOMD) | BehaviorGPT (2024 winner) |
|--------|-------------|-------------------|-------------------------------|--------------------------|
| Realism Meta Metric | Primary score; sum of kinematic, interactive, and map-based sub-metrics | **SOTA / 1st (2024 WAD)** | 0.72 | 0.7473 |
| minADE | Min average displacement error over K samples (tie-break metric) | Competitive | — | 1.4147 |
| Kinematic Sub-metric | Evaluates physical plausibility of individual agent motions | Top-tier | — | — |
| Interactive Sub-metric | Evaluates realism of agent-agent interactions | Top-tier | — | — |
| Map-based Sub-metric | Evaluates map compliance (staying on road, obeying lanes) | Top-tier | — | — |

> **Key result:** SMART ranked 1st on the WOMD Sim Agents leaderboard at the CVPR 2024 Workshop on Autonomous Driving (WAD), winning the Waymo Open Sim Agents Challenge 2024 and achieving state-of-the-art realism across kinematic, interactive, and map-based metrics. A subsequent extension, SMART-R1, pushed the realism meta metric to **0.7858** on the public leaderboard.

---

## Limitations

- **Compounding errors from autoregressive decoding:** The decoder performs sequential token-by-token inference, so early prediction errors can propagate and accumulate over long horizons, leading to out-of-distribution states.
- **Evaluation concentrated on WOMD:** While cross-dataset zero-shot results are shown (nuPlan→WOMD), systematic benchmarking on other simulation environments (e.g., CARLA, nuPlan closed-loop) is limited.
- **Discrete tokenization resolution:** The quality of motion reconstruction is bounded by the granularity of the motion vocabulary; rare or highly complex maneuvers may be poorly approximated by the nearest vocabulary token.
- **No explicit uncertainty or multimodality control:** As an autoregressive model, SMART samples trajectories stochastically, but there is no explicit mechanism to control or enumerate distinct behavioral modes (e.g., "will the agent turn left or go straight?").
- **Reaction modeling fidelity:** The model generates trajectories conditioned on map and history but does not explicitly model agent intent or goal conditioning, which may limit reactive behavior quality in interactive scenarios.
- **Scalability claimed but not fully analyzed:** While 1B tokens are used, the paper does not provide detailed ablations on how realism scales with dataset size or model parameter count.

---

## Sources

- [SMART arXiv](https://arxiv.org/abs/2405.15677)
- [NeurIPS 2024 Proceedings](https://proceedings.neurips.cc/paper_files/paper/2024/hash/cef5c8dec67597b854f0162ad76d92d2-Abstract-Conference.html)
- [NeurIPS 2024 Poster](https://neurips.cc/virtual/2024/poster/96788)
- [SMART GitHub Repository](https://github.com/rainmaker22/SMART)
- [Waymo Open Motion Dataset](https://waymo.com/open/data/motion/)
- [nuPlan Dataset](https://nuplan.org/)
- [Waymo Open Sim Agents Challenge (WOSAC)](https://waymo.com/open/challenges/2024/sim-agents/)
