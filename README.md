# 🤖 Daily AI Papers

> Auto-updated every day at 09:00 Taipei time · Last sync: **2026-12-30 07:39 UTC**

Tracking: `cs.AI` · `cs.LG` · `cs.CV` · `cs.CL`

---

### 1. PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-29 · ✍️ Yawen Luo, Nanxuan Zhao, Ziwen Chen +5 more

Existing unified multimodal models (UMMs) struggle with fine-grained image generation and editing, such as multi-object composition and precise spatial manipulation. This limitation mainly stems from an internal capability disconnect: although the understanding tower exhibits strong visual grounding and planning, UMMs lack an effective mechanism to transfer these priors to the generation tower for...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47191v1)

---

### 2. Imagine a World with an Evolving Panoramic Memory

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-29 · ✍️ Sibo Wu, Binbin Huang, Shenhan Qian +2 more

We present GenFusion360, a method that generates and progressively revises explorable 3D scenes through an evolving panoramic memory. This memory consists of a compact set of panoramas at distinct camera centers, preserving image-space appearance across rounds while providing broad coverage, parallax, and complementary visibility. Given unposed perspective photographs, a feed-forward model reconst...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47188v1)

---

### 3. Bridging Perceptual and Analytic Dynamics via Function Alignment

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-29 · ✍️ Yuxuan Wu, Gus Xia

Human modeling of complex processes often involves multiple representations that capture different aspects of the same underlying reality. Information available in one representation can help us predict how another will evolve. Many approaches exploit this relationship by mapping the representations into a shared space and predicting their evolution with a single model. Yet the predictive function...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47187v1)

---

### 4. WorldBind: Surfel-Anchored Memory for Persistent World Generation

![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-29 · ✍️ Zijie Wu, Wenbo Hu, Wangbo Yu +4 more

Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations. Existing explicit 3D memories associate surfaces by noisy 3D proximity and suffer from false splits/merges and in-place overwriting, whereas retrieval-based memories lack consistent 3D surface alignment across novel views and accumulate drifted revisit o...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47186v1)

---

### 5. Toner: Improving Muon and AdamW with Input Geometry

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang +1 more

In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates whe...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47176v1)

---

### 6. Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Khoi Tran, Minh-Khang Tran, Minh-Hieu Duong

For a finite training set, the exact field of conditional flow matching, which networks approximate, memorises: its deterministic flow returns training examples almost surely. Which modifications of this field, by label noise, classifier-free guidance or compositional generation, move its endpoints off the training set? If every combined field gives all training examples positive weight, as under ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47173v1)

---

### 7. Selection Regret: Validating Automatic Evaluators for Robot Policies

![AI](https://img.shields.io/badge/cs.AI-orange) ![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Dongda Li, Senem Velipasalar

Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies. A rank correlation does not say whether the evaluator's top pick is the best policy or what a wrong pick costs. We introduce a decision-level audit. It reports the pick, its selection regret (how much worse the pick is than the best policy under...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47170v1)

---

### 8. Towards a Universal Sequence Embedding: A Multi-Domain, Multi-Task Benchmark for Self-Supervised Methods

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Egor Surkov, Andrey Savochkin, Grigorii Gulii +9 more

Self-supervised learning (SSL) aims to learn reusable representations. However, existing benchmarks, particularly for event-sequence data, provide limited evidence of how effectively the same pretrained encoder can serve multiple downstream tasks. The focus on individual domains also limits comparisons of SSL objectives across different types of sequential data. We introduce a benchmark spanning 1...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47169v1)

---

### 9. Poisson Limits of Bernoulli Bandits

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Wenjia Ba, Lin Fan, Peter W. Glynn +1 more

We study Bernoulli bandits in the ``hard luck'' parameter regime, where the success probabilities are small across actions and contexts, and the time horizon scales inversely with the success probability level. In this regime, we show that the process-level dynamics of a broad class of randomized policies in a discrete-time Bernoulli bandit can be approximated by those of corresponding policies in...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47167v1)

---

### 10. WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations

![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-29 · ✍️ Suhwan Choi, Jaeyoon Jung, Seonghu Jeon +12 more

Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0, a compact 9B VLM trained in simulation to remember, reason and act. It remembers evidence that is n...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47164v1)

---

### 11. Federated Multimodal Learning for Multilabel Thoracic Disease Classification with LLaVA-Med

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-29 · ✍️ Deepti Gupta, Lulu Xie, Akshay Mhatre +3 more

Automated multilabel thoracic disease classification has substantial clinical value, yet multimodal data and patient privacy constraints complicate AI deployment. We present a federated multimodal learning framework for classifying 14 thoracic conditions using chest X-rays, free-text radiology reports, and structured patient metadata from MIMIC-CXR-JPG, MIMIC-CXR, and MIMIC-IV. We systematically b...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47157v1)

---

### 12. Trojan Workers in Decentralized LLM Inference

![LG](https://img.shields.io/badge/cs.LG-purple) ![AI](https://img.shields.io/badge/cs.AI-orange)

📅 2026-12-29 · ✍️ Niccolò Ronchetti

Decentralized AI worms such as Akvan shard an open-weight large language model (LLM) across compromised edge and IoT devices to generate exploits without a central server or kill switch. Because the weights are public, a defender can join the swarm with a honeypot (Trojan) worker hosting one interior layer to quietly sabotage generated code. Prior work assumes peer-to-peer activation monitors easi...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47153v1)

---

### 13. Which Noise Levels Matter in Diffusion on Discrete Data? Learning and Sampling via Log-Sobolev Inequalities

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Yi Han, Hai-Xiao Wang

Diffusion models denoise data across many noise levels. Which levels must be learned accurately, and how do errors at different levels affect generation? We answer both questions for discrete sequences satisfying a discrete log-Sobolev inequality (LSI) with constant $C$. When scores come from a single model law, we prove that Gaussian score error at one low level can be exponentially small while m...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47148v1)

---

### 14. PixelWorld: Physically Consistent Video Generation with Pixel Programming

![AI](https://img.shields.io/badge/cs.AI-orange) ![CV](https://img.shields.io/badge/cs.CV-blue)

📅 2026-12-29 · ✍️ Siyuan Ma, Ruotian Peng, Yuntian Wang +11 more

Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion. We observe that LLMs can write code not only to model a scene and its physical ...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47147v1)

---

### 15. uFedProto: Unsupervised Prototype Based Federated Learning for Non-IID Load Forecasting

![LG](https://img.shields.io/badge/cs.LG-purple)

📅 2026-12-29 · ✍️ Yohannis Kifle Telila, Dumindu Tissera, Katarina Grolinger

Accurate energy load forecasting is essential for the reliable and cost-effective operation of modern power systems. The increasing availability of energy consumption data from distributed sources, such as smart meters and IoT devices, offers opportunities to improve forecasting accuracy. However, aggregating sensitive data for centralized model training raises privacy concerns. Federated learning...

🔗 [Read on arXiv](http://arxiv.org/abs/2612.47137v1)

---

_This README is generated automatically by [GitHub Actions](.github/workflows/fetch_papers.yml)._
