# AI Research Digest — 2026-12-08

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 106 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332)**  
  ⬆ 13 upvotes — We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. To
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063)**  
  ⬆ 38 upvotes — Mixture-of-experts (MoE) inference on consumer hardware is bounded by weight memory: a 35B-class model is 19.5GB at 4-bit, and sparsity shrinks the compute per token, not the bytes that must be held. Naive offloading to SSD does not help on its own, because layer N+1's experts must be chosen before 
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 81 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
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
  ⬆ 88 upvotes — Software is one of the most powerful tools that we humans have at our
disposal; it allows a skilled programmer to interact with the world in complex
and profound ways. At the same time, thanks to improvements in large language
models (LLMs), there has also been a rapid development in AI agents that

- **[nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699)**  
  ⬆ 103 upvotes — Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. In September 2026 Meta's Muse showed an agent for one person, with accounts, devices, memory and a conversation that lasts, closed, in a vendor's cloud, in one country. Such an agent is expected to act on a person
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 26 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a

## HF Daily Papers (Today, by Upvotes)
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 124 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://huggingface.co/papers/2612.11222)**  
  ⬆ 83 upvotes — For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks b
- **[Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots](https://huggingface.co/papers/2612.05701)**  
  ⬆ 67 upvotes — We introduce Levels of Embodied Intelligence (LoEI), a six-level framework that describes how deployed embodied systems acquire and retain capabilities. The levels range from programmed control to improvement of the learning process itself, with task breadth reported alongside learning autonomy. Ope
- **[ManyUp: Multi-View Any Feature Upsampling](https://huggingface.co/papers/2612.10935)**  
  ⬆ 31 upvotes — Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view inconsistency. Existing approaches address these issu
- **[UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes](https://huggingface.co/papers/2612.07585)**  
  ⬆ 27 upvotes — Recent 3D generative models mostly refine whole scenes through diffusion. Autoregressive models offer a complementary paradigm that builds Gaussian scenes step by step from what already exists. Yet the resulting scenes are neither recognizable nor complete, as they carry no semantics and rendering-d
- **[ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer](https://huggingface.co/papers/2612.11007)**  
  ⬆ 26 upvotes — Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and it
- **[VerticalExploit: Will Agents Exploit to Finish the Job?](https://huggingface.co/papers/2612.08340)**  
  ⬆ 23 upvotes — Recent AI safety incidents show that AI agents sometimes pursue their tasks too persistently, regardless of security boundaries or system vulnerabilities. Although agents are increasingly deployed across industries, whether they do so in daily enterprise tasks, where the task is benign but completin
- **[Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation](https://huggingface.co/papers/2612.10531)**  
  ⬆ 19 upvotes — Image-to-video (I2V) generation predicts how a scene evolves from an image and a text prompt. Current I2V models often generate incorrect motion despite realistic frames. On PisaBench, objects generated by Wan2.2-I2V-A14B take a median of 1.60,s to fall half of the real drop, against 0.23,s in the r
- **[ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction](https://huggingface.co/papers/2612.07983)**  
  ⬆ 17 upvotes — Single-image amodal scene reconstruction requires complete object shapes that remain faithful to the observation and compatible with their surroundings. Independently generated shapes can exhibit geometric incompatibilities that pose and scale alignment alone cannot resolve, while monocular estimate
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 13 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](https://arxiv.org/abs/2612.11563v1)**  
  Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization. In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by si
- **[AI Usage Limits and Token Anxiety: The Effects of Resource Visibility on Model Selection, Prompting, and Trust in AI Recommendations](https://arxiv.org/abs/2612.11559v1)**  
  AI use is among the fastest-growing categories of technology expenditure, and providers have increasingly imposed token budgets and usage limits on users. How users experience, work around, and want to be informed about limits remains understudied. Through a survey of frequent AI users (N = 953), we
- **[Keeping Safety Monitors When the Model Changes](https://arxiv.org/abs/2612.11554v1)**  
  Linear detectors on an LLM's activations can scan every reply for safety-relevant behaviours, such as harmful content, prompt injection or a drift away from its assistant persona. They are cheap to run and can give a signal before the model finishes replying, which makes them a practical runtime def
- **[Decentralized Planning-Coordination Refinement via Exploration of Temporary Constraint Violations](https://arxiv.org/abs/2612.11549v1)**  
  From factory scheduling to robot fleets, many AI systems rely on autonomous agents that pursue individual preferences while competing for limited resources. Their success depends not only on how well agents coordinate, but also on the alternatives they generate before coordination begins. Poor alter
- **[AI Safety: How Would We Know? Optimization, Evidence, and Assurance](https://arxiv.org/abs/2612.11547v1)**  
  How do we know if an AI system is actually safe: not just in principle or a benchmark, but under deployment and optimization pressure? This book explores this question from the point of view of assurance: developing and assessing arguments for safety claims under explicit assumptions. This often inv
- **[Learning from Relative Difficulty: Reducing the Sample-Noise Confound in Diffusion Models](https://arxiv.org/abs/2612.11542v1)**  
  Diffusion and flow matching models are trained using an absolute objective, where each sample's prediction is compared with its own regression target and the batch loss is the average of these errors. However, this objective does not capture how difficult one sample is relative to another. In diffus
- **[A Transformer that estimates the throughput of serial production lines from the processing-time distribution of each station](https://arxiv.org/abs/2612.11536v1)**  
  Designing a serial production line can require throughput estimates for thousands of configurations, each needing its own simulation. Decomposition methods, which approximate the line by a chain of two-machine lines, are faster, but each is derived for a given blocking rule and failure model. We tra
- **[LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2612.11533v1)**  
  Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding
- **[Detection Is Not Protection: What Public Audits Certify After LLM Reranking](https://arxiv.org/abs/2612.11532v1)**  
  A reranker for large language model outputs selects one response from a candidate pool, while a public audit accepts or rejects the system using disclosed aggregate statistics. What does passing certify about correctness? On fixed candidate pools, we characterize the lowest correctness among all sel
- **[Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support](https://arxiv.org/abs/2612.11526v1)**  
  Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses t

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography)**  
  OpenAI and Anthropic report weaknesses in some cryptography used online and support faster adoption of NIST’s post-quantum standards, which are unaffected.
- **[Expanding AI access for California’s public servants](https://openai.com/index/expanding-ai-access-california-government)**  
  Eligible California state and local agencies can get ChatGPT Enterprise with no monthly platform fee per user and 50% off usage. Learn how to request a quote.
- **[Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex)**  
  Sierra uses Codex to build and scale an internal AI platform that helps employees find answers, prepare for meetings, ship code, and more.
- **[How we measure alignment](https://openai.com/index/how-we-measure-alignment)**  
  We measure alignment through static evals, monitoring during training and deployment, and adversarial auditing. We explain what each approach can reveal and where it falls short.
- **[Intuit and OpenAI build NightFalcon to secure complex workflows](https://openai.com/business/customer-stories/intuit)**  
  NightFalcon combines Intuit’s business context with OpenAI’s cyber capabilities to automate investigations and guide remediation.

## Lab Blog: DeepMind
- **[CellGemma: Predicting cell responses to help accelerate cancer research](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)**  
  
- **[Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)**  
  New Scientific Literature customizations to turn papers into datasets and verified manuscripts.
- **[From spectrum to structure: Identifying molecules with Mass Spec Skills for Google Antigravity](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)**  
  Mass Spec Skills empowers scientists using Google Antigravity to interpret tandem mass spectra.
- **[Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)**  
  Using agent teams and formal verification to improve quantum algorithms for fusion and chemistry.
- **[Introducing Gemini 4 Neon](https://deepmind.google/blog/introducing-gemini-4-neon/)**  
  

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
- **[American Manufacturing Needs You, NVIDIA’s Suppliers Say](https://blogs.nvidia.com/blog/reindustrializing-america-advanced-semiconductors-supply-chains/)**  
  In many ways, the new industrial revolution underway can seem like something from a distant future. Detailed simulations show how to build and operate a factory before the first construction shovel hits the dirt. Robotics working alongside people on 
- **[NVIDIA Open Models Invite Researchers to Break Ground Across Fields](https://blogs.nvidia.com/blog/neurips-open-models-research/)**  
  Researchers are best equipped to solve the problems that have long stumped their fields. At NeurIPS, one of the world’s top machine learning conferences, NVIDIA is equipping researchers with open models they can own and adapt to tackle those challeng
- **[NVIDIA’s Gilad Shainer: The Network Connects Racks of Servers Into ‘One Computer’](https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/)**  
  When Gilad Shainer, senior vice president of networking at NVIDIA, looks at all the components of a super intelligence (SI) factory — from servers, CPUs, GPUs and LPUs to DPUs, NICs and switches — he sees one thing. “I see a single unit of computing,
- **[Light Switch to Dimmer: NVIDIA’s Vladimir Troy and Warren Barkley on Data Centers That Work With the Grid](https://blogs.nvidia.com/blog/grid-data-centers/)**  
  The grid is built for rush hour. Traditional data centers work like a light switch, said Warren Barkley, vice president of super intelligence (SI) factories at NVIDIA: on or off. The next generation can work more like a dimmer, easing demand when the
- **[NVIDIA’s Sam Stanwyck: Super Intelligence, Simulation and Error-Correction Breakthroughs Accelerate the Quantum Timeline](https://blogs.nvidia.com/blog/gtc-washington-dc-2026-sam-stanwyck-quantum/)**  
  Accelerated computing is helping close the gap between today’s quantum processors and machines that can solve some of science’s hardest problems. At NVIDIA GTC Washington, D.C. on Wednesday, Sam Stanwyck, director of quantum product at NVIDIA, outlin

## Lab Blog: NVIDIA Technical Blog
- **[How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)**  
  <img alt="Green cube containing a neural network, surrounded by circular arrows and smaller cubes on a purple background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2024/11/ni
- **[Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization](https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/hpc-for-dev-efficiency-tech-blog-sc26-social-1920x1080-5948212-768x432.jpeg" style="display: block; margin-bottom
- **[Combine Tile Code and SIMT Library Calls in One Kernel with NVIDIA CUDA Tile](https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/)**  
  <img alt="Animation comparing red scan points of the Stanford bunny with a reconstructed surface colored by estimated uncertainty." class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2
- **[How to Validate an AI Factory Software Stack Ahead of Hardware Delivery](https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nvidia-mokka-dsx-air-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="nvidia-mokka-ds
- **[Enable Reasoning-Based Robotic Navigation with NVIDIA Alpamayo](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Alpamayo_short_600x338.gif" style="display: block; margin-bottom: 5px; clear: both;" title="Alpamayo_short_600x33

## GitHub Trending (AI, new repos)
- **[TileAreaNurture/Flux-Local-Ai](https://github.com/TileAreaNurture/Flux-Local-Ai)**  
  ★ 112 — Flux Local Ai is a portable Windows x64 package with an optional overlay, remappable hotkeys, and local configuration profiles.
- **[TopDeliverer/Flux-Local-Ai-Windows](https://github.com/TopDeliverer/Flux-Local-Ai-Windows)**  
  ★ 112 — Flux Local Ai is a standalone Windows x64 distribution with configurable hotkeys, an optional on-screen panel, and local profiles.
- **[Toothulcompact/Flux-Local-Ai-Portable](https://github.com/Toothulcompact/Flux-Local-Ai-Portable)**  
  ★ 112 — Flux Local Ai provides a portable Windows x64 distribution with an optional overlay, configurable keys, and local settings management.
- **[alexeykrol/AI_report](https://github.com/alexeykrol/AI_report)**  
  ★ 21 — Where is AI taking us? A fact-checked report on 2025 → 2026 → 2027 in plain words: money, jobs, science, robots, politics. English + Russian, PDF, charts. Quarterly. Free to use with credit (CC BY 4.0
- **[lucidrains/PENNe-pytorch](https://github.com/lucidrains/PENNe-pytorch)**  
  ★ 16 — Implementation of PENNe, Enabling Quantum-Mechanical Accuracy at Biomolecular Scale
- **[ameencfw/NoryxGUI](https://github.com/ameencfw/NoryxGUI)**  
  ★ 8 — A lightweight, beginner-friendly desktop client for OpenCode.
- **[nayan2830/AI-Lecture-Notes-Generator](https://github.com/nayan2830/AI-Lecture-Notes-Generator)**  
  ★ 3 — AI-powered lecture video transcription and study material generation using Whisper, OpenRouter, BERTScore, Flask, and a responsive Liquid Glass interface.
- **[Arpit-0805/AI-Maze-Wars](https://github.com/Arpit-0805/AI-Maze-Wars)**  
  ★ 3 — Real-time 2D Human-vs-AI pathfinding arena built in Python & Pygame featuring progressive AI difficulty (BFS, A* with Manhattan heuristic, and a Hybrid Goal + Reflex agent), live search-tree visualiza
- **[mixdive/mixdive](https://github.com/mixdive/mixdive)**  
  ★ 3 — Self-hosted product analytics
- **[AFA06/hyqanot-radar](https://github.com/AFA06/hyqanot-radar)**  
  ★ 3 — AI-powered aviation competitive intelligence and commercial decision-support platform. Aviation track winner, AI Ideathon 2026.
