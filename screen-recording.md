# Screen Recording

## Recording

**Link:** https://drive.google.com/file/d/1saIRLTB6j72Xwg9M6PawjXKcGjx30EXY/view?usp=sharing

## Summary

| Time | Section | Summary |
|------|---------|---------|
| 00:00 – 05:00 | Overview & approach | Read the assignment, identified 3 students (clean match, partial coverage, no match) as the test cases that would drive design decisions. Set the core principle: LLM only where rules can't work — 3 of 5 pipeline steps are deterministic. |
| 05:00 – 15:00 | Architecture design | Designed the system as a monolith with async background processing: React SPA → FastAPI (HTTP 202) → Redis (arq queue) → async workers → LLM API. Chose constrained UI dropdowns over free-text to eliminate subject normalization. Justified no vector DB (10 records), no microservices, arq over Celery (async-native), polling over WebSockets. Documented trade-offs for every technology choice. |
| 15:00 – 25:00 | AI pipeline design | Walked through each of the 5 steps: (1) Filter — rule-based enum match, (2) Score — weighted composite with explicit normalization of satisfaction 0-5 → 0-100, gradient style match not binary, (3) Gap analysis — LLM conditional, only on 0 results or low confidence, (4) Rank — sort, (5) Explain — single batched LLM call, no scores passed to avoid confirmation bias, structured output + template fallback. Critiqued and improved the pipeline: fixed scoring math, separated gap-analysis from direct match results, added S002 trace exposing coverage gap. |
| 25:00 – 35:00 | Implementation plan | Concurrency: 50 async coroutines, semaphore-gated LLM calls, 1000 students in ~60s. API constraints: token-bound not request-bound at Tier 1-2, three-layer resilience (rate limiter → backoff → circuit breaker with template fallback), ~$7/day at 1K students. Data freshness: Redis cache with 5-min TTL + cache-aside invalidation + versioned recommendation snapshots. Evaluation: selection rank tracking, satisfaction surveys, weight sensitivity analysis, A/B testing. |
| 35:00 – 45:00 | Pipeline output | Ran the pipeline against all 3 students. S001: clean match, T001 at 94.9/100 with 100% coverage. S002: partial coverage gap — all candidates Math-only, Programming unserved at beginner level, LLM explanations flag the gap. S003: gap analysis fires, LLM identifies Patricia Lawson (English → language pedagogy transfer) at 0.55 confidence, result clearly labeled as transferable with disclaimer. Discussed known limitations: no multi-teacher pairing, subject enum too coarse, gap analysis trigger too lenient. |
