# AI Research Digest — 2026-12-20

## HF Daily Papers (Trending)
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 8 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573)**  
  ⬆ 280 upvotes — Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equire
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 116 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 83 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631)**  
  ⬆ 97 upvotes — Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic si
- **[Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739)**  
  ⬆ 66 upvotes — The success of large-scale pre-training paradigm, exemplified by Large
Language Models (LLMs), has inspired the development of Time Series Foundation
Models (TSFMs). However, their application to financial candlestick (K-line)
data remains limited, often underperforming non-pre-trained architectures
- **[DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220)**  
  ⬆ 17 upvotes — In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other 
- **[INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056)**  
  ⬆ 17 upvotes — Forward latent world models predict how actions change a scene, but recover actions for a desired change only through expensive test-time search. We introduce INTACT (INtent-To-ACTion), an end-to-end JEPA that turns action-labeled, reward-free trajectories into a deployable intent-to-action interfac
- **[OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436)**  
  ⬆ 1 upvotes — Frontier AI models have advanced rapidly, but they still struggle with telecom-specific tasks. We present Open Telco (OTel), an open telecom AI resource with derived datasets for retrieval, reranking, instruction tuning, and safety/abstention, plus 30 full-parameter post-trained baselines across emb
- **[Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780)**  
  ⬆ 10 upvotes — We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-gr

