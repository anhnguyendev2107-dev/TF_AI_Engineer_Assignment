# System Architecture — AI Coaching Recommendation System

## System Overview

A teacher-student matching system that automatically finds the best-match teacher + 3 ranked alternatives for each new student, with LLM-generated explanations for every match.

**Core principle:** LLM only where it adds genuine value. 3 of 5 pipeline steps are deterministic rule-based logic. The LLM handles semantic reasoning (gap analysis) and natural language generation (explanations) — nothing else.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PRESENTATION LAYER                             │
│                                                                             │
│  ┌──────────────────────────┐         ┌──────────────────────────────────┐  │
│  │      React SPA (Vite)    │         │        Admin Panel (optional)    │  │
│  │                          │         │                                  │  │
│  │  Student Form             │         │  Teacher CRUD                    │  │
│  │  (subject/level dropdowns)│         │  → Cache invalidation           │  │
│  │  → POST /recommend        │         │                                  │  │
│  │  Polling Results           │         └──────────────────────────────────┘  │
│  │  → GET /recommend/{id}    │                                               │
│  └────────────┬─────────────┘                                               │
│               │ HTTP                                                        │
└───────────────┼─────────────────────────────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────────────────────┐
│                               API LAYER                                     │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                     FastAPI  (uvicorn, async)                        │   │
│  │                                                                      │   │
│  │  POST /api/v1/recommend     →  validate → write PENDING to DB        │   │
│  │                                → enqueue job → return 202 + job_id   │   │
│  │                                                                      │   │
│  │  GET  /api/v1/recommend/{id} →  read from DB → return status/result  │   │
│  └──────────┬──────────────────────────────┬────────────────────────────┘   │
│             │                              │                                │
└─────────────┼──────────────────────────────┼────────────────────────────────┘
              │                              │
   ┌──────────▼──────────┐       ┌───────────▼───────────┐
   │                     │       │                       │
   │  PostgreSQL         │       │  Redis                │
   │                     │       │                       │
   │  - students         │       │  - Job queue (arq)    │
   │  - teachers         │       │  - Teacher cache      │
   │  - recommendations  │       │    (TTL: 5 min)       │
   │    (status, result) │       │  - Rate limit state   │
   │  - pipeline_logs    │       │                       │
   └─────────────────────┘       └───────────┬───────────┘
                                             │
┌────────────────────────────────────────────┼────────────────────────────────┐
│                          WORKER LAYER      │                                │
│                                            │                                │
│  ┌─────────────────────────────────────────▼────────────────────────────┐   │
│  │                    arq Worker Pool (async)                           │   │
│  │                    20-50 concurrent coroutines                       │   │
│  │                                                                      │   │
│  │   Picks job from Redis queue → Runs pipeline → Writes result to PG  │   │
│  └──────────────────────────────────┬───────────────────────────────────┘   │
│                                     │                                       │
└─────────────────────────────────────┼───────────────────────────────────────┘
                                      │
┌─────────────────────────────────────▼───────────────────────────────────────┐
│                        PIPELINE (framework-agnostic)                        │
│                                                                             │
│   ┌─────────┐    ┌─────────┐    ┌───────────┐    ┌───────┐    ┌────────┐  │
│   │ Step 1  │    │ Step 2  │    │  Step 3   │    │Step 4 │    │ Step 5 │  │
│   │ FILTER  │───>│  SCORE  │───>│ GAP ANLYS │───>│ RANK  │───>│EXPLAIN │  │
│   │rule-base│    │rule-base│    │ LLM (cond)│    │rule-bs│    │  LLM   │  │
│   └─────────┘    └─────────┘    └───────────┘    └───────┘    └───┬────┘  │
│        │              │              │                │            │       │
│   Subject &      Weighted       Only when         Sort by      1 batched  │
│   level match    composite      filter returns     composite   LLM call   │
│   via enum       score (det-    0 results or       score desc  for all 4  │
│   validation     erministic)    low-confidence      (top 4)    teachers   │
│                                 matches                                   │
│                                                                             │
└──────────────────────────────────────────────────────┬──────────────────────┘
                                                       │
                                              ┌────────▼────────┐
                                              │   LLM API       │
                                              │   (Anthropic    │
                                              │    Claude)      │
                                              │                 │
                                              │  Rate-limited   │
                                              │  via semaphore  │
                                              │  + token bucket │
                                              └─────────────────┘
