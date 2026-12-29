# Santiago Montoya (Shion)

**I build the safety, evaluation, and edge infrastructure layer for production AI agents.**  
📍 Itagüí, Antioquia, Colombia · 🌐 Bilingual (**EN / ES**) · 🔗 **[shion-portfolio.santyyt346.workers.dev](https://shion-portfolio.santyyt346.workers.dev)**

---

### ⚡ Open-Source SDK

- **[`agent-firewall`](https://github.com/ShionBanned/agent-firewall)** [![CI](https://github.com/ShionBanned/agent-firewall/actions/workflows/ci.yml/badge.svg)](https://github.com/ShionBanned/agent-firewall/actions/workflows/ci.yml) — Zero-dependency TypeScript runtime firewall for AI agents (`guardAction`, `filterRagContext`, `assertLlmOutput`). Works in Cloudflare Workers, Node 20+, Bun, Deno, and browsers.

---

### 🚀 Live Production Systems

| Project | What it solves | Stack & Proof |
| --- | --- | --- |
| **[AgentOps Guard](https://github.com/ShionBanned/agentops-guard)** · [Live](https://agentops-guard.santyyt346.workers.dev) | Stops unchecked tool calls & runaway spend with separated agent/operator Bearer auth, USD circuit-breakers, rollbacks & HMAC webhooks | Workers · D1 · React 18 · TS · [![CI](https://github.com/ShionBanned/agentops-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/ShionBanned/agentops-guard/actions/workflows/ci.yml) |
| **[GateRAG](https://github.com/ShionBanned/gaterag)** · [Live](https://gaterag.santyyt346.workers.dev) | Prevents vector data leaks & jailbreaks with **pre-LLM RBAC filtering**, prompt-injection defense & role-scoped semantic cache | Workers · D1 · React 18 · TS · [![CI](https://github.com/ShionBanned/gaterag/actions/workflows/ci.yml/badge.svg)](https://github.com/ShionBanned/gaterag/actions/workflows/ci.yml) |
| **[SpecBench](https://github.com/ShionBanned/specbench)** · [Live](https://specbench.santyyt346.workers.dev) | Benchmarks OpenAI-compatible & native Anthropic models on accuracy, JSON Schema, p50/p95/p99 latency & cost/1k | Workers · D1 share links · Anti-CORS proxy · [![CI](https://github.com/ShionBanned/specbench/actions/workflows/ci.yml/badge.svg)](https://github.com/ShionBanned/specbench/actions/workflows/ci.yml) |
| **[Mail Digest](https://github.com/ShionBanned/mail-digest)** · [Live](https://mail-digest-web.santyyt346.workers.dev) | Privacy-first unified inbox & executive digest PWA with deterministic redaction & HITL Gmail drafts *(click **"Explorar Demo"**)* | Workers · D1 (8 migrations) · KV · **103 tests** |
| **[KROMA v3.8.0](https://github.com/ShionBanned/NovaScale)** · [Release](https://github.com/ShionBanned/NovaScale/releases/tag/v3.8.0) | Real-time 100% local AI video super-resolution Chrome extension (Manifest V3) | WebGPU (`rgba16float`) · WebGL2 · Optional Rust/ONNX daemon |
| **[AstraShield](https://github.com/ShionBanned/AstraShield)** | Zero-whitelist Manifest V3 ad & popunder blocker | `declarativeNetRequest` · Zero paid whitelists · Zero telemetry |

---

### 🧭 Private Systems Case Studies

- **StreamFlix (`v5.10.10`)** — Home cinema & multi-device video center (Electron 34, Mobile PWA `:8443`, Tablet `:8444`) over a single SQLite backend with local CA, Tailscale/Cloudflare tunneling, local Whisper subtitles, and 33+ automated test suites.
- **KODA (`v2.7.0`)** — Music player & multi-surface audio hub (Electron 35, Cloudflare PWA, WebSockets, bilingual Alexa Skill `es-MX`/`es-US`), disk caching, and live PC output device routing (`AudioContext.setSinkId()`).
