# AI Research Digest — 2026-12-23

## HF Daily Papers (Trending)
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 12 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 84 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593)**  
  ⬆ 87 upvotes — Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed pri
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 120 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573)**  
  ⬆ 287 upvotes — Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equire
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 31 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558)**  
  ⬆ 11 upvotes — Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce Action
- **[DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220)**  
  ⬆ 18 upvotes — In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other 
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 185 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631)**  
  ⬆ 97 upvotes — Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic si

## HF Daily Papers (Today, by Upvotes)
- **[WorkX: A Privacy-first and Cost-efficient AI Assistant](https://huggingface.co/papers/2612.36899)**  
  ⬆ 97 upvotes — As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often requir
- **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593)**  
  ⬆ 87 upvotes — Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed pri
- **[Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://huggingface.co/papers/2612.35514)**  
  ⬆ 78 upvotes — We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with phys
- **[AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles](https://huggingface.co/papers/2612.30173)**  
  ⬆ 56 upvotes — Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberati
- **[Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://huggingface.co/papers/2612.37744)**  
  ⬆ 39 upvotes — Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruner
- **[Looping Can Improve LLM Self-Assessment](https://huggingface.co/papers/2612.36998)**  
  ⬆ 36 upvotes — Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to 
- **[BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://huggingface.co/papers/2612.35410)**  
  ⬆ 35 upvotes — Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effects. Existing benchma
- **[AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://huggingface.co/papers/2612.37602)**  
  ⬆ 29 upvotes — We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each 
- **[RwR: Reconstructing High-Resolution Features without Reconstruction Loss](https://huggingface.co/papers/2612.36271)**  
  ⬆ 27 upvotes — Universal feature upsamplers recover high-resolution (HR) features from arbitrary vision foundation models (VFMs), which is done by aggregating low-resolution (LR) features with a predicted kernel. Here, the kernel alone determines how LR features are aggregated, making it a key component in univers
- **[AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning](https://huggingface.co/papers/2612.31345)**  
  ⬆ 21 upvotes — While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effect

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[When Should Gene Semantics Correct Graph-Based Perturbation Predictions?](https://arxiv.org/abs/2612.38866v1)**  
  Single-cell perturbation assays measure gene-expression responses to genetic interventions, but their condition space precludes exhaustive measurement. Prediction can therefore prioritize unmeasured conditions. Gene dependencies are naturally represented as graphs: coexpression and functional relati
- **[Matched Calendar Controls for State-Conditional Conformal Prediction in Periodic Time Series](https://arxiv.org/abs/2612.38862v1)**  
  Forecast errors often vary with time of day, so a learned state can improve prediction intervals simply by encoding the daily cycle. This study tests whether grouping forecasts by learned state yields lower Winkler scores than grouping them into the same number of calendar bins. Experiments compare 
- **[The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860v1)**  
  Language-model systems for chemical synthesis planning typically wrap base models inside specialized chemistry harnesses built around search trees, reaction-template libraries, route retrieval databases and custom repair loops. Under the Bitter Lesson, general setups overtake specialized algorithms 
- **[SymbolicLight V3: Native Activation-Sparse Dual-Path Language Modeling, Gaussian Sparsity Fixed Points, and Cross-Tier Hardware Execution](https://arxiv.org/abs/2612.38845v1)**  
  Activation sparsity speeds up language decoding only when zero inputs are omitted from arithmetic and memory traffic while preserving model quality. SymbolicLight V1 (arXiv:2605.21333) trained at high sparsity but ran slower on dense GPUs, whereas SymbolicLight V2 (arXiv:2609.09772) lowered fixed-ch
- **[The Style-Authorship Trade-off: Stopping Contrastive Content-Robust Authorship learning before style degrades](https://arxiv.org/abs/2612.38836v1)**  
  While contrastive authorship learning teaches effective style representations, there is a misalignment between style and authorship. Prior work frequently points out that models wrongly correlate authorship with topic preference but few look at a degrading style direction. Authorship embeddings have
- **[CONO: Chain of Neural Operators](https://arxiv.org/abs/2612.38825v1)**  
  Neural operators learn the solution operators of partial differential equations (PDEs) from data. Adding layers could reduce underfitting but could also lead to overfitting. Prior work reduces overfitting by sharing weights across layers. However, a PDE is defined by differential operators, which de
- **[OpenProblemBench: Counterexample Benchmarking LLMs on Constructing Refutations for Frontier Mathematical Conjectures](https://arxiv.org/abs/2612.38824v1)**  
  Evaluating large language models (LLMs) on frontier scientific research requires moving beyond known-answer tests without prohibitive specialist review costs. Refuting open mathematical conjectures with counterexamples lets evaluation check specification, admissibility, and violation of the claimed 
- **[Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering](https://arxiv.org/abs/2612.38821v1)**  
  Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content. We introduce Raster-200k, a Chinese-English visually-rendered question-answering benchmark comprising 206,889 quest
- **[Fine-Tuning World Models Without Losing Their Sense of External Forces](https://arxiv.org/abs/2612.38820v1)**  
  World models give gradients for training controllers and learn from a robot's logs what is hard to model by hand, such as wear. Unlike the equations of an analytical model, a world model has no input for an outside force, yet a robot that is led by the hand or carries a load must sense such forces. 
- **[Resilient Human-AI Systems: A Mathematical Framework for Shared Fallback, Resource Allocation, and Correlated Failures](https://arxiv.org/abs/2612.38810v1)**  
  AI can raise output while leaving organizations dependent on shared services and workers with fewer chances to practise essential skills. We ask when trained workers shared across two domains make automation economically viable. We derive the deployment threshold, check it with independent linear pr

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
- **[pixelgood8656/devika](https://github.com/pixelgood8656/devika)**  
  ★ 91 — For developers who want a local AI coding agent, Devika runs on Windows and breaks natural language tasks into steps it plans, writes, and executes on your machine.
- **[marina-kaya2000/litserve](https://github.com/marina-kaya2000/litserve)**  
  ★ 90 — LitServe is a Python serving engine that wraps ML models in FastAPI and handles batching, streaming, and GPU workers behind one endpoint.
- **[coolriversync/mirascope](https://github.com/coolriversync/mirascope)**  
  ★ 89 — Mirascope gives developers a Python toolkit for building LLM applications, with prompt templating and structured response parsing that work the same on Windows and Linux.
- **[akademikecerdasanbuatan/ARTEX-INDONESIA](https://github.com/akademikecerdasanbuatan/ARTEX-INDONESIA)**  
  ★ 18 — Platform pentest berbasis agen AI yang terotorisasi & teregulasi untuk sektor jasa keuangan di Indonesia dan di awasi oleh OJK/BI/BSSN — orchestration, not autonomy; tanpa kode eksploitasi.
- **[panaversity/learn-ai-vs-ai-cybersecurity](https://github.com/panaversity/learn-ai-vs-ai-cybersecurity)**  
  ★ 16 — Hands-on bootcamp: build an AI defender (Sentinel) and a safe autonomous attacker (Raider) to secure a company's whole estate — network, servers, identity, email, cloud and its AI systems. 37 steps, y
- **[Dionyz0z/TagAll](https://github.com/Dionyz0z/TagAll)**  
  ★ 10 — Local AI image tagger, hybrid search engine (tags, OCR & semantic meaning), and smart Booru-style renamer built with native Rust + Tauri v2 and ONNX Runtime (DirectML GPU).
- **[Tech-Side-Quest/phantom](https://github.com/Tech-Side-Quest/phantom)**  
  ★ 7 — Control what you hear. An experimental local audio-visual AI system for isolating selected speakers from overlapping conversations. Tech Side Quest EP.005.
- **[MaherNedjmou/phD-AI-guide](https://github.com/MaherNedjmou/phD-AI-guide)**  
  ★ 5 — دليل للتحضير لمسابقة الدكتوراه في الذكاء الاصطناعي. يغطي الخوارزميات ,الذكاء الاصطناعي, التعلم الآلي والتعلم العميق.
- **[Mavic-Pro/full-auto-malware-feed](https://github.com/Mavic-Pro/full-auto-malware-feed)**  
  ★ 5 — Results of an automated malware-analysis pipeline: it finds web pages and videos that distribute executable files, downloads the files and analyses them. Only results are published, never samples.
- **[HaoyanZhang123/zhanghaoyan-learning-library](https://github.com/HaoyanZhang123/zhanghaoyan-learning-library)**  
  ★ 4 — Eight self-study textbooks on AI, data, biology, engineering and product thinking. 八本 AI／数据／生物／工程／产品方向的自学教材。
