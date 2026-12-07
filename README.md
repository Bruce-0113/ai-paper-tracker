# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-07 09:29 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. StereoViT: Stereo Vision Transformer for Robust Robot Manipulation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Dingxi Zhang, Alexey Gavryushin, Bernt Schiele +2 more

Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leavin...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07985v1)

---

### 2. Predicting Final Model Behavior with Function Coordinates is Feasible

![LG](https://img.shields.io/badge/cs.LG-purple) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ George Stoica, Yashas Samaga, Ali Farhadi +2 more

Forecasting a model's final performance from partial training trajectories can reduce the cost of large-scale pretraining. Existing approaches typically predict aggregate metrics such as accuracy or loss, but these metrics provide an incomplete picture of how a model will behave on individual examples. We introduce the problem of function-space endpoint forecasting: estimating a model's final pred...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07984v1)

---

### 3. ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Jaehyeok Kim, Dan Xu

Single-image amodal scene reconstruction requires complete object shapes that remain faithful to the observation and compatible with their surroundings. Independently generated shapes can exhibit geometric incompatibilities that pose and scale alignment alone cannot resolve, while monocular estimates can misrepresent the relative structure of partially occluded objects. We introduce ReGIC, a train...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07983v1)

---

### 4. PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Qiushi Lyu, Qianlan Yang, Ziqi Pang +6 more

Streaming long-video understanding is a realistic setting for always-on video assistants, where visual input arrives continuously and users may ask questions at arbitrary times. We study streaming long-video question understanding (QA) under a unified temporal formulation in which multiple questions are revealed over time and may concern the past, present, or future relative to their query times. ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07981v1)

---

### 5. AOPSI: Assisted On-Policy Self-Improvement for World Action Models

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-04 · ✍️ Jaden Park, Yiqun Mei, Yong Jae Lee +1 more

Robot learning relies heavily on expert demonstrations, which are costly to collect and often limited in diversity. Consequently, World Action Models (WAMs) trained on these demonstrations suffer from action-exposure bias: during closed-loop execution, deviations of predicted actions from expert actions shift the visited state distribution away from the training data, degrading subsequent predicti...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07980v1)

---

### 6. Re-Aim: Correcting Trajectory Drift in Frozen Video World Models

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Alican Karaomer, Yordanka Velikova, Liming Kuang +6 more

Camera-controlled video world models enable long-horizon scene exploration, yet their realized camera trajectories can drift substantially from the commanded ones. Standard trajectory alignment can obscure this drift, masking 75 to 95 percent of the position error across six released models. We introduce Re-Aim, a training-free, plug-and-play closed-loop controller that corrects camera drift in fr...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07976v1)

---

### 7. To Keep or to Drop? Quality-Conditional Set Intervention for Multimodal Generation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Feng Yuan, Dingdu Hu, Xi Xuan +6 more

An available source can degrade a multimodal generator rather than help it, yet prior work mostly treats reliability via soft weighting or input scoring rather than a counterfactual question: does physically deleting that source improve the synthesized target? We introduce Quality-Conditional Set Intervention (QCSI), defining source reliability as the signed fidelity gain of physical deletion and ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07968v1)

---

### 8. A Simple World Action Model

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Haodong Li, Shaoteng Liu, Wei Huang +10 more

World action models (WAMs) use visual world modeling to guide action prediction from current observations. In the setting of next-action-chunk prediction on tasks seen during training, existing WAMs often use downstream visual fine-tuning, future imagination, and iterative action denoising to turn pretrained vision models into robot policies. But are these mechanisms necessary? We show that good p...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07966v1)

---

### 9. Manifold-Weighted Neural Networks

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-04 · ✍️ Junyu Ren, Lek-Heng Lim

We establish universal approximation for neural networks whose weight matrices take values in matrix manifolds. The nonlinear matrix manifolds considered here arise as orbits of classical Lie group actions and are embedded in an ambient space of matrices. We present a catalog of such manifolds, one that includes many well-known manifolds in geometry and physics, and that is complete in a qualified...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07950v1)

---

### 10. CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Heyuan Li, Xiaoning Huang, Shujian Yu +6 more

Heat Kernel Textures (HKTex) represents mesh appearance directly on the surface using learnable anisotropic heat kernels, avoiding UV seams and parameterization distortion. However, their approximately elliptical footprints and gradually decaying responses leak color across sharp boundaries, resulting in blur and artifacts. HKTex uses signed color residuals to compensate for this leakage, but doin...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07945v1)

---

### 11. PANAME: An Open-Source Library for Evaluating the Privacy of AI Models

![AI](https://img.shields.io/badge/cs.AI-orange) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-04 · ✍️ Raphaël Couronné, Nicolas Berkouk, Benoît Marion +21 more

We introduce PANAME (Privacy AuditiNg of AI ModEls), an open-source Python library to evaluate the privacy of AI models. PANAME provides a unified and modular framework based on model wrappers, supporting models accessed locally or remotely through APIs, across different frameworks and tasks. Currently, it implements extraction methods such as membership inference and data reconstruction, covering...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07943v1)

---

### 12. Denoising Predictive Coding: End-to-End Generative World Models

![CV](https://img.shields.io/badge/cs.CV-blue) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-04 · ✍️ Dongwon Kim, Yeho Gwon, Gawon Seo +4 more

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-orient...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07941v1)

---

### 13. An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Han Liu, Bogdan Georgescu, Pranjal Sahu +7 more

Routine radiology reports offer abundant supervision for medical foundation models (FMs). However, free-text reports vary in wording and structure, while alignment between images and full reports leaves finer clinical detail implicit. We propose a compositional clinical ontology that organizes varied report descriptions into structured clinical knowledge at multiple levels of granularity. The onto...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07933v1)

---

### 14. FruitPoseFormer: Multi-Instance Fruit Pose Estimation with Support-Conditioned Spatial Readout

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Al Bashir, Razia Sultana Rimi, Partho Ghose +3 more

Robotic fruit harvesting requires accurate fruit pose estimation to support target selection and detachment. Existing detector-based approaches rely on predefined fruit regions, while general-purpose multi-instance pose estimators are not tailored to fruit geometry. This paper presents FruitPoseFormer, a detector-free framework for jointly detecting fruit instances and estimating their keypoints d...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07931v1)

---

### 15. Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-04 · ✍️ Leandro Di Bella, Joseph Mimassi, Leon Denis +1 more

Perception in harsh robotics domains, including low-altitude aerial, underwater, and space, relies increasingly on multi-band sensors, yet the spectral signal is routinely discarded at the tracking stage. We argue this is a missed opportunity: material-dependent reflectance differences that are invisible in RGB imagery persist even when targets subtend only 10--20 pixels, making them the most reli...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.07930v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
