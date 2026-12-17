# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-17 06:53 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-16 · ✍️ Shilong Zhang, Shoufa Chen, Yatai Ji +7 more

The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean latents with pretrained representations mitigates this tension. We further argue that improving the representations of noisy latents is the key to pushing the reconstruction-diffusability frontier. Gu...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27231v1)

---

### 2. Cardea: Learning How Much Robot Policies Should Rely on Imagination

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ Xiuyu Yang, Haoyu Zhen, Yuncong Yang +3 more

Joint video-action models, or world action models, generate an imagined future with each action chunk, which their actions attend to. The joint-modeling policy always fully relies on it and the video-free policy never does, yet neither is best on every task. We present Cardea, which learns how much to rely on the imagined future in each state. An imagination gate scales the attention from action t...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27229v1)

---

### 3. OpenVGL: Multi-view Pre-training Enables Efficient Visual Geometry Learning

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ Zhongxiao Cong, Alan Z. Song, Andrew Owens +1 more

Feed-forward visual geometry models have steadily improved by training on ever-larger 3D-labeled datasets, with recent systems using millions of annotated sequences. However, such data is costly to obtain, and often proprietary, making these systems difficult to reproduce and study. We hypothesize that generalizable visual geometry prediction need not rely on large-scale 3D supervision, i.e., mult...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27228v1)

---

### 4. Sampling a Language Model by Perturbing Its Weights

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-16 · ✍️ Akshat Gupta, Alexander Lu, Janice May Lin +4 more

Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27227v1)

---

### 5. MOSAIC: Benchmarking Late-Bound Robotic Manipulation

![AI](https://img.shields.io/badge/cs.AI-orange) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ Tingyi Yang, Yinghua Zhou, Hao Gu +9 more

Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27226v1)

---

### 6. NanoRelive: Interactive Video Replay in Real Time

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ Yue Chen, Xingyu Chen, Kaicheng Yu +2 more

Interacting with a captured video requires faithful visual feedback as users change the camera, revisit moments, and edit objects. We present NanoRelive, a framework for real-time video replay across diverse real-world scenes. Our key insight is to store the world in an editable scene proxy and compact scene tokens, making high-fidelity replay a lightweight refinement task after each interaction. ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27224v1)

---

### 7. DeFormer: Latent-Based Music Source Separation Beyond Four Stems

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-16 · ✍️ Or Tal, Yossi Adi

In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other that absorbs every other instrument. In this work, we introduce DeFormer, a music source separation ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27220v1)

---

### 8. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation

![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-16 · ✍️ Chao Liu, Ying Shen, Shaowei Liu +9 more

Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27215v1)

---

### 9. Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-16 · ✍️ Mantas Mazeika, Addison J. Wu, Richard Ren +6 more

Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices inside AI companies shift from human researchers to these agents, yet little is known about what risks t...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27214v1)

---

### 10. Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-16 · ✍️ Ruirong Huang, Zhe Ou, Jienan Chen +2 more

AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so violations of those limits surface weeks later on a built board. We present PCBUnit, a harness that gives circuit boards unit tests. Our key observation is that the test oracle is already written in dat...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27211v1)

---

### 11. Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ Jiacheng Cui, Xinyue Bi, Jiacheng Liu +2 more

Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output cannot be verified or corrected except by generating again. We explore an alternative paradigm: code as an executable visual representation (CEVR) implemented through an Image-to-Code-to-Image framework, i...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27210v1)

---

### 12. LidarCity: LiDAR Simulation in a Procedurally Generated World

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ Anastasiia Lelekova, Alexandra Ovsyannikova, Anastasiia Leskova +4 more

We present LidarCity, a novel approach for LiDAR generation that harnesses frontier LLMs to automatically construct procedural simulators. Existing approaches to LiDAR generation typically rely on end-to-end generative models, which require large training budgets, extensive tuning, and have unclear failure modes. In contrast, LidarCity uses LLM agents to tune a procedural generator, which then cre...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27206v1)

---

### 13. Data-Free Training of Neural Network Subgrid-Scale Models via Online Optimization of the Germano Identity

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-16 · ✍️ Tom Hickling, Justin Sirignano, Jonathan MacArt

This paper works towards addressing two challenges in large-eddy simulation (LES) subgrid-scale (SGS) modeling: (i) how to scale machine learning (ML) SGS models to high Reynolds numbers when generating direct numerical simulation (DNS) training data is computationally intractable, and (ii) how to stabilize dynamic SGS models without \emph{ad hoc} clipping or averaging. We propose online Germano l...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27198v1)

---

### 14. Perceptually Uniform Sliders for 3D Editing

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-16 · ✍️ David Serrano-Lozano, Duygu Ceylan, Yannick Hold-Geoffroy +3 more

Instruction-based methods let users edit 3D assets from a text prompt but return a single edited asset, leaving users no control over how strongly the instruction is applied. We present perceptually uniform sliders for 3D editing, a training-free method that turns a 3D asset and a text instruction into a continuous sequence of assets, where equal slider steps produce equal perceptual change. Our m...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27192v1)

---

### 15. Conformal Prediction Under Calibration Data Leakage in Language Models

![CL](https://img.shields.io/badge/cs.CL-green) ![AI](https://img.shields.io/badge/cs.AI-orange) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-16 · ✍️ Renjitha Kulavil, Hari Prasad

Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spa...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.27189v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
