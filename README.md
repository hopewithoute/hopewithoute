# Anggi Wibiyanto

**Senior Software Engineer and AI Engineer** in Bandung, Indonesia.

I have over 10 years of individual-contributor ownership since 2013 across education, government, and media systems. My production work runs in Go, Elixir and Phoenix, TypeScript and React, Laravel, and PostgreSQL. I build and benchmark AI systems in Go, Python, and TypeScript, including isolated agent sandboxes, durable workflow compilers, MCP knowledge engines, and hybrid RAG.

[Portfolio](https://labtime.web.id) | [LinkedIn](https://linkedin.com/in/hopewithoute) | [Email](mailto:anggi.wibiyanto@gmail.com)

## Currently

- Building NAYAKA, a private multi-tenant agent workspace with Firecracker and gVisor Zero-NIC sandboxes and a DBOS deterministic workflow compiler.
- Maintaining [Remembrance](https://remembrance.labtime.web.id), a Cloudflare Workers 4-axis knowledge engine and 22-tool MCP server.
- Exploring TLA+ formal verification for agent isolation, workflow crystallization, and hybrid RAG retrieval.

## Open source and public

| Project | Summary | Stack |
| :--- | :--- | :--- |
| [loreforge](https://github.com/hopewithoute/loreforge) | Game concept image generator using spatial conditioning on serverless diffusion models and durable workflows. | `Python`, `FastAPI`, `React`, `Workers AI` |
| [alva](https://github.com/hopewithoute/alva) | Ash extension and Phoenix LiveView adapter that generates a typed TypeScript SDK for Vue 3 over WebSockets. | `Elixir`, `Ash`, `Phoenix`, `Vue 3` |
| [grasp-next](https://github.com/hopewithoute/grasp-next) | Hybrid RAG platform combining BM25 and vector search, concept extraction, and visual knowledge graphs. | `TypeScript`, `Hybrid RAG` |
| [labtime-web-id](https://github.com/hopewithoute/labtime-web-id) | Project-centric portfolio and technical blog deployed on Cloudflare Workers at [labtime.web.id](https://labtime.web.id). | `Nuxt 4`, `Vue 3`, `Tailwind v4` |
| [laravel-patterns](https://github.com/hopewithoute/laravel-patterns) | Architecture patterns for production Laravel applications. | `Laravel`, `Vue` |

## Production and private systems

Most production engineering work lives in private repositories. Architecture notes and benchmarks are available on request.

| System | Organization | Key metrics | Stack |
| :--- | :--- | :--- | :--- |
| NAYAKA | Independent, private | 27.6 to 57.4s (154k to 319k tokens) down to under 0.8s (0 tokens), up to 99% cached input, 15 TLA+ specs, 1,755+ RLS tests | `Go`, `React 19`, `PostgreSQL`, `DBOS` |
| [Remembrance](https://remembrance.labtime.web.id) | Independent | 22 MCP tools, 4-phase context compiler, SHA-256 CAS storage on R2 | `Cloudflare Workers`, `D1`, `R2`, `Vectorize` |
| LoreForge | Independent, public | ControlNet-style layout conditioning without dedicated GPUs, resumable multi-step jobs | `Python`, `FastAPI`, `DBOS`, `React 19` |
| LMS Certification Platform | Rail System | MVP shipped in under 2 months, 40-entity domain from 22 product stories | `Elixir`, `Ash`, `React 19`, `tRPC` |
| SIMKERMA and SIMSARPRAS | Rail System, UPI | 8,000+ partnership records, 170+ programs synced, 80,000+ assets across 8 classes | `Laravel 11`, `Vue 3`, `MySQL`, `Redis` |
| Digital School Platform | Rail System | 5,000+ students, 6 years low downtime, 2,000+ concurrent exam users under 5% CPU at about $100 per month | `Laravel`, `Vue 3`, `OR-Tools`, `Redis` |
| Limawaktu.id and editorial studio | Rail System | 16,000+ articles migrated with zero SEO regression, 9+ years at about $10 per month, 3 security incidents recovered with zero data loss | `Next.js`, `Bun`, `Drizzle`, `AI SDK` |
| West Bandung Regency Government | Rail System | 10+ public-sector portals and civic service systems | `PHP`, `Yii2`, `Kannel` |
| SMA PGRI Depok LMS | Contract, 2022 | 800+ users, 6-week turnaround, 4+ years post-handoff with zero code patches or regressions | `Laravel`, `Inertia.js`, `Vue`, `Redis` |

## Engineering details

### Independent AI systems (2026 to Present)

#### NAYAKA, multi-tenant agent workspace and isolated sandbox runtime

Private project. Architecture notes and benchmarks are available on request. **Stack.** `Go 1.27`, `React 19`, `TypeScript`, `PostgreSQL (FORCE RLS)`, `DBOS`, `WebCodecs (H.264 and Opus)`, `AG-UI 1.0`, `WebSockets`, `SSE`, `Docker`, `Firecracker`, `gVisor Netstack`, `MCP (OAuth 2.1)`, `ACP`, `OpenTelemetry`, and `TLA+`.

- Built a per-user isolated workspace in Go and React 19 with a 44-table PostgreSQL FORCE RLS schema and scoped peer handoffs. Private threads remain unreadable even to workspace administrators.
- Engineered Zero-NIC computer-use sandboxes on Firecracker and gVisor userspace Netstack with a secretless egress credential proxy that keeps ambient tokens out of sandboxes. Added WebCodecs H.264 and Opus streaming with about a 200ms buffer for fenced human takeover.
- Implemented a DBOS workflow compiler that turns recurring agent routines into replayable 0-token tools. A 5-state local benchmark dropped from 27.6 to 57.4 seconds (154k to 319k tokens) to under 0.8 seconds (0 tokens), with fallback to the ReAct loop on mismatch.
- Designed virtual context management with scheduled memory upkeep and prefix-stable prompt assembly. Long multi-session local test threads reached up to 99% cached input tokens.
- Added live mid-thread runner switching with context continuity between a native Go ReAct loop supporting 4 LLM wire protocols and ACP coding agents. Verified isolation and state behavior with 15 TLA+ (TLC) specs and 1,755+ integration tests against live PostgreSQL RLS.

#### Remembrance, 4-axis agent knowledge engine and MCP server

Live at [remembrance.labtime.web.id](https://remembrance.labtime.web.id). **Stack.** `Cloudflare Workers`, `TypeScript 5.8`, `Hono`, `D1 (SQLite WAL)`, `R2 (CAS)`, `Vectorize`, `Workers AI`, `MCP SDK`, `TanStack Router`, `Cytoscape.js`, and `Bun`.

- Architected a 4-axis knowledge engine on Cloudflare Workers that separates OKF-based Markdown specs and ADRs, immutable artifact storage on R2, hybrid RAG, and reflex memory.
- Implemented an MCP server with 22 tools accessible through Streamable HTTP, SSE, Stdio, REST, and a standalone CLI.
- Built a 4-phase progressive disclosure context compiler with token budget optimization to keep context windows bounded across multi-session coding agents.
- Designed SHA-256 content-addressable storage with HMAC presigned URLs on Cloudflare R2, keeping multi-megabyte execution artifacts and diffs out of LLM reasoning loops.
- Shipped a graph studio in React 18 and Cytoscape.js with `dagre` and `fcose` layouts, backed by automated Bun Test suites.

#### LoreForge, serverless spatial generative AI and inpainting studio

Source on [github.com/hopewithoute/loreforge](https://github.com/hopewithoute/loreforge). **Stack.** `Python 3.14`, `FastAPI`, `PydanticAI`, `Pydantic Graph`, `DBOS`, `Cloudflare Workers AI`, `Google Gemini`, `React 19`, `Konva`, `Tailwind CSS v4`, `Alembic`, `SQLite`, and `PostgreSQL`.

- Built a spatial conditioning pipeline on serverless diffusion models to replicate ControlNet-style layout and inpainting without dedicated GPU adapters or custom weights.
- Combined client-side brush masking in Konva with image compositing in Pillow to pass multi-reference spatial constraints into serverless generation APIs.
- Implemented deterministic state machines with Pydantic Graph and durable workflows with DBOS so multi-step canvas transforms and retries resume after network failures.
- Added a Google Gemini vision critic that translates user intent into structured prompts and runs iterative prompt refinement.
- Built an interactive React 19 canvas that streams generation progress over SSE and keeps full undo and redo history.

### Rail System (Senior Software Engineer, full-time, 2013 to Present, remote)

I own architecture, full-stack delivery, and production operations across internal SaaS products and client platforms in education, government, and media.

#### LMS Certification Platform

Internal certification and examination engine. **Stack.** `React 19`, `TypeScript`, `tRPC`, `GraphQL`, `Elixir`, `Ash Framework`, `PostgreSQL`, `Oban`, `Cloudflare Workers and R2`, `xAPI`, and `HLS`.

- Shipped the MVP in under 2 months. Modeled 22 ambiguous product stories into a 40-entity certification domain covering learning pathways, exams, telemetry, and compliance from discovery to production deployment.
- Architected edge-authenticated HLS video streaming with FFmpeg, Oban background workers, and Cloudflare Workers and R2.
- Built a unified xAPI player in React 19 for video, audio, PDF, and interactive quizzes that writes immutable learning records for certification audit.
- Connected the Elixir and Ash backend to React through end-to-end typed tRPC, plus a WebSocket layer for state sync in under one second.

#### University platforms, SIMKERMA and SIMSARPRAS

Client engagement for Universitas Pendidikan Indonesia. **Stack.** `Laravel 11`, `Vue 3`, `Inertia.js`, `MySQL`, and `Redis`.

- Rebuilt the SIMKERMA partnership platform covering 8,000+ records and reverse-engineered an undocumented national API to automate sync across 170+ academic programs.
- Built the SIMSARPRAS asset accounting system managing 80,000+ records across 8 asset classes, with state-machine lifecycle tracking for procurement, depreciation, and reversible audit actions.

#### Digital School Platform

Internal multi-tenant K-12 SaaS serving 5,000+ students. Team of 4 with 1 web frontend engineer, 1 mobile engineer, 1 PM, and 1 backend lead. **Stack.** `Laravel`, `Vue 3`, `MySQL`, `Redis`, `Python`, `Google OR-Tools`, and `Linux`.

- Owned backend and infrastructure across 6 years of low-downtime operation. Migrated from AWS EC2 to a dedicated AMD Ryzen 9 bare-metal server at about $100 per month, sustaining 2,000+ concurrent exam users under 5% peak CPU with Redis caching, Nginx caching, and hot-path indexing.
- Designed an 80+ table multi-tenant schema covering academics, high-concurrency exams, billing, attendance, and biometric device telemetry.
- Built an automated timetable scheduling engine with Google OR-Tools constraint programming. It eliminated scheduling conflicts and saved about 2 weeks of administrative work per semester.
- Engineered an online exam engine with soft proctoring, structured audit trails, and biometric hardware attendance pipelines for automated logging.

#### Limawaktu.id and media platforms

Internal digital news platform and AI editorial studio. **Stack.** `Next.js`, `React 19`, `TypeScript`, `Turborepo`, `Bun`, `Drizzle ORM`, `MySQL`, `Redis`, `Tailwind CSS v4`, `Vercel AI SDK`, `diffusion models`, `Tiptap`, `AWS S3`, `Cloudflare`, and `Docker`.

- Rebuilt a legacy Yii2 and PHP monolith into a Next.js and React 19 Turborepo monorepo, migrating 16,000+ articles with zero URL or SEO regression.
- Architected an AI-assisted editorial studio in Next.js with Tiptap. It combines streaming structured 5W+1H fact extraction, a two-layer quality gate with KBBI heuristics and LLM audit, and contextual text-to-image diffusion across 6 editorial styles with automated S3 ingestion.
- Optimized Core Web Vitals using Next.js on-demand cache revalidation, Redis caching, and Cloudflare edge rules, reaching sub-second LCP and near-zero CLS.
- Operated news portals for 9+ years at about $10 per month on Linux and Docker. Recovered from 3 security incidents via backup restoration and server hardening with zero data loss.

#### West Bandung Regency Government

Client engagement for civic portals and public-sector systems. **Stack.** `PHP`, `Yii2`, `Bootstrap`, `jQuery`, and `Kannel`.

- Delivered 10+ government portals and public service systems covering licensing services, village finance tracking, and SMS complaint gateways.

### Contract delivery

#### SMA PGRI Depok, academic system and LMS (2022)

6-week turnaround replacing an unstable legacy platform. **Stack.** `Laravel`, `Inertia.js`, `Vue`, `Redis`, `MySQL`, and `S3`.

- Replaced a crashing legacy LMS for 800+ users, shipping online exams and automated grading in 6 weeks.
- The system ran in production for 4+ years after handoff with zero application-level patches or code regressions.

## Technical stack

- **AI engineering.** Model Context Protocol (MCP), Agent Client Protocol (ACP), AG-UI 1.0, agentic workflows and state machines (ReAct, PydanticAI), computer-use agents, workflow crystallization, virtual context management and KV-cache preservation, mixed-initiative HITL, diffusion models (inpainting, text-to-image), hybrid RAG (dense and sparse retrieval, RRF, pgvector), durable execution and workflow orchestration (DBOS), multimodal LLM evaluation (LLM-as-a-Judge).
- **AI tooling and frameworks.** Vercel AI SDK, PydanticAI, llama.cpp, Ollama, Hugging Face, MCP SDK and Inspector, Antigravity, Cursor, Claude Code.
- **Backend and APIs.** Go (Golang), Python, FastAPI, Elixir, Phoenix, Ash Framework, Laravel, Node.js, Bun, Cloudflare Workers and edge computing, REST APIs, GraphQL, tRPC, sqlc, WebSockets, Server-Sent Events (SSE).
- **Frontend and interactive canvas.** TypeScript, React, Next.js, Vue.js, Nuxt, Inertia.js, HTML5 Canvas (Konva.js, React-Konva), React Flow, Cytoscape.js, TanStack Router and Query, Tailwind CSS.
- **Data, security, and cloud infrastructure.** PostgreSQL (FORCE RLS, pgvector), MySQL, Redis, SQLite (Cloudflare D1), AWS S3 and Cloudflare R2, Docker, Firecracker, gVisor Netstack, WebCodecs (H.264 and Opus), Linux, Nginx, CI/CD, secretless proxy, AES-256-GCM, OAuth 2.0 and 2.1, OIDC, PKCE, OpenTelemetry, OWASP application security.
- **Testing and quality engineering.** Test-Driven Development (TDD), TLA+ formal verification (TLC), mutation testing (Gremlins), Go AST architecture guards, Bun Test, Vitest, Pytest, Playwright, Puppeteer, integration and E2E testing, LLM benchmarking.
- **Domain systems and architecture.** EdTech and LMS architectures, assessment and certification engines, xAPI and Learning Record Stores (LRS), multi-tenant SaaS, HLS video streaming, operations research and constraint programming (Google OR-Tools), biometric hardware and IoT integration.

## Background

- **Experience.** Senior Software Engineer (full-time) at Rail System, 2013 to Present, remote.
- **Certification.** AWS Certified Cloud Practitioner (CLF), Amazon Web Services, Nov 2026 to Nov 2029.
- **Education.** Bachelor of Informatics Engineering in Software Engineering and Computer Systems, Universitas Komputer Indonesia (UNIKOM), 2011 to 2016. Computer and Network Engineering, SMKN 1 Cimahi, 2006 to 2010.
- **Languages.** Indonesian (native) and English (C1 Advanced, [EF SET 68/100](https://cert.efset.org/en/cjuCMT), Nov 2026).
