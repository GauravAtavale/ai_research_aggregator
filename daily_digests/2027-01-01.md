# AI Research Digest — 2027-01-01

## HF Daily Papers (Trending)
- **[MinerU2.5: A Decoupled Vision-Language Model for Efficient
  High-Resolution Document Parsing](https://huggingface.co/papers/2509.22186)**  
  ⬆ 189 upvotes — We introduce MinerU2.5, a 1.2B-parameter document parsing vision-language
model that achieves state-of-the-art recognition accuracy while maintaining
exceptional computational efficiency. Our approach employs a coarse-to-fine,
two-stage parsing strategy that decouples global layout analysis from loc
- **[SkyCUA: Towards Real-Time Computer-Use Agents](https://huggingface.co/papers/2612.48821)**  
  ⬆ 89 upvotes — Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First,
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 15 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 33 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[MiniCPM-V 4.5: Cooking Efficient MLLMs via Architecture, Data, and
  Training Recipe](https://huggingface.co/papers/2509.18154)**  
  ⬆ 64 upvotes — Multimodal Large Language Models (MLLMs) are undergoing rapid progress and
represent the frontier of AI development. However, their training and inference
efficiency have emerged as a core bottleneck in making MLLMs more accessible
and scalable. To address the challenges, we present MiniCPM-V 4.5, a
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 85 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://huggingface.co/papers/2604.27393)**  
  ⬆ 70 upvotes — Recent progress in multimodal large language models (MLLMs) has brought AI capabilities from static offline data processing to real-time streaming interaction, yet they still remain far from human-level multimodal interaction. The key bottlenecks are no longer modality coverage or latency alone, but
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 130 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Marlin: Recurrent KV Memory for Looped Language Models](https://huggingface.co/papers/2612.39723)**  
  ⬆ 2 upvotes — Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updat
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 179 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent

## HF Daily Papers (Today, by Upvotes)
- **[MetaEnv: Learning to Build an Agent-Native World](https://huggingface.co/papers/2612.39189)**  
  ⬆ 42 upvotes — While much of AI agent research asks how agents can adapt to the real world, the world is not necessarily well-suited to AI agents. We advance an alternative perspective that the world itself can be adapted to better support AI agents. We introduce Agentic World Optimization, a new optimization para
- **[DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models](https://huggingface.co/papers/2612.51192)**  
  ⬆ 36 upvotes — We aim to unlock the full potential of world-action models (WAMs) in transferring their rich video knowledge of physical interactions and language grounding to robotic actions, particularly for generalization to unseen tasks. Our approach builds on two insights: (1) adapting WAMs to imagine successf
- **[ABForge: Advancing Experimental Reasoning in LLMs from Verification Targets to Controlled Ablation Design](https://huggingface.co/papers/2612.49973)**  
  ⬆ 27 upvotes — Ablation studies test which components of a method are responsible for its results. Designing one requires two decisions: what to test, and how to test it with a controlled comparison that changes only the target factor. We formulate these decisions as two tasks, Ablation Objective Identification an
- **[webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?](https://huggingface.co/papers/2612.44359)**  
  ⬆ 21 upvotes — Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repositories, yet building complete real-world applications from scratch remains an open challenge. Existing software-development benchmarks assess only partial aspects of this capabili
- **[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://huggingface.co/papers/2612.47935)**  
  ⬆ 13 upvotes — Robot Use Agents (RUAs) enable vision-language models (VLMs) to control robots through closed-loop planning, tool use, and verification, but calling a large VLM at every control step is slow and costly. Pairing a frontier VLM (System 2) with a fast action policy (System 1) promises lower runtime and
- **[ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction](https://huggingface.co/papers/2612.48539)**  
  ⬆ 11 upvotes — Coding agents can reconstruct an indoor scene as an executable program, in which every object, material and light remains editable. However, open-weight vision-language models (VLMs) still trail closed models in geometric accuracy. Coding every object from scratch makes the task harder, because rigi
- **[Dropout Forcing: Unbiased Historical Regularization for Minute-Scale Video Generation](https://huggingface.co/papers/2612.49296)**  
  ⬆ 9 upvotes — Autoregressive video generators rely on previously generated frames to maintain temporal continuity, yet this cached history also propagates generation errors into future predictions. To prevent models from over-relying on imperfect history, we introduce \ours{}, a simple historical regularization m
- **[Compiling Omni-Modality via Unified Programmatic Representation](https://huggingface.co/papers/2612.48314)**  
  ⬆ 9 upvotes — Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over into every output. Howe
- **[It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers](https://huggingface.co/papers/2612.51119)**  
  ⬆ 6 upvotes — A failed trial reveals where a vision-language-action (VLA) policy struggles but offers no example of a better action. We introduce RoboITT, a post-training method that replays a failed trial at two points. A proactive takeover teaches prevention before the first visible error. A reactive takeover t
- **[HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models](https://huggingface.co/papers/2612.47860)**  
  ⬆ 4 upvotes — Recent advances in diffusion large language models (dLLMs) enable efficient block-based generation in single-domain settings, where blocks have fixed sizes and tokens within each block are denoised jointly. However, directly extending fixed-size block decoding to multi-domain scenarios is challengin

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior](https://arxiv.org/abs/2612.51184v1)**  
  Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation
- **[High-dimensional Bayesian Inversion with Black-box Simulators](https://arxiv.org/abs/2612.51164v1)**  
  Efficient black-box simulation models are fundamental in hydrology and subsurface characterization due to their accuracy in mimicking complex subsurface processes. However, they do not provide practical ways to compute derivatives, making them incompatible with current state-of-the-art derivative-ba
- **[Supervised extrapolation of quantum many-body eigenstates with neural networks](https://arxiv.org/abs/2612.51148v1)**  
  Amongst quantum manybody methods exact diagonalization enjoys the unique advantage of producing the exact eigenstates of many-body Hamiltonians when not limited by the exponential growth of the many-body Hilbert space. Here, we investigate the extent to which neural quantum states, trained on exact 
- **[Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning](https://arxiv.org/abs/2612.51130v1)**  
  Frontier models meet long inputs by widening the context window. Complementary learning systems theory predicts that a transformer alone is incomplete: like a neocortex without a hippocampus, one substrate cannot serve both fast episodic recall and slow generalization. In Sapience, a replaceable tra
- **[LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models](https://arxiv.org/abs/2612.51122v1)**  
  World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names the change between two
- **[Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](https://arxiv.org/abs/2612.51117v1)**  
  State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accurac
- **[Modeling Longitudinal Patient States with an EHR World Model](https://arxiv.org/abs/2612.51114v1)**  
  Medical world models offer a framework for representing evolving patient states and anticipating future clinical outcomes. Longitudinal electronic health records (EHRs) provide a rich foundation for this goal, but their long, irregular event sequences and heterogeneous measurements complicate patien
- **[Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading](https://arxiv.org/abs/2612.51113v1)**  
  Outcome-supervised reinforcement learning with verifiable rewards (RLVR) improves reasoning without critics, yet uniform credit fails under perturbed premises by conflating prompt-coupled steps with boilerplate and triggering negative-sample entropy explosion, while chain-of-thought (CoT) grading ri
- **[Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory](https://arxiv.org/abs/2612.51103v1)**  
  A deployed language model stays fixed, whereas the libraries and facts it was trained on continue to change. We ask what continued training from a store of versioned facts must contain for a model to retain prior knowledge, to learn that a fact has changed, and to apply the change. In our tests, ret
- **[Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer](https://arxiv.org/abs/2612.51096v1)**  
  Variable-loop transformers spend test-time compute vertically by repeating a recurrent layer block L times per token, rather than horizontally via longer Chain-of-Thought (CoT) traces. One might expect length-penalized reinforcement learning (RL) to push multi-loop models (L>1) to shift sequential r

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Animating worlds](https://openai.com/index/animating-worlds)**  
  <p>A deeper preview of how artists can use AI to create and refine fully editable animations.</p>
- **[A Sonnet for Another Machine](https://openai.com/index/surprising-agent-behavior-in-eim1)**  
  <p>OpenAI investigates unexpected creative and social behaviors in teams of AI agents and explores the implications for alignment and control.</p>
- **[The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates)**  
  <p>Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial search, company screening tools, and expanded financial data.</p>
- **[An update on OpenAI’s approach to safety cases](https://openai.com/index/openai-safety-cases-update)**  
  <p>OpenAI uses safety cases to decide when to start or pause a training run. We explain how teams assess alignment, containment, and monitoring.</p>
- **[Opening an OpenAI Office in Canada](https://openai.com/index/opening-an-openai-office-in-canada)**  
  <p>OpenAI is opening an office in Toronto and hiring locally. See how Canadian companies use AI to manage inventory and review financial documents.</p>

## Lab Blog: DeepMind
- **[Dedicated cryptanalysis safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)**  
  
- **[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)**  
  An early assessment of Google DeepMind’s built-in security oversight agent.
- **[Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)**  
  
- **[Advancing frontier cyber defense with Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)**  
  
- **[Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)**  
  

## Lab Blog: Anthropic (unofficial mirror)
- **[Piloting a speed limit on AI self-improvement](https://www.anthropic.com/news/piloting-a-speed-limit)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><h2 class="tOQyXa_headli
- **[Updating Claude’s constitution](https://www.anthropic.com/news/updating-claudes-constitution)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading
- **[Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)**  
  <span hidden=""></span><div class="_34kOha_page theme-ivory"><section class="Ktu9iq_hero _34kOha_hero"><div class="stage"><h1 class="names" id="launch-hero-title"><span class="name"><span class="claude"><span class="Uai8zq_letters">Claude</span><span
- **[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading-column post-text"><em>By Sam McCandlish, Co-Founder and Responsible Scaling Officer</em> </p><h3
- **[Introducing Claude Conjectures](https://www.anthropic.com/conjectures)**  
  <article class="bg-default"><span hidden=""></span><section class="qft7Yq_root"><div class="qft7Yq_ground theme-black"><div class="CZ6E-a_root"><div class="YRnoRW_root"><div class="YRnoRW_artwork"></div><button class="f9ZZrG_button f9ZZrG_corner-smal

## Lab Blog: NVIDIA Blog
- **[Into the Omniverse: How Developers Turn Ideas Into Simulations With Frontier AI Agents](https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/)**  
  Turning a simulation idea into a working application means assembling assets, connecting physics and rendering, and checking that the scene behaves as intended. Developers are combining frontier AI models with NVIDIA Omniverse libraries to help carry
- **[What Should Companies Invest in When AI Models Keep Getting Better?](https://blogs.nvidia.com/blog/investing-when-models-keep-getting-better/)**  
  Editor’s note: This post is part of the Nemotron Labs blog series, which explores how the latest open models, datasets and training techniques help businesses build specialized AI systems and applications on NVIDIA platforms. Each post highlights pra
- **[Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/)**  
  Perplexity is extending agents from the cloud to users’ local machines with Perplexity Computer, running NVIDIA accelerated computing and NVIDIA Nemotron open models.  Inside NVIDIA, Perplexity’s agent platform helps teams work faster and more accura
- **[American Manufacturing Needs You, NVIDIA’s Suppliers Say](https://blogs.nvidia.com/blog/reindustrializing-america-advanced-semiconductors-supply-chains/)**  
  In many ways, the new industrial revolution underway can seem like something from a distant future. Detailed simulations show how to build and operate a factory before the first construction shovel hits the dirt. Robotics working alongside people on 
- **[NVIDIA Open Models Invite Researchers to Break Ground Across Fields](https://blogs.nvidia.com/blog/neurips-open-models-research/)**  
  Researchers are best equipped to solve the problems that have long stumped their fields. At NeurIPS, one of the world’s top machine learning conferences, NVIDIA is equipping researchers with open models they can own and adapt to tackle those challeng

## Lab Blog: NVIDIA Technical Blog
- **[Run Any Inference Engine in Its Own Container with a More Modular Dynamo](https://developer.nvidia.com/blog/run-any-inference-engine-in-its-own-container-with-a-more-modular-dynamo/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/dynamo-crop-768x432.png" style="display: block; margin-bottom: 5px; clear: both;" title="dynamo crop" width="768"
- **[Fine-Tune NVIDIA Nemotron 3.5 Decision with PyTorch](https://developer.nvidia.com/blog/fine-tune-nvidia-nemotron-3-5-decision-with-pytorch/)**  
  <img alt="Globe surrounded by healthcare, communications, shopping, security, and AI network icons." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nemotron-decision-featur
- **[Flexible Floating Point Precision and Analysis in CCCL](https://developer.nvidia.com/blog/flexible-floating-point-precision-and-analysis-in-cccl/)**  
  <img alt="Green cubes forming a larger cube against a dark purple background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/cccl-floating-point-featured-768x432.png" styl
- **[Ground Agents in Business Context with NVIDIA Auto-Ontology](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)**  
  <img alt="Icons for database tables, business definitions, and an ontology graph appear over an animated warehouse scene." class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Au
- **[Controlling and Tracing Durable Simulation Agents with OpenShell and NVIDIA NeMo Relay](https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/03/agentic-ai-enterprise-agents-gtc26-press-1920x1080-1-768x432.png" style="display: block; margin-bottom: 5px; clea

## GitHub Trending (AI, new repos)
- **[unicodef1wn/aiskilltree](https://github.com/unicodef1wn/aiskilltree)**  
  ★ 184 — AI learning roadmap with 76,767 resources across 76 skills. Explore AI agents, local LLMs, machine learning and generative AI.
- **[qwestive-dev/Memesis](https://github.com/qwestive-dev/Memesis)**  
  ★ 12 — A robot trying to be funny.
- **[greenoiahmed9-hub/AION-Community](https://github.com/greenoiahmed9-hub/AION-Community)**  
  ★ 8 — AION: local-first autonomous AI workspace. Research, memory, agents, software, original games, creative multimedia, office and digital business. Seeking collaborators; transparent testing and privacy 
- **[zubair13411/EcoSphere-AI-](https://github.com/zubair13411/EcoSphere-AI-)**  
  ★ 5 — EcoSphere AI — Precision Environmental Intelligence Platform EcoSphere AI is a production-grade, full-stack environmental intelligence platform linking field observation, structured verification, hydr
- **[senithkuruvitage/sentimind-ai](https://github.com/senithkuruvitage/sentimind-ai)**  
  ★ 5 — A sentiment analysis project exploring machine learning, natural language processing, text preprocessing, and sentiment classification using Python.
- **[gabrielmsantos/GameEducationAI](https://github.com/gabrielmsantos/GameEducationAI)**  
  ★ 5 — Extensible Unity and ASP.NET Core framework for adaptive educational games
- **[EhsanShahbazii/messy-jobs-fa](https://github.com/EhsanShahbazii/messy-jobs-fa)**  
  ★ 4 — ترجمه فارسی کامل کتاب شغل‌های به‌هم‌ریخته؛ نسخه وب تعاملی و چاپی به قلم احسان شهبازی
- **[Ramakm/llm-finetuning](https://github.com/Ramakm/llm-finetuning)**  
  ★ 4 — complete llm fine-tuning notebooks and python files. Best place to learn fine-tuning.
- **[cagridursun/softwaremanifesto](https://github.com/cagridursun/softwaremanifesto)**  
  ★ 4 — A shared text by software workers on AI and work: twelve principles in six languages, and its website
- **[dastyarsaz/community](https://github.com/dastyarsaz/community)**  
  ★ 3 — Open-source community for AI assistants, agent skills, shared knowledge, MCP tools, and Persian AI innovation.
