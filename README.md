# Anggi Wibiyanto

**Senior Software Engineer & AI Engineer** · Bandung, Indonesia

10+ years designing, shipping, and operating multi-tenant web platforms and AI systems across Go, Elixir/Phoenix, TypeScript, Python, and Laravel.

[Portfolio](https://labtime.web.id) · [LinkedIn](https://linkedin.com/in/hopewithoute) · [Email](mailto:anggi.wibiyanto@gmail.com)

---

## Currently

- **Building:** [NAYAKA](#production--private-systems) — private multi-tenant agent workspace with Firecracker/gVisor Zero-NIC sandboxes and a DBOS deterministic workflow compiler.
- **Maintaining:** [Remembrance](https://remembrance.labtime.web.id) — edge-native 4-axis knowledge engine and 22-tool MCP server on Cloudflare Workers.
- **Exploring:** Formal verification (TLA+) for agent isolation, deterministic workflow compilation, and hybrid RAG systems.

---

## Selected Work

### Open Source & Public

| Project | Overview | Stack |
| :--- | :--- | :--- |
| **[loreforge](https://github.com/hopewithoute/loreforge)** | Game concept image generator using spatial conditioning pipelines on serverless diffusion models and durable workflows. | `Python`, `FastAPI`, `React`, `Workers AI` |
| **[alva](https://github.com/hopewithoute/alva)** | Ash extension and Phoenix LiveView adapter that auto-generates a typed TypeScript SDK for Vue 3 over WebSockets. | `Elixir`, `Ash`, `Phoenix`, `Vue 3` |
| **[grasp-next](https://github.com/hopewithoute/grasp-next)** | Hybrid RAG (BM25 + vector search) knowledge mapping platform with concept extraction and visual graphs. | `TypeScript`, `Hybrid RAG` |
| **[labtime-web-id](https://github.com/hopewithoute/labtime-web-id)** | Project-centric portfolio and technical blog deployed on Cloudflare Workers ([labtime.web.id](https://labtime.web.id)). | `Nuxt 4`, `Vue 3`, `Tailwind v4` |
| **[laravel-patterns](https://github.com/hopewithoute/laravel-patterns)** | Architecture patterns used for building production Laravel applications. | `Laravel`, `Vue` |
| **[codex-auth-manager](https://github.com/hopewithoute/codex-auth-manager)** | Zero-dependency CLI to inspect OpenAI/Codex account quotas and switch accounts from the terminal. | `Node.js`, `TypeScript` |

### Production & Private Systems

| System | Overview | Key Metrics | Stack |
| :--- | :--- | :--- | :--- |
| **NAYAKA** *(Private)* | Multi-tenant agent workspace with 44-table PostgreSQL FORCE RLS, Firecracker/gVisor Zero-NIC sandboxes, and DBOS workflow compiler. | 27.6–57.4s (154k–319k tok) to <0.8s (0 tok); 15 TLA+ specs; 1,755+ RLS tests | `Go`, `React 19`, `PostgreSQL`, `DBOS` |
| **[Remembrance](https://remembrance.labtime.web.id)** | Edge-native 4-axis agent knowledge engine (Wiki, R2 CAS artifacts, hybrid RAG, reflex memory) and MCP server. | 22 MCP tools; SHA-256 CAS storage | `CF Workers`, `D1`, `R2`, `Vectorize` |
| **LMS Certification Platform** *(Rail System)* | Certification and examination engine with edge-authenticated HLS video streaming and unified xAPI player. | MVP <2 mo; 40-entity domain | `Elixir`, `Ash`, `React 19`, `tRPC` |
| **Digital School Platform** *(Rail System)* | Multi-tenant K-12 SaaS (80+ tables) with online exams, OR-Tools timetable scheduling, and biometric attendance. | 5,000+ students; 2,000+ concurrent at <5% CPU (~$100/mo) | `Laravel`, `Vue 3`, `MySQL`, `Redis` |
| **Limawaktu.id & Editorial Studio** *(Rail System)* | News portal monorepo and AI-assisted editorial studio with streaming 5W+1H extraction and diffusion pipelines. | 16,000+ articles; 9+ yrs at ~$10/mo | `Next.js`, `Bun`, `Drizzle`, `AI SDK` |
| **University Platforms** *(Rail System)* | Academic partnership sync engine and enterprise asset accounting with state-machine lifecycle tracking. | 80,000+ asset records; 170+ programs | `Laravel 11`, `Vue 3`, `MySQL`, `Redis` |

*Most production engineering work lives in private repositories. Architecture notes and benchmarks for private systems are available on request.*

---

## Technical Stack

- **AI & Agents:** MCP, ACP, AG-UI 1.0, PydanticAI, DBOS, Hybrid RAG (BM25 + vector/RRF), Virtual Context & KV-Cache Optimization, Diffusion Pipelines, Vercel AI SDK
- **Backend & APIs:** Go, Python, FastAPI, Elixir, Phoenix, Ash Framework, Laravel, Node.js, Bun, GraphQL, tRPC, WebSockets, SSE
- **Frontend & Canvas:** TypeScript, React, Next.js, Vue 3, Nuxt, Inertia.js, Konva.js, Cytoscape.js, Tailwind CSS
- **Data & Infrastructure:** PostgreSQL (FORCE RLS, pgvector), MySQL, Redis, SQLite/D1, Cloudflare Workers/R2, AWS S3, Docker, Firecracker, gVisor Netstack, Linux, Nginx, OpenTelemetry
- **Quality & Verification:** TDD, TLA+ (TLC), Mutation Testing, Bun Test, Vitest, Pytest, Playwright

---

## Background

- **Experience:** Senior Software Engineer at Rail System (2013–Present, Remote)
- **Education:** B.Eng. in Informatics Engineering, Universitas Komputer Indonesia (UNIKOM)
- **Certification:** AWS Certified Cloud Practitioner (CLF, 2026–2029)
- **Languages:** Indonesian (Native) · English (C1 Advanced — [EF SET 68/100](https://cert.efset.org/en/cjuCMT))
