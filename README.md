# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-11-30 09:29 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-27 · ✍️ Sohee Yang, Selcuk Gun, Nora Kassner +25 more

As agents improve, users delegate increasingly complex tasks involving sequences of tool calls across multiple services. These requests are often incomplete or constrained, requiring agents to ask for clarification or follow instructions that change how they ordinarily use tools and communicate. Moreover, users often make requests through end-user harnesses, such as Hermes and OpenClaw, which chan...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37957v1)

---

### 2. 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-27 · ✍️ Florian Hahlbohm, Linus Franke, Vladislav Golyanik +2 more

Dynamic scene reconstruction methods based on 4D Gaussians suffer from popping, aliasing, and flickering because they inherit the rasterizer approximations of 3D Gaussian Splatting (3DGS). They project primitives instead of integrating them along the ray, blend them in a per-view global order, and sample them without regard to the pixel footprint or the frame rate. Exact Volumetric Ellipsoid Rende...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37956v1)

---

### 3. Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-11-27 · ✍️ Anqi Li, Yijia Weng, Yang You +2 more

A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs about task-relevant unknowns. This leads to two challenges: identifying and representing the task-releva...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37955v1)

---

### 4. TrackCast: Forecasting Object Motion as Full-Surface 3D Point Tracks

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-27 · ✍️ Jacob Lin, Simon Weber, Ronald Clark

Anticipating how objects move is a fundamental capability of visual intelligence. Point tracks describe this motion independently of appearance, but most point-track forecasters either predict 2D trajectories of in-view pixels or lift those pixels to 3D with per-pixel depths. They track pixels, not objects, and therefore forecast only the visible part of an object's surface. We introduce the task ...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37954v1)

---

### 5. Local Matters: Calibration Requirements in Online Conformal Forecasting

![AI](https://img.shields.io/badge/cs.AI-orange) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-27 · ✍️ Manush Sanchela, Pritam Anand

This paper emphasizes the significance of the Local Calibration Requirement (LCR) for probabilistic forecasting models used in real-time, risk-aware decision support. We first formalize different granularities of calibration requirements for probabilistic forecasting models and analyze existing models through the lens of these requirements. We show that, while Adaptive Conformal Inference (ACI) me...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37953v1)

---

### 6. Native Position Reindexing for Sparse Attention

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-27 · ✍️ Lei Zhu, Zexuan Qiu, Zhiwei Li +8 more

Sparse attention typically inherits positional encodings designed for dense attention, despite changing each query's context. Although sparse attention bounds the number of attended keys, these encodings retain large original-sequence distances poorly covered or unseen during training. We argue that positional distances should instead be co-designed with sparse attention, letting long-range intera...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37952v1)

---

### 7. CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation

![AI](https://img.shields.io/badge/cs.AI-orange) ![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-27 · ✍️ Yaobo Liang, Lin Luo, Chengtang Yao +21 more

Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple, general-purpose VLA architecture can go through effective supervision and pretraining. We present C...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37948v1)

---

### 8. Agnostic Online Learning with Reliable Abstention

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-27 · ✍️ Omar Montasser

We study online learning in the adversarial injection model (Goel, Hanneke, Moran, and Shetty, 2023), where each instance is either drawn i.i.d. from an unknown distribution or is an arbitrary adversarial injection. The learner never knows which rounds are adversarial, but may abstain without penalty on adversarial injections. The learner's goal is to make few total misclassifications and few abst...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37947v1)

---

### 9. Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-27 · ✍️ Johannes Weidenfeller, Frano Rajič, Dante Boeri +2 more

Accurate 4D reconstruction from a few cameras offers a flexible way to reconstruct dynamic scenes for spatial measurement and robotic interaction. Cameras may be stationary, moving, or mixed, with unknown calibration, making joint recovery of camera parameters and evolving scene geometry in a shared coordinate frame essential. Recent feed-forward models make dense reconstruction from dynamic multi...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37946v1)

---

### 10. Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-27 · ✍️ Hai-Long Sun, Chenglei Wang, Jingdong Chen +1 more

Multimodal agents can now develop websites from reference screenshots through long-horizon workflows of perception, coding, and verification. Existing methods typically train agents through supervised fine-tuning (SFT) on trajectories selected by final task outcomes, or reinforcement learning (RL) with trajectory-level rewards. However, even successful trajectories can contain redundant actions, r...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37943v1)

---

### 11. PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090

![LG](https://img.shields.io/badge/cs.LG-purple) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-27 · ✍️ Stephen Chung, Wenyu Du

It is now common to post-train large language models with reinforcement learning with verifiable rewards (RLVR), but its heavy memory use, and hence high cost, is an important bottleneck for RLVR research and a major expense in training frontier models. We introduce PocketRL, a low-cost, memory-efficient RLVR code base that trains a 7B model on a single RTX 5090 and a 27B model on only four, witho...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37942v1)

---

### 12. COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields

![AI](https://img.shields.io/badge/cs.AI-orange) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-11-27 · ✍️ Xiaoshen Han, Jiahang Cao, Xinghang Li +3 more

Everyday manipulation requires both reasoning and dexterity. A robot must interpret vague instructions, distinguish targets from similar distractors, keep track of progress, and plan spatial arrangements, while also performing precise, coordinated actions. Vision-language model (VLM) agents handle the reasoning well, but they are too slow and coarse for real-time control, whereas visuomotor polici...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37941v1)

---

### 13. What Can a Time Series of Loss, Weight Norm, or Neuron Activation Reveal About a Neural Network?

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-11-27 · ✍️ Nickolay Karlov, Alexey Kravatskiy

It is easy to record the loss or weight norm at each step of neural network training. Can one such time series reveal what is changing inside the network? For a scalar quantity $x$ recorded over time, we form delay vectors from samples taken at fixed time lags. We estimate the local intrinsic dimension of their distribution with the MacKay-Ghahramani (MG) variant of the Levina-Bickel estimator, wh...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37938v1)

---

### 14. Bench the Weights: Can AI Agents Debug Neural Networks?

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-11-27 · ✍️ Robin Faro, Antonio Lopardo, Andrea Miele +2 more

Weight-space programming, the ability to read a network's weights and edit them directly without gradients, is an emerging capability of coding agents. We introduce Bench the Weights, a benchmark that tests whether AI agents can debug neural networks in weight space. Each of its 42 problems is a public pretrained network, from seven domains and with up to 230 million parameters, in which a bug-inj...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37936v1)

---

### 15. A Quantum Duality for Grokking Transformers

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-11-27 · ✍️ Yu-An Chen, Henry Liao, Jerry Yao-Chieh Hu

We present a quantum duality for Transformers, and use it to study Grokking. This duality originates from the exact correspondence between the kernel formulation of Transformers and coherent-state representation of bosonic quantum dynamical systems. We highlight its usefulness through a quantum-chaos-style analysis of Grokking in Transformer training dynamics. In particular, we introduce $\underli...

🔗 [Read on arXiv](http://arxiv.org/abs/2611.37934v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
