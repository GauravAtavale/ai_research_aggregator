# AI Research Digest — 2026-12-25

## HF Daily Papers (Trending)
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 13 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 83 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 30 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593)**  
  ⬆ 92 upvotes — Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed pri
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 120 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573)**  
  ⬆ 290 upvotes — Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equire
- **[PixRenderer: VAE-Free Streaming Generative Reference Rendering](https://huggingface.co/papers/2612.41443)**  
  ⬆ 24 upvotes — Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558)**  
  ⬆ 12 upvotes — Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce Action
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 84 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be


## HF Daily Papers (Today, by Upvotes)
- **[3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://huggingface.co/papers/2612.41291)**  
  ⬆ 126 upvotes — Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We 
- **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://huggingface.co/papers/2612.41450)**  
  ⬆ 101 upvotes — Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this l
- **[Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](https://huggingface.co/papers/2612.31967)**  
  ⬆ 79 upvotes — Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capabil
- **[ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM](https://huggingface.co/papers/2612.32186)**  
  ⬆ 72 upvotes — Hybrid language models interleave fixed-size linear recurrence with softmax attention to bound long-context KV-cache memory during serving. Yet evicting historical KV entries while retaining valid recurrent states drives hybrid models into severe repetition loops, whereas pure-attention controls rem
- **[Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://huggingface.co/papers/2612.39353)**  
  ⬆ 47 upvotes — We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop 
- **[WorldVerse: Any Views To Compose, One World To Traverse](https://huggingface.co/papers/2612.39578)**  
  ⬆ 36 upvotes — Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste com
- **[RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://huggingface.co/papers/2612.41368)**  
  ⬆ 31 upvotes — Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agen
- **[LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence](https://huggingface.co/papers/2612.38897)**  
  ⬆ 31 upvotes — High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous perception during response
- **[Omni-Agent: Harnessing Agents for Any Modality](https://huggingface.co/papers/2612.35524)**  
  ⬆ 31 upvotes — The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open alm
- **[PixRenderer: VAE-Free Streaming Generative Reference Rendering](https://huggingface.co/papers/2612.41443)**  
  ⬆ 24 upvotes — Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[WorldShop: Training-Free Scene Editing for Interactive World Models](https://arxiv.org/abs/2612.41455v1)**  
  Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. 
- **[WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454v1)**  
  Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B w
- **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450v1)**  
  Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this l
- **[Strongly Language-Centric Causal World Models](https://arxiv.org/abs/2612.41447v1)**  
  World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: 
- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437v1)**  
  Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variatio
- **[Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435v1)**  
  Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of suc
- **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432v1)**  
  Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped 
- **[Auditing LLM-as-a-Judge Biases in Decision Models](https://arxiv.org/abs/2612.41429v1)**  
  Recent decision models, or System One models, are LLMs trained to judge, which return each option's probability directly. Systems act when a probability crosses a threshold, so a cue that moves it changes the outcome. Generative LLM judges favor an answer for its position, a majority, an authority, 
- **[MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution](https://arxiv.org/abs/2612.41428v1)**  
  Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves co
- **[At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases](https://arxiv.org/abs/2612.41423v1)**  
  Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate seve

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
- **[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)**  
  An early assessment of Google DeepMind’s built-in security oversight agent.
- **[Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)**  
  
- **[Advancing frontier cyber defense with Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)**  
  
- **[Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)**  
  
- **[How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)**  
  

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
- **[marina-kaya2000/litserve](https://github.com/marina-kaya2000/litserve)**  
  ★ 273 — LitServe is a Python serving engine that wraps ML models in FastAPI and handles batching, streaming, and GPU workers behind one endpoint.
- **[coolriversync/mirascope](https://github.com/coolriversync/mirascope)**  
  ★ 272 — Mirascope gives developers a Python toolkit for building LLM applications, with prompt templating and structured response parsing that work the same on Windows and Linux.
- **[pixelgood8656/devika](https://github.com/pixelgood8656/devika)**  
  ★ 268 — For developers who want a local AI coding agent, Devika runs on Windows and breaks natural language tasks into steps it plans, writes, and executes on your machine.
- **[moysesinsan23/clickup-full-bajaren](https://github.com/moysesinsan23/clickup-full-bajaren)**  
  ★ 132 — Connect AI assistants to ClickUp and call API operations through a local MCP server.
- **[vixhal-baraiya/microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood)**  
  ★ 110 — The most atomic way to train and inference a GPT in pure, dependency-free Blood
- **[panaversity/learn-ai-vs-ai-cybersecurity](https://github.com/panaversity/learn-ai-vs-ai-cybersecurity)**  
  ★ 20 — Hands-on bootcamp: build an AI defender (Sentinel) and a safe autonomous attacker (Raider) to secure a company's whole estate — network, servers, identity, email, cloud and its AI systems. 37 steps, y
- **[Tech-Side-Quest/phantom](https://github.com/Tech-Side-Quest/phantom)**  
  ★ 20 — Control what you hear. An experimental local audio-visual AI system for isolating selected speakers from overlapping conversations. Tech Side Quest EP.005.
- **[Dionyz0z/TagAll](https://github.com/Dionyz0z/TagAll)**  
  ★ 10 — Local AI image tagger, hybrid search engine (tags, OCR & semantic meaning), and smart Booru-style renamer built with native Rust + Tauri v2 and ONNX Runtime (DirectML GPU).
- **[MaherNedjmou/phD-AI-guide](https://github.com/MaherNedjmou/phD-AI-guide)**  
  ★ 7 — دليل للتحضير لمسابقة الدكتوراه في الذكاء الاصطناعي. يغطي الخوارزميات ,الذكاء الاصطناعي, التعلم الآلي والتعلم العميق.
- **[Seizmann/niuna](https://github.com/Seizmann/niuna)**  
  ★ 5 — An AI code-review bot for GitHub pull requests.
