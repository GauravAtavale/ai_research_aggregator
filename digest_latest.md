# AI Research Digest — 2026-12-29

## HF Daily Papers (Trending)
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 14 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[MinerU2.5: A Decoupled Vision-Language Model for Efficient
  High-Resolution Document Parsing](https://huggingface.co/papers/2509.22186)**  
  ⬆ 184 upvotes — We introduce MinerU2.5, a 1.2B-parameter document parsing vision-language
model that achieves state-of-the-art recognition accuracy while maintaining
exceptional computational efficiency. Our approach employs a coarse-to-fine,
two-stage parsing strategy that decouples global layout analysis from loc
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 30 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 83 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593)**  
  ⬆ 92 upvotes — Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed pri
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 122 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](https://huggingface.co/papers/2612.41456)**  
  ⬆ 88 upvotes — Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only parti
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://huggingface.co/papers/2611.26603)**  
  ⬆ 42 upvotes — We present Depth Pro 2, an approach to estimating dense metric depth for images and video at full resolution. By analyzing prior methods for monocular depth estimation, we find that they commonly trade off temporal consistency and boundary sharpness: multi-frame methods favor consistency, single-fra
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 84 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be


## HF Daily Papers (Today, by Upvotes)
- **[TerraWeld: Persistent 3D Worlds from Imperfect Generated Views](https://huggingface.co/papers/2612.42213)**  
  ⬆ 11 upvotes — World generation requires high-quality novel views as well as persistent 3D reconstructions that preserve scene structure and texture detail at novel viewpoints. We present TerraWeld, which reconstructs persistent 3D Gaussian scenes from sparse generated panoramas by first building a geometric scaff
- **[Improving Generalist Policies via Contrastive Flow at Test-Time](https://huggingface.co/papers/2612.27445)**  
  ⬆ 4 upvotes — Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet 
- **[Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents](https://huggingface.co/papers/2612.41890)**  
  ⬆ 2 upvotes — We introduce Chronicle and WavAgentBench, a unified data synthesis, post-training, and evaluation framework for voice agents that coordinate a real-time full-duplex front-brain with an asynchronous generalist back-brain. WavAgentBench comprises 1,007 live sandbox instances (749 single-turn snapshots
- **[Code2World2Action: Code-Guided World Action Models](https://huggingface.co/papers/2612.42338)**  
  ⬆ 1 upvotes — World action models (WAMs) control robots by predicting a video of how a manipulation task will unfold and acting on this prediction. To generate this video, the model must infer a feasible sequence of robot motions from a language instruction. Errors in the predicted motion can then propagate to th
- **[Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers](https://huggingface.co/papers/2612.38874)**  
  Historical archives preserve thousands of diplomatic and personal letters written in substitution ciphers, and many remain unread. Automated decipherment is hard when the ciphertext has no boundaries between cipher elements. It gets harder when one cipher element can stand for more than one letter, 

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[TangentMol: Local Tangent Consistency for Few-Step 3D Molecular Generation](https://arxiv.org/abs/2612.43015v1)**  
  Diffusion and flow-based models generate 3D molecules by gradually denoising random initial structures over many steps, jointly refining atomic coordinates and chemical structure (atom types, bonds, and charges). Reducing the number of steps lowers sampling cost, but each step must then make a large
- **[Small Vectors, Lost Meaning: Why Embedding Compression Reverses Fine-Grained Decisions that Benchmarks Miss](https://arxiv.org/abs/2612.43014v1)**  
  Embedding indexes are shrunk by truncation and quantization, justified by small benchmark losses. We ask whether benchmarks hide damage to fine-grained meaning. We score minimal pairs for negation, exclusion, negation scope, numbers and antonyms next to identically scored coarse controls, under 57 c
- **[Encoder-Heavy and Sparse: Allocating Capacity in Encoder-Decoder Protein Language Models](https://arxiv.org/abs/2612.43002v1)**  
  Protein language models (PLMs) support structure prediction, function annotation and protein engineering. Most widely used PLMs are encoder-only; encoder-decoder PLMs such as ProtT5, Ankh and ProstT5 pair bidirectional sequence representations with conditional sequence prediction. How such a model s
- **[HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression](https://arxiv.org/abs/2612.42997v1)**  
  Large language models increasingly answer many questions about the same long document, such as a report, a codebase or a chat history. To do so, they keep an internal memory of the document, the key-value (KV) cache, which grows with the document and can take gigabytes of GPU memory. Compressing thi
- **[Query Limits for Cost Reduction at Fixed Quality](https://arxiv.org/abs/2612.42993v1)**  
  We determine how many queries to a black-box policy are needed to lower its cost at fixed quality. Language model routers and cloud schedulers choose actions at changing prices, and the same quality would often cost less if each action were used when cheap. To find this saving, a wrapper around the 
- **[LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation](https://arxiv.org/abs/2612.42984v1)**  
  Asynchronous on-policy distillation removes the straggler waits of training a student model on its own rollouts with teacher feedback, but stale rollouts destabilize reverse-KL learning. Across 60 math runs and 64k-context multi-turn agents using one teacher score per token, we compare keeping the s
- **[Do Embodied In-Context Learners Infer Physics from Demonstrations?](https://arxiv.org/abs/2612.42983v1)**  
  A robot policy that learns in context can use a demonstration in three ways: it can copy the action, infer the physics of the scene from the goal that the action was chosen for, or infer it from the outcome that followed. Because a successful demonstration reaches its goal, all three uses prescribe 
- **[Natural Speech Encodes Early Markers of Cognitive Decline: Evidence from Clinical Conversations](https://arxiv.org/abs/2612.42978v1)**  
  Alzheimer's disease and related dementia (ADRD) remain largely undiagnosed, as early cognitive symptoms are rarely captured by structured clinical data. Natural speech offers a sensitive, non-invasive window into cognitive decline that structured clinical data cannot provide. This study validates co
- **[CORVA: Contract-Orchestrated Visual Agents for Machine Learning Engineering](https://arxiv.org/abs/2612.42961v1)**  
  Machine learning engineering agents automate model development by writing code, running experiments and refining candidate solutions. In visual tasks, this workflow must also preserve record identities, image geometry and evaluator formats as outputs pass between stages. A high validation score does
- **[Machine Learning-Based Damage Probability Assessment of Structures in Wildland-Urban Interface Fires](https://arxiv.org/abs/2612.42960v1)**  
  Wildland-urban interface (WUI) fires pose growing threats to communities, creating a need for reliable estimates of structure-level damage probability to support pre-fire risk assessment and mitigation planning. Few published data-driven studies report both discrimination and probability calibration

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
- **[vixhal-baraiya/microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood)**  
  ★ 139 — The most atomic way to train and inference a GPT in pure, dependency-free Blood
- **[moysesinsan23/clickup-full-bajaren](https://github.com/moysesinsan23/clickup-full-bajaren)**  
  ★ 132 — Connect AI assistants to ClickUp and call API operations through a local MCP server.
- **[Tech-Side-Quest/phantom](https://github.com/Tech-Side-Quest/phantom)**  
  ★ 26 — Control what you hear. An experimental local audio-visual AI system for isolating selected speakers from overlapping conversations. Tech Side Quest EP.005.
- **[Kzggzk/sleep-is-all-you-need](https://github.com/Kzggzk/sleep-is-all-you-need)**  
  ★ 8 — Sleep Is All You Need 睡一觉就够了 — KZG 的大睡理论全书开源：AI 时代的睡眠经济学、想象力主权与生物资本重估。Full open-source book by KZG.
- **[openpol-world/openpol](https://github.com/openpol-world/openpol)**  
  ★ 7 — The digital police that belongs to everyone. We are building the world's greatest AI to fight crime and protect people, in the real world and online. Enter the site ↓
- **[NathanNT/AI-play-clash](https://github.com/NathanNT/AI-play-clash)**  
  ★ 5 — A neural network learns to attack in Clash of Clans: imitation first, then reinforcement learning. Paper and tools to build your own exam.
- **[Seizmann/niuna](https://github.com/Seizmann/niuna)**  
  ★ 5 — An AI code-review bot for GitHub pull requests.
- **[NITISH-027/briefready](https://github.com/NITISH-027/briefready)**  
  ★ 4 — Turns a client message into every decision the project needs, marked Confirmed, Unclear or Missing, with the client's own words behind each line and a question for every gap.
- **[QianMeixia/VRO](https://github.com/QianMeixia/VRO)**  
  ★ 3 — VRO · 灯火研究所｜面向授权源码的 AI 安全研究系统。灯火图持续拓展研究视野，缝线师连接散落的线索。这里分享设计思路和中文介绍视频。
- **[senithkuruvitage/SentiMind-AI](https://github.com/senithkuruvitage/SentiMind-AI)**  
  ★ 3 — A sentiment analysis project exploring machine learning, natural language processing, text preprocessing, and sentiment classification using Python.
