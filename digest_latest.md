# AI Research Digest — 2026-12-05

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 183 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 176 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 82 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063)**  
  ⬆ 36 upvotes — Mixture-of-experts (MoE) inference on consumer hardware is bounded by weight memory: a 35B-class model is 19.5GB at 4-bit, and sparsity shrinks the compute per token, not the bytes that must be held. Naive offloading to SSD does not help on its own, because layer N+1's experts must be chosen before 
- **[PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing](https://huggingface.co/papers/2612.04209)**  
  ⬆ 16 upvotes — PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: layout mistakes on photographed and deformed pages, and long-tail content the recognizer rarely sees. Its new layout model, PP-DocLayoutV4, predicts quadrilateral
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 79 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://huggingface.co/papers/2612.02557)**  
  ⬆ 48 upvotes — We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. Both models issue end-effector commands directly from task instructions, visual observa- tions, and robot state. We train Neso-27B through simulated interaction on LIBERO-Spa
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 27 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a
- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018)**  
  ⬆ 43 upvotes — Modern video generators produce photorealistic imagery, but often struggle to maintain physical plausibility or follow precise directorial instructions for scene layout, trajectories, interactions, and camera staging. Agentic 3D previsualization bridges this gap by using code agents to construct exe
- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332)**  
  ⬆ 12 upvotes — We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. To

## HF Daily Papers (Today, by Upvotes)
- **[No papers indexed yet for 2026-12-05 (HF submissions can lag up to 14 days behind arXiv)]()**  
  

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
- **[rinbayconra1977/mit-institute-free-ai-api](https://github.com/rinbayconra1977/mit-institute-free-ai-api)**  
  ★ 1146 — Massachusetts Institute of Technology - Institute of AI. Free AI API: all top models (Claude, GPT, GLM) via one OpenAI-compatible endpoint. Free forever.
- **[alexeykrol/AI_report](https://github.com/alexeykrol/AI_report)**  
  ★ 19 — Where is AI taking us? A fact-checked report on 2025 → 2026 → 2027 in plain words: money, jobs, science, robots, politics. English + Russian, PDF, charts. Quarterly. Free to use with credit (CC BY 4.0
- **[TileAreaNurture/Flux-Local-Ai](https://github.com/TileAreaNurture/Flux-Local-Ai)**  
  ★ 18 — Flux Local Ai is a portable Windows x64 package with an optional overlay, remappable hotkeys, and local configuration profiles.
- **[TopDeliverer/Flux-Local-Ai-Windows](https://github.com/TopDeliverer/Flux-Local-Ai-Windows)**  
  ★ 18 — Flux Local Ai is a standalone Windows x64 distribution with configurable hotkeys, an optional on-screen panel, and local profiles.
- **[Toothulcompact/Flux-Local-Ai-Portable](https://github.com/Toothulcompact/Flux-Local-Ai-Portable)**  
  ★ 18 — Flux Local Ai provides a portable Windows x64 distribution with an optional overlay, configurable keys, and local settings management.
- **[biforax/proxicord](https://github.com/biforax/proxicord)**  
  ★ 16 — The CPU-First Vector Search Engine - Fast, accurate semantic retrieval in a compact memory footprint on standard hardware. Zero GPU required. Built for production.
- **[lucianodiisouza/harnaissance](https://github.com/lucianodiisouza/harnaissance)**  
  ★ 16 — harnaissance is a self-hosted, open source orchestrator for coding agents
- **[lucidrains/PENNe-pytorch](https://github.com/lucidrains/PENNe-pytorch)**  
  ★ 12 — Implementation of PENNe, Enabling Quantum-Mechanical Accuracy at Biomolecular Scale
- **[EgeSoysal/awesome-ml-roadmap](https://github.com/EgeSoysal/awesome-ml-roadmap)**  
  ★ 7 — A curated, step-by-step roadmap to learn Artificial Intelligence, Machine Learning, Deep Learning, and LLMs from scratch.
- **[aziz-boujaada/JobPilot-AI](https://github.com/aziz-boujaada/JobPilot-AI)**  
  ★ 5 — AI-powered job application automation with personalized LaTeX resumes, human approval, Gmail integration and Google Sheets tracking.
