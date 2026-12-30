# Kimsang Silalahi

**Applied AI Engineer** — AI Agents, Developer Tooling & Production MLOps

I build reliable LLM applications, runtime guardrails and evaluation harnesses for coding agents, end-to-end ML pipelines, and programmatic media workflows. Previously **AI Engineer Intern at FlyRank AI**, where I built a search-ranking pipeline over ~79M Google Search rows in DuckDB (lifting Precision@50 from `0.24` to `0.74`) and automated client analysis workflows with Claude (cutting drafting time by >80%). Outside engineering work, I run [**@fable6_**](https://www.tiktok.com/@fable6_), an Indonesian AI engineering channel (860K+ views) produced through a code-rendered 60fps motion pipeline.

[Portfolio](https://kimsilalahi.vercel.app) · [AI Agent Suite](https://kimsang-agent-suite.vercel.app) · [YouTube](https://www.youtube.com/@Kimsang_Silalahi) · [Google Scholar](https://scholar.google.com/citations?user=LfX4-5QAAAAJ) · [npm](https://www.npmjs.com/~kimsang766) · [PyPI](https://pypi.org/user/kim766/) · [Hugging Face](https://huggingface.co/Kimsang766) · [Kaggle](https://www.kaggle.com/kimsangsilalahi) · [Contra Services](https://contra.com/kimsang_silalahi_akl5uz44/services) · [Peerlist](https://peerlist.io/kimsilalahi) · [DEV.to](https://dev.to/kimsang766) · [Medium](https://medium.com/@kimsilalahi) · [Credly](https://www.credly.com/users/kimsang-silalahi) · [LinkedIn](https://www.linkedin.com/in/kimsang-silalahi-3a8b13308) · [kimsilalahi@gmail.com](mailto:kimsilalahi@gmail.com)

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
| [**CiteReady**](https://github.com/kim40404/CiteReady) · [Live](https://cite-ready.vercel.app) · [Book GEO Audit ($200)](https://contra.com/s/YPvZeYvv-ai-search-and-geo-audit-llmstxt-json-ld-and-citation-score) | Generative Engine Optimization (GEO) & AI search visibility auditor combining technical SEO/JSON-LD analysis with proprietary multi-engine LLM citation scoring. | FastAPI, Next.js, LiteLLM, Ollama |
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

### Open-Core Cloud, Turnkey Systems & Fixed-Scope Services

| Tier | Best For | What You Get (Beyond the Free Local CLI) | Access |
| :--- | :--- | :--- | :--- |
| **Community CLI (MIT)** | Individual devs testing locally | Single-machine CLI & `stdio` MCP; you manage local Node, Chromium, FFmpeg & infrastructure. | `npx` / GitHub Repos above |
| **Managed Cloud API & Actors** | Teams, CI pipelines & Zapier/n8n/Make | Zero local Chromium/FFmpeg install, serverless cloud RAM, scheduled cron runs, webhooks & hosted REST SLA. | [RapidAPI ($0–$49/mo)](https://rapidapi.com/KimiSilalahi766/api/ai-agent-security-firewall-and-qa-suite) · [Apify Store](https://apify.com/kimsangsilalahi) |
| **Content OS (White-Label System)** | Creators, startups & agencies | Proprietary private-repo **1 Idea → 10 Platforms** AI content factory + 60fps `-14 LUFS` kinetic motion studio + Telegram 1-tap approval + Playbook PDF & Prompt Pack. | [Gumroad ($39 USD)](https://silalahi77.gumroad.com/l/content-os) · [Mayar.id (Rp 500K)](https://kimsang-silalahi.myr.id/catalog/content-os-pabrik-konten-ai-otomatis-1-ide-10-platform-mesin-video-motion-60fps) |
| **Done-For-You Engineering (Contra)** | Startups & engineering leaders | **[Custom MCP + AgentWall Guardrails ($750)](https://contra.com/s/UOQPPc6r-custom-mcp-server-and-sub-millisecond-agent-security-guardrail)** · **[60fps Code-Rendered Launch Film ($450)](https://contra.com/s/r7bOWqFl-60fps-code-rendered-saa-s-and-ai-product-launch-video)** · **[AI Search & GEO Audit ($200)](https://contra.com/s/YPvZeYvv-ai-search-and-geo-audit-llmstxt-json-ld-and-citation-score)** | [Hire on Contra (0% Fee)](https://contra.com/kimsang_silalahi_akl5uz44/services) |

- **Remote Engineering Roles (Full-Time / Contract):** Applied AI Engineer · AI Agent & MCP Infrastructure · AI Developer Advocate / Creative Technologist
- **Direct Contact & Sponsorship:** [kimsilalahi@gmail.com](mailto:kimsilalahi@gmail.com) · [Portfolio](https://kimsilalahi.vercel.app) · [Ko-fi Pro Packs & Sprints](https://ko-fi.com/kimsangsilalahi)
