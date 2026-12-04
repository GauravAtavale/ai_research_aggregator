# AI Research Digest — 2026-12-04

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 171 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 81 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 173 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://huggingface.co/papers/2612.02557)**  
  ⬆ 46 upvotes — We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. Both models issue end-effector commands directly from task instructions, visual observa- tions, and robot state. We train Neso-27B through simulated interaction on LIBERO-Spa
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 26 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a
- **[PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing](https://huggingface.co/papers/2612.04209)**  
  ⬆ 14 upvotes — PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: layout mistakes on photographed and deformed pages, and long-tail content the recognizer rarely sees. Its new layout model, PP-DocLayoutV4, predicts quadrilateral
- **[Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099)**  
  ⬆ 16 upvotes — In this work, we enhance LingBot-Map with a reconsolidation mechanism, yielding LingBot-Map 2.0. Underlying this design is the observation that popular streaming reconstruction systems process each frame in a single pass, which often causes errors to accumulate over time. Instead, we adopt a hierarc
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428)**  
  ⬆ 130 upvotes — Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, ref
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 79 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018)**  
  ⬆ 42 upvotes — Modern video generators produce photorealistic imagery, but often struggle to maintain physical plausibility or follow precise directorial instructions for scene layout, trajectories, interactions, and camera staging. Agentic 3D previsualization bridges this gap by using code agents to construct exe

