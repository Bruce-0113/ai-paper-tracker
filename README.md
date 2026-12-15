# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-15 20:01 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-14 · ✍️ Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu +2 more

General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22962v1)

---

### 2. Jacobian-Based versus Unscented Nonlinear Recursive Input-Rejection Estimation: Joint Identification of Stiffness, Damping, and Bouc-Wen Hysteresis

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-14 · ✍️ Ibrahim Engin Taze, Martin Masanes Didyk, Yashar Eftekhar Azam

Output-only structural state-parameter identification is complicated by unknown excitation. This study develops an unscented realization of the nonlinear recursive input-rejection estimator (NRIRE), replacing first-order Jacobian moment propagation with two unscented transformations while preserving algebraic input rejection. Neither method requires an input evolution model or an explicit input es...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22960v1)

---

### 3. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-14 · ✍️ Wenrui Bao, Anh Dao, Chetan Choudhary +3 more

Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22959v1)

---

### 4. Provenance Tracing for World Models: Was This Agent Trained in My World Model?

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-14 · ✍️ Bihe Zhao, Xun Wang, Franziska Boenisch +1 more

World models have become foundational environments for agent training, as training in imagination is more efficient than collecting expensive real-world interactions. However, no existing mechanism can verify whether a deployed agent originated from a specific world model. We propose DreamPrint, the first method to trace agents to the world model they were trained in. We watermark the world model ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22953v1)

---

### 5. Silent Completion: What Language Models Do with Unstated Physical Premises

![CL](https://img.shields.io/badge/cs.CL-green) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-14 · ✍️ Arkan Kautsar, Shibo Jin

Physics problems often leave standard idealisations unstated, such as a frictionless ramp or a uniform rod, and a solver can match the reference key simply by filling in the usual convention. Final-answer grading cannot see that choice. We study this silent completion across four frontier language models by pairing each physics problem with two single-edit versions: one that deletes a physical pre...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22952v1)

---

### 6. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-14 · ✍️ Canyu Zhao, Xunzhi Xiang, Zhu Yu +10 more

We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state to preserve such changes, whereas coding agents can build and update explicit worlds but cannot pra...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22951v1)

---

### 7. Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-14 · ✍️ Jini Yang, Chenglin Cui, Seungryong Kim +1 more

We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only o...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22942v1)

---

### 8. The Metacognitive Anatomy of Multi-Turn Failures in LLMs

![CL](https://img.shields.io/badge/cs.CL-green) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-14 · ✍️ Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu +7 more

Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-assessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22939v1)

---

### 9. BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-14 · ✍️ Nengneng Yu, Peiqing Chen, Yuchen You +4 more

Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an interior batch size that shrinks as contexts grow, and existing engines miss it: serial execution fo...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22935v1)

---

### 10. From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo

![AI](https://img.shields.io/badge/cs.AI-orange) ![CL](https://img.shields.io/badge/cs.CL-green)

📅 2026-12-14 · ✍️ Haoyan Yang, Sai Akhil Kogilathota, Xiang Li +3 more

Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a continuous, feedback-driven process. Given a user-defined objective, Zevo coordinates the full lifecycle of model improve...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22933v1)

---

### 11. The minimax regret of convex bandits on an interval

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-14 · ✍️ Andrew Gao, William Gao

We determine the cost of allowing a convex loss to change between rounds of a one-dimensional bandit problem. With $T$ rounds and convex losses from $[0,1]$ to $[0,1]$, the minimax expected regret against the best fixed point in hindsight is of order $\sqrt{T\log(2T)}$. Even a deterministic sequence of quadratics fixed before play forces this rate with exact feedback. The upper bound allows losses...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22929v1)

---

### 12. GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-14 · ✍️ Qi Wu, Tarasha Khurana, Deva Ramanan +1 more

Most multi-view feed-forward 3D reconstruction models build on image encoders pretrained through self-distillation (e.g., DINO). We show that video diffusion models offer a stronger foundation for scaling 3D reconstruction, delivering greater gains in geometric accuracy as pretrained model capacity increases. Video generation provides scalable self-supervision for learning relationships across obs...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22925v1)

---

### 13. Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-14 · ✍️ Khiem Vuong, Nikhil Keetha, Johannes Schönberger +7 more

Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. Current 360° generative models either perform only panoramic outpainting or require a panorama as input, so th...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22924v1)

---

### 14. Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-14 · ✍️ Kisung Shin, Chang-Hoon Jeong, Hanwool Sul +1 more

Reinforcement learning agents that learn tasks in sequence tend to overwrite what they learned before. Most existing methods prevent this by deciding in advance what to protect, such as every weight equally or only the actor. However, whether such a fixed choice matches how the agent is actually forgetting has rarely been examined. To examine this, we probe the actor, the critic, and the shared en...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22921v1)

---

### 15. Private Adapters Can Forget Without Changing: Shared Drift and Private Repair in Multi-Task PEFT

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-14 · ✍️ Wanying Dou, Linkai Peng, Zhixiang Wang +3 more

Freezing a task-specific adapter does not guarantee unchanged predictions when shared parameters remain trainable. In shared-private parameter-efficient fine-tuning, later tasks can change shared LoRA parameters and thereby alter an earlier task's predictive distribution. We call this change shared drift. We study maintenance in systems where all tasks continue to use the same updated shared state...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.22920v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