```

---

## Component Overview

### Presentation Layer

**React SPA (Vite)** — A single-page app with two views: a student intake form and a results page. No SSR, no Next.js. This is a form and a results card — Vite + React is the right tool.

The student form uses **constrained UI inputs** — dropdowns for subjects (from the same enum teachers are tagged with), radio buttons for level (beginner/intermediate/advanced) and learning style (structured/exploratory). Free-text is limited to learning goals and weak area descriptions. This eliminates the entire class of "student used different words for the same subject" problems at the source — no fuzzy matching, no synonym tables, no LLM normalization needed.

The frontend submits `POST /api/v1/recommend`, receives a `202 Accepted` with a `job_id`, then polls `GET /api/v1/recommend/{job_id}` every 2 seconds until the pipeline completes (typically 2-4 polls). Polling has a **max of 30 attempts (60s)** — if the pipeline hasn't completed, the UI shows a fallback message. No WebSockets — the pipeline takes 3-8 seconds, and polling a primary key lookup is trivially cheap.

### API Layer

**FastAPI (uvicorn, async)** — Two endpoints:

| Endpoint | Method | Behavior |
|----------|--------|----------|
| `/api/v1/recommend` | POST | Validate student input (Pydantic DTO with subject/level enums), write `PENDING` row to Postgres, enqueue arq job, return `202 + job_id` |
| `/api/v1/recommend/{id}` | GET | Read recommendation status/result from Postgres |

The API never runs the pipeline synchronously. It enqueues and returns immediately.

### Data Layer

**PostgreSQL** — Stores teacher profiles, student submissions, recommendation results (status + JSON blob), and pipeline execution logs. Structured data with a known schema — Postgres is the obvious choice over document stores.

**Redis** — Dual purpose:
1. **Job queue** for arq (task enqueue/dequeue)
2. **Teacher cache** with 5-minute TTL — the pipeline reads from cache, never raw DB, so 1000 concurrent runs don't issue 1000 identical `SELECT * FROM teachers`

### Worker Layer

**arq (async task queue)** — Chosen over Celery because arq is asyncio-native. Celery workers are synchronous, creating impedance mismatch with async LLM API calls. arq workers are asyncio event loops — `httpx.AsyncClient` calls to the LLM API run naturally without `sync_to_async` wrappers.

Workers pick jobs from the Redis queue, run the pipeline, and write results back to Postgres. Pool size: 20-50 concurrent coroutines.

### Pipeline (Framework-Agnostic Core)

The pipeline is a pure Python module. It takes a `Student` and a `list[Teacher]` and returns a `RecommendationResult`. It knows nothing about HTTP, Redis, or arq. This means the same pipeline code runs in:
- Phase 1: a batch CLI script
- Phase 2: an arq worker triggered by the API

**Five steps:**

| Step | Type | What it does |
|------|------|-------------|
| 1. Filter | Rule-based | Direct enum match on subjects + filter by student level. No mapping needed — UI and teachers share the same subject enum. |
| 2. Score | Rule-based | Weighted composite score (subject coverage 40%, quality 30%, style 15%, experience 10%, level 5%) |
| 3. Gap Analysis | LLM (conditional) | Fires when filter returns 0 results OR top score is below threshold. Reasons about transferable teaching skills. |
| 4. Rank | Rule-based | Sort by score, take top 4 |
| 5. Explain | LLM | Single batched call generates personalized explanations for all 4 matched teachers |

### LLM Integration

**Anthropic Claude API** — Used in exactly 2 places:
1. **Gap analysis** (Step 3) — conditional, when no teacher matches the student's subjects OR the top match scores below a confidence threshold. The LLM evaluates all 10 teacher profiles for transferable skills and returns confidence scores.
2. **Explanation generation** (Step 5) — one batched call with all 4 teachers + student profile. Produces comparative, personalized explanations. Single call = 4x fewer API round-trips than individual calls.

Rate-limited via `asyncio.Semaphore(50)` + token bucket. 429 responses handled with exponential backoff (`tenacity`). Job timeout: 120 seconds.

**Fallback when LLM is unavailable:** If the LLM API is down, Step 5 falls back to template-based explanations built from teacher attributes (e.g., "Recommended because they teach {subjects}, match your {style} learning style, and have {years} years of experience"). Not as good as LLM prose, but the student gets results immediately instead of a spinner.

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **UI enum constraints over LLM normalization** | Students select subjects from dropdowns matching the teacher subject enum. Eliminates synonym/typo problems at the source — cheaper and more reliable than any NLP. |
| **No vector database** | 10 teachers fit in a Python list. Embedding search for 10 records is pure over-engineering. |
| **No microservices** | One service, one deployment, one DB. Complexity budget goes toward matching quality. |
| **arq over Celery** | Asyncio-native queue for an asyncio-native stack. No impedance mismatch. |
| **HTTP 202 + polling over WebSockets** | Pipeline takes 3-8s. 2-4 polls is simpler than WebSocket connection lifecycle management. |
| **No LLM re-ranking** | If the LLM disagrees with scores, the scoring weights are wrong — fix the weights. Scores are the source of truth; the LLM explains them. |
| **Single batched LLM call for explanations** | 4x fewer API calls, simpler error handling, enables comparative language across teachers. |
| **Template fallback for LLM outages** | Students always get results. LLM enriches explanations but never blocks delivery. |
| **5-minute cache TTL for teacher data** | Teachers don't change mid-lesson. Over-engineering real-time invalidation for 10 records updated monthly is wasted effort. |

---

## Data Flow (End-to-End)

```
Student submits form
        │
        ▼
  POST /recommend
        │
        ▼
  Validate input (Pydantic)
        │
        ▼
  Write PENDING to Postgres ──────► Return 202 + job_id to frontend
        │
        ▼
  Enqueue arq job (Redis)             Frontend polls GET /recommend/{id}
        │                                      │
        ▼                                      │
  Worker picks up job                          │
        │                                      │
        ▼                                      │
  ┌─ PIPELINE ─────────────────┐               │
  │                            │               │
  │  1. Filter (rule-based)    │               │
  │  2. Score  (rule-based)    │               │
  │  3. Gap    (LLM if needed) │               │
  │  4. Rank   (rule-based)    │               │
  │  5. Explain (LLM)         │               │
  │                            │               │
  └────────────────────────────┘               │
        │                                      │
        ▼                                      │
  Write COMPLETED + result to Postgres         │
                                               │
        ◄──────────────────────────────────────┘
        │
        ▼
  Frontend renders results:
  Best match + 3 alternatives with explanations
