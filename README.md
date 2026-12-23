# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-23 06:54 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Kyungwon Cho, Byungjun Kim, Shengze Wang +5 more

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a firs...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37754v1)

---

### 2. ConvNets Beat Transformers in Parameter-Matched Looped Vision Models

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Chaohao Yang, Jin Hong Moon, Anand Bhattad

Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to interact in a single layer, a conventional ConvNet typically requires many layers to do the same. Looping offers a simple solution. By repeatedly applying the same local filters, the receptive field grows w...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37755v1)

---

### 3. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Minghui Guo, Linghao Liu, Meng Luo +2 more

Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kin...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37753v1)

---

### 4. CoWTracker2: Motion-Aware Sparse Point Tracking by Warping

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Zihang Lai, Tom Monnier, Andrea Vedaldi

Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to sparse tracking. The key is to restore the local context that sparse tracking loses by co-tracking support point...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37752v1)

---

### 5. Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

![LG](https://img.shields.io/badge/cs.LG-purple) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Chongjun Tu, Wei Cheng, Peng Ye +4 more

Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at sm...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37744v1)

---

### 6. VOVR: Effective Vision-Only Video Restoration

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Yujing Sun, Rongyuan Wu, Lingchen Sun +3 more

Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of t...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37737v1)

---

### 7. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos

Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has a...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37736v1)

---

### 8. Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-22 · ✍️ Adnan Faisal, Shiti Chowdhury, Ajwad Abrar

Text-to-image (T2I) generative models are increasingly used in education, advertising, and digital communication, raising concerns about demographic representation. These models can reproduce occupational stereotypes and reinforce traditional social roles through imbalanced representations of gender, age, and race. Although previous studies have examined demographic bias and mitigation, integrated...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37735v1)

---

### 9. FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-22 · ✍️ Zhiyang Chen, Fan Long, Zhendong Su

LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37731v1)

---

### 10. Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-22 · ✍️ Mona Schirmer, Edward Eichhorn, Metod Jazbec +2 more

LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (problem, method, and evaluation) of all 100K papers submitted to ICLR from 2017 to 2027 and track how the toolkit researchers ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37726v1)

---

### 11. CompSteer: Controllable Video Compositing via Spatiotemporal Interaction Maps

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Peiqing Yang, Yijun Li, Qing Liu +7 more

Video compositing aims to seamlessly integrate foreground (FG) and background (BG) footage captured under different conditions. Achieving realistic composites requires modeling bidirectional FG-BG photometric interactions: the BG lighting determines how different parts of the FG appear, while the FG induces effects such as shadows and reflections on the BG. Existing methods often focus on one dire...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37723v1)

---

### 12. DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-22 · ✍️ Mehrdad Mohammadi, Douglas G. Simpson

Dynamic prediction in longitudinal studies often conditions on age or disease duration measured from an estimated rather than observed origin, leading to systematic timing errors. We propose distributional registration (DReg), a modular approach that constructs a calibrated age from pre-landmark biomarker histories before modeling residual event risk. The method aligns individual biomarker histori...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37718v1)

---

### 13. Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Zeyuan Yang, Jiaben Chen, Yuncong Yang +1 more

During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decisions requires understanding both the user's intent and the evolving visual context. We present Bandera, a cascaded multimodal full-duplex system that decouples reasoning from real-time turn-taking. A vis...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37717v1)

---

### 14. Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-22 · ✍️ Gal Fiebelman, Ishay Be'ery, Ianir Ideses +1 more

Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth....

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37715v1)

---

### 15. FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-22 · ✍️ Marianne Arriola, Yonggan Fu, Nicolai Oswald +9 more

Standard speculative decoding methods typically rely on lightweight auxiliary drafters whose limited capacity can constrain proposal quality. We introduce FuseSpec, a speculative decoding framework that uses the target model itself to verify the current proposal and draft next-round proposals in a single forward pass. Our framework equips the frozen target model with a LoRA adapter that enables pa...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.37709v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
