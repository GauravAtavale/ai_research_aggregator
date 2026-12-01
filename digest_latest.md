# AI Research Digest — 2026-12-01

## HF Daily Papers (Trending)
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 74 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099)**  
  ⬆ 10 upvotes — In this work, we enhance LingBot-Map with a reconsolidation mechanism, yielding LingBot-Map 2.0. Underlying this design is the observation that popular streaming reconstruction systems process each frame in a single pass, which often causes errors to accumulate over time. Instead, we adopt a hierarc
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 24 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a
- **[MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?](https://huggingface.co/papers/2611.32172)**  
  ⬆ 50 upvotes — MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day work. We release its first subset, MediaStormBench-CameraLog (CameraLogBench), on a common foundational task in footage ingest and initial color grading: ident
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 171 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790)**  
  ⬆ 172 upvotes — Recent code large language models have achieved remarkable progress on general programming tasks. Nevertheless, their performance degrades significantly in industrial scenarios that require reasoning about hardware semantics, specialized language constructs, and strict resource constraints. To addre
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 78 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323)**  
  ⬆ 86 upvotes — Retrieval-Augmented Generation (RAG) has emerged as a fundamental paradigm
for expanding Large Language Models beyond their static training limitations.
However, a critical misalignment exists between current RAG capabilities and
real-world information environments. Modern knowledge repositories are
- **[Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413)**  
  ⬆ 78 upvotes — Large Language Models (LLMs) have demonstrated remarkable prowess in
generating contextually coherent responses, yet their fixed context windows
pose fundamental challenges for maintaining consistency over prolonged
multi-session dialogues. We introduce Mem0, a scalable memory-centric
architecture t
- **[ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042)**  
  ⬆ 159 upvotes — This report describes ARIS (Auto-Research-in-sleep), an open-source research harness for autonomous research, including its architecture, assurance mechanisms, and early deployment experience. The performance of agent systems built on LLMs depends on both the model weights and the harness around the