```

---

## Tech Stack

| Component | Technology | Why this, not that |
|-----------|-----------|-------------------|
| API | FastAPI + uvicorn | Async-native, Pydantic validation, auto OpenAPI docs |
| Task queue | arq + Redis | Asyncio-native, lightweight — not Celery (sync mismatch) |
| Database | PostgreSQL | Structured data, known schema — not MongoDB (no document flexibility needed) |
| Cache | Redis | Already in the stack for arq, TTL support built-in |
| LLM | Anthropic Claude | Strong reasoning for gap analysis + natural explanations |
| Frontend | React + Vite | Simple SPA — not Next.js (no SSR needed for a form) |
| Rate limiting | asyncio.Semaphore + token bucket | In-process, zero external deps |
| Retry | tenacity | Exponential backoff with jitter, battle-tested |
| Containerization | Docker Compose | FastAPI + Redis + Postgres + Worker in one `docker compose up` |

---

## Technology Trade-offs

Every choice trades long-term scalability for short-term simplicity. That's the right trade at this stage — 10 teachers, 1 team, MVP. Below is what each choice actually costs us.

### Redis (Queue + Cache)

**Why:** One dependency serves two roles — job queue (arq) and teacher cache (TTL). Fewer moving parts.

| We gain | We give up |
|---------|-----------|
| Sub-millisecond cached reads, simple TTL invalidation | **No durability** — Redis crash loses in-flight jobs. Recovery requires sweeping Postgres PENDING rows to re-enqueue. |
| One fewer infra dependency (vs Redis + RabbitMQ) | **No dead letter queue out of the box** — failed jobs need custom handling. RabbitMQ gives DLQ natively. |
| arq is built on Redis — zero integration friction | **No message acknowledgment guarantees** — Redis lists can lose messages on crash between pop and processing. |

**When it bites us:** Redis crash during a traffic spike. Jobs vanish, students see stale PENDING states. Mitigation: the sweeper cron (see Known Weaknesses) re-enqueues orphaned jobs from Postgres.

**Rejected alternative:** RabbitMQ — proper message broker with ack, DLQ, persistence. Adds a new dependency, new ops knowledge, and new failure modes. For a recommendation pipeline (not financial transactions), Redis is sufficient.

### arq (Task Queue)

**Why:** Asyncio-native. Workers are event loops, so `await llm_client.call()` works naturally without thread pool hacks.

| We gain | We give up |
|---------|-----------|
| Native async — LLM calls don't block threads | **Tiny ecosystem** — ~1,800 GitHub stars, 1 maintainer. If abandoned, we own maintenance. |
| Lightweight, minimal config, fast startup | **No monitoring dashboard** — Celery has Flower. arq has nothing. We build our own or tail logs. |
| Clean Python API, easy to understand | **Small talent pool** — new hires likely know Celery, not arq. Onboarding cost is real. |

**When it bites us:** Team scales past 3 engineers, and debugging failed jobs at 2 AM without a dashboard becomes painful. Or the solo maintainer archives the repo.

**Rejected alternative:** Celery — industry standard with Flower dashboard, Sentry integration, mature retry/DLQ patterns. But synchronous workers create impedance mismatch with async LLM calls. Celery + `gevent` pool partially solves this but adds monkey-patching complexity.

### FastAPI

**Why:** Async-native, Pydantic validation built-in, auto OpenAPI docs.

| We gain | We give up |
|---------|-----------|
| Pydantic DTOs validate input with zero custom code | **No batteries** — Django gives admin panel, ORM, auth, migrations out of the box. FastAPI gives routing + validation. Everything else is assemble-yourself. |
| Auto-generated OpenAPI docs — frontend devs self-serve | **Async foot-guns** — one blocking call in an async handler tanks throughput for all requests. Requires discipline. |
| High throughput for I/O-bound work (our exact case) | **Overkill if we add admin panel** — we'd bolt on SQLAlchemy + Alembic + separate admin lib, recreating half of Django. |

**When it bites us:** The "optional admin panel" becomes mandatory. Building auth + admin + migrations on FastAPI takes 3x longer than Django where it's built-in.

**Rejected alternative:** Django + DRF — more mature, bigger ecosystem, built-in admin. But sync-first architecture means async LLM calls require `sync_to_async` wrappers everywhere. Django's ORM is still sync under the hood even with async views.

### PostgreSQL

**Why:** Structured data with known schema. ACID guarantees for recommendation status tracking.

| We gain | We give up |
|---------|-----------|
| ACID transactions — status updates are atomic | **Ops overhead** — needs backups, vacuuming, connection pooling. SQLite is zero-ops for prototyping. |
| Rich querying for analytics (selection rank tracking, satisfaction by teacher) | **Schema migrations** — every teacher field change needs Alembic migration. |
| JSON columns for flexible result storage | **Overkill for Phase 1** — batch processing against JSON files doesn't need a database. |

**When it bites us:** Phase 1 development. Standing up Postgres for a batch script that reads 2 JSON files is unnecessary ceremony. The plan: use JSON files for Phase 1, introduce Postgres when Phase 2 (API) needs persistence.

**Rejected alternative:** MongoDB — flexible schema, no migrations. But our data IS structured (known fields, typed scores, enum subjects). Using a document store for structured data means enforcing the schema in application code instead of the database — strictly worse.

### HTTP 202 + Polling (vs WebSockets / SSE)

| We gain | We give up |
|---------|-----------|
| Stateless — any API instance serves any poll. Horizontal scaling trivial. | **No real-time progress** — can't show "Step 1 done... Step 3 running..." Only "pending" or "done." |
| No connection lifecycle — no heartbeats, reconnection, sticky sessions | **Higher perceived latency** — results appear on next poll interval (up to 2s after completion). |
| Works through any proxy/CDN/load balancer without config | **Wasted requests** — 2-4 polls per student. Each is a ~0.1ms Postgres PK lookup, so actual cost is negligible. |

**When it bites us:** Pipeline latency grows past 30 seconds (e.g., complex multi-step LLM reasoning). Users stare at a spinner with no progress indication and assume it's broken.

**Rejected alternative:** WebSockets — real-time, bidirectional. But we only need server→client (unidirectional). WebSockets require sticky sessions or Redis pub/sub for multi-instance routing, reconnection handling, and complicate load balancing. SSE would be the better upgrade path if real-time progress is needed — unidirectional, works through proxies, simpler than WebSockets.

### Monolith (vs Microservices)

| We gain | We give up |
|---------|-----------|
| One deployment, one repo, one CI pipeline | **Independent scaling impossible** — can't scale workers without also scaling the API. (Mitigated: arq workers are a separate process.) |
| Function calls between components, no network latency | **Blast radius** — admin panel bug can crash pipeline workers if they share a process. |
| Simple local dev — `docker compose up` runs everything | **Team parallelism limited** — two teams can't deploy independently. (Irrelevant at 1-3 engineers.) |

**When it bites us:** Team grows past 5 engineers and the pipeline team wants to deploy ML model updates without redeploying the API. Extract the pipeline as a service at that point — not before.

### Trade-off Summary

| Technology | Optimized for | Sacrificed | Breaks when |
|-----------|--------------|-----------|------------|
| Redis | Simplicity (1 dep, 2 roles) | Durability, DLQ | Redis crashes under load |
| arq | Async purity | Ecosystem, monitoring | Team scales, needs dashboards |
| FastAPI | Async I/O performance | Batteries (admin, auth) | Admin panel becomes required |
| PostgreSQL | Long-term correctness | Phase 1 simplicity | Overkill until API exists |
| Polling | Stateless simplicity | Real-time progress | Latency grows past 30s |
| Monolith | Dev speed | Independent scaling | Team grows past 5 engineers |

---

## Known Weaknesses & Future Improvements

| Area | Weakness | Improvement | Priority |
|------|----------|-------------|----------|
| **Teacher capacity** | No concept of teacher load — the best Math teacher gets recommended to every Math student, quickly becoming overbooked | Add `capacity` + `current_load` to teacher model; apply scoring penalty as teacher approaches capacity. Requires near-real-time cache updates (not 5-min TTL). | High |
| **Scoring weights** | Weights (40/30/15/10/5) are hand-tuned intuition with no feedback loop to validate them | Log full scoring breakdowns; track which rank students actually select; build weight optimization from historical selection data | High |
| **Gap analysis trigger** | Only fires at 0 filter results — misses cases where filter returns matches but all are poor fits (e.g., top score below 50/100) | Expand trigger: 0 results OR top score below threshold OR student needs span subjects no single teacher covers well | Medium |
| **Dead job detection** | If a worker crashes mid-pipeline, frontend polls indefinitely | Add sweeper cron to mark `PENDING` jobs older than 5 min as `TIMED_OUT`; frontend caps polling at 30 attempts | Medium |
| **Authentication** | No auth — anyone can `POST /recommend` and drain LLM budget | API key or JWT auth; per-user rate limiting at API layer, not just LLM layer | Medium |
| **arq maturity** | ~1,800 GitHub stars, effectively single-maintainer. Celery has 24k stars and battle-tested monitoring (Flower) | Acceptable for MVP. Re-evaluate for production — Celery with `gevent` pool is the safer bet if async purity isn't worth the risk. | Low |
