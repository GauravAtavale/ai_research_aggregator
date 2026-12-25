# AI Research Digest — 2026-12-24

## HF Daily Papers (Trending)
- **[GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687)**  
  ⬆ 13 upvotes — Parametric models of the human head are essential tools traditionally used in computer vision and graphics for animation, rendering, and reconstruction. More recently, they serve as crucial conditioning signals within generative large vision models, allowing for tight spatial control of generated im
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 83 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593)**  
  ⬆ 92 upvotes — Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed pri
- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)**  
  ⬆ 120 upvotes — The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool sui
- **[Nanolize Code with Agents](https://huggingface.co/papers/2612.10354)**  
  ⬆ 30 upvotes — Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply c
- **[360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573)**  
  ⬆ 289 upvotes — Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equire
- **[ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558)**  
  ⬆ 12 upvotes — Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce Action
- **[DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220)**  
  ⬆ 18 upvotes — In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other 
- **[Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429)**  
  ⬆ 185 upvotes — We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual reference
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 177 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent

## HF Daily Papers (Today, by Upvotes)
- **[WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://huggingface.co/papers/2612.39766)**  
  ⬆ 201 upvotes — Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that matches its appearance
- **[Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://huggingface.co/papers/2612.37536)**  
  ⬆ 195 upvotes — Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-W
- **[Parallelizing Flows for One-Pass Action Generation](https://huggingface.co/papers/2612.37079)**  
  ⬆ 93 upvotes — Flow-based robot policies generate high-quality actions, yet iterative denoising bottlenecks their closed-loop responsiveness. Existing methods accelerate generation by reducing computation, sacrificing either generality or quality. We instead scale test-time computation within a single forward pass
- **[Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning](https://huggingface.co/papers/2612.32044)**  
  ⬆ 63 upvotes — Multimodal Large Language Models (MLLMs) trained on sequential tasks suffer from catastrophic forgetting. We study this problem in LoRA-based multimodal continual instruction tuning. By analyzing the diagonal Fisher information of LoRA parameters, we find that forgetting is amplified not merely by s
- **[Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://huggingface.co/papers/2612.39625)**  
  ⬆ 54 upvotes — As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regress
- **[EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works](https://huggingface.co/papers/2612.34004)**  
  ⬆ 38 upvotes — Scalable pretraining and self-improvement of foundation models are promising approaches to embodied generalization, but current benchmarks rely on abundant task-specific fine-tuning that may mask or even harm generalization. In this work, we decompose embodied generalization into 10 controlled dimen
- **[Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation](https://huggingface.co/papers/2612.37032)**  
  ⬆ 32 upvotes — Human egocentric video captures dexterous manipulation at scale. Robots learning from it need supervision for hand-object approach, contact onset, and changes in tactile response during contact. Touch-AoE unifies this supervision using measured geometry and touch. We define the Ego Hand Interface (E
- **[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://huggingface.co/papers/2612.38306)**  
  ⬆ 31 upvotes — Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it ships. A robot's world 
- **[LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation](https://huggingface.co/papers/2612.34691)**  
  ⬆ 31 upvotes — Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous
- **[Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization](https://huggingface.co/papers/2612.36232)**  
  ⬆ 26 upvotes — Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We prese

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Dual-Interaction Wave Dynamics: Phase-Coherent Interference and Dissipative Integration in Computational Wave Systems](https://arxiv.org/abs/2612.40287v1)**  
  Simulating driven-dissipative wave systems and modeling asynchronous continuous-time sequences share a core computational challenge. Both tasks must preserve phase-coherent relational interactions across distributed modes. At the same time, they must integrate external forcing across irregular tempo
- **[Improving Attacks on Agents with Adversarial Decision Support](https://arxiv.org/abs/2612.40277v1)**  
  LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a red team attacker must coordinate advers
- **[The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization](https://arxiv.org/abs/2612.40275v1)**  
  Quadratic models have explained many phenomena in deep learning optimization, motivating us to exploit quadratic theory to design better optimization algorithms. Surprisingly, several natural prescriptions derived from quadratic intuition fail to deliver their expected benefits in LLM pretraining. T
- **[Gap-Agnostic Ground-State Preparation via Quantum Bandits](https://arxiv.org/abs/2612.40272v1)**  
  Preparing the ground state of a Hamiltonian is a central task in quantum computation. Existing near-optimal algorithms assume both a known lower bound on the spectral gap and access to an initial state with guaranteed ground-state overlap. We give ground-state preparation algorithms that require nei
- **[Certified Robustness for Deep Reinforcement Learning: A Survey](https://arxiv.org/abs/2612.40271v1)**  
  Deep Reinforcement Learning (DRL) plays a crucial role in Artificial Intelligence (AI) and has made remarkable advances in solving sequential decision-making problems. Robustness is essential for DRL agents in defending against environmental or adversarial noise that causes misleading signals. Certi
- **[TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](https://arxiv.org/abs/2612.40269v1)**  
  Training reliable tool-using agents requires interaction data that reflects realistic user behavior, executable actions, and verifiable outcomes. Synthesizing such data is challenging because task feasibility depends on environment state and domain policies, while successful completion alone does no
- **[From Netlist to Schematic: A CDK with AI Reasoning and AI-Native Tools](https://arxiv.org/abs/2612.40264v1)**  
  A netlist specifies which terminals connect, but leaves the drawing to the engineer. GUARD is a circuit design kit (CDK) [1] that turns analog netlists into verified schematics. A deterministic engine places devices, routes wires, and reconstructs connectivity from the drawing. When several layouts 
- **[Learning Optimal Transfer Paths for Gradual Domain Adaptation via Reinforcement Learning](https://arxiv.org/abs/2612.40257v1)**  
  Selecting an optimal transfer path, defined by which intermediate domains to visit and in what order, is crucial yet underexplored in Gradual Domain Adaptation (GDA), as it strongly influences stability, efficiency, and final accuracy. Prior works typically fix both the number and the ordering of do
- **[Closing the Quantization Gap at Runtime: Online Error Compensation and Dynamic Precision for MoE Speculative Decoding](https://arxiv.org/abs/2612.40254v1)**  
  Quantized self-speculative decoding accelerates Mixture-of-Experts (MoE) language models by drafting with low-bit routed experts and verifying in parallel with full-precision weights, yet low-bit quantization sharply degrades mean accepted length $E[τ]$. Through a layer- and component-level diagnost
- **[InteractionGym: Closed-Loop Simulation for Real-Time Omni Agents](https://arxiv.org/abs/2612.40251v1)**  
  A real-time omni agent can listen, speak, watch a changing scene and act on it while a user is still talking. Its actions change what the user sees and what the user says next. We present IG, a closed-loop simulator that puts these events on a shared virtual clock. A small kernel delivers timestampe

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
  ★ 226 — For developers who want a local AI coding agent, Devika runs on Windows and breaks natural language tasks into steps it plans, writes, and executes on your machine.
- **[coolriversync/mirascope](https://github.com/coolriversync/mirascope)**  
  ★ 222 — Mirascope gives developers a Python toolkit for building LLM applications, with prompt templating and structured response parsing that work the same on Windows and Linux.
- **[marina-kaya2000/litserve](https://github.com/marina-kaya2000/litserve)**  
  ★ 215 — LitServe is a Python serving engine that wraps ML models in FastAPI and handles batching, streaming, and GPU workers behind one endpoint.
- **[vixhal-baraiya/microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood)**  
  ★ 71 — The most atomic way to train and inference a GPT in pure, dependency-free Blood
- **[panaversity/learn-ai-vs-ai-cybersecurity](https://github.com/panaversity/learn-ai-vs-ai-cybersecurity)**  
  ★ 19 — Hands-on bootcamp: build an AI defender (Sentinel) and a safe autonomous attacker (Raider) to secure a company's whole estate — network, servers, identity, email, cloud and its AI systems. 37 steps, y
- **[Tech-Side-Quest/phantom](https://github.com/Tech-Side-Quest/phantom)**  
  ★ 19 — Control what you hear. An experimental local audio-visual AI system for isolating selected speakers from overlapping conversations. Tech Side Quest EP.005.
- **[Dionyz0z/TagAll](https://github.com/Dionyz0z/TagAll)**  
  ★ 10 — Local AI image tagger, hybrid search engine (tags, OCR & semantic meaning), and smart Booru-style renamer built with native Rust + Tauri v2 and ONNX Runtime (DirectML GPU).
- **[MaherNedjmou/phD-AI-guide](https://github.com/MaherNedjmou/phD-AI-guide)**  
  ★ 5 — دليل للتحضير لمسابقة الدكتوراه في الذكاء الاصطناعي. يغطي الخوارزميات ,الذكاء الاصطناعي, التعلم الآلي والتعلم العميق.
- **[HaoyanZhang123/zhanghaoyan-learning-library](https://github.com/HaoyanZhang123/zhanghaoyan-learning-library)**  
  ★ 4 — Eight self-study textbooks on AI, data, biology, engineering and product thinking. 八本 AI／数据／生物／工程／产品方向的自学教材。
- **[getfreecg/freeCG](https://github.com/getfreecg/freeCG)**  
  ★ 4 — A map of your code for coding agents. Local, fast and checked against real compilers. MCP server and CLI in Rust, with an optional team server.
