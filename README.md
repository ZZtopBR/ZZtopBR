## Hi, I'm Luciano 👋

**AI Solutions Architect & Full-Stack Product Engineer** at [TrustForge Solutions](https://t-forge.net), my own firm.

I build AI-native software end to end: specification, architecture, code, tests and the app in real use. Companies contract consulting and delivery through TrustForge, and it is where I build my own products with AI agents.

---

### 📂 Case studies

Products in real use. The code is private; each one is described here.

| Project | What it does | Stack |
|------|-------------|-------|
| **Crystal Ball** | One mobile hub for the whole job search: messages in both directions, applications tracked stage by stage, email outcomes sorted automatically, push alerts and deadline reminders. | Flutter, Firebase (Auth, Firestore, Cloud Messaging), Python |
| **LinkedIn Explorer** | One career source for LinkedIn and job portals, plus an application pipeline. An MCP server with 36 tools gives the whole app to an AI agent; every outward write waits for a preview and my explicit order. | Python, PyQt6, Chrome DevTools Protocol |
| **EduApp** | Study app for the first school years: about 12,000 audio files and 770+ automated tests. | Flutter/Dart |
| **LL Watcher** | Operations console for 4 services, 9 scheduled scripts and 12 programs, with self-healing restarts and a credential vault. | Python, PyQt6 |

---

### 🔧 Open source

**AI pipelines and agent tooling**:

| Repo | What it does | Stack |
|------|-------------|-------|
| [`job-email-triage`](https://github.com/ZZtopBR/job-email-triage) | Sorts job-application emails without guessing: rules first, two local LLMs for unclear cases, a human review queue for the rest; written reason for every rejection, due date for every request | Python, Ollama, Gmail API (read-only) |
| [`agent-harness-kit`](https://github.com/ZZtopBR/agent-harness-kit) | A file-based memory for AI agents that work on the same project for months: `AGENTS.md`, templates for the log, decisions, troubleshooting, processes, index and resume, and 10 rules | Markdown, any coding agent |

**MCP Servers**: extending Claude Desktop and Claude Code with custom integrations:

| Repo | What it does | Stack |
|------|-------------|-------|
| [`flux-image-mcp`](https://github.com/ZZtopBR/flux-image-mcp) | AI image generation via FLUX.1-schnell | Python, FastMCP, HuggingFace |
| [`video-tools-mcp`](https://github.com/ZZtopBR/video-tools-mcp) | Video processing: transcription, cutting, metadata | Python, Whisper, FFmpeg |
| [`github-extended-mcp`](https://github.com/ZZtopBR/github-extended-mcp) | GitHub API gaps: gists, starring, profile, notifications | Python, FastMCP |

**Standalone Tools**:

| Repo | What it does | Stack |
|------|-------------|-------|
| [`html-to-pdf-pipeline`](https://github.com/ZZtopBR/html-to-pdf-pipeline) | Pixel-perfect HTML→PDF with CSS page breaks, Mermaid.js, batch mode | Python, Playwright |
| [`figma-mapper`](https://github.com/ZZtopBR/figma-mapper) | Desktop app: Figma file → one JSON per page (screens, classified texts, prototype links) for AI spec-vs-design review | Python, PyQt6, Figma REST API |
| [`checkpoint-app`](https://github.com/ZZtopBR/checkpoint-app) | Desktop app on top of Monday.com: recalculates every date through the dependencies, shows the critical path, records sprint decisions and writes the minutes | Node.js, Electron, Monday GraphQL API |

**Gists**: patterns and guides:

| Gist | Description |
|------|-------------|
| [`instagram-dm-mcp`](https://gist.github.com/ZZtopBR/d11c6c806954e7d14bdad539ac27c507) | Instagram DM server: FastMCP rewrite with lazy login and session auth |
| [`mcp-server-hardening-guide`](https://gist.github.com/ZZtopBR/82553d609aa98369e414d9d4accf7734) | Production hardening checklist for MCP servers: 9 lessons from 25+ MCPs |
| [`claude-desktop-config-template`](https://gist.github.com/ZZtopBR/5a739c65625dde43855bdadcecde1ca6) | Multi-MCP configuration template: 12+ server patterns |
| [`playwright-pdf-recipes`](https://gist.github.com/ZZtopBR/a385514fd78681af8f692d098948870c) | HTML→PDF recipes: CSS page breaks, Mermaid.js, phone mockups, batch conversion |

---

### 🧭 How I work

- **Specification first:** one source of truth for every project.
- **Tests as gates:** nothing counts as done until it is checked on the real target.
- **Human + AI:** the agent builds, I decide, and every decision is recorded.

---

### 🛠 Tech Stack

`Python` · `Node.js` · `Go` · `Flutter/Dart` · `TypeScript`

`FastMCP` · `PyQt6` · `Flask` · `Playwright` · `FFmpeg` · `Whisper` · `Ollama`

`AWS (EKS, Aurora, DynamoDB, S3, Lambda)` · `PostgreSQL` · `SQLite` · `Firebase`

`ArgoCD` · `Terraform` · `Docker` · `GitHub Actions`

---

### 📫 Reach me

- **LinkedIn:** [luciano-valiera-de-vasconcellos](https://www.linkedin.com/in/luciano-valiera-de-vasconcellos-11b82744/)
- **Email:** contact@t-forge.net
- **Company:** [TrustForge Solutions](https://t-forge.net)

### Follow TrustForge

- Site: https://t-forge.net
- Instagram: https://www.instagram.com/trustforge.solutions/
- TikTok: https://www.tiktok.com/@trustforge.solutions
- X: https://x.com/trustforgesol
- Facebook: https://www.facebook.com/people/TrustForge-Solutions/61596920144091/
