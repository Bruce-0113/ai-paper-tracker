# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-02 22:25 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. MARS: Segment Anything via Correspondence Matching

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Yufei Deng, Youmin Zhang, Junchao Yuan +5 more

Promptable segmentation tells a model where the target is but not what it looks like, so even correct point prompts can leak into the background or leave holes. We recast the task as correspondence matching and introduce MARS: each positive point becomes a visual prompt pairing its position with the image feature sampled there, and a ViT matches these prompts against the whole image before a DPT h...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02457v1)

---

### 2. Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-01 · ✍️ John Lau, Ziheng Tan, Chenyu Lu +5 more

Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks across 145 real-world websites. Each task specifies a starting URL and source boundary for studying ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02456v1)

---

### 3. GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Runyi Yang, Mengjiao Ma, Letian Shi +6 more

Structured latent diffusion can now generate high fidelity single 3D object Gaussians, while practical scene-level counterparts remain limited in scope and fidelity. We present GaussianDiT, a framework for fast generation of indoor 3D Gaussian scenes via diffusion. We first learn a compact and structured full scene Gaussian encoder by leveraging a pretrained 3DGS foundation model in our generative...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02454v1)

---

### 4. CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Junyuan Xiao, Yawen Shao, Siyu Ren +12 more

Interactive video world models often struggle to preserve scene identity and geometry across viewpoint changes and extended exploration. We present CohereWorld, a reinforcement learning post-training framework that introduces two complementary rewards for spatial and long-horizon consistency. The Cross-Action Branch Consistency Reward aligns jointly visible scene content across noise-matched actio...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02452v1)

---

### 5. Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Shangye Song, Yun Sing Koh, Xinyu Zhang

Larger diffusion transformers (DiTs) generate higher-quality images at the cost of many more parameters. Looped DiTs avoid this by running a shared group of blocks several times per sampling step. However, their sampling remains slow, since every step runs the full network, including several passes of the shared blocks. Training-free caching methods typically reuse cached results after a warm-up o...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02451v1)

---

### 6. RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Maksat Kengeskanov, Nina Konovalova, Ramazan Fazylov +2 more

Animation of human characters and control of humanoid robots both require generative models of interaction. Generated interactions should adhere to input instructions, scene context, social norms and physical plausibility. While recent work has made great progress in human motion generation, generation of interactions remains agnostic to scene context and person-specific instructions. To address t...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02450v1)

---

### 7. Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-01 · ✍️ Ruixiang Zhang

Numerical differences between rollout and training engines introduce drift into language model reinforcement learning (RL) policy gradients. Score centering (SC) cancels this drift at the token level, where each step independently subtracts the expected score under the sampler. Sequence-level RL methods instead weight an entire response by one bounded importance ratio, enabling mixture-of-experts ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02448v1)

---

### 8. WASD: Writing Agents Steer Dreams

![AI](https://img.shields.io/badge/cs.AI-orange) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-01 · ✍️ Xi Lin, Zhixu Li, Wenqian Zhang +3 more

General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface for agents to reliably steer the RFM. We introduce Writing Agents Steer Dreams (WASD), which steers a World Action Model (...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02446v1)

---

### 9. SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-01 · ✍️ Minkyeong Jeon, Seokju Cho, Eunju Yang +9 more

Multi-step spatial agents achieve strong 3D/4D reasoning by planning and writing tool-calling code across turns, yet this iterative loop incurs heavy multi-turn decoding and tool latency even on large models, and struggles on lightweight vision-language models (VLMs) due to unrecovered code errors, repeated perception calls, and misread visual outputs. We propose SpatialPaw, a training-free agenti...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02447v1)

---

### 10. CoRest: Multi-View Image Restoration with Geometric Guidance

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Yu-Ju Tsai, Lee Hsin-Ying, Ming-Hsuan Yang

Multi-view image collections often contain both sharp and degraded observations of the same scene. Restoring each image independently overlooks details visible in other views, while generative restoration may introduce plausible content that does not match the scene. Using complementary views is challenging because viewpoint changes, partial overlap, and varying image quality make useful reference...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02445v1)

---

### 11. What if ...? Interventional Resimulation of Physical Interactions from Video

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Rui Zhang, Yuming Li, Yingbang Zang +7 more

Humans can mentally rewind a physical scene to envision altered outcomes or new viewpoints. Yet existing controllable video models typically steer motion from a static frame or with 2D cues that leave ongoing momentum ambiguous, while physics-based pipelines rely on test-time 3D reconstruction or external simulators. We study physical scene resimulation from video through an end-to-end approach th...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02444v1)

---

### 12. 4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Nathalie Claire Chang, Yehonathan Litman, Xiaoxuan Ma +4 more

We present 4DAnything, a feed-forward generative model that reconstructs complete 4D object geometry, appearance, deformation, and camera-space transformation from casually captured monocular videos. While optimization-based methods can reconstruct dynamic objects from real-world videos, they require costly per-sequence optimization; conversely, feed-forward alternatives enable efficient inference...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02443v1)

---

### 13. Freehand: The Bitter Lesson Comes to Agent Harnesses

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-01 · ✍️ Zezi Zeng, Yuke Zhao, Muzhao Tian +7 more

The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool suites and timeouts fix how to act, and threshold compaction decides what to remember -- and every such...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02442v1)

---

### 14. Unified Multi-view Reconstruction and View Synthesis for Scalable Visual Geometry Learning

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Hanzhe Hu, Shubham Tulsiani

Multi-view visual geometry learning has made rapid progress, but its scalability remains limited by supervision. State-of-the-art reconstruction models typically rely on datasets with geometry and camera annotations, which are costly to obtain, while novel-view generation models similarly require calibrated multi-view data, restricting their ability to learn from raw video collections. We present ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02440v1)

---

### 15. Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-01 · ✍️ Guian Fang, Mengsha Liu, Mike Zheng Shou

Automatically generating scientific method figures requires both content faithfulness and geometric correctness. Existing approaches fall into two families: one directly produces non-editable raster images, while the other generates vector code but asks the model to predict absolute coordinates, which is where layout errors originate and where they are hardest to repair automatically. We propose A...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.02439v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
