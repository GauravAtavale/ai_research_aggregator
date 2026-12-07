# AI Research Digest — 2026-12-06

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 186 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 82 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063)**  
  ⬆ 37 upvotes — Mixture-of-experts (MoE) inference on consumer hardware is bounded by weight memory: a 35B-class model is 19.5GB at 4-bit, and sparsity shrinks the compute per token, not the bytes that must be held. Naive offloading to SSD does not help on its own, because layer N+1's experts must be chosen before 
- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332)**  
  ⬆ 12 upvotes — We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. To
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 80 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing](https://huggingface.co/papers/2612.04209)**  
  ⬆ 17 upvotes — PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: layout mistakes on photographed and deformed pages, and long-tail content the recognizer rarely sees. Its new layout model, PP-DocLayoutV4, predicts quadrilateral
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 27 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a
- **[OpenDevin: An Open Platform for AI Software Developers as Generalist
  Agents](https://huggingface.co/papers/2407.16741)**  
  ⬆ 88 upvotes — Software is one of the most powerful tools that we humans have at our
disposal; it allows a skilled programmer to interact with the world in complex
and profound ways. At the same time, thanks to improvements in large language
models (LLMs), there has also been a rapid development in AI agents that

- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018)**  
  ⬆ 46 upvotes — Modern video generators produce photorealistic imagery, but often struggle to maintain physical plausibility or follow precise directorial instructions for scene layout, trajectories, interactions, and camera staging. Agentic 3D previsualization bridges this gap by using code agents to construct exe

## HF Daily Papers (Today, by Upvotes)
- **[No papers indexed yet for 2026-12-06 (HF submissions can lag up to 14 days behind arXiv)]()**  
  

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing](https://arxiv.org/abs/2612.07530v1)**  
  Cities continuously evolve across space and time, yet existing urban vision-language models mainly focus on static perception, single-time socioeconomic prediction, or isolated change understanding. This leaves dynamic urban sensing, which requires jointly reasoning over locations, temporal evolutio
- **[Can Humanized Multi-Agent Systems Simulate Online Political Discussion? Evidence from a Collective Turing Test](https://arxiv.org/abs/2612.07527v1)**  
  Recent work asks whether people can tell humans from LLM-based agents on the basis of text alone, as in a Turing test. In one-on-one exchanges these agents increasingly pass undetected, but in the Collective Turing Test, which extends the paradigm to multi-party discussions, participants have genera
- **[Vision2Radio: Generalizable Radio Propagation Prediction from Multi-View Images](https://arxiv.org/abs/2612.07512v1)**  
  Predicting radio propagation in a new indoor environment typically requires extensive RF measurements or a detailed scene model with electromagnetic material properties. Multi-view photographs are more accessible, but provide only an approximate description of the geometry and do not fully specify h
- **[InterLat: Editable and Composable Reasoning Workspaces with Dependency-Driven Local Re-execution](https://arxiv.org/abs/2612.07510v1)**  
  Editing a completed reasoning state is hard because a compressed trace has no addressable field: a change forces regeneration or stale values. InterLat represents reasoning as an editable node-level workspace $W=(G,Z)$. A dependency graph binds variable identity and computation order, each node stor
- **[CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents](https://arxiv.org/abs/2612.07503v1)**  
  Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), whi
- **[Three Types of Cost-Aware LLM Routing](https://arxiv.org/abs/2612.07500v1)**  
  Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilitie
- **[JoyTwin: Acting While Thinking in Real-Time 3D Games](https://arxiv.org/abs/2612.07498v1)**  
  Vision-language models (VLMs) have demonstrated strong reasoning capabilities in turn-based interactive settings, but struggle to act in real time. In dynamic 3D games, the game state continues to evolve while the agent deliberates, often rendering its decisions outdated. We introduce JOYTWIN, an as
- **[Just-in-Time Physics Adaptation: Regime-Adaptive PINNs](https://arxiv.org/abs/2612.07495v1)**  
  Physics-informed learning enforces governing equations as inductive biases in neural models, enabling data-efficient solution of differential equations. Many applications involve parameterized families of partial differential equations (PDEs) that share a common form yet span heterogeneous parameter
- **[Cumulant Neural Networks](https://arxiv.org/abs/2612.07490v1)**  
  Relational inductive biases encode known structure among data variables into neural networks, improving parameter efficiency and generalization. If these relations are unknown, statistical moments can provide a proxy for them. For example, CoVariance Neural Networks (VNNs) use the sample covariance 
- **[Rate, class, and the missing conserved quantity in language models](https://arxiv.org/abs/2612.07486v1)**  
  A local rule sets a rate; a structural property sets the growth class; improving the rate never changes the class. We state this at three levels and argue that it is the shape of the wall confronting scaled language models. Over depth, the normalization scheme of a residual network decides whether a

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
- **[biforax/proxicord](https://github.com/biforax/proxicord)**  
  ★ 16 — The CPU-First Vector Search Engine - Fast, accurate semantic retrieval in a compact memory footprint on standard hardware. Zero GPU required. Built for production.
- **[lucianodiisouza/harnaissance](https://github.com/lucianodiisouza/harnaissance)**  
  ★ 16 — harnaissance is a self-hosted, open source orchestrator for coding agents
- **[lucidrains/PENNe-pytorch](https://github.com/lucidrains/PENNe-pytorch)**  
  ★ 15 — Implementation of PENNe, Enabling Quantum-Mechanical Accuracy at Biomolecular Scale
- **[EgeSoysal/awesome-ml-roadmap](https://github.com/EgeSoysal/awesome-ml-roadmap)**  
  ★ 7 — A curated, step-by-step roadmap to learn Artificial Intelligence, Machine Learning, Deep Learning, and LLMs from scratch.
- **[aziz-boujaada/JobPilot-AI](https://github.com/aziz-boujaada/JobPilot-AI)**  
  ★ 6 — AI-powered job application automation with personalized LaTeX resumes, human approval, Gmail integration and Google Sheets tracking.
- **[marcovisibelli/arabica](https://github.com/marcovisibelli/arabica)**  
  ★ 4 — ☕ Free AI live captions & real-time translation for Mac — live English subtitles for Zoom, Teams, Google Meet & YouTube. Arabic, Italian, Spanish, Portuguese, Chinese, Japanese. 100% on-device (Whispe
