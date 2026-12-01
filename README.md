# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-01 17:02 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-11-30 · ✍️ Chenchen Jing, Hongli Guo, Huarong Jia +4 more

Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms. Detecting such attacks is difficult because harmful data are scarce and rapidly evolving, while detectors trained on known patterns often fail to generalize. In this paper, we cast multi-modal jailbre...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41910v1)

---

### 2. Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-30 · ✍️ Xu He, Runqi Wang, Hejia Chen +10 more

Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework tha...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41909v1)

---

### 3. RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement

![AI](https://img.shields.io/badge/cs.AI-orange) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-30 · ✍️ Xueyi Liu, Haozhe Cui, Xizhe Feng +2 more

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrical...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41908v1)

---

### 4. DiffRAC: Repetitive Action Counting with Video Diffusion Motion Priors

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-30 · ✍️ Junyuan Xiao, Guangmo Yi, Jingqi Tian +4 more

Repetitive action counting (RAC) requires identifying complete cycles in continuous motion, but visual similarity is an unreliable cue for this: a pose can recur within a single cycle, and pauses or static backgrounds produce high similarity without any repetition. We argue that video diffusion models, which must capture how content evolves across frames in order to generate coherent motion, provi...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41907v1)

---

### 5. When and Why Muon Wins: A Complexity-Theoretic Separation from SGD

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-30 · ✍️ Hongyi Tao, Dingzhi Yu, Difan Zou +1 more

Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions, SGD is already minimax optimal, leaving no room for any worst-case complexity improvement. We show ...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41906v1)

---

### 6. Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-30 · ✍️ Frano Rajič, Yutong Chen, Haofei Xu +3 more

Feed-forward models make multi-view 3D reconstruction fast and robust, but their predictions often remain locally inaccurate and geometrically inconsistent across views. Structure-from-motion (SfM) offers a complementary geometric signal through camera poses and 3D points estimated by correspondence filtering and optimization. To propagate this globally consistent SfM scaffold into dense geometry,...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41905v1)

---

### 7. DesignOrbit: Exploring the Unseen Sides of a Design in Context from a Single Image

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-30 · ✍️ I-Ting Tsai, Abe Davis, Bharath Hariharan

Rapid prototyping and pre-visualization are critical in architectural design. Generative models have potential to help with these tasks by letting architects turn simple image and text prompts into pre-visualizations of a design concept rendered in the context of its intended environment from different views. However, the objectives of architectural visualization (ArchVis) are more specific than t...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41904v1)

---

### 8. LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-30 · ✍️ Shu Han, Bohan Li, Shuaiwei Wang +6 more

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint app...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41903v1)

---

### 9. EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-11-30 · ✍️ Zisu Huang, Zicong Zhang, Jingwen Xu +10 more

Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight connection from observed behavior to training intent, executable realization, and realized learning outc...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41901v1)

---

### 10. Hodge Spectral Concentration in Simplicial Complex Neural Networks

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-30 · ✍️ Iris Liao, Maximilian Krahn, Emre Ulusoy +2 more

Simplicial neural networks extend learning on graphs to higher-order topological structures, but the dynamics of feature propagation in these networks remain understudied. We develop a framework that characterizes these dynamics through the Hodge decomposition: rather than a single energy, as used for over-smoothing and -sharpening in graph neural networks, we track the feature-normalized lower an...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41894v1)

---

### 11. FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows

![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-30 · ✍️ Guy Levy, Dana Cohen-Bar, Dor Verbin +2 more

Gaussian Splatting has become a widely adopted 3D scene representation, combining high visual fidelity with fast rendering. Although the local appearance of primitives is relatively straightforward to optimize, allocating a finite set of primitives across an entire scene is a challenging global optimization problem. Per-scene optimization techniques typically address this through heuristics for in...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41893v1)

---

### 12. The Emergence of Action Spaces in Reinforcement Learning

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-11-30 · ✍️ Dengzhe Hou, Fangzhou Lin, Xueying Zhan +1 more

In reinforcement learning, the form of the actions an agent can produce is usually specified before training. In this study, we developed YamRL, a general-purpose method for generating action spaces that learns through interaction with the environment which values to produce as actions. A recurrent neural network generates byte sequences, and a shared decoder converts them into values. The environ...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41888v1)

---

### 13. Computational Complexity of Data-Driven Configuration for Integer Programming, Clustering, and Learning Algorithms

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-30 · ✍️ Dravyansh Sharma

Data-driven algorithm design selects configurations for application-specific inputs, but computing an empirically optimal configuration can itself be difficult. We study this problem for integer programming, clustering, and learning algorithms. For one rank-one Chvátal-Gomory cut, choosing shared multipliers across integer programs is NP-complete and exhibits constant-additive approximation hardne...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41887v1)

---

### 14. QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers

![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-30 · ✍️ Nasma Chaoui, Richard Khoury

Recognizing regional linguistic variation is essential for developing language technologies that account for the diversity of language use. We introduce QFrBLiMa, a contrastive benchmark for evaluating the recognition of documented regional associations of linguistic markers in Quebec French and Metropolitan French. Grounded in the Grand dictionnaire terminologique, it comprises 1,205 sentence pai...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41884v1)

---

### 15. Seen Is Set in Stone: Do LLM Agents Know When Not to Look?

![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-30 · ✍️ Donghua Zhang

Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays true, so reading can lock the fact it needs to change. The testbed has 60 audited worlds in three families and an exact ...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.41883v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
