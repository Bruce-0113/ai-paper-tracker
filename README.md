# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-26 06:59 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ Shengqiong Wu, Michael Ying Yang, Long Chen +3 more

Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41457v1)

---

### 2. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ Yiran Guan, Cheng Wang, Yuhan Liu +5 more

Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streamin...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41456v1)

---

### 3. WorldShop: Training-Free Scene Editing for Interactive World Models

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-24 · ✍️ Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag

Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that di...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41455v1)

---

### 4. WAM Beats VLA on Most Tasks in a Controlled Comparison

![AI](https://img.shields.io/badge/cs.AI-orange) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ Ying Wu, Boxuan Dong, Heshuai Li +6 more

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41454v1)

---

### 5. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ You Qin, Bobo Li, Roger Zimmermann +1 more

Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames. We present StreamFork, a dual-system framework for parallel streaming video reasoning. A lightwei...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41453v1)

---

### 6. RSIBench: Can AI Agents Improve Their Own Harnesses?

![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-24 · ✍️ Yuxuan Zhang, Haoxiang Cao, Weicheng Gu +59 more

Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41450v1)

---

### 7. RGBX-SR: RGB-Guided Intrinsic Super-Resolution

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ George Z. Wei, Michael Fischer, Krishna Kumar Singh +1 more

Intrinsic properties such as depth, surface normals, albedo, and irradiance support a range of vision and graphics tasks, yet existing prediction models often produce low-resolution outputs. We address the problem of upsampling and restoring low-resolution intrinsic maps using high-resolution RGB images as guidance. A key challenge is that boundaries in RGB images do not necessarily correspond to ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41449v1)

---

### 8. Strongly Language-Centric Causal World Models

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-24 · ✍️ Shengqu Cai, Jiuhai Chen, Zhiyang Xu +8 more

World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language inte...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41447v1)

---

### 9. PixRenderer: VAE-Free Streaming Generative Reference Rendering

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ Guian Fang, Dongyue Lu, Shengju Qian +7 more

Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41443v1)

---

### 10. Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ Wei Cao, Hao Zhang, Jiapeng Tang +5 more

Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41441v1)

---

### 11. Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-24 · ✍️ Jonguk Cheon, Jeonghwa Heo, Seokjin Park +4 more

Robots that repeatedly operate in one place should become seasoned, learning how users' activities change object arrangements. Studying this ability requires long histories linking object states to the activities behind their changes. We introduce Seasoned Place, a real-world benchmark spanning two rooms, 180 chronologically ordered sessions, and 362 object instances. It provides RGB-D, LiDAR, and...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41439v1)

---

### 12. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-24 · ✍️ Zhexuan Xu, Yuchen Yan, Zuojun Li +28 more

Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41437v1)

---

### 13. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-24 · ✍️ Guanlin Mo, Kangke Cheng, Hu Ding

Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we pre...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41435v1)

---

### 14. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-24 · ✍️ Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker +2 more

Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the te...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41432v1)

---

### 15. Auditing LLM-as-a-Judge Biases in Decision Models

![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-24 · ✍️ Wanqiong Deng, Zixiang Xu, Yue Zhao

Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it changes the outcome. Generative LLM judges favor an answer for its position, a majority, an authority, or self-authorship; decision models are trained from such LLMs, their backbones. Do they carry these...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.41429v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
