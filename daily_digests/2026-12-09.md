# AI Research Digest — 2026-12-09

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 113 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 174 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 19 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332)**  
  ⬆ 14 upvotes — We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. To
- **[The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063)**  
  ⬆ 39 upvotes — Mixture-of-experts (MoE) inference on consumer hardware is bounded by weight memory: a 35B-class model is 19.5GB at 4-bit, and sparsity shrinks the compute per token, not the bytes that must be held. Naive offloading to SSD does not help on its own, because layer N+1's experts must be chosen before 
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 82 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 81 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing](https://huggingface.co/papers/2612.04209)**  
  ⬆ 17 upvotes — PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: layout mistakes on photographed and deformed pages, and long-tail content the recognizer rarely sees. Its new layout model, PP-DocLayoutV4, predicts quadrilateral
- **[OpenDevin: An Open Platform for AI Software Developers as Generalist
  Agents](https://huggingface.co/papers/2407.16741)**  
  ⬆ 89 upvotes — Software is one of the most powerful tools that we humans have at our
disposal; it allows a skilled programmer to interact with the world in complex
and profound ways. At the same time, thanks to improvements in large language
models (LLMs), there has also been a rapid development in AI agents that


## HF Daily Papers (Today, by Upvotes)
- **[ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training](https://huggingface.co/papers/2612.09708)**  
  ⬆ 59 upvotes — We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. We introduce ZGCM-1.5-27B, a fully open model built from Qwen3.8-27B. Through Environment-Task RSI, we iteratively convert model failure
- **[Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model](https://huggingface.co/papers/2612.12517)**  
  ⬆ 47 upvotes — A voice assistant must start replying within a second, but a hard question needs seconds of reasoning. A live news anchor faces the same constraint: the anchor keeps the programme flowing without dead air, while an executive producer (EP) in the earpiece works out the facts, figures and conclusions.
- **[Code Any Shape: Feedforward 3D Program Generation from a Single Image](https://huggingface.co/papers/2612.11712)**  
  ⬆ 38 upvotes — Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://huggingface.co/papers/2612.12838)**  
  ⬆ 34 upvotes — Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observes while producing a
- **[MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion](https://huggingface.co/papers/2612.13005)**  
  ⬆ 32 upvotes — Reconstructing city meshes from aerial images typically relies on per-scene optimization, which requires dense observations and is repeated for every new city. 3D generative models learn a prior that completes unobserved regions from a single image, but they generate objects in a normalized space wi
- **[EdenLive: Real-Time Generative Rendering from Any Visual Reference](https://huggingface.co/papers/2612.11880)**  
  ⬆ 28 upvotes — We present EdenLive, a real-time generative video renderer for interactive applications in the Project Eden series. EdenLive continuously renders enhanced and stylized video from reference videos of different geometric granularities that range from proxy videos, namely simplified renderings produced
- **[ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://huggingface.co/papers/2612.09310)**  
  ⬆ 20 upvotes — On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. Reward extrapolation strengthens this supervision by amplifying teacher--student log-probability gaps, producing more discriminative targets that can improve student learning. However, we obser
- **[WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700)**  
  ⬆ 19 upvotes — Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and 
- **[Quantization Everywhere with Rotated Fourier Surrogate](https://huggingface.co/papers/2612.00568)**  
  ⬆ 17 upvotes — Quantization is essential for efficient neural network deployment, whereas its optimization overwhelmingly relies on the Straight-Through Estimator (STE). However, STE discards the structure of the quantization operator by replacing its derivative with an identity mapping, resulting in a mismatch be
- **[DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data](https://huggingface.co/papers/2612.09718)**  
  ⬆ 16 upvotes — Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult. In contrast, egocentric human demonstrations offer a scalable source of supervision, but are often noisy and suboptimal for dexterou

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684v1)**  
  We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and t
- **[Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](https://arxiv.org/abs/2612.13678v1)**  
  Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We a
- **[OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](https://arxiv.org/abs/2612.13675v1)**  
  As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the 
- **[Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](https://arxiv.org/abs/2612.13673v1)**  
  AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judge
- **[Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?](https://arxiv.org/abs/2612.13667v1)**  
  Does a language model contain a representation of the correct answer to a causal question even when it does not give that answer? Studies have shown that the hidden states of a model encode information that the model does not necessarily output. We test this gap on the Corr2Cause benchmark for two i
- **[Why Does Deep Learning Generalize? Coherent Fitting](https://arxiv.org/abs/2612.13660v1)**  
  Why do deep learning models memorize 100% random labels yet generalize on structured data? How do they avoid overfitting? We find a ratchet mechanism in which Cancellation Tension forces models to progress from simple, shared features to finer ones ahead of memorization--whereas random labels offer 
- **[A standardized schema for automated meta-analysis of white-matter tracts literature](https://arxiv.org/abs/2612.13658v1)**  
  Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and is vital for understanding development, aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major WM tracts
- **[Multitask, Every Region, All at Once: Region-Conditioned Simulation-Based Inference with Signal Detection and Region Evaluation at Colliders](https://arxiv.org/abs/2612.13657v1)**  
  Collider simulations jointly encode whether an event is signal or background, the physics parameters governing signal events, and the kinematics used to define the signal regions. Standard pipelines with machine learning treat these as separate problems: training a classifier for signal detection, p
- **[When Early Offline Evaluation Rejects Better Conversion Models](https://arxiv.org/abs/2612.13650v1)**  
  Conversion-rate models are often compared offline on recent clicks whose conversions are still arriving. Such comparisons favor the model with lower average logits on the pending conversions. On Criteo data with 30-day labels, a network trained with a delayed-feedback loss had the lower mature log l
- **[Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](https://arxiv.org/abs/2612.13645v1)**  
  Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability 

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai)**  
  Learn how OpenAI uses Codex to coordinate vulnerability response, assess risks across software products, and test defenses before patches are available.
- **[Perplexity builds and secures AI search with Codex and Daybreak](https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex)**  
  See how Perplexity users complete complex tasks with GPT-6 Astra and GPT-6 Sol, while its engineers build software with Codex and Daybreak.
- **[Millennium expands access to OpenAI models and expertise](https://openai.com/index/millennium-expands-openai-access)**  
  Millennium is expanding access to ChatGPT and Codex under a multiyear agreement. OpenAI engineers will continue working with the investment firm’s teams.
- **[Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography)**  
  OpenAI and Anthropic report weaknesses in some cryptography used online and support faster adoption of NIST’s post-quantum standards, which are unaffected.
- **[Expanding AI access for California’s public servants](https://openai.com/index/expanding-ai-access-california-government)**  
  Eligible California state and local agencies can get ChatGPT Enterprise with no monthly platform fee per user and 50% off usage. Learn how to request a quote.

## Lab Blog: DeepMind
- **[Nano Banana 3 brings precise creative control to your images](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)**  
  
- **[CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)**  
  
- **[Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)**  
  New Scientific Literature customizations to turn papers into datasets and verified manuscripts.
- **[From spectrum to structure: Identifying molecules with Mass Spec Skills for Google Antigravity](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)**  
  Mass Spec Skills empowers scientists using Google Antigravity to interpret tandem mass spectra.
- **[Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)**  
  Using agent teams and formal verification to improve quantum algorithms for fusion and chemistry.

## Lab Blog: Anthropic (unofficial mirror)
- **[Investing in the public benefit](https://www.anthropic.com/news/public-benefit-fund)**  
  <article class=""><div class="page-wrapper PostDetail-module-scss-module__UQuRMa__hero"><div class="PostDetail-module-scss-module__UQuRMa__illustrationHeroWrapper"><img alt="Investing in the public benefit" class="PostDetail-module-scss-module__UQuRM
- **[An update on independent evaluators](https://www.anthropic.com/news/an-update-on-independent-evaluators)**  
  <article class=""><div class="page-wrapper PostDetail-module-scss-module__UQuRMa__hero"><div class="PostDetail-module-scss-module__UQuRMa__illustrationHeroWrapper"><img alt="An update on independent evaluators" class="PostDetail-module-scss-module__U
- **[Preparing for the 2026 US midterms](https://www.anthropic.com/news/2026-us-midterms)**  
  <article class=""><div class="page-wrapper PostDetail-module-scss-module__UQuRMa__hero"><div class="PostDetail-module-scss-module__UQuRMa__illustrationHeroWrapper"><img alt="Preparing for the 2026 US midterms" class="PostDetail-module-scss-module__UQ
- **[Anthropic opens Singapore office and signs MOU with the Government of Singapore](https://www.anthropic.com/news/singapore-office-opening)**  
  <article class=""><div class="page-wrapper PostDetail-module-scss-module__UQuRMa__hero"><div class="PostDetail-module-scss-module__UQuRMa__illustrationHeroWrapper"><div class="Illustration-module-scss-module__WyGOtq__root Illustration-module-scss-mod
- **[2026 Usage Policy update](https://www.anthropic.com/news/2026-usage-policy-update)**  
  <article class=""><div class="page-wrapper PostDetail-module-scss-module__UQuRMa__hero"></div><div class="page-wrapper"><article><div class=""><div class="Body-module-scss-module__z40yvW__body"><p class="Body-module-scss-module__z40yvW__reading-colum

## Lab Blog: NVIDIA Blog
- **[Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/)**  
  Perplexity is extending agents from the cloud to users’ local machines with Perplexity Computer, running NVIDIA accelerated computing and NVIDIA Nemotron open models.  Inside NVIDIA, Perplexity’s agent platform helps teams work faster and more accura
- **[American Manufacturing Needs You, NVIDIA’s Suppliers Say](https://blogs.nvidia.com/blog/reindustrializing-america-advanced-semiconductors-supply-chains/)**  
  In many ways, the new industrial revolution underway can seem like something from a distant future. Detailed simulations show how to build and operate a factory before the first construction shovel hits the dirt. Robotics working alongside people on 
- **[NVIDIA Open Models Invite Researchers to Break Ground Across Fields](https://blogs.nvidia.com/blog/neurips-open-models-research/)**  
  Researchers are best equipped to solve the problems that have long stumped their fields. At NeurIPS, one of the world’s top machine learning conferences, NVIDIA is equipping researchers with open models they can own and adapt to tackle those challeng
- **[NVIDIA’s Gilad Shainer: The Network Connects Racks of Servers Into ‘One Computer’](https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/)**  
  When Gilad Shainer, senior vice president of networking at NVIDIA, looks at all the components of a super intelligence (SI) factory — from servers, CPUs, GPUs and LPUs to DPUs, NICs and switches — he sees one thing. “I see a single unit of computing,
- **[Light Switch to Dimmer: NVIDIA’s Vladimir Troy and Warren Barkley on Data Centers That Work With the Grid](https://blogs.nvidia.com/blog/grid-data-centers/)**  
  The grid is built for rush hour. Traditional data centers work like a light switch, said Warren Barkley, vice president of super intelligence (SI) factories at NVIDIA: on or off. The next generation can work more like a dimmer, easing demand when the

## Lab Blog: NVIDIA Technical Blog
- **[Evaluating GPU Node Health in AI Factories with NVIDIA Health Validation](https://developer.nvidia.com/blog/evaluating-gpu-node-health-in-ai-factories-with-nvidia-health-validation/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/ai-factory-health-monitoring-1-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="ai-fa
- **[Reduce Reference Bias and Improve Splice Junction Detection with NVIDIA Parabricks and DeepSAP](https://developer.nvidia.com/blog/reduce-reference-bias-and-improve-splice-junction-detection-with-nvidia-parabricks-and-deepsap/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image2-13.webp" style="display: block; margin-bottom: 5px; clear: both;" title="image2" width="600" />Precision m
- **[Run Global Kilometer-Scale Weather Simulations with 50x More Energy Efficiency](https://developer.nvidia.com/blog/run-global-kilometer-scale-weather-simulations-with-50x-more-energy-efficiency/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/side-by-side-globe-weather-data-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="side
- **[Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell](https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/)**  
  <img alt="Open model graphic." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/09/open-model-unbox-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="
- **[How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)**  
  <img alt="Green cube containing a neural network, surrounded by circular arrows and smaller cubes on a purple background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2024/11/ni

## GitHub Trending (AI, new repos)
- **[TileAreaNurture/Flux-Local-Ai](https://github.com/TileAreaNurture/Flux-Local-Ai)**  
  ★ 22 — Flux Local Ai is a portable Windows x64 package with an optional overlay, remappable hotkeys, and local configuration profiles.
- **[alexeykrol/AI_report](https://github.com/alexeykrol/AI_report)**  
  ★ 21 — Where is AI taking us? A fact-checked report on 2025 → 2026 → 2027 in plain words: money, jobs, science, robots, politics. English + Russian, PDF, charts. Quarterly. Free to use with credit (CC BY 4.0
- **[lucidrains/PENNe-pytorch](https://github.com/lucidrains/PENNe-pytorch)**  
  ★ 16 — Implementation of PENNe, Enabling Quantum-Mechanical Accuracy at Biomolecular Scale
- **[jimmytherat33/DoomSeek](https://github.com/jimmytherat33/DoomSeek)**  
  ★ 11 — DoomSeek - Can an AI escape Hell? Doom in the browser, alpha
- **[OsamaQwa/lames-agentos](https://github.com/OsamaQwa/lames-agentos)**  
  ★ 11 — An open-source AI workforce OS to build, manage, and customize AI agent teams for research, lead generation, task automation, and business growth.
- **[ameencfw/NoryxGUI](https://github.com/ameencfw/NoryxGUI)**  
  ★ 10 — A lightweight, beginner-friendly desktop client for OpenCode.
- **[DDharm007/Orbital-Sentinel](https://github.com/DDharm007/Orbital-Sentinel)**  
  ★ 5 — An intelligent spacecraft telemetry research platform for detecting anomalies in NASA SMAP and MSL benchmark data using machine learning, model evaluation, and real-time-style historical telemetry rep
- **[AFA06/hyqanot-radar](https://github.com/AFA06/hyqanot-radar)**  
  ★ 4 — AI-powered aviation competitive intelligence and commercial decision-support platform. Aviation track winner, AI Ideathon 2026.
- **[nayan2830/AI-Lecture-Notes-Generator](https://github.com/nayan2830/AI-Lecture-Notes-Generator)**  
  ★ 3 — AI-powered lecture video transcription and study material generation using Whisper, OpenRouter, BERTScore, Flask, and a responsive Liquid Glass interface.
- **[mixdive/mixdive](https://github.com/mixdive/mixdive)**  
  ★ 3 — Self-hosted product analytics
