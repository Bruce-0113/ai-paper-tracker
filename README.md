# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-05 08:48 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. Agentic Geometric Perception

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-03 · ✍️ Seokju Cho, Chan Hee Song, Abhishek Badki +13 more

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and r...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06322v1)

---

### 2. Linear? Representation? Hypothesis?

![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-03 · ✍️ Benjamin Heinzerling, Kentaro Inui

Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Building on prior work, we develop a framework that organizes these claims into seven categories and defines assessment criteria for each. Applying these criteria clarifies when studies invoking the LRH p...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06321v1)

---

### 3. EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-03 · ✍️ Wataru Ikeda, Ryosuke Hori, Mariko Isogawa +1 more

Egocentric 3D human motion capture is a fundamental and challenging problem. While RGB-based methods achieve high accuracy under favorable conditions, they degrade during fast movements, low-light conditions and severe occlusions. Alternative visual sensors like event cameras offer high temporal resolution and illumination robustness; however, visual-only modalities remain inherently vulnerable to...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06320v1)

---

### 4. Learning to Learn Experiential Knowledge

![CL](https://img.shields.io/badge/cs.CL-green) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-03 · ✍️ Tong Chen, Teng Xiao, Mohan Cao +5 more

Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workflows are effective, they are insufficient alone: models often fail to abstract rules or procedures t...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06319v1)

---

### 5. LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-03 · ✍️ Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang +3 more

Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this pr...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06318v1)

---

### 6. LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-03 · ✍️ Haodi Weng, Bohan Li, Tong Zhao +6 more

End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce model size and inference cost without sacrificing driving performance. Taking a strong Transformer-based...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06316v1)

---

### 7. ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-03 · ✍️ Ziqi Ye, Zepeng Xin, Zhen Zou +15 more

Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attenti...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06315v1)

---

### 8. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-03 · ✍️ Yusuf Dalva, Arpit Bansal, Ashwini Pokle +2 more

Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence len...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06314v1)

---

### 9. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-03 · ✍️ Jerry Xiong, Ying Shen, Ismini Lourentzou

Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06312v1)

---

### 10. Sphere Encoders for One-Step Text-to-Image Generation

![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-03 · ✍️ Ruchit Rawal, Menglin Jia, Kaiyu Yue +1 more

One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual enc...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06311v1)

---

### 11. Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-03 · ✍️ Hao Phung, Matan Levy, Kfir Aberman +1 more

Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesize...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06310v1)

---

### 12. Introspective Features for Failure Prediction in Vision-Language-Action Models

![AI](https://img.shields.io/badge/cs.AI-orange) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-03 · ✍️ Ziyao Shangguan, Ann Song, Tesca Fitzgerald

Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, and their evolution during execution remains underexplored. We hypothesize that these patterns can s...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06308v1)

---

### 13. Low-entanglement tensor-network reservoir computing with memory provided by width

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-03 · ✍️ Ryo Sakai, Kohei Suzuki

We treat the simulation of a quantum reservoir by matrix product density operators at small bond dimension $χ$ as a reservoir in its own right, not as an approximation of the original quantum reservoir, and call it the tensor-network reservoir computer (TNRC). The quantum reservoir is an Ising chain that receives the input at one end. With the standard truncation of the singular values, which foll...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06309v1)

---

### 14. DexNDF: Object-Aware Geometric Dexterous Hand Priors

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-03 · ✍️ Zuhao Liu, Tolga Birdal

Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a share...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06306v1)

---

### 15. Multi-circuit learning of a differentiable noise model and its identifiability from Fisher information

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-03 · ✍️ Ryo Sakai, Yu Yamashiro

We present a method for learning a generic, device-wide Markovian noise model end-to-end from the counts of many structurally different circuits at once, since the output of a single circuit leaves such a model underdetermined. Every channel, attached to a qubit or a coupler, is a completely positive and trace-preserving map of a prescribed Kraus rank, and the circuits are simulated by a different...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.06305v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
