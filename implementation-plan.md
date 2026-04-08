# Implementation Plan

## Concurrency — Handling 100 to 1,000 Simultaneous Students

### The bottleneck is the LLM, not the pipeline

Steps 1-4 (filter, score, gap analysis trigger check, rank) are pure Python computation over 10 teachers. Cost: <1ms per student. Even 10,000 students running Steps 1-4 simultaneously would finish in under 1 second of wall-clock time. This is not the concern.

Step 5 (explanation generation) and Step 3 (gap analysis, when triggered) make LLM API calls. Each call takes 3-5 seconds and blocks a worker coroutine. **This is the only bottleneck.**

### Architecture for concurrency

```
                    1,000 students
                         │
                         ▼
              ┌─────────────────────┐
              │    FastAPI (async)   │   Accepts all 1,000 requests in <1s
              │    Validates input   │   Writes PENDING to Postgres
              │    Enqueues to Redis │   Returns 202 immediately
              └──────────┬──────────┘
                         │
                   1,000 jobs in Redis queue
                         │
                         ▼
              ┌─────────────────────┐
              │  arq Worker Pool    │   50 concurrent async coroutines
              │                     │   Each runs full pipeline
              │  Steps 1-4: instant │
              │  Step 5: awaits LLM │
              └──────────┬──────────┘
                         │
                   50 concurrent LLM calls (semaphore-gated)
                         │
                         ▼
              ┌─────────────────────┐
              │    LLM API          │
              │    (rate-limited)   │
              └─────────────────────┘
```

### Concurrency controls

**1. Worker pool size: 50 async coroutines**

Each coroutine runs the full pipeline. Steps 1-4 are CPU-trivial. At Step 5, the coroutine `await`s the LLM HTTP call — it's parked, not blocking a thread. 50 coroutines means 50 students are in-flight at any moment.

**2. LLM semaphore: `asyncio.Semaphore(50)`**

