# AI Research Digest — 2026-12-02

## HF Daily Papers (Trending)
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 76 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099)**  
  ⬆ 14 upvotes — In this work, we enhance LingBot-Map with a reconsolidation mechanism, yielding LingBot-Map 2.0. Underlying this design is the observation that popular streaming reconstruction systems process each frame in a single pass, which often causes errors to accumulate over time. Instead, we adopt a hierarc
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428)**  
  ⬆ 116 upvotes — Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, ref
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 25 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 173 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 79 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323)**  
  ⬆ 90 upvotes — Retrieval-Augmented Generation (RAG) has emerged as a fundamental paradigm
for expanding Large Language Models beyond their static training limitations.
However, a critical misalignment exists between current RAG capabilities and
real-world information environments. Modern knowledge repositories are
- **[Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413)**  
  ⬆ 79 upvotes — Large Language Models (LLMs) have demonstrated remarkable prowess in
generating contextually coherent responses, yet their fixed context windows
pose fundamental challenges for maintaining consistency over prolonged
multi-session dialogues. We introduce Mem0, a scalable memory-centric
architecture t
- **[MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?](https://huggingface.co/papers/2611.32172)**  
  ⬆ 52 upvotes — MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day work. We release its first subset, MediaStormBench-CameraLog (CameraLogBench), on a common foundational task in footage ingest and initial color grading: ident
- **[InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790)**  
  ⬆ 172 upvotes — Recent code large language models have achieved remarkable progress on general programming tasks. Nevertheless, their performance degrades significantly in industrial scenarios that require reasoning about hardware semantics, specialized language constructs, and strict resource constraints. To addre

## HF Daily Papers (Today, by Upvotes)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 135 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428)**  
  ⬆ 116 upvotes — Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, ref
- **[EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](https://huggingface.co/papers/2611.41901)**  
  ⬆ 85 upvotes — Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight conn
- **[EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback](https://huggingface.co/papers/2612.02431)**  
  ⬆ 62 upvotes — Evaluating open-ended outputs requires task-dependent judgments across multiple aspects of quality that must be balanced in context. Existing proxy metrics and model-based evaluators do not consistently align with human preferences. Although humans can often identify the better of two outputs, conve
- **[Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation](https://huggingface.co/papers/2612.02084)**  
  ⬆ 56 upvotes — Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with agentic task delegation
- **[Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](https://huggingface.co/papers/2612.02356)**  
  ⬆ 49 upvotes — Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we introduce Sage-Med-
- **[VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation](https://huggingface.co/papers/2611.38151)**  
  ⬆ 48 upvotes — Executable environments let coding agents improve themselves; the key is reliable program verification. In code-to-video generation, an LLM director writes a 3D scene program that a video model renders realistically. Coupling geometry, physics, motion and camera, this complex visual task is hard to 
- **[CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models](https://huggingface.co/papers/2612.02452)**  
  ⬆ 34 upvotes — Interactive video world models often struggle to preserve scene identity and geometry across viewpoint changes and extended exploration. We present CohereWorld, a reinforcement learning post-training framework that introduces two complementary rewards for spatial and long-horizon consistency. The Cr
- **[LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning](https://huggingface.co/papers/2611.39353)**  
  ⬆ 33 upvotes — Visual latent reasoning uses continuous hidden states as intermediate representations and has shown promising gains on multimodal tasks. However, existing systems rely on untested assumptions about where latent states should be extracted, whether they need to change across steps, and what informatio
- **[LeanWAM: Lean Imagination for Efficient World Action Model Training](https://huggingface.co/papers/2612.02077)**  
  ⬆ 27 upvotes — World action models (WAMs) typically leverage pretrained video generation backbones to couple robot action prediction with future visual dynamics modeling, enabling policies to anticipate how the environment may evolve. Although WAMs differ in how predicted futures are used at inference, future visu

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](https://arxiv.org/abs/2612.02456v1)**  
  Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks 
- **[Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning](https://arxiv.org/abs/2612.02448v1)**  
  Numerical differences between rollout and training engines introduce drift into language model reinforcement learning (RL) policy gradients. Score centering (SC) cancels this drift at the token level, where each step independently subtracts the expected score under the sampler. Sequence-level RL met
- **[WASD: Writing Agents Steer Dreams](https://arxiv.org/abs/2612.02446v1)**  
  General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface for agents to reliably
- **[SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents](https://arxiv.org/abs/2612.02447v1)**  
  Multi-step spatial agents achieve strong 3D/4D reasoning by planning and writing tool-calling code across turns, yet this iterative loop incurs heavy multi-turn decoding and tool latency even on large models, and struggles on lightweight vision-language models (VLMs) due to unrecovered code errors, 
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1)**  
  The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Evaluating Open-Ended Decision-Making with LLM-as-Environment](https://arxiv.org/abs/2612.02437v1)**  
  We study how well large language models (LLMs) make long-term, open-ended decisions, from career choices to business strategy. We call these \textit{fuzzy decision problems}: sequential decisions whose outcomes depend on many aspects of the situation in complex ways that cannot be specified with har
- **[When Budget Forcing Fails: Forced "Wait" Extensions Add Little Beyond the Token Cap and Run-to-Run Noise](https://arxiv.org/abs/2612.02436v1)**  
  Budget forcing, introduced with s1, controls a reasoning model's thinking in two ways: it caps thinking at a token budget, and it extends thinking by suppressing the end-of-thinking delimiter and appending "Wait". The extension is credited with raising AIME 2024 accuracy of s1-32B from 50.0% to 56.7
- **[OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights](https://arxiv.org/abs/2612.02432v1)**  
  Industry labs offer leading multimodal embedding models only via proprietary APIs (e.g., Google, Amazon, ByteDance) or open weights (e.g., Alibaba, Tencent, NVIDIA), without releasing their full post-training data, recipes, and code. We present OpenEmbed, a family of 0.8B-9B multimodal embedding mod
- **[EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback](https://arxiv.org/abs/2612.02431v1)**  
  Evaluating open-ended outputs requires task-dependent judgments across multiple aspects of quality that must be balanced in context. Existing proxy metrics and model-based evaluators do not consistently align with human preferences. Although humans can often identify the better of two outputs, conve
- **[Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428v1)**  
  Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, ref

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)**  
  Dots are now available with ChatGPT Plus worldwide. Get a proactive assistant that handles everyday tasks, works across your apps, and helps at home and at work.
- **[OpenAI and AWS expand partnership at re:Invent](https://openai.com/index/openai-aws-reinvent-2026)**  
  OpenAI and AWS are expanding their partnership to help enterprises strengthen cyber defenses and bring AI into production.
- **[Netomi unlocks the agentic web for the enterprise](https://openai.com/business/customer-stories/netomi-2026)**  
  Netomi’s Agentic Digital Experience Studio uses OpenAI’s frontier intelligence to shape a brand’s digital world as each customer explores it.
- **[People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future)**  
  OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes more capable.
- **[Smart Biz iT builds a cyber coach for small businesses with dots](https://openai.com/business/customer-stories/smart-biz-it-dots)**  
  Founder Shawn Thornton’s dot coordinates tasks and follow-ups and catches issues, helping his small team serve clients while developing SecuriNav.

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
- **[NVIDIA’s Rev Lebaredian: America’s Factory Comeback Pairs Humans With Machines](https://blogs.nvidia.com/blog/gtc-washington-dc-rev-lebaredian/)**  
  The last few technology waves were digital. The next one is physical, Rev Lebaredian, vice president of physical AI simulation at NVIDIA, said Tuesday at GTC Washington, D.C., where he announced new open models for humanoid robots and navigation, a s
- **[NVIDIA’s Kari Briski: Open Models Are Driving a ‘Fundamental Shift in Developing and Building Software’](https://blogs.nvidia.com/blog/gtc-washington-dc-kari-briski-open-models/)**  
  “We’re going through a fundamental shift in developing and building software,” said Kari Briski, vice president of open models and software at NVIDIA, opening her spotlight session today at GTC Washington, D.C. For almost 30 years now, “developers we
- **[NVIDIA’s Justin Boitano: Building the Technology Foundation for Safe, Secure Agents](https://blogs.nvidia.com/blog/gtc-washington-dc-justin-boitano-agents-security/)**  
  Putting agents to work requires secure, trusted infrastructure — and NVIDIA and its partners are collaborating to build these systems for every industry, shared Justin Boitano, the company’s vice president of enterprise, Tuesday at NVIDIA GTC Washing
- **[NVIDIA’s Ian Buck: America’s SI Infrastructure Is Being Built at Home, and Headed to Orbit](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)**  
  NVIDIA will send its Vera Rubin supercomputer into orbit next year, NVIDIA’s Ian Buck said Tuesday at GTC Washington, D.C. Buck unveiled NVIDIA Kyber Galaxy, a full Vera Rubin NVL72 system redesigned with SpaceX for orbital computing, launching in 20
- **[NVIDIA and AWS Bring Vera Rubin to General Availability on Amazon EC2, Advancing Agentic and Physical AI](https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/)**  
  Amazon EC2 P7 UltraServers and instances powered by the NVIDIA Vera Rubin platform, including Vera Rubin NVL72 systems, are now generally available, expanding AWS customers’ access to accelerated computing for model training, inference and agentic AI

## Lab Blog: NVIDIA Technical Blog
- **[Boost Protein Expression and Predict Variant Effects with CodonFM 5B](https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/)**  
  <img alt="RNA sequences with different leucine codons pass through model layers to protein structure illustrations." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/codonfm-
- **[Post-Training NVIDIA Nemotron to Increase Accuracy in Your Scientific Domain](https://developer.nvidia.com/blog/post-training-nvidia-nemotron-to-increase-accuracy-in-your-scientific-domain/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image4-5-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="image4" width="768" />Agent
- **[Run Low-Latency Quantum Workloads on NVIDIA Groq 3 LPX](https://developer.nvidia.com/blog/run-low-latency-quantum-workloads-on-nvidia-groq-3-lpx/)**  
  <img alt="Gold-framed processor chip with a multicolored silicon die against a black background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/gtc26-dc-groq-3-lpu-feature
- **[Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX](https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/featured_image_1600x900-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="featured_ima
- **[NVIDIA Space Computing Platform Expands Computing in Orbit and Accelerates Geospatial Agents](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/earth-with-satellite-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="earth-with-sate

## GitHub Trending (AI, new repos)
- **[biforax/proxicord](https://github.com/biforax/proxicord)**  
  ★ 15 — The CPU-First Vector Search Engine - Fast, accurate semantic retrieval in a compact memory footprint on standard hardware. Zero GPU required. Built for production.
- **[R3DRUN3/reconai](https://github.com/R3DRUN3/reconai)**  
  ★ 13 — AI that knocks on your own front door 🛰️
- **[4ditya-sharma/job-radar](https://github.com/4ditya-sharma/job-radar)**  
  ★ 11 — Internships & fresher tech roles in India + remote, updated every morning
- **[lucianodiisouza/harnaissance](https://github.com/lucianodiisouza/harnaissance)**  
  ★ 7 — harnaissance is a self-hosted, open source orchestrator for coding agents
- **[EgeSoysal/awesome-ml-roadmap](https://github.com/EgeSoysal/awesome-ml-roadmap)**  
  ★ 7 — A curated, step-by-step roadmap to learn Artificial Intelligence, Machine Learning, Deep Learning, and LLMs from scratch.
- **[Albatany/ship-skill](https://github.com/Albatany/ship-skill)**  
  ★ 6 — Ship your agent skill to GitHub in one command: checked against the spec, flagged for the agents that will ignore parts of it, with the README, install steps and zip done for you.
- **[vectora-os/kit](https://github.com/vectora-os/kit)**  
  ★ 5 — AI-native operating system layer for autonomous agents, MCP tools, local LLMs, memory, and developer workflows.
- **[Cairn-Foundry/atlas](https://github.com/Cairn-Foundry/atlas)**  
  ★ 5 — A factory of Claude Code agents, supervised by an orchestrating AI and steered by you.
- **[marcovisibelli/arabica](https://github.com/marcovisibelli/arabica)**  
  ★ 4 — ☕ Free AI live captions & real-time translation for Mac — live English subtitles for Zoom, Teams, Google Meet & YouTube. Arabic, Italian, Spanish, Portuguese, Chinese, Japanese. 100% on-device (Whispe
- **[aziz-boujaada/JobPilot-AI](https://github.com/aziz-boujaada/JobPilot-AI)**  
  ★ 4 — AI-powered job application automation with personalized LaTeX resumes, human approval, Gmail integration and Google Sheets tracking.
