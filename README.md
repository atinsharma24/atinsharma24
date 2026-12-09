# Atin Sharma

**Full-Stack Engineer · TypeScript / Node.js / React · AI Integrations**

I build database-backed web applications, APIs and LLM-powered workflows. My focus is practical reliability: validating inputs, handling provider failures, tracking background work and making systems easier to debug.

**Open to full-time backend, full-stack and AI application engineering roles.** Remote from India preferred; open to Hyderabad hybrid/onsite opportunities. Available to join immediately.

[Portfolio](https://atinsharma.vercel.app/) · [Email](mailto:atinsharma24@gmail.com)

## Experience

**AGI Ready Inc. — Full-Stack Developer, Independent Contractor**  
*July–September 2026 · Remote*

- Built and shipped full-stack product features with Next.js, TypeScript and Node.js across concurrent client products; translated ambiguous requirements into scoped deliverables and iterative releases with a small team.
- Designed and integrated service APIs across third-party platforms and AI providers, including webhook receivers and asynchronous background workflows.
- Owned production debugging, deployment and release; used Claude Code and Codex to accelerate implementation while directing architecture and integration decisions across the full application stack.

**OpenBiz Software India Pvt Ltd — Software Developer, Full-time**  
*August 2025–June 2026 · Remote / Bangalore*

- Built a TypeScript MERN platform serving 1,000+ active users; implemented frontend and backend features with React, Node.js, PostgreSQL/Supabase and MongoDB data workflows.
- Built VyaparGPT, a WhatsApp-native AI assistant piloted with 40+ SMBs: handled HMAC-SHA256 webhook validation, expiring session context, LLM dispatch and response delivery.
- Implemented OpenAI-to-Gemini fallback on rate limits, server errors and timeouts, normalizing provider responses to preserve a consistent application interface.
- Reduced API latency by 40% by fixing PostgreSQL N+1 queries with JOIN rewrites, composite indexes and TTL caching; debugged performance issues on critical endpoints.
- Built Razorpay subscription billing with HMAC-SHA256-verified, idempotent webhooks to maintain consistent payment state.
- Owned GitHub Actions and Vercel CI/CD with per-PR automated tests and staged, approval-gated production releases; reduced deployment cycle time by 30%.

## Selected projects

### [Bangkok Site Feasibility — Geospatial & 3D Planning](https://github.com/atinsharma24/bangkok-site-feasibility) · [Live demo](https://bangkok-site-feasibility.vercel.app/)

An interactive browser-based tool for early-stage architectural feasibility on an illustrative Bangkok parcel. I directed AI-assisted domain research, implementation and independent engineering review.

- **Geometry and GIS:** local metric projection, millimetre-grid polygon clipping, height-dependent envelopes and editable frontage constraints.
- **Design comparison:** broad and stepped massing concepts independently checked against modeled rules; real context from 3,685 buildings and 2,123 road segments.
- **Performance and verification:** earlier M4 stress benchmark reduced envelope p95 from 188.7 ms to 11.0 ms; the deployed release passed 249 automated and 9 Chrome tests.

**Stack:** React, TypeScript, Vite, MapLibre, Terra Draw, Web Workers.

*Scope: conditional concept screening, not verified zoning, a surveyed parcel or permit approval.*

### [ParikshaHub — Event-driven Examination Platform](https://github.com/atinsharma24/algohire-parikshahub) · Verified local release

A scaled-down examination and result-serving system with separate admissions, credentials, assessment and publication workflows.

- **Reliable asynchronous processing:** durable jobs, worker leases, transactional outbox/inbox and RabbitMQ messaging.
- **Independent result serving:** immutable published snapshots remain available during assessment outages; resumable scanning, versioned scoring and timed publication.
- **Verification:** 473,732 verified result requests with zero observed errors on a synthetic local benchmark. Evidence includes crash recovery and publication-barrier checks.

**Stack:** TypeScript, Node.js, PostgreSQL, RabbitMQ, Redis, Docker Compose.

*Benchmark uses a small synthetic cohort on a shared local host, not production capacity; live deployment was waived.*


### [Nimbus — RAG Document Workspace](https://github.com/atinsharma24/nimbus) · In progress

A full-stack document intelligence workspace with advanced retrieval, streaming answers and built-in quality evaluation.

- **Hybrid search:** combines pgvector semantic retrieval with PostgreSQL full-text search using Reciprocal Rank Fusion, followed by heuristic reranking.
- **HyDE query expansion:** optionally generates hypothetical answers to build richer query embeddings.
- **Query decomposition:** breaks complex questions into sub-queries, retrieves context in parallel, deduplicates results and synthesizes a final answer.
- **Streaming chat with sources:** SSE responses, document citation metadata, persisted conversations and multi-turn history.
- **Document workflow:** PDF, Markdown and text ingestion, overlapping token-based chunking, processing/failure status and re-indexing from stored uploads.
- **Collections:** organize documents and scope retrieval to a selected collection.
- **Automated RAG evaluation:** LLM-as-judge faithfulness and relevance scoring after streaming, with query logs and analytics for p50/p95 pipeline latency, query volume and cited documents.
- **Swappable model integrations:** Groq and Anthropic generators behind typed interfaces, with OpenAI embeddings.
- **Engineering foundations:** strict TypeScript, explicit Result/error handling, modular pipeline stages, Vitest unit tests and Docker-based local PostgreSQL/pgvector setup.

**Stack:** Next.js, React, TypeScript, PostgreSQL, pgvector, Drizzle ORM, OpenAI, Groq, Anthropic, Vitest.

### [AI Website Builder Pipeline](https://github.com/atinsharma24/website-builder-pipeline)

An Architect-to-Builder pipeline that turns structured business data into a generated website and uploads it to Supabase Storage.

- Zod-validated contracts, bounded output repair and a deterministic HTML quality gate.
- Per-call timeouts, exponential backoff with jitter and configurable provider failover.
- Idempotent runs, duplicate-request handling and stage-level run records.

**Stack:** TypeScript, Node.js, Fastify, Zod, Supabase Storage, Vitest.

### [Millennial PM System](https://github.com/atinsharma24/millennial-pm-system)

A full-stack project and task management application built as a take-home project.

- Admin/PM/Employee access control, rotating refresh tokens and a normalized relational schema.
- BullMQ deadline reminders, scheduler idempotency, Socket.IO updates and before/after audit logs.
- Unit/integration tests, OpenAPI documentation and Docker Compose setup.

**Stack:** TypeScript, React, Express, MySQL, Prisma, Redis, BullMQ.

### [DocGPT — Document Assistant](https://github.com/atinsharma24/docgpt)

A React and Django application for PDF uploads, document management and question answering with OpenAI.

## Core stack

| Area | Technologies |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, Fastify, Python, Django, REST APIs, webhooks, Socket.IO |
| Data & background work | PostgreSQL, Supabase, MySQL, MongoDB, Redis, BullMQ, pgvector |
| Quality & delivery | Git, GitHub Actions, Docker, Vitest, Postman |

## Education

**B.Tech in Computer Science and Engineering — VIT Vellore**
