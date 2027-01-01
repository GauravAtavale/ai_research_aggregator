# AI Research Digest — 2026-12-31

## HF Daily Papers (Trending)
- **[MinerU2.5: A Decoupled Vision-Language Model for Efficient
  High-Resolution Document Parsing](https://huggingface.co/papers/2509.22186)**  
  ⬆ 187 upvotes — We introduce MinerU2.5, a 1.2B-parameter document parsing vision-language
model that achieves state-of-the-art recognition accuracy while maintaining
exceptional computational efficiency. Our approach employs a coarse-to-fine,
two-stage parsing strategy that decouples global layout analysis from loc
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 15 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 33 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 85 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Marlin: Recurrent KV Memory for Looped Language Models](https://huggingface.co/papers/2612.39723)**  
  ⬆ 1 upvotes — Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updat
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 130 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[SkyCUA: Towards Real-Time Computer-Use Agents](https://huggingface.co/papers/2612.48821)**  
  ⬆ 51 upvotes — Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First,
- **[MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://huggingface.co/papers/2604.27393)**  
  ⬆ 70 upvotes — Recent progress in multimodal large language models (MLLMs) has brought AI capabilities from static offline data processing to real-time streaming interaction, yet they still remain far from human-level multimodal interaction. The key bottlenecks are no longer modality coverage or latency alone, but
- **[MiniCPM-V 4.5: Cooking Efficient MLLMs via Architecture, Data, and
  Training Recipe](https://huggingface.co/papers/2509.18154)**  
  ⬆ 64 upvotes — Multimodal Large Language Models (MLLMs) are undergoing rapid progress and
represent the frontier of AI development. However, their training and inference
efficiency have emerged as a core bottleneck in making MLLMs more accessible
and scalable. To address the challenges, we present MiniCPM-V 4.5, a
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 179 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent

## HF Daily Papers (Today, by Upvotes)
- **[WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](https://huggingface.co/papers/2612.47164)**  
  ⬆ 108 upvotes — Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0,
- **[Omni Agents' Last Exam](https://huggingface.co/papers/2612.48994)**  
  ⬆ 94 upvotes — While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question a
- **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://huggingface.co/papers/2612.45391)**  
  ⬆ 76 upvotes — Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specif
- **[Learning the dynamics of clinical trajectories during hospitalization](https://huggingface.co/papers/2612.47620)**  
  ⬆ 65 upvotes — Modern healthcare generates vast amounts of heterogeneous clinical data, yet integrating these data into unified patient representations that generalize across clinical tasks remains a fundamental challenge. During hospitalization, this challenge is compounded by the high temporal density and irregu
- **[SkyCUA: Towards Real-Time Computer-Use Agents](https://huggingface.co/papers/2612.48821)**  
  ⬆ 49 upvotes — Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First,
- **[Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use](https://huggingface.co/papers/2612.48633)**  
  ⬆ 43 upvotes — We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, and existing efforts 
- **[PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models](https://huggingface.co/papers/2612.47191)**  
  ⬆ 37 upvotes — Existing unified multimodal models (UMMs) struggle with fine-grained image generation and editing, such as multi-object composition and precise spatial manipulation. This limitation mainly stems from an internal capability disconnect: although the understanding tower exhibits strong visual grounding
- **[VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout](https://huggingface.co/papers/2612.46430)**  
  ⬆ 26 upvotes — Multimodal assistants are evolving toward full-duplex, omni interaction--seeing, listening, and speaking concurrently. Yet large-scale open datasets that capture the continuous alignment between ongoing speech and evolving visual scenes remain scarce. To bridge this gap, we introduce VisualFD, a sca
- **[R-DiT: Recursive Diffusion Transformers](https://huggingface.co/papers/2612.48479)**  
  ⬆ 25 upvotes — Diffusion models have primarily scaled along two axes: increasing the number of model estimations and increasing the capacity of the denoiser. The former exhibits diminishing returns as sampling depth grows, while the latter improves generation at the cost of increasingly large parameter and memory 
- **[Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?](https://huggingface.co/papers/2612.45939)**  
  ⬆ 20 upvotes — Looped Transformers repeatedly apply a shared block of layers per token, which inherently entails parameter reuse. Although recent looped LLMs report higher accuracy alongside shorter Chain-of-Thought (CoT) responses, prior studies do not isolate the effect of parameter reuse, leaving open whether p

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Structure-Guided Generative Diffusion: A Dyson Brownian Motion Approach](https://arxiv.org/abs/2612.50269v1)**  
  Generative diffusion models typically learn the underlying structure of a target distribution from data, even when substantial prior knowledge about that structure is available. Encoding this knowledge directly in the dynamics can constrain the states a sampler visits, even when the learned score is
- **[Cross-modal drifting](https://arxiv.org/abs/2612.50266v1)**  
  Learning a conditional distribution from paired modalities can be challenging when each source observation has only one observed target. For conditional drifting, using that single paired target as the empirical target specifies a point mass rather than the population-conditional. We introduce cross
- **[Distill, Then Backtest: Evaluating Time Series Foundation Models on Years They May Have Seen](https://arxiv.org/abs/2612.50264v1)**  
  A time series foundation model may have seen the years used to evaluate it, yet the short window after its cutoff can give a misleading picture of long-run performance. We learn the model's behavior from its forecasts on that window and on historical contexts read backwards in time. Distill, then ba
- **[CHAT: Automated, constrained and hard-label attacks on tabular models](https://arxiv.org/abs/2612.50258v1)**  
  Evaluating tabular models' adversarial robustness is particularly challenging, as input perturbations must satisfy domain constraints (i.e., semantic relationships between features) to reflect realistic samples. Most existing attacks rely on manually created constraints which are inherently limited.
- **[Bayesian Wavelets: Target-Connected Multiresolution Approximation of Bayesian Networks](https://arxiv.org/abs/2612.50257v1)**  
  A natural question in the approximation of Bayesian networks is which dependencies to retain and which to discard. We study how the structure of the network affects this choice, both in approximating the joint distribution and in predicting a particular variable. In this paper we introduce Bayesian 
- **[A Multiclass Dataset For Coronary Artery Segmentation With Segment-Level Anatomical Labels](https://arxiv.org/abs/2612.50256v1)**  
  Open-access coronary artery segmentation datasets often lack anatomical fidelity, exhibiting lumen discontinuities and missing clinically standardized regional labeling. These characteristics limit their utility for segment-specific reporting and hemodynamic simulations. We present the MACS-18 (Mult
- **[ReCarve: Exact Unlearning When Shards Are Carved from the Data](https://arxiv.org/abs/2612.50250v1)**  
  Machine unlearning removes the influence of specific training records from a model. Exact unlearning requires the result to equal a model retrained from scratch without them. To avoid full retraining, sharded methods such as SISA split the data into shards, train one model per shard, and retrain onl
- **[Gaussian approximation for covariance-mixture posteriors](https://arxiv.org/abs/2612.50244v1)**  
  We study the joint posterior of a regression mean vector under a Gaussian prior with a fixed number of unknown covariance scales. We identify a spectral ratio that determines the accuracy of both posterior moment matching and the Kass--Steffey Gaussian approximation. Its numerator sums squared resid
- **[How Much Is Left to Learn? Predicting Model Accuracy Beyond the Learning Curve](https://arxiv.org/abs/2612.50236v1)**  
  How much would a forecasting model gain from a longer history or more observations per period? We estimate this learning surface from a small labelled pilot. For the population squared bias of ridge regression, we prove a sharp stability exponent for extrapolation. Two such curves can agree to withi
- **[Cache Complete Cone Prefill for Local-Attention Decoders](https://arxiv.org/abs/2612.50232v1)**  
  Prefill processes a prompt before generation begins and contributes directly to the time to first token. In decoders with local attention, part of this work affects neither the next token nor any later one. We propose Cache Complete Cone Prefill (C3P), a training- and calibration-free accelerator fo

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
  ★ 98 — AI learning roadmap with 53,584 resources across 76 skills. Explore AI agents, local LLMs, machine learning and generative AI.
- **[qwestive-dev/Memesis](https://github.com/qwestive-dev/Memesis)**  
  ★ 12 — A robot trying to be funny.
- **[greenoiahmed9-hub/AION-Community](https://github.com/greenoiahmed9-hub/AION-Community)**  
  ★ 6 — AION: local-first autonomous AI workspace. Research, memory, agents, software, original games, creative multimedia, office and digital business. Seeking collaborators; transparent testing and privacy 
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
