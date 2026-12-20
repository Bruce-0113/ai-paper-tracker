# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-20 05:55 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. On Post-Hoc Dimensionality Reduction of Text Embeddings

![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-17 · ✍️ Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber +3 more

Text embeddings are a core representation in modern NLP, supporting tasks such as retrieval, clustering, classification, and semantic search. However, embeddings often have hundreds or thousands of dimensions, creating substantial storage and efficiency challenges at scale. In this work, we present a systematic study of post-hoc dimensionality reduction methods across multiple modern embedding bac...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29450v1)

---

### 2. AMoMo: The Future as a Query for World Motion Models

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu +2 more

We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed fram...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29449v1)

---

### 3. RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Connor Dunlop, Pinar Yanardag

Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient fram...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29448v1)

---

### 4. Self-Sparsifying Representations in Joint-Embedding Predictive Architectures

![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-17 · ✍️ Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer +2 more

Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We show that much of this degradation is an optimization cost rather than a limit of the sparse code, as aggressive sparsity shrinks gradients and limits early formation of informative features. We theref...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29447v1)

---

### 5. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-17 · ✍️ Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker +3 more

Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor fo...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29444v1)

---

### 6. OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Tahira Kazimi, Connor Dunlop, Shubhankar Borse +3 more

Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events unfold simultaneously: models may entangle distinct behaviors, assigning the effects of one event to the objects involved in another. For example, a scene depicting "smoke rising from an incense stic...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29445v1)

---

### 7. What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar +4 more

In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver's most frequent answer serves as a self-defined "golden label". This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding s...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29446v1)

---

### 8. Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Jameel Hassan, Vishal M. Patel

Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from inte...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29443v1)

---

### 9. DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Xin Zhou, Zongchuang Zhao, Zhibo Yang +3 more

Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static objects or rooms, driving scenes require separating ego and participant motion, preserving traffic interactions, and keeping motion plausible beyond the camera view. We therefore introduce DriveMirro...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29442v1)

---

### 10. MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-17 · ✍️ Yiwei Lyu, Stefano Ambrogio, Ziyun Li +6 more

Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29441v1)

---

### 11. Joint Discrete Diffusion

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-17 · ✍️ Andreas Bjerregaard, Ole Winther

Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29437v1)

---

### 12. Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes

![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-17 · ✍️ Zehao Chen, Guojun Liu

Multiplying exact bit marginals can still underestimate the probability of common visual tokens. WalshDeg2 models the bits jointly by reweighting a learned product distribution with squared degree-two Walsh amplitudes and a positive tail. One network pass per context branch supports exact likelihoods and $O(Mk^2)$ sampling for $M$ channels and $k$ bits. On two frozen Imagenette contexts, four chan...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29435v1)

---

### 13. Hybrid Analytic Differentiability for Physics Simulation

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-17 · ✍️ Eliot Xing, Eric Heiden, Miles Macklin

GPU-batched differentiable simulators usually obtain gradients through source-to-source auto-differentiation of the forward dynamics, implemented as operations in a tensor framework. Obtaining stable gradients this way can require ad hoc smoothing and modifications of the dynamics, solver, or integrator, thereby altering the forward simulation. In principle, MuJoCo's soft-contact and soft-constrai...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29429v1)

---

### 14. FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-17 · ✍️ Qingle Liu, Chunyu Liu, Wenyi Li +20 more

Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday p...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29424v1)

---

### 15. Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-17 · ✍️ Tommaso Galliena, Austin T. Wang, Angel X. Chang

Most 3D point cloud encoders split a point cloud into tokens with fixed geometric priors, such as voxel grids or farthest point sampling, so the number of tokens in a region depends on its size rather than the complexity of its content. In this work, we study how the choice of tokens affects self-supervised learning of 3D scene representations. We propose ATOM (Adaptive TOkens for Masked autoencod...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.29421v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
