# Anggi Wibiyanto

**Senior Software Engineer | Full-Stack and AI Systems** · Bandung, Indonesia

[![Portfolio](https://img.shields.io/badge/Portfolio-labtime.web.id-334155?style=flat-square&labelColor=1f2937)](https://labtime.web.id) [![Remembrance](https://img.shields.io/badge/Live-Remembrance-334155?style=flat-square&labelColor=1f2937)](https://remembrance.labtime.web.id) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square)](https://linkedin.com/in/hopewithoute) [![Email](https://img.shields.io/badge/Email-334155?style=flat-square)](mailto:anggi.wibiyanto@gmail.com) [![AWS CLF](https://img.shields.io/badge/AWS_CLF-Verified-0f766e?style=flat-square&labelColor=1f2937)](https://cp.certmetrics.com/amazon/en/public/verify/credential/ca25582ceb1e4155bea698054dde2d40) [![EF SET C1](https://img.shields.io/badge/EF_SET-C1_68%2F100-0f766e?style=flat-square&labelColor=1f2937)](https://cert.efset.org/en/cjuCMT) [![Available for hire](https://img.shields.io/badge/Available_for_hire-15803d?style=flat-square)](mailto:anggi.wibiyanto@gmail.com)

Senior Software Engineer with 13 years of experience building, rescuing, and maintaining production software under unclear requirements and tight budgets. Extensive experience working directly with founders, school leaders, university staff, and editors across discovery, architecture, delivery, incident recovery, and infrastructure cost control. The same production-focused approach now extends to private AI agent workspaces, persistent memory, and self-healing automation.

**Selected impact:** 5,000+ students served, 2,000+ concurrent exam users on about $100 per month bare metal, 80,000+ university assets tracked, 9+ years of newsroom uptime on about $10 per month hosting, 4+ years without recurring exam outages, and repeat workflow execution in 0.47 seconds with zero repeat LLM tokens.

## Track record

Most production systems live in private repositories. Full case studies are at [labtime.web.id/projects](https://labtime.web.id/projects).

### Rail System, Software Product Studio and Consultancy (2013 to Nov 2026)

Single full-time remote role at one software studio, rotating sequentially across active product builds while keeping earlier launches in low-touch production maintenance, and mentoring interns and junior developers into independent feature owners.

- **LMS certification platform** *(Internal product | Elixir, Ash, Phoenix, PostgreSQL, React, TypeScript, Cloudflare Workers, R2)*
  - Prevented invalid certificate issuance and preserved audit history for past graduates by locking syllabus versions and enforcing course prerequisite checks across the certification lifecycle.
  - Eliminated recurring commercial video API fees with an in-house adaptive streaming pipeline, AI captions, and zero-egress R2 caching so learners get smooth playback on slow networks and instructors get early risk alerts.
  - Cut manual exam grading and stopped certificate forgery through proctored auto-graded exams, rubric essay scoring, and QR-verified certificate renewals, guarded by typed contracts and automated API, web, and edge tests.
- **Digital school platform** *(Internal SaaS | Backend lead, team of 4 | Laravel, Vue 3, MySQL, Redis, Python, Google OR-Tools, gRPC, AWS)*
  - Ended live-exam timeouts for 5,000+ students by tracing shared-VPS slowdowns to CPU steal and moving exam workloads to about $100 per month bare metal, holding 2,000+ concurrent exam users below 5% peak CPU.
  - Cut peak Redis CPU from 100% to under 10% by replacing wildcard key scans with direct lookups, and added a fixed-price regional Lightsail caching proxy that removed variable S3 exam-media transfer bills.
  - Cut manual semester timetabling by an estimated 2 weeks with an automated constraint scheduler enforcing teacher availability, room capacity, and zero double-booking.
  - Strengthened examination integrity through session locking and tab-switch audit logs, replaced manual attendance tracking with biometric and GPS photo check-ins, and eliminated manual tuition matching through automated invoicing and bank-webhook reconciliation.
- **University platforms: SIMSARPRAS and SIMKERMA** *(Client engagement, Universitas Pendidikan Indonesia | Laravel, Vue 3, Inertia.js, MySQL, Redis, AWS S3, CAS SSO)*
  - Replaced scattered asset spreadsheets across 80,000+ university items in 8 categories with one audited accounting platform reconciling procurement, construction, repairs, automated depreciation, and two-sided transfer approvals.
  - Centralized 8,000+ partnership agreements across 12 university roles behind campus single sign-on, and reverse-engineered the unstable Kemdikbud Laporkerma REST API with background retry queues, ending manual re-entry across 170+ academic programs with zero local downtime during ministry outages.
- **Limawaktu.id** *(Internal product | Next.js, React, MySQL, Redis, Vercel AI SDK, Diffusion Models, Linux, Docker, Cloudflare)*
  - Rebuilt the legacy PHP news portal in Next.js and React, engineering full URL-structure parity across 16,000+ archived articles to keep existing search links intact on cutover, and built an AI editorial studio for 5W+1H fact extraction, Indonesian language checks, and matching illustrations.
  - Kept peak-traffic page loads under one second through Redis caching, on-demand revalidation, and Cloudflare edge rules while operating the portal for 9+ years at about $10 per month.
- **West Bandung Regency Government** *(Client engagement | PHP, Yii2, MySQL, Linux, Kannel)*
  - Moved licensing, village finance tracking, and public agency workflows off paper across 10+ regional government systems, and built SMS gateways for automatic status updates and citizen complaint routing.

### Selected client turnaround

- **Academic system and LMS, SMA PGRI Depok (2022)** *(Approved external client turnaround, completed with employer approval during a scheduled reduced-hours period | Laravel, Vue, Inertia.js, MySQL, Redis, AWS S3)*
  - Replaced a crashing legacy exam platform for 800+ students and teachers within a 6-week deadline, delivering exams, automated grading, attendance, AWS S3-hosted learning materials, and clear staff operating guides.
  - Supported production operations for 1 year after launch; active for 4+ years since 2022 with zero recurring exam outages.

## Independent AI systems R&D (2026 to Present)

*Certain AI tools stayed useful because they remembered context. That observation led to building the workspace, safety controls, and cost discipline an AI agent needs for real office operations.*

### NAYAKA — Private AI Agent Workspace & Execution Platform
*Private | Self-hosted single binary, 1 instance per organization | Architecture walkthrough on request.*

- **Private workspaces with controlled handoffs.** Removed a core barrier to workplace AI adoption with database-enforced privacy verified by 1,700+ isolation tests, so even company admins cannot read personal chats. A Collaborative Inbox with two-person peer approval lets personal agents delegate tasks and exchange clean briefs across teams without exposing raw threads.
- **Isolated agent computers with live human takeover.** Enabled agents to operate legacy web portals without APIs inside Firecracker and Docker sandboxes with gVisor isolation. Humans watch a live terminal and about 200ms interactive browser, take over mouse and keyboard anytime for 2FA or manual browsing, and hand control back mid-session while a secretless proxy and encrypted vault keep company passwords outside the sandbox.
- **Agent-authored, self-healing workflow engine.** Turned plain-language runbooks into eval-verified deterministic scripts. A 5-step benchmark dropped from 27.6 to 57.4 seconds and 154k to 319k tokens under standard LLM reasoning to 0.47 seconds with zero repeat LLM tokens, with automatic LLM recovery on drift and 24/24 n8n and LangGraph parity tests passing.
- **Fan-in intake, fan-out delivery, and controlled spend.** Built a multi-protocol orchestration hub that ingests requests from WhatsApp, Slack, Telegram, and webhooks into one workspace, then fans out human-approved outputs across 14 business tools. Added OpenAI, Anthropic, and Google Gemini spend caps, mid-thread specialist coding-agent handoff, activity-gated nightly memory consolidation at $0 idle cost, and durable tasks verified by 15 TLA+ specifications and 19 automated guards.

*Stack:* `Go` · `React 19` · `TypeScript` · `PostgreSQL` · `DBOS` · `Firecracker` · `Docker` · `gVisor` · `TLA+` · `MCP` · `ACP`

### Remembrance, edge knowledge engine and MCP server
*Live at [remembrance.labtime.web.id](https://remembrance.labtime.web.id).*

- Prevented AI coding agents from losing project decisions, repeating old bugs, or bloating prompt budgets with large logs. Built a persistent knowledge service combining a Markdown wiki, content-addressed log archive, semantic search, and reusable debugging notes across 24 MCP tools, REST APIs, a CLI, and a dependency graph, used daily to design and verify NAYAKA.

*Stack:* `Cloudflare Workers` · `Hono` · `D1` · `R2` · `Vectorize` · `React` · `TypeScript` · `MCP`

### LoreForge, serverless spatial AI image studio (2026)
*Open source on [github.com/hopewithoute/loreforge](https://github.com/hopewithoute/loreforge).*

- Eliminated fixed GPU server bills for intermittent AI image editing by running a brush-masked spatial editor on pay-per-use Cloudflare Workers AI at $0 idle cost. Added Google Gemini prompt refinement, automatic recovery from network failures, full undo and redo history, and live progress updates.

*Stack:* `Python` · `FastAPI` · `PydanticAI` · `DBOS` · `Google Gemini` · `Cloudflare Workers AI` · `React` · `TypeScript` · `PostgreSQL`

---

**Core stack:** Go · Elixir · Python · TypeScript · Node.js · PHP · Laravel · Phoenix · Ash · FastAPI · React 19 · Next.js · Vue 3 · PostgreSQL · MySQL · Redis · Cloudflare · AWS · Docker · Linux · DBOS · Firecracker · gVisor · TLA+ · OpenAI · Google Gemini · Anthropic · MCP · ACP  
**Credentials:** AWS Certified Cloud Practitioner ([Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/ca25582ceb1e4155bea698054dde2d40)) · English C1 Advanced ([EF SET 68/100](https://cert.efset.org/en/cjuCMT)) · Bachelor of Science in Informatics Engineering, UNIKOM (2011 to 2016)
