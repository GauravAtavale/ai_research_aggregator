# AI Research Digest — 2026-11-29

## HF Daily Papers (Trending)
- **[PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018)**  
  ⬆ 22 upvotes — Synthesizing unstructured research materials into manuscripts is an essential yet under-explored challenge in AI-driven scientific discovery. Existing autonomous writers are rigidly coupled to specific experimental pipelines, and produce superficial literature reviews. We introduce PaperOrchestra, a
- **[Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224)**  
  ⬆ 74 upvotes — LLM agents' capabilities depend not only on their underlying models but also on their execution harnesses. Recursive self-improvement (RSI) offers a promising approach to automatically evolve these harnesses. However, deploying RSI in open-world settings still faces two critical challenges. First, o
- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138)**  
  ⬆ 169 upvotes — Significant progress has been made in automated problem-solving using
societies of agents powered by large language models (LLMs). In finance,
efforts have largely focused on single-agent systems handling specific tasks or
multi-agent frameworks independently gathering data. However, the multi-agent
- **[InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790)**  
  ⬆ 171 upvotes — Recent code large language models have achieved remarkable progress on general programming tasks. Nevertheless, their performance degrades significantly in industrial scenarios that require reasoning about hardware semantics, specialized language constructs, and strict resource constraints. To addre
- **[Efficient Memory Management for Large Language Model Serving with
  PagedAttention](https://huggingface.co/papers/2309.06180)**  
  ⬆ 78 upvotes — High throughput serving of large language models (LLMs) requires batching
sufficiently many requests at a time. However, existing systems struggle
because the key-value cache (KV cache) memory for each request is huge and
grows and shrinks dynamically. When managed inefficiently, this memory can be

- **[Unlimited OCR Works](https://huggingface.co/papers/2606.23050)**  
  ⬆ 113 upvotes — Recently, end-to-end OCR models, exemplified by DeepSeek OCR, have once again thrust OCR into the spotlight. A widely held view is that employing a large language model (LLM) as the decoder allows the model to leverage the prior distribution of language, leading to improved OCR performance. However,
- **[OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://huggingface.co/papers/2611.34232)**  
  ⬆ 118 upvotes — Computer-using agents are increasingly expected to complete realistic user goals rather than isolated GUI actions. However, existing benchmarks typically isolate web, mobile, or desktop environments, leaving it unclear whether a single generalist agent can execute long-horizon workflows that span mu
- **[vMFCoOp: Towards Equilibrium on a Unified Hyperspherical Manifold for Prompting Biomedical VLMs](https://huggingface.co/papers/2511.09540)**  
  ⬆ 1 upvotes — Recent advances in context optimization (CoOp) guided by large language model (LLM)-distilled medical semantic priors offer a scalable alternative to manual prompt engineering and full fine-tuning for adapting biomedical CLIP-based vision-language models (VLMs). However, prompt learning in this cont
- **[OpenDevin: An Open Platform for AI Software Developers as Generalist
  Agents](https://huggingface.co/papers/2407.16741)**  
  ⬆ 87 upvotes — Software is one of the most powerful tools that we humans have at our
disposal; it allows a skilled programmer to interact with the world in complex
and profound ways. At the same time, thanks to improvements in large language
models (LLMs), there has also been a rapid development in AI agents that

- **[ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042)**  
  ⬆ 158 upvotes — This report describes ARIS (Auto-Research-in-sleep), an open-source research harness for autonomous research, including its architecture, assurance mechanisms, and early deployment experience. The performance of agent systems built on LLMs depends on both the model weights and the harness around the

## HF Daily Papers (Today, by Upvotes)
- **[No papers indexed yet for 2026-11-29 (HF submissions can lag up to 14 days behind arXiv)]()**  
  

## arXiv (cs.AI/cs.LG/cs.CL, recent)
- **[Codec training with implicit bandwidth extension for high fidelity speech synthesis](https://arxiv.org/abs/2611.36094v1)**  
  Many modern state-of-the-art speech synthesis systems are based on two independently-trained components: 1) a neural codec, 2) an LLM-like model which predicts codec codes given the text to be generated. Whilst effective on lower fidelity speech, to achieve highly natural high fidelity speech we nee
- **[TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models](https://arxiv.org/abs/2611.36091v1)**  
  TTS-synthesized speech has become a common source of supervision for fine-tuning speech language models. However, this kind of TTS-synthetic SFT treats TTS models only as offline teachers and provides no feedback on the student's online generation, leaving the student's on-policy acoustic errors suc
- **[Latent Class Concept Bottleneck Models](https://arxiv.org/abs/2611.36090v1)**  
  Concept bottleneck models (CBMs) are interpretable image models that predict a target through a layer of human-understandable concepts. Because the prediction depends on the input only through these concepts, a user can correct mispredicted concepts at test time and thereby change the prediction. St
- **[The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks](https://arxiv.org/abs/2611.36079v1)**  
  Training-data backdoors make multivariate time-series forecasters produce attacker-chosen futures whenever the input contains a trigger, while preserving ordinary forecasting accuracy. Existing defences assume clean reference data, class labels, attack knowledge, or a trained model, none of which a 
- **[From Source Bias to Target Evidence: Progressive Context Refinement for Vision-Language Models](https://arxiv.org/abs/2611.36077v1)**  
  Large Vision-Language Models (LVLMs) have demonstrated strong reasoning capabilities through In-Context Learning (ICL), performing novel tasks via few-shot demonstrations without parameter updates. However, the success of current ICL heavily relies on the independent and identically distributed (IID
- **[RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction](https://arxiv.org/abs/2611.36076v1)**  
  Maintaining manufacturing machines is costly and hard to schedule: operators must reserve a maintenance window, procure replacement parts, and decide which machine to service first. Data-driven remaining-useful-life (RUL) estimation predicts when a machine will fail and enables planning ahead, yet i
- **[Improved Regret in Adversarial MDPs via Model-Free Self-Normalized Policy Optimization](https://arxiv.org/abs/2611.36067v1)**  
  We study episodic adversarial Markov decision processes (AMDPs) with unknown transitions and bandit feedback. For tabular AMDPs with $S$ states, $A$ actions, horizon $H$ and $K$ episodes, a regret bound with the optimal $\sqrt S$ dependence was obtained only very recently, by an algorithm that uses 
- **[pyconformal: Exact and Fast Conformal Prediction for Tabular Data and Time Series](https://arxiv.org/abs/2611.36063v1)**  
  Conformal prediction is used for its guarantee: if calibration and test data are exchangeable, a 90% split-conformal interval covers at least 90% of the time, for any model and any calibration size. That guarantee belongs to an exact procedure, and software loses it through small choices. We audited
- **[Simplicity is Enough: ReAct Agents for Prompt Optimization](https://arxiv.org/abs/2611.36061v1)**  
  Prompt optimization has recently been approached with increasingly specialized search procedures and evolutionary frameworks. In this work, we ask whether such complexity is necessary to achieve competitive performance. We introduce ReAPO (ReAct Agents for Prompt Optimization), a lightweight framewo
- **[CORE: Cayley-Parameterized Rotating Embeddings for Object Discovery](https://arxiv.org/abs/2611.36056v1)**  
  Inspired by the brain's use of neural synchrony for object binding, synchrony-based neural networks provide a promising framework for Object-Centric Learning (OCL). Recent architectures such as Rotating Features (RF) extend synchrony-based representations beyond 2D complex-valued activations by mode

## Reddit
- **[[Reddit fetch failed: 403 Client Error: Blocked for url: https://www.reddit.com/r/MachineLearning/top.json?limit=10&t=day]]()**  
  

## Lab Blog: OpenAI
- **[GPT-6 models demonstrate intrinsic protein-design capabilities](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)**  
  GPT-6 models design protein structures and sequences using reasoning and code. Lab tests found evidence of binding across five targets.
- **[Searching for distant planets with Astra](https://openai.com/index/searching-for-distant-planets-with-astra)**  
  See how two amateur astronomers used Codex and Astra to find potential exoplanets in public data from NASA’s Kepler and TESS space telescopes.
- **[How Intentful uses dots to make more time for growth](https://openai.com/business/customer-stories/intentful-dots)**  
  Marina Petrova’s dot Aria helps research websites and build proposals, while proactively flagging messages and resolving issues.
- **[How iFood scales coding agents across 15,000 repositories](https://openai.com/business/customer-stories/ifood)**  
  
- **[Clay helps sales teams win with Codex and ChatGPT](https://openai.com/business/customer-stories/clay-plugins-openai)**  
  ChatGPT and Codex integrations help Clay’s users research deals and turn data into go-to-market plays, with GPT-6 models handling the reasoning.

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
- **[Come for the Games, Stay for the Community With GeForce NOW](https://blogs.nvidia.com/blog/geforce-now-thursday-community-war-thunder-reward/)**  
  Good games bring people together. This GFN Thursday, GeForce NOW is celebrating the members, creators and community moderators who turn every session into something worth sharing. From friendships formed in online lobbies to new worlds explored on ev
- **[Merry Making: Play, Build and Create With NVIDIA Technologies This Holiday Season](https://blogs.nvidia.com/blog/nvidia-technologies-holidays-2026/)**  
  The elves don’t have to be the only ones busy in the workshop this holiday season. With the lights twinkling and the gift wrap out, it’s the perfect time to give someone — or yourself — a spark to take a hobby to the next level. For some, that means 
- **[NVIDIA and Microsoft Expand Accelerated Computing From Azure to Windows PCs](https://blogs.nvidia.com/blog/microsoft-ignite-accelerated-computing-azure-windows-pcs/)**  
  NVIDIA and Microsoft are extending their full-stack collaboration to help organizations build, customize and deploy intelligent applications — from next-generation infrastructure on Azure to industrial systems and Windows PCs. At Microsoft Ignite, th
- **[Into the Omniverse: How Developers Turn Ideas Into Simulations With Frontier AI Agents](https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/)**  
  Turning a simulation idea into a working application means assembling assets, connecting physics and rendering, and checking that the scene behaves as intended. Developers are combining frontier AI models with NVIDIA Omniverse libraries to help carry
- **[Season’s Streamings and Savings: Black Friday Deals Come to GeForce NOW](https://blogs.nvidia.com/blog/geforce-now-thursday-black-friday-2026/)**  
  GeForce NOW is kicking off Black Friday with more reasons to make time for gaming. Six-month memberships are back for a limited time. Save 30% on the first six-month term of a Performance or Ultimate membership. Big gaming plans, smaller price tag.  

## Lab Blog: NVIDIA Technical Blog
- **[How to Optimize NVFP4 Attention on NVIDIA RTX Blackwell Through Register Recycling](https://developer.nvidia.com/blog/how-to-optimize-nvfp4-attention-on-nvidia-rtx-blackwell-through-register-recycling/)**  
  <img alt="Decorative image." class="webfeedsFeaturedVisual wp-post-image" height="431" src="https://developer-blogs.nvidia.com/wp-content/uploads/2025/10/floating-cubes-768x431.png" style="display: block; margin-bottom: 5px; clear: both;" title="floa
- **[How to Run NVIDIA Cosmos 3 on Local AI Devices Using Hugging Face Diffusers](https://developer.nvidia.com/blog/how-to-run-nvidia-cosmos-3-on-local-ai-devices-using-hugging-face-diffusers/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/ai-model-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="ai-model" width="768" />Run
- **[Prepare Market Data for Forecasting with NVIDIA Megatron Core](https://developer.nvidia.com/blog/prepare-market-data-for-forecasting-with-nvidia-megatron-core/)**  
  <img alt="Illustration of stacked neural-network layers above four GPU chips on a purple grid background." class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/megatron-market-fo
- **[What’s New for Game Developers: AI Animation and RTX Tools](https://developer.nvidia.com/blog/whats-new-for-game-developers-ai-animation-and-rtx-tools/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/Featured-War-Thunder-DLSS-5-on-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="Featu
- **[Q&amp;A: How Everstone Brings Where Winds Meet to Life with NVIDIA DLSS 5](https://developer.nvidia.com/blog/qa-how-everstone-brings-where-winds-meet-to-life-with-nvidia-dlss-5/)**  
  <img alt="" class="webfeedsFeaturedVisual wp-post-image" height="432" src="https://developer-blogs.nvidia.com/wp-content/uploads/2026/11/image4-11-768x432.jpg" style="display: block; margin-bottom: 5px; clear: both;" title="image4" width="768" />Wher

## GitHub Trending (AI, new repos)
- **[Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows)**  
  ★ 1217 — Free AI image upscaler and photo denoiser for Windows powered by Vulkan GPU acceleration and ncnn neural networks.
- **[mvplab-ai/agentdream](https://github.com/mvplab-ai/agentdream)**  
  ★ 26 — Open-source 'dreaming' for any AI agent: sleep-time memory consolidation that merges duplicates, fixes stale or wrong notes with transcript evidence, and surfaces insights. Any model, local-first.
- **[zhou2040321-prog/free-ai-api](https://github.com/zhou2040321-prog/free-ai-api)**  
  ★ 19 — Free AI API | 公益AI开发者测试平台 | 每日不限量 | 无充值入口
- **[R3DRUN3/reconai](https://github.com/R3DRUN3/reconai)**  
  ★ 13 — AI that knocks on your own front door 🛰️
- **[4ditya-sharma/job-radar](https://github.com/4ditya-sharma/job-radar)**  
  ★ 11 — Internships & fresher tech roles in India + remote, updated every morning
- **[fluyeporlaweb/ai-agent-tools](https://github.com/fluyeporlaweb/ai-agent-tools)**  
  ★ 7 — Curated directory of open-source AI tools for marketing and agents: MCP servers, skills, SDKs and workflows for Claude, Cursor, Windsurf and any MCP-compatible agent. Maintained by fluyeporlaweb.
- **[Albatany/ship-skill](https://github.com/Albatany/ship-skill)**  
  ★ 6 — Ship your agent skill to GitHub in one command: checked against the spec, flagged for the agents that will ignore parts of it, with the README, install steps and zip done for you.
- **[BlankEngineers/Clyffe](https://github.com/BlankEngineers/Clyffe)**  
  ★ 5 — Clyffe (ARC-LB-01) — Native LittleBit-2 Language Model trained from random initialization by Blank Engineers (ARC III Ecosystem).
- **[Cairn-Foundry/atlas](https://github.com/Cairn-Foundry/atlas)**  
  ★ 5 — A factory of Claude Code agents, supervised by an orchestrating AI and steered by you.
- **[pathbit/AgentModelKit](https://github.com/pathbit/AgentModelKit)**  
  ★ 4 — Repositório que configura provedores de modelos de IA nas ferramentas utilizadas em dispositivos locais e remotos.