## HF Daily Papers (Today, by Upvotes)
- **[LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?](https://huggingface.co/papers/2611.34821)**  
  ⬆ 82 upvotes — Looped Mixture-of-Experts (MoE) architectures revisit layer parameters across depths. This design increases effective depth without adding parameters. Recent looped MoE studies report substantial gains over the standard MoE at matched budgets (parameters, FLOPs and KV cache). However, the reported g
- **[EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory](https://huggingface.co/papers/2611.36464)**  
  ⬆ 62 upvotes — Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions. Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface. W
- **[MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?](https://huggingface.co/papers/2611.38006)**  
  ⬆ 58 upvotes — Multimodal agents increasingly do visual work, yet their vision is evaluated by answering questions about images or by computing results with operators and pretrained models, which credits a stated answer or the tools rather than the agent's own perception. We introduce MarrBench, which poses classi
- **[DriveStreamBench: Evaluating User-Conditioned Watch-and-Notify in Streaming Driving Video](https://huggingface.co/papers/2611.40972)**  
  ⬆ 53 upvotes — Vision-language models (VLMs) have made steady progress as in-vehicle driving assistants, yet existing evaluations largely remain offline, focusing on perception and short-term reasoning over pre-recorded driving scenes. A complementary capability is still underexplored: whether a model can continuo
- **[Skill-Venus: Towards Agent-Oriented Skill Search](https://huggingface.co/papers/2611.38132)**  
  ⬆ 50 upvotes — As large language model (LLM) agents increasingly rely on external skills to solve complex tasks, effectively retrieving useful skills from large repositories has become essential. However, existing skill search methods primarily rely on the initial user request, overlooking the evolving capability 
- **[Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://huggingface.co/papers/2611.41909)**  
  ⬆ 48 upvotes — Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit se
- **[Eidetic Code World Model](https://huggingface.co/papers/2611.28878)**  
  ⬆ 45 upvotes — Executable code can preserve a world's structural layout, yet video renderers frequently alter the appearance of previously visited places once they leave the camera view. We present Paintress, a code-conditioned world model that couples an executable geometric proxy with an independently parameteri
- **[Mundo: Towards Customizable World Models](https://huggingface.co/papers/2611.37932)**  
  ⬆ 41 upvotes — World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizabl
- **[When Does Temporal Grounding Help Video Reasoning?](https://huggingface.co/papers/2611.37452)**  
  ⬆ 39 upvotes — Temporally Grounded Reasoning (TGR) models first predict the video spans that support their answer, and then answer the question. Whether the answer actually depends on these spans is still unclear, and existing benchmarks were not designed to measure this dependence, which we call grounding relianc
- **[AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?](https://huggingface.co/papers/2611.38800)**  
  ⬆ 36 upvotes — As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed for spatial reasoning capability. However, evaluating generated games beyond runnability remains difficult: existing benchmarks rely mainly on programmatic checks or LLM-as-judges, ov

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](https://arxiv.org/abs/2611.41910v1)**  
  Multi-modal large language models (MLLMs) achieve strong vision-language reasoning ability but remain vulnerable to jailbreak attacks that exploit subtle cross-modal cues to bypass safety mechanisms. Detecting such attacks is difficult because harmful data are scarce and rapidly evolving, while dete
- **[RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement](https://arxiv.org/abs/2611.41908v1)**  
  Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable executio
- **[When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](https://arxiv.org/abs/2611.41906v1)**  
  Matrix-sign optimizers such as Muon show strong empirical gains in LLM pretraining, yet a theoretical explanation for their superiority over standard Stochastic Gradient Descent (SGD) remains elusive. A fundamental barrier is that under classical Euclidean smoothness and finite variance assumptions,
- **[EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](https://arxiv.org/abs/2611.41901v1)**  
  Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight conn
- **[Hodge Spectral Concentration in Simplicial Complex Neural Networks](https://arxiv.org/abs/2611.41894v1)**  
  Simplicial neural networks extend learning on graphs to higher-order topological structures, but the dynamics of feature propagation in these networks remain understudied. We develop a framework that characterizes these dynamics through the Hodge decomposition: rather than a single energy, as used f
- **[FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](https://arxiv.org/abs/2611.41893v1)**  
  Gaussian Splatting has become a widely adopted 3D scene representation, combining high visual fidelity with fast rendering. Although the local appearance of primitives is relatively straightforward to optimize, allocating a finite set of primitives across an entire scene is a challenging global opti
- **[The Emergence of Action Spaces in Reinforcement Learning](https://arxiv.org/abs/2611.41888v1)**  
  In reinforcement learning, the form of the actions an agent can produce is usually specified before training. In this study, we developed YamRL, a general-purpose method for generating action spaces that learns through interaction with the environment which values to produce as actions. A recurrent 
- **[Computational Complexity of Data-Driven Configuration for Integer Programming, Clustering, and Learning Algorithms](https://arxiv.org/abs/2611.41887v1)**  
  Data-driven algorithm design selects configurations for application-specific inputs, but computing an empirically optimal configuration can itself be difficult. We study this problem for integer programming, clustering, and learning algorithms. For one rank-one Chvátal-Gomory cut, choosing shared mu
- **[QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers](https://arxiv.org/abs/2611.41884v1)**  
  Recognizing regional linguistic variation is essential for developing language technologies that account for the diversity of language use. We introduce QFrBLiMa, a contrastive benchmark for evaluating the recognition of documented regional associations of linguistic markers in Quebec French and Met
- **[Seen Is Set in Stone: Do LLM Agents Know When Not to Look?](https://arxiv.org/abs/2611.41883v1)**  
  Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays true, so reading can

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Netomi unlocks the agentic web for the enterprise](https://openai.com/business/customer-stories/netomi-2026)**  
  Netomi’s Agentic Digital Experience Studio uses OpenAI’s frontier intelligence to shape a brand’s digital world as each customer explores it.
- **[People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future)**  
  OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes more capable.
- **[Smart Biz iT builds a cyber coach for small businesses with dots](https://openai.com/business/customer-stories/smart-biz-it-dots)**  
  Founder Shawn Thornton’s dot coordinates tasks and follow-ups and catches issues, helping his small team serve clients while developing SecuriNav.
- **[GPT-6 models demonstrate intrinsic protein-design capabilities](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)**  
  GPT-6 models design protein structures and sequences using reasoning and code. Lab tests found evidence of binding across five targets.
- **[Searching for distant planets with Astra](https://openai.com/index/searching-for-distant-planets-with-astra)**  
  See how two amateur astronomers used Codex and Astra to find potential exoplanets in public data from NASA’s Kepler and TESS space telescopes.

## Lab Blog: DeepMind
- **[From spectrum to structure: Identifying molecules with Mass Spec Skills for Google Antigravity](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)**  
  Mass Spec Skills empowers scientists using Google Antigravity to interpret tandem mass spectra.
- **[Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)**  
  Using agent teams and formal verification to improve quantum algorithms for fusion and chemistry.
- **[Introducing Gemini 4 Neon](https://deepmind.google/blog/introducing-gemini-4-neon/)**  
  
- **[Genie 4 is now available](https://deepmind.google/blog/genie-4-is-now-available/)**  
  
- **[Introducing Gemini 4 Hydrogen](https://deepmind.google/blog/introducing-gemini-4-hydrogen/)**  
  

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
- **[NVIDIA Advances Wireless Networks as Platforms for Physical AI](https://blogs.nvidia.com/blog/wireless-networks-physical-ai/)**  
  Wireless networks are built to connect devices, but the same signals can also help them understand the physical world.  NVIDIA Aerial Sense, a new open source portfolio announced today, extracts information from 5G and in future 6G signals to detect,
- **[NVIDIA GeoNeMo Helps Developers Build Agents to Speed Geospatial Intelligence from Earth to Orbit](https://blogs.nvidia.com/blog/geonemo-open-toolkit/)**  
  Satellite data helps communities detect wildfires, monitor crops and respond to disasters, but turning observations into actionable insights can take hours or days, delaying response and potentially putting lives at risk.  NVIDIA GeoNeMo is a new ope
- **[NVIDIA Expands Its Genesis Mission Work With New Fusion Technology to Advance Discovery of New Energy Sources](https://blogs.nvidia.com/blog/genesis-mission-fusion-research/)**  
  Fusion could become a new source of abundant energy, but harnessing it requires scientists to understand and control some of the most extreme conditions on Earth. To accelerate the calculations behind fusion research, NVIDIA is introducing cuPlasma, 
- **[Patients Move Closer to Better Treatments as NVIDIA and Healthcare Leaders Speed Research](https://blogs.nvidia.com/blog/healthcare-leaders-patients-better-treatments-speed-research/)**  
  NVIDIA and U.S. life sciences leaders are using AI to advance biomedical research, develop potential treatments and bring specialized care closer to patients.  Being showcased at GTC Washington, D.C., the projects connect biological data, scientific 
- **[From Factory Floors to Farm Fields, Robots Take On the Heavy Lifting With NVIDIA Technologies](https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/)**  
  Robots are expanding what American workers can accomplish, with advancements in physical AI — and a focus on safety engineered into every layer — helping these machines take on demanding work and offload dangerous tasks. For developers building robot

## Lab Blog: NVIDIA Technical Blog
- **[Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents](https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/)**  
  <img alt="Animated illustration of a computer-use agent moving between browser forms." class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/agentic-ai-tech-blog-post-training-vlm
- **[How to Optimize NVFP4 Attention on NVIDIA RTX Blackwell Through Register Recycling](https://developer.nvidia.com/blog/how-to-optimize-nvfp4-attention-on-nvidia-rtx-blackwell-through-register-recycling/)**  
  <img alt="Decorative image." class="webfeedsFeaturedVisual wp-post-image" height="431" src="https://developer-blogs.nvidia.com/wp-content/uploads/2025/10/floating-cubes-768x431.png" style="display: block; margin-bottom: 5px; clear: both;" title="floa
- **[How to Run NVIDIA Cosmos 3 on Local AI Devices Using Hugging Face Diffusers](https://developer.nvidia.com/blog/how-to-run-nvidia-cosmos-3-on-local-ai-devices-using-hugging-face-diffusers/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/ai-model-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="ai-model" width="768" />Run
- **[Prepare Market Data for Forecasting with NVIDIA Megatron Core](https://developer.nvidia.com/blog/prepare-market-data-for-forecasting-with-nvidia-megatron-core/)**  
  <img alt="Illustration of stacked neural-network layers above four GPU chips on a purple grid background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/megatron-market-fo
- **[What’s New for Game Developers: AI Animation and RTX Tools](https://developer.nvidia.com/blog/whats-new-for-game-developers-ai-animation-and-rtx-tools/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/Featured-War-Thunder-DLSS-5-on-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="Featu

## GitHub Trending (AI, new repos)
- **[Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows)**  
  ★ 1686 — Free AI image upscaler and photo denoiser for Windows powered by Vulkan GPU acceleration and ncnn neural networks.
- **[zhou2040321-prog/free-ai-api](https://github.com/zhou2040321-prog/free-ai-api)**  
  ★ 25 — Free AI API | 公益AI开发者测试平台 | 每日不限量 | 无充值入口
- **[R3DRUN3/reconai](https://github.com/R3DRUN3/reconai)**  
  ★ 13 — AI that knocks on your own front door 🛰️
- **[4ditya-sharma/job-radar](https://github.com/4ditya-sharma/job-radar)**  
  ★ 11 — Internships & fresher tech roles in India + remote, updated every morning
- **[Albatany/ship-skill](https://github.com/Albatany/ship-skill)**  
  ★ 6 — Ship your agent skill to GitHub in one command: checked against the spec, flagged for the agents that will ignore parts of it, with the README, install steps and zip done for you.
- **[BlankEngineers/Clyffe](https://github.com/BlankEngineers/Clyffe)**  
  ★ 5 — Clyffe (ARC-LB-01) — Native LittleBit-2 Language Model trained from random initialization by Blank Engineers (ARC III Ecosystem).
- **[Cairn-Foundry/atlas](https://github.com/Cairn-Foundry/atlas)**  
  ★ 5 — A factory of Claude Code agents, supervised by an orchestrating AI and steered by you.
- **[pathbit/AgentModelKit](https://github.com/pathbit/AgentModelKit)**  
  ★ 4 — Repositório que configura provedores de modelos de IA nas ferramentas utilizadas em dispositivos locais e remotos.
- **[marcovisibelli/arabica](https://github.com/marcovisibelli/arabica)**  
  ★ 4 — ☕ Free AI live captions & real-time translation for Mac — live English subtitles for Zoom, Teams, Google Meet & YouTube. Arabic, Italian, Spanish, Portuguese, Chinese, Japanese. 100% on-device (Whispe
- **[vectora-os/kit](https://github.com/vectora-os/kit)**  
  ★ 4 — AI-native operating system layer for autonomous agents, MCP tools, local LLMs, memory, and developer workflows.
