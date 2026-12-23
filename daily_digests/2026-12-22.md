# AI Research Digest — 2026-12-22

## HF Daily Papers (Trending)
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 11 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 84 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 118 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573)**  
  ⬆ 286 upvotes — Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equire
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558)**  
  ⬆ 10 upvotes — Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce Action
- **[DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220)**  
  ⬆ 18 upvotes — In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other 
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 185 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631)**  
  ⬆ 97 upvotes — Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic si
- **[Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739)**  
  ⬆ 67 upvotes — The success of large-scale pre-training paradigm, exemplified by Large
Language Models (LLMs), has inspired the development of Time Series Foundation
Models (TSFMs). However, their application to financial candlestick (K-line)
data remains limited, often underperforming non-pre-trained architectures
- **[The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063)**  
  ⬆ 39 upvotes — Mixture-of-experts (MoE) inference on consumer hardware is bounded by weight memory: a 35B-class model is 19.5GB at 4-bit, and sparsity shrinks the compute per token, not the bytes that must be held. Naive offloading to SSD does not help on its own, because layer N+1's experts must be chosen before 

## HF Daily Papers (Today, by Upvotes)
- **[Self-Managing Agent Teams Achieve Collective Intelligence](https://huggingface.co/papers/2612.34628)**  
  ⬆ 182 upvotes — Teams of language model agents promise Collective Intelligence: achieving together what independent agents cannot at the same cost. For a team, intelligence lies as much in organizing the work as in doing it. Yet most multi-agent systems hand the work to the whole team but leave the organizing to a 
- **[CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://huggingface.co/papers/2612.18102)**  
  ⬆ 166 upvotes — LLM agents are increasingly used to audit software repositories, yet benchmarking agentic vulnerability discovery is limited by its data sources: evaluations on known CVEs risk pre-training contamination, and existing synthetic corpora often lack realism. More fundamentally, with inflexible designs 
- **[Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality](https://huggingface.co/papers/2612.33656)**  
  ⬆ 76 upvotes — Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured performance. In a six
- **[Ichnia: From General to Medical Deep Research](https://huggingface.co/papers/2612.34550)**  
  ⬆ 47 upvotes — Deep research agents search iteratively to answer factual questions or synthesize evidence from multiple sources into reports. In medicine, these agents must assess the strength and applicability of evidence and determine when new findings warrant revising scientific understanding or clinical recomm
- **[LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans](https://huggingface.co/papers/2612.34577)**  
  ⬆ 42 upvotes — We present LLScenes, a collection of editable 3D scenes reconstructed from images of real environments. The models reproduce the captured views and provide a starting point for physical simulation. The first release includes 1,000 outdoor scenes from DL3DV and 1,000 indoor scenes from ScanNet++. For
- **[Keep Moving, Robot](https://huggingface.co/papers/2612.35234)**  
  ⬆ 41 upvotes — Vision-language models (VLMs) have emerged as native robot-use agents (RUAs). Given camera views, robot states, and a language instruction, an RUA can directly generate one end-effector (EEF) command per inference. In a typical synchronous loop, the robot observes the effect of each motion and waits
- **[CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://huggingface.co/papers/2612.34071)**  
  ⬆ 37 upvotes — Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a si
- **[SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://huggingface.co/papers/2612.29342)**  
  ⬆ 33 upvotes — While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinder
- **[Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](https://huggingface.co/papers/2612.31362)**  
  ⬆ 32 upvotes — The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling
- **[Intellect-4](https://huggingface.co/papers/2612.35428)**  
  ⬆ 30 upvotes — How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a sing

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Learning Layer-Specific Ternary Thresholds via Hypernetwork Meta-Optimization](https://arxiv.org/abs/2612.36638v1)**  
  Ternary quantization restricts weights to {-1, 0, +1}, achieving up to 16x theoretical memory reduction, but its effectiveness hinges on choosing appropriate thresholds, a choice complicated by the orders-of-magnitude variation in per-layer weight distributions, gradient scales, and activation spars
- **[Discovering Recurring Tasks in Language Model Agent Logs by Clustering Execution Traces](https://arxiv.org/abs/2612.36633v1)**  
  Agents based on large language models can carry out requests across software applications. When similar requests recur, however, the agent may repeatedly plan the same sequence of operations. Previous work has shown that compiling past executions into reusable programs can reduce cost and latency. T
- **[Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus](https://arxiv.org/abs/2612.36631v1)**  
  LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball from low to high, a rise often started by habitual skeptics (users who doubted in earlier events). Compared with the same real users, LLMs given a p
- **[DeltaMap: Learning Node-Level Decisions from Physical Feedback with Selective Tree Search for Technology Mapping](https://arxiv.org/abs/2612.36630v1)**  
  Technology mapping typically relies on synthesis-stage area and delay estimates, which do not consistently predict physical outcomes. Placement and routing provide direct physical feedback, but obtaining it is costly and requires complete mappings, making it difficult to search many coupled cut-cell
- **[Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support](https://arxiv.org/abs/2612.36623v1)**  
  Can better prompts compensate for missing information when managers consult large language models (LLMs) on decisions? Prompting advice has shifted toward context engineering, yet the relative weight of situational information, prompting techniques and model choice remains unclear for decisions with
- **[ROOT: Trajectory-Guided RTL Optimization via Imitation Learning from Synthesis-Selected Rewriting](https://arxiv.org/abs/2612.36620v1)**  
  E-graph-based equality saturation has become a standard approach for RTL optimization by expanding the RTL design space via equivalence-preserving rewrites. However, performance estimation remains challenging, as static cost models are inaccurate while synthesis-based evaluation is expensive. In con
- **[TopTree: Generating 3D Tree Models from Aerial Images](https://arxiv.org/abs/2612.36617v1)**  
  We present TopTree, a method for the approximate 3D reconstruction of trees from a single top-down RGB image of urban and forest scenes. Recon- structing trees from top-down images is difficult and ill-posed because the upper canopy occludes the trunk and main branches, which existing meth- ods firs
- **[Piecewise Bernstein Networks: Scalable, Compatible and Universal Learnable Activations](https://arxiv.org/abs/2612.36615v1)**  
  Learnable activation functions (like Kolmogorov-Arnold networks KAN, Polynomials, and Rational) increase model expressivity by enabling individual neurons to adapt their non-linear shapes to data. However, three critical obstacles prevent them from replacing fixed activations: a lack of scalability 
- **[Malware Family Classification, Temporal Robustness, and Multi-Label Capability Detection on the MABEL Benchmark](https://arxiv.org/abs/2612.36612v1)**  
  We investigate automated malware family classification by applying supervised learning to static features from Windows Portable Executable (PE) binaries. Evaluating over 82,000 samples across 400+ families in the condensed MABEL v2.10 corpus, we address three literature challenges: experimental bias
- **[What Do Named Embedding Scores Measure? A Framework for Validating Their Interpretation in Psychological Measurement](https://arxiv.org/abs/2612.36608v1)**  
  Psychometrics measures people from their responses but usually describes the materials they respond to by experts' codes or word counts. Named scores derived from text embeddings describe each text on many named coordinates, yet the usual evidence, accurate prediction of item difficulty, reproducibi

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra](https://openai.com/index/chatgpt-financial-services-updates)**  
  <p>Explore the new ChatGPT for Financial Services with GPT-6.3 Astra: stronger financial reasoning, improved financial search, company screening tools, and expanded financial data.</p>
- **[An update on OpenAI’s approach to safety cases](https://openai.com/index/openai-safety-cases-update)**  
  <p>OpenAI uses safety cases to decide when to start or pause a training run. We explain how teams assess alignment, containment, and monitoring.</p>
- **[Opening an OpenAI Office in Canada](https://openai.com/index/opening-an-openai-office-in-canada)**  
  <p>OpenAI is opening an office in Toronto and hiring locally. See how Canadian companies use AI to manage inventory and review financial documents.</p>
- **[Introducing OpenAI Voyager](https://openai.com/index/voyager)**  
  <p>OpenAI Voyager is a new program giving companies and researchers access to the next major leaps in AI capabilities to solve longstanding problems and achieve previously impossible results.</p>
- **[GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics)**  
  <p>In two preprints, physicists describe how GPT-Ada helped them model an accelerating universe and move closer to simulating the Standard Model in real time.</p>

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
- **[panaversity/learn-ai-vs-ai-cybersecurity](https://github.com/panaversity/learn-ai-vs-ai-cybersecurity)**  
  ★ 13 — Hands-on bootcamp: build an AI defender (Sentinel) and a safe autonomous attacker (Raider) to secure a company's whole estate — network, servers, identity, email, cloud and its AI systems. 37 steps, y
- **[martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation](https://github.com/martian-707/Full-Stack-Agentic-AI-for-Aircraft-Engine-Selection-and-Performance-Optimisation)**  
  ★ 5 — Vector 707 is a full-stack AI agent for aircraft engine selection. It screens documented Airbus and Boeing engine pairings, compares mission costs and direct CO₂ emissions under illustrative assumptio
- **[HaoyanZhang123/zhanghaoyan-learning-library](https://github.com/HaoyanZhang123/zhanghaoyan-learning-library)**  
  ★ 4 — Eight self-study textbooks on AI, data, biology, engineering and product thinking. 八本 AI／数据／生物／工程／产品方向的自学教材。
- **[MaherNedjmou/phD-AI-guide](https://github.com/MaherNedjmou/phD-AI-guide)**  
  ★ 4 — دليل للتحضير لمسابقة الدكتوراه في الذكاء الاصطناعي. يغطي الخوارزميات ,الذكاء الاصطناعي, التعلم الآلي والتعلم العميق.
- **[Mavic-Pro/full-auto-malware-feed](https://github.com/Mavic-Pro/full-auto-malware-feed)**  
  ★ 4 — Results of an automated malware-analysis pipeline: it finds web pages and videos that distribute executable files, downloads the files and analyses them. Only results are published, never samples.
- **[jjiantong/ElasticKV](https://github.com/jjiantong/ElasticKV)**  
  ★ 3 — [ICLR 2027] Does Execution Require Target KV Fidelity? A Mixed-Fidelity KV Runtime for LLM Serving
- **[martian-707/Wind-Tunnel-Time-Saving-LLM-707](https://github.com/martian-707/Wind-Tunnel-Time-Saving-LLM-707)**  
  ★ 3 — LLM-assisted wind tunnel capability assessment and test campaign optimisation. A full-stack engineering application integrating retrieval-augmented generation (RAG), automated facility screening, test
- **[chathuranga-sudusinghe/vora-academic-intelligence-platform](https://github.com/chathuranga-sudusinghe/vora-academic-intelligence-platform)**  
  ★ 2 — An AI-powered academic intelligence platform for student records and success, combining FastAPI, SQL, and a roadmap for Agentic AI, LangGraph, RAG, human-in-the-loop approvals, and AWS deployment.
- **[A220man/signal-hub-145](https://github.com/A220man/signal-hub-145)**  
  ★ 2 — Ryan Vo | Work in progress: signal-hub-145
- **[EurekaLabHQ/Eureka_Lab_Portfolio](https://github.com/EurekaLabHQ/Eureka_Lab_Portfolio)**  
  ★ 2 — What is Eureka Lab, why does it exist, and what does it want to build?
