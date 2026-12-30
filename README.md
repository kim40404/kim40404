# Kimsang Silalahi

**Applied AI Engineer** — AI Agents, Developer Tooling & Production MLOps

I build reliable LLM applications, runtime guardrails and evaluation harnesses for coding agents, end-to-end ML pipelines, and programmatic media workflows. Previously **AI Engineer Intern at FlyRank AI**, where I built a search-ranking pipeline over ~79M Google Search rows in DuckDB (lifting Precision@50 from `0.24` to `0.74`) and automated client analysis workflows with Claude (cutting drafting time by >80%). Outside engineering work, I run [**@fable6_**](https://www.tiktok.com/@fable6_), an Indonesian AI engineering channel (860K+ views) produced through a code-rendered 60fps motion pipeline.

[Portfolio](https://kimsilalahi.vercel.app) · [AI Agent Suite Live Demo](https://kimsang-agent-suite.vercel.app) · [LinkedIn](https://www.linkedin.com/in/kimsang-silalahi-3a8b13308) · [Hugging Face](https://huggingface.co/Kimsang766) · [DEV.to](https://dev.to/kimsang766) · [TikTok (@fable6_)](https://www.tiktok.com/@fable6_) · [kimsilalahi@gmail.com](mailto:kimsilalahi@gmail.com)

---

### Open-Source AI Agent Engineering Suite · [Interactive Live Workbench](https://kimsang-agent-suite.vercel.app) · [HF Space](https://huggingface.co/spaces/Kimsang766/ai-agent-engineering-suite) · [Workbench Repo](https://github.com/kim40404/kimsang-agent-suite)

| Tool | Problem Solved & Capabilities | Stack |
| :--- | :--- | :--- |
| [**agentwall**](https://github.com/kim40404/agentwall) · [▶ Video](https://kimsang-agent-suite.vercel.app/#agentwall) · [Live Sim](https://kimsang-agent-suite.vercel.app/#agentwall) | Runtime firewall for AI coding agents & stdio MCP servers; blocks secret exfiltration, dangerous shell commands, and prompt injection before execution. | TypeScript, Python, Shell, MCP |
| [**prove-it**](https://github.com/kim40404/prove-it) · [▶ Video](https://kimsang-agent-suite.vercel.app/#prove-it) · [Live Report](https://kimsang-agent-suite.vercel.app/demos/prove-it-report.html) | Controlled A/B benchmark harness for agent skills, `CLAUDE.md`, and MCP configs on real git history with 95% bootstrap confidence intervals. | TypeScript, Python, Shell, Git |
| [**api-anything**](https://github.com/kim40404/api-anything) · [▶ Video](https://kimsang-agent-suite.vercel.app/#api-anything) · [Live SDKs](https://kimsang-agent-suite.vercel.app/#api-anything) | Turns a 60-second browser session into a live-verified TypeScript SDK, Python SDK, stdio MCP server, and OpenAPI 3.1 spec with zero secrets on disk. | TypeScript, Python, Playwright, MCP |
| [**qa-anything**](https://github.com/kim40404/qa-anything) · [▶ Video](https://kimsang-agent-suite.vercel.app/#qa-anything) · [Live Audit](https://kimsang-agent-suite.vercel.app/demos/qa-report.html) | Autonomous adversarial web crawler & form fuzzer that catches XSS, HTTP 500s, and layout bugs, then generates Playwright regression tests, JUnit XML & SARIF. | TypeScript, Python, Playwright |
| [**remake-anything**](https://github.com/kim40404/remake-anything) · [▶ Video](https://kimsang-agent-suite.vercel.app/#remake-anything) · [Live Score](https://kimsang-agent-suite.vercel.app/demos/remake-score.html) | Deconstructs reference videos into frame-exact Remotion TSX projects and closes the agent refinement loop with 6-axis SSIM & CIELAB perceptual scoring. | TypeScript, Python, FFmpeg, Remotion |

> **Reproducible Empirical Study:** [**claude-skills-security-audit**](https://github.com/kim40404/claude-skills-security-audit) · [**HF Dataset**](https://huggingface.co/datasets/Kimsang766/claude-skills-security-benchmark) · [**Read the Full Breakdown on DEV.to**](https://dev.to/kimsang766/i-audited-25-public-claude-skills-2400-ab-agent-trials-why-static-scanners-vibe-benchmarks-md3) — Open benchmark auditing 25 public `SKILL.md` specifications, 30 runtime exfiltration vectors (`8.6 µs` median latency, `0%` false blocks), and 2,400 Monte Carlo A/B evaluation trials.

---

### Production Applied AI & MLOps Systems

| Project | Focus & Outcome | Stack |
| :--- | :--- | :--- |
| [**CiteReady**](https://github.com/kim40404/CiteReady) · [Live](https://cite-ready.vercel.app) · [API](https://github.com/kim40404/citeready-backend) | Generative Engine Optimization (GEO) & AI search visibility auditor combining technical SEO/JSON-LD analysis with resilient LLM scoring and local model fallback. | FastAPI, Next.js, LiteLLM, Ollama |
| [**flyrank-ml-internship-starter**](https://github.com/kim40404/flyrank-ml-internship-starter) | Runnable search-ranking ML pipeline on anonymized Google Search telemetry, distilled from production ranking work at FlyRank AI. | Python, DuckDB, scikit-learn |
| [**mlops-churn-dicoding**](https://github.com/kim40404/mlops-churn-dicoding) | Customer retention & revenue-at-risk MLOps pipeline with SHAP explainability, containerized inference API, and live monitoring. | XGBoost, MLflow, FastAPI, Docker, Grafana |
| [**BILINGUAL-AGENTIC-DATASET**](https://github.com/kim40404/BILINGUAL-AGENTIC-DATASET) · [HF](https://huggingface.co/datasets/Kimsang766/agentic-ai-instructions-id-en) · [Pipeline](https://github.com/kim40404/id-en-data-pipeline) | 1,182 Indonesian–English agentic instruction pairs covering tool use, MCP orchestration, and error recovery (2.1K+ Hugging Face downloads). | Python, Polars, Ollama |
| [**lolos-pcpm-ai**](https://github.com/kim40404/lolos-pcpm-ai) · [Live](https://lolos-pcpm-ai.vercel.app) | AI assessment & interview simulator orchestrating 4 specialized LLM subsystems with per-user daily token budget controls. | TypeScript, Next.js, Supabase |
| [**wealth-advisor-agents**](https://github.com/kim40404/wealth-advisor-agents) | Framework-free multi-agent wealth advisory workflow with explainable statistical anomaly detection and human-in-the-loop checkpoints. | Python, Multi-Agent, Groq |

---

### Core Stack

- **AI & Agent Systems:** Claude API, Claude Code, Model Context Protocol (MCP), Agent Skills, RAG, LiteLLM, Ollama, Hugging Face
- **Data & MLOps:** Python, DuckDB, Polars, scikit-learn, XGBoost, SHAP, MLflow, Prometheus, Grafana
- **Web & Infrastructure:** TypeScript, Node.js, FastAPI, Next.js, React, PostgreSQL, Supabase, Docker, GitHub Actions
- **Programmatic Media:** Remotion, HyperFrames, Playwright rendering, ffmpeg, ElevenLabs

---

### Background

- **B.Sc. in Computer Science**, Universitas Sumatera Utara — GPA 3.78 / 4.00 (*Cum Laude*, 2021–2025) · Student Mobility at INTI International University, Malaysia
- **Anthropic Academy** — 18/18 courses completed (Claude API, Claude Code, MCP, Agent Skills)
- Based in **Medan, Indonesia** · Open to remote engineering roles worldwide

---

### Work With Me, Cloud APIs & Pro Packs

- **Remote Engineering Roles (Full-Time / Contract):** Applied AI Engineer · AI Agent & MCP Infrastructure · AI Developer Advocate / Creative Technologist
- **Instant Cloud & Pro Offerings:** [Enterprise Agent Firewall & CI Pack ($19 ZIP)](https://ko-fi.com/s/82815aa626) · [RapidAPI Managed Cloud Suite](https://rapidapi.com/KimiSilalahi766/api/ai-agent-security-firewall-and-qa-suite) · [Apify Cloud Actors](https://apify.com/kimsangsilalahi)
- **Fixed-Scope Sprints (48–72h PR Delivery):** [Web QA & Playwright Regression Sprint ($99)](https://ko-fi.com/c/78023106f9) · [Custom Website-to-MCP & Typed SDK Build ($149)](https://ko-fi.com/kimsangsilalahi/commissions?commissionAlias=e1bbfb4625) · [IDR / DANA Checkout](https://kimsang-agent-suite.vercel.app/#pro-checkout)
- **Reach Out & Sponsor:** [kimsilalahi@gmail.com](mailto:kimsilalahi@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kimsang-silalahi-3a8b13308) · [Portfolio](https://kimsilalahi.vercel.app) · [Sponsor on Ko-fi](https://ko-fi.com/kimsangsilalahi)