## HF Daily Papers (Today, by Upvotes)
- **[No papers indexed yet for 2026-12-20 (HF submissions can lag up to 14 days behind arXiv)]()**  
  

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[ChronoSync: Recovering Long-Horizon Coupled Dynamics via Cross-Field Synchronization of Decoupled Diffusion Models](https://arxiv.org/abs/2612.30031v1)**  
  Long-horizon prediction of coupled multiphysics PDEs is challenging even when fully coupled trajectories are available for training. We study a harder setting in which the target joint dynamics are unavailable during training and only decoupled conditional trajectories for individual physical fields
- **[Measuring Solution Convergence in AI-Assisted Programming: Author-Controlled Validation and Cross-Context Evidence](https://arxiv.org/abs/2612.30028v1)**  
  Do programmers who use AI assistants submit solutions that are more alike? Programmers reuse templates, so a similarity measure can respond to the author instead of the solution. On an author-controlled validation task, standard measures reach AUCs of 0.515 to 0.625, while a contrastively fine-tuned
- **[Can JPEG Suppress Prompt Backdoors in Medical Vision-Language Classifiers?](https://arxiv.org/abs/2612.30024v1)**  
  Can lossy image compression weaken a backdoor while preserving accuracy on clean medical images? We test 15 combinations of vision-language classifiers and datasets in pathology and chest radiography. We test compression with the Joint Photographic Experts Group standard. We compare a baseline promp
- **[KNIT: Recovering the Passage That Top-k Truncation Cuts](https://arxiv.org/abs/2612.30020v1)**  
  Retrieval-augmented generation (RAG) passes the top k passages of a retrieval pipeline to the LLM that answers. For a multi-hop question, the evidence is complete only when the top k holds every passage of the question's evidence chain. But top-k selection scores each passage on its own, by how well
- **[DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents](https://arxiv.org/abs/2612.30014v1)**  
  The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is dif
- **[VideoTBA: Building Time Budget Awareness into Long-Video Reasoning Agents](https://arxiv.org/abs/2612.30006v1)**  
  Current long video agents ignore how long the user is willing to wait. Given a short time budget, they frequently fail to answer within the budget, and when forced to answer, they are much less accurate. To address this, we introduce time-budgeted long video question answering, a new problem in whic
- **[Restricted Eigenvalues and Max-Norm Bounds for Normal-Score Correlation Matrices](https://arxiv.org/abs/2612.30003v1)**  
  In a $p$-dimensional Gaussian copula model, the latent correlation matrix $Σ$ determines the dependence structure while the marginal distributions remain unspecified. The normal-score, or van der Waerden, correlation matrix $\widehatΣ^{\rm NS}$ is the sample correlation matrix of the standard normal
- **[Quotients Beyond Explicit Group Actions: Learning Variable Equivalence with Local Geometry](https://arxiv.org/abs/2612.30001v1)**  
  Learning equivalence classes removes redundancy by identifying different realizations that represent the same input. Existing group-based equivalence methods accommodate redundant variation through a shared transformation structure, using explicit group actions to define both the equivalence classes
- **[Spectral Perturbation based Active Learning for Tiny Object Detection](https://arxiv.org/abs/2612.29998v1)**  
  Tiny Object Detection (TOD) continues to struggle on standard benchmarks and in practice, this issue is exacerbated by the high cost and labor of annotating tiny targets. Active Learning (AL) can mitigate this labeling burden, but current methods falter in TOD because standard uncertainty metrics in
- **[FIRE: Failure-Informed REcovery Post-Training for Real-Time Visual Combat](https://arxiv.org/abs/2612.29995v1)**  
  Real-time visual combat exposes a mismatch between how human demonstrations are collected and where a learned policy needs supervision. Expert data are typically collected open loop and emphasize successful trajectories, leaving policy-induced failure states underrepresented. As the policy evolves, 

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)**  
  <p>OpenAI measures human oversight in AI research, tracking the decisions Codex makes when designing experiments and how often researchers can identify them.</p>
- **[How we built Intelligent UI in ChatGPT](https://openai.com/index/how-we-built-intelligent-ui)**  
  <p>Learn how OpenAI built Intelligent UI in ChatGPT using a new response format, server-side compiler, client runtime, and platform-native renderers.</p>
- **[Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2)**  
  <p>GPT-Live-1.2 brings full-duplex video to ChatGPT and the OpenAI API. It can see what you share while listening and responding to you in real time.</p>
- **[How a small wealth firm puts ChatGPT, Codex, and dots to work](https://openai.com/business/customer-stories/abundance-wealth-counselors)**  
  <p>Abundance Wealth Counselors leverages AI to automate paperwork, build custom tools, and catch issues before they become problems.</p>
- **[Qodo reviews code 1.5x as fast with 50% fewer tokens](https://openai.com/business/customer-stories/qodo)**  
  <p>GPT-5.6 speeds up reviews and cuts token use compared with GPT-5.5, while GPT-6 raises the share of bug findings users act on by 20%.</p>

## Lab Blog: DeepMind
- **[Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)**  
  
- **[Advancing frontier cyber defense with Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)**  
  
- **[Lyria 4: Evolving music generation into co-production](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)**  
  
- **[How Gemini 4 is helping scientists accelerate their research](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)**  
  
- **[Gemini Decision 2: A frontier decision model](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)**  
  

## Lab Blog: Anthropic (unofficial mirror)
- **[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading-column post-text"><em>By Sam McCandlish, Co-Founder and Responsible Scaling Officer</em> </p><h3
- **[Introducing Claude Conjectures](https://www.anthropic.com/conjectures)**  
  <article class="bg-default"><span hidden=""></span><section class="qft7Yq_root"><div class="qft7Yq_ground theme-black"><div class="CZ6E-a_root"><div class="YRnoRW_root"><div class="YRnoRW_artwork"></div><button class="f9ZZrG_button f9ZZrG_corner-smal
- **[Advancing the Model Hardware Standard with Arm](https://www.anthropic.com/news/model-hardware-standard-arm)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading
- **[Disrupting the use of Claude in a deceptive recruitment operation for Russia’s war in Ukraine](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading
- **[Policy principles for embedding independent evaluators in frontier AI companies](https://www.anthropic.com/news/policy-principles-embedded-evaluators)**  
  <div class=""><article class="EaEYjq_Article"><span hidden=""></span><div class="f4L05W_Bar"><div class="otSNYa_Accordion"><div class="otSNYa_Item"></div></div></div><div class="EaEYjq_ContentWrapper"><div class="PA4F1q_body"><p class="PA4F1q_reading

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
- **[SawhneySatvik/opendive](https://github.com/SawhneySatvik/opendive)**  
  ★ 10 — Your computer agent shouldn't need an expensive model for every click, keystroke or decision.  OpenDive combines deterministic automation, adaptive model routing and independent action verification to
- **[Melitra/melitra-client](https://github.com/Melitra/melitra-client)**  
  ★ 9 — Melitra's client tools. Multiplayer AI at dev time. Melitra Multi brings in expert judgement before code review.
- **[martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation](https://github.com/martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation)**  
  ★ 5 — Vector 707 is a full-stack AI agent for aircraft engine selection. It screens documented Airbus and Boeing engine pairings, compares mission costs and direct CO₂ emissions under illustrative assumptio
- **[Mavic-Pro/full-auto-malware-feed](https://github.com/Mavic-Pro/full-auto-malware-feed)**  
  ★ 4 — Results of an automated malware-analysis pipeline: it finds web pages and videos that distribute executable files, downloads the files and analyses them. Only results are published, never samples.
- **[martian-707/Wind-Tunnel-Time-Saving-LLM-707](https://github.com/martian-707/Wind-Tunnel-Time-Saving-LLM-707)**  
  ★ 3 — LLM-assisted wind tunnel capability assessment and test campaign optimisation. A full-stack engineering application integrating retrieval-augmented generation (RAG), automated facility screening, test
- **[chathuranga-sudusinghe/vora-academic-intelligence-platform](https://github.com/chathuranga-sudusinghe/vora-academic-intelligence-platform)**  
  ★ 2 — An AI-powered academic intelligence platform for student records and success, combining FastAPI, SQL, and a roadmap for Agentic AI, LangGraph, RAG, human-in-the-loop approvals, and AWS deployment.
- **[MaherNedjmou/phD-AI-guide](https://github.com/MaherNedjmou/phD-AI-guide)**  
  ★ 2 — دليل مختصر للتحضير لمسابقة الدكتوراه في الذكاء الاصطناعي ، يغطي الخوارزميات والذكاء الاصطناعي والتعلم الآلي والتعلم العميق، مع موارد تعليمية وامتحانات سابقة.
- **[ALANDVO/beacon-station-144](https://github.com/ALANDVO/beacon-station-144)**  
  ★ 2 — Alan Vo | Work in progress: beacon-station-144
- **[quocthai912/CS221-EnViMedNER](https://github.com/quocthai912/CS221-EnViMedNER)**  
  ★ 2 — Đồ Án Cuối Kỳ Thực Hiện Việc Tái Lập, Đánh Giá Và Mở Rộng Thực Nghiệm Nhận Diện Thực Thể Y Sinh Tiếng Việt Và Xuyên Ngôn Ngữ Anh - Việt (En-ViMedNER) - Môn Xử Lý Ngôn Ngữ Tự Nhiên (CS221) - Trường Đại
- **[A220man/signal-foundry-145](https://github.com/A220man/signal-foundry-145)**  
  ★ 2 — Ryan Vo | Work in progress: signal-foundry-145
