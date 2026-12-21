# Anggi Wibiyanto

**Senior Software Engineer | Reliable Production Systems & AI Agents** · Bandung, Indonesia

[![Portfolio](https://img.shields.io/badge/Portfolio-labtime.web.id-334155?style=flat-square&labelColor=1f2937)](https://labtime.web.id) [![Remembrance](https://img.shields.io/badge/Live-Remembrance-334155?style=flat-square&labelColor=1f2937)](https://remembrance.labtime.web.id) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square)](https://linkedin.com/in/hopewithoute) [![Email](https://img.shields.io/badge/Email-334155?style=flat-square)](mailto:anggi.wibiyanto@gmail.com) [![AWS CLF](https://img.shields.io/badge/AWS_CLF-Verified-0f766e?style=flat-square&labelColor=1f2937)](https://cp.certmetrics.com/amazon/en/public/verify/credential/ca25582ceb1e4155bea698054dde2d40) [![EF SET C1](https://img.shields.io/badge/EF_SET-C1_68%2F100-0f766e?style=flat-square&labelColor=1f2937)](https://cert.efset.org/en/cjuCMT) [![Available for hire](https://img.shields.io/badge/Available_for_hire-15803d?style=flat-square)](mailto:anggi.wibiyanto@gmail.com)

I turn messy requirements, tight budgets, and legacy systems into production software that stays dependable under real load.

Over 13 years across education, government, and media (Rail System, 2013 to Present), I have solved complex operational problems: keeping concurrent exams fast on tight hosting budgets, modeling accounting and certification rules without gaps, replacing legacy systems without losing history, and syncing reliably with intermittent external APIs. Those same constraints now guide my AI systems work, where the hard problems are isolating private data, keeping inference costs predictable, and stopping agents from losing context.

## Track record

Most production systems live in private repositories. More project notes are at [labtime.web.id/projects](https://labtime.web.id/projects).

| System | Context | Core complexity |
| :--- | :--- | :--- |
| **LMS certification platform** | Rail System, internal product | Multi-tenant learning and certification with prerequisite-cycle validation, version-locked syllabi, and non-editable xAPI audit records feeding learner-risk alerts. Includes resumable chunked uploads, adaptive HLS streaming with Workers AI captions, token-gated caching, proctored auto-graded tests, rubric-based essay scoring, and QR-verified renewals (9 domains, 56 PostgreSQL tables, 46 ADRs). |
| **Digital school platform** | Rail System, backend lead (team of 4) | High-concurrency exams with browser fingerprint session locking and tab-switch audit trails, a multi-stage Python and Google OR-Tools timetable solver over gRPC (feasibility checks, live progress streaming, room-capacity validation, saving ~2 weeks per semester), ZKTeco ADMS biometric push combined with GPS and photo attendance, and tuition invoicing with bank-statement webhook reconciliation using unique transfer amounts (5,000+ students, 2,000+ concurrent exam users below 5% peak CPU on ~$100/month bare metal). |
| **University platforms (UPI)** | Rail System, client engagement | **SIMSARPRAS** models procurement, capitalized construction-in-progress, repairs, transfers, automated straight-line depreciation, and two-sided transfer approvals on one polymorphic SQL ledger (80,000+ assets, 30 data models). **SIMKERMA** manages 8,000+ agreements across 12 roles behind CAS SSO and runs nightly sync across 170+ academic programs to Kemdikbud's intermittent, partially documented Laporkerma API using Redis-backed queues, retries, deduplicating staging tables, and safe re-uploads. |
| **Limawaktu.id and media** | Rail System, internal product | Rebuilt legacy Yii2 and PHP portals into a Next.js, React, and MySQL monorepo without URL or SEO regression (16,000+ articles). Built an AI-assisted editorial studio (5W+1H extraction, KBBI and LLM draft review, diffusion imagery) and kept sub-second LCP at ~$10/month over 9+ years with 3 security incident recoveries and zero data loss. |
| **West Bandung Government** | Rail System, client engagement | Delivered 10+ regional public service systems covering online licensing workflows, village finance tracking, and public agency portals, plus Kannel SMS notification and citizen complaint gateways on Linux. |
| **SMA PGRI Depok LMS** | Client turnaround, 2022 | Replaced a crashing legacy LMS (800+ users) within 6 weeks, covering exams, automated grading, attendance, and AWS S3 materials. Supported Redis-cached exam workflows for 1 year after launch. Active 4+ years since 2022 with zero recurring exam outages. |

## Independent AI systems (2026 to Present)

This is my current frontier: applying 13 years of production discipline to make AI agents secure, predictable, and cost-controlled in real work.

### NAYAKA, multi-tenant agent workspace and sandbox runtime
*Private project, architecture walkthrough on request.* Personal AI workspaces where agents operate real applications across teams without exposing private data or credentials.

- Isolated tenant data across 44 PostgreSQL tables with enforced Row-Level Security (`FORCE RLS`), backed by 1,700+ RLS integration tests.
- Built Firecracker and gVisor computer-use environments that keep API keys outside sandboxes through a dedicated credential proxy, streaming desktop video with a ~200ms local browser buffer for human observation and takeover.
- Replaced repeated LLM reasoning on familiar routines by compiling them with DBOS durable execution into replayable zero-LLM-token tools. A 5-state benchmark dropped from 27.6 to 57.4s (154k to 319k LLM tokens) to under 0.8s (0 LLM tokens), with automatic ReAct fallback when conditions change.
- Enabled mid-thread switching between a native Go runtime (MCP OAuth 2.1) and external Agent Client Protocol (ACP) coding agents, model-checked with 15 formal TLA+ specifications.

*Stack.* `Go`, `React`, `PostgreSQL`, `DBOS`, `Firecracker`, `gVisor`, `TLA+`

### Remembrance, edge knowledge engine and MCP server
*Live at [remembrance.labtime.web.id](https://remembrance.labtime.web.id).* Stopping AI coding agents from losing project context, rereading large artifacts, and forgetting prior engineering decisions.

- Combined structured Markdown specifications, hybrid retrieval (Cloudflare D1 SQLite and Vectorize), and debugging-lesson recall on Cloudflare Workers.
- Exposed 22 MCP tools over HTTP, SSE, and stdio, plus REST APIs and a CLI with token-budgeted context compilation.
- Kept large execution diffs out of LLM prompts via SHA-256 content-addressable storage on R2 with presigned URLs, paired with an interactive React and Cytoscape.js knowledge graph.

*Stack.* `Cloudflare Workers`, `D1`, `R2`, `Vectorize`, `React`, `MCP`

### LoreForge, serverless spatial generative AI studio (2026)
*Source on [github.com/hopewithoute/loreforge](https://github.com/hopewithoute/loreforge).* Layout-controlled image generation and editing without renting dedicated GPU infrastructure.

- Paired Konva brush masking and spatial constraints with Cloudflare Workers AI serverless diffusion APIs in Python, FastAPI, and React.
- Added Google Gemini prompt refinement, PydanticAI, Pydantic Graph state machines, and DBOS retries so multi-step jobs recover from transient network failures, with PostgreSQL undo and redo history plus live SSE progress streaming.

*Stack.* `Python`, `FastAPI`, `PydanticAI`, `DBOS`, `Google Gemini`, `Cloudflare Workers AI`, `React`, `PostgreSQL`

## Selected public repositories

Pinned below on this profile: [loreforge](https://github.com/hopewithoute/loreforge) (Python, FastAPI, Workers AI), [alva](https://github.com/hopewithoute/alva) (Elixir, Ash, Phoenix, Vue 3), [grasp-next](https://github.com/hopewithoute/grasp-next) (TypeScript, Next.js, Hybrid RAG), [labtime-web-id](https://github.com/hopewithoute/labtime-web-id) (Nuxt 4, Cloudflare Workers), and [laravel-patterns](https://github.com/hopewithoute/laravel-patterns) (Laravel, Inertia.js, Vue 3).

---

**Core stack:** Go · Elixir · Python · TypeScript · PHP · Laravel · Phoenix · FastAPI · React · Next.js · Vue · PostgreSQL · MySQL · Redis · Cloudflare · AWS · Docker · Linux · DBOS · TLA+ · MCP  
**Credentials:** AWS Certified Cloud Practitioner ([Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/ca25582ceb1e4155bea698054dde2d40)) · English C1 Advanced ([EF SET 68/100](https://cert.efset.org/en/cjuCMT)) · Bachelor of Computer Science (S.Kom.), UNIKOM (2011 to 2016)
