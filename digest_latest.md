# AI Research Digest — 2026-12-17

## HF Daily Papers (Trending)
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 124 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631)**  
  ⬆ 95 upvotes — Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic si
- **[DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220)**  
  ⬆ 15 upvotes — In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other 
- **[Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739)**  
  ⬆ 66 upvotes — The success of large-scale pre-training paradigm, exemplified by Large
Language Models (LLMs), has inspired the development of Time Series Foundation
Models (TSFMs). However, their application to financial candlestick (K-line)
data remains limited, often underperforming non-pre-trained architectures
- **[INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056)**  
  ⬆ 16 upvotes — Forward latent world models predict how actions change a scene, but recover actions for a desired change only through expensive test-time search. We introduce INTACT (INtent-To-ACTion), an end-to-end JEPA that turns action-labeled, reward-free trajectories into a deployable intent-to-action interfac
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 83 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436)**  
  ⬆ 1 upvotes — Frontier AI models have advanced rapidly, but they still struggle with telecom-specific tasks. We present Open Telco (OTel), an open telecom AI resource with derived datasets for retrieval, reranking, instruction tuning, and safety/abstention, plus 30 full-parameter post-trained baselines across emb
- **[Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780)**  
  ⬆ 8 upvotes — We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-gr
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 190 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 29 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c

