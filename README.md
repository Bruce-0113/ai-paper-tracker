# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-11 16:06 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-10 · ✍️ Kartik Narayan, Tian Cao, Zhen Yang +5 more

Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17347v1)

---

### 2. Code as Pixels: Language Model Programs for Better Image Diffusion

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-10 · ✍️ Hongyang Du, Yunfei Xie, Cheng Wan +7 more

Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity e...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17346v1)

---

### 3. VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-10 · ✍️ Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang +4 more

Museum specimens sealed in jars of preserving fluid or embedded in resin can only be photographed through their containers, where straight-ray methods bake the refraction into the object. Implicit methods trace refracted rays through a closed container but render at less than one frame per second, while fast Gaussian methods handle only one open water surface or thin glass that does not bend light...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17345v1)

---

### 4. SoPhy: Physically Plausible Video Generation via Self-Distillation

![CV](https://img.shields.io/badge/cs.CV-blue) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-10 · ✍️ Md Haider Zama, David Romero, Salman Khan +2 more

Video diffusion models can synthesize visually realistic scenes but often struggle to generate physically plausible motion and interactions. Recent approaches address this limitation by transferring knowledge from separately pretrained video understanding models. We investigate whether useful physical guidance can instead be obtained from the generative model itself. Our approach builds on a simpl...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17344v1)

---

### 5. MAGE: Metric Agentic Geometry Estimation using Accidental Rulers

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-10 · ✍️ Guangzhao He, Linyi Jin, Pratul P. Srinivasan +8 more

Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately requires large amounts of real-world data, which are difficult to collect outside of controlled indoor environments or driving vehicles. As a result, current metric depth estimators rely heavily on s...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17342v1)

---

### 6. SoundingBoxes: What, When, and Where Sounds Occur in Videos

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-10 · ✍️ Mengyu Yang, Oriol Nieto, Johannes Imort +7 more

Understanding the sounds in a video requires knowing what each sound is, when it occurs, and where it is coming from. Existing works address these questions through separate tasks, such as sound source localization, diarization, sound event detection, and captioning, leading to specialized models and disconnected outputs. We instead unify these into one task called dense audio-visual grounding and...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17343v1)

---

### 7. Learning Electron Densities for Quantum-Informed Modeling of Biological Systems

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-10 · ✍️ Alejandro J. Garza, Duccio Malinverni, Nidhin Thomas +10 more

All ground-state properties of a molecular system are encoded in its electron density. However, accurately predicting these properties requires computationally expensive ab initio methods to calculate the density, restricting simulations to small systems and short timescales. Machine learning offers a faster route to electron densities, but its ability to reproduce experimental observables and gen...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17340v1)

---

### 8. Agentic Video Motion Editing with Point Tracks

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-10 · ✍️ Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee +5 more

Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven vi...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17336v1)

---

### 9. Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-10 · ✍️ Honggyu An, Mungyeom Kim, Minkyeong Jeon +8 more

Streaming feed-forward 3D Gaussian Splatting (3DGS) processes a stream of input images, enabling scalable reconstruction of long sequences and scene updates as new observations arrive. However, existing methods predict pixel-aligned Gaussians and therefore generate redundant Gaussians in overlapping regions, which make the representation heavy and expensive, accumulate misalignment across chunks, ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17335v1)

---

### 10. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-10 · ✍️ Jiacheng Zhu, Yuxiang Wei, Fred Zhang +22 more

AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17333v1)

---

### 11. Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-10 · ✍️ Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo +1 more

Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from stud...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17326v1)

---

### 12. PhysHow: Grounding Procedural Knowledge into Physical Experience

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-10 · ✍️ Jieneng Chen, Ruihong Shen, Chengxin Qian +7 more

Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills when tilted, details a robot can learn only by trying. We present PhysHow, which grounds written proce...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17324v1)

---

### 13. Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-10 · ✍️ Deheng Zhang, Letian Shi, Sayan Deb Sarkar +7 more

Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the training distribution without learning to identify the visual evidence that supports their predictions. This motivates explicit supervision of both what spatial evidence a model should extract and how ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17323v1)

---

### 14. Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-10 · ✍️ Yulun Zhang, Ren-jian Wang, Zixiang Jiang +3 more

We study the problem of multi-objective layout optimization for automated warehouses, where hundreds to thousands of robots are coordinated to transport packages from one location to another. Previous works have attempted to optimize the system throughput of warehouses by optimizing their layout (e.g., the physical locations of the storage shelves) while assuming a fixed storage capacity (i.e., th...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17322v1)

---

### 15. A reliable AI-powered Kaplan-Meier estimator

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-10 · ✍️ Rebecca Farina, Allen Goodman, Nikita Makarov +1 more

A major failure mode for clinical trials is enrolling too few patients to draw meaningful conclusions, particularly when the outcome of interest is an event time---the duration of time until some adverse event, such as a cardiac event or cancer progression---which we may not observe for every patient. Suppose one also has access to the covariates of many more individuals from the same population, ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.17321v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
