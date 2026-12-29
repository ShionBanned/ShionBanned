# Hi, I'm Santiago (Shion) 👋

**AI-First Builder · Full-Stack PWAs · Chrome Extensions · Automation**  
📍 Itagüí, Antioquia, Colombia · 🌐 Bilingual (**Spanish / English**)

I design, ship, and iterate on practical software products — from edge-hosted web apps with **Human-in-the-Loop AI workflows** to GPU-accelerated browser extensions.

---

### 🚀 Featured Production Projects

| Project | What it is | Stack & Highlights |
| --- | --- | --- |
| **[AgentOps Guard](https://github.com/ShionBanned/agentops-guard)** · [Live Demo](https://agentops-guard.santyyt346.workers.dev) | Multi-agent HITL supervisor with live D1 operator console, policy gates, USD budget circuit-breaker & rollback | Cloudflare Workers · D1 · React 18 · TypeScript · Separated agent/operator Bearer auth · HMAC-SHA256 webhooks · **11 tests** |
| **[GateRAG](https://github.com/ShionBanned/gaterag)** · [Live Demo](https://gaterag.santyyt346.workers.dev) | Enterprise RAG workbench with **pre-LLM RBAC document filtering**, role-scoped semantic cache & automated security evals | React 18 · TypeScript · Vite 6 · Pre-LLM ACL isolation · Cross-role cache protection · Citation grounding · Vitest |
| **[SpecBench](https://github.com/ShionBanned/specbench)** · [Live Demo](https://specbench.santyyt346.workers.dev) | Visual LLM & prompt evaluation workbench with zero-setup Demo Mode, **anti-CORS Worker proxy**, JSON Schema validator & CI runner | Cloudflare Workers · React 18 · TypeScript · Allowlisted LLM proxy · p50/p95/p99 latency · Cost/1k · **9 tests** |
| **[Mail Digest](https://github.com/ShionBanned/mail-digest)** · [Live Demo](https://mail-digest-web.santyyt346.workers.dev) | Privacy-first unified inbox & executive digest PWA *(click **"Explorar Demo (sin PIN)"** to try it with mock data)* | Cloudflare Workers · D1 (8 migrations) · KV · React 18 · TypeScript · HITL Gmail drafts · Scoped Bearer auth & audit log · SSRF-safe team webhook · **103 tests** |
| **[KROMA v3.8.0](https://github.com/ShionBanned/NovaScale)** *(formerly NovaScale)* · [Release](https://github.com/ShionBanned/NovaScale/releases/tag/v3.8.0) | Real-time 100% local AI video upscaling Chrome extension (Manifest V3) | WebGPU (`rgba16float`) · WebGL2 (`#version 300 es`) · AMD FSR 1.0 · Google RAISR · FSRCNN · Anime4K-Ultra · EN/ES i18n · Optional Rust/ONNX daemon |
| **[AstraShield](https://github.com/ShionBanned/AstraShield)** | Zero-whitelist Manifest V3 ad & popunder blocker | `declarativeNetRequest` · Cosmetic picker · Zero paid whitelists · Zero telemetry |

---

### 🧭 Architecture Case Studies (Private Projects)

- **StreamFlix (`v5.10.10`)** — Multi-device local streaming architecture across Windows (Electron 34), Mobile PWA (`:8443` HTTPS), and Tablet (`:8444`) with SQLite, local CA, Tailscale/Cloudflare tunneling, local Whisper subtitles, and 33+ automated test suites.
- **KODA (`v2.7.0`)** — Multi-surface audio platform (Electron 35, React/TypeScript, WebSockets, Cloudflare PWA, and bilingual Alexa Skill `es-MX` / `es-US`) with disk-backed caching and desktop audio output routing (`AudioContext.setSinkId`).

---

### 🛠️ Tools & Technologies I Build With

- **Frontend / Desktop:** React, TypeScript, Vite, Electron, PWAs, WebGL2 / WebGPU
- **Backend / Edge:** Cloudflare Workers, D1 (SQLite), KV, Node.js, Express, REST, WebSockets
- **AI / Automation:** Agentic orchestration, Human-in-the-Loop (HITL) workflows, RBAC RAG, semantic caching, evals, Google Workspace APIs, Webhooks, ONNX / Rust sidecars
- **Quality:** Vitest, `node:test`, strict TypeScript, CSP, AES-GCM, constant-time auth & redaction layers