## HF Daily Papers (Today, by Upvotes)
- **[Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI](https://huggingface.co/papers/2612.21936)**  
  ⬆ 192 upvotes — As Embodied AI advances in perception, prediction, and control, safety evaluation becomes increasingly critical before real-world deployment. Yet existing safety evaluations primarily emphasize machine-centric safety, which focuses on robotic motion and physical constraints while overlooking that ph
- **[What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](https://huggingface.co/papers/2612.11568)**  
  ⬆ 98 upvotes — AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the User Attention Predi
- **[Beyond Trial and Error: A Paradigm Shift toward Reliable Omni-Modal Video Generation](https://huggingface.co/papers/2612.25958)**  
  ⬆ 55 upvotes — We introduce PixVerse-Omni, to the best of our knowledge, the world's first video model to natively generate 90-second videos at 2K resolution. A single backbone supports generation and editing from text, images, and multimodal references without task- or modality-based routing to separate specialis
- **[Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation](https://huggingface.co/papers/2612.26075)**  
  ⬆ 42 upvotes — Streaming video understanding (SVU) requires multimodal large language models (MLLMs) to answer queries over an unbounded video stream under a fixed memory budget. While most methods rely on compressing and retrieving historical information, a simple baseline using only recent frames can match these
- **[Pull-Push Vector Quantization: Learning Every Code without Auxiliary Losses](https://huggingface.co/papers/2612.21769)**  
  ⬆ 40 upvotes — Autoregressive (AR) image generators represent images as sequences of discrete tokens produced by a vector-quantized (VQ) tokenizer. Its nearest-code assignment passes no gradient to the codebook, so training requires auxiliary codebook and commitment losses that pull codes and encoder features towa
- **[Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space](https://huggingface.co/papers/2612.23913)**  
  ⬆ 34 upvotes — World-action models (WAMs) couple future forecasting with robotic control, but their reliance on large video generators makes training costly and slows inference with iterative future synthesis. Our key insight is that the latent states that condition the generator of a video world model carry the m
- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709)**  
  ⬆ 34 upvotes — In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it increasingly realistic 
- **[BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization](https://huggingface.co/papers/2611.09218)**  
  ⬆ 28 upvotes — Automated harness optimization improves agents by learning from trajectories and task feedback. Existing offline methods use reference answers to optimize harnesses for reuse on held-out tasks. However, many real-world tasks are open-ended, while long runs expose new difficulties that offline-optimi
- **[What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models](https://huggingface.co/papers/2612.23105)**  
  ⬆ 19 upvotes — In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, 
- **[VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation](https://huggingface.co/papers/2612.26190)**  
  ⬆ 18 upvotes — Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate video annotation usi

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[How Language Structure Shapes Cross-Lingual Model Merging](https://arxiv.org/abs/2612.27812v1)**  
  Weight-space model merging transfers reasoning from English into underrepresented languages without joint retraining, yet succeeds unevenly across languages and architectures. Across 30 languages spanning 15 families and 15 scripts, three dense model families, and two training objectives, we show th
- **[Query-Aware Truncation and Evidence Recall for Long Inputs](https://arxiv.org/abs/2612.27807v1)**  
  When a long input exceeds a model's context window, an overflow policy must decide which text to remove. Long-context evaluations commonly cut out the middle of the prompt, keeping text by position alone. They do not report the cut's evidence recall: how often the kept text still holds the evidence.
- **[Loghub-3.0: A Large-Scale SWE-Aligned Observability Benchmark for Agentic Cloud Systems](https://arxiv.org/abs/2612.27806v1)**  
  Cloud observability and AIOps pipelines are often evaluated on loud faults such as crashes, resource spikes, and packet drops. In agentic cloud systems, services can accept well-formed but unauthorized requests while containers stay healthy and resource usage remains flat. We present Loghub-3.0, an 
- **[Large language models augment human estimates of emotion judgments of body movement but fail to replicate interpretive diversity](https://arxiv.org/abs/2612.27802v1)**  
  Using the most common emotion expression label to describe a body movement can obscure disagreement among observers. Can large language models capture this disagreement by modeling how often observers choose each emotion label? To address this question, we collected 32,399 emotion judgment labels fr
- **[TerriFi: Territory Fields of the Earth](https://arxiv.org/abs/2612.27792v1)**  
  Location encoders map geographic coordinates to representations summarizing local semantic information. However, most use a single network to represent a huge, constantly changing Earth. Fitting this into one model is difficult, and updating it as new data arrives is costly. Moreover, these models r
- **[CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture](https://arxiv.org/abs/2612.27786v1)**  
  Floor-plan generation in architecture has focused largely on single-storey houses and apartments. Language-driven generators built for robot navigation have extended it to multi-storey public buildings, yet a route a robot can traverse is not necessarily one that occupants would accept. Patients may
- **[What Does Topography Tell a Flood Map Downscaling Model? An Empirical Study of Topographic Guidance](https://arxiv.org/abs/2612.27768v1)**  
  Simulating accurate, high-resolution flood maps with hydrodynamic models on fine grids is computationally expensive and time-consuming for large catchments. A cheaper and faster alternative is to simulate the flood on a coarse grid and then apply flood map downscaling, which refines the resulting fl
- **[Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression](https://arxiv.org/abs/2612.27765v1)**  
  Key-value (KV) cache compression is essential for long-context language model inference, yet preserving current attention outputs does not necessarily preserve future attention behavior. In softmax attention, discrepancies in historical partition mass can remain invisible to static compression objec
- **[Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations](https://arxiv.org/abs/2612.27764v1)**  
  Smartwatches provide continuous longitudinal measurements of physiological and behavioral health, creating new opportunities for personalized health monitoring. However, translating an individual's anomalous wearable patterns into interpretable explanations of what may have contributed to those chan
- **[Knowing Why Not to Answer: Evaluating Diagnostic Abstention of Video Agents over Long Egocentric Recordings](https://arxiv.org/abs/2612.27759v1)**  
  Wearable AI glasses continuously record hours of first-person video, enabling personal memory assistants that answer questions about a wearer's past. Because users query their history from fallible memory across recurring daily routines and under limited camera field of view, their questions frequen

## Hacker News
- **[Show HN: Peak, autoresearch for your pull requests](https://peak.unfoldml.com/)**  
  1 points, 0 comments

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Global post-election report](https://openai.com/index/global-post-election-report)**  
  <p>OpenAI reviews how ChatGPT helped voters find reliable information in 2026. The report covers efforts to curb AI misuse and protect election systems.</p>
- **[PerfectTed is making AI everyone’s advantage](https://openai.com/business/customer-stories/perfectted)**  
  <p>Discover how PerfectTed uses ChatGPT, Codex and the OpenAI API to unlock creativity, automate workflows and empower its team to scale a global matcha brand.</p>
- **[How Deutsche Telekom turns conversation into connection](https://openai.com/business/customer-stories/deutsche-telekom-iaw)**  
  <p>Discover how Deutsche Telekom uses OpenAI models and Codex to build real-time AI translation into phone calls, breaking language barriers and accelerating innovation.</p>
- **[How Brex is testing Daybreak to speed up security reviews](https://openai.com/business/customer-stories/brex-daybreak-security-reviews)**  
  <p>Brex is testing Daybreak in application security. Its Head of Trust shares what engineers learned about prioritizing alerts during early reviews.</p>
- **[The judgement bubble](https://openai.com/index/the-judgement-bubble)**  
  <p>Hemanth Asirvatham and Elliott Mokski explore why the cost of taking advice leaves room for human judgement, even with superintelligent AI.</p>

## Lab Blog: DeepMind
- **[Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)**  
  
- **[Advancing frontier cyber defense with Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)**  
  
- **[Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)**  
  
- **[How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)**  
  
- **[Gemini Decision 2: A frontier decision model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)**  
  

## Lab Blog: Anthropic (unofficial mirror)
- **[Introducing Claude Conjectures](https://www.anthropic.com/conjectures)**  
  <article class="bg-default"><span hidden=""></span><section class="qft7Yq_root"><div class="qft7Yq_ground theme-black"><div class="CZ6E-a_root"><div class="YRnoRW_root"><div class="YRnoRW_artwork"></div><button class="f9ZZrG_button f9ZZrG_corner-smal
- **[Advancing the Model Hardware Standard with Arm](https://www.anthropic.com/news/model-hardware-standard-arm)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading
- **[Disrupting the use of Claude in a deceptive recruitment operation for Russia’s war in Ukraine](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading
- **[Policy principles for embedding independent evaluators in frontier AI companies](https://www.anthropic.com/news/policy-principles-embedded-evaluators)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading
- **[Updating the alignment and AI R&D risk assessments from our August Risk Report](https://www.anthropic.com/news/risk-report-updates)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading-column post-text">In August 2026, we published our most recent <a href="https://www.anthropic.co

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
- **[Fine-Tune NVIDIA Nemotron 3.5 Decision with PyTorch](https://developer.nvidia.com/blog/fine-tune-nvidia-nemotron-3-5-decision-with-pytorch/)**  
  <img alt="Globe surrounded by healthcare, communications, shopping, security, and AI network icons." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/nemotron-decision-featur
- **[Flexible Floating Point Precision and Analysis in CCCL](https://developer.nvidia.com/blog/flexible-floating-point-precision-and-analysis-in-cccl/)**  
  <img alt="Green cubes forming a larger cube against a dark purple background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/cccl-floating-point-featured-768x432.png" styl
- **[Ground Agents in Business Context with NVIDIA Auto-Ontology](https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/)**  
  <img alt="Icons for database tables, business definitions, and an ontology graph appear over an animated warehouse scene." class="webfeedsFeaturedVisual wp-post-image" height="338" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/Au
- **[Controlling and Tracing Durable Simulation Agents with OpenShell and NVIDIA NeMo Relay](https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/03/agentic-ai-enterprise-agents-gtc26-press-1920x1080-1-768x432.png" style="display: block; margin-bottom: 5px; clea
- **[Cut Diffusion Model Latency on RTX GPUs with Torch-TensorRT-RTX](https://developer.nvidia.com/blog/cut-diffusion-model-latency-on-rtx-gpus-with-torch-tensorrt-rtx/)**  
  <img alt="NVIDIA RTX workstation, graphics card, and laptop with 3D graphics displayed on their screens." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/torch-tensorrt-rtx-

## GitHub Trending (AI, new repos)
- **[galinabell/world-machine](https://github.com/galinabell/world-machine)**  
  ★ 189 — World Machine is a terrain generation tool used by environment artists and game studios, combining procedural erosion with a node-based workflow for building detailed landscapes on Windows.
- **[dmoliveira/scikit-learn-in-rust](https://github.com/dmoliveira/scikit-learn-in-rust)**  
  ★ 106 — Scikit-learn in Rust 🦀 | A personal, experimental machine learning project for learning by doing. Explore interactive 3D models, Rust notebooks and Python examples on GitHub Pages.
- **[pretty021/FaceLookup.online](https://github.com/pretty021/FaceLookup.online)**  
  ★ 32 — FaceLookup is an AI-powered reverse face search engine that helps users find matching faces and visually similar images across the web using advanced facial recognition technology.
- **[Melitra/melitra-client](https://github.com/Melitra/melitra-client)**  
  ★ 9 — Melitra's client tools. Multiplayer AI at dev time. Melitra Multi brings in expert judgement before code review.
- **[SawhneySatvik/opendive](https://github.com/SawhneySatvik/opendive)**  
  ★ 9 — Your computer agent shouldn't need an expensive model for every click, keystroke or decision.  OpenDive combines deterministic automation, adaptive model routing and independent action verification to
- **[HimanshuMohanty-Git24/Ethosutra](https://github.com/HimanshuMohanty-Git24/Ethosutra)**  
  ★ 8 — An open-source artificial life experiment exploring philosophy, intelligence, chance, and the emergence of civilizations across generations.
- **[okyssta/opendive](https://github.com/okyssta/opendive)**  
  ★ 7 — Open-source Skydive-style computer-use agent — talk or type, it drives your desktop in real time. 50+ providers, local models, windowed app, MCP.
- **[Bytgon/bytgon](https://github.com/Bytgon/bytgon)**  
  ★ 5 — Bytgon — your own AI agent, self-hosted and open source 100% Free.
- **[TEKAweb/TEKA-BRAIN](https://github.com/TEKAweb/TEKA-BRAIN)**  
  ★ 4 — TEKA BRAIN (TEK01) 
- **[dev17-arch/admissions-predictor-skill](https://github.com/dev17-arch/admissions-predictor-skill)**  
  ★ 3 — Claude skill that predicts university admission chances: reach/match/safety, Harvard-style ratings, gap analysis.
