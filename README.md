# Anggi Wibiyanto

**Senior Software Engineer | Product & Platform Engineering | AI Systems** · Bandung, Indonesia

[![Portfolio](https://img.shields.io/badge/Portfolio-labtime.web.id-334155?style=flat-square&labelColor=1f2937)](https://labtime.web.id) [![Remembrance](https://img.shields.io/badge/Live-Remembrance-334155?style=flat-square&labelColor=1f2937)](https://remembrance.labtime.web.id) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square)](https://linkedin.com/in/hopewithoute) [![Email](https://img.shields.io/badge/Email-334155?style=flat-square)](mailto:anggi.wibiyanto@gmail.com) [![AWS CLF](https://img.shields.io/badge/AWS_CLF-Verified-0f766e?style=flat-square&labelColor=1f2937)](https://cp.certmetrics.com/amazon/en/public/verify/credential/ca25582ceb1e4155bea698054dde2d40) [![EF SET C1](https://img.shields.io/badge/EF_SET-C1_68%2F100-0f766e?style=flat-square&labelColor=1f2937)](https://cert.efset.org/en/cjuCMT) [![Available for hire](https://img.shields.io/badge/Available_for_hire-15803d?style=flat-square)](mailto:anggi.wibiyanto@gmail.com)

I work best when requirements are messy, budgets are tight, or systems must stay dependable under real-world pressure. Over 13 years, I have turned loosely defined business needs into production software across education, government, and media, including platforms serving 5,000+ students, 2,000+ concurrent exam users on ~$100/month bare-metal infrastructure, and 80,000+ university asset records.

I bring the same discipline to AI systems by isolating private data and credentials, cutting repetitive inference costs, and keeping workflows predictable in real business operations.

## Public repositories

Most production work lives in private repositories. These public repositories cover my open-source tools, research, and technical writing.

| Repository | What it does | Stack |
| :--- | :--- | :--- |
| [loreforge](https://github.com/hopewithoute/loreforge) | Layout-controlled image generation and editing studio on serverless diffusion APIs and durable workflows. | `Python`, `FastAPI`, `React`, `Workers AI` |
| [alva](https://github.com/hopewithoute/alva) | Ash extension and Phoenix LiveView adapter that generates a typed TypeScript SDK for Vue 3 over WebSockets. | `Elixir`, `Ash`, `Phoenix`, `Vue 3` |
| [grasp-next](https://github.com/hopewithoute/grasp-next) | Knowledge mapping and adaptive learning studio with hybrid RAG (BM25 and vector search) and concept graphs. | `TypeScript`, `Next.js`, `FastAPI` |
| [labtime-web-id](https://github.com/hopewithoute/labtime-web-id) | Project-centric portfolio, technical notes, and resume on Cloudflare Workers at [labtime.web.id](https://labtime.web.id). | `Nuxt 4`, `Vue 3`, `Tailwind v4` |
| [laravel-patterns](https://github.com/hopewithoute/laravel-patterns) | Reference architecture patterns for multi-tenant, type-safe, testable Laravel applications. | `Laravel`, `PHP`, `Vue 3`, `Inertia.js` |

## Experience

### Rail System, software product studio and consultancy

Senior Software Engineer (full-time), 2013 to Present, remote. I own architecture, full-stack delivery, and production operations within one role, taking internal SaaS products and client platforms through sequential builds, deployment, and ongoing maintenance.

#### LMS certification platform
*Internal product, sole engineer.* Turning fragmented learning and exam requirements into one auditable certification platform.

- Modeled a multi-tenant platform across 9 domains and 56 PostgreSQL tables, with prerequisite-cycle validation, version-locked syllabi, and 46 architecture decision records.
- Unified video, audio, PDF, and interactive xAPI lessons in one React player backed by resumable chunked uploads, adaptive HLS streaming with Cloudflare Workers AI captions, token-gated Workers and R2 caching, and non-editable audit logs feeding learner-risk alerts.
- Connected proctored auto-graded exams, rubric-based essay scoring, QR-verified certificate renewals, automated background regeneration, and typed TypeScript contracts tested across API, web, and edge workers.

*Stack.* `Elixir`, `Ash Framework`, `Phoenix`, `PostgreSQL`, `React`, `TypeScript`, `Cloudflare Workers`, `Workers AI`, `R2`

#### Limawaktu.id and media platforms
*Internal product.* Modernizing long-running news platforms without losing publishing history, search visibility, or operational stability.

- Rebuilt legacy Yii2 and PHP portals into a Next.js, React, and MySQL monorepo, migrating 16,000+ published articles with zero URL or SEO regression.
- Built an AI-assisted editorial studio with Vercel AI SDK to extract 5W+1H facts, check drafts against Indonesian language rules (KBBI) and LLM review, and generate editorial imagery via diffusion models.
- Held Largest Contentful Paint sub-second during traffic spikes with Redis caching, on-demand revalidation, and Cloudflare edge rules. Operated 9+ years at ~$10/month on Linux and Docker and recovered from 3 security incidents with zero data loss.

*Stack.* `Next.js`, `React`, `MySQL`, `Redis`, `Vercel AI SDK`, `Diffusion Models`, `Linux`, `Docker`

#### University platforms (SIMSARPRAS and SIMKERMA)
*Client engagement, Universitas Pendidikan Indonesia, sole engineer.* Replacing fragmented university administration with traceable asset accounting, partnership tracking, and national reporting.

- Consolidated 80,000+ assets across 8 classes in SIMSARPRAS on a unified polymorphic SQL ledger covering procurement, capitalized construction-in-progress, repairs, transfers, automated straight-line depreciation, and two-sided approvals across 30 audited data models.
- Built SIMKERMA for 8,000+ agreements across 12 organizational roles with AWS S3 storage behind CAS SSO, plus nightly Redis-queued sync across 170+ academic programs to Kemdikbud's intermittent, partially documented Laporkerma API using retries, deduplicating staging tables, and safe re-uploads.

*Stack.* `Laravel`, `Vue`, `MySQL`, `Redis`, `AWS S3`, `CAS SSO`

#### Digital school platform
*Internal K-12 SaaS, backend lead in a team of 4.* Balancing exam concurrency, daily school operations, and hosting cost.

- Maintained a multi-tenant platform for 5,000+ students across 9 roles and 70+ tables. Migrated from AWS EC2 to dedicated AMD Ryzen 9 bare metal at ~$100/month, supporting 2,000+ concurrent exam users below 5% peak CPU.
- Replaced manual timetabling with a multi-stage Python and Google OR-Tools solver over gRPC with upfront feasibility checks, live progress streaming, and room-capacity validation, saving ~2 weeks per semester.
- Built online exams (5-digit tokens, randomized questions, auto-grading, browser fingerprint locking, tab-switch audit trails), ZKTeco ADMS fingerprint plus GPS and photo attendance, and automated tuition invoicing with bank-statement webhook reconciliation.

*Stack.* `Laravel`, `MySQL`, `Redis`, `Python`, `Google OR-Tools`, `gRPC`, `AWS EC2`

#### West Bandung Regency Government
*Client engagement.* Delivered 10+ public service systems (online licensing, village finance tracking, and agency portals) plus Kannel SMS notification and citizen complaint gateways on Linux.

*Stack.* `PHP`, `Yii2`, `MySQL`, `Linux`

## Independent AI systems R&D (2026 to Present)

Exploring what keeps AI agents dependable in real work: data privacy, secure execution, persistent context, predictable inference costs, and reliable automation.

### NAYAKA, multi-tenant agent workspace and sandbox runtime
*Private project, architecture walkthrough on request.* Personal AI workspaces where agents operate real applications across teams without exposing private data or credentials.

- Isolated tenant data across 44 PostgreSQL tables with enforced Row-Level Security (`FORCE RLS`), backed by 1,700+ RLS integration tests.
- Built Firecracker and gVisor computer-use environments that keep API keys outside sandboxes through a dedicated credential proxy, streaming desktop video with a ~200ms local browser buffer for human observation and takeover.
- Compiled recurring routines with DBOS durable execution into replayable zero-LLM-token tools. A 5-state benchmark dropped from 27.6 to 57.4s (154k to 319k LLM tokens) to under 0.8s (0 LLM tokens), with automatic ReAct fallback when conditions change.
- Enabled mid-thread switching between a native Go runtime (MCP OAuth 2.1) and external Agent Client Protocol (ACP) coding agents, model-checked with 15 formal TLA+ specifications.

*Stack.* `Go`, `React`, `PostgreSQL`, `DBOS`, `Firecracker`, `gVisor`, `TLA+`

### Remembrance, edge knowledge engine and MCP server
*Live at [remembrance.labtime.web.id](https://remembrance.labtime.web.id).* Stopping AI coding agents from losing project context, rereading large artifacts, and forgetting prior engineering decisions.

- Combined structured Markdown specifications, hybrid retrieval (Cloudflare D1 SQLite and Vectorize), and debugging-lesson recall on Cloudflare Workers.
- Exposed 22 MCP tools over HTTP, SSE, and stdio, plus REST APIs and a CLI with token-budgeted context compilation.
- Kept large execution diffs out of LLM prompts via SHA-256 content-addressable storage on R2 with presigned URLs, paired with an interactive React and Cytoscape.js knowledge graph.

*Stack.* `Cloudflare Workers`, `D1`, `R2`, `Vectorize`, `React`, `MCP`

### LoreForge, serverless spatial generative AI studio (2026)
*Source on [github.com/hopewithoute/loreforge](https://github.com/hopewithoute/loreforge).* Layout-controlled image generation and editing without dedicated GPU infrastructure.

- Paired Konva brush masking and spatial constraints with Cloudflare Workers AI serverless diffusion APIs in Python, FastAPI, and React.
- Added Google Gemini prompt refinement, PydanticAI, Pydantic Graph state machines, and DBOS retries so multi-step jobs recover from transient network failures, with PostgreSQL undo and redo history plus live SSE progress streaming.

*Stack.* `Python`, `FastAPI`, `PydanticAI`, `DBOS`, `Google Gemini`, `Cloudflare Workers AI`, `React`, `PostgreSQL`

## Selected client turnaround

### Academic system and LMS, SMA PGRI Depok (2022)
*High school client turnaround, sole engineer.* Replaced a crashing legacy LMS serving 800+ users in 6 weeks, delivering exams, automated grading, attendance, and AWS S3 materials. Supported Redis-cached exam workflows for 1 year after launch. The platform has remained active for 4+ years since 2022 with zero recurring exam outages.

*Stack.* `Laravel`, `Vue`, `MySQL`, `Redis`, `AWS S3`

## Core capabilities

- **Product delivery and system ownership.** Requirements discovery, domain modeling, architecture design, end-to-end implementation, deployment, and production operations.
- **Efficient engineering and scalability.** Performance optimization, caching, resource efficiency, high-concurrency systems, and lean infrastructure design.
- **Business systems and automation.** Multi-tenant SaaS, education and examination systems, asset accounting, financial reconciliation, workflow automation, and auditability.
- **AI and agent systems.** Agent orchestration, MCP and ACP, persistent knowledge, RAG, isolated execution, human-in-the-loop workflows, and deterministic automation.

**Selected technologies:** `Go` · `Elixir` · `Python` · `TypeScript` · `PHP` · `Laravel` · `Phoenix` · `FastAPI` · `React` · `Next.js` · `Vue` · `SQL` · `PostgreSQL` · `MySQL` · `Redis` · `Cloudflare` · `AWS` · `Docker` · `Linux` · `DBOS` · `TLA+` · `gRPC` · `Google OR-Tools` · `MCP`

## Background

- **Certification.** AWS Certified Cloud Practitioner (CLF), Amazon Web Services, Nov 2026 to Nov 2029, [Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/ca25582ceb1e4155bea698054dde2d40).
- **Education.** Universitas Komputer Indonesia (UNIKOM), 2011 to 2016, Bachelor of Computer Science (S.Kom.), Informatics Engineering (Software Engineering and Computer Systems).
- **Languages.** Indonesian (native) and English (C1 Advanced, [EF SET 68/100](https://cert.efset.org/en/cjuCMT), Nov 2026).
