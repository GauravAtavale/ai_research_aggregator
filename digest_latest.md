# AI Research Digest — 2026-12-11

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 119 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 197 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 24 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332)**  
  ⬆ 14 upvotes — We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. To
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 82 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063)**  
  ⬆ 39 upvotes — Mixture-of-experts (MoE) inference on consumer hardware is bounded by weight memory: a 35B-class model is 19.5GB at 4-bit, and sparsity shrinks the compute per token, not the bytes that must be held. Naive offloading to SSD does not help on its own, because layer N+1's experts must be chosen before 
- **[WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700)**  
  ⬆ 70 upvotes — Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and 
- **[AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://huggingface.co/papers/2612.13684)**  
  ⬆ 18 upvotes — We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and t
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 82 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be


## HF Daily Papers (Today, by Upvotes)
- **[Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://huggingface.co/papers/2612.17246)**  
  ⬆ 79 upvotes — Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned info
- **[Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://huggingface.co/papers/2612.14777)**  
  ⬆ 79 upvotes — Generative rendering transforms coarse 3D renderings into photorealistic videos, combining the precise spatial and motion control of 3D graphics with the realism of video generation model. However, geometric conditioning controls where objects appear but does not explicitly establish correspondence 
- **[3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://huggingface.co/papers/2612.17181)**  
  ⬆ 75 upvotes — Modern 3D generative models produce realistic meshes, radiance fields, and Gaussian splats, but these outputs lack explicit structure for editing, simulation, and manufacturing. 3D coding instead represents spatial and dynamic content as executable programs that host software turns into geometry, ap
- **[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://huggingface.co/papers/2612.17172)**  
  ⬆ 43 upvotes — Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation.
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631)**  
  ⬆ 34 upvotes — Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic si
- **[JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models](https://huggingface.co/papers/2612.16321)**  
  ⬆ 30 upvotes — Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, mer
- **[Can Coding Agents Build Search Engines?](https://huggingface.co/papers/2612.16984)**  
  ⬆ 28 upvotes — Can coding agents autonomously build effective and efficient search engines in real-world scenarios? To systematically investigate this question, we introduce Search-Engine Bench, the first benchmark for evaluating coding agents' capabilities in search engine development and optimization. Search-Eng
- **[Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement](https://huggingface.co/papers/2612.15230)**  
  ⬆ 27 upvotes — A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvement (Harness RSI). However, applying existing methods to open-web search presents challenges in verification, attribution, and editing: silent retrieva
- **[MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://huggingface.co/papers/2612.16918)**  
  ⬆ 27 upvotes — Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose MiDiVLA, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamic
- **[Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://huggingface.co/papers/2612.17335)**  
  ⬆ 26 upvotes — Streaming feed-forward 3D Gaussian Splatting (3DGS) processes a stream of input images, enabling scalable reconstruction of long sequences and scene updates as new observations arrive. However, existing methods predict pixel-aligned Gaussians and therefore generate redundant Gaussians in overlapping

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1)**  
  Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and re
- **[SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344v1)**  
  Video diffusion models can synthesize visually realistic scenes but often struggle to generate physically plausible motion and interactions. Recent approaches address this limitation by transferring knowledge from separately pretrained video understanding models. We investigate whether useful physic
- **[Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](https://arxiv.org/abs/2612.17340v1)**  
  All ground-state properties of a molecular system are encoded in its electron density. However, accurately predicting these properties requires computationally expensive ab initio methods to calculate the density, restricting simulations to small systems and short timescales. Machine learning offers
- **[Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336v1)**  
  Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and v
- **[Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333v1)**  
  AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-F
- **[Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326v1)**  
  Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, an
- **[PhysHow: Grounding Procedural Knowledge into Physical Experience](https://arxiv.org/abs/2612.17324v1)**  
  Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills wh
- **[Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse](https://arxiv.org/abs/2612.17322v1)**  
  We study the problem of multi-objective layout optimization for automated warehouses, where hundreds to thousands of robots are coordinated to transport packages from one location to another. Previous works have attempted to optimize the system throughput of warehouses by optimizing their layout (e.
- **[A reliable AI-powered Kaplan-Meier estimator](https://arxiv.org/abs/2612.17321v1)**  
  A major failure mode for clinical trials is enrolling too few patients to draw meaningful conclusions, particularly when the outcome of interest is an event time---the duration of time until some adverse event, such as a cardiac event or cancer progression---which we may not observe for every patien
- **[On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models](https://arxiv.org/abs/2612.17319v1)**  
  On-policy self-distillation (OPSD) is a post-training technique in which a model teaches itself by distilling from a copy which is granted privileged context, such as the ground-truth answer to the task. It has been reported to match or outperform reinforcement learning with verifiable rewards, such

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Investing in San Francisco](https://openai.com/index/investing-in-san-francisco-housing)**  
  OpenAI is committing up to $100 million in loans to the Housing Accelerator Fund. The goal is to help stalled housing projects in San Francisco break ground.
- **[Honoring human rights defenders](https://openai.com/index/honoring-human-rights-defenders)**  
  On Human Rights Day, OpenAI shares resources for human rights defenders who use AI. Learn how to secure your account, manage data, and report concerns.
- **[Additional privacy information for Australian users](https://openai.com/policies/au-privacy-information)**  
  Learn what personal information OpenAI’s computer programs may use to manage accounts and personalise services for Australian users.
- **[Reconstructing molecular structures with AI](https://openai.com/index/reconstructing-molecular-structures-with-ai)**  
  OpenAI and Ligo Biosciences built CryoAnalysisBench to test AI on 100 cryo-EM tasks. GPT-6.2 Astra matched expert results on some simpler molecular structures.
- **[OpenAI and Moonshot partner to introduce earlier interventions to help prevent violence-related harm](https://openai.com/index/violence-interventions-in-chatgpt)**  
  Learn how OpenAI and Moonshot are strengthening ChatGPT safeguards with in-chat warnings and temporary account pauses to help prevent violence-related harm.

## Lab Blog: DeepMind
- **[Accurate, robust transcription for real-world audio](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)**  
  
- **[AlphaFold Kinome: Mapping the internal wiring of the cell](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)**  
  AlphaFold Kinome uses 3D protein structure to map how cells send signals across six species.
- **[Nano Banana 3 brings precise creative control to your images](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)**  
  
- **[CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)**  
  
- **[Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)**  
  New Scientific Literature customizations to turn papers into datasets and verified manuscripts.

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
- **[Into the Omniverse: How Developers Turn Ideas Into Simulations With Frontier AI Agents](https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/)**  
  Turning a simulation idea into a working application means assembling assets, connecting physics and rendering, and checking that the scene behaves as intended. Developers are combining frontier AI models with NVIDIA Omniverse libraries to help carry
- **[Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/)**  
  Perplexity is extending agents from the cloud to users’ local machines with Perplexity Computer, running NVIDIA accelerated computing and NVIDIA Nemotron open models.  Inside NVIDIA, Perplexity’s agent platform helps teams work faster and more accura
- **[American Manufacturing Needs You, NVIDIA’s Suppliers Say](https://blogs.nvidia.com/blog/reindustrializing-america-advanced-semiconductors-supply-chains/)**  
  In many ways, the new industrial revolution underway can seem like something from a distant future. Detailed simulations show how to build and operate a factory before the first construction shovel hits the dirt. Robotics working alongside people on 
- **[NVIDIA Open Models Invite Researchers to Break Ground Across Fields](https://blogs.nvidia.com/blog/neurips-open-models-research/)**  
  Researchers are best equipped to solve the problems that have long stumped their fields. At NeurIPS, one of the world’s top machine learning conferences, NVIDIA is equipping researchers with open models they can own and adapt to tackle those challeng
- **[NVIDIA’s Gilad Shainer: The Network Connects Racks of Servers Into ‘One Computer’](https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/)**  
  When Gilad Shainer, senior vice president of networking at NVIDIA, looks at all the components of a super intelligence (SI) factory — from servers, CPUs, GPUs and LPUs to DPUs, NICs and switches — he sees one thing. “I see a single unit of computing,

## Lab Blog: NVIDIA Technical Blog
- **[Develop NVIDIA OptiX Applications Faster with MockOptix](https://developer.nvidia.com/blog/develop-nvidia-optix-applications-faster-with-mockoptix/)**  
  <img alt="Three ornate, bronze-colored airships fly above a hazy landscape in the Nocturne Airship scene." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/As-Nocturne-3840-2
- **[How to Evaluate Autonomous Vehicle Behavior and Safety Performance with NVIDIA Halos SAFE](https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/halos-safe.gif" style="display: block; margin-bottom: 5px; clear: both;" title="halos-safe" width="600" />Safety 
- **[Solve NCCL Communication Issues Faster with Runtime Diagnostics](https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nccl-runtime-diagnostics-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="nccl-runtim
- **[Evaluating GPU Node Health in AI Factories with NVIDIA Health Validation](https://developer.nvidia.com/blog/evaluating-gpu-node-health-in-ai-factories-with-nvidia-health-validation/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/ai-factory-health-monitoring-1-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="ai-fa
- **[Reduce Reference Bias and Improve Splice Junction Detection with NVIDIA Parabricks and DeepSAP](https://developer.nvidia.com/blog/reduce-reference-bias-and-improve-splice-junction-detection-with-nvidia-parabricks-and-deepsap/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image2-13.webp" style="display: block; margin-bottom: 5px; clear: both;" title="image2" width="600" />Precision m

## GitHub Trending (AI, new repos)
- **[QuarkLocksmithDetect/AI-Engineering-Lab](https://github.com/QuarkLocksmithDetect/AI-Engineering-Lab)**  
  ★ 121 — AI Engineering Lab collects tutorials and example projects for learning about LLMs, RAG, and real-world AI agents.
- **[PatrolNinjaVelocity/AI-SDK-App-Toolkit](https://github.com/PatrolNinjaVelocity/AI-SDK-App-Toolkit)**  
  ★ 116 — AI SDK helps TypeScript developers build provider-agnostic AI applications, generative interfaces, and agents.
- **[NavyAccountant/AI-SDK-TypeScript-Toolkit](https://github.com/NavyAccountant/AI-SDK-TypeScript-Toolkit)**  
  ★ 116 — AI SDK is a provider-agnostic TypeScript toolkit for building AI-powered applications and agents.
- **[raingracklegive/AI-Engineering-Workshop](https://github.com/raingracklegive/AI-Engineering-Workshop)**  
  ★ 116 — AI Engineering Workshop brings together hands-on tutorials and projects covering LLMs, RAG, MCP, and AI agents.
- **[TileAreaNurture/Flux-Local-Ai](https://github.com/TileAreaNurture/Flux-Local-Ai)**  
  ★ 81 — Flux Local Ai is a portable Windows x64 package with an optional overlay, remappable hotkeys, and local configuration profiles.
- **[Hazrat-Ali9/Applied-AI-Engineering](https://github.com/Hazrat-Ali9/Applied-AI-Engineering)**  
  ★ 54 — 🍏 Applied 🍎 AI 🍑 Engineering 🫐 is 🥦 a 🍆 comprehensive 🌶 engineering 🍐 discipline 🥥 focused 🍟 on 🥒 integrating 🌮 artificial 🥩 intelligence 🍯 into 🍾 practical 🍭 software 🥨 systems 🫑 products 🥔 services 
- **[jimmytherat33/DoomSeek](https://github.com/jimmytherat33/DoomSeek)**  
  ★ 14 — DoomSeek - Can an AI escape Hell? Doom in the browser, alpha
- **[OsamaQwa/lames-agentos](https://github.com/OsamaQwa/lames-agentos)**  
  ★ 11 — An open-source AI workforce OS to build, manage, and customize AI agent teams for research, lead generation, task automation, and business growth.
- **[ameencfw/NoryxGUI](https://github.com/ameencfw/NoryxGUI)**  
  ★ 10 — A lightweight, beginner-friendly desktop client for OpenCode.
- **[DeveloperPuneet/NinjaDuel](https://github.com/DeveloperPuneet/NinjaDuel)**  
  ★ 7 — A Ninja-themed duel game featuring an AI opponent trained using Q-learning (Reinforcement Learning).