Caps concurrent LLM requests at 50. If all 50 slots are taken, additional coroutines wait in an asyncio queue (zero CPU cost — they're just parked coroutines). This prevents overwhelming the LLM API.

**3. Token bucket rate limiter**

Enforces requests-per-minute (RPM) limits. Even if 50 slots are available, the token bucket ensures we don't exceed the provider's RPM cap (e.g., 1,000 RPM for Anthropic Claude).

### Throughput math

```
Given:
  - 50 concurrent LLM slots
  - ~3 seconds per LLM call (average)
  - 1 LLM call per student (normal path)

Throughput = 50 / 3s = ~16.7 students/second = ~1,000 students/minute

For 1,000 students:
  - First student completes in ~3-5s (pipeline + LLM)
  - Last student completes in ~60s (queue wait + pipeline + LLM)
  - Average latency: ~30s

For 100 students:
  - All 100 fit within the 50-slot window in 2 batches
  - All complete within ~6-10s
```

### What happens under overload

| Scenario | Behavior |
|----------|----------|
| 1,000 students arrive at once | All get 202 immediately. Jobs queue in Redis. Workers drain at ~17/sec. Last student gets results in ~60s. |
| 10,000 students arrive at once | Same pattern, but last student waits ~10 minutes. If this is expected load, scale workers horizontally (multiple worker processes). |
| Worker crashes mid-pipeline | Job stays in Redis. arq's retry mechanism re-queues it after timeout. Student eventually gets results (with delay). |
| Redis goes down | FastAPI returns 503. No jobs are lost (Postgres has the PENDING record). Recovery: restart Redis, re-enqueue PENDING jobs. |

### Scaling beyond 1,000

If sustained load exceeds 1,000/minute:
1. **Horizontal worker scaling** — run multiple arq worker processes (same Redis queue). Each process runs 50 coroutines. 3 processes = 150 concurrent slots = ~50 students/sec.
2. **Multiple LLM API keys** — load-balance across API keys to bypass per-key rate limits.
3. **Pre-computation** — for the most common student profiles (e.g., "beginner Math"), cache the top-4 recommendations and template explanations. Only call the LLM for novel profiles.

---

## External API Constraints

### Anthropic Claude API — Rate Limits

| Tier | Requests/min (RPM) | Tokens/min (TPM) | Tokens/day |
|------|--------------------|--------------------|------------|
| Free | 50 | 40,000 | 1M |
| Build (Tier 1) | 1,000 | 80,000 | 25M |
| Build (Tier 2) | 2,000 | 160,000 | 50M |
| Scale (Tier 3) | 4,000 | 400,000 | 100M |

### Token budget per student

| Pipeline step | Input tokens | Output tokens | Total |
|---------------|-------------|---------------|-------|
| Step 3 (gap analysis, conditional) | ~2,000 (10 teacher profiles + student + prompt) | ~300 (JSON with confidence scores) | ~2,300 |
| Step 5 (explanation generation) | ~1,500 (4 teacher profiles + student + prompt) | ~600 (4 explanations) | ~2,100 |

**Normal path (no gap analysis):** ~2,100 tokens per student
**Gap analysis path:** ~4,400 tokens per student (~10% of students)

### Capacity at each tier

| Tier | RPM limit | Effective students/min (RPM-bound) | TPM limit | Effective students/min (TPM-bound) | Actual limit |
|------|-----------|-----------------------------------|-----------|-----------------------------------|-------------|
| Tier 1 | 1,000 | 1,000 | 80,000 | ~38 | **38/min (TPM-bound)** |
| Tier 2 | 2,000 | 2,000 | 160,000 | ~76 | **76/min (TPM-bound)** |
| Tier 3 | 4,000 | 4,000 | 400,000 | ~190 | **190/min (TPM-bound)** |

**Key insight:** At Tier 1-2, the system is **token-limited, not request-limited**. Each student consumes ~2,100 tokens, so TPM is the binding constraint. At Tier 3, you can handle ~190 students/minute before hitting the token cap.

### Resilience strategy

**1. Rate limiter (proactive)**

```python
class LLMRateLimiter:
    def __init__(self, max_concurrent: int = 50, rpm_limit: int = 1000, tpm_limit: int = 80000):
        self._semaphore = asyncio.Semaphore(max_concurrent)
        self._rpm_bucket = TokenBucket(rpm_limit, per_seconds=60)
        self._tpm_bucket = TokenBucket(tpm_limit, per_seconds=60)

    async def acquire(self, estimated_tokens: int):
        await self._semaphore.acquire()
        await self._rpm_bucket.wait(1)
        await self._tpm_bucket.wait(estimated_tokens)
```

The rate limiter tracks both RPM and TPM. Before each LLM call, it estimates token usage (~2,100 for explanations, ~2,300 for gap analysis) and waits if either bucket is depleted. Workers park as coroutines — no threads blocked.

**2. Exponential backoff (reactive)**

```python
@retry(
    wait=wait_exponential(multiplier=1, min=1, max=30),
    retry=retry_if_exception_type((RateLimitError, APITimeoutError)),
    stop=stop_after_attempt(3)
)
async def call_llm(prompt: str) -> str:
    ...
```

If a 429 (rate limit) or timeout response gets through the proactive limiter, retry with exponential backoff: 1s → 2s → 4s → ... up to 30s, max 3 attempts.

**3. Circuit breaker (catastrophic)**

If the LLM API returns 5 consecutive 500-level errors, trip the circuit breaker for 60 seconds. During this window:
- Step 3 (gap analysis) is skipped — students with no matches get a "no specialist available" message
- Step 5 (explanations) falls back to template-based output
- Students still get results, just without LLM-quality prose

**4. Job timeout**

Each arq job has a 120-second timeout. If the LLM call hasn't completed (including retries), the job fails gracefully:
- Postgres row updated to `status=FAILED, error="LLM timeout"`
- Frontend shows "temporarily unavailable, please try again"
- Job can be manually retried later

### Cost projection

| Load | Students/day | LLM calls/day | Tokens/day | Est. cost/day (Claude Sonnet) |
|------|-------------|---------------|------------|-------------------------------|
| Low | 100 | ~110 | ~230K | ~$0.70 |
| Medium | 1,000 | ~1,100 | ~2.3M | ~$7.00 |
| High | 10,000 | ~11,000 | ~23M | ~$70.00 |

At medium load, the LLM cost is ~$7/day — well within Tier 1 limits and budget.

---

## Data Freshness

### What changes and how often

| Data | Change frequency | Impact if stale |
|------|-----------------|-----------------|
| Teacher subjects | Rarely (quarterly) | Student matched to wrong-subject teacher |
| Teacher scores | Monthly (after evaluations) | Rankings use outdated quality signals |
| Teacher experience_years | Annually | Negligible impact |
| Teacher bio | Rarely | LLM explanations reference outdated info |
| Teacher availability/load | Daily/hourly | Student recommended an overbooked teacher |

### Freshness strategy

**Layer 1: In-memory cache with TTL (runtime)**

```
┌──────────┐    read     ┌───────────┐    miss     ┌──────────┐
│ Pipeline │ ──────────> │   Redis   │ ──────────> │ Postgres │
│          │ <────────── │ (TTL: 5m) │ <────────── │          │
│          │    hit      └───────────┘    fill      └──────────┘
└──────────┘
```

- Teacher profiles are cached in Redis with a 5-minute TTL
- Pipeline always reads from cache, never directly from Postgres
- On cache miss (TTL expired), reload all 10 teachers from Postgres and repopulate
- 1,000 concurrent pipeline runs share the same cached data — no DB stampede

**Why 5 minutes, not real-time:** Teacher profiles don't change mid-lesson. A 5-minute propagation delay is invisible to students. The only scenario where real-time matters is teacher availability — addressed in Layer 3.

**Layer 2: Cache invalidation on write (admin actions)**

When an admin updates a teacher profile via the admin API:

```python
@router.put("/api/v1/teachers/{id}")
async def update_teacher(id: str, data: TeacherUpdate):
    await db.update_teacher(id, data)
    await redis.delete("teachers:all")  # Invalidate cache immediately
    return {"status": "updated"}
```

The next pipeline run triggers a cache miss and loads fresh data. No waiting for TTL expiry.

**Layer 3: Teacher load tracking (future — for availability freshness)**

This is the one area where 5-minute TTL is too slow. If a teacher is recommended to 50 students in 2 minutes and accepts 5, the other 45 get a stale recommendation.

Solution for when capacity tracking is implemented:
- `current_load` is stored in Redis (not Postgres) — it's a counter, not persisted state
- Incremented atomically when a student confirms a recommendation: `INCR teacher:{id}:load`
- The pipeline reads load at scoring time (Step 2) and applies a penalty as the teacher approaches capacity
- No TTL — the counter is always fresh because it's updated on every confirmation event

### Versioning recommendations

Every recommendation stored in Postgres includes a `teacher_data_snapshot` — the teacher profiles as they existed at recommendation time. This means:
- If a teacher's scores change next week, the original recommendation is still explainable
- Audit trails don't break when teacher data is updated
- A student can see "recommended on April 5 based on these scores" vs current scores

---

## Evaluation — How Do You Know Recommendations Are Good?

### The problem with evaluating recommendations

There's no ground truth. Unlike a classification task where you can compare predictions to labels, "good recommendation" is subjective. A student might love a teacher the algorithm ranked #3 and dislike the #1 pick. Evaluation must combine quantitative signals with qualitative feedback.

### Offline evaluation (before launch)

**1. Manual trace review**

Run the pipeline against all 3 test students. For each:
- Do the top-4 rankings match intuition? (S001 should get T001 first — the only teacher covering both Math and Physics at beginner level)
- Are edge cases handled? (S003 should get partial matches with disclaimers, not confident wrong answers)
- Are explanations specific to the student, not generic? (LLM should reference "Algebra" and "Newton's Laws", not just "Math and Physics")

**2. Scoring function unit tests**

```python
def test_full_coverage_beats_partial():
    """A teacher covering 100% of subjects should always outrank one covering 50%."""
    student = Student(subjects=["Math", "Physics"], level="beginner", style="structured")
    assert score(teacher_T001, student) > score(teacher_T005, student)  # T001: both, T005: Math only

def test_style_mismatch_penalty_is_not_disqualifying():
    """Style mismatch should reduce score by ~9 points (0.4×15=6 vs 1.0×15=15), not eliminate the teacher."""
    student = Student(subjects=["Math"], level="beginner", style="exploratory")
    score_match = score(teacher_with_exploratory, student)
    score_mismatch = score(teacher_with_structured, student)
    assert score_match > score_mismatch
    assert score_mismatch > 50  # Mismatch doesn't tank the score

def test_no_match_triggers_gap_analysis():
    """When no teacher covers the student's subjects, gap analysis should fire."""
    student = Student(subjects=["Japanese"], level="beginner", style="structured")
    result = pipeline.run(student, all_teachers)
    assert result.gap_analysis_triggered == True
    assert result.match_type == "transferable"
```

**3. Sensitivity analysis on scoring weights**

Systematically vary each weight and check if rankings change in expected ways:
- Double `style_match` weight: do structured students now heavily favor structured teachers?
- Zero out `experience` weight: do rankings change meaningfully? (If not, experience isn't adding signal)
- Increase `subject_coverage` to 60: does it correctly push partial-coverage teachers further down?

This reveals which weights are load-bearing and which are noise.

### Online evaluation (after launch)

**1. Selection tracking — did the student pick our #1?**

```sql
-- What % of students chose the top-ranked recommendation?
SELECT
    chosen_rank,
    COUNT(*) as count,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 1) as pct
FROM recommendations
WHERE status = 'CONFIRMED'
GROUP BY chosen_rank
ORDER BY chosen_rank;
```

| Chosen rank | Expected (good system) | Red flag |
|-------------|----------------------|----------|
| #1 | 50-60% | < 30% (rankings are wrong) |
| #2 | 20-25% | |
| #3 | 10-15% | |
| #4 | 5-10% | |
| None (rejected all) | < 5% | > 15% (pipeline is failing) |

If students consistently pick #3 over #1, the scoring weights are wrong. If students reject all recommendations, the candidate pool is too narrow.

**2. Post-session satisfaction survey**

After a student completes N sessions (e.g., 3) with their chosen teacher:

```
Rate your experience (1-5):
- Does this teacher match your learning style?
- Is the teacher helping with your specific weak areas?
- Would you recommend this teacher to a friend with similar goals?
```

Track satisfaction by:
- Recommendation rank chosen (do students who pick #1 report higher satisfaction?)
- Match type (direct vs transferable — are transferable matches actually useful?)
- Student level (are beginner recommendations better than advanced ones?)

**3. LLM explanation quality audit**

Monthly, sample 50 recommendations and evaluate:
- Does the explanation accurately describe the teacher's strengths?
- Does it reference the student's specific goals/weak areas?
- Does it honestly note tradeoffs (e.g., partial coverage)?
- Is it distinguishable from a generic template?

Score each explanation 1-5. Track over time to detect prompt degradation (e.g., after an LLM model update).

**4. A/B testing scoring weights**

Once there's enough traffic (>500 recommendations/week):

```
Group A: current weights (coverage=40, quality=30, style=15, exp=10, level=5)
Group B: adjusted weights (coverage=45, quality=25, style=20, exp=5, level=5)

Metric: % of students who choose #1 recommendation
Secondary: post-session satisfaction score
Duration: 4 weeks
```

This is the only way to empirically validate that the weights are right, not just intuition-based. Each A/B test answers one question: "does weighting X more heavily produce happier students?"

### Evaluation summary

| Method | When | What it measures | Effort |
|--------|------|-----------------|--------|
| Manual trace review | Pre-launch | Do rankings match intuition? | Low |
| Unit tests | Continuous (CI) | Do invariants hold? (full coverage > partial, etc.) | Low |
| Weight sensitivity analysis | Pre-launch + after weight changes | Which weights matter? | Medium |
| Selection tracking | Post-launch | Do students agree with our #1? | Low (just logging) |
| Satisfaction survey | Post-launch (after 3 sessions) | Are students happy with the match? | Medium |
| Explanation audit | Monthly | Is the LLM generating useful, specific explanations? | Medium |
| A/B testing weights | Post-launch (sufficient traffic) | Do weight changes improve outcomes? | High |