## HF Daily Papers (Today, by Upvotes)
- **[Time to Ground: Can GUI Grounding Match Human Efficiency?](https://huggingface.co/papers/2611.41659)**  
  ⬆ 134 upvotes — GUI tasks require repeated visual grounding, whose efficiency is key to completion time. Efficiency relative to humans matters for agents' practical value and adoption. High-performing agents often pursue accuracy through extended reasoning, zooming, and cropping at substantial latency costs, yet th
- **[Recurloop Transformer: Superposition Across Depth and Tokens](https://huggingface.co/papers/2612.03907)**  
  ⬆ 97 upvotes — Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple computation steps alon
- **[PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act](https://huggingface.co/papers/2612.00725)**  
  ⬆ 94 upvotes — As multimodal large language models (MLLMs) move from static perception into embodied agents, they must do more than interpret a curated frame: they must actively explore an environment, synthesize scattered clues, and act reliably as their own interventions reshape the world. Yet existing benchmark
- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://huggingface.co/papers/2612.05086)**  
  ⬆ 73 upvotes — Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. 
- **[Agentic Geometric Perception](https://huggingface.co/papers/2612.06322)**  
  ⬆ 50 upvotes — AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observ
- **[USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://huggingface.co/papers/2612.03411)**  
  ⬆ 36 upvotes — Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically different parts. Existing generators cannot give every part of an object its own physical model. Even with the right physical models, an asset often fails to s
- **[From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://huggingface.co/papers/2612.05163)**  
  ⬆ 35 upvotes — Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution feedback. We introduce 
- **[AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://huggingface.co/papers/2612.05524)**  
  ⬆ 34 upvotes — Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior joint distillation methods such as AnyFlow still suffer from diversity loss. We attribute this to insufficient guidance wi
- **[Grounded Policy Learning for Computer Use Agents](https://huggingface.co/papers/2612.04357)**  
  ⬆ 30 upvotes — Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute
- **[WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://huggingface.co/papers/2612.05396)**  
  ⬆ 29 upvotes — Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120 environments, with durations 

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Agentic Geometric Perception](https://arxiv.org/abs/2612.06322v1)**  
  AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observ
- **[Linear? Representation? Hypothesis?](https://arxiv.org/abs/2612.06321v1)**  
  Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Building on prior work, we develop a framework that organizes these claims into seven categories and def
- **[Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319v1)**  
  Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workf
- **[LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://arxiv.org/abs/2612.06318v1)**  
  Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level
- **[Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)**  
  Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fin
- **[Sphere Encoders for One-Step Text-to-Image Generation](https://arxiv.org/abs/2612.06311v1)**  
  One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere ap
- **[Introspective Features for Failure Prediction in Vision-Language-Action Models](https://arxiv.org/abs/2612.06308v1)**  
  Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, 
- **[Low-entanglement tensor-network reservoir computing with memory provided by width](https://arxiv.org/abs/2612.06309v1)**  
  We treat the simulation of a quantum reservoir by matrix product density operators at small bond dimension $χ$ as a reservoir in its own right, not as an approximation of the original quantum reservoir, and call it the tensor-network reservoir computer (TNRC). The quantum reservoir is an Ising chain
- **[Multi-circuit learning of a differentiable noise model and its identifiability from Fisher information](https://arxiv.org/abs/2612.06305v1)**  
  We present a method for learning a generic, device-wide Markovian noise model end-to-end from the counts of many structurally different circuits at once, since the output of a single circuit leaves such a model underdetermined. Every channel, attached to a qubit or a coupler, is a completely positiv
- **[MINDI: The Missing Instance Dimension in Visual Foundation Models](https://arxiv.org/abs/2612.06304v1)**  
  Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level p

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[How we measure alignment](https://openai.com/index/how-we-measure-alignment)**  
  We measure alignment through static evals, monitoring during training and deployment, and adversarial auditing. We explain what each approach can reveal and where it falls short.
- **[Intuit and OpenAI build NightFalcon to secure complex workflows](https://openai.com/business/customer-stories/intuit)**  
  NightFalcon combines Intuit’s business context with OpenAI’s cyber capabilities to automate investigations and guide remediation.
- **[Pillsbury is rethinking access to its collective legal knowledge](https://openai.com/business/customer-stories/pillsbury)**  
  Chief AI Officer Oz Benamram explains how AI could help lawyers draw on the firm’s prior work while keeping legal judgment in their hands.
- **[The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence)**  
  OpenAI Economic Research examines how business use of frontier reasoning models is growing and how usage varies across roles and capabilities.
- **[How Leave a Nest’s CIO caught an outdated slide with his dot](https://openai.com/business/customer-stories/leave-a-nest)**  
  The day before a seminar, George Yoshida’s dot spotted an outdated slide. The CIO of Leave a Nest shares how his dot also helps him handle IT requests in Slack.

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
- **[NVIDIA’s Gilad Shainer: The Network Connects Racks of Servers Into ‘One Computer’](https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/)**  
  When Gilad Shainer, senior vice president of networking at NVIDIA, looks at all the components of a super intelligence (SI) factory — from servers, CPUs, GPUs and LPUs to DPUs, NICs and switches — he sees one thing. “I see a single unit of computing,
- **[Light Switch to Dimmer: NVIDIA’s Vladimir Troy and Warren Barkley on Data Centers That Work With the Grid](https://blogs.nvidia.com/blog/grid-data-centers/)**  
  The grid is built for rush hour. Traditional data centers work like a light switch, said Warren Barkley, vice president of super intelligence (SI) factories at NVIDIA: on or off. The next generation can work more like a dimmer, easing demand when the
- **[NVIDIA’s Sam Stanwyck: Super Intelligence, Simulation and Error-Correction Breakthroughs Accelerate the Quantum Timeline](https://blogs.nvidia.com/blog/gtc-washington-dc-2026-sam-stanwyck-quantum/)**  
  Accelerated computing is helping close the gap between today’s quantum processors and machines that can solve some of science’s hardest problems. At NVIDIA GTC Washington, D.C. on Wednesday, Sam Stanwyck, director of quantum product at NVIDIA, outlin
- **[NVIDIA’s Rory Kelleher: In Healthcare, AI Agents Head to the Bedside and the Bench](https://blogs.nvidia.com/blog/gtc-washington-dc-2026-rory-kelleher-healthcare/)**  
  At a time when the world is expected to face a shortage of 11 million healthcare workers by 2030, super intelligence can help deliver more care and more breakthroughs for every patient, NVIDIA’s Rory Kelleher said in a healthcare spotlight session We
- **[‘What Matters Is Doing It’: US Department of Energy’s Darío Gil and NVIDIA’s Ian Buck on Genesis Mission’s First Year](https://blogs.nvidia.com/blog/doe-genesis-mission-gtc-dc-26/)**  
  In just one year, the U.S. Department of Energy (DOE)’s Genesis Mission has gone from executive order to hundreds of projects ranging from fusion energy to critical materials. Darío Gil, under secretary for science at the U.S. DOE, and Ian Buck, vice

## Lab Blog: NVIDIA Technical Blog
- **[Combine Tile Code and SIMT Library Calls in One Kernel with NVIDIA CUDA Tile](https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/)**  
  <img alt="Animation comparing red scan points of the Stanford bunny with a reconstructed surface colored by estimated uncertainty." class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2
- **[How to Validate an AI Factory Software Stack Ahead of Hardware Delivery](https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nvidia-mokka-dsx-air-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="nvidia-mokka-ds
- **[Enable Reasoning-Based Robotic Navigation with NVIDIA Alpamayo](https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Alpamayo_short_600x338.gif" style="display: block; margin-bottom: 5px; clear: both;" title="Alpamayo_short_600x33
- **[Boost Protein Expression and Predict Variant Effects with CodonFM 5B](https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/)**  
  <img alt="RNA sequences with different leucine codons pass through model layers to protein structure illustrations." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/codonfm-
- **[Post-Training NVIDIA Nemotron to Increase Accuracy in Your Scientific Domain](https://developer.nvidia.com/blog/post-training-nvidia-nemotron-to-increase-accuracy-in-your-scientific-domain/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image4-5-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="image4" width="768" />Agent

## GitHub Trending (AI, new repos)
- **[alexeykrol/AI_report](https://github.com/alexeykrol/AI_report)**  
  ★ 16 — Where is AI taking us? A fact-checked report on 2025 → 2026 → 2027 in plain words: money, jobs, science, robots, politics. English + Russian, PDF, charts. Quarterly. Free to use with credit (CC BY 4.0
- **[biforax/proxicord](https://github.com/biforax/proxicord)**  
  ★ 15 — The CPU-First Vector Search Engine - Fast, accurate semantic retrieval in a compact memory footprint on standard hardware. Zero GPU required. Built for production.
- **[lucianodiisouza/harnaissance](https://github.com/lucianodiisouza/harnaissance)**  
  ★ 15 — harnaissance is a self-hosted, open source orchestrator for coding agents
- **[iammrduncan/awesome-local-ai](https://github.com/iammrduncan/awesome-local-ai)**  
  ★ 8 — awesome repo with list of local ai resources
- **[EgeSoysal/awesome-ml-roadmap](https://github.com/EgeSoysal/awesome-ml-roadmap)**  
  ★ 7 — A curated, step-by-step roadmap to learn Artificial Intelligence, Machine Learning, Deep Learning, and LLMs from scratch.
- **[Albatany/ship-skill](https://github.com/Albatany/ship-skill)**  
  ★ 6 — Ship your agent skill to GitHub in one command: checked against the spec, flagged for the agents that will ignore parts of it, with the README, install steps and zip done for you.
- **[lucidrains/PENNe-pytorch](https://github.com/lucidrains/PENNe-pytorch)**  
  ★ 5 — Implementation of PENNe, Enabling Quantum-Mechanical Accuracy at Biomolecular Scale
- **[aziz-boujaada/JobPilot-AI](https://github.com/aziz-boujaada/JobPilot-AI)**  
  ★ 5 — AI-powered job application automation with personalized LaTeX resumes, human approval, Gmail integration and Google Sheets tracking.
- **[marcovisibelli/arabica](https://github.com/marcovisibelli/arabica)**  
  ★ 4 — ☕ Free AI live captions & real-time translation for Mac — live English subtitles for Zoom, Teams, Google Meet & YouTube. Arabic, Italian, Spanish, Portuguese, Chinese, Japanese. 100% on-device (Whispe
- **[Arpit-0805/AI-Maze-Wars](https://github.com/Arpit-0805/AI-Maze-Wars)**  
  ★ 3 — Real-time 2D Human-vs-AI pathfinding arena built in Python & Pygame featuring progressive AI difficulty (BFS, A* with Manhattan heuristic, and a Hybrid Goal + Reflex agent), live search-tree visualiza
